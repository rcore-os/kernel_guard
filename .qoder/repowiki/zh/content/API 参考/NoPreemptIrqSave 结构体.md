<cite>
**本文档中引用的文件**
- [lib.rs](file://src/lib.rs)
- [arch/aarch64.rs](file://src/arch/aarch64.rs)
- [arch/riscv.rs](file://src/arch/riscv.rs)
- [arch/x86.rs](file://src/arch/x86.rs)
</cite>

# NoPreemptIrqSave 结构体

## 目录
1. [简介](#简介)
2. [核心功能与设计原理](#核心功能与设计原理)
3. [构造函数 new() 执行流程](#构造函数-new-执行流程)
4. [Drop 时的恢复顺序](#drop-时的恢复顺序)
5. [内部状态详解](#内部状态详解)
6. [嵌套保护的必要性场景](#嵌套保护的必要性场景)
7. [性能开销与使用建议](#性能开销与使用建议)
8. [降级行为分析](#降级行为分析)
9. [嵌套守卫使用警告](#嵌套守卫使用警告)

## 简介

`NoPreemptIrqSave` 是一个用于内核临界区保护的复合型 RAII 守卫结构体。它通过同时禁用内核抢占和本地中断，为最高安全等级的操作提供原子性保障。该结构体的设计遵循“后进先出”原则，在进入临界区时先禁用抢占再关闭中断，退出时则先恢复中断再启用抢占，以避免竞态条件。

**Section sources**
- [lib.rs](file://src/lib.rs#L90-L92)

## 核心功能与设计原理

`NoPreemptIrqSave` 的核心功能是创建一个既禁止任务切换又屏蔽硬件中断的临界区。这种双重保护机制对于修改调度器内部数据结构、访问共享硬件寄存器或执行不可中断的关键路径至关重要。其设计基于 `BaseGuard` 特性，利用 Rust 的所有权系统确保资源在作用域结束时自动释放。

该结构体本质上是一个包含 `usize` 类型字段的元组结构体，用于保存中断控制器的状态标志。所有操作均以内联方式实现，最小化运行时开销，并依赖于架构特定的汇编指令来直接操作 CPU 的中断使能位。

```mermaid
classDiagram
class BaseGuard {
<<trait>>
+type State
+acquire() State
+release(state State)
}
class NoPreemptIrqSave {
-state : usize
+new() Self
}
BaseGuard <|-- NoPreemptIrqSave : 实现
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L33-L36)
- [lib.rs](file://src/lib.rs#L149-L198)

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L198)

## 构造函数 new() 执行流程

`new()` 构造函数的执行顺序严格遵循安全优先原则：

1. **条件性禁用抢占**：若启用了 `preempt` 功能特性，则调用 `KernelGuardIf::disable_preempt()` 接口禁用内核抢占。此步骤依赖于外部 crate 提供的具体实现。
2. **原子性保存并关闭中断**：调用 `local_irq_save_and_disable()` 函数，该函数在单条汇编指令中完成读取当前中断状态并立即屏蔽中断的操作，防止在此期间发生中断。

这一顺序确保了在关闭中断前，系统不会因抢占而被调度出去，从而维护了整个禁用过程的原子性。

```mermaid
sequenceDiagram
participant User as 用户代码
participant Guard as NoPreemptIrqSave : : new()
participant Preempt as KernelGuardIf
participant Arch as 架构层
User->>Guard : 调用 new()
alt preempt feature 启用
Guard->>Preempt : disable_preempt()
end
Guard->>Arch : local_irq_save_and_disable()
Arch-->>Guard : 返回中断状态 flags
Guard-->>User : 返回守卫实例
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L194-L198)
- [lib.rs](file://src/lib.rs#L170-L175)

**Section sources**
- [lib.rs](file://src/lib.rs#L194-L198)

## Drop 时的恢复顺序

当 `NoPreemptIrqSave` 守卫离开作用域时，其 `Drop` 实现会按照“后进先出”的逆序恢复系统状态：

1. **恢复中断状态**：首先调用 `local_irq_restore(state)`，将之前保存的中断标志重新写回 CPU 的中断控制寄存器，精确恢复中断使能状态。
2. **条件性启用抢占**：随后，如果 `preempt` 功能已启用，则调用 `KernelGuardIf::enable_preempt()` 重新允许内核抢占。

此恢复顺序至关重要：若先启用抢占再恢复中断，可能导致在中断仍被屏蔽时发生任务切换，进而引发死锁或数据不一致。逆序操作保证了系统的稳定性和可预测性。

```mermaid
sequenceDiagram
participant Guard as NoPreemptIrqSave : : drop()
participant Arch as 架构层
participant Preempt as KernelGuardIf
participant User as 临界区外代码
User->>Guard : 守卫作用域结束
Guard->>Arch : local_irq_restore(flags)
Arch-->>Guard : 中断恢复完成
alt preempt feature 启用
Guard->>Preempt : enable_preempt()
end
Guard-->>User : 守卫销毁
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L198-L202)
- [lib.rs](file://src/lib.rs#L176-L181)

**Section sources**
- [lib.rs](file://src/lib.rs#L198-L202)

## 内部状态详解

`NoPreemptIrqSave` 结构体内部持有的 `usize` 状态变量（即元组的第一个元素）**仅代表本地中断的保存状态**，并不包含任何关于抢占状态的信息。

- 在 `aarch64` 架构中，该值保存的是 `DAIF` 寄存器的原始内容，其中 `I` 位表示 IRQ 使能状态。
- 在 `riscv` 架构中，该值仅提取并保存 `sstatus` 寄存器中的 `SIE` (Supervisor Interrupt Enable) 位。
- 在 `x86` 架构中，该值保存的是 EFLAGS/RFLAGS 寄存器中的 `IF` (Interrupt Flag) 位。

抢占状态的管理完全由 `KernelGuardIf` 接口负责，`NoPreemptIrqSave` 本身不追踪该状态。这种设计分离了不同层级的关注点，提高了模块的清晰度和可维护性。

**Section sources**
- [arch/aarch64.rs](file://src/arch/aarch64.rs#L5-L8)
- [arch/riscv.rs](file://src/arch/riscv.rs#L7-L10)
- [arch/x86.rs](file://src/arch/x86.rs#L7-L10)

## 嵌套保护的必要性场景

`NoPreemptIrqSave` 的复合保护机制在以下关键场景中不可或缺：

- **调度器数据结构修改**：当更新就绪队列、进程控制块（PCB）链表或其他调度相关数据时，必须同时防止被其他进程抢占和被硬件中断打断，否则会导致严重的数据竞争和不一致。
- **低级同步原语实现**：自旋锁、信号量等底层同步机制的内部操作需要绝对的原子性，`NoPreemptIrqSave` 提供了实现此类原语所需的最高等级保护。
- **非原子多步硬件操作**：对某些不支持原子读-修改-写的硬件寄存器进行配置时，需确保整个操作序列不被中断或抢占。

这些场景要求操作的完全隔离性，单一的禁用抢占或屏蔽中断都无法满足需求。

**Section sources**
- [lib.rs](file://src/lib.rs#L85-L89)

## 性能开销与使用建议

由于 `NoPreemptIrqSave` 同时禁用了系统响应中断和任务调度的能力，其带来的性能开销显著：

- **中断延迟增加**：在临界区内发生的任何硬件事件（如定时器、网络包到达）都将被延迟处理，直到中断恢复。
- **系统响应性下降**：禁用抢占意味着高优先级任务无法及时获得 CPU，影响整体系统的实时性。

因此，强烈建议：
- 将临界区内的代码保持尽可能短小精悍。
- 避免在临界区内进行复杂计算或调用可能阻塞的函数。
- 仅在确实需要双重保护的场景下使用，优先考虑更轻量级的 `IrqSave` 或 `NoPreempt`。

## 降级行为分析

`NoPreemptIrqSave` 的行为会根据编译目标和功能特性动态调整：

- **`preempt` feature 未启用**：`disable_preempt` 和 `enable_preempt` 的调用变为无操作（no-op），此时 `NoPreemptIrqSave` 的行为等同于 `IrqSave`，仅负责中断的保存与恢复。
- **非内核目标平台（如用户模式应用）**：通过 `cfg_if!` 宏，`NoPreemptIrqSave` 被定义为 `NoOp` 类型的别名，所有操作均不产生任何实际效果。这使得同一代码库可以在用户模式测试环境中无缝编译和运行。

这种条件编译策略确保了代码的灵活性和可移植性，同时避免了在不支持的平台上出现未定义行为。

```mermaid
flowchart TD
Start([开始]) --> CheckTarget["检查 target_os"]
CheckTarget --> |target_os = \"none\"| CheckFeature["检查 preempt feature"]
CheckTarget --> |其他| DefineAsNoOp["定义为 NoOp"]
CheckFeature --> |启用| FullFunction["完整功能: 禁用抢占+中断"]
CheckFeature --> |未启用| IrqOnly["仅中断保护"]
DefineAsNoOp --> End([结束])
FullFunction --> End
IrqOnly --> End
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L33-L92)
- [lib.rs](file://src/lib.rs#L149-L198)

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L92)

## 嵌套守卫使用警告

虽然 Rust 的类型系统允许嵌套创建多个 `NoPreemptIrqSave` 守卫，但这种做法存在风险：

- **重复禁用/启用**：内层守卫会再次尝试禁用中断和抢占，尽管大多数架构的指令对此是幂等的，但这是一种不必要的开销。
- **状态错乱风险**：如果手动管理而非依赖 `Drop`，错误的恢复顺序（如先恢复抢占）可能导致竞态。
- **逻辑混淆**：深层嵌套会使代码意图变得模糊，难以审查和维护。

最佳实践是避免显式嵌套。若逻辑上需要分层保护，应明确设计接口，确保每个临界区职责单一，长度可控。