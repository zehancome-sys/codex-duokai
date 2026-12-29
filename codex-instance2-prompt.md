# 在 Windows 上创建数据完全隔离的 Codex 实例 2

请在当前 Windows 电脑上，为已安装的 OpenAI Codex 桌面端（MSIX / WindowsApps 版）创建一个独立的 Codex 实例 2，并完成验证。请直接执行必要操作，不要只给方案；整个过程中绝对不要关闭、重启、修改或影响当前正在运行的 Codex 主实例。

## 目标位置

实例 2 的最终根目录优先使用：

```text
D:\Codex-Data\Codex-Instance2
```

请根据本机实际情况调整盘符和数据根目录；如果 D 盘不可用，再使用：

```text
%USERPROFILE%\Codex-Instance2
```

不要把实例数据放在 AppData 下，避免 MSIX 文件系统虚拟化造成隔离失效。若目标目录已经存在，先只读检查其内容和归属，禁止覆盖或删除不属于实例 2 的文件。

## 1. 环境检查

1. 检查是否安装了 `OpenAI.Codex` MSIX 包。
2. 检查系统执行别名：

   ```text
   %LOCALAPPDATA%\Microsoft\WindowsApps\chatgpt-desktop.exe
   ```

3. 所有启动都必须调用 `chatgpt-desktop.exe` 别名，不要写死带版本号的 `C:\Program Files\WindowsApps\OpenAI.Codex_...` 路径，以便 Codex 更新后仍然有效。
4. 识别主实例进程和实例 2 进程，记录主实例 PID，后续验证它始终未被关闭或修改。
5. 不要复制主实例的登录凭据、Cookie 或账号状态；实例 2 必须保持独立登录。

## 2. 创建隔离数据目录

在根目录下创建：

```text
D:\Codex-Data\Codex-Instance2\codex-home
D:\Codex-Data\Codex-Instance2\user-data
```

启动实例 2 时同时设置：

- `CODEX_HOME=<根目录>\codex-home`
- `CODEX_ELECTRON_USER_DATA_PATH=<根目录>\user-data`
- `--user-data-dir="<根目录>\user-data"`

这样应分别隔离：

- Codex 登录态、配置、历史对话、Memory、SQLite、worktrees；
- Electron/Chromium 缓存、Cookie、窗口状态和单实例锁。

如果主实例存在以下基础配置，可以只复制这些配置文件，避免首次启动报错：

- `%USERPROFILE%\.codex\.env` → 新实例 `codex-home\.env`
- `%USERPROFILE%\.codex\.sandbox\setup_marker.json` → 新实例 `codex-home\.sandbox\setup_marker.json`

不要复制主实例的账号登录数据、历史数据库或应用缓存。

## 3. Windows 沙箱配置

优先使用 MXC 沙箱，避免新实例出现“Windows 设置未完成 / 设置已停止”。

在 `codex-home\config.toml` 中确保只有一个 `[windows]` 段：

```toml
[windows]
sandbox = "mxc"
```

如果需要验证沙箱，先使用实例 2 的独立目录做测试，确认状态为 `ready`，并确认实际命令能够成功执行。不要因为沙箱配置而修改主实例。

## 4. 创建专属托盘助手

创建：

```text
<根目录>\tray-helper.ps1
```

要求：

1. 文件编码必须是 UTF-8 with BOM，兼容 Windows PowerShell 5.1 中文菜单。
2. 严禁使用 Win32 `ShowWindow` 强行显示 Electron 已隐藏的窗口，这会导致渲染器假死。
3. 首次启动和唤醒都使用相同的 `CODEX_HOME`、`CODEX_ELECTRON_USER_DATA_PATH`，再次执行：

   ```text
   chatgpt-desktop.exe --user-data-dir="<user-data 路径>"
   ```

   依靠 Electron 的 `requestSingleInstanceLock` / `second-instance` IPC 原生唤醒后台窗口，不能杀进程，不能中断后台任务。
4. 使用基于实例根目录路径 SHA-256 的 Mutex，例如：

   ```text
   Local\CodexIsolatedTray_<hash>
   ```

   如果 Mutex 已存在，只触发一次原生唤醒，然后退出当前托盘助手，避免重复托盘图标。
5. 用 `System.Windows.Forms` 和 `System.Drawing` 绘制绿色圆形图标，并在图标中显示白色数字 `2`。
6. 左键点击托盘图标：打开或唤醒实例 2。
7. 右键菜单包含：

   - 打开 / 显示窗口（默认粗体项）
   - 重启 Codex 实例 2
   - 打开数据目录
   - 分隔线
   - 彻底退出 Codex 实例 2

8. 后台定时检测实例是否仍在运行。只能匹配：

   - 进程名为 `ChatGPT.exe`
   - 命令行包含当前实例 2 的 `user-data` 路径
   - 排除包含 `--type=` 的子进程

   结束进程时，只对这个主进程执行 `taskkill /PID <pid> /T /F`，绝不能误杀主实例。
9. 如果实例 2 已被外部彻底退出，托盘图标自动隐藏并退出。
10. 托盘助手不能让命令行窗口长期可见。

## 5. 创建启动、停止和快捷方式

在根目录创建：

```text
launch-codex-instance2.cmd
stop-codex-instance2.cmd
```

启动脚本必须使用自身目录 `%~dp0`，并通过隐藏的 PowerShell 启动托盘助手，例如：

```bat
start "" powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "%BASE_DIR%\tray-helper.ps1" -BaseDir "%BASE_DIR%"
```

停止脚本只能结束当前实例 2 的进程树，不能影响主实例。

创建快捷方式：

```text
Codex 实例 2.lnk
```

要求：

- 目标指向无控制台的启动入口；
- 窗口样式使用最小化或隐藏，不能出现黑框；
- 从当前 Codex 安装目录的 `app\resources\chatgpt-tray-dark.ico` 复制图标到实例目录，例如 `codex-white.ico`；
- 快捷方式使用本地复制的图标，不能直接依赖 WindowsApps 版本目录；
- 如果桌面已有同名快捷方式，先核对目标和图标路径，再安全更新，不要盲目覆盖。

## 6. 验证要求

完成后执行并记录：

1. PowerShell 语法解析，`tray-helper.ps1` 必须 0 个错误。
2. 检查文件编码，确认 `tray-helper.ps1` 具有 UTF-8 BOM。
3. 启动实例 2，确认产生独立的 SQLite、Electron `Default` 和 `Local State` 文件。
4. 确认实例 2 的数据没有写入主实例目录。
5. 确认托盘只有一个绿色数字 2 图标。
6. 点击窗口右上角 ×，确认窗口隐藏但进程和后台任务仍在。
7. 再次双击快捷方式或点击托盘图标，确认窗口原生唤醒，PID 不变，页面正常响应。
8. 测试重启和彻底退出，只结束实例 2 的进程树。
9. 重新检查主实例 PID、进程、配置和数据目录，确认主实例全程未被关闭、重启或修改。
10. 最后说明：

   - 实例 2 的最终根目录；
   - 创建的文件及快捷方式位置；
   - 日常启动、隐藏、唤醒、重启和彻底退出方法；
   - 是否需要实例 2 单独登录；
   - 所有验证结果和任何未完成事项。

如果发现路径、进程名或沙箱状态与预期不符，先停止会误操作主实例的步骤，说明具体检测结果，再继续能安全完成的部分。
