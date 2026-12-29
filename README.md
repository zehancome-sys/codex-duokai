# Codex Instance 2 Prompt

一份可以直接发送给 Codex 的 Windows 配置提示词，用于创建一个与主实例数据隔离的 Codex 桌面端实例 2。

## 文件

- [`codex-instance2-prompt.md`](codex-instance2-prompt.md)：完整的中文执行提示词。

## 使用方法

1. 打开 `codex-instance2-prompt.md`。
2. 复制全文，发送给当前 Windows 电脑上的 Codex。
3. 如果要创建实例 3、4 等，把提示词中的实例编号、目录名、托盘图标数字和脚本文件名统一替换。
4. 根据本机磁盘情况调整目标根目录。提示词默认使用 `D:\Codex-Data\Codex-Instance2`，也可以改成其他非 `AppData` 路径。
5. 让 Codex 先做只读环境检查，再执行创建和验证。

## 方案要点

- 使用 `chatgpt-desktop.exe` 系统执行别名，避免绑定带版本号的 WindowsApps 路径。
- 通过 `CODEX_HOME` 隔离 Codex 配置、登录态、历史对话、SQLite、Memory 和 worktrees。
- 通过 `CODEX_ELECTRON_USER_DATA_PATH` 与 `--user-data-dir` 隔离 Electron/Chromium 数据。
- 使用 Electron 原生的单实例 IPC 唤醒隐藏窗口，不用 Win32 `ShowWindow` 强行拉起窗口。
- 使用独立托盘助手、路径哈希 Mutex 和严格的 `user-data` 进程匹配，避免托盘冲突和误杀主实例。
- 优先使用 MXC Windows 沙箱，处理新实例的“Windows 设置未完成 / 设置已停止”问题。
- 要求验证脚本语法、UTF-8 BOM、数据目录隔离、隐藏后唤醒、精准退出和主实例保护。

## 安全提醒

这是公开仓库。仓库只包含通用提示词和说明，不应提交以下内容：

- SSH 私钥、API 密钥、访问令牌或密码；
- `.env`、Cookie、登录数据库、聊天记录、SQLite 数据库；
- 本机运行日志、截图或包含个人路径和账号信息的诊断文件。

实例 2 不应复制主实例的登录凭据，首次使用时需要独立登录。公开仓库中的提示词不能替代对脚本和命令的人工审阅；执行前应确认目标路径、进程匹配规则和主实例保护逻辑。

## 适用范围

当前提示词针对 Windows 上通过 MSIX / WindowsApps 安装的 OpenAI Codex 桌面端，并假设系统存在 `chatgpt-desktop.exe` 执行别名。不同版本的 Codex、PowerShell 或 Windows 沙箱实现可能需要先做只读检查，再按实际结果调整。

喜欢请给我点个star~
