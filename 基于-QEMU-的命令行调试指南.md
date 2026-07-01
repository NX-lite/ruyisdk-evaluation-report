# 基于 QEMU 的命令行调试指南

本文记录在无实体 RISC-V 开发板环境下，使用 RuyiSDK 工具链、QEMU user mode 和 GDB 完成 Linux 用户态程序交叉编译、运行、远程调试的完整命令行链路。


## 1. 目标

完成以下流程：

```text
C 源码
  -> RuyiSDK GNU 工具链交叉编译
  -> 生成 RV64 Linux ELF
  -> QEMU user mode 运行
  -> QEMU gdbstub 等待连接
  -> RISC-V GDB 远程调试
```

最终需要验证：

| 能力 | 验证点 |
| --- | --- |
| 交叉编译 | 生成 `Machine: RISC-V` 的 ELF 文件 |
| QEMU 运行 | 输出 `Hello RISC-V, value=42` |
| GDB 调试 | 能断在 `main` / `add`，并查看变量和函数参数 |

## 2. 实验环境

| 项目 | 实际值 |
| --- | --- |
| Host 架构 | `linux/aarch64` |
| Ruyi | `Ruyi 0.48.0` |
| GNU 工具链 | `toolchain/gnu-upstream 0.20260201.0` |
| Target Triplet | `riscv64-unknown-linux-gnu` |
| Sysroot | `toolchain/gnu-plct 0.20250912.0` |
| QEMU | `/usr/bin/qemu-riscv64`，Debian QEMU `8.2.2` |
| GDB | Ruyi GNU 工具链中的 `riscv64-unknown-linux-gnu-gdb` |

说明：本次 host 是 `linux/aarch64`。Ruyi 仓库中的 `qemu-user-riscv-upstream` 包在该环境下没有可用二进制，因此 QEMU 使用系统已经安装的 `/usr/bin/qemu-riscv64`。

## 3. 示例程序

`hello.c`：

```c
#include <stdio.h>

int add(int a, int b) {
    int result = a + b;
    return result;
}

int main(void) {
    int value = add(20, 22);
    printf("Hello RISC-V, value=%d\n", value);
    return 0;
}
```



## 4. 准备工具

确认 Ruyi 可用：

```bash
ruyi version
```

本次输出：

```text
Ruyi 0.48.0
Running on linux/aarch64.
```

安装 GNU 工具链：

```bash
ruyi install toolchain/gnu-upstream
```


```text
info: package gnu-upstream-0.20260201.0 installed to /home/vscode/.local/share/ruyi/binaries/aarch64/gnu-upstream-0.20260201.0
```
安装 QEMU ：

```bash
sudo apt install qemu-system-arm qemu-user
```

确认 QEMU user mode 可用：

```bash
command -v qemu-riscv64
qemu-riscv64 --version
```

本次使用：

```text
/usr/bin/qemu-riscv64
qemu-riscv64 version 8.2.2
```

## 5. 交叉编译

进入示例目录：

```bash
cd ruyisdk-qemu-debug-lab/hello-riscv
```

构建：


```bash
riscv64-unknown-linux-gnu-gcc -g -O0 -Wall -Wextra -static -o hello-riscv hello.c
```



参数含义：

| 参数 | 含义 |
| --- | --- |
| `-g` | 生成调试符号，供 GDB 使用 |
| `-O0` | 关闭优化，便于源码级单步调试 |
| `-static` | 静态链接，减少目标架构动态链接器和 sysroot 问题 |



## 6. 检查 ELF 文件

执行：

```bash
file ./hello-riscv
readelf -h ./hello-riscv
```

输出：

```text
./hello-riscv: ELF 64-bit LSB executable, UCB RISC-V, RVC, double-float ABI,
statically linked, with debug_info, not stripped

Machine: RISC-V
Flags: 0x5, RVC, double-float ABI
```

关键信息：

| 字段 | 说明 |
| --- | --- |
| `ELF 64-bit` | 生成的是 64 位 ELF |
| `Machine: RISC-V` | 目标架构是 RISC-V |
| `statically linked` | 静态链接，运行时不依赖目标架构动态链接器 |
| `with debug_info` | 包含 GDB 可用的调试信息 |
| `not stripped` | 符号未剥离，方便断点和变量查看 |

## 7. 使用 QEMU 运行

执行：



```bash
qemu-riscv64 ./hello-riscv
```

输出：

```text
Hello RISC-V, value=42
```

QEMU user mode 只模拟单个 Linux 用户态程序，不启动完整 RISC-V 系统，因此不需要内核、rootfs、设备树等材料。

## 8. QEMU + GDB 命令行调试

终端 1 启动 QEMU gdbstub：


```bash
qemu-riscv64 -g 1145 ./hello-riscv
```

此时 QEMU 会暂停程序启动，并在 TCP `1145` 端口等待 GDB 连接。

终端 2 启动 RISC-V GDB：



```bash
riscv64-unknown-linux-gnu-gdb ./hello-riscv \
  -ex "target remote :1145" \
  -ex "break main"
```

进入 GDB 后执行：

```gdb
continue
next
print value
```

本次结果：

```text
(gdb) continue
Continuing.
Breakpoint 1, main () at hello.c:9
9           int value = add(20, 22);
(gdb) next
10          printf("Hello RISC-V, value=%d\n", value);
(gdb) print value
$1 = 42
```

核心参数说明：

| 命令/参数 | 含义 |
| --- | --- |
| `qemu-riscv64` | RISC-V 64 位 Linux 用户态模拟器 |
| `-g 1145` | 启动 QEMU gdbstub，并监听 `1145` 端口 |
| `riscv64-unknown-linux-gnu-gdb` | 面向 RISC-V 目标程序的 GDB |
| `target remote :1234` | 连接 QEMU 暴露的远程调试端口 |
| `break main` | 在 `main` 设置断点 |
| `continue` | 继续运行到断点 |
| `next` | 单步执行源码行，不进入函数 |
| `step` | 单步执行源码行，并进入函数 |
| `print value` | 查看变量 |
| `detach` | 与远程目标断开连接 |

## 9. 调试函数

除 `main` 外，还可以断在自定义函数 `add`：

```gdb
target remote :1234
break add
continue
info args
next
print result
finish
next
print value
detach
quit
```

输出：

```text
Breakpoint 2, add (a=20, b=22) at hello.c:4
4           int result = a + b;
(gdb) info args
a = 20
b = 22
(gdb) print result
$2 = 42
(gdb) finish
Value returned is $3 = 42
```

这说明远程调试链路已经支持断点、单步、函数参数查看、局部变量查看和返回值查看。

## 10. FAQ：踩坑与解决办法

### Q1：`riscv64-unknown-linux-gnu-gcc` 找不到怎么办？

Ruyi 已安装工具链时，工具链目录不一定自动加入普通 shell 的 `PATH`。可以先排查：

```bash
command -v riscv64-unknown-linux-gnu-gcc
find ~/.local/share/ruyi/binaries -type f -name riscv64-unknown-linux-gnu-gcc
```

临时解决办法：

```bash
export PATH="$HOME/.local/share/ruyi/binaries/aarch64/gnu-upstream-0.20260201.0/bin:$PATH"
```

或者启用ruyisdk的虚拟环境。

### Q2：为什么不使用 Ruyi 的 `qemu-user-riscv-upstream`？

本次环境是 `linux/aarch64`，安装时遇到：

```text
fatal error: package qemu-user-riscv-upstream-11.0.0-ruyi.20260421 declares no binary for host linux/aarch64
```

因此改用系统已经安装的 QEMU：

```bash
command -v qemu-riscv64
qemu-riscv64 --version
```

### Q3：GDB 连接后出现 `start.S: No such file or directory` 是否有问题？

这通常不影响调试自己的源码。程序从 C 运行时入口 `_start` 开始执行，GDB 尝试显示 glibc 启动文件 `start.S`，但当前环境没有对应源码。继续设置断点并运行即可：

```gdb
break main
continue
```



## 11. 结论

本实验完成了无实体 RISC-V 设备环境下的应用级命令行调试链路：

```text
hello.c
  -> riscv64-unknown-linux-gnu-gcc -g -O0 -static
  -> hello-riscv
  -> qemu-riscv64 ./hello-riscv
  -> qemu-riscv64 -g 1234 ./hello-riscv
  -> riscv64-unknown-linux-gnu-gdb target remote :1234
```

验证结果表明，RuyiSDK 提供的 RISC-V GNU 工具链可以配合系统 QEMU，在无开发板环境下完成构建、运行和 GDB 级源码调试。
