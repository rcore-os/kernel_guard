# AArch64 架构实现

<cite>
**本文档引用的文件**  
- [aarch64.rs](file://src/arch/aarch64.rs)
- [mod.rs](file://src/arch/mod.rs)
- [lib.rs](file://src/lib.rs)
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
本文档深入探讨AArch64架构中PSTATE寄存器DAIF字段的控制机制，重点分析`aarch64.rs`中如何通过MSR和MRS指令操作PSTATE的DAIF（Debug, Asynchronous FIQ, IRQ, SError interrupt）位来实现本地中断的禁用与恢复。文档将详细说明`local_irq_save_and_disable`函数如何原子地读取当前DAIF状态并屏蔽IRQ，而`local_irq_restore`则精确还原原有中断使能状态。同时，还将讨论该实现在异常级别切换中的透明性保障、虚拟化环境下的潜在影响，并结合内存屏障语义分析其与数据一致性的关系。

## 项目结构
本项目采用模块化设计，按目标架构组织底层中断控制逻辑。主目录下包含`src`源码目录，其中`arch`子目录分别实现了针对x86、RISC-V和AArch64架构的本地中断管理接口。`aarch64.rs`文件专用于AArch64平台，提供对PSTATE寄存器的操作支持。

```mermaid
graph TB
src[src/] --> arch[arch/]
arch --> aarch64[aarch64.rs]
arch --> riscv[riscv.rs]
arch --> x86[x86.rs]
arch --> mod[mod.rs]
src --> lib[lib.rs]
```

**图示来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L0-L13)
- [mod.rs](file://src/arch/mod.rs#L0-L13)
- [lib.rs](file://src/lib.rs#L0-L239)

**本节来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L0-L13)
- [mod.rs](file://src/arch/mod.rs#L0-L13)

## 核心组件
`aarch64.rs`中的两个核心函数`local_irq_save_and_disable`和`local_irq_restore`构成了AArch64平台上中断控制的基础。前者通过内联汇编执行`mrs`和`msr daifset`指令，原子性地保存当前DAIF状态并关闭IRQ；后者使用`msr daif`指令将先前保存的状态完整恢复，确保中断上下文的完整性。

**本节来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L5-L13)

## 架构概述
整个`kernel_guard`库基于RAII（资源获取即初始化）模式构建，利用Rust的生命周期管理自动维护临界区。在AArch64平台上，`IrqSave`等守卫类型通过调用`arch`模块导出的`local_irq_save_and_disable`和`local_irq_restore`完成实际的中断控制，实现了跨架构抽象与底层硬件操作的解耦。

```mermaid
classDiagram
class BaseGuard {
<<trait>>
+acquire() State
+release(state : State)
}
class IrqSave {
-state : usize
}
class NoPreempt {
}
class NoPreemptIrqSave {
-state : usize
}
BaseGuard <|-- IrqSave
BaseGuard <|-- NoPreempt
BaseGuard <|-- NoPreemptIrqSave
IrqSave --> "calls" local_irq_save_and_disable : "on acquire"
IrqSave --> "calls" local_irq_restore : "on release"
```

**图示来源**
- [lib.rs](file://src/lib.rs#L74-L77)
- [aarch64.rs](file://src/arch/aarch64.rs#L5-L13)

## 详细组件分析

### DAIF 控制机制分析
AArch64的PSTATE寄存器中的DAIF位域分别控制四种异步异常的屏蔽状态。`local_irq_save_and_disable`函数的关键在于其原子性：单条汇编语句中先用`mrs`读取`daif`值，再用`msr daifset, #2`设置I位（IRQ屏蔽），中间无其他指令插入，从而避免了竞态条件。

#### 汇编指令流图
```mermaid
flowchart LR
Start([开始]) --> ReadDAIF["MRS reg, daif<br/>读取当前DAIF状态"]
ReadDAIF --> MaskIRQ["MSR daifset, #2<br/>设置I位屏蔽IRQ"]
MaskIRQ --> ReturnFlags["返回原始DAIF值"]
ReturnFlags --> End([结束])
```

**图示来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L6-L8)

#### 状态恢复流程
```mermaid
sequenceDiagram
participant Guard as IrqSave守卫
participant Arch as arch : : local_irq_restore
participant CPU as AArch64 CPU
Guard->>Arch : 调用restore_local_irqs(flags)
Arch->>CPU : MSR daif, flags
CPU-->>Arch : 完成状态恢复
Arch-->>Guard : 返回
```

**图示来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L11-L13)
- [lib.rs](file://src/lib.rs#L143-L145)

**本节来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L5-L13)

### 概念概览
该实现通过简洁高效的汇编指令直接操作处理器状态，避免了系统调用开销，在保证正确性的同时实现了极低的中断延迟。这种设计特别适用于操作系统内核等对实时性和可靠性要求极高的场景。

```mermaid
graph TD
A[进入临界区] --> B[保存并禁用IRQ]
B --> C[执行关键代码]
C --> D[恢复IRQ状态]
D --> E[退出临界区]
```

## 依赖分析
`aarch64.rs`作为平台特定实现，被`arch/mod.rs`通过条件编译选择性地公开给上层模块。`lib.rs`中的通用守卫类型依赖于这些平台抽象接口，形成清晰的分层架构。

```mermaid
graph LR
aarch64_rs[aarch64.rs] --> mod_rs[mod.rs]
mod_rs --> lib_rs[lib.rs]
lib_rs --> user_code[用户代码]
```

**图示来源**
- [mod.rs](file://src/arch/mod.rs#L0-L13)
- [lib.rs](file://src/lib.rs#L70-L71)

**本节来源**
- [mod.rs](file://src/arch/mod.rs#L0-L13)
- [lib.rs](file://src/lib.rs#L70-L71)

## 性能考量
由于直接使用内联汇编操作PSTATE寄存器，该实现具有极高的执行效率。`mrs`和`msr`指令均为微秒级甚至更低延迟的操作，且无需陷入更高特权级，非常适合频繁使用的临界区保护。相比其他架构（如x86需`pushf/popf/cli`多条指令），AArch64的`daifset`/`daifclr`提供了更精细的控制能力。

## 故障排除指南
若发现中断未正确恢复，应检查：
1. 是否存在栈溢出导致`flags`变量被破坏；
2. 是否在中断禁用期间发生异常且未妥善处理；
3. 多核环境下是否误用了本地中断控制代替全局同步机制。

**本节来源**
- [aarch64.rs](file://src/arch/aarch64.rs#L11-L13)
- [lib.rs](file://src/lib.rs#L143-L145)

## 结论
`kernel_guard`库在AArch64平台上的实现充分利用了ARMv8架构特性，通过精炼的汇编代码实现了高效可靠的本地中断控制。其设计不仅满足了内核同步的基本需求，还为构建更复杂的并发控制原语提供了坚实基础。未来可进一步结合内存屏障指令优化数据一致性保证。