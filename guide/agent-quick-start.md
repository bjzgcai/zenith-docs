---
title: 快速开始：用编程 Agent 操作 Zenith
description: 为 Claude Code、Codex、Kimi Code、DeepSeek Harness 和 Antigravity 接入 Zenith，用日常语言查询资源、提交训练和管理开发机。
---

# 快速开始：用编程 Agent 操作 Zenith

接入后，你可以直接告诉 Claude Code、Codex、Kimi Code、DeepSeek Harness 或 Antigravity 要做什么，由它查询资源、提交训练和管理开发机。Agent 使用你的身份，只能执行你授权的操作。

## 选择接入方式

| 方式 | 适合什么情况 | 需要准备什么 |
| --- | --- | --- |
| **CLI 与 Skill（推荐）** | 可以在电脑上安装程序 | 运行一行安装命令，在浏览器中登录 |
| **OpenAPI** | 无法安装 CLI | 手动创建 Token，交给 Agent 所在的终端 |

两种方式选一种即可。CLI 会保存登录、检查参数并找回中断的操作，Skill 告诉 Agent 如何使用 CLI。

## 使用 CLI 与 Skill

### 第 1 步：安装（macOS 或 Linux）

1. 登录控制台，打开右上角头像菜单 **账号设置 → API Token**，在 **CLI 与 skill** 中点击 **复制一行安装命令**。
2. 在要安装的电脑上打开终端，粘贴并运行。命令仅供复制它的账号使用，10 分钟后失效。
3. 安装结束后按提示在浏览器登录。核对账号，输入终端显示的设备验证码，选择权限后点击 **授权并登录**。只查看资源选 **只读**，还要提交训练和管理开发机选 **用户**。

安装无需管理员权限，也不需要 Node.js 或 Go。平台开发机通常已预装 CLI，可直接从第 2 步开始。

### 第 1 步：安装（Windows） {#install-windows}

适用于 x64 或 ARM64 的 Windows 10（1803 或更高版本）和 Windows 11，需要 Windows PowerShell 5.1 或更高版本，并安装在本机 NTFS 磁盘上。

1. 在控制台的同一位置点击 **复制 Windows 安装命令**。
2. 打开 PowerShell，粘贴并运行。命令同样仅供本人使用，10 分钟后失效，不需要管理员权限。
3. 安装结束后按提示在浏览器登录，再打开新的 PowerShell 窗口。

没有看到这个按钮时，说明当前平台版本还没有提供 Windows 安装包，请使用 [OpenAPI](#使用-openapi)。Windows 上暂不支持 `zenith sdk install wandb`。

如果这行命令无法运行，请在控制台下载 Windows 安装包，解压后在该目录运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

### 第 2 步：检查登录

打开新终端，运行以下命令：

```bash
zenith --version
zenith auth status
zenith skill status
```

`auth status` 应显示你的账号和权限。`skill status` 中 `current` 和 `linked` 都表示 Skill 已就绪。`shared` 一行供 Codex、Kimi Code、DeepSeek Harness 和 Antigravity 使用，`claude` 一行供 Claude Code 使用。没有安装 Claude Code 时，`claude` 显示 `missing` 是正常的。

::: tip 使用非默认站点
CLI 默认连接正式站。从其他站点安装时，请先将 `ZENITH_SITE` 设为该站点的接口地址，例如 `https://zenith.example.com/pt/api2`，再运行命令和启动 Agent。
:::

### 第 3 步：开启新会话并提出需求

安装前已打开的 Agent 会话不会加载新 Skill，请开启新会话。可以从这些需求开始：

- “我在 Zenith 上还剩多少卡时？按项目列出来。”
- “列出我正在运行的训练。最近失败的那个，看看日志，告诉我原因。”
- “用某某项目提交一个单机 8 卡的训练，先给我看预览，不要提交。”
- “停掉我的开发机 my-gpu。停之前告诉我会影响什么。”

说清项目、卡数、镜像和远端代码目录，Agent 就不用反复询问。电脑上的代码和数据不会自动上传，训练前请放进镜像或已挂载的存储。

::: warning 提交前核对目标和费用
提交训练和创建开发机会使用真实资源。请先让 Agent 给出预览，核对项目、规格和扣费来源。停止、改配或删除前，核对机器名称和 ID。
:::

### 更新

```bash
zenith update
```

CLI 和 Skill 会一起更新。更新后开启新的 Agent 会话。更多命令见 [CLI 与 Agent Skills 工作流](/guide/cli-workflows)。

## 使用 OpenAPI

### 第 1 步：创建 Token

1. 打开 **账号设置 → API Token**，点击 **新建 Token**。
2. 填写名称和有效期。默认权限为只读，只增加这次需要的权限，例如提交训练加选 **新建与提交训练任务**，取消训练加选 **取消训练任务**。
3. 点击 **新建**，立即复制 Token，保存到密码管理器后点击 **我已保存，关闭**。

::: danger 不要把 Token 粘贴到对话中
对话内容会发送给模型服务，也可能留在历史记录里。请按下一步放进环境变量。如果已经粘贴过，请立即删除该 Token 并新建。
:::

### 第 2 步：放进环境变量 {#set-token}

下面的命令会等待你粘贴 Token。输入内容不会显示，也不会写入命令历史。

macOS 或 Linux（bash、zsh）：

```bash
printf 'Token: '; read -rs ZENITH_API_TOKEN; export ZENITH_API_TOKEN; echo
```

Windows PowerShell：

```powershell
$env:ZENITH_API_TOKEN = [System.Net.NetworkCredential]::new('', (Read-Host 'Token' -AsSecureString)).Password
```

在 PowerShell 中请用鼠标右键粘贴。

变量只在当前终端有效，关闭终端后需要重新设置。

::: warning 环境变量优先于 CLI 登录
在这个终端里运行 `zenith` 时，也会使用该 Token，而不是已保存的 CLI 登录。改用 CLI 前请打开新终端，或清除变量：bash 和 zsh 用 `unset ZENITH_API_TOKEN`，PowerShell 用 `Remove-Item Env:ZENITH_API_TOKEN`。
:::

### 第 3 步：把接入说明交给 Agent

1. 从**同一个终端**启动 Agent。
2. 回到控制台的 **API Token** 页面，点击 **复制 AI 接入说明**，粘贴到对话中。说明包含服务地址和使用规则，不含 Token。
3. 接着写出你的需求，例如“查一下我还剩多少卡时”。

Agent 会先阅读平台提供的指南，再按任务调用接口。接口和权限见[个人 API 与 AI 接入](/reference/personal-api)。

## 常见问题

### 提示找不到 zenith 命令

先打开新终端再试。仍找不到时，macOS 和 Linux 请将 `~/.local/bin` 加入 `PATH`，例如在 `~/.zshrc` 或 `~/.bashrc` 末尾添加下面一行，再打开新终端。

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Windows 上的命令位于 `%LOCALAPPDATA%\Zenith\bin\zenith.exe`。请检查该目录是否在用户的 `PATH` 中。

### 安装命令提示下载失败或已失效

命令 10 分钟后失效。请回到控制台重新复制，不要使用他人转发的命令。

### Agent 没有使用 Zenith Skill

1. 运行 `zenith skill status`。
2. 如果你的 Agent 对应的一行显示 `missing` 或 `outdated`，运行 `zenith skill setup`。安装 CLI 之后才装 Claude Code 的，也需要运行一次。
3. 如果显示 `foreign`，说明该位置有你自己放入的 Skill。移走后再运行 `zenith skill setup`。
4. 开启新的 Agent 会话，在需求中写明“用 Zenith”。

### 提示权限不足（退出码 4）

换参数重试没有用。请到 **账号设置 → API Token**，找到对应的 Token 或 CLI 登录，点击 **调整权限**，增加提示中缺少的权限。指定的项目被拒绝时，请联系项目负责人，不要让 Agent 去掉项目后重新提交。

### 超时后不知道操作是否成功

不要重新提交，否则可能重复创建资源并计费。使用 CLI 时，告诉 Agent“找回刚才的操作”，或用提交时的意图名称自行查询：

```bash
zenith operations recover --intent "$INTENT" --wait
```

使用 OpenAPI 时，让 Agent 用原来的 `Idempotency-Key` 查询操作结果。详见[回执恢复](/guide/cli-workflows#回执恢复)。

### Agent 读不到 Token 或无法连接平台

有些 Agent 会限制命令联网或读取环境变量。请按 Agent 的提示批准访问，并确认它是从设置变量的终端启动的。不要为了绕过限制而把 Token 写进对话或代码。
