# Limpu Changelog

> **Note**: The auto-generated Source code (zip / tar.gz) links in Assets are snapshots of this release repo itself (Changelog / docs), **not Limpu product source** — the product is not yet open source; please use the platform artifacts below for installation.
> **说明**：Assets 中的 Source code (zip / tar.gz) 为本发布仓自身的自动快照，**非 Limpu 产品源码**——产品暂未开源，安装请以下方平台产物为准。

## v0.2.0

### Overview
- Everything since 0.1.0: a more complete immersive mode, session state at a glance, and refreshed glass and motion throughout

### Immersive Interaction (Generative UI)
- The agent's text replies are now visible: a tail panel expands below the dynamic island to show the turn's reply, scrollable, with a one-click Clear action
- More reliable immersive turns: the agent knows which scene you are on, and a turn that used tools but produced nothing for the canvas is retried once in the same turn
- Orderly scene transitions: exits play before the page slides and shared elements land first, while narrative progress continues; replay starts from the top, and returning to a scene resumes where you left off
- Generated pages land right more often: the canvas describes its own capabilities (components, styles, diagrams and 13 theme presets), and chart types grow from 5 to 14
- Self-correction: the canvas measures content overflow and reports it back, so clipped or cramped layouts get fixed in the next round; stalled reveals and transitions are detected and released
- Transport controls respond again: play / pause, complete, replay, reset and the timeline buttons all work; the timeline supports keyboard control, and its keys are rebindable in the shortcuts panel
- Agents can watch motion: they can capture a scene's animation frame by frame, triggering interactions automatically and handing the model a numbered contact sheet
- Per-scene motion profiles (Flow / Cinematic / Instant), honoring the Reduce motion setting; theme autonomy — switching the app between light and dark no longer alters the generated canvas

### Sessions & Multitasking
- Session state at a glance: unified pending / active / error / unread markers, cleared when you enter the session; a new Running panel in the sidebar
- Multi-session isolation: switching sessions no longer leaves the standby rain behind or shows another session's generation and read-aloud state; the rain appears only in an idle, empty session
- After a crash or interruption, history no longer shows a false still-generating state or replays half-written content
- The input history panel scrolls through every entry; hover long entries to read them in full

### Models & Agent CLIs
- Per-session model binding: pick a model inside a session and it stays with that session — kept after restart, and sub-agents spawned in the session follow it
- Fixed Claude Code, Codex, Gemini CLI and opencode potentially going undiscovered when Limpu is launched from the desktop on macOS; availability is verified by actually starting each CLI, with a new Rescan action in Settings
- The model in effect for each CLI is read from its local config and confirmed when the turn starts; fixed Codex replies not streaming
- Surveys and questions work again with an external CLI as the immersive coordinator; custom providers with an API base URL are no longer reported as unconfigured

### UI & Motion
- Liquid glass upgraded: a clearer thick-frosted texture that flows with the pointer
- While a reply is generated, a comet trail circles the send button (generation feedback moves from the dynamic island to the send button)
- Reduce motion is now fully honored; tooltips appear instantly on click or keyboard focus and no longer pop up on a passing hover
- Collapse / expand animations follow neighboring content frame by frame; the navigation bar is rewritten with constant slots and zero overlap in any state
- Fixed: a whole-page double fade on scene jumps; navbar tooltips jumping or hanging on exit; glass chrome fading correctly with opacity; the scene view filling the available height; some dialogs not closing on Esc; arrow keys not responding right after a scene loads
- Text selection in generated content: highlight, cursor and the read-aloud / copy bar follow the actual glyph layout

### Shortcuts & Input
- One unified shortcuts panel covering every app and scene binding; modified defaults can be rebound or unbound and take effect immediately
- With an input focused, editing keys (arrows, Enter, Space, Backspace and the like) go to the input and list navigation in search fields keeps working, while Esc, Tab and Ctrl / Super combinations still go to the app
- The IME is enabled only while an input is focused; leaving the input ends any in-flight composition, so the first Esc is no longer swallowed by the IME

### Performance & Stability
- A static interface sleeps with zero frames and near-zero CPU (with a generated narrative canvas open as well); animations are consumed at paint time and no longer trigger relayouts
- Single instance: launching again while Limpu is running (from any path or version) brings the existing window to the front instead of opening a second one
- Rendering fixes: inset shadows, rounded background images and background-image fades are drawn properly

### Updates & Release
- Release notes in the update center are bilingual (中文 / English) and follow the interface language instantly, falling back to English
- Fixed in-app updates on macOS never applying (the staged app lacked the executable bit); installers and update packages now carry identical file sets, and the macOS installer is about half the size
- Upgrading from 0.1.0: download the installer for your platform and install manually

---

### 本版概览
- 涵盖自 0.1.0 以来的全部更新：沉浸模式更完整，会话状态一目了然，玻璃质感与动效全面焕新

### 沉浸式交互（生成式界面）
- AI 的文字回复可见：灵动岛下方展开收尾面板显示本轮回复，可滚动、可一键清扫
- 沉浸更可靠：AI 自动感知你当前停留的场景；整轮调用了工具却未输出到画布时，同轮自动补跑一次
- 场景切换更有序：退场先于翻页、共享元素先落位，转场期间叙事进度不中断；重演从头播放，回访恢复离开时的进度
- 生成页面更准：画布自描述能力面（组件、样式、示意图与 13 套主题预设），图表类型由 5 种扩展到 14 种
- 自我修正：量测内容溢出并回传，被裁切或拥挤的布局在下一轮自动修正；揭示链与转场停滞会被检测并自动释放
- 走带控制恢复响应：播放 / 暂停、完成、重演、复位与时间条按钮均可正常触发；时间条支持键盘走带，走带键可在快捷键面板改键
- 智能体会「看动效」：可对场景动效发起逐帧采集，自动触发交互并连拍成带帧号的图板交给模型分析
- 场景级运动档位（Flow / Cinematic / Instant），遵循「减弱动效」；主题自治——切换应用明暗主题不再改变已生成的画布

### 会话与多任务
- 会话状态一目了然：待确认 / 活动 / 错误 / 未读标识统一，进入会话即消除；侧栏新增「运行中实例」面板
- 多会话隔离：切换会话不再残留待机雨景，也不串显其他会话的生成与朗读状态；待机雨景只在空会话且空闲时出现
- 崩溃或中断后重启，历史不再显示「仍在生成」的假状态，也不回灌半截内容
- 输入历史面板可滚动浏览全部记录，长条目悬停可看全文

### 模型与智能体 CLI
- 会话绑定模型：在会话内选择模型即随会话保存，重开后保持，会话内派生的子智能体同步跟随
- 修复 macOS 上从桌面启动时 Claude Code、Codex、Gemini CLI、opencode 可能全部无法发现；可用性改为真实启动探测，设置页新增「重新扫描」
- 各 CLI 的生效模型读取本地配置并在回合开始时确认；修复 Codex 回复不流式显示
- 外部 CLI 作为沉浸协调者时问卷 / 提问不再失灵；自定义服务商已填接口地址时不再误报「未配置」

### 界面与动效
- 液态玻璃升级：更通透的厚磨砂质感，随鼠标流动形变
- 生成回复时，彗星流光环绕发送按钮（生成反馈位置由灵动岛改为发送按钮）
- 「减弱动效」真正生效；提示卡在点击或键盘触发时即时显示，悬停掠过不再弹出
- 折叠 / 展开动画逐帧跟随相邻内容；导航条整体重写，槽位恒定、任意状态零重叠
- 修复：场景跳转整页二次隐显；导航条悬浮提示退场跳位或卡死；玻璃材质随透明度正确淡出；场景视图铺满可用高度；部分对话框按 Esc 无法关闭；场景刚加载时方向键无响应
- 生成内容的文本圈选：高亮、光标与朗读 / 复制浮条贴合真实字形布局

### 快捷键与输入
- 快捷键面板统一为一张总表，涵盖应用与场景的全部键位；带修饰键的默认键可改可解绑，改后立即生效
- 输入框持焦时编辑键（方向、回车、空格、退格等）归输入框，检索框内的列表导航照常可用；Esc、Tab 与 Ctrl / Super 组合键仍归应用
- 输入法只在焦点落在输入框时开启；离开输入框即结束在飞的拼音合成，「第一下 Esc 被输入法接走」不再出现

### 性能与稳定性
- 界面静止时完全停帧入睡，CPU 占用趋近于 0（已打开生成式叙事画布时同样如此）；动画改为绘制期消费，不再因动画值变化触发重排
- 应用全局单实例：已开着时再次启动（不同路径、不同版本同样如此）会把已有窗口带到前台，不再多开互踩
- 渲染修复：内阴影、圆角背景图与背景图淡入的绘制问题修正

### 更新与发布
- 更新中心的更新说明支持中英双语，随界面语言即时切换（缺省回退英文）
- 修复 macOS 上应用内更新无法生效的问题（更新包解包后主程序缺执行位）；安装包与更新包内容逐文件一致，macOS 安装包体积约减半
- 从 0.1.0 升级：请下载对应平台的安装包手动安装

# Limpu Changelog

> **Note**: The auto-generated Source code (zip / tar.gz) links in Assets are snapshots of this release repo itself (Changelog / docs), **not Limpu product source** — the product is not yet open source; please use the platform artifacts below for installation.
> **说明**：Assets 中的 Source code (zip / tar.gz) 为本发布仓自身的自动快照，**非 Limpu 产品源码**——产品暂未开源，安装请以下方平台产物为准。

## v0.1.0

The first public release of Limpu: a desktop-native agent platform — generative UI, multi-agent collaboration, a unified model gateway and sandboxed execution, with your data staying local.

---

Limpu 首个公开发布：一个运行在桌面上的通用智能体平台——生成式界面、多智能体协作、统一模型网关与沙箱安全执行，数据全程留在本地。

### Immersive Interaction (Generative UI)

- Scenario UI driven by the AiX protocol: layout and content generated on the fly by agents, streaming straight to GPU rendering
- Scenarios evolve along a timeline: jump back, branch, replay, reshape at will
- Text selection, copy and full-block read-aloud inside scenario content
- Generative canvas (deck) with built-in diagnostics and quality chain

### Intelligent Units (IU) & Multi-Agent Collaboration

- Intelligent Units (IU): AI applications as cards, tab-managed, with live generation feedback in a dynamic-island strip
- Hierarchical sub-agent delegation: capability inheritance, live-growing task trees, cascading termination
- Workflow engine, scheduled jobs, event triggers; background tasks and lane-isolated parallel execution
- Built-in Skills system: multi-tier skill sources, check-to-inject into sessions
- Specs / Todos / sub-agent & background task panels for at-a-glance run state

### Model Gateway

- Unified model routing: OpenAI-compatible / Anthropic / Gemini / Responses API protocols, 121+ providers
- Layered model catalog, aliasing, session-level reasoning-effort control
- Mainstream agent CLIs: auto-discovers local Claude Code, Codex, Gemini CLI, opencode and more — reuse their accounts and logins; sub-agents run on the tools you already know
- MCP both ways: connect to external MCP servers as a client; expose built-in tools as an MCP server to external CLIs

### Sessions & Memory

- Session management: archive, favorites, hybrid search, launcher
- Two-tier memory (structured + semantic), Obsidian wikilink compatible
- Workspace / project as first-class entities: project mounts, full context & tool-trail replay
- In-session image sending with Lightbox preview

### Tools & Security

- Built-in toolset: file I/O, web search, terminal and more
- WASM sandbox: tool calls run isolated by default
- Approval chain: global deny-list → allow-list → permission tiers → human approval, fully auditable
- Four-tier working-directory mounts with controllable guest/host visibility

### Voice

- TTS / ASR via external providers: OpenAI voices, Qwen, Volcengine and more
- Streaming TTS playback; selection read-aloud floating bar

### UI & Experience

- Native frameless window: custom title bar + system tray (Windows / macOS)
- Bilingual UI: three interface-language modes (system / 中文 / English), reply-language awareness
- Keyboard shortcuts: two-layer binding + visual key editor
- Plugin center: WASM plugins and grammar packs, npm ecosystem direct

### Data & Privacy

- Local-first: encrypted credential storage, on-device sessions, zero mandatory telemetry
- Movable user-data root: forwarding pointer keeps old locations seamless
- Performance discipline: steady frame rate during generation, zero-cost idle sleep

### Delivery & Auto-Update

- Installers: Windows x64 (NSIS installer / zip), macOS Apple Silicon & Intel (DMG / zip)
- Auto-update: Ed25519-signed update manifest hosted at www.limpu.ai, three-tier check cadence

---

### 沉浸式交互（生成式界面）

- AiX 协议驱动的场景界面：布局与内容由智能体即时生成、流式涌现，直通 GPU 渲染
- 场景沿时间线演进：可回溯跳转、可分支回放、可随时重塑
- 场景内容文本圈选、复制与整段朗读
- 生成式画布（deck）：诊断与质量链内建

### 智能单元（IU）与多智能体协作

- 智能单元（IU）：以卡片承载 AI 应用，Tab 化管理，灵动岛实时反馈生成状态
- 子智能体层级委派：权限逐级继承、任务树实时生长、级联终止
- 工作流引擎、定时任务、事件触发器，后台任务与隔离车道并行执行
- 内置技能（Skills）体系：多级技能来源，勾选即注入会话
- Specs / Todos / 子智能体与后台任务面板，运行状态一目了然

### 模型网关

- 统一模型路由：OpenAI 兼容 / Anthropic / Gemini / Responses API 多协议接入，121+ 供应商
- 模型目录分层管理、别名映射、思考级别（reasoning effort）会话级调控
- 主流 Agent CLI 直连：自动发现本机 Claude Code、Codex、Gemini CLI、opencode 等，复用既有账号与登录，子智能体直接跑在你熟悉的工具上
- MCP 双向集成：作为客户端连接外部 MCP 服务器；也可将内置工具以 MCP server 形式提供给外部 CLI

### 会话与记忆

- 会话管理：归档、收藏、混合搜索与启动器直达
- 双层记忆体系（结构化 + 语义），兼容 Obsidian 双向链接
- 工作区 / 项目一等实体：项目挂载、上下文与工具轨迹完整重放
- 会话图片发送与 Lightbox 大图预览

### 工具与安全

- 内置工具集：文件读写、Web 搜索、终端等
- WASM 沙箱执行：工具调用默认隔离运行
- 审批链：全局黑名单 → 白名单 → 权限等级 → 人工审批，全程可审计
- 工作目录四档作用域挂载，guest / host 可见性可控

### 语音

- 语音合成（TTS）与识别（ASR）外置供应商路由：OpenAI 音色、千问、火山引擎等
- 流式 TTS 播放、划词朗读浮条

### 界面与体验

- 原生无边框窗口：自绘标题栏 + 系统托盘（Windows / macOS）
- 中英双语：界面语言三档（跟随系统 / 中文 / English），智能体回复语言感知
- 快捷键体系：双层键位绑定 + 可视化键位编辑
- 插件中心：WASM 插件与语法包插件化，npm 生态直连

### 数据与隐私

- 本地优先：凭证加密存储、会话本地保存、零强制遥测
- 用户数据根可自定义迁移：转发指针保证旧位置无缝衔接
- 性能治理：生成期帧率稳定、静置自动入睡零占用

### 交付与自动更新

- 安装包：Windows x64（NSIS 安装器 / zip）、macOS Apple Silicon + Intel（DMG / zip）
- 自动更新：Ed25519 签名更新清单（www.limpu.ai 托管），检查节奏三档可控
