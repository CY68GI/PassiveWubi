# PassiveWubi 项目迁移与开发手册

> 面向接手开发者、维护者以及需要把项目迁移到新电脑的人。
>
> 文档基线：`main` 提交 `aa86585`，应用版本 `v2.1.4`，整理日期 2026-11-17。
>
> 本文以当前代码和已发布产物为准。若以后需求和代码发生变化，请同步更新本文。

## 1. 项目概览

| 项目 | 内容 |
| --- | --- |
| 英文名 | PassiveWubi |
| 中文名 | 肌忆五笔 |
| 定位 | 常驻桌面的五笔字根学习、潜移默化记忆与打字练习工具 |
| 当前技术栈 | Flutter 3.47.9、Dart 3.13.7、Material 3 |
| 当前版本 | `2.1.4+214`，Git 标签 `v2.1.4` |
| 仓库 | <https://github.com/CY68GI/PassiveWubi> |
| SSH Remote | `git@github.com:CY68GI/PassiveWubi.git` |
| 许可证 | MIT |
| 官方平台 | Windows 10/11 x64；Ubuntu 22.04/24.04 x64 |
| 当前发布物 | Windows ZIP、Ubuntu AMD64 `.deb`、两者 SHA-256 文件 |

项目最初使用 C# 实现。`v1.2.0` 是 C#/Avalonia 的最后一个功能版本；`v2.0.1` 起迁移为单一 Flutter 工程并使用 Dart 编写。需要查看旧实现时可直接检出历史标签 `v1.2.0`。

## 2. 产品目标与边界

### 2.1 核心目标

- 让用户在日常使用电脑时持续看到当前五笔版本的实际字根表。
- 通过置顶、半透明的键盘窗口降低学习负担，让键位在视线边缘反复出现。
- 提供速度测试和针对五笔规则的主动练习。
- 主界面关闭后仍保持后台运行，通过系统托盘继续控制。
- 程序运行数据尽量便携化，全部写入软件自己的目录。

### 2.2 明确边界

- 当前不是系统输入法，不接管用户输入，也不生成或替换五笔输入法候选。
- 当前是 Windows 与 Ubuntu 桌面程序，没有 Android、iOS、Web 或 macOS 正式支持。
- “置顶键盘”是学习提示窗口，不是可输入文字的软键盘。
- 更新检查只提示版本和打开发布页，不自动下载、替换或安装新版。
- 练习进度与成绩目前不持久化，重启程序后不会保留历史成绩。

## 3. 迁移到新电脑

### 3.1 迁移源码与 Git 历史

推荐直接克隆完整仓库，确保标签、提交记录和 GitHub Actions 都保留：

```powershell
git clone git@github.com:CY68GI/PassiveWubi.git
cd PassiveWubi
git fetch --tags
git status
git log -5 --oneline --decorate
```

如果两台电脑之间不能直接访问 GitHub，可使用 Git Bundle：

```powershell
git bundle create PassiveWubi.bundle --all
git clone PassiveWubi.bundle PassiveWubi
```

不要只复制 `lib/`、`assets/` 和 `pubspec.yaml`。`windows/`、`linux/`、`third_party/window_manager`、`.github/workflows/`、打包脚本和锁文件都是可构建项目的一部分。

### 3.2 Windows 开发环境

1. 安装 Git for Windows，并配置 GitHub SSH 或 HTTPS 凭据。
2. 安装 Flutter stable `3.47.9`，把它加入 `PATH`。
3. 安装 Visual Studio 2022，选择“使用 C++ 的桌面开发”，包含 Windows 10/11 SDK。
4. 确认 Windows 桌面构建能力：

```powershell
flutter doctor -v
flutter config --enable-windows-desktop
flutter --version
dart --version
```

5. 拉取依赖并验证：

```powershell
flutter pub get
flutter analyze
flutter test
flutter run -d windows
```

6. 当前开发机验证过的版本为 Flutter `3.47.9`、Dart `3.13.7`、Flutter revision `c197ca5199`。

不要无条件执行 `flutter pub upgrade --major-versions`。`desktop_multi_window`、窗口生命周期和 vendored `window_manager` 的实现是当前桌面体验的关键，升级后必须重新做双窗口测试。

### 3.3 Ubuntu 开发环境

官方 CI 使用 Ubuntu 24.04。Ubuntu 22.04 也列为支持平台，但每次升级 Flutter 或系统库后都应重新验证。

基础依赖通常包括 Clang、CMake、Ninja、pkg-config、GTK 3 开发包、X11/Xi 开发包和压缩工具：

```bash
sudo apt update
sudo apt install -y clang cmake ninja-build pkg-config libgtk-3-dev libxi-dev patchelf
flutter doctor -v
flutter pub get
flutter analyze
flutter test
flutter build linux --release
```

不同 Ubuntu 版本的系统包名称可能略有差异。以 `flutter doctor -v` 的 Linux toolchain 提示和实际编译错误为准，不要机械照搬其他发行版的包名。

`patchelf` 是可选的打包辅助工具：存在时 `.deb` 脚本会把插件 SO 的 RUNPATH 改为 `$ORIGIN`，解决安装后找不到 Flutter 插件库的问题。

### 3.4 迁移运行数据

程序数据位于可执行文件同级的 `PassiveWubiData/`：

```text
PassiveWubiData/
├─ settings.json
└─ logs/
   └─ PassiveWubi-YYYYMMDD.log
```

迁移设置和日志时，先完全退出程序，再复制整个 `PassiveWubiData/`。如果用户只希望保留设置，可只复制 `settings.json`。

注意：

- Windows ZIP 便携版应解压到普通用户可写目录，不能放在需要管理员权限的 `Program Files` 等位置。
- Ubuntu `.deb` 安装版的数据目录是 `/usr/lib/passivewubi/PassiveWubiData/`。
- 存储初始化会在目标目录创建写入探针；目录不可写时，程序启动会失败，而不是自动退回 AppData、XDG 或 `$HOME`。

### 3.5 迁移完成后的最低验证

- 主界面能启动且不置顶。
- 置顶键盘能独立显示，并与主界面同时存在。
- 主界面右上角按钮能显示和隐藏置顶键盘。
- 关闭主界面后托盘仍存在，托盘可以重新打开主界面和退出。
- 键盘透明度、整体缩放、拖动位置和深浅主题可保存。
- `PassiveWubiData/settings.json` 与当日日志确实生成在程序目录。
- 三套五笔版本切换后，键盘和练习题库跟着变化。
- 速度测试与四种键位练习均可提交、判分和重置。
- About 页、内置更新日志、GitHub 链接、日志入口和更新检查可打开。

## 4. 功能需求与当前实现

### 4.1 品牌与应用图标

- 视觉规范：橙色圆角矩形背景，中央为白色“五”字。
- SVG 使用底色 `#F57C1F`、白色文字、256×256 画布、48 半径圆角。
- 图标资产包括 SVG、PNG、ICO。
- `assets/icons/passive_wubi.ico` 与 `windows/runner/resources/app_icon.ico` 当前 SHA-256 完全一致。
- 更换图标时必须同时检查 Flutter 资产、Windows 可执行文件资源和 Linux `.desktop`/hicolor 图标来源，避免只有任务栏图标更新。

### 4.2 主窗口

- 默认尺寸 `1120×760`，最小尺寸 `900×640`，启动时居中。
- 主窗口明确不置顶。
- 左侧固定导航包含“键盘与学习”“打字练习”“关于”“更新日志”。
- 顶栏提供深浅主题切换和置顶键盘显示/隐藏按钮。
- 关闭主窗口只隐藏窗口，不结束进程。
- 再次启动同一程序时，通过本机单实例通道唤醒已有主窗口。
- 关于页和设置页提供“完全退出”；托盘也提供退出入口。

### 4.3 系统托盘与生命周期

- 托盘图标使用 `assets/icons/passive_wubi.png`。
- 托盘提示文字为“肌忆五笔 PassiveWubi”。
- 托盘菜单：
  - 打开肌忆五笔
  - 显示/隐藏置顶键盘
  - 退出肌忆五笔
- 主窗口关闭事件被拦截为隐藏，真正退出必须走专门退出流程。
- 退出时会保存设置、写退出日志、隐藏置顶键盘、销毁托盘并结束窗口。
- Ubuntu 的 GNOME 桌面可能需要 AppIndicator 扩展才能稳定显示托盘。应用内顶栏仍保留键盘显示/隐藏入口。

### 4.4 置顶键盘

- 独立 Flutter 引擎、独立窗口，默认逻辑尺寸 `1240×520`。
- 始终置顶、无边框、跳过任务栏、透明背景。
- 主窗口和键盘可同时显示。
- 主窗口负责创建、显示和隐藏键盘；键盘自身只发送命令，不拥有最终显隐状态。
- 键盘顶部可拖动；移位结束后约 350 ms 防抖保存坐标。
- 键盘配置从主窗口通过单向 `MethodChannel` 推送，主窗口设置变化有约 60 ms 防抖。
- 键盘初始创建是隐藏的，发出 `overlayReady` 后主窗口才显示它。
- 置顶键盘不显示五笔助记歌，只显示实际字根、键名和一级简码。
- Windows 会显式关闭原生窗口阴影；Linux 不调用不支持的阴影接口。
- Linux 透明度在 Flutter 内容层用 `Opacity` 绘制，避免把整个 GTK 窗口透明化导致闪烁或出现大面积黑边/阴影。

### 4.5 键盘布局与内容

键盘按物理 QWERTY 三排布局，共 26 键：

```text
Q W E R T Y U I O P
 A S D F G H J K L
  Z X C V B N M
```

每个键位显示：

- 字母键名。
- 五笔键名，例如 G 王、F 土、D 大。
- 一级简码，例如 Q 我、W 人、E 有。
- 当前五笔版本的字根集合。
- 所属区位提示：横、竖、撇、捺、折。
- Z 键显示“学习键”，没有一级简码。

键位使用五种分区强调色。潜移默化模式每 5 秒轮换高亮一个键位。

### 4.6 五笔版本

支持三个版本：

| 枚举 | 界面名称 | 数据键 |
| --- | --- | --- |
| `WubiEdition.v86` | 86 版 | `V86` |
| `WubiEdition.v98` | 98 版 | `V98` |
| `WubiEdition.newCentury` | 新世纪版 | `NewCentury` |

切换版本后：

- 置顶键盘下次刷新立即使用对应版本的 `rootChars`。
- 练习页重建当前练习会话。
- 口诀、字根、拆字和词组的当前题目来源切换为新版本。

数据映射找不到版本时会回退到 `V86`。这是兼容策略，不是错误提示机制。

### 4.7 主题与视觉

- 主界面支持 Material 3 深色与浅色主题即时切换。
- 主界面使用橙色种子色，深色背景为 `#0B111B`，浅色背景为 `#F2F4F8`。
- Linux 主窗口主题切换动画设为 0，避免平台动画造成闪烁；Windows 使用 180 ms 动画。
- 页面卡片、输入框、导航和背景使用统一的 Material 组件主题。
- 置顶键盘本身使用固定深色学习面板配色，主主题切换不会把它变成浅色面板。
- 键盘大字已相对缩小，字根等小字相对放大；当前键名为 21 px，字根为 11.2 px，键位名为 15 px。

### 4.8 潜移默化模式

- 默认开启。
- 置顶键盘每 5 秒高亮下一个键位，循环 26 键。
- 设置页可关闭高亮，关闭后界面进入静态字根模式。
- 练习页也创建了一个 5 秒高亮计时器，但当前 `_highlight` 状态没有实际渲染到题目上，属于待清理或待实现的死状态。不要误认为练习题已经具备自动提示。

### 4.9 设置页

当前只暴露且实际生效的主要设置：

| 设置 | 默认值 | 范围/行为 |
| --- | --- | --- |
| 五笔版本 | 86 版 | 86/98/新世纪 |
| 主题 | 深色 | 深色/浅色 |
| 键盘透明度 | 90% | 25%–100% |
| 键盘整体大小 | 100% | 60%–145% |
| 显示一级简码 | 开 | 控制每个键的一级简码标签 |
| 显示字根表 | 开 | 控制每个键的实际字根文本 |
| 每 5 秒轻提示 | 开 | 置顶键盘轮换高亮 |
| 启动软件时显示置顶键盘 | 开 | 主程序启动后自动显示键盘 |
| 启动时自动检查更新 | 开 | 启动 4 秒后访问 GitHub 并写日志 |
| 登录系统后自动启动 | 由系统启动项实际状态决定 | Windows 注册表或 Linux XDG 启动文件 |

设置会立即保存，并在主窗口与键盘窗口之间同步。`settings.json` 中的 `launchAtStartup` 当前没有被 `StartupService` 读取，界面真实状态来自注册表或启动文件；不要把它误当作唯一事实来源。

### 4.10 速度测试

- 内置 4 篇文章：日常办公、五笔学习、山水短文、科技短文。
- 支持自定义多行文本。
- 测试时间可设置为 1–50 分钟；非法或空值回退为 3 分钟。
- 倒计时每 250 ms 更新。
- 输入达到目标文本长度、手动点“结束”或时间耗尽时完成。
- 逐位置比较目标文本与输入文本，计算：
  - 正确字符数。
  - 已输入字符数。
  - 正确率 `正确字符 / 已输入字符 × 100%`。
  - 速度 `正确字符 / 分钟`。
- 速度测试结果不写入磁盘。

### 4.11 键位练习

练习页有两个一级模式：

1. 速度测试。
2. 键位练习。

键位练习分四类：

1. 五笔口诀练习：显示口诀，要求输入所属键位字母。
2. 五笔字根练习：显示字根，要求输入所属键位字母。
3. 五笔拆字练习：显示汉字，要求输入完整五笔编码。
4. 五笔词组练习：显示词组，要求输入完整五笔编码。

拆字子类别：

- 成字字根
- 键名字
- 常用字
- 一级简码
- 二级简码
- 三级简码
- 识别码
- 难拆字

词组子类别：

- 二字词组
- 三字词组
- 四字词组
- 混合词组
- 混合乱序

答题行为：

- 输入框默认聚焦。
- 按 Enter 或点“提交”判分。
- 五笔编码比较前会去除首尾空格并转小写。
- 提交后展示正确答案，并把每个字母解释成“字母 + 五笔键名”。
- “下一题”在题库中前进；到末尾后回到开头并重新洗牌。
- 正确率只按每次提交计算，未提交直接跳题不计入一次尝试。
- 切换练习类型、子类别或五笔版本会重建会话并清空当前输入。
- 词组“混合”保留二字、三字、四字顺序拼接；“混合乱序”在此基础上洗牌。

### 4.12 关于页

关于页包含：

- 应用名称与技术栈。
- 当前版本。
- 平台和 MIT 许可证信息。
- `PassiveWubiData` 数据位置说明。
- GitHub 仓库入口。
- 今日日志入口。
- 特别致谢王永民先生、DeepSeek V4 Flash 和 ChatGPT Codex。
- 手动检查更新、打开发布页。

### 4.13 更新日志与更新检查

- 主界面“更新日志”是内置在 Dart UI 中的静态摘要，不会自动读取根目录 `CHANGELOG.md`。
- 手动更新检查先请求 GitHub Releases API，失败后尝试 GitHub `/releases/latest` 重定向。
- 请求超时为 15 秒。
- 版本比较只解析 `major.minor.patch`，忽略预发布后缀和构建号。
- 自动检查只在启动 4 秒后写运行日志；不会弹窗提醒用户，也不会自动打开浏览器。
- 手动检查会在 About 页显示“已是最新”“发现新版本”或错误信息。
- 更新服务不会下载或安装附件。

### 4.14 日志与隐私

- 日志按日期保存为 `PassiveWubi-YYYYMMDD.log`。
- 每条日志含 ISO 8601 时间、`INFO`/`ERROR` 和消息。
- 写入使用追加模式并立即 flush。
- 日志目录打开在 Windows 使用 Explorer，Linux 使用 `xdg-open`。
- 日志写入失败被静默忽略，程序核心流程通常继续。
- 程序不上传练习内容、键位使用记录或日志。
- 除 GitHub 更新检查、GitHub 链接和用户主动打开外部页面外，当前代码没有其他网络写入。

## 5. 架构与数据流

### 5.1 代码结构

```text
lib/
├─ main.dart                 主/键盘窗口入口、单实例、加载资源
├─ app.dart                  MaterialApp、主窗口、托盘、双窗口生命周期
├─ core/
│  ├─ app_settings.dart      设置模型、枚举、归一化、JSON
│  ├─ storage.dart           便携目录和日志
│  ├─ runtime.dart           可监听设置状态
│  ├─ keyboard_data.dart     26 键键名、一级简码和字根聚合
│  ├─ practice_data.dart     题库模型、练习分类、速度计算
│  ├─ practice_session.dart  判分、正确率、轮转
│  ├─ startup_service.dart   Windows/XDG 自启动
│  ├─ single_instance.dart   localhost TCP 唤醒
│  ├─ update_service.dart    GitHub Release 检查
│  └─ window_bridge.dart     多窗口参数和通道
├─ ui/
│  ├─ main_shell.dart        主界面四个页面
│  ├─ practice_screen.dart   速度与键位练习
│  ├─ overlay_window_app.dart 键盘窗口原生生命周期
│  └─ overlay_screen.dart    置顶键盘 UI
assets/
├─ data/practice-data.json   三版本题库
└─ icons/                    SVG/PNG/ICO
```

### 5.2 双窗口模型

1. 主进程创建主窗口并初始化 `AppRuntime`。
2. `desktop_multi_window` 另建一个 Flutter 引擎，启动参数为 `{"kind":"keyboard"}`。
3. 新引擎在 `main.dart` 被识别为 keyboard，不执行主窗口的单实例检查。
4. 键盘窗口加载同一份 `PassiveWubiData` 和题库，独立设置 window_manager 属性。
5. 键盘发出 `overlayReady`，主窗口收到后推送完整设置并显示窗口。
6. 键盘的移动、显示设置页、隐藏请求通过 `passivewubi/window-commands` 回传主窗口。
7. 主窗口通过 `passivewubi/window-settings` 向键盘推送设置。

通道名称不要随意改动；它们必须与两个引擎中的 `WindowMethodChannel` 定义一致。

### 5.3 单实例模型

- 监听 IPv4 回环地址端口 `47832`。
- 第二实例连接该端口并写入 `show`，随后退出。
- 第一实例收到连接后发出启用事件，主窗口显示并聚焦。
- 端口冲突或防火墙环境可能导致单实例行为异常。
- 该通道只支持“显示主窗口”，没有鉴权或命令协议扩展。

### 5.4 vendored window_manager

`third_party/window_manager` 固定自上游提交：

```text
https://github.com/boyan01/window_manager
6fae92d21b4c80ce1b8f71c1190d7970cf722bd4
```

它是路径依赖，不可在没有回归测试的情况下直接替换为 pub.dev 最新版本。该本地副本用于让 `window_manager` 操作由 `desktop_multi_window` 创建的 Flutter 引擎，并承载当前 Windows/Linux 窗口行为。

## 6. 配置与数据格式

### 6.1 `settings.json`

示例：

```json
{
  "edition": "v86",
  "theme": "dark",
  "keyboardOpacity": 0.9,
  "keyboardScale": 1.0,
  "showSimpleCodes": true,
  "showRootTable": true,
  "passiveHighlight": true,
  "showKeyboardOnStartup": true,
  "autoCheckUpdates": true,
  "launchAtStartup": false,
  "hasCompletedFirstRun": true,
  "keyboardLeft": -1.0,
  "keyboardTop": -1.0
}
```

容错事实：

- 文件不存在时使用默认值。
- JSON 无法解析时也静默使用默认值，不会迁移或备份坏文件。
- 透明度归一化到 0.25–1.0；缩放归一化到 0.60–1.45。
- 未知版本回退 86 版，未知主题回退深色。
- 坐标任一为负时使用底部居中对齐；否则恢复保存坐标。
- 保存失败被静默吞掉，界面不会提示磁盘只读或空间不足。

### 6.2 题库 JSON

顶层键为 `V86`、`V98`、`NewCentury`。每版字段：

```json
{
  "keyNames": [{"prompt":"已","code":"NNNN","category":"N"}],
  "rootChars": [{"prompt":"匕","code":"x","category":"X"}],
  "formingRoots": [],
  "commonChars": [],
  "level1": [],
  "level2": [],
  "level3": [],
  "identification": [],
  "difficult": [],
  "mnemonics": [{"key":"G","text":"王旁青头戋五一"}],
  "words2": [],
  "words3": [],
  "words4": []
}
```

普通题目的必需字段是 `prompt` 和 `code`，`category` 可选。空 prompt 或空 code 会在加载时被过滤。口诀只要求 `key` 和 `text`。

### 6.3 当前题库规模

每版 969 条记录：

| 字段 | 数量 | 用途 |
| --- | ---: | --- |
| `keyNames` | 25 | 键名字 |
| `rootChars` | 100 | 置顶键盘和字根练习 |
| `formingRoots` | 100 | 成字字根 |
| `commonChars` | 260 | 常用字 |
| `level1` | 25 | 一级简码 |
| `level2` | 100 | 二级简码 |
| `level3` | 100 | 三级简码 |
| `identification` | 26 | 识别码 |
| `difficult` | 28 | 难拆字 |
| `mnemonics` | 25 | 口诀 |
| `words2` | 60 | 二字词组 |
| `words3` | 60 | 三字词组 |
| `words4` | 60 | 四字词组 |

数据质量注意事项：

- `keyNames` 和 `level1` 在三个版本中当前完全相同；其他字段大多存在差异。
- 字根表中同一字母编码会出现多次，这是“多个字根共享一个键”的正常结构。
- 常用字、简码和词组也存在相同编码对应多个词条的情况；更新题库时应区分正常重码与录入错误。
- 每版难拆字中有两组重复 prompt，需要结合 code/category 人工核对是否有意为之。
- 当前数据是项目整理版，不应未经核对就宣称是某一版本的权威完整字典。

## 7. 存储、打包与安装

### 7.1 Windows

发布目录复制自：

```text
build/windows/x64/runner/Release/
```

生成文件：

```text
dist/
├─ PassiveWubi-Flutter-v<version>-win-x64/
├─ PassiveWubi-Flutter-v<version>-win-x64.zip
└─ PassiveWubi-Flutter-v<version>-win-x64.zip.sha256
```

ZIP 内包含程序 bundle、`README.md`、`ABOUT.md`、`CHANGELOG.md` 和 `LICENSE`。运行后目录旁会创建 `PassiveWubiData/`。`dist/` 和 `build/` 都被 `.gitignore` 忽略，不能提交编译产物到源码。

### 7.2 Ubuntu `.deb`

```bash
flutter build linux --release
bash packaging/linux/build_deb.sh 2.1.4
```

`.deb` 的关键安装结构：

```text
/usr/bin/passivewubi
/usr/lib/passivewubi/passive_wubi
/usr/lib/passivewubi/data/
/usr/lib/passivewubi/lib/
/usr/lib/passivewubi/PassiveWubiData/
/usr/share/applications/passivewubi.desktop
/usr/share/icons/hicolor/scalable/apps/passivewubi.svg
/usr/share/doc/passivewubi/
/usr/share/man/man1/passivewubi.1.gz
```

包名 `passivewubi`，架构 `amd64`，默认依赖 `libc6, libgtk-3-0, libstdc++6, libx11-6, libxi6`。打包脚本会：

- 统一所有目录为 755、文件为 644，再单独恢复可执行文件权限。
- 把 `PassiveWubiData` 设为 777，允许安装版在 `/usr/lib` 下写入。
- 若存在 `patchelf`，把 SO RUNPATH 设为 `$ORIGIN`，主程序设为 `$ORIGIN/lib`。
- 若存在 `strip`，精简可执行文件和 SO。
- 使用 `dpkg-deb --root-owner-group` 生成包。

数据目录 777 解决了写入问题，但也意味着本机任何用户都可修改设置和日志。多用户环境迁移或部署时，应评估改为更严格的组权限或受控的可写数据方案，并同步调整“全部数据只位于程序目录”的需求。

### 7.3 当前 v2.1.4 Release 附件

| 附件 | 大小 |
| --- | ---: |
| `PassiveWubi-Flutter-v2.1.4-win-x64.zip` | 12,909,811 bytes |
| `PassiveWubi-Flutter-v2.1.4-linux-amd64.deb` | 8,716,556 bytes |
| `PassiveWubi-Flutter-v2.1.4-win-x64.zip.sha256` | 106 bytes |
| `PassiveWubi-Flutter-linux-amd64.sha256` | 110 bytes |

已知 SHA-256：

```text
Windows ZIP: fef907db49784e5222ce1db375c74bb5d9d932691e0fdc354dac65fd8480260c
Ubuntu DEB:  79177f9374e6d0dd80433d84c62aa31041ea52e2542146bf407c1713e9fa83ed
```

生成和迁移新版本时应重新计算哈希，不要复用旧值。

## 8. CI 与 GitHub Release

### 8.1 `build.yml`

- `main` push、Pull Request、手动触发时运行。
- 目前只包含 Windows 构建 job。
- 执行 `flutter pub get`、`flutter analyze`、`flutter test`、`flutter build windows --release`。
- Flutter 固定为 `3.47.9`。

不要从工作流名称误以为它会测试 Linux；Linux 编译测试在 Release 工作流中。

### 8.2 `release.yml`

触发方式：

- 推送 `v*` 标签。
- `workflow_dispatch` 手动输入版本号。

Job：

1. `windows`：构建 ZIP 和 Windows SHA。
2. `linux`：在 `ubuntu-24.04` 上安装 GTK/X11 依赖、分析、测试、构建 Linux、生成 `.deb` 和 Linux SHA。
3. `release`：在 Windows runner 汇总附件，通过 `gh` 创建或复用 Release，上传并公开。

当前主分支额外把默认 Azure APT 镜像替换为官方 Ubuntu 镜像，并强制 IPv4、重试和超时，以缓解 GitHub Runner 安装依赖卡住的问题。

已知发布风险：

- Ubuntu runner 的 APT 曾多次卡住；`v2.1.4` 的 `.deb` 实际是在 Ubuntu 开发机构建和测试后，由 Windows 手动上传。
- 主分支的镜像修复尚未证明能够稳定完成一次完整自动 Ubuntu Release。
- 发布前要检查两个构建 job 都成功，不能只看最终 Release 是否出现。
- `gh release upload --clobber` 会覆盖同名附件；不要移动或复用已发布标签来偷偷替换版本内容。

### 8.3 版本号同步清单

发布一个版本前至少同步：

1. `pubspec.yaml` 的 `version` 和 build number。
2. `lib/core/update_service.dart` 的 `UpdateService.currentVersion`。
3. `scripts/build_flutter_windows.ps1` 的默认版本。
4. `packaging/linux/build_deb.sh` 的默认版本。
5. `CHANGELOG.md`。
6. 主界面内置更新日志 `lib/ui/main_shell.dart` 中的静态文案。
7. README、ABOUT 中出现的示例版本。
8. 新 Git 标签与 Release 附件名。

当前脚本会用传入参数命名 ZIP/DEB，但应用内版本仍是 Dart 常量；只改标签或只改文件名会造成“更新检查当前版本错误”。

### 8.4 标准发布流程

```powershell
git switch main
git pull --ff-only
flutter pub get
flutter analyze
flutter test
flutter build windows --release
powershell -ExecutionPolicy Bypass -File .\scripts\build_flutter_windows.ps1 -Version X.Y.Z
git add .
git commit -m "release: prepare vX.Y.Z"
git push origin main
git tag vX.Y.Z
git push origin vX.Y.Z
```

Ubuntu 应在推送标签前单独验证：

```bash
flutter pub get
flutter analyze
flutter test
flutter build linux --release
bash packaging/linux/build_deb.sh X.Y.Z
sudo dpkg -i dist/PassiveWubi-Flutter-vX.Y.Z-linux-amd64.deb
passivewubi
```

如果自动 Release Linux job 失败，可在 Ubuntu 验证安装包后把同一文件复制到 Windows，再由维护者按现有 `gh` 流程上传；最终必须重新核对 Release 四个附件和 SHA-256。

## 9. 测试现状与手工验收

当前 `flutter test` 只有 6 个测试，覆盖：

- 设置 JSON 往返与数值归一化。
- 三版本主要题库分类存在且数量达到最低阈值。
- 26 键物理布局顺序。
- 大小写无关的判分和键位解释。
- 速度、正确率、CPM 计算。
- 窗口启动参数识别。

当前没有：

- Widget/UI 自动化测试。
- 双窗口真实集成测试。
- Windows 托盘自动化测试。
- Linux 安装包自动化安装测试。
- 设置文件损坏、只读目录、端口冲突等异常路径测试。

双平台发布前至少手工验证：

### Windows

- 主窗口与键盘同时显示。
- 主窗口不置顶，键盘置顶。
- 键盘上下没有透明阴影或大块黑边。
- 关闭主窗口后托盘仍能打开、切换键盘和退出。
- 改变透明度、大小、位置、版本和主题后持久化。
- 速度测试、全部拆字分类、全部词组分类均可答题。
- 重启后可恢复设置；日志在程序目录。
- 从含中文和空格的路径启动正常。

### Ubuntu

- `.deb` 安装、卸载和再次安装正常。
- 主窗口与键盘同时显示且不闪烁。
- GNOME 或其他桌面合成器下透明度和置顶正常。
- 托盘不可用时，应用内顶栏仍可控制键盘。
- `/usr/lib/passivewubi/PassiveWubiData` 可写，日志非空。
- XDG 自启动开关能创建和删除 `~/.config/autostart/passivewubi.desktop`。
- 卸载前备份用户数据；卸载后如残留数据目录，根据是否需要保留手工处理。

## 10. 已知限制与技术债

以下不是迁移说明的猜测，而是当前代码中应明确的实现边界：

1. 更新检查不自动安装新版，也没有后台下载器。
2. 自动更新检查只写日志，不向用户弹窗或发出托盘通知。
3. `launchAtStartup` 设置字段未参与真实启动项判断；真实状态来自系统启动项。
4. 练习页的 5 秒 `_highlight` 计时器没有对应 UI 渲染。
5. 置顶键盘始终使用固定深色面板，主界面的浅色主题不会改变键盘配色。
6. 主窗口每次从托盘或单实例唤醒都会强制回到 `1120×760` 并居中，不保存主窗口大小/位置。
7. “刷新界面”按钮只触发 `setState`，不会重新读取磁盘设置或 GitHub 数据。
8. 内置更新日志是静态副本，和根目录 `CHANGELOG.md` 没有自动同步。
9. 设置加载和日志写入都吞掉异常；迁移排查时要主动查看目标目录权限。
10. 设置 JSON 损坏时会静默重置，不生成备份。
11. 单实例通道是没有鉴权的本机 TCP 端口；当前伪造命令最多只能触发显示主窗口，但未来扩展命令前应增加保护。
12. `.deb` 的数据目录权限为 777，存在本机多用户任意改写风险。
13. Ubuntu 自动 Release 的 APT 稳定性仍需实际验证。
14. `build.yml` 的持续构建只覆盖 Windows。
15. 题库三版有部分字段完全相同，且存在正常重码和少量待核对重复；升级题库时应引入来源和校验脚本。
16. 无练习历史、成绩档案、错题本、导入导出和云同步。
17. 无 macOS、移动端、其他 Linux 发行版的正式支持。
18. Windows runner 的底层窗口标题和资源元数据仍使用 `passive_wubi`，与应用正式中文/英文名称不完全一致。

## 11. 修改项目时必须保持的约束

- 主窗口不置顶；只有学习键盘置顶。
- 主窗口与置顶键盘必须能同时存在。
- 键盘显示/隐藏由主窗口和托盘协调，键盘关闭不能留下不可恢复状态。
- 不把助记歌放到置顶键盘主内容区域；键盘以字根表为核心。
- 设置、日志等普通运行数据写入程序同级 `PassiveWubiData/`。
- 不把 `build/`、`dist/`、运行日志、`settings.json` 提交到源码。
- 不在源码树提交 Windows/Linux 可执行程序；发布产物进入 `dist/`，附件上传 Release。
- 图标保持“橙色圆角矩形 + 白色五”的统一识别。
- Windows 继续作为 ZIP 构建和最终 Release 发布入口；Ubuntu 必须产出并验证 `.deb`。
- 任何修改双窗口、透明、阴影、置顶、托盘的改动，都要做 Windows 与 Ubuntu 真实运行测试。
- 更新版本号时必须执行本文的版本同步清单。

## 12. 隐私与安全概览

- 不上传用户练习输入的文本、成绩、日志或键位使用记录。
- 更新检查会访问 GitHub 公共 API，并附带产品名称和版本作为 User-Agent。
- 外部链接通过系统默认浏览器打开。
- 日志可能包含程序路径、窗口初始化错误和更新结果；如需发给他人排查，应先查看是否含敏感路径。
- 若将来增加自动下载、反馈上传、云同步或遥测，必须同步修改 README、About 和隐私说明。

## 13. 致谢与许可

- 感谢王永民先生发明五笔字型输入法，为中文输入和本项目的学习体系奠定基础。
- 感谢 DeepSeek V4 Flash 人工智能在代码实现和问题分析中的协助。
- 感谢 ChatGPT Codex 在开发、测试和发布流程中的协助。
- 项目使用 MIT License，发布时保留 `LICENSE` 和版权声明。

## 14. 快速交接结论

接手项目时，先保证三件事：使用正确的 Flutter stable 版本、不要替换本地 vendored `window_manager`、不要破坏程序目录便携存储。然后按 Windows 双窗口和 Ubuntu `.deb` 两条链路分别验证，最后再处理版本号、标签和 Release。当前最重要的功能正确性不在普通单元测试里，而在真实桌面的双窗口、托盘、透明、置顶和安装后写入测试中。
