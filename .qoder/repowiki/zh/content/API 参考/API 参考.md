
# API 参考

<cite>
**本文档中引用的文件**
- [lib.rs](file://src/lib.rs)
- [aarch64.rs](file://src/arch/aarch64.rs)
- [riscv.rs](file://src/arch/riscv.rs)
- [x86.rs](file://src/arch/x86.rs)
</cite>

## 目录
1. [简介](#简介)
2. [核心结构体构造函数](#核心结构体构造函数)
3. [BaseGuard trait 方法](#baseguard-trait-方法)
4. [KernelGuardIf trait 函数](#kernelguardif-trait-函数)
5. [安全边界与不安全代码说明](#安全边界与不安全代码说明)

## 简介
`kernel_guard` 库提供了一组 RAII（资源获取即初始化）风格的守卫结构体，用于在内核中创建禁用本地中断或抢占的关键区。当守卫结构体被创建时，关键区开始；当其超出作用域时，关键区自动结束。

本库支持四种守卫类型：
- `NoOp`：空操作守卫。
- `IrqSave`：禁用/启用本地中断。
- `NoPreempt`：禁用/启用内核抢占。
- `NoPreemptIrqSave`：同时禁用/启用抢占和中断。

若启用 `preempt` 特性，则用户必须实现 `KernelGuardIf` 接口以提供底层抢占控制逻辑。

**Section sources**
- [lib.rs](file://src/lib.rs#L1-L36)

## 核心结构体构造函数

### NoOp::new()
创建一个新的 [`NoOp`] 守卫实例。

- **返回类型**：`NoOp`
- **参数**：无
- **副作用**：无任何实际硬件状态修改，仅作为占位符使用
- **行为差异**：
  - 在 `target_os = "none"` 或文档生成模式下为真实结构体
  - 在其他目标平台上为零大小类型别名
- **调用示例**：
```rust
let guard = NoOp::new();
// 关键区开始
// 执行无需保护的操作
// 关键区结束
drop(guard);
```

**Section sources**
- [lib.rs](file://src/lib.rs#L110-L112)

### IrqSave::new()
创建一个新的 [`IrqSave`] 守卫实例，并在进入关键区时保存并禁用本地中断。

- **返回类型**：`IrqSave`
- **参数**：无
- **副作用**：
  - 调用架构相关的 `local_irq_save_and_disable()` 函数
  - 实际修改 CPU 的中断标志位（如 x86 的 IF 位、RISC-V 的 SIE 位、AArch64 的 DAIF.I 位）
  - 返回中断使能状态供恢复使用
- **行为差异**：
  - 当 `target_os = "none"` 或生成文档时，执行真实的中断控制
  - 否则为 `NoOp` 的别名，不产生任何效果
- **调用示例**：
```rust
let guard = IrqSave::new();
// 此时本地中断已关闭
// 执行对中断敏感的操作
// 守卫释放时自动恢复中断状态
```

**Section sources**
- [lib.rs](file://src/lib.rs#L183-L187)
- [aarch64.rs](file://src/arch/aarch64.rs#L6)
- [riscv.rs](file://src/arch/riscv.rs#L9)
- [x86.rs](file://src/arch/x86.rs#L8)

### NoPreempt::new()
创建一个新的 [`NoPreempt`] 守卫实例。

- **返回类型**：`NoPreempt`
- **参数**：无
- **副作用**：
  - 若启用了 `preempt` 特性，则通过 `crate_interface::call_interface!` 调用 `KernelGuardIf::disable_preempt()`
  - 否则为无操作
- **行为差异**：
  - `preempt` 特性开启时：调用用户实现的抢占禁用逻辑
  - `preempt` 特性关闭时：编译为无操作
- **调用时机**：应在需要防止任务切换的关键代码段前调用
- **调用示例**：
```rust
let guard = NoPreempt::new();
// 抢占已被禁用（如果特性启用）
// 执行不可中断的任务
// 守卫析构时自动尝试重新启用抢占
```

**Section sources**
- [lib.rs](file://src/lib.rs#L202-L206)

### NoPreemptIrqSave::new()
创建一个新的 [`NoPreemptIrqSave`] 守卫实例。

- **返回类型**：`NoPreemptIrqSave`
- **参数**：无
- **副作用**：
  - 若启用了 `preempt` 特性，先调用 `KernelGuardIf::disable_preempt()`
  - 然后调用 `local_irq_save_and_disable()` 禁用本地中断并保存状态
- **嵌套顺序**：
  - 进入关键区：先禁抢占 → 再关中断
  - 退出关键区：先恢复中断 → 再启抢占
- **行为差异**：
  - `preempt` 开启 + 内核环境：同时禁用抢占和中断
  - 其他情况：退化为 `NoOp`
- **调用示例**：
```rust
let guard = NoPreemptIrqSave::new();
// 抢占和中断均已关闭
// 执行高度敏感的操作（如自旋锁）
// 析构时按逆序恢复状态
```

**Section sources**
- [lib.rs](file://src/lib.rs#L222-L226)

## BaseGuard trait 方法

### acquire() 方法
所有守卫类型共有的前置操作，在进入关键区时调用。

- **行为契约**：
  - 必须返回一个可复制的状态值（`Self::State`），用于后续恢复
  - 对于 `NoOp` 和 `NoPreempt`，状态为空元组 `()`
  - 对于 `IrqSave` 和 `NoPreemptIrqSave`，状态为中断标志位的原始值
- **调用时机**：
  - 在 `new()` 构造函数内部立即调用
  - 不应由用户直接调用
- **线程安全性假设**：
  - 假设当前上下文是单线程或已通过其他机制同步
  - 操作本身是原子的且不会阻塞
- **各实现差异**：
  - `IrqSave::acquire()`：调用 `local_irq_save_and_disable()` 获取并清除中断使能位
  - `NoPreempt::acquire()`：条件性调用 `disable_preempt()` 接口
  - `NoPreemptIrqSave::acquire()`：先调用抢占禁用，再保存并关闭中断

**Section sources**
- [lib.rs](file://src/lib.rs#L68-L70)

### release(state) 方法
所有守卫类型共有的后置操作，在离开关键区时调用。

- **行为契约**：
  - 接收 `acquire()` 返回的状态值，并据此恢复系统状态
  - 必须保证无论何种路径退出，此方法都能正确执行一次
- **调用时机**：
  - 在 `Drop::drop()` 实现中自动调用
  - 不应由用户手动调用
- **线程安全性假设**：
  - 恢复操作必须是幂等且无副作用的
  - 假设状态值来自同一线程的 `acquire()` 调用
- **各实现差异**：
  - `IrqSave::release()`：调用 `local_irq_restore(state)` 恢复中断标志
  - `NoPreempt::release()`：条件性调用 `enable_preempt()` 接口
  - `NoPreemptIrqSave::release()`：先恢复中断状态，再启用抢占

**Section sources**
- [lib.rs](file://src/lib.rs#L72-L74)

## KernelGuardIf trait 函数

### enable_preempt() 函数
用户必须实现的接口函数，用于启用内核抢占。

- **预期语义**：
  - 恢复之前由 `disable_preempt()` 禁用的抢占能力
  - 可能触发调度器检查是否需要任务切换
- **调用时机**：
  - 由 `NoPreempt` 和 `NoPreemptIrqSave` 守卫的 `release()` 方法在析构时调用
  - 仅当 `preempt` 特性启用时才会实际调用
- **竞争条件风险**：
  - 若多个线程共享同一 `KernelGuardIf` 实现实例，可能导致状态混乱
  - 应确保每个 CPU 核心有独立的实现或加锁保护
- **调试建议**：
  - 添加计数器跟踪嵌套深度，避免过度启用
  - 记录调用栈以便追踪非法启用行为
  - 使用断言验证当前线程确实曾禁用过抢占

**Section sources**
- [lib.rs](file://src/lib.rs#L64-L65)

### disable_preempt() 函数
用户必须实现的接口函数，用于禁用内核抢占。

- **预期语义**：
  - 阻止当前任务被调度器抢占
  - 通常增加一个“禁止抢占”计数器
- **调用时机**：
  - 由 `NoPreempt` 和 `NoPreemptIrqSave` 守卫的 `acquire()` 方法在构造时调用
  - 仅当 `preempt` 特性启用时才会实际调用
- **竞争条件风险**：
  - 若未正确配对调用 `enable_preempt()`，将导致系统永久失去抢占能力
  - 中断上下文中调用可能引发死锁
- **调试建议**：
  - 维护每线程的禁用深度计数，防止重复释放
  - 在长时间关键区内打印警告日志
  - 提供运行时检查工具检测异常长的关键区

**Section sources**
- [lib.rs](file://src/lib.rs#L62-L63)

## 安全边界与不安全代码说明

### 不安全代码边界
该库中的不安全代码主要集中在架构特定模块中，用于直接操作 CPU 寄存器。

#### x86 平台
- `local_irq_save_and_disable()`：使用内联汇编读取 EFLAGS 并执行 `cli` 指令
- `local_irq_restore()`：根据保存的状态选择执行 `sti` 或 `cli`
- **理由**：直接访问处理器标志寄存器属于特权操作，需标记为 `unsafe`

#### RISC-V 平台
- `local_irq_save_and_disable()`：使用 `csrrc` 原子地清除并读取 `sstatus.SIE` 位
- `local_irq_restore()`：使用 `csrrs` 恢复 `SIE` 位
- **理由**：控制状态寄存器（CSR）的操作无法在安全 Rust 中完成

#### AArch64 平台
- `local_irq_save_and_disable()`：使用 `mrs` 读取 `daif` 寄存器，`msr` 设置 `daifset` 禁用中断
- `local_irq_restore()`：使用 `msr` 直接写回 `daif` 寄存器
- **理由**：ARM 架构要求通过特殊指令访问