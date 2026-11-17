# PassiveWubi AI 协作上下文

> 目标读者：后续接手本仓库的 AI 编程代理。
>
> 基线：`main@aa86585`，应用 `v2.1.4`，2026-11-17。开始工作前先运行 `git status --short --branch` 和 `git log -3 --oneline --decorate`，确认基线是否变化。

## 1. 如何使用本文

本文记录已经验证的产品意图、运行行为、架构契约、构建方式和已知缺陷。它不是替代源码的规格幻想；遇到冲突时按以下优先级判断：

1. 用户在当前任务中的明确要求。
2. 仓库中的实际代码、测试和 Git 历史。
3. 本文、README、ABOUT、CHANGELOG。

如果实现与本文不一致，应先用代码和真实运行验证，再更新实现或文档。不要把“文档写了”当成功能一定已实现。

## 2. 不可混淆的项目事实

- 英文名：`PassiveWubi`。
- 中文名：`肌忆五笔`。
- 语言是 **Dart**，不是 Draft。
- Flutter `3.47.9`，Dart `3.13.7`，Material 3 桌面应用。
- 当前是 Flutter 3.x 工程，不是 C# 主力工程。C#/Avalonia 仅在 `v1.2.0` 及更早标签中。
- 官方平台是 Windows 10/11 x64 和 Ubuntu 22.04/24.04 x64。
- Linux 当前只正式考虑 Ubuntu，不要把“Linux”直接扩写成对所有发行版的支持。
- 微软 Windows 是最终 Release 汇总与附件上传入口；Ubuntu 负责 Linux 构建测试和 `.deb`。
- 源码中禁止存放可运行二进制；`build/`、`dist/` 均被忽略。
- MIT License，需要保留第三方 MIT 许可证和版权声明。

## 3. 必须保持不变的产品约束

以下约束优先级高于局部重构偏好：

1. 主窗口不置顶。
2. 置顶学习键盘独立于主窗口，并可与主窗口同时显示。
3. 键盘显示/隐藏由主窗口与托盘统一控制。
4. 关闭主窗口只隐藏到托盘，不结束进程；退出必须有明确入口。
5. 学习键盘以实际字根表为核心，主内容不能改成助记歌。
6. 支持 86 版、98 版、新世纪版；切换后键盘和练习内容都要跟随版本。
7. 置顶键盘支持透明度、整体缩放、自由拖动、置顶、无任务栏按钮。
8. 主界面支持统一暗色/浅色切换。
9. 图标统一为橙色圆角矩形 + 白色“五”，`#F57C1F` 是当前品牌底色。
10. 普通运行数据必须位于程序同级的 `PassiveWubiData/`，不能散落到 AppData、XDG 数据目录或 `$HOME` 的业务代码路径。
11. Windows 发布 ZIP；Ubuntu 发布 `.deb`，且 Release 必须同时包含 Windows、Ubuntu 包和校验文件。
12. 开机自启动是操作系统集成，不属于普通运行文件例外；Windows 用 HKCU Run，Linux 用 XDG autostart。
13. About、README 和 CHANGELOG 需保留对王永民、DeepSeek V4 Flash、ChatGPT Codex 的致谢。

## 4. 仓库地图与关键入口

```text
pubspec.yaml                          Flutter 依赖、版本、资产注册
lib/main.dart                         主/键盘双引擎入口
lib/app.dart                          MaterialApp、主窗口、托盘、窗口接线
lib/core/app_settings.dart            AppSettings 与枚举
lib/core/storage.dart                 便携存储、JSON、日志
lib/core/runtime.dart                 ChangeNotifier 设置容器
lib/core/window_bridge.dart           窗口角色和 MethodChannel 定义
lib/core/keyboard_data.dart           26 键映射和字根聚合
lib/core/practice_data.dart           题库模型、类别、速度算法
lib/core/practice_session.dart        答题、判分、轮转
lib/core/update_service.dart          GitHub Release 检查和版本比较
lib/core/startup_service.dart         Windows/XDG 自启动
lib/core/single_instance.dart         localhost 单实例
lib/ui/main_shell.dart                左侧导航与四个主页面
lib/ui/practice_screen.dart           速度/键位练习 UI 和状态机
lib/ui/overlay_window_app.dart        键盘窗口原生属性与通道响应
lib/ui/overlay_screen.dart            键盘内容和视觉
assets/data/practice-data.json        三版本数据
assets/icons/                         品牌图标 SVG/PNG/ICO
windows/                              Flutter Windows runner
linux/                                Flutter Linux runner
third_party/window_manager/           固定来源的路径依赖
packaging/linux/build_deb.sh          Ubuntu 安装包
scripts/build_flutter_windows.ps1     Windows ZIP/哈希
.github/workflows/build.yml           Windows 持续构建
.github/workflows/release.yml         双平台 Release
test/practice_data_test.dart          当前全部自动化测试
```

dependencies：

- `desktop_multi_window ^0.3.1`
- `tray_manager ^0.8.3`
- `window_manager` 路径依赖 `third_party/window_manager`
- `http ^1.6.0`
- `url_launcher ^6.3.3`
- `path ^1.9.1`
- `shared_preferences ^2.5.6`（目前业务存储未使用它）
- `flutter_localizations`
- `cupertino_icons ^1.0.8`

## 5. 启动与双窗口生命周期

### 5.1 入口分支

`lib/main.dart` 初始化 Flutter 和 `windowManager`，然后通过当前引擎的 `arguments` 判定窗口角色：

```text
空参数或非法参数    -> main
{"kind":"keyboard"} -> keyboard
```

主窗口流程：

1. `SingleInstance.acquire()`；已有实例则向端口 `47832` 写入 `show` 并退出。
2. `AppStorage.create()` 验证程序目录可写。
3. 加载 `settings.json` 和 `PracticeCatalog`。
4. 写主窗口启动日志。
5. `runApp(PassiveWubiApp(...))`。

键盘窗口流程：

1. 不执行主窗口单实例检查。
2. 从同一 `PassiveWubiData` 读取设置和题库。
3. 写键盘窗口启动日志。
4. `runApp(OverlayWindowApp(...))`。

### 5.2 主窗口初始化

- 原生窗口：`1120×760`，最小 `900×640`，居中，普通标题栏。
- `setPreventClose(true)`，关闭事件转为 `hideToTray()`。
- 托盘初始化失败只写日志，主界面仍可运行。
- `showKeyboardOnStartup=true` 时自动创建并显示键盘。
- 首次启动标记 `hasCompletedFirstRun=true` 并保存；没有向导页。
- `autoCheckUpdates=true` 时延迟 4 秒检查更新，只写日志。

### 5.3 键盘创建与显隐

- `WindowController.create(WindowConfiguration(hiddenAtLaunch:true, arguments: keyboardWindowArguments))`。
- 主窗口使用 `Completer<void> _overlayReady` 等待键盘发出 `overlayReady`。
- 显示前等待最多 12 秒，然后推送设置并调用 `controller.show()`。
- 如果等待失败，只记录 `Unable to show keyboard window.`，主程序不崩溃。
- 键盘关闭请求由键盘发送 `hideOverlay`；主窗口更新 `_overlayVisible=false`。
- 键盘顶部拖动由 `windowManager.startDragging()` 处理。
- 键盘移动停止 350 ms 后发送 `overlayMoved`，主窗口保存坐标。

### 5.4 通道协议

通道名不能随意改动：

```text
passivewubi/window-settings
passivewubi/window-commands
```

主 -> 键盘：

- `applySettings`，argument 为完整的 `AppSettings.toJson()`。

键盘 -> 主：

- `overlayReady`
- `showMain`
- `hideOverlay`
- `overlayMoved`，argument 为 `{left: num, top: num}`

### 5.5 退出

`exitApplication()` 幂等，顺序为：

1. 保存设置。
2. 写退出日志。
3. 隐藏键盘。
4. 销毁托盘。
5. `windowManager.destroy()`，异常时 `exit(0)`。

不要让托盘“退出”退化成隐藏窗口，也不要让窗口关闭默认销毁主进程。

## 6. 设置模型与真实语义

`AppSettings` 当前 JSON 字段：

| 字段 | 类型 | 默认值 | 归一化/说明 |
| --- | --- | --- | --- |
| `edition` | enum name | `v86` | `v86/v98/newCentury` |
| `theme` | enum name | `dark` | `dark/light` |
| `keyboardOpacity` | double | `0.90` | clamp 0.25–1.0 |
| `keyboardScale` | double | `1.0` | clamp 0.60–1.45 |
| `showSimpleCodes` | bool | `true` | 键盘一级简码标签 |
| `showRootTable` | bool | `true` | 键盘字根文本 |
| `passiveHighlight` | bool | `true` | 5 秒轮换高亮 |
| `showKeyboardOnStartup` | bool | `true` | 主程序启动后显示键盘 |
| `autoCheckUpdates` | bool | `true` | 启动 4 秒后静默检查 |
| `launchAtStartup` | bool | `false` | 当前持久化但未被启动服务使用 |
| `hasCompletedFirstRun` | bool | `false` | 首次运行标记，无引导 UI |
| `keyboardLeft` | double | `-1` | 负值表示未保存位置 |
| `keyboardTop` | double | `-1` | 负值表示未保存位置 |

保存行为：

- `runtime.update(mutator)` 修改后立即 `normalize/save/notifyListeners`。
- `saveSettings` 缩进写入 JSON，flush；异常被吞掉。
- 读取损坏 JSON 会回退默认设置，不备份坏文件。
- 主/键盘窗口会各自读取一次，之后主窗口以 60 ms 防抖推送覆盖键盘状态。

## 7. 键盘领域模型

`keyboardRows` 固定三排：

```text
Q W E R T Y U I O P
A S D F G H J K L
Z X C V B N M
```

固定键名：

```text
Q金 W人 E月 R白 T禾 Y言 U立 I水 O火 P之
A工 S木 D大 F土 G王 H目 J日 K口 L田
X纟 C又 V女 B子 N已 M山 Z学习键
```

固定一级简码为传统 25 键映射；Z 键为空。

`buildKeyboardKeys(edition)` 会遍历当前版本 `rootChars`，按 `code.toUpperCase()` 分组，把 `prompt` 以空格连接。若某键没有字根，则回退到五笔键名。不要从 `mnemonics` 生成置顶键盘字根，因为产品明确要求“实际字根，不显示助记歌”。

键盘逻辑画布 `1240×520`；窗口尺寸等于逻辑尺寸乘 `keyboardScale`。`FittedBox` 负责适配；内容 UI 不做系统窗口透明度，`Opacity` 应用于 Flutter 内容。

当前字体近似值：

- 键名字：21 px
- 字母键：15 px
- 字根：11.2 px，最多 5 行，`fade`
- 一级简码：10.5 px
- 分区标签：8.5 px

修改字体时同时检查 60% 和 145% 缩放下是否截断，以及 1240×520 内容在 Windows/Linux 是否出现额外透明边。

## 8. 主界面信息架构

`MainShell` 内部状态直接切换四个 section，没有路由栈：

```text
keyboard/settings  -> 键盘与学习
practice           -> 打字练习
about              -> 关于
changelog          -> 更新日志
```

始终存在的顶栏：

- 当前 section 标题和说明。
- 深色/浅色切换按钮。
- 显示/隐藏键盘按钮。

设置页：

- Hero 卡片显示产品文案和当前版本。
- 版本 ChoiceChip。
- 透明度、大小 Slider。
- 一级简码、字根表、潜移默化 Switch。
- 启动显示键盘、自动更新、登录自启动 Switch。
- 打开今日日志、打开日志目录、完全退出。

练习页：

- `SegmentedButton<PracticeMode>`：速度测试/键位练习。
- 速度测试和键位练习共用同一个 State，因此切换页面不会立即销毁当前 State。

关于页：

- 产品身份、版本、平台、存储与许可证。
- GitHub 仓库、今日日志。
- 对王永民、DeepSeek V4 Flash、ChatGPT Codex 的致谢。
- 手动更新检查和发布页入口。

更新日志页：

- 当前是硬编码的 v2.1.4 摘要，日期写死为 2026-11-11。
- 修改根目录 `CHANGELOG.md` 不会自动修改这里。

## 9. 练习领域与状态机

### 9.1 类别枚举

```text
CharacterExercise:
  formingRoot      成字字根
  keyName          键名字
  common           常用字
  level1           一级简码
  level2           二级简码
  level3           三级简码
  identification   识别码
  difficult        难拆字

PhraseExercise:
  two              二字词组
  three            三字词组
  four             四字词组
  mixed            混合词组
  mixedShuffled    混合乱序
```

`PracticeKind`：

```text
mnemonic   显示 mnemonics.text，正确答案为 key.toLowerCase()
root       使用 rootChars，显示 prompt，答案是所属键字母
character  使用当前 CharacterExercise 对应列表
phrase     使用当前 PhraseExercise 对应列表
```

### 9.2 判断题和编码题

- `keyNames` 被用作“键名字”练习，虽然实际 code 是四字母，例如 `NNNN`。
- “口诀”和“字根”练习的题目 code 是单键字母。
- “拆字”和“词组”的 code 是完整五笔编码。
- 判分统一为 `trim().toLowerCase()` 后字符串完全相等。
- 不会自动纠正常见错误、插入空格或校验编码合法性。

### 9.3 Session 行为

`PracticeSession` 构造时过滤空 prompt/code，可选初始洗牌。字段：

```text
items, index, correct, attempts, started
```

提交：

```text
attempts += 1
correct += (normalized input == normalized expected) ? 1 : 0
```

`next()`：

- 前进一个 index。
- 未到末尾返回 true。
- 到末尾回到 0、洗牌、返回 false。

`restart()`：

- index/correct/attempts 清零。
- 更新 started。
- 立即洗牌。

当前 UI 调用的主要是构造函数和 `next()`；`restart()` 并未绑定到按钮。重新开始练习通常通过切换类别或重建页面完成。

### 9.4 速度测试

目标文本来源：

- `speedTestTexts[0..3]`。
- 自定义文本选项索引 `-1`。

运行参数：

- 分钟输入由 `int.tryParse().clamp(1, 50)` 限制，失败回退 3。
- 计时器周期 250 ms。
- 输入达到 `target.length` 自动结束。
- 用户可点“结束”提前结束。

算法：

```text
matchingPrefix = 比较 target 与 typed 到较短长度
correct = 相同位置字符相等的数量
accuracy = typed.isEmpty ? 0 : correct * 100 / typed.length
minutes = max(elapsedMs / 60000, 1/60)
cpm = correct / minutes
```

潜在边界：使用 Dart UTF-16 `String.length` 和索引，中文 BMP 字符通常正常，但 emoji 等代理对会被算作两个位置。

### 9.5 需要特别警惕的死代码

`practice_screen.dart` 中 `_highlightTimer` 每 5 秒更新 `_highlight`，但 `_highlight` 从未被 build 使用。它不影响当前 UI。若未来要实现“练习题目自动提示”，必须同时设计视觉层、用户可关闭设置和测试，不能只保留计时器。

## 10. 题库模型与数据规模

### 10.1 加载规则

`PracticeCatalog.load()` 从 Flutter asset 读取 JSON：

```text
assets/data/practice-data.json
```

源码字段到模型字段：

```text
keyNames       -> keyNames
rootChars      -> roots
formingRoots   -> formingRoots
commonChars    -> common
level1         -> level1
level2         -> level2
level3         -> level3
identification -> identification
difficult      -> difficult
mnemonics      -> mnemonics
words2         -> words2
words3         -> words3
words4         -> words4
```

### 10.2 当前数量

每个版本都有 969 条数据：

```text
keyNames 25
rootChars 100
formingRoots 100
commonChars 260
level1 25
level2 100
level3 100
identification 26
difficult 28
mnemonics 25
words2 60
words3 60
words4 60
```

### 10.3 数据事实

- `keyNames` 三版本完全相同。
- `level1` 三版本完全相同。
- 其余字段在版本间存在内容差异，但都需要来源审计。
- 编码重复在字根、简码和词组中可能正常；同一个字母键有多个字根，同一五笔码可能对应多个词条。
- 每版 `difficult` 有两个重复 prompt，需要在维护题库时确认。
- 当前没有题干来源 URL、来源版本、校对状态、更新时间或独立审计脚本。

如果任务是“完善根据字根表学习”，优先检查 `rootChars` 是否覆盖产品期望，而不要用 `mnemonics` 替代字根。

## 11. 存储、日志与操作系统集成

### 11.1 存储目录

`AppStorage.create()` 使用 `File(Platform.resolvedExecutable).parent`，不依赖当前工作目录：

```text
<program directory>/PassiveWubiData/
```

它会创建目录并写入 `.write-test-<pid>`。失败时抛 `StateError`，启动入口没有额外恢复逻辑。

Windows ZIP：程序目录必须可写。

Ubuntu DEB：程序在 `/usr/lib/passivewubi`，包脚本提前创建 `PassiveWubiData` 并 chmod 777。

### 11.2 日志

文件：

```text
PassiveWubiData/logs/PassiveWubi-YYYYMMDD.log
```

格式：

```text
2026-11-17T13:00:00.000 [INFO] message
```

打开日志：

- Windows：`explorer.exe <path>`
- Linux：`xdg-open <path>`

日志写入失败被吞掉。调试“日志为空/不存在”时，先检查程序目录权限和进程用户，而不是判断日志模块没有调用。

### 11.3 开机自启动

Windows：

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
Name: PassiveWubi
Command: "<Platform.resolvedExecutable>"
```

查询通过 `reg query`，设置通过 `reg add/delete`。

Linux：

```text
${XDG_CONFIG_HOME:-$HOME/.config}/autostart/passivewubi.desktop
```

文件 `Exec` 指向当前可执行路径。启动项状态每次页面创建时通过文件/注册表查询，不使用 `AppSettings.launchAtStartup`。

## 12. 更新与 GitHub

`UpdateService` 配置：

```text
currentVersion = 2.1.4
API = https://api.github.com/repos/CY68GI/PassiveWubi/releases/latest
fallback = https://github.com/CY68GI/PassiveWubi/releases/latest
timeout = 15s
User-Agent = PassiveWubi-Flutter/<currentVersion>
```

行为：

- API 200 时读取 `tag_name`、`html_url`。
- API 失败后依赖重定向最终 URL 的最后一段作为标签。
- 只会比较前三个数字段，例如 `v2.1.4-beta` 会被解析为 `2.1.4`。
- 自动检查只写日志。
- 手动检查只更新 About 页文字。
- 不下载、不安装、不校验附件哈希。

修改更新流程时至少考虑：

- API rate limit。
- 302 重定向。
- 私网代理和证书错误。
- Windows/Linux 资产选择。
- SHA-256 校验。
- 是否要通知用户。

## 13. 构建与发布

### 13.1 Windows

脚本：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_flutter_windows.ps1 -Version X.Y.Z
```

实际步骤：

1. `flutter pub get`
2. `flutter build windows --release`
3. 从 `build/windows/x64/runner/Release/*` 复制 bundle。
4. 复制 README、ABOUT、CHANGELOG、LICENSE。
5. 生成目录和 ZIP。
6. 生成 `.zip.sha256`。

当前 ZIP 名：

```text
dist/PassiveWubi-Flutter-v<version>-win-x64.zip
```

### 13.2 Ubuntu

```bash
flutter build linux --release
bash packaging/linux/build_deb.sh X.Y.Z
```

脚本使用：

- `dist/passivewubi-deb-X.Y.Z` 暂存。
- `dist/PassiveWubi-Flutter-vX.Y.Z-linux-amd64.deb` 输出。
- `/usr/bin/passivewubi` wrapper。
- `/usr/lib/passivewubi/passive_wubi` Flutter 二进制。
- `/usr/lib/passivewubi/PassiveWubiData` 可写目录。
- `.desktop`、SVG、man page、changelog、copyright、lintian override。
- 可选 `patchelf` 和 `strip`。

包控制字段：

```text
Package: passivewubi
Architecture: amd64
Section: education
Depends: libc6, libgtk-3-0, libstdc++6, libx11-6, libxi6
```

### 13.3 CI

`.github/workflows/build.yml`：

- main push / PR / dispatch。
- Windows only。
- Flutter 3.47.9。
- `pub get -> analyze -> test -> build windows`。

`.github/workflows/release.yml`：

- tag `v*` 或手动 dispatch 输入版本。
- Windows job 构建 ZIP。
- Ubuntu 24.04 job 构建 `.deb`。
- Windows release job 汇总附件并用 `gh release create/upload/edit`。
- 现有 Release 时 `gh release upload --clobber`。
- 新 Release 先 draft，上传成功后 `--draft=false`。

Ubuntu job 当前包含官方镜像替换、IPv4、重试和 10 分钟 APT 超时。历史上 Ubuntu runner APT 安装会卡住；不要把“附件已手动上传”误认为 Ubuntu 自动 job 正常。

## 14. 版本同步必须一次性完成

发布 `X.Y.Z` 前搜索并同步所有版本来源：

```powershell
rg -n "2\.1\.4|currentVersion|Version" pubspec.yaml lib scripts packaging README.md ABOUT.md CHANGELOG.md .github
```

至少检查：

- `pubspec.yaml`：`version: X.Y.Z+NNN`
- `UpdateService.currentVersion`
- Windows 构建脚本默认 `-Version`
- Linux `.deb` 脚本默认版本
- README/ABOUT 命令示例
- CHANGELOG
- 内置更新日志页面
- tag、Release 标题和附件名

只更新标签而不更新 Dart 常量会导致应用误报版本；只更新界面而不更新 `.deb` 控制文件会导致包版本错误。

## 15. 测试与验收规格

### 15.1 自动化最低门禁

```powershell
flutter pub get
flutter analyze
flutter test
```

当前测试只有 `test/practice_data_test.dart` 的 6 个 test。任何修改题库、判分、设置序列化、键盘布局或窗口参数识别的任务，至少扩展对应测试。

### 15.2 构建门禁

Windows：

```powershell
flutter build windows --release
powershell -ExecutionPolicy Bypass -File .\scripts\build_flutter_windows.ps1 -Version X.Y.Z
```

Ubuntu：

```bash
flutter build linux --release
bash packaging/linux/build_deb.sh X.Y.Z
sudo dpkg -i dist/PassiveWubi-Flutter-vX.Y.Z-linux-amd64.deb
passivewubi
```

### 15.3 桌面验收矩阵

必须实际看到，而不是仅凭 analyze/test 判断：

| 场景 | Windows | Ubuntu |
| --- | --- | --- |
| 主窗口与键盘同时存在 | 必测 | 必测 |
| 主窗口不置顶 | 必测 | 必测 |
| 键盘始终置顶 | 必测 | 必测 |
| 键盘四周无多余透明阴影/黑边 | 必测 | 必测 |
| 透明度 25%/100% | 必测 | 必测 |
| 整体大小 60%/145% | 必测 | 必测 |
| 拖动后重启恢复坐标 | 必测 | 必测 |
| 关闭主界面后托盘恢复 | 必测 | 尽力，取决于桌面托盘 |
| 关闭主界面程序不退出 | 必测 | 必测 |
| 深/浅主题 | 必测 | 必测 |
| 三版本切换 | 必测 | 必测 |
| 潜移默化 5 秒高亮 | 必测 | 必测 |
| 速度测试计时/结束/结果 | 必测 | 必测 |
| 全部拆字/词组分类 | 必测 | 必测 |
| 设置和日志仅写入程序目录 | 必测 | 必测 |
| GitHub 更新检查 | 必测 | 必测 |
| 开机自启动创建/删除 | 必测 | 必测 |

### 15.4 文件系统验收

Windows 便携版检查：

```powershell
Get-ChildItem .\PassiveWubiData -Recurse
Get-Content .\PassiveWubiData\settings.json
Get-ChildItem .\PassiveWubiData\logs
```

不得在 `%APPDATA%`、`%LOCALAPPDATA%` 中发现由本程序新写入的业务文件。

Ubuntu 检查：

```bash
ls -ld /usr/lib/passivewubi/PassiveWubiData
find /usr/lib/passivewubi/PassiveWubiData -maxdepth 2 -type f -ls
```

同样不得把业务数据写入 `~/.config`，唯一例外是用户主动开启的开机自启动 `.desktop` 文件。

## 16. 当前已知缺陷与风险

修复任务开始前先确认这些问题是否已经变更，不要静默重写无关模块。

### P1/P2 风险

1. **仓库 APT 稳定性**：Ubuntu GitHub job 历史卡住，最新镜像修复未验证。
2. **版本常量分散**：标签、ZIP 名、DEB 版本和 `UpdateService.currentVersion` 可能不一致。
3. **便携写入失败**：只读安装目录会直接启动失败，影响 `Program Files` 或系统包安装后的可用性。
4. **Linux 权限过宽**：`.deb` 数据目录 777，多用户机器可被任意修改。
5. **无 UI 集成测试**：双窗口、托盘、置顶和阴影只能靠手工验收。
6. **题库差异/重码**：三版数据部分完全相同，未提供权威来源与自动比对。

### 行为/实现不一致

7. `launchAtStartup` 字段持久化但未作为自启动事实来源。
8. 自动更新检查只写日志，不通知用户。
9. 内置更新日志与 CHANGELOG 没有同步机制。
10. 练习页高亮计时器没有显示效果。
11. 主窗口每次显示都重置尺寸并居中。
12. “刷新界面”只是 setState。
13. 置顶键盘固定深色，不跟随主界面浅色主题。
14. 设置 JSON 损坏后静默重置。
15. Windows runner 内部标题/版本资源仍使用 `passive_wubi`，不是正式展示名。

### 安全/可维护性

16. 单实例 localhost 端口无鉴权。当前协议只支持显示窗口，扩展前应保护。
17. `shared_preferences` 依赖当前未使用，可能造成误解；迁移时应确认是否删除。
18. `analysis_options.yaml` 排除了 `windows/`、`linux/`、`third_party/`，`flutter analyze` 不会检查这些 C++ 和 vendored 代码。
19. `build.yml` 不覆盖 Linux，PR 阶段可能无法提前发现 Ubuntu 构建失败。
20. 没有练习成绩、错题本、导入导出、同步或备份机制。

## 17. 推荐修改方法

### 17.1 先定位影响面

修改前先回答：

- 改的是产品行为、数据结构、窗口平台层，还是发布流程？
- 是否需要同时修改主窗口和键盘窗口？
- 是否会打破 `PassiveWubiData` 便携约束？
- 是否会改变 Release 资产名或哈希？
- 是否需要更新 About、README、CHANGELOG 和内置更新日志？
- Windows 和 Ubuntu 各自怎样复现？

### 17.2 不应该做的事

- 不要为了“统一窗口”而把主窗口和置顶键盘合并成单一窗口。
- 不要把主窗口设为 always-on-top。
- 不要在键盘透明区域再加一层系统窗口阴影。
- 不要把业务设置迁到 AppData/XDG 以绕过可写目录问题；先询问用户是否接受需求变化。
- 不要直接升级或删除 `third_party/window_manager`。
- 不要把助记歌渲染成置顶键盘主字根。
- 不要删除王永民、DeepSeek V4 Flash、ChatGPT Codex 的致谢。
- 不要把 `build/`、`dist/` 或运行日志提交到 Git。
- 不要修改已发布标签；发新版本用新标签。

### 17.3 修改顺序

1. 读取相关源码和测试。
2. 先改领域/数据层并添加单元测试。
3. 再改 UI 或平台层。
4. Windows `flutter analyze/test` 和真实窗口验证。
5. Ubuntu 构建、安装和桌面验证。
6. 更新版本与文档。
7. 推送代码，按需要创建新 tag/Release，绝不覆盖旧资产。

## 18. AI 开工提示词

后续代理可直接使用下面的启动摘要：

```text
你正在维护 PassiveWubi（肌忆五笔），Flutter 3.47.9 / Dart 3.13.7。
先阅读 AI_PROJECT_CONTEXT.md、MIGRATION_GUIDE.md、README.md、ABOUT.md、pubspec.yaml 和相关源码。
当前基线 main@aa86585，应用 v2.1.4。
必须保持：主界面不置顶；学习键盘独立置顶并与主界面共存；托盘控制显隐；关闭主界面不退出；
以实际字根表为核心而不是助记歌；支持 86/98/新世纪；普通设置和日志只写入程序目录 PassiveWubiData；
Windows ZIP、Ubuntu DEB 都要发布；图标为橙色圆角矩形白五；
不要随意替换 third_party/window_manager；改动窗口/透明/阴影/托盘后必须在两平台真实测试。
```

## 19. 交接完成条件

一个合格的迁移或功能修改，至少在最终说明中报告：

- 改了哪些文件和原因。
- 测试、分析和构建结果。
- Windows 与 Ubuntu 的真实运行验证结果。
- 数据目录是否仍符合要求。
- 版本号、Release 附件和哈希是否同步。
- 未覆盖的风险或明确需要用户确认的需求变化。
