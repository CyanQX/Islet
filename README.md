<div align="center">
  <img src="docs/images/logo.png" width="80" alt="Islet 图标">
  <h1>Islet</h1>
  <p><strong>在 Windows 上，把 Claude 和 Codex 放进独立的 Linux 虚拟机。</strong></p>
  <p>多账号登录、多实例窗口，终端、浏览器和项目都从同一个工作台打开。</p>
  <p><a href="https://github.com/CyanQX/Islet/releases/latest"><strong>下载 Windows x64 安装包</strong></a> · <a href="https://github.com/CyanQX/Islet/releases">发行记录</a> · <a href="CHANGELOG.md">修复日志</a> · <a href="https://github.com/CyanQX/Islet/issues/new">问题反馈</a></p>
</div>

Islet 在你的 Windows 电脑上启动一台 **Debian 13 虚拟机**。Claude Code、Claude Desktop、Codex 和内置浏览器在这台 Linux 客机中运行，画面和操作入口集中在 Windows 上的 Islet 窗口里。你可以在客机内直接工作，也可以选择要共享的 Windows 项目目录。

![Islet 工作台，侧栏可打开项目、内置浏览器和账号管理](docs/images/workbench.png)

## Claude 和 Codex 多账号

你可以同时使用个人和团队账号，把各自的任务交给对应的终端或桌面实例。下面的实例运行在同一台 Linux 虚拟机里，独立实例分别保存各自的登录状态。

| 工具 | 多开方式 |
| --- | --- |
| **Claude Desktop** | 安装后展开侧栏的「Claude Desktop」，选择「新建 Desktop」。给实例选一个账号，或在该实例里登录。再次打开会回到同一个实例，两个实例还可以并排显示。 |
| **Claude Code** | 从「Claude 账号管理」添加账号。在项目旁新建 Claude 终端时，选择这次使用的账号。不同终端可以同时处理不同项目，各自使用选定的登录。 |
| **Codex** | 从「Codex 账号管理」添加 OpenAI 账号并完成授权。安装桌面客户端后，在账号卡片点「切换并启动」。每个独立账号使用自己的登录目录和窗口，多个实例共用一份客户端安装。 |

账号卡片可以查看登录状态和额度，也可以按账号分组或刷新。Codex 支持浏览器 OAuth 和设备授权。浏览器授权完成后回到 Islet 等待回调，界面提示时可以粘贴完整回调地址。Claude Desktop 和 Claude Code 各自显示授权状态，按相应入口完成登录即可。

<details>
<summary>查看账号管理界面</summary>

![Claude 账号总览与添加账号入口](docs/images/claude-accounts.png)

![Codex 账号总览，可查看工作区、登录状态和额度](docs/images/codex-accounts.png)

</details>

## Windows 和 Linux 如何隔离

- **虚拟机与存储**　Debian 13 使用保存在本机的独立虚拟磁盘。环境内的文件、应用和登录会话可以在下次启动时继续使用。安装程序与环境数据可分别选择存放位置。
- **项目授权**　通过「添加本机项目」选择共享目录，并在打开前查看授权范围。对可写共享目录的编辑和 Git 操作会作用到 Windows 上的原文件。客机中的其他工作文件可以存放在 Linux 虚拟磁盘内。
- **网络出口**　导入自己的代理后，可以选择单节点直连或「中转代理 + 出口节点」，并在应用内核对所选出口和 DNS。需要调整时，从「网络与代理」应用新配置，再运行检查。
- **隔离检查**　首页点击「启动并检查」，关键检查通过后才开放外网。在「设置 → 严格隔离」点击「检查隔离」，可查看 WebRTC 地址泄漏、系统及浏览器的时区与语言、DNS 和出站约束。本机检查结果先显示，第三方 IP 信誉随后显示。项目授权、客机下载路径和剪贴板边界也有专项检查。报告会显示各项状态和可用证据。
- **剪贴板**　Windows 复制的内容可粘贴到环境内，内置画面和终端支持环境内复制粘贴。如需把环境内的文本或图片复制到 Windows，可在「设置 → 严格隔离」右侧开启默认关闭的「可复制」。

## 安装并进入工作台

1. 准备 **x64 版 Windows 10 22H2 或 Windows 11**。在 BIOS 或 UEFI 中开启处理器虚拟化，并在「启用或关闭 Windows 功能」中勾选「Windows 虚拟机监控程序平台」。系统提示时重启。
2. 在 [最新发行页](https://github.com/CyanQX/Islet/releases/latest) 展开 **Assets**，下载文件名包含 `windows-amd64-setup` 的 `.exe`。可在 PowerShell 中用 `Get-FileHash -Algorithm SHA256` 计算安装包校验值，再与发行说明中的 SHA-256 对照。
3. 双击安装包，选择 Islet 的程序目录，再从开始菜单打开 Islet。创建本地账户并保存恢复密钥。这个账户用于解锁工作台，Claude 和 Codex 分别在各自的账号管理入口授权。
4. 在「系统与存储」选择环境目录，为虚拟磁盘、镜像和下载缓存预留空间。在「网络代理」导入自己的配置、订阅或节点，选好出口后点「应用代理」。
5. 点击开始安装。安装过程中的下载、软件包和错误可在「操作详情」查看。完成网络与隔离检查后，进入工作台。

<details>
<summary>查看首次安装界面</summary>

![首次启动时的系统与存储目录设置](docs/images/setup-storage.png)

![安装向导中的代理配置和节点测试](docs/images/setup-proxy.png)

![系统安装和检查进度](docs/images/setup-install.png)

</details>

## 日常工作台

| 功能 | 从哪里开始 |
| --- | --- |
| **项目、终端与编辑器** | 在左侧「项目」点 **+** 或按 `Ctrl+O` 添加 Windows 项目，再从项目旁打开终端或编辑器。在普通终端中可以使用客机里的 Linux 工具。 |
| **内置浏览器** | 在左侧「浏览器」打开普通或无痕窗口。普通浏览器可保留登录，无痕窗口适合临时会话。浏览器下载可以从下载入口查看，并按需保存到 Windows 指定目录。 |
| **插件与桌面应用** | 在「插件 → 插件市场」查看权限和运行要求，安装 Codex、Antigravity 等组件。桌面应用可继续从侧栏打开。 |
| **Tailscale** | 从「Tailscale」按提示让环境接入你自己的私网。 |

## 更新、迁移与备份

- **覆盖升级**　从「设置 → 检查更新」查看新版。旧版用户可从发行页下载 Windows x64 EXE 手动更新。保存工作并退出 Islet，运行新安装包覆盖到原程序目录，继续使用已有的环境存储目录。
- **迁移环境**　从「设置 → 环境与恢复」查看当前的环境存储位置。需要换盘时，选择另一块本地磁盘上的专用空文件夹，按提示迁移。
- **备份**　先停止环境，再备份环境存储目录、本地配置和共享项目的 Windows 原目录。恢复密钥单独保存。

## 常见问题

| 遇到的情况 | 可以怎么处理 |
| --- | --- |
| 提示虚拟化不可用 | 核对 BIOS 或 UEFI 的虚拟化开关及 Windows 虚拟机监控程序平台，重启后再试。 |
| 安装卡在 55% 或某个软件包 | 打开「操作详情」查看当前包和错误。出现下载超时或连接中断时，核对应用中的代理出口后，点「继续安装」。 |
| 重装后找不到原来的环境目录 | 如果旧环境在外接磁盘，接回后再启动 Islet。要创建新环境时，在向导里选择新的本地目录。 |
| 浏览器已授权，账号列表还没更新 | 回到对应账号管理面板查看回调或保存状态。按界面提示补充回调地址或授权码。 |

反馈时可以附上 Islet 版本、Windows 版本、复现步骤和报错原文。提交截图或诊断包前，请移除账号信息、授权链接、代理凭据和恢复密钥。[提交问题](https://github.com/CyanQX/Islet/issues/new)

## 项目与许可

Islet 基于 Claude Cage。此仓库提供 Windows 安装包、版本记录和使用指南。随包第三方组件的许可和对应材料请参阅发行说明。[本仓库许可](LICENSE) · [Claude Cage 上游项目](https://github.com/Lee-xeo/Claude-Cage)
