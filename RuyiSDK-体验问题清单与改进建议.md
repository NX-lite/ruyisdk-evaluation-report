# RuyiSDK 体验问题清单与改进建议


## 1. 体验范围

| 模块 | 体验内容 | 状态 |
| --- | --- | --- |
| 官方文档 | 安装文档、目录锚点、包管理器说明 | 完成 |
| `ruyi` 包管理器 | 包搜索、工具链安装、QEMU 包查询、安装状态检查 | 完成 |
| VS Code 插件 | 插件配置、软件包树、工具链安装提示 | 完成 |
| 应用示例 | RISC-V C 示例交叉编译、QEMU 运行、GDB 调试 | 完成 |
| Eclipse插件 | 插件配置、软件包树、工具链安装提示 | 完成 |

## 2. 环境信息

| 项目 | 内容 |
| --- | --- |
| Host OS | `linux/aarch64` |
| ruyi 版本 | `Ruyi 0.48.0` |
| Ruyi 路径 | `/home/vscode/.local/bin/ruyi` |
| GNU 工具链 | `toolchain/gnu-upstream 0.20260201.0` |
| Sysroot | `toolchain/gnu-plct 0.20250912.0`  |
| VS Code 插件 | `ruyisdk.ruyisdk-vscode-extension@0.1.4` |
| QEMU | `/usr/bin/qemu-riscv64`，Debian QEMU `8.2.2` |
| GDB | `riscv64-unknown-linux-gnu-gdb` |

## 3. 问题总览

| ID | 类型 | 严重程度 | 模块 | 问题标题 | 复现状态 |
| --- | --- | --- | --- | --- | --- |
| RUYI-001 | 功能 Bug / 易用性问题 | P2 | VS Code 插件 | 安装 `gnu-plct 0.20250912.0` 后成功提示与实际安装状态不一致 | 已复现 |
| RUYI-002 | 文档体验问题 | P2 | 包管理器文档 | 安装文档多个目录锚点点击后无法正确跳转到对应小节 | 已复现 |
| RUYI-003 | 流程卡点 | P1 | 包管理器 / ARM 设备支持 | ARM 设备上无法安装 RuyiSDK QEMU 预编译包 | 已复现 |

严重程度说明：

| 级别 | 含义 |
| --- | --- |
| P0 | 阻断主流程，无法继续使用 |
| P1 | 影响核心功能，需要明显绕行 |
| P2 | 造成明显困惑或额外排查成本 |
| P3 | 体验优化建议 |

## 4. 详细问题

### RUYI-001：VS Code 插件安装成功提示与实际安装状态不一致

| 字段 | 内容 |
| --- | --- |
| 类型 | 功能 Bug / 易用性问题 |
| 严重程度 | P2 |
| 影响模块 | VS Code 插件 |
| 发现日期 | 2026-06-29 |
| 复现状态 | 已复现 |

**问题描述**

在 VS Code 的 RuyiSDK 插件中安装 `gnu-plct 0.20250912.0` 时，插件通知显示“已成功安装”，但左侧软件包树中该版本仍显示为可安装状态。进一步使用命令行确认后发现，`gnu-plct 0.20250912.0` 的 `is_installed=false`，实际已安装版本为 `0.20250615.0`。


**复现步骤**

1. 在 VS Code 中安装并启用 RuyiSDK 插件。
2. 在插件设置中配置 `ruyi path`。
3. 打开左侧 RUYI 软件包树，展开 `toolchain/gnu-plct`。
4. 点击安装 `0.20250912.0 latest`。
5. 观察右下角是否提示“已成功安装 gnu-plct 0.20250912.0”。
6. 刷新软件包树，观察该版本图标状态。
7. 在终端执行命令确认安装状态：

```bash
ruyi list --is-installed y --name-contains gnu-plct
ruyi --porcelain list --name-contains gnu-plct
```

**实际结果**

- VS Code 插件通知显示安装成功。
- 包树中 `0.20250912.0 latest` 仍显示为可安装图标。
- 命令行显示 `0.20250912.0` 未安装，`0.20250615.0` 才是已安装版本。

**截图/日志**

- 截图：![`assets/screenshots/RUYI-001-vscode-gnu-plct-status.png`](assets/screenshots/RUYI-001-vscode-gnu-plct-status.png)
- 日志：![`assets/logs/RUYI-001-gnu-plct-status.log`](assets/logs/RUYI-001-gnu-plct-status.log)

**预期结果**

- 如果目标版本安装成功，包树应显示该版本已安装。
- 如果安装没有真正生效，插件不应提示“安装成功”，而应提示目标版本未安装，并展示错误原因或下一步建议。

**临时绕行办法**

安装后不要只看 VS Code 通知，使用命令行确认目标版本：

```bash
ruyi --porcelain list --name-contains gnu-plct
```

如需重试安装：

```bash
ruyi install --reinstall 'gnu-plct(==0.20250912.0)'
```

**改进建议**

- 插件在 `ruyi install` 返回成功后，应再次查询目标包版本的 `is_installed` 状态。
- 只有目标版本确实安装后，才展示“安装成功”。
- 安装失败或版本不匹配时，应提示实际安装状态、目标版本和建议重试命令。

### RUYI-002：安装文档多个目录锚点无法正确跳转

| 字段 | 内容 |
| --- | --- |
| 类型 | 文档体验问题 |
| 严重程度 | P2 |
| 影响模块 | 包管理器文档 |
| 发现日期 | 2026-06-29 |
| 复现状态 | 已复现 |


**问题描述**

官方安装文档页面中，多个目录项或锚点链接点击后容易表现为无法打开或无法正确跳转到对应小节。正文内容本身存在，但目录跳转异常会让新用户误以为这些章节没有内容。

受影响条目包括：

- 使用系统包管理器安装
- Arch Linux
- Gentoo Linux
- 使用 Python 包管理器安装
- 使用 pipx 全局安装
- 在虚拟环境中安装

**复现环境**

```text
页面: https://ruyisdk.org/docs/Package-Manager/installation
浏览器: Chrome
系统: macOS
```

**复现步骤**

1. 打开官方安装文档：

```text
https://ruyisdk.org/docs/Package-Manager/installation
```

2. 点击页面目录中的相关条目。
3. 或直接访问锚点链接：

```text
https://ruyisdk.org/docs/Package-Manager/installation#arch-linux
https://ruyisdk.org/docs/Package-Manager/installation#gentoo-linux
```

**实际结果**

目录项点击后没有反应，或没有跳转到对应小节。

**截图/日志**

- 截图：![`assets/screenshots/RUYI-002-install-doc-anchor.png`](assets/screenshots/RUYI-002-install-doc-anchor.png)


**预期结果**

点击目录或锚点链接后，应稳定跳转到对应小节，并且标题位置不应被顶部导航遮挡。

**临时绕行办法**

在页面内手动滚动定位正文内容。

**改进建议**

- 检查文档站点生成的 heading id 与目录锚点是否一致。
- 对中文标题、空格、大小写和重复标题生成规则做一次自动化校验。
- 确认固定顶部导航不会遮挡锚点跳转后的标题。

### RUYI-003：ARM 设备上无法安装 RuyiSDK QEMU 预编译包

| 字段 | 内容 |
| --- | --- |
| 类型 | 流程卡点 |
| 严重程度 | P1 |
| 影响模块 | 包管理器 / ARM 设备支持 |
| 发现日期 | 2026-06-29 |
| 复现状态 | 已复现 |
| 相关材料 | `ruyisdk-issues-and-feedback/issues/RUYI-003-arm-qemu-package.md` |

**问题描述**

在 `linux/aarch64` 主机上查询 QEMU 相关包时，可以看到 `emulator/qemu-system-riscv-upstream`、`emulator/qemu-user-riscv-upstream` 等包，但这些包均显示 `no binary for current host`。按包名尝试安装时，`ruyi` 提示该包没有当前主机可用的二进制产物。

这会阻断“无设备环境下通过 QEMU 运行/调试”的命令行链路。用户需要改用系统包管理器安装 QEMU，或自行从源码编译。

**复现环境**

```text
Host OS: linux/aarch64
ruyi: Ruyi 0.48.0
目标: 在 ARM/aarch64 主机上安装 RISC-V QEMU
```

**复现步骤**

```bash
ruyi version
ruyi list --name-contains qemu
ruyi install 'qemu-user-riscv-upstream(==11.0.0-ruyi.20260421)'
```

**实际结果**

`ruyi list` 显示 QEMU emulator 包均为 `no binary for current host`，安装时报错当前 `linux/aarch64` 主机没有可用二进制包。

**截图/日志**

- 截图：![`assets/screenshots/RUYI-003-arm-qemu-package.png`](assets/screenshots/RUYI-003-arm-qemu-package.png)

**预期结果**

文档或包管理器应明确提示：

- 当前 ARM/aarch64 主机没有对应 QEMU 预编译包。
- 推荐使用系统包管理器安装 QEMU，或从 `source/qemu` 自行编译。
- 如果未来支持 ARM/aarch64 预编译包，应给出可安装包名。

**临时绕行办法**

使用系统包管理器安装 QEMU：

```bash
sudo apt update
sudo apt install qemu-user qemu-user-static qemu-system-misc
```

本次 QEMU 调试实验实际使用系统提供的：

```text
/usr/bin/qemu-riscv64
qemu-riscv64 version 8.2.2
```

**改进建议**

- 在 QEMU 调试相关文档中补充 ARM/aarch64 主机支持情况。
- 在包列表或安装失败信息中给出替代方案，例如系统包管理器安装命令或源码编译入口。
- 对 `no binary for current host` 增加更面向用户的解释，说明这是“当前主机架构没有预编译包”，而不是用户输入包名错误。

## 6. 综合改进建议

### 6.1 文档结构建议

- 在安装文档中修复目录锚点，保证目录项和直接锚点链接稳定可用。
- 在 QEMU 调试或无设备开发文档中增加 ARM/aarch64 host 的说明，明确哪些 QEMU 包有预编译产物、哪些需要系统包或源码编译。
- 增加“无设备 QEMU 调试链路”章节，把工具链安装、静态编译、`qemu-riscv64` 运行、`-g` 调试和 GDB 连接串成一条完整路径。

### 6.2 产品易用性建议

- VS Code 插件安装包后，应基于 `ruyi --porcelain list` 或等价结构化输出再次确认目标版本状态。
- 插件的软件包树中建议同时展示“目标版本”“实际已安装版本”和“latest”标识，减少版本错觉。
- 包管理器遇到当前 host 无二进制包时，应在错误信息中给出下一步建议，例如系统包管理器安装、源码包入口或支持矩阵链接。

### 6.3 支持体系建议

- 为 RuyiSDK 建立清晰的问题分类标签，例如 `vscode-extension`、`docs`、`package-manager`、`qemu`、`aarch64-host`。
- Issue 模板中建议固定包含 host 架构、`ruyi version`、包名、目标版本、命令输出、截图/日志。
- 对常见体验问题建立 FAQ，例如工具链 PATH、QEMU 包不可用、GDB `start.S` 缺失、安装状态确认方式。

## 7. 总结

本次体验中最影响新用户上手的三个问题分别是：

1. VS Code 插件安装成功提示与实际安装状态不一致，容易让用户误判工具链已安装完成。
2. ARM/aarch64 主机上无法通过 Ruyi 直接安装 QEMU 预编译包，会卡住无设备调试主流程。
3. 安装文档目录锚点跳转异常，会增加用户寻找安装方式的成本。

