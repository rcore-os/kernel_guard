# IrqSave 结构体

<cite>
**本文档中引用的文件**
- [lib.rs](file://src/lib.rs)
- [x86.rs](file://src/arch/x86.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [riscv.rs](file://src/arch/riscv.rs)
</cite>

## 目录
1. [简介](#简介)
2. [核心功能与设计原理](#核心功能与设计原理)
3. [构造函数 `new()` 的工作流程](#构造函数-new-的工作流程)
4. [内部状态值的含义](#内部状态值的含义)
5. [`Drop` 特性的自动恢复机制](#drop-特性的自动恢复机制)
6. 条件编译与目标平台适配
7. 典型使用模式
8. 性能影响与最佳实践
9. 架构实现对比

## 简介

`IrqSave` 是一个用于在裸机（bare-metal）或内核环境中创建临界区的 RAII（Resource Acquisition Is Initialization）风格的守护结构体。其主要功能是在关键代码段执行期间禁用本地中断请求（IRQs），并在该代码段结束后自动恢复中断状态，从而确保操作的原子性。

此结构体的设计目的是防止在访问共享资源或执行不可中断的操作时被外部中断打断，避免数据竞争和状态不一致的问题。它利用 Rust 的所有权和生命周期系统，在栈上分配的 `IrqSave` 实例离开作用域时，通过 `Drop` 特性自动调用清理逻辑，保证了中断状态的正确恢复，即使在发生 panic 时也不会遗漏。

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L36)

## 核心功能与设计原理

`IrqSave` 的核心功能是围绕“临界区”管理 CPU 的中断状态。当一个 `IrqSave` 实例被创建时，它会立即执行以下两个动作：
1.  **保存当前中断状态**：读取 CPU 中控制中断使能的寄存器（如 x86 的 RFLAGS、ARM64 的 DAIF、RISC-V 的 sstatus）。
2.  **禁用本地中断**：将 CPU 设置为禁止响应新的硬件中断。

从这一刻起，直到 `IrqSave` 实例被销毁，CPU 将不会响应任何可屏蔽的硬件中断。这为后续的代码提供了一个“安全”的执行环境。一旦 `IrqSave` 实例超出其作用域，Rust 运行时会自动调用其 `Drop::drop` 方法，该方法负责根据之前保存的状态来重新启用中断。

这种设计遵循了 RAII 原则，将资源（此处为“中断使能”这一全局状态）的获取和释放与对象的生命周期绑定，极大地降低了因忘记恢复中断而导致系统挂起的风险。

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L92)

## 构造函数 `new()` 的工作流程

`IrqSave::new()` 是创建该守护实例的主要入口点。其工作流程如下：

1.  **调用 `acquire()`**：`new()` 函数内部调用 `Self::acquire()`。这是一个由 `BaseGuard` trait 定义的关联函数。
2.  **进入 `BaseGuard::acquire()`**：对于 `IrqSave` 类型，`acquire()` 的具体实现在 `#[cfg(any(target_os = "none", doc))]` 条件编译块中定义。
3.  **调用架构特定函数**：`acquire()` 函数会调用位于 `arch` 模块下的 `local_irq_save_and_disable()` 函数。
4.  **执行底层汇编指令**：`local_irq_save_and_disable()` 函数使用 `unsafe` 的内联汇编（inline assembly）来直接与 CPU 交互。它首先读取当前的中断标志位，然后立即将其清除以禁用中断，并返回读取到的原始标志值。

这个过程是原子的，确保了在读取和写入之间不会有中断插入。

```mermaid
sequenceDiagram
participant UserCode as 用户代码
participant IrqSave as IrqSave : : new()
participant BaseGuard as BaseGuard : : acquire()
participant Arch as arch : : local_irq_save_and_disable()
UserCode->>IrqSave : new()
IrqSave->>BaseGuard : acquire()
BaseGuard->>Arch : local_irq_save_and_disable()
Arch-->>BaseGuard : 返回中断状态 (usize)
BaseGuard-->>IrqSave : 返回状态
IrqSave-->>UserCode : 返回 IrqSave(状态)
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L149-L198)
- [lib.rs](file://src/lib.rs#L90-L147)

## 内部状态值的含义

`IrqSave` 结构体内部封装了一个 `usize` 类型的字段，用于存储调用 `local_irq_save_and_disable()` 时从 CPU 寄存器中读取的原始中断状态。

这个值的具体含义取决于目标架构：
*   **x86 架构**：该值是 RFLAGS 寄存器的一个镜像。`IrqSave` 只关心其中的第 9 位，即中断使能标志（Interrupt Enable Flag, IF）。如果该位为 1，表示中断原本是开启的；如果为 0，则表示原本就是关闭的。函数返回的是 `flags & IF_BIT`，即只保留 IF 位的值。
*   **ARM64 (AArch64) 架构**：该值是 DAIF 寄存器的完整快照。DAIF 寄存器控制着四种异常的屏蔽：Debug、SError、IRQ 和 FIQ。`local_irq_save_and_disable()` 在保存 DAIF 寄存器后，会设置 DAIFSET 寄存器的第 2 位（I bit）来屏蔽 IRQ。因此，返回的 `flags` 包含了所有四个标志位的原始状态。
*   **RISC-V 架构**：该值是 `sstatus` 寄存器中“Supervisor Interrupt Enable” (SIE) 位的原始状态。函数使用 `csrrc` 指令原子地读取并清除 SIE 位，然后返回读取到的旧值，并通过 `& SIE_BIT` 提取出该位。

这个 `usize` 值是恢复中断状态的关键。在 `Drop` 时，系统会检查这个值，并据此决定是执行 `sti` (x86) / `msr daif` (ARM64) / `csrrs` (RISC-V) 来恢复中断，还是继续保持关闭。

**Section sources**
- [x86.rs](file://src/arch/x86.rs#L0-L19)
- [aarch64.rs](file://src/arch/aarch64.rs#L0-L13)
- [riscv.rs](file://src/arch/riscv.rs#L0-L17)

## `Drop` 特性的自动恢复机制

`IrqSave` 的安全性很大程度上依赖于 Rust 的 `Drop` 特性。其实现如下：

```rust
impl Drop for IrqSave {
    fn drop(&mut self) {
        Self::release(self.0) // self.0 是保存的 usize 状态
    }
}
```

当 `IrqSave` 实例离开其作用域时，编译器会自动插入对 `drop` 方法的调用。该方法会将内部保存的 `usize` 状态传递给 `BaseGuard::release(state)`。

`release()` 的实现会调用 `arch::local_irq_restore(state)`。这个函数会根据传入的 `state` 值来决定如何恢复中断：
*   如果 `state` 不为零（例如，在 x86 上 IF 位为 1），则执行 `sti` 指令重新启用中断。
*   如果 `state` 为零（例如，在 x86 上 IF 位为 0），则执行 `cli` 指令保持中断关闭。

这种机制确保了无论代码是如何退出临界区的（正常返回、break、continue 或 panic），中断状态都能被准确地恢复到 `IrqSave` 创建之前的状态，有效防止了中断丢失。

**Section sources**
- [lib.rs](file://src/lib.rs#L149-L198)

## 条件编译与目标平台适配

`IrqSave` 的行为受到条件编译的严格控制。其真实实现仅在 `target_os = "none"`（即裸机或内核环境）下生效。

```rust
cfg_if::cfg_if! {
    if #[cfg(any(target_os = "none", doc))] {
        pub struct IrqSave(usize);
        // ... 真实实现 ...
    } else {
        /// Alias of [`NoOp`].
        pub type IrqSave = NoOp;
    }
}
```

在非裸机目标（如常规的 Linux 或 Windows 应用程序）上，`IrqSave` 被别名为 `NoOp` 结构体。`NoOp` 的 `acquire()` 和 `release()` 方法都是空操作（no-op）。这意味着在用户态应用程序中使用 `IrqSave` 不会产生任何实际效果，既不会禁用中断（因为用户态程序无权这样做），也不会引入性能开销。这种设计使得同一套代码可以在不同的目标平台上编译和运行，而无需修改。

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L92)

## 典型使用模式

典型的 `IrqSave` 使用模式非常简单，遵循 RAII 惯用法：

```rust
// 开始临界区
let irq_guard = IrqSave::new();

// 此处的代码在中断被禁用的情况下执行
// 可以安全地访问共享数据结构或执行原子操作
critical_section_operation();

// 当 `irq_guard` 离开作用域时，中断状态自动恢复
// 临界区结束
```

与未启用中断保护的代码相比，区别在于：
*   **有 `IrqSave`**：保证了 `critical_section_operation()` 的原子性，不会被中断打断。
*   **无 `IrqSave`**：`critical_section_operation()` 可能在任何时候被中断处理程序打断，如果该操作不是原子的，则可能导致竞态条件。

## 性能影响与最佳实践

虽然 `IrqSave` 提供了强大的同步保障，但它也带来了显著的性能影响：
*   **中断延迟增加**：在临界区内，所有可屏蔽的硬件中断都会被延迟响应。如果临界区过长，可能会导致外设（如网络卡、键盘）的响应变慢，甚至丢失数据包。
*   **上下文切换受阻**：在支持抢占式调度的系统中，禁用中断通常也会阻止任务切换。

因此，最佳实践建议：
1.  **保持临界区尽可能短**：只在真正需要原子性的最小代码段周围使用 `IrqSave`。
2.  **避免在临界区内进行耗时操作**：不要在 `IrqSave` 的作用域内进行 I/O 操作、内存分配或调用可能阻塞的函数。
3.  **优先使用更高级别的同步原语**：在可能的情况下，优先使用自旋锁（spinlock）等基于 `IrqSave` 构建的、粒度更细的同步机制，而不是直接使用 `IrqSave`。

## 架构实现对比

| 架构 | 保存的寄存器 | 关键位/掩码 | 禁用指令 | 恢复方式 |
| :--- | :--- | :--- | :--- | :--- |
| **x86** | RFLAGS | 第9位 (IF_BIT) | `pushf; pop {}; cli` | 根据 `state` 执行 `sti` 或 `cli` |
| **ARM64** | DAIF | I bit (bit 2) | `mrs {}, daif; msr daifset, #2` | `msr daif, {}` |
| **RISC-V** | sstatus (SIE) | 第1位 (SIE_BIT) | `csrrc {}, sstatus, {}` | `csrrs x0, sstatus, {}` |

尽管底层指令不同，但所有架构的实现都遵循相同的抽象：原子地保存中断状态并禁用中断，然后在稍后根据保存的状态精确地恢复。