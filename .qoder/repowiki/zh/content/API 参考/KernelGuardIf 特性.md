# KernelGuardIf 特性

<cite>
**Referenced Files in This Document **  
- [lib.rs](file://src/lib.rs)
- [README.md](file://README.md)
- [arch/x86.rs](file://src/arch/x86.rs)
- [arch/riscv.rs](file://src/arch/riscv.rs)
- [arch/aarch64.rs](file://src/arch/aarch64.rs)
</cite>

## 目录
1. [简介](#简介)
2. [核心功能与设计原理](#核心功能与设计原理)
3. [API 参考：KernelGuardIf trait](#api-参考kernelguardif-trait)
4. [调用时机与执行流程](#调用时机与执行流程)
5. [抢占特性（preempt）的行为差异](#抢占特性preempt的行为差异)
6. [实现指南与代码示例](#实现指南与代码示例)
7. [安全性与调试建议](#安全性与调试建议)
8. [架构概览图](#架构概览图)

## 简介

`kernel_guard` 库提供了一组基于 RAII（Resource Acquisition Is Initialization）模式的守卫结构，用于在内核中创建临界区。这些临界区通过禁用本地中断（IRQs）或任务抢占来确保关键代码段的原子性执行，是实现自旋锁等同步原语的基础。

本文档的核心是 `KernelGuardIf` trait，它作为用户自定义内核抢占控制逻辑的扩展点。当启用 `preempt` 功能时，正确实现此 trait 至关重要。该库提供了多种守卫类型，如 `NoPreempt` 和 `NoPreemptIrqSave`，它们在进入和退出临界区时会调用 `KernelGuardIf` 中定义的方法来管理抢占状态。

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L36)
- [README.md](file://README.md#L0-L31)

## 核心功能与设计原理

`kernel_guard` 的核心设计理念是将资源管理与作用域生命周期绑定。当一个守卫对象（如 `NoPreempt`）被创建时，它会自动调用底层接口进入临界区；当该对象超出作用域并被销毁时，析构函数会自动调用相应接口退出临界区，从而保证了即使在发生异常的情况下也能安全地释放资源。

该库通过条件编译（`cfg_if!`）实现了跨平台支持。对于运行在裸机（`target_os = "none"`）或文档生成环境中的代码，它提供完整的中断和抢占控制功能；而对于用户态标准库应用，则所有守卫都退化为无操作（`NoOp`），因为用户态程序无法直接控制硬件中断或内核调度。

**Section sources**
- [lib.rs](file://src/lib.rs#L90-L147)
- [arch/mod.rs](file://src/arch/mod.rs#L0-L14)

## API 参考：KernelGuardIf trait

`KernelGuardIf` 是一个由 `crate_interface` 宏定义的接口 trait，要求用户在外部 crate 中提供具体实现。它是实现抢占式内核中任务调度控制的关键。

```rust
pub trait KernelGuardIf {
    fn enable_preempt();
    fn disable_preempt();
}
```

### disable_preempt()

**行为契约**：此函数必须在临界区开始前被调用，其职责是禁用当前 CPU 上的任务调度器，防止当前线程被其他高优先级任务抢占。

**调用时机**：由 `NoPreempt` 和 `NoPreemptIrqSave` 守卫的 `acquire()` 方法在进入临界区时调用。

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L36)
- [lib.rs](file://src/lib.rs#L154)

### enable_preempt()

**行为契约**：此函数必须在临界区结束后被调用，其职责是重新启用任务调度器，允许系统恢复正常的任务切换。

**调用时机**：由 `NoPreempt` 和 `NoPreemptIrqSave` 守卫的 `release()` 方法在离开临界区时调用。

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L35)
- [lib.rs](file://src/lib.rs#L159)

## 调用时机与执行流程

`KernelGuardIf` 的方法调用严格遵循 RAII 模式：

1.  **临界区开始**：
    *   当用户创建 `NoPreempt::new()` 或 `NoPreemptIrqSave::new()` 实例时。
    *   守卫的 `acquire()` 函数被调用。
    *   `acquire()` 内部首先调用 `KernelGuardIf::disable_preempt()` 来禁用抢占。
    *   对于 `NoPreemptIrqSave`，随后还会调用 `local_irq_save_and_disable()` 来禁用中断。

2.  **临界区结束**：
    *   当守卫对象超出作用域，其 `Drop` 实现被触发。
    *   守卫的 `release()` 函数被调用。
    *   对于 `NoPreemptIrqSave`，首先调用 `local_irq_restore()` 恢复中断状态。
    *   最后调用 `KernelGuardIf::enable_preempt()` 来重新启用抢占。

这种严格的调用顺序确保了抢占和中断状态的正确嵌套管理。

**Diagram sources **
- [lib.rs](file://src/lib.rs#L149-L177)

```mermaid
sequenceDiagram
participant User as "用户代码"
participant Guard as "NoPreempt/NoPreemptIrqSave"
participant Interface as "KernelGuardIf"
User->>Guard : NoPreempt : : new()
Guard->>Interface : disable_preempt()
Note over Guard,Interface : 临界区开始<br/>抢占已禁用
User->>User : 执行关键操作...
User->>Guard : guard.drop() (作用域结束)
Guard->>Interface : enable_preempt()
Note over Guard,Interface : 临界区结束<br/>抢占已启用
```

## 抢占特性（preempt）的行为差异

`kernel_guard` 库的行为高度依赖于 `preempt` feature 的启用状态。

### 当 `preempt` feature 启用时

*   `KernelGuardIf` trait 必须在外部 crate 中被实现。
*   `NoPreempt` 和 `NoPreemptIrqSave` 守卫会通过 `crate_interface::call_interface!` 宏实际调用用户提供的 `disable_preempt()` 和 `enable_preempt()` 实现。
*   这是抢占式内核的标准配置。

### 当 `preempt` feature 未启用时（默认）

*   `#[cfg(feature = "preempt")]` 编译标志为假。
*   所有对 `crate_interface::call_interface!(KernelGuardIf::...)` 的调用都会被编译器完全移除。
*   因此，`disable_preempt()` 和 `enable_preempt()` 的调用成为**空操作（no-op）**，系统会忽略所有的抢占控制请求。
*   在这种模式下，`NoPreempt` 守卫的行为与 `NoOp` 守卫相同。

这一设计使得库可以在非抢占式内核或用户态测试环境中无缝使用，而无需修改代码。

**Section sources**
- [lib.rs](file://src/lib.rs#L90-L198)
- [Cargo.toml](file://Cargo.toml#L10-L12)

## 实现指南与代码示例

要在您的内核 crate 中实现 `KernelGuardIf`，您需要使用 `crate_interface` 提供的宏。

### 步骤

1.  在您的 crate 中添加 `kernel_guard` 作为依赖，并启用 `preempt` feature。
2.  定义一个私有的结构体（通常为空结构体）来承载 trait 的实现。
3.  使用 `#[crate_interface::impl_interface]` 宏标记 `impl` 块。
4.  为 `enable_preempt` 和 `disable_preempt` 方法提供具体的、符合安全要求的实现。

### 代码示例

以下是如何在外部 crate 中正确实现 `KernelGuardIf` 的示例：

```rust
use kernel_guard::{KernelGuardIf, NoPreempt};

struct KernelGuardIfImpl; // 私有实现结构体

#[crate_interface::impl_interface]
impl KernelGuardIf for KernelGuardIfImpl {
    fn enable_preempt() {
        // 在此处实现重新启用抢占的具体逻辑
        // 例如，调用调度器的 unpark 或 unlock 函数
    }
    fn disable_preempt() {
        // 在此处实现禁用抢占的具体逻辑
        // 例如，调用调度器的 park 或 lock 函数
    }
}

// 使用示例
let guard = NoPreempt::new();
/* 
临界区开始

在此处执行不能被抢占的关键操作

临界区结束 */
drop(guard); // 显式或隐式调用 drop
```

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L58)
- [README.md](file://README.md#L33-L58)

## 安全性与调试建议

实现 `KernelGuardIf` 时，必须格外注意以下几点以避免系统级错误：

*   **避免死锁**：`disable_preempt()` 和 `enable_preempt()` 的实现必须是轻量级且不会阻塞的。如果 `disable_preempt()` 尝试获取一个可能已被持有的锁，或者自身可能引发调度，就会导致死锁。
*   **防止优先级反转**：虽然禁用抢占可以缓解优先级反转问题，但长时间持有临界区仍会影响系统的实时性。应尽量缩短临界区内的代码执行时间。
*   **嵌套调用处理**：内核代码可能会嵌套地创建多个 `NoPreempt` 守卫。您的实现应当能够正确处理这种情况，通常通过计数器来跟踪嵌套深度，确保只有最外层的 `enable_preempt()` 调用才会真正重新启用调度器。
*   **调试策略**：在开发阶段，强烈建议在 `disable_preempt()` 和 `enable_preempt()` 中加入日志记录（如打印调用栈或时间戳）。这有助于追踪临界区的执行情况，识别过长的临界区或潜在的嵌套问题。

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L36)
- [README.md](file://README.md#L0-L31)

## 架构概览图

下图展示了 `kernel_guard` 库的核心组件及其交互关系。

```mermaid
graph TD
subgraph "用户代码"
A["let guard = NoPreempt::new();"]
B["... 关键操作 ..."]
C["drop(guard);"]
end
subgraph "kernel_guard 库"
D[NoPreempt] --> E[BaseGuard];
F[NoPreemptIrqSave] --> E;
G[IrqSave] --> E;
H[NoOp] --> E;
E --> I["acquire()"];
E --> J["release(state)"];
I --> K{"preempt feature?"};
K -- 是 --> L["call_interface!(disable_preempt)"];
K -- 否 --> M["(no-op)"];
J --> N{"preempt feature?"};
N -- 是 --> O["call_interface!(enable_preempt)"];
N -- 否 --> P["(no-op)"];
end
subgraph "外部实现"
Q[KernelGuardIfImpl]
Q --> R["impl KernelGuardIf"];
R --> S["fn disable_preempt()"];
R --> T["fn enable_preempt()"];
end
L --> S
O --> T
style A fill:#f9f,stroke:#333
style B fill:#f9f,stroke:#333
style C fill:#f9f,stroke:#333
style Q fill:#bbf,stroke:#333
```

**Diagram sources **
- [lib.rs](file://src/lib.rs#L33-L36)
- [lib.rs](file://src/lib.rs#L149-L177)