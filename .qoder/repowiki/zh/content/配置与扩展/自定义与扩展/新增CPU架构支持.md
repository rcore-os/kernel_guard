# 新增CPU架构支持

<cite>
**本文档引用的文件**
- [main.go](file://src/lib.rs)
- [arch/mod.rs](file://src/arch/mod.rs)
- [arch/x86.rs](file://src/arch/x86.rs)
- [arch/riscv.rs](file://src/arch/riscv.rs)
- [arch/aarch64.rs](file://src/arch/aarch64.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本项目 `kernel_guard` 提供了用于在内核中实现自旋锁的 RAII 包装器，能够在临界区禁用本地中断或抢占。开发者可通过实现 `KernelGuardIf` 接口来为不同 CPU 架构提供底层支持。本文档旨在指导开发者如何为新 CPU 架构（如 MIPS 或 LoongArch）添加支持，包括创建架构特定文件、实现关键函数、注册新架构分支以及验证接口一致性。

## 项目结构
该项目采用模块化设计，将不同 CPU 架构的实现分离到独立的文件中，并通过条件编译机制进行选择。主要目录结构如下：

```
.
├── src
│   ├── arch
│   │   ├── aarch64.rs
│   │   ├── mod.rs
│   │   ├── riscv.rs
│   │   └── x86.rs
│   └── lib.rs
├── Cargo.toml
└── README.md
```

其中，`src/arch` 目录存放各 CPU 架构的实现文件，`mod.rs` 负责根据目标架构选择合适的模块并导出公共接口。

```mermaid
graph TB
subgraph "源码"
Lib[lib.rs]
Arch[arch/mod.rs]
X86[x86.rs]
RISCV[riscv.rs]
AARCH64[aarch64.rs]
end
Lib --> Arch
Arch --> X86
Arch --> RISCV
Arch --> AARCH64
```

**图示来源**
- [arch/mod.rs](file://src/arch/mod.rs#L1-L14)
- [lib.rs](file://src/lib.rs#L1-L240)

**本节来源**
- [arch/mod.rs](file://src/arch/mod.rs#L1-L14)
- [lib.rs](file://src/lib.rs#L1-L240)

## 核心组件
`kernel_guard` 的核心是围绕 `BaseGuard` trait 构建的一组 RAII 守卫类型，包括 `NoOp`、`IrqSave`、`NoPreempt` 和 `NoPreemptIrqSave`。这些守卫通过调用底层架构相关的 `local_irq_save_and_disable` 和 `local_irq_restore` 函数来管理中断状态。

**本节来源**
- [lib.rs](file://src/lib.rs#L80-L239)
- [arch/x86.rs](file://src/arch/x86.rs#L6-L19)

## 架构概述
系统通过 `cfg_if!` 宏在编译时根据目标架构选择对应的实现模块。所有架构必须实现两个关键函数：`local_irq_save_and_disable` 用于保存并禁用本地中断，`local_irq_restore` 用于恢复之前保存的中断状态。

```mermaid
graph TD
Start([编译时]) --> CheckArch{检查目标架构}
CheckArch --> |x86/x86_64| UseX86[使用 x86.rs]
CheckArch --> |riscv32/riscv64| UseRISCV[使用 riscv.rs]
CheckArch --> |aarch64| UseAARCH64[使用 aarch64.rs]
UseX86 --> Export[导出函数接口]
UseRISCV --> Export
UseAARCH64 --> Export
Export --> End([运行时调用])
```

**图示来源**
- [arch/mod.rs](file://src/arch/mod.rs#L2-L13)
- [lib.rs](file://src/lib.rs#L139-L145)

**本节来源**
- [arch/mod.rs](file://src/arch/mod.rs#L2-L13)
- [lib.rs](file://src/lib.rs#L139-L145)

## 详细组件分析

### 架构抽象层分析
每个架构文件需实现统一的中断控制接口，尽管具体寄存器和指令不同，但语义保持一致。

#### 对于对象导向的架构组件：
```mermaid
classDiagram
class ArchInterface {
<<trait>>
+local_irq_save_and_disable() usize
+local_irq_restore(flags : usize) void
}
class X86 {
-IF_BIT : usize
+local_irq_save_and_disable() usize
+local_irq_restore(flags : usize) void
}
class RISCV {
-SIE_BIT : usize
+local_irq_save_and_disable() usize
+local_irq_restore(flags : usize) void
}
class AARCH64 {
+local_irq_save_and_disable() usize
+local_irq_restore(flags : usize) void
}
ArchInterface <|-- X86
ArchInterface <|-- RISCV
ArchInterface <|-- AARCH64
```

**图示来源**
- [arch/x86.rs](file://src/arch/x86.rs#L6-L19)
- [arch/riscv.rs](file://src/arch/riscv.rs#L6-L14)
- [arch/aarch64.rs](file://src/arch/aarch64.rs#L3-L11)

#### 对于服务调用流程：
```mermaid
sequenceDiagram
participant Guard as IrqSave
participant Arch as arch : : local_irq_save_and_disable
participant ASM as 内联汇编
Guard->>Arch : acquire()
Arch->>ASM : 执行平台相关指令
ASM-->>Arch : 返回标志位
Arch-->>Guard : 返回状态
Guard->>Arch : release(state)
Arch->>ASM : 恢复标志位
ASM-->>Arch : 完成
Arch-->>Guard : 返回
```

**图示来源**
- [lib.rs](file://src/lib.rs#L139-L145)
- [arch/x86.rs](file://src/arch/x86.rs#L6-L13)

**本节来源**
- [arch/x86.rs](file://src/arch/x86.rs#L1-L20)
- [arch/riscv.rs](file://src/arch/riscv.rs#L1-L18)
- [arch/aarch64.rs](file://src/arch/aarch64.rs#L1-L14)

### 共性模式总结
已支持的架构（x86, RISC-V, AArch64）均遵循以下共性模式：
- 使用 `core::arch::asm` 进行内联汇编操作
- `local_irq_save_and_disable` 函数返回一个 `usize` 类型的状态标志
- 中断控制通过修改特定 CPU 状态寄存器完成
- 恢复操作精确还原原始状态

**本节来源**
- [arch/x86.rs](file://src/arch/x86.rs#L6-L19)
- [arch/riscv.rs](file://src/arch/riscv.rs#L6-L14)
- [arch/aarch64.rs](file://src/arch/aarch64.rs#L3-L11)

## 依赖分析
该项目依赖 `cfg-if` 和 `crate_interface` 两个外部 crate，分别用于条件编译和接口定义。内部模块间依赖清晰，`lib.rs` 依赖 `arch` 模块提供的平台相关实现。

```mermaid
graph LR
Lib[lib.rs] --> Arch[arch/mod.rs]
Arch --> X86[x86.rs]
Arch --> RISCV[riscv.rs]
Arch --> AARCH64[aarch64.rs]
Lib --> CrateInterface[crate_interface]
Lib --> CfgIf[cfg-if]
```

**图示来源**
- [Cargo.toml](file://Cargo.toml#L15-L19)
- [lib.rs](file://src/lib.rs#L83-L90)

**本节来源**
- [Cargo.toml](file://Cargo.toml#L15-L19)
- [lib.rs](file://src/lib.rs#L83-L90)

## 性能考虑
由于所有中断控制函数都标记为 `#[inline]`，编译器会在调用点直接展开代码，避免函数调用开销。内联汇编确保了最高效的硬件访问，适用于对延迟敏感的内核同步场景。

## 故障排除指南
若新架构支持未正确生效，请检查以下几点：
- 确保 `arch/mod.rs` 中的 `cfg_if!` 条件覆盖了新架构
- 验证 `local_irq_save_and_disable` 是否正确保存了中断使能状态
- 使用静态断言确保返回值大小与 `usize` 一致

**本节来源**
- [arch/mod.rs](file://src/arch/mod.rs#L2-L13)
- [arch/x86.rs](file://src/arch/x86.rs#L6-L19)

## 结论
为新 CPU 架构添加支持需要创建对应的 `.rs` 文件，实现标准接口，并在 `arch/mod.rs` 中注册。通过遵循现有架构的共性模式，可以确保接口一致性与可维护性。测试应重点验证中断状态的正确保存与恢复。