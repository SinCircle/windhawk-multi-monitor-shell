# 多屏随行 / Multi-monitor Shell

把 Alt+Tab、开始菜单、通知横幅、Win+N 通知中心和 Win+D 单屏显示桌面整合进一个独立 Windhawk 模组。

模组 ID：`multi-monitor-shell` · 版本：`0.3.3` · 目标平台：Windows 11 x64

它仍由 Windhawk 管理，可以单独安装、配置、启停和继续开发。

模组源码：[multi-monitor-shell.wh.cpp](multi-monitor-shell.wh.cpp) · [验证记录](VALIDATION.md) · [上游来源与许可证](THIRD_PARTY_NOTICES.md)

## 功能与默认设置

| 功能 | 显示位置 | 窗口范围 |
|---|---|---|
| Alt+Tab | 鼠标所在屏幕 | 仅该屏幕的窗口 |
| Win+Alt+Tab | 主屏幕 | 所有屏幕的窗口 |
| 开始菜单 | 鼠标所在屏幕 | 保留 Windows 原生菜单内容 |
| 通知横幅 | 鼠标所在屏幕 | 保留 Windows 原生通知内容与动画 |
| Win+N 通知中心 | 鼠标所在屏幕 | 保留 Windows 原生通知列表与日历 |
| Win+D 显示桌面 | 鼠标所在屏幕 | 当前虚拟桌面有可收起的窗口时收起它们，桌面空出后再按只恢复这块屏幕最近收起的一批 |

Alt+Tab 默认值保留了整合时原模组的现有配置。位置和窗口范围可以分别调整，例如将 Alt+Tab 的窗口范围改为“所有屏幕”。

开始菜单还支持“主屏幕”和“指定显示器”。指定显示器时，可用从 1 开始的枚举序号，也可用显示器接口名称片段；填写接口名称后优先按名称匹配。枚举序号可能不同于 Windows 设置中的显示器编号。需要查看接口名称时，填写一个临时名称、开启 Windhawk 模组日志并打开开始菜单，日志会列出枚举到的接口。

开始菜单在打开时选定屏幕，打开后不会随鼠标移动。找不到指定显示器、显示器中途断开、鼠标位置读取失败时，回退到原生行为。

0.1.1 修复开始菜单偶尔回到主屏：原生选屏函数返回 `false` 也可能表示无需切换，不能当成失败再次调用系统默认选屏。修正版按上游方式处理，保留已选定的屏幕。

五项功能可以分别关闭。通知横幅和 Win+N 通知中心共用“通知：显示位置”，可选择鼠标所在屏幕、主屏幕或指定显示器，独立于开始菜单的设置。保存设置会重新加载本模组，使设置变化与系统钩子同步。

0.2.0 在 Explorer 计算通知布局前选择显示器，由 Windows 使用目标屏幕的尺寸和缩放信息。通知不会因鼠标移动而持续追随；系统下一次重新定位时才重新选屏。本模组不改变勿扰、专注、应用通知权限等系统规则。

0.3.0 新增 Win+D 单屏显示桌面，也可在设置中改为“当前活动窗口所在屏幕”。每块屏幕分别记录恢复状态；原本已最小化的窗口不恢复，最大化窗口恢复为最大化。窗口跨越多屏时按 Windows 判定的所属显示器处理。工具窗口、隐藏窗口、其他虚拟桌面的窗口以及带有跨屏附属窗口的主窗口会跳过；管理员窗口可能受 Windows 权限限制而保持原状。这里处理的是 Win+D，不改任务栏显示桌面按钮或触控板手势。

该功能只在按键时枚举窗口，没有后台轮询、计时器或额外常驻线程。只在内存中保存待恢复窗口的标识和状态；窗口关闭、移屏或被手动恢复后会在后续操作中清理。关闭或重载模组时尝试恢复仍由它管理的窗口。

0.3.1 修复开机时任务栏或系统模块尚未就绪导致的初始化失败：后台等待依赖并自动重试，就绪后启动线程退出。同一系统模块的符号统一解析和缓存，避免各功能相互覆盖缓存；缓存按 PE/PDB 标识和符号列表校验，优先读取本地 PDB，不保存失败查询。

0.3.2 同步 Alt+Tab per monitor 1.2.1 的 Windows 11 更新兼容修复：在打开切换器时传入鼠标所在屏幕的原生显示器对象，由系统计算尺寸、位置与缩放。移除旧的窗口坐标钩子；查询失败时保留系统原生显示器。现有设置、窗口过滤、启动重试及其他功能保留。

0.3.3 将 Win+D 的恢复记录按虚拟桌面和显示器分别保存。收起 A 后打开 B，下一次 Win+D 收起 B，再按一次只恢复 B。

## 安装

1. 在 Windhawk 中关闭原版 **Alt+Tab per monitor**；若装有 **Start menu open location**、**Customize Windows notifications placement** 或 **Win+D per monitor**，也先关闭它们。保留原模组便于恢复。
2. 使用 Windhawk 的“创建新模组”，把 `multi-monitor-shell.wh.cpp` 全部内容粘贴到编辑器，替换模板。
3. 编译并启用，退出编辑模式。在模组列表中可看到 **多屏随行：Alt+Tab、开始菜单、通知与桌面**。
4. 打开该模组设置，确认五个功能开关及显示位置。

这是完整的单文件模组；安装时不需要复制 `tests`、`tools` 或外部头文件。不要同时启用会修改相同系统函数的原版模组。

恢复原行为：关闭本模组。恢复此前 Alt+Tab 配置：关闭本模组后重新开启原版 Alt+Tab per monitor。

## 构建与检查

要求：Windows x64、Windhawk 1.7.3（本机验证版本）及其编译器。符号检查额外需要 Python 3.8+ 和微软公共符号服务器的网络访问。

在项目文件夹中运行：

```powershell
# 构建 DLL，自动查找正在运行的 Windhawk
.\build.ps1

# 构建并运行隔离测试
.\build.ps1 -Test

# 额外验证当前 Windows 的全部必要内部符号
.\build.ps1 -Test -CheckSymbols

# 可选：短暂创建虚构测试窗口，验证真实双屏最小化和恢复；只操作这些测试窗口
.\build.ps1 -TestWindowFixtures

# Windhawk 未运行或安装在其他目录时
.\build.ps1 -WindhawkRoot 'D:\Programs\Windhawk' -Test
```

默认构建产物位于项目的 `work` 文件夹；可用 `-BuildDirectory` 指定其他目录。脚本只编译和测试，不安装模组、不更改注册表、不向 Explorer 注入代码。日常安装建议让 Windhawk 从源码编译并管理 DLL。

## 项目结构

```text
multi-monitor-shell.wh.cpp  完整模组，含中文设置和上游署名
build.ps1                  可复现的构建、测试和符号检查
tests/test-routing.cpp     直接包含生产源码的隔离测试
tests/test-show-desktop.cpp Win+D 状态测试和可选双屏窗口测试
tests/check-symbols.cpp    使用 DbgHelp 检查精确系统符号
tools/fetch-symbols.py     按本机 DLL 的 GUID 和 age 下载匹配 PDB
VALIDATION.md              本次验证结果与双屏验收步骤
THIRD_PARTY_NOTICES.md     上游版本、来源和许可证
LICENSE                    GPL-3.0 许可证全文
```

## 验证范围

0.3.2 已通过严格编译、43 组隔离回归和当前系统的 13 个必要符号检查。2026-11-16 本机更新前复现了鼠标位于副屏但 Alt+Tab 仍出现在主屏的问题；更新后通过实际 Alt+Tab 按键与原生窗口位置检查，确认切换器分别在鼠标所在的主屏、副屏打开。当前 Explorer 已加载新 DLL、就绪标记有效，设置保持不变；未重启 Explorer。详细环境和验收边界见验证记录。

0.3.1 已通过严格编译、原有 39 组隔离测试以及启动和缓存专项回归，并确认当前 Explorer 中的功能钩子就绪，完整保存 17 项符号缓存记录。整机重启后的自动加载仍待验证，详见 [VALIDATION.md](VALIDATION.md)。

0.3.0 已通过严格编译、39 组隔离测试和真实双屏测试窗口检查，并确认当前系统所需的 14 个符号全部存在。完整结果及实际安装验收状态见 [VALIDATION.md](VALIDATION.md)。

2026-10-13 已确认 0.3.0 在测试机器的 Explorer 中实际加载成功（Loaded）。0.1.1 的开始菜单连续打开选屏已由用户确认，0.3.0 保留该修复；通知横幅与 Win+N 的实际位置、裁切和长期稳定性仍待人工验收。Windows 更新可能改变内部函数；符号匹配只确认接口可定位，不保证未来版本的行为兼容性。

若某个启用功能缺少必要符号，0.3.1 会记录日志并退避重试，所有启用功能的必要符号解析完成后才统一安装钩子。Windhawk 的 Loaded 状态只代表模组已加载，功能是否就绪还需检查当前进程的 `shell-startup-state`；值为 `ready` 才代表这一步完成。可以关闭不兼容功能后继续使用其他功能。

## 开关已开启，但功能没有生效

Windhawk 显示“已启用”不代表功能已经就绪。0.3.1 会在后台等待任务栏和系统模块、解析符号及重试临时失败；日志和当前进程的 `shell-startup-state` 可区分 `waiting-for-shell`、`retrying` 和 `ready`，检查时也应核对 `shell-startup-pid` 与当前 Explorer PID 一致。首次使用或系统更新后，仍可能需要下载匹配的调试符号。

旧版本曾受下载中断及失败缓存影响。2026-10-08 在本机确认过 `twinui.pcshell.pdb` 只下载到 19,845,120 字节，完整文件是 32,780,288 字节，运行状态为 `explorer.exe|Unloaded`；当时通过补齐匹配 PDB、清理该模组的失败缓存并手动重新加载恢复。0.3.1 改用独立的完整地址缓存，不保存失败查询，也不再依赖旧版手动开关来重试初始化。

项目的 `-CheckSymbols` 使用项目构建目录中的独立缓存，不会自动把符号安装到 Windhawk 的缓存中。故“检查通过”与“Windhawk 已成功加载”是两个不同检查项。启用日志后应检查符号下载、初始化错误和实际进程加载状态，再判断是否为设置问题。

## 来源与许可

基于 L3r0y 的 [Alt+Tab per monitor 1.2.1](https://github.com/ramensoftware/windhawk-mods/blob/252ab7ccd45d327de7be502a255e1c9b126828df/mods/alt-tab-per-monitor.wh.cpp)（含 m417z 的选屏兼容修复）和 m417z 的 [Start menu open location 1.0](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/start-menu-open-location.wh.cpp)。

通知横幅定位入口参考 m417z 的 [Customize Windows notifications placement 1.2.4](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/notifications-placement.wh.cpp)；Win+N 路由依据本机系统符号与调用路径实现。

Win+D 的热键入口参考 easyatm 的 [Win+D per monitor 1.3.260330](https://github.com/ramensoftware/windhawk-mods/blob/df4fa4ff702cbeb34e8ec0eb2e1ae65dd3e26767/mods/win-d-per-monitor.wh.cpp)，按屏幕记录和恢复窗口的逻辑独立实现。

整体项目使用 GPL-3.0-only。Alt+Tab 部分保留 MIT 许可声明。具体来源及修改见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
