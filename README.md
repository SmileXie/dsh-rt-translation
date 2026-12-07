# dsh-rt-translation

DeepSeek Harness 的实时系统声音翻译字幕插件：监听电脑正在播放的声音，用本机识别中/英/日/韩/粤，再用 DSH 已配置的 LLM 流式翻译，把字幕打印在透明窗口里。

## 演示

下面这段录屏展示了插件的工作过程：开始收听电脑正在播放的音频后，字幕窗在屏幕底部实时滚动显示原文与译文。

https://github.com/user-attachments/assets/96d12668-1e1d-4a42-9b76-5ee46a7c85a3


## 能做什么

- 源语言：自动、中文、English、日本語、한국어、粤语；目的语言：中/英/日/韩/粤。
- 翻译背景：填一段作品/话题背景，一次提炼出「背景摘要」和「术语表」；摘要每句注入，术语只注入本句命中的条目。
- 字幕支持 2–5 行滚动历史：最后一行为当前正在说的话，上方几行为最近几句话，每行都带原文与译文。说话过程中最后一行的原文和译文都会随部分识别结果增量刷新：不必等整句说完就开始翻译，新的识别结果会重新翻译并覆盖上一版译文，整句识别结束时再用定稿译文覆盖一次。

## 依赖

| 依赖 | 要求 | 说明 |
| --- | --- | --- |
| 操作系统 | Windows 11，或 Windows 10 build 20348+ | 指定应用 / 排除自身采集依赖 Windows 进程回环；v1 只支持 Windows |
| DSH | 可正常启动的 DeepSeek Harness | 用 DSH 自带的 Node 24 CLI 即可，不需要单独安装 Node |
| LLM 路由 | 任一可用 provider + model | 默认跟随 DSH 当前默认模型；也可 `/rt model <provider> <model>` 覆盖 |
| PowerShell | Windows 自带的 Windows PowerShell 5.1 | 字幕窗是 WPF overlay；脚本必须以 UTF-8 BOM 保存 |


## 安装

### 准备工作

### 方式一：命令行安装（npm）

需要 `dsh` 与 `pnpm` 在 PATH 中。包已发布到 npm，一条命令即可安装：

```powershell
dsh plugin --profile web add dsh-rt-translation
```

这条命令会把包装进 `$env:USERPROFILE\.dsh\profiles\web`，并把 bundle 追加到该 profile 的 `dsh.profile.bundles`；下次启动 `dsh web` 时加载（首次使用会自动初始化 web profile）。安装时 DSH 会校验 `engines.dsh`、`dsh.bundle.platforms`（本插件只支持 Windows）与 bundle patch。

- 安装指定版本：`dsh plugin --profile web add dsh-rt-translation@0.1.0`
- 升级：`dsh plugin --profile web add dsh-rt-translation@latest`
- 卸载：`dsh plugin --profile web remove dsh-rt-translation`

npm 安装的 `dsh` 不允许管理 `desktop` profile（Electron 保留）。Desktop 用户请用下面的插件页方式，或使用 Desktop 自带的命令运行时。

### 方式二：在 DeepSeek Harness Desktop 中安装（推荐桌面用户）

0. 准备代码，并安装依赖包

```powershell
git clone https://github.com/SmileXie/dsh-rt-translation.git
cd dsh-rt-translation
npm install
```

1. 记下准备工作中 clone 下来的仓库根目录绝对路径。

3. 打开 DeepSeek Harness Desktop 并进入工作区，在左侧边栏选择「插件」。

4. 点击「添加插件」。在「包名或地址」中选择仓库根目录的绝对路径，然后点击「安装」。

安装完成后点击「立即启用」。如果页面提示需要重启，请完全退出 DeepSeek Harness（不只是关闭窗口）后再重新打开，让插件由 Desktop profile 重新加载。

4. 回到「插件」页确认已出现「实时翻译 (dsh-rt-translation)」。

插件安装会沿用当前 DSH Desktop profile 已配置的 LLM。若翻译路由仍未准备好，请先在 DSH Desktop 的模型设置中配置一个可用模型。

### 方式三：开发模式（从源码加载）

0. 准备代码，并安装依赖包

```powershell
git clone https://github.com/SmileXie/dsh-rt-translation.git
cd dsh-rt-translation
npm install
```

1. 修改插件代码时可以直接加载本仓库，不必安装到 profile。依赖已在准备工作中装好；然后在项目根目录执行以下命令。

```powershell
dsh web --patch .\cordis.patch.yml
```

### 启动并预下载语音识别模型

安装完成后先启动一次 DSH：

- Desktop 安装：从托盘完全退出后重新打开 DeepSeek Harness Desktop。
- 命令行安装：运行 `dsh web`，再打开它打印的地址。
- 开发模式：在仓库根目录运行 `dsh web --patch .\cordis.patch.yml`，再打开页面。

打开左侧导航「实时翻译」，在「操作」卡片点「准备模型」：

- 按钮会下载并校验 SenseVoice 权重、词表和 VAD，然后加载识别器。这个过程不会开始字幕采集，也不会弹出字幕窗。
- 进度看同一个页面「状态」卡片里的「识别」，例如 `下载中 42%（99.8 MB / 228.1 MB）`。顶部状态仍显示「已停止」是正常的，准备模型不会开始收听。
- 模型已经缓存时，点按钮会直接完成，不会重复下载。

「识别」变成「待机」或「就绪」后，语音识别模型就下载完成。

## 使用

### 第一次开始

1. 在左侧导航点「实时翻译」打开控制页；不需要唤出额外窗口，也不会盖住对话。
2. 选择源语言与目的语言（例如 `自动 → English`）。
3. 点 ▶。
4. 如果还没有点过「准备模型」（模型尚未缓存），点 ▶ 后状态点会变黄，页面显示「准备模型…」，下载/加载完成后自动进入收听；已经准备过则直接开始。
5. 播放视频或加入会议，字幕出现在屏幕底部（默认字号 20、3 行）。

### 日常操作

| 想做什么 | 操作 |
| --- | --- |
| 开始 / 停止 | 左侧「实时翻译」页 ▶/⏸、托盘左键、`Ctrl+Alt+S`、`/rt start` / `/rt stop` |
| 准备模型 | 控制页「操作 → 准备模型」（只下载并加载模型，不开始采集） |
| 填翻译背景 / 提炼词表 | 控制页「翻译背景」→「提炼背景并生成词表」 |
| 切换语言 | 控制页两个下拉框、`/rt lang auto en` |
| 静音切分 | 控制页「分段 → 静音切分」 |
| 单句最长 | 控制页「分段 → 单句最长」 |
| 自动暂停 | 控制页「自动暂停」 |
| 调字号 | `Ctrl+Alt+↑` / `Ctrl+Alt+↓`，或控制页「字幕 → 字号」 |
| 显示几行 | 拖动字幕窗上下边缘改变高度，行数随高度在 2–5 行之间变化；控制页「行数」可恢复成指定行数 |
| 移动 / 缩放字幕窗 | 拖动窗口内部移动，可拖到任意显示器；拖动边缘或四角缩放，宽度不小于 320 px |
| 停止翻译并关闭字幕 | 右键字幕窗 →「停止翻译并关闭字幕」（等同 `/rt stop`） |
| 调透明度 | 控制页「透明度」滑块（20%–100%） |
| 原文/双语 | `Ctrl+Alt+B`，或控制页「显示原文」勾选 |
| 清屏 | `Ctrl+Alt+C`，或控制页「清屏」 |
| 恢复默认配置 | 控制页「默认配置」（重置切分、自动暂停与字幕，清空翻译背景/摘要/术语，语言保持不变） |
| 重新连接音频 | 控制页「重连音频」、`/rt restart`（停止状态下会直接开始收听） |
| 只看某个应用的声音 | `/rt app chrome.exe`，`/rt app off` 恢复系统声音 |

## 翻译背景与术语

实时字幕逐句翻译，默认只带最近两轮上下文。模型不知道你在看哪部作品、这场分享的产品和缩写是什么，人名、作品名和术语就容易前后不一致。开始前花一分钟填「翻译背景」并提炼一次，能明显改善这类问题。

### 推荐流程

1. 先在「语言」里选定源语言。源语言为「自动」时不会调用模型，面板会提示先选源语言；目的语言决定摘要和术语译文使用的语言。
2. 在「翻译背景」里写清你在听什么：作品、产品或项目名，或会议讨论的主要内容。例如：
   > 在看《哈利·波特与魔法石》的解说。
   > 参与一个关于AI Agent如何在企业管理中落地的会议讨论。
3. 点「提炼背景并生成词表」。插件用当前翻译模型做一次调用（最长 60 秒），生成「背景摘要」和「术语」。背景为空时按钮仍可点，点击后只提示先填背景，不会调用模型。
4. 检查结果并按需修改：摘要可直接编辑（最多 300 字）；术语每行一条「原文=译文」，可增删改。术语超过 8 条时可点「展开」查看；「清空术语」需要再点一次确认。
5. 点 ▶ 开始收听。摘要非空时，之后每句翻译都会带上它；本句命中的术语也会一起注入（不区分大小写，最多 12 条）。收听中修改也会从下一句开始生效，不需要重启。

如果暂时不想调用模型，可以跳过第 3 步：直接手填摘要和术语同样有效；只填「翻译背景」而不提炼，不会改变逐句翻译。

## 卸载

命令行安装：`dsh plugin --profile web remove dsh-rt-translation`，然后重启 DSH。

Desktop 插件页安装：在「插件」页找到「实时翻译」，先停用再移除，然后完全退出 DSH（含托盘）并重新打开，让移除生效。

如需同时删除模型缓存，删除 `$env:USERPROFILE\.dsh\speech-to-text\sensevoice`。运行期设置（切分、字幕、翻译背景等）保存在 DSH profile 的 `cordis.patch.yml`，默认是 `$env:USERPROFILE\.dsh\profiles\desktop\cordis.patch.yml`；删掉其中的 `rt-translation` 条目即可。

## UI 与热键配置

以下配置写在 profile 的 `cordis.patch.yml` 中，修改后重启 DSH：

```yaml
- id: rt-translation
  name: dsh-rt-translation
  config:
    ui:
      tray: true                 # 是否创建托盘图标
    hotkeys:
      enabled: true              # 是否注册全局热键
    segment:
      silenceMs: 550             # 静音切分（ms）
      maxSegmentMs: 8000         # 单句最长（ms）
      preRollMs: 400             # 句首缓冲（ms），保留轻声起句
    autoPauseAfterMs: 120000     # 长静音自动暂停；0 = 关闭
    subtitle:
      maxLines: 3                # 初始/默认显示几句（2–5）：最后一行为当前句；拖动高度后按高度显示
      fontSize: 20               # 字号
      opacity: 0.72              # 字幕窗不透明度（0.1–1）
      minReadMs: 1800            # 译文至少可读多久才允许滚出
```

字幕位置不再需要配置：字幕窗默认在屏幕底部居中，直接拖动即可，拖到副屏后会留在副屏；拖动边缘/四角可调整大小，宽度最小 320 px，高度对应 2–5 行。窗口大小（除行数外）只在当前会话保持；静音时保留最近几行，不会自动清空（`holdMs` 仅为兼容保留）。

## 热键

| 热键 | 作用 |
| --- | --- |
| `Ctrl+Alt+S` | 开始 / 停止 |
| `Ctrl+Alt+C` | 清空字幕 |
| `Ctrl+Alt+↑` / `Ctrl+Alt+↓` | 字号 +2 / -2 |
| `Ctrl+Alt+B` | 切换双语原文 |

## 斜杠命令

| 命令 | 作用 |
| --- | --- |
| `/rt prepare` | 预下载并加载 SenseVoice 模型，不开始字幕采集 |
| `/rt start` / `/rt stop` | 开始 / 停止；stop 同时隐藏字幕（控制页仍可打开） |
| `/rt status` | 状态、识别器、翻译路由、P50/P90 延迟、最近错误 |
| `/rt lang <src> <tgt>` | 设置语言，如 `/rt lang auto en` |
| `/rt app <name>` / `/rt app off` | 只采集指定进程 / 恢复系统声音 |
| `/rt model <provider> <model>` | 覆盖翻译模型 |
| `/rt restart` | 重新连接默认音频设备 |
| `/rt test <text>` | 不采音频，直接翻译并上屏 |

模型也可以直接调用工具 `rt_translate`（`action=prepare|start|stop|status`，可选 `source`、`target`）。

## 已知限制

- 独占全屏（DirectX exclusive）游戏之上无法保证显示；请改为无边框全屏。
- 切换默认输出设备后 `loopback-capture` 不会自动迁移端点；用 `/rt restart` 或控制页「重连音频」。
- 多显示器 DPI 不同时按主显示器缩放。
- 指定应用模式取该进程名下的第一个 PID；同名多实例暂不区分。
- v1 只支持 Windows；Linux 的扩展点见下节。
- 准备语音模型时没有进度条和中途取消按钮；下载进度只以文字显示在「状态 → 识别」，点 ▶ 触发准备时顶部还会显示「准备模型…」。
- 控制页暂时没有「翻译模型」选择；请用 `/rt model <provider> <model>`。
- 强制切分长句后，重叠部分的文本去重尚未实现。
- 字体默认使用统一字体，尚未按目的语言自动选择字体；多显示器只按主显示器定位。
- `debug.dumpAudioDir` 尚未接入，不会把音频落盘。
- 托盘图标使用 `assets/icon.jpeg`（自动缩放为 32×32）；替换该文件后重启 DSH 即可换图标。
- 控制页在左侧导航里，不会覆盖对话；侧边栏收起时只显示图标。

## 架构与 Linux 扩展点

```text
loopback-capture (PCM 48k stereo)
  → DownmixResampler (16k mono)
  → Segmenter (能量 VAD + pre-roll)
  → SenseVoice (ctx.speechToText)
  → Translator (ctx.llm.stream)
  → SubtitleModel
  → WindowsWpfRenderer (NDJSON over stdio) → overlay.ps1 (WPF)
```

与平台相关的只有两处：

- `src/capture.ts` 的 `createLoopbackCapture(platform)`：`loopback-capture` 本身已支持 Linux PipeWire，只需补应用名到 PID 的解析和权限处理。
- `src/subtitle/windows-wpf.ts` + `assets/overlay/overlay.ps1`：实现 `SubtitleRenderer` 接口即可换成 GTK/Qt/其他叠加窗；协议、控制器、命令和翻译链路不需要改。

`src/index.ts` 在非 Windows 平台会明确报错，避免半可用状态。

## 许可证

本项目以 [MIT 许可证](LICENSE) 发布，版权所有 © 2026 SmileXie。可自由使用、修改与分发，保留版权声明与许可声明即可。
