# 本地中断请求（IRQ）屏蔽

<cite>
**本文档引用文件**
- [lib.rs](file://src/lib.rs)
- [x86.rs](file://src/arch/x86.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 引言

`kernel_guard` 是一个用于在内核中创建临界区的 RAII（Resource Acquisition Is Initialization）包装器库，通过禁用本地中断或内核抢占来确保关键代码段的原子性执行。该机制对于实现自旋锁等同步原语至关重要，能够有效防止竞态条件并维护内核稳定性。

本技术文档将深入解析 `IrqSave` 守卫如何利用特定于架构的底层指令保存并禁用当前 CPU 的中断使能标志，并探讨其对中断延迟、嵌套处理和上下文切换的影响。同时，结合 x86、RISC-V 和 AArch64 架构的具体实现，展示寄存器操作逻辑与状态恢复机制。

## 项目结构

该项目采用模块化设计，清晰地分离了通用逻辑与架构特定实现：

```
.
├── src
│   ├── arch
│   │   ├── aarch64.rs      # AArch64 架构特定实现
│   │   ├── mod.rs          # 架构模块声明
│   │   ├── riscv.rs        # RISC-V 架构特定实现
│   │   └── x86.rs          # x86 架构特定实现
│   └── lib.rs              # 核心接口与通用守卫逻辑
├── Cargo.toml              # 项目元数据与依赖管理
└── README.md               # 项目说明与使用示例
```

这种组织方式使得核心抽象（如 `BaseGuard` trait）与平台相关的细节（如 `local_irq_save_and_disable` 函数）解耦，便于跨多种硬件架构复用代码。

```mermaid
graph TB
subgraph "源码目录"
Lib[lib.rs<br/>核心逻辑]
Arch[arch/]
subgraph "架构实现"
X86[x86.rs]
RISCV[riscv.rs]
AARCH64[aarch64.rs]
end
end
Lib --> Arch : 调用
X86 --> Lib
RISCV --> Lib
AARCH64 --> Lib
style Lib fill:#f9f,stroke:#333
style Arch fill:#bbf,stroke:#333
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L1-L239)
- [x86.rs](file://src/arch/x86.rs#L1-L20)
- [riscv.rs](file://src/arch/riscv.rs#L1-L18)
- [aarch64.rs](file://src/arch/aarch64.rs#L1-L14)

**Section sources**
- [lib.rs](file://src/lib.rs#L1-L239)
- [arch](file://src/arch/)

## 核心组件

`kernel_guard` 库的核心在于提供一组基于 RAII 模式的守卫类型，它们在构造时自动禁用中断或抢占，在析构时恢复原始状态。主要组件包括：

- **`IrqSave`**: 禁用并保存本地中断状态。
- **`NoPreempt`**: 禁用内核抢占（需启用 `preempt` 特性）。
- **`NoPreemptIrqSave`**: 同时禁用抢占和中断。
- **`NoOp`**: 在非内核环境下的空操作占位符。

这些守卫均实现了统一的 `BaseGuard` trait，保证了行为的一致性和可扩展性。

**Section sources**
- [lib.rs](file://src/lib.rs#L100-L200)

## 架构概述

整个系统的运行依赖于 `lib.rs` 中定义的高层抽象与各架构文件中实现的底层汇编指令之间的协作。当用户创建一个 `IrqSave` 实例时，控制流会调用架构特定的 `local_irq_save_and_disable()` 函数，该函数直接读取并修改 CPU 的状态寄存器以屏蔽中断。

```mermaid
sequenceDiagram
participant User as "用户代码"
participant Guard as "IrqSave守卫"
participant Arch as "架构特定实现"
User->>Guard : 创建 IrqSave : : new()
Guard->>Arch : 调用 local_irq_save_and_disable()
Arch-->>Guard : 返回旧的中断标志
Guard->>User : 守卫构造完成，进入临界区
User->>User : 执行关键操作...
User->>Guard : 守卫超出作用域(drop)
Guard->>Arch : 调用 local_irq_restore(旧标志)
Arch-->>Guard : 恢复中断状态
Guard-->>User : 临界区结束
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L150-L180)
- [x86.rs](file://src/arch/x86.rs#L10-L15)
- [riscv.rs](file://src/arch/riscv.rs#L10-L15)
- [aarch64.rs](file://src/arch/aarch64.rs#L5-L10)

## 详细组件分析

### IrqSave 守卫机制分析

`IrqSave` 结构体是实现中断屏蔽的关键组件。它遵循 RAII 原则，在初始化时调用 `acquire()` 方法获取并禁用中断，在析构时通过 `release()` 方法恢复先前的状态。

#### 类图表示

```mermaid
classDiagram
class BaseGuard {
<<trait>>
+type State
+acquire() State
+release(State)
}
class IrqSave {
-state : usize
+new() IrqSave
}
BaseGuard <|-- IrqSave : 实现
note right of IrqSave
State 为 usize 类型，
存储中断使能标志的原始值。
end note
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L80-L100)

#### 初始化流程

当调用 `IrqSave::new()` 时，实际执行的是 `BaseGuard::acquire()`，进而触发架构特定的 `local_irq_save_and_disable()` 函数。此函数不仅禁用了中断，还返回了包含中断使能位的完整状态快照。

#### 析构恢复流程

在 `IrqSave` 被释放时，`Drop` trait 被调用，最终执行 `local_irq_restore(state)`，根据保存的状态重新设置中断使能位，从而精确恢复系统状态。

**Section sources**
- [lib.rs](file://src/lib.rs#L150-L180)

### 架构特定实现对比

不同架构通过各自的状态寄存器和指令集实现中断屏蔽，但接口保持一致。

#### x86 架构实现

x86 使用 EFLAGS/RFLAGS 寄存器中的第 9 位（IF 位）控制外部中断。`local_irq_save_and_disable()` 使用 `pushf; pop` 获取当前标志，并用 `cli` 指令清除 IF 位。恢复时根据保存的值选择 `sti` 或 `cli`。

```mermaid
flowchart TD
Start([开始]) --> SaveFlags["pushf; pop → flags"]
SaveFlags --> ClearIF["cli (清除 IF 位)"]
ClearIF --> ExtractIF["flags & IF_BIT"]
ExtractIF --> Return["返回旧 IF 状态"]
Return --> End([结束])
```

**Diagram sources**
- [x86.rs](file://src/arch/x86.rs#L10-L15)

#### RISC-V 架构实现

RISC-V 利用 `sstatus` 寄存器的 SIE 位（Supervisor Interrupt Enable）。`csrrc` 指令原子性地读取并清除 SIE 位，实现禁用；`csrrs` 则根据传入的旧值恢复 SIE 位。

```mermaid
flowchart TD
StartRISC([开始]) --> ReadClear["csrrc flags, sstatus, SIE_BIT"]
ReadClear --> MaskSIE["flags & SIE_BIT"]
MaskSIE --> ReturnRISC["返回旧 SIE 状态"]
ReturnRISC --> EndRISC([结束])
```

**Diagram sources**
- [riscv.rs](file://src/arch/riscv.rs#L10-L15)

#### AArch64 架构实现

AArch64 通过 `daif` 寄存器统一管理中断标志。`mrs` 指令读取 DAIF 值后，立即使用 `msr daifset, #2` 设置 I 位（IRQ mask），从而屏蔽中断。恢复时直接写回原始的 `daif` 值。

```mermaid
flowchart TD
StartAA64([开始]) --> ReadDAIF["mrs flags, daif"]
ReadDAIF --> SetIMask["msr daifset, #2"]
SetIMask --> ReturnAA64["返回旧 DAIF 状态"]
ReturnAA64 --> EndAA64([结束])
```

**Diagram sources**
- [aarch64.rs](file://src/arch/aarch64.rs#L5-L10)

## 依赖分析

`kernel_guard` 的功能依赖于几个关键的外部 crate 和语言特性：

```mermaid
graph LR
    KernelGuard[kernel_guard] --> CfgIf[cfg-if]
    KernelGuard --> CrateInterface[crate_interface]
    KernelGuard --> Core[core]
   