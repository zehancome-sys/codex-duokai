# 🧩 Codex Instance 2 Prompt

> 一份可以直接发送给 Codex 的 Windows 配置提示词，用来创建一个**数据完全隔离、可一键启动、支持无损唤醒和安全退出**的 Codex 桌面端实例 2。

适用于通过 **MSIX / WindowsApps** 安装的 OpenAI Codex 桌面端。你可以把它当作一份可复用的部署清单：复制、粘贴、检查、执行，然后验证结果。🚀

## 📦 仓库内容

| 文件 | 用途 |
| --- | --- |
| [`codex-instance2-prompt.md`](codex-instance2-prompt.md) | 完整的中文执行提示词，可直接发送给 Codex |
| [`README.md`](README.md) | 使用说明、设计思路、验证项目和安全提醒 |

## ⚡ 三步开始

1. 打开 [`codex-instance2-prompt.md`](codex-instance2-prompt.md)。
2. 复制全文，发送给当前 Windows 电脑上的 Codex。
3. 让 Codex 先做只读检查，再创建、启动并验证实例 2。✅

默认数据目录是：

```text
D:\Codex-Data\Codex-Instance2
```

可以按本机磁盘情况改成其他**非 `AppData`** 路径。若要创建实例 3、4 等，请把提示词中的实例编号、目录名、托盘图标数字和脚本文件名一起替换。🔢

## 🧭 提示词会要求 Codex 完成什么？

### 🔍 先检查环境

- 确认已安装 `OpenAI.Codex` MSIX 包。
- 确认系统执行别名 `chatgpt-desktop.exe` 可用。
- 记录主实例进程，整个过程不关闭、不重启、不修改主实例。
- 不复制主实例的登录凭据，实例 2 保持独立登录。🔐

### 🗂️ 隔离两类数据

- `CODEX_HOME`：隔离配置、登录态、历史对话、SQLite、Memory 和 worktrees。
- `CODEX_ELECTRON_USER_DATA_PATH` + `--user-data-dir`：隔离 Electron/Chromium 缓存、Cookie、窗口状态和单实例锁。
- 只复用必要的基础环境配置，不复制账号数据库和应用缓存。🧱

### 🖥️ 管好窗口和托盘

- 创建独立的绿色数字 `2` 托盘助手。
- 使用 Electron 原生单实例 IPC 唤醒隐藏窗口。
- 禁止用 Win32 `ShowWindow` 强行拉起 Electron 隐藏窗口，避免渲染器假死。
- 使用路径哈希 Mutex 防止重复托盘图标。
- 只匹配当前 `user-data` 路径对应的 `ChatGPT.exe`，避免误杀主实例。🛡️

### 🧪 处理 Windows 沙箱

提示词优先使用 MXC Windows 沙箱，专门覆盖“Windows 设置未完成 / 设置已停止”这类新实例初始化问题。Codex 需要先用实例 2 的独立目录验证沙箱状态和实际命令执行结果。🧰

### 🖱️ 提供日常入口

提示词会要求创建：

- `launch-codex-instance2.cmd`：无黑框启动；
- `stop-codex-instance2.cmd`：只停止实例 2；
- `Codex 实例 2.lnk`：使用本地托盘图标副本，避免 Codex 更新后图标失效。

托盘菜单包括：打开窗口、重启实例、打开数据目录和彻底退出。🎛️

## ✅ 验收清单

完成后，Codex 需要验证：

- [ ] PowerShell 脚本语法为 0 个错误；
- [ ] `tray-helper.ps1` 使用 UTF-8 with BOM；
- [ ] 实例 2 生成独立的 SQLite、Electron `Default` 和 `Local State`；
- [ ] 主实例数据目录没有被写入；
- [ ] 托盘只有一个绿色数字 `2` 图标；
- [ ] 点击 × 后进程仍在，后台任务不中断；
- [ ] 再次启动可以原生唤醒，PID 保持不变；
- [ ] 重启和彻底退出只结束实例 2 的进程树；
- [ ] 主实例 PID、配置和数据目录全程未改变。🎯

## 🔐 安全提醒

这是公开仓库。这里**不应出现**以下内容：

- SSH 私钥、公钥、API Key、访问令牌或密码；
- `.env`、Cookie、登录数据库、聊天记录或 SQLite 数据库；
- 本机运行日志、截图，或包含真实用户名、内部地址和个人目录的诊断文件。

实例 2 首次使用时需要独立登录。公开仓库里的提示词不能替代对命令和脚本的人工审阅；执行前请确认目标路径、进程匹配规则和主实例保护逻辑。🔒

## 🌐 适用范围

当前版本针对：

- Windows 桌面系统；
- MSIX / WindowsApps 版 OpenAI Codex；
- 可调用 `chatgpt-desktop.exe` 的安装环境；
- Windows PowerShell 5.1 兼容的托盘脚本场景。

不同 Codex 版本、PowerShell 版本或 Windows 沙箱实现可能存在差异。遇到路径、进程名或沙箱状态不一致时，应先停在只读检查阶段，再根据实际结果调整。🧭

## 💡 小提示

- 只想快速使用？直接复制提示词全文即可。
- 想创建多个实例？复制整个提示词，并统一替换实例编号。
- 想迁移到另一块磁盘？只修改目标根目录，保留 `CODEX_HOME` 和 Electron 数据目录的双重隔离。
- 想检查是否安全？先看验收清单，再确认主实例 PID 和数据目录没有变化。✨

喜欢请给我点个 star！⭐
