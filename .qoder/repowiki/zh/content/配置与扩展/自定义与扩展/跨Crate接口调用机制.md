
# 跨Crate接口调用机制

<cite>
**本文档引用的文件**
- [lib.rs](file://src/lib.rs)
- [arch/mod.rs](file://src/arch/mod.rs)
- [arch/x86.rs](file://src/arch/x86.rs)
- [arch/riscv.rs](file://src/arch/riscv.rs)
- [arch/aarch64.rs](file://src/arch/aarch64.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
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
`kernel_guard` 是一个用于在内核中实现自旋锁的 RAII（资源获取即初始化）包装器库，能够在关键代码段期间禁用本地中断或抢占。该库通过 `crate_interface` 宏系统实现了跨 crate 的接口定义与实现解耦，允许用户在不同的 crate 中提供底层操作的具体实现。

本技术文档深入解析 `crate_interface` 在 `kernel_guard` 中的应用机制，包括编译时生成的桩函数、链接阶段的符号解析过程以及运行时调用路径。同时说明 `#[crate_interface::def_interface]` 和 `#[crate_interface::impl_interface]` 宏的工作原理，并指导开发者如何正确声明和实现 `KernelGuardIf` 接口以避免未解析符号或多重重定义错误。

## 项目结构
该项目采用典型的 Rust 库结构，包含源码目录 `src/`、配置文件 `Cargo.toml` 和说明文档 `README.md`。源码组织清晰，分为架构相关模块和通用逻辑部分。

```mermaid
graph TB
subgraph "Source Code"
lib[lib.rs]
arch[arch/]
modrs[mod.rs]
x86[x86.rs]
riscv[riscv.rs]
aarch64[aarch64.rs]
end
subgraph "Configuration & Docs"
cargo[Cargo.toml]
readme[README.md]
end
lib --> arch
arch --> modrs
modrs --> x86
modrs --> riscv
modrs --> aarch64
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L1-L20)
- [arch/mod.rs](file://src/arch/mod.rs#L1-L5)

**Section sources**
- [lib.rs](file://src/lib.rs#L1-L50)
- [Cargo.toml](file://Cargo.toml#L1-L10)

## 核心组件
`kernel_guard` 的核心在于其基于 trait 的接口抽象机制和对 `crate_interface` 宏系统的使用。主要组件包括：
- `KernelGuardIf`：由 `#[crate_interface::def_interface]` 定义的必须由用户实现的低级接口。
- 各种保护类型（如 `NoPreempt`, `IrqSave`）：实现了 `BaseGuard` trait 的结构体，用于管理关键区间的进入与退出。
- 架构特定的中断控制函数：位于 `arch/` 子模块中，针对不同 CPU 架构提供原子性的 IRQ 保存与恢复功能。

这些组件共同构成了一个灵活且可移植的关键区域管理系统。

**Section sources**
- [lib.rs](file://src/lib.rs#L59-L92)
- [lib.rs](file://src/lib.rs#L93-L147)

## 架构概述
整个系统的架构围绕着接口定义与实现分离的设计模式展开。`kernel_guard` crate 提供了接口定义和高层逻辑，而具体的实现则推迟到最终二进制文件链接时由另一个 crate 提供。

```mermaid
graph LR
A["用户 Crate<br>(实现 KernelGuardIf)"] -- 实现 --> B[KernelGuardIf Trait]
B -- 调用 --> C["编译时生成的桩函数"]
D["kernel_guard Crate"] -- 使用 --> B
D -- 包含 --> E[NoPreempt/IrqSave Guards]
E -- 调用 --> C
C -- 链接时解析 --> F["实际实现函数"]
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L59-L92)
- [lib.rs](file://src/lib.rs#L149-L198)

## 详细组件分析

### KernelGuardIf 接口定义与实现机制
`KernelGuardIf` 接口是整个系统的核心抽象，它定义了两个静态方法：`enable_preempt()` 和 `disable_preempt()`，分别用于启用和禁用内核抢占。

#### 接口定义
接口通过 `#[crate_interface::def_interface]` 宏进行定义。此宏在编译时生成必要的元数据和桩函数声明，为后续的跨 crate 实现打下基础。

```rust
#[crate_interface::def_interface]
pub trait KernelGuardIf {
    fn enable_preempt();
    fn disable_preempt();
}
```

上述代码会在编译过程中触发 `crate_interface` 过程宏，生成对应的外部符号声明（如 `extern "Rust"` 函数），并在链接阶段等待实际实现的绑定。

#### 接口实现
具体实现需在另一个 crate 中使用 `#[crate_interface::impl_interface]` 宏来完成：

```rust
struct KernelGuardIfImpl;

#[crate_interface::impl_interface]
impl KernelGuardIf for KernelGuardIfImpl {
    fn enable_preempt() { /* 实际实现 */ }
    fn disable_preempt() { /* 实际实现 */ }
}
```

该宏的作用是在当前 crate 中生成具有特定命名约定和链接属性的实际函数体，并确保它们能被正确导出并供 `kernel_guard` 使用。

#### 编译与链接流程
1. **编译阶段**：`kernel_guard` 编译时会生成对 `KernelGuardIf::disable_preempt` 和 `enable_preempt` 的外部引用（未解析符号）。
2. **实现编译**：用户 crate 编译时，`impl_interface` 宏生成对应函数的实现体，并标记为可被外部链接。
3. **链接阶段**：构建系统将多个 object 文件合并，将 `kernel_guard` 中的未解析符号链接到用户 crate 提供的实现上。
4. **运行时调用**：当 `NoPreempt::new()` 被调用时，内部通过 `crate_interface::call_interface!` 宏间接调用已链接的实现函数。

#### 调用路径示例
以 `NoPreempt::new()` 为例，其调用路径如下：

```mermaid
sequenceDiagram
participant User as "用户代码"
participant Guard as "NoPreempt"
participant CallMacro as "call_interface!"
participant ImplFunc as "KernelGuardIf : : disable_preempt"
User->>Guard : NoPreempt : : new()
Guard->>CallMacro : acquire()
CallMacro->>ImplFunc : call_interface!(disable_preempt)
ImplFunc-->>CallMacro : 返回
CallMacro-->>Guard : 继续构造
Guard-->>User : 返回 guard 实例
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L154-L159)
- [lib.rs](file://src/lib.rs#L33-L36)

**Section sources**
- [lib.rs](file://src/lib.rs#L59-L92)
- [lib.rs](file://src/lib.rs#L149-L198)

### 架构相关中断处理
`arch/` 模块提供了与平台相关的中断保存与恢复功能，支持 x86、RISC-V 和 AArch64 架构。

#### 功能对比表
| 架构 | 寄存器/标志位 | 保存函数 | 恢复函数 |
|------|-------------|---------|--------|
| x86/x86_64 | RFLAGS.IF (bit 9) | `local_irq_save_and_disable` | `local_irq_restore` |
| RISC-V | sstatus.SIE (bit 1) | `local_irq_save_and_disable` | `local_irq_restore` |
| AArch64 | DAIF.I (IRQ mask bit) | `local_irq_save_and_disable` | `local_irq_restore` |

所有架构均保证操作的原子性，即读取状态与禁用中断在一个不可分割的操作中完成。

#### 共同特征
- 均使用内联汇编 (`asm!`) 实现底层操作。
- 返回值为原始标志位状态，供后续恢复使用。
- 函数标记为 `#[inline]` 以减少调用开销。

**Section sources**
- [arch/x86.rs](file://src/arch/x86.rs#L1-L20)
- [arch/riscv.rs](file://src/arch/riscv.rs#L1-L18)
- [arch/aarch64.rs](file://src/arch/aarch64.rs#L1-L14)

## 依赖分析
`kernel_guard` 的依赖关系清晰明了，体现了最小化依赖原则。

```mermaid
graph TD
A[kernel_guard] --> B[crate_interface 0.1]
A --> C[cfg-if 1.0]
B --> D[Rust 标准库特性]
C --> D
```

其中：
- `crate_interface` 是实现跨 crate 接口调用的核心依赖，负责宏展开和符号生成。
- `cfg-if` 用于条件编译，区分目标环境（裸机 vs 用户态模拟）。

特别地，在非 `target_os = "none"` 环境下（如单元测试或文档生成），所有保护类型都被别名为 `NoOp`，从而可以在没有真实硬件支持的情况下编译通过。

**Diagram sources**
- [Cargo.toml](file://Cargo.toml#L15-L19)
- [lib.rs](file://src/lib.rs#L10-L14)

**Section sources**
- [Cargo.toml](file://Cargo.toml#L1-L20)
- [lib.rs](file://src/lib.rs#L7-L14)

## 性能考虑
由于 `kernel_guard` 主要用于内核同步原语，其性能至关重要。以下几点保障了高效执行：
- 所有关键路径函数均标记为 `#[inline]`，消除函数调用开销。
- 架构特定的中断操作直接使用汇编指令，确保最短延迟。
- RAII 设计避免了显式调用配对错误，提升安全性的同时不影响性能。
- 条件编译 `#[cfg(feature = "preempt")]` 确保在无需抢占控制时完全移除相关代码。

此外，`NoPreemptIrqSave` 的设计遵循“先禁后启”原则：进入时先禁抢占再关中断，退出时先开中断再启抢占，防止在中断关闭期间发生不必要的调度。

## 故障排除指南
在使用 `kernel_guard` 时可能遇到以下常见问题及其解决方案：

### 未解析符号错误
**现象**：链接时报错 `undefined reference to 'KernelGuardIf::disable_preempt'`  
**原因**：未在任何 crate 中实现 `KernelGuardIf` trait  
**解决**：确保启用了 `preempt` feature 并在某个 crate 中使用 `#[crate_interface::impl_interface]` 正确实现了接口

### 多重定义错误
**现象**：链接时报错 `multiple definitions of 'KernelGuardIf::disable_preempt'`  
**原因**：多个 crate 同时实现了同一接口  
**解决**：检查依赖图，确保全局只有一个实现存在

### 调试技巧
1. 使用 `nm` 或 `objdump` 检查 object 文件中的符号：
   ```bash
   nm target/debug/deps/libkernel_guard*.rlib | grep KernelGuardIf
   ```
2. 启用日志输出（如有）观察 guard 创建