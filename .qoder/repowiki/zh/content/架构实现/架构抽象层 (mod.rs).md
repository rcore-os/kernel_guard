# 架构抽象层 (mod.rs)

<cite>
**本文档引用文件**  
- [mod.rs](file://src/arch/mod.rs)
- [x86.rs](file://src/arch/x86.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [lib.rs](file://src/lib.rs)
- [Cargo.toml](file://Cargo.toml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介

本技术文档深入分析 `kernel_guard` 内核库中 `arch` 模块的抽象层设计，重点阐述其如何通过条件编译实现跨平台中断控制。该模块为操作系统内核提供关键的临界区保护机制，确保在多线程或中断环境下对共享资源的安全访问。

`arch` 抽象层的核心在于 `mod.rs` 文件，它利用 Rust 的 `cfg_if!` 宏和目标三元组（target triple）信息，在编译时精确选择与当前 CPU 架构匹配的底层实现。这种设计使得上层代码能够通过统一的接口 `local_irq_save_and_disable` 和 `local_irq_restore` 来管理本地中断，而无需关心底层硬件差异，从而实现了高度可移植的内核组件。

## 项目结构

`arch` 模块采用清晰的分层结构，将通用接口与特定架构的实现分离。

```mermaid
graph TB
subgraph "src/arch"
mod[mod.rs<br/>条件编译入口]
x86[x86.rs<br/>x86/x86_64 实现]
riscv[riscv.rs<br/>RISC-V 实现]
aarch64[aarch64.rs<br/>AArch64 实现]
end
lib[src/lib.rs<br/>公共API与守卫类型]
mod --> x86
mod --> riscv
mod --> aarch64
lib --> mod
style mod fill:#e1f5fe,stroke:#039be5
style x86 fill:#f3e5f5,stroke:#8e24aa
style riscv fill:#f3e5f5,stroke:#8e24aa
style aarch64 fill:#f3e5f5,stroke:#8e24aa
style lib fill:#e8f5e8,stroke:#43a047
```

**Diagram sources**
- [mod.rs](file://src/arch/mod.rs)
- [x86.rs](file://src/arch/x86.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [lib.rs](file://src/lib.rs)

**Section sources**
- [mod.rs](file://src/arch/mod.rs)
- [lib.rs](file://src/lib.rs)

## 核心组件

`arch` 模块的核心功能是为不同 CPU 架构提供一致的中断保存与恢复接口。其主要组件包括：
- **`mod.rs`**: 条件编译的中枢，根据 `target_arch` 配置项决定导入哪个具体架构的模块。
- **`x86.rs`, `riscv.rs`, `aarch64.rs`**: 分别针对 x86、RISC-V 和 AArch64 架构的汇编级实现，直接操作处理器的标志寄存器以禁用/启用中断。
- **`lib.rs` 中的 `IrqSave` 守卫**: 利用 `arch` 模块提供的接口，实现基于 RAII（Resource Acquisition Is Initialization）模式的临界区保护。

这些组件共同协作，确保了在不支持抢占式调度的系统（`target_os = "none"`）中，能够安全地执行需要屏蔽中断的关键代码段。

**Section sources**
- [mod.rs](file://src/arch/mod.rs)
- [x86.rs](file://src/arch/x86.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [lib.rs](file://src/lib.rs)

## 架构概述

整个 `arch` 抽象层的设计遵循“编译时多态”原则，避免了任何运行时的分支判断开销。其工作流程如下：

```mermaid
sequenceDiagram
participant Compiler as 编译器
participant ModRs as arch/mod.rs
participant X86Impl as arch/x86.rs
participant RISCVImpl as arch/riscv.rs
participant AArch64Impl as arch/aarch64.rs
participant LibRs as lib.rs
participant UserCode as 用户代码
Compiler->>ModRs : 编译 (target_arch=x86_64)
ModRs->>ModRs : 执行 cfg_if! 宏
alt target_arch 匹配 x86/x86_64
ModRs->>X86Impl : 导入 x86 模块
ModRs->>ModRs : pub use self : : x86 : : *;
else target_arch 匹配 riscv32/riscv64
ModRs->>RISCVImpl : 导入 riscv 模块
ModRs->>ModRs : pub use self : : riscv : : *;
else target_arch 匹配 aarch64
ModRs->>AArch64Impl : 导入 aarch64 模块
ModRs->>ModRs : pub use self : : aarch64 : : *;
end
LibRs->>ModRs : 调用 local_irq_save_and_disable()
ModRs->>X86Impl : 调用 x86 : : local_irq_save_and_disable()
X86Impl-->>LibRs : 返回中断状态标志
UserCode->>LibRs : 创建 IrqSave 守卫
UserCode->>UserCode : 执行临界区代码
UserCode->>LibRs : 守卫析构
LibRs->>ModRs : 调用 local_irq_restore(flags)
ModRs->>X86Impl : 调用 x86 : : local_irq_restore(flags)
```

**Diagram sources**
- [mod.rs](file://src/arch/mod.rs)
- [x86.rs](file://src/arch/x86.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [lib.rs](file://src/lib.rs)

## 详细组件分析

### mod.rs 条件编译机制分析

`mod.rs` 是整个架构抽象层的入口点，其核心是 `cfg_if!` 宏的使用。

```rust
cfg_if::cfg_if! {
    if #[cfg(any(target_arch = "x86", target_arch = "x86_64"))] {
        mod x86;
        pub use self::x86::*;
    } else if #[cfg(any(target_arch = "riscv32", target_arch = "riscv64"))] {
        mod riscv;
        pub use self::riscv::*;
    } else if #[cfg(target_arch = "aarch64")] {
        mod aarch64;
        pub use self::aarch64::*;
    }
}
```

此代码片段展示了如何根据编译目标的架构 (`target_arch`) 动态地包含不同的子模块。当编译器处理此文件时，会检查当前的配置。例如，如果目标是 `x86_64-apple-darwin`，则第一个条件为真，`x86` 模块会被编译并公开其所有内容。这保证了最终生成的二进制文件只包含与目标平台相关的代码，实现了零成本的抽象。

**Section sources**
- [mod.rs](file://src/arch/mod.rs#L1-L14)

### 各架构底层实现分析

#### x86 架构实现 (x86.rs)

x86 架构通过操作 EFLAGS/RFLAGS 寄存器中的中断标志位（IF bit）来控制中断。

```mermaid
flowchart TD
Start([开始]) --> SaveAndDisable["save_and_disable:<br/>pushf; pop flags;<br/>cli"]
SaveAndDisable --> ReturnFlags["返回旧的 IF 位状态"]
ReturnFlags --> End([结束])
Restore["restore:<br/>if flags != 0<br/>sti<br/>else<br/>cli"] --> End
```

**Diagram sources**
- [x86.rs](file://src/arch/x86.rs#L1-L20)

**Section sources**
- [x86.rs](file://src/arch/x86.rs#L1-L20)

#### RISC-V 架构实现 (riscv.rs)

RISC-V 架构使用 `sstatus` CSR（Control and Status Register）中的 SIE 位来管理中断。

```mermaid
flowchart TD
Start([开始]) --> SaveAndDisable["save_and_disable:<br/>csrrc flags, sstatus, SIE_BIT"]
SaveAndDisable --> ReturnFlags["返回旧的 SIE 位状态"]
ReturnFlags --> End([结束])
Restore["restore:<br/>csrrs x0, sstatus, flags"] --> End
```

**Diagram sources**
- [riscv.rs](file://src/arch/riscv.rs#L1-L18)

**Section sources**
- [riscv.rs](file://src/arch/riscv.rs#L1-L18)

#### AArch64 架构实现 (aarch64.rs)

AArch64 架构通过 `DAIF` 寄存器来屏蔽中断、调试异常等。

```mermaid
flowchart TD
Start([开始]) --> SaveAndDisable["save_and_disable:<br/>mrs flags, daif;<br/>msr daifset, #2"]
SaveAndDisable --> ReturnFlags["返回完整的 DAIF 状态"]
ReturnFlags --> End([结束])
Restore["restore:<br/>msr daif, flags"] --> End
```

**Diagram sources**
- [aarch64.rs](file://src/arch/aarch64.rs#L1-L14)

**Section sources**
- [aarch64.rs](file://src/arch/aarch64.rs#L1-L14)

## 依赖分析

`arch` 模块的依赖关系简洁明了，体现了低耦合的设计思想。

```mermaid
erDiagram
MOD_RS["mod.rs"] ||--o{ X86_RS : "条件导入"
MOD_RS ||--o{ RISCV_RS : "条件导入"
MOD_RS ||--o{ AARCH64_RS : "条件导入"
LIB_RS["lib.rs"] }|--|| MOD_RS : "调用"
CARGO_TOML["Cargo.toml"] }|--|| MOD_RS : "声明依赖"
MOD_RS["mod.rs"] {
string cfg_if宏
string target_arch配置
}
X86_RS["x86.rs"] {
string pushf/pop/cli指令
string IF_BIT常量
}
RISCV_RS["riscv.rs"] {
string csrrc/csrrs指令
string SIE_BIT常量
}
AARCH64_RS["aarch64.rs"] {
string mrs/msr指令
string daif寄存器
}
LIB_RS["lib.rs"] {
string BaseGuard trait
string IrqSave struct
}
CARGO_TOML["Cargo.toml"] {
string cfg-if = "1.0"
string crate_interface = "0.1"
}
```

**Diagram sources**
- [mod.rs](file://src/arch/mod.rs)
- [x86.rs](file://src/arch/x86.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [lib.rs](file://src/lib.rs)
- [Cargo.toml](file://Cargo.toml)

**Section sources**
- [mod.rs](file://src