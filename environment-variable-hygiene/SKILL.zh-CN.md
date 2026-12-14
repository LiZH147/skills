---
name: environment-variable-hygiene
description: 跨平台检查、设置和恢复环境变量，适用于 Codex、Claude Code、Pi、IDE、构建和测试工具及项目脚本。优先使用进程级临时设置，并排查变量泄漏对其他程序的影响。
---

# 环境变量管理

当任务涉及读取或修改环境变量时使用本技能，包括 Codex、Claude Code、Pi 等 AI 编码工具，IDE、终端、插件、hooks、项目启动脚本、构建和测试配置，以及排查一个工具为何影响其他程序。

## 选择合适的作用范围

临时设置优先限定在当前命令或进程。子进程通常会继承启动它的进程环境，因此在构建或测试命令外层设置变量，就能让该命令及其子进程使用设置，而不影响其他新启动的应用。

- 一次性运行、调试、构建和测试使用命令级或进程级设置。
- 只有目标行为需要持续保留给当前用户时，才写入用户级 shell 配置或操作系统用户设置。
- 只有确实需要影响整台电脑的所有用户时，才修改系统级设置。

修改前先读取目标变量在相关作用范围内的当前值。保留无关值，尤其是编辑 `PATH` 时。不要覆盖已有内容。临时设置应保存原值，并在成功、失败或中断时恢复。

不要把临时测试参数写入用户级或系统级设置。不要用持久化命令保存一次性值。如果任务明确要求持久设置，应先说明影响范围，尽量只修改指定变量，并保留恢复原值的方法。

## 隔离构建和测试环境

在 POSIX shell（如 macOS 和 Linux 的常见 shell）中，可把变量放在单条命令前面。它只提供给该命令及其子进程：

```sh
TOOL_SETTING='temporary value' python -m pytest
```

在 PowerShell 中，`$env:NAME` 修改当前 PowerShell 进程的环境。把命令放在 `try` 中，并在 `finally` 中恢复原值：

```powershell
$oldValue = [Environment]::GetEnvironmentVariable('TOOL_SETTING', 'Process')

try {
    $env:TOOL_SETTING = 'temporary value'

    # 在这里调用实际的构建、测试或启动命令。
    # 子进程会继承 TOOL_SETTING。
}
finally {
    if ($null -eq $oldValue) {
        Remove-Item Env:TOOL_SETTING -ErrorAction SilentlyContinue
    } else {
        $env:TOOL_SETTING = $oldValue
    }
}
```

在 `cmd.exe` 中，用 `set NAME=value` 为当前命令会话临时设置变量，再从该会话启动目标命令。避免使用会写入持久设置的命令来配置一次性任务。

对于构建工具、AI 编码代理或 IDE 启动的命令，把环境设置放在实际启动该命令的进程作用域内。Codex、Claude Code、Pi、插件、hooks 和 IDE 终端都按同一原则排查，不假定某个具体工具会如何设置环境。使用工具提供的项目级或单命令环境配置时，先确认其作用范围。并行项目或测试可能写入可变数据时，为每次运行动态创建独立目录。不要让无关应用共用测试数据目录。只为确实需要的命令附加调试参数。

## 使用可迁移的路径

不要在技能、脚本或命令模板中写入某台电脑的用户名、盘符、项目绝对路径或应用安装位置。根据用途动态构造路径：

- 项目内文件从当前项目根目录或脚本自身位置派生。
- 临时文件从系统提供的临时目录派生，例如 PowerShell 的 `$env:TEMP` 或 POSIX 系统的 `mktemp -d`。
- 用户数据目录使用操作系统提供的用户目录变量或标准目录接口。
- 拼接路径时使用当前语言或 shell 的路径工具，例如 PowerShell `Join-Path`、Python `pathlib`。

示例：

```powershell
$testDataFolder = Join-Path $env:TEMP ('tool-test-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $testDataFolder -Force | Out-Null
```

如果确实需要提及某个具体机器的路径，只把它作为诊断记录，不要放进可复用的操作命令。模板中用变量或明确的占位符表示用户需要自行提供的值。

## 排查意外影响

当构建、测试或某个应用改变了其他程序的行为时：

1. 只读取与问题相关的变量，并检查当前进程、用户和系统作用范围。不要把整份环境变量输出到日志，因为其中可能包含令牌或其他秘密。
2. 检查相关应用的启动参数、日志时间、项目脚本、`.env` 文件，以及代理、IDE、插件、hooks 和 shell 的启动配置，寻找变量写入位置。
3. 判断变量控制的是程序搜索路径、运行时位置、用户数据目录，还是传给子进程的参数。相似名称可能控制不同内容。
4. 只有确认变量是本次问题的遗留设置后才清理。先记录原值，并保留恢复办法。路径名称或时间相关性只能作为线索，不能单独证明由哪个工具写入。
5. 完全重启受影响的应用，并确认新进程获得预期值、问题已经消失。

更改持久设置不会更新已经运行的终端、桌面壳层或应用所持有的环境副本。需要从干净环境启动目标程序，或重启会继续传递旧环境的启动进程。诊断时应区分已保存的变量值和现有进程实际继承的值。

Codex、Claude Code、Pi 及其他代理或 IDE 可能会继承启动器的环境，并把它传给执行的 shell、hooks 或子进程。排查时沿实际进程链追溯环境来源，查看启动器、项目配置、hooks 和 shell 配置。不要因为问题在某工具运行后出现，就直接认定该工具写入了持久变量。

## WebView2 案例

Windows 上的 `WEBVIEW2_USER_DATA_FOLDER` 指定 WebView2 浏览器配置数据的根目录，其中包含 Cookie、本地存储和缓存等数据。用户级设置会影响之后启动的 WebView2 应用，可能让多个应用共用项目测试目录。临时测试应使用进程级变量，并为测试或应用单独构造目录。

`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` 会把浏览器参数传给从该环境启动的 WebView2 应用。诸如 `--disable-gpu` 或远程调试端口的参数，应只提供给需要它们的测试进程。

WebView2 运行时安装位置由另一套机制选择。检查 `msedgewebview2.exe` 的实际可执行文件路径和版本来识别运行时。检查其命令行中的 `--user-data-dir=` 来确认正在使用的数据目录。

本技能来自一次排查，当时用户级 `WEBVIEW2_USER_DATA_FOLDER` 指向了项目测试数据目录，`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` 又给 WebView2 进程附加了调试参数。两个桌面应用都出现极小窗口，其中一个日志记录了 WebView2 创建失败。清理用户级临时设置并在干净环境中启动后，CC-Switch 使用了自己的数据目录和新版 WebView2 运行时。原始变量由哪个工具写入尚未确认。

WebView2 故障重启后，检查应用数据目录、运行时版本、窗口尺寸和最新日志。如果需要重置应用配置目录，先备份；重置无效时恢复备份。

Clash Verge 退出并重启前端时，可能会同时重启它管理的代理核心并造成短暂断网。重启后检查核心和代理状态。不要独立结束 `verge-mihomo.exe`，除非这属于用户授权的修复步骤。
