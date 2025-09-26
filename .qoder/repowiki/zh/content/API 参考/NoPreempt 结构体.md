# NoPreempt 结构体

<cite>
**本文档引用的文件**  
- [lib.rs](file://src/lib.rs#L149-L238)
- [Cargo.toml](file://Cargo.toml#L7-L10)
- [README.md](file://README.md#L33-L58)
</cite>

## 目录
1. [简介](#简介)
2. [设计目标与核心机制](#设计目标与核心机制)
3. [new() 方法执行流程分析](#new-方法执行流程分析)
4. [State 类型为何为 ()](#state-类型为何为-)
5. [Drop 时的释放机制](#drop-时的释放机制)
6. [外部 trait 实现依赖说明](#外部-trait-实现依赖说明)
7. [preempt feature 配置与条件编译影响](#preempt-feature-配置与条件编译影响)
8. [不同构建目标下的行为差异](#不同构建目标下的行为差异)
9. [常见集成错误排查指南](#常见集成错误排查指南)
10. [总结](#总结)

## 简介
`NoPreempt` 是一个 RAII（资源获取即初始化）风格的守卫结构体，用于在支持抢占式调度的操作系统中创建临界区。当该结构体实例化时，会禁用内核抢占；在其生命周期结束（即 `Drop`）时，自动重新启用抢占机制。这种设计确保了关键代码段不会被调度器中断，从而保障数据一致性与操作原子性。

**Section sources**  
- [lib.rs](file://src/lib.rs#L0-L36)
- [README.md](file://README.md#L0-L31)

## 设计目标与核心机制
`NoPreempt` 的主要设计目标是通过禁用内核抢占来保护临界区，防止任务切换导致的数据竞争或状态不一致问题。它适用于运行在支持抢占式调度的内核环境中，常用于实现自旋锁等同步原语。

其核心机制基于 `BaseGuard` trait 的 `acquire()` 和 `release()` 方法，在构造和析构阶段分别执行抢占控制逻辑。是否实际生效取决于 `preempt` feature 是否启用以及用户是否正确实现了 `KernelGuardIf` trait。

**Section sources**  
- [lib.rs](file://src/lib.rs#L33-L92)

## new() 方法执行流程分析
`NoPreempt::new()` 方法的执行过程如下：

1. 调用 `Self::acquire()`，触发抢占禁用逻辑。
2. 在 `acquire()` 中，若启用了 `preempt` feature，则通过 `crate_interface::call_interface!(KernelGuardIf::disable_preempt)` 调用用户提供的底层实现来关闭内核抢占。
3. 构造并返回 `NoPreempt` 实例，标志着临界区开始。

此过程保证了从对象创建到进入临界区之间的原子性，避免中间状态被其他线程干扰。

**Section sources**  
- [lib.rs](file://src/lib.rs#L194-L238)

## State 类型为何为 ()
`NoPreempt` 的 `State` 类型定义为 `()`（空元组），原因在于其不需要保存任何额外的状态信息。与需要保存中断标志位的 `IrqSave` 不同，抢占控制通常是一个全局开关操作，无需记录先前状态以便恢复。因此，`acquire()` 返回 `()`，`release()` 接收 `()` 作为参数，表示无状态传递。

这一设计简化了接口复杂度，也反映了其功能的纯粹性：仅控制抢占开关，不涉及上下文保存。

**Section sources**  
- [lib.rs](file://src/lib.rs#L149-L152)

## Drop 时的释放机制
当 `NoPreempt` 实例离开作用域时，Rust 自动调用其 `Drop` 实现：

```rust
impl Drop for NoPreempt {
    fn drop(&mut self) {
        Self::release(())
    }
}
```

`release(())` 内部检查 `preempt` feature 是否启用，若启用则调用 `KernelGuardIf::enable_preempt()` 恢复内核抢占能力。这确保了即使发生 panic 或提前 return，也能安全地恢复系统调度状态，防止死锁或性能退化。

**Section sources**  
- [lib.rs](file://src/lib.rs#L158-L160)

## 外部 trait 实现依赖说明
`NoPreempt` 的行为高度依赖于外部 `KernelGuardIf` trait 的实现。只有在 `preempt` feature 启用且用户在其他 crate 中使用 `#[crate_interface::impl_interface]` 正确实现了 `KernelGuardIf` 时，抢占控制才会真正生效。

如果未实现该 trait，`disable_preempt` 和 `enable_preempt` 将成为 no-op（空操作），导致 `NoPreempt` 守卫无效，无法提供预期的保护效果。因此，集成时必须确保有且仅有一个 `KernelGuardIf` 的具体实现。

**Section sources**  
- [lib.rs](file://src/lib.rs#L33-L50)
- [README.md](file://README.md#L33-L58)

## preempt feature 配置与条件编译影响
`preempt` 是一个可选的 Cargo feature，默认关闭。其配置直接影响 `NoPreempt` 的行为：

- **启用 (`--features preempt`)**：编译器包含对 `KernelGuardIf::disable_preempt` 和 `enable_preempt` 的调用，抢占控制生效。
- **禁用（默认）**：所有相关调用被编译器忽略，`NoPreempt` 行为退化为 `NoOp`。

该机制通过 `#[cfg(feature = "preempt")]` 条件编译实现，允许同一代码库灵活适配不同调度模型。

**Section sources**  
- [Cargo.toml](file://Cargo.toml#L7-L10)
- [lib.rs](file://src/lib.rs#L153-L158)

## 不同构建目标下的行为差异
`NoPreempt` 的行为根据目标平台有所不同：

| 构建目标 | 行为 |
|--------|------|
| `target_os = "none"`（内核环境） | 实际执行抢占控制逻辑（需启用 `preempt` feature 并实现 `KernelGuardIf`） |
| 用户态标准库应用（如 Linux/macOS） | 所有守卫类型均被别名为 `NoOp`，不执行任何操作 |
| 文档生成（`doc`） | 包含完整 API 文档，便于查阅 |

这种差异化处理使得 `kernel_guard` 可跨环境使用，同时避免在不支持的平台上引发错误。

**Section sources**  
- [lib.rs](file://src/lib.rs#L90-L92)

## 常见集成错误排查指南
以下是使用 `NoPreempt` 时常见的问题及其解决方案：

### 1. 忘记启用 `preempt` feature
**现象**：抢占未被禁用，临界区仍可能被中断。  
**解决**：在 `Cargo.toml` 中添加：
```toml
[dependencies.kernel_guard]
features = ["preempt"]
```

### 2. 遗漏 `KernelGuardIf` trait 实现
**现象**：编译通过但运行时无效果。  
**解决**：在内核主 crate 中实现：
```rust
struct KernelGuardImpl;
#[crate_interface::impl_interface]
impl KernelGuardIf for KernelGuardImpl {
    fn enable_preempt() { /* 实现架构相关逻辑 */ }
    fn disable_preempt() { /* 实现架构相关逻辑 */ }
}
```

### 3. 多个 `KernelGuardIf` 实现冲突
**现象**：编译失败，提示多重实现。  
**解决**：确保整个系统中只有一个 `KernelGuardIf` 的实现。

### 4. 在用户态程序误用
**现象**：`NoPreempt` 不起作用。  
**解释**：用户态无法控制内核抢占，所有守卫自动退化为 `NoOp`，属正常行为。

**Section sources**  
- [lib.rs](file://src/lib.rs#L149-L160)
- [README.md](file://README.md#L33-L58)

## 总结
`NoPreempt` 是一个轻量级、RAII 风格的抢占禁用守卫，专为内核级临界区保护设计。其有效性依赖于 `preempt` feature 的启用和 `KernelGuardIf` trait 的正确实现。在非内核环境或未正确配置时，其行为将退化为无操作。开发者应特别注意 feature 配置与 trait 实现的一致性，以确保系统稳定性与并发安全性。