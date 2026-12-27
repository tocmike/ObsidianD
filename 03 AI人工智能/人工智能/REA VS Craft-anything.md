# 结论先行

| 问题                       | 胜者                                                       | 一句话依据                                                                                 |
| ------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **默认技术限制更小、开箱权限更大**      | **REA**                                                  | 没有 Clean room/Deep 开关，也没有逐次调用审批；装上后工具默认全开                                             |
| **全部打开后的功能面、端到端广度**      | **craft-anything**                                       | 315 个引擎工具/17 组 + 桌面 GUI + Study→Build→Check 重建流水线 + 素材生成                              |
| **纯逆向分析的目标类型广度**         | **REA**                                                  | 288 个 MCP 工具；冷门格式、固件、主机 ROM、取证日志、多反编译器供应商覆盖更野                                         |
| **开源许可证自由度**             | **craft-anything 略优**                                    | `MIT OR Apache-2.0` 双许可 vs REA 的 `MIT`；Apache 多专利授权条款                                 |
| **书面用途限制**               | **REA 写得更严、更细**                                          | REA 的 DISCLAIMER 明确列出 DRM/许可校验/反作弊/外挂/绕过认证等不支持；craft-anything 也声明不绕过 DRM、登录、反作弊       |
| **Windows 上的实用性**        | **craft-anything**                                       | 原生 Windows 安装包 + 自带 Rust 引擎；REA 在 Windows x64 属实验性，只有只读 Ghidra/IDA，无 Hopper/Kuna/终端捕获 |
| **Linux/macOS 上的专业原生逆向** | **REA**                                                  | 可挂 Hopper、Ghidra、IDA Pro/Hex-Rays、Binary Ninja、Kuna、JEB 等多种 provider                  |
| **成熟度**                  | **REA 相对更成熟，但迭代很猛、破坏性变更多**；craft-anything 自认 early alpha | REA 已到 7.2.0、验证脚本成体系；craft-anything 0.7.0 且大量工具尚未真机验证                                 |

**一句话选型：**
- 你要的是**纯逆向分析、目标类型越杂越好、默认别拦我、机器在 Linux/macOS 且有 Ghidra/IDA/Hopper** → **REA**。
- 你要的是 **Windows 上开箱即用、有界面、从“看懂原版”到“重建自己的网站/App/游戏”一条龙** → **craft-anything**（并把 Deep 模式打开）。
- 如果你问的是“哪个更愿意帮我绕过许可/DRM”——**两个都不是干这个的**：两边都在文档里明确划了这条线，详见下文。

---

# 一、权限与限制：要分四层看

## 1. 开源许可证层

| 项目 | 许可证 | 含义 |
|---|---|---|
| craft-anything | **MIT OR Apache-2.0**（README）；GitHub API 识别为 Apache-2.0 | 可商用、可修改、可闭源分发、保留版权声明即可；Apache 选项额外带专利授权；但品牌/商标/字体等素材不在许可内 |
| REA | **MIT**（REA 自有代码）；第三方材料保留各自许可 | 同样宽松；无 Apache 专利条款；第三方工具另算 |

这一层两者都宽松，**craft-anything 多一个 Apache 选项，对企业/专利场景略友好**。

## 2. 产品技术门禁层（最关键的差异）

**craft-anything 默认更严：**
- 默认 **Clean room** 模式：不读原版内部——不读代码、文件、页面源码，只允许看截图、可见文本、测量布局/颜色/字体/间距等“访客可见”内容；会看内部的工具直接拒绝并提示切 Deep。
- 切成 **Deep 模式**（`--deep`、`settings_set deep_mode true`）后：**所有工具可用**，含内置引擎、Ghidra、读网站 JS、builder 全工具；README 定位为 “for your private use”。
- Clean room 下 Claude Code 的 `Read/Glob/Grep` 等原生文件工具被禁用，读取要走审批工具；`Agent` 子代理也被拿掉；写文件、跑命令、联网都要过审批。Deep 模式则预允许只读工具和全部 MCP 工具。
- **重要：Clean room 不是 OS 沙箱**。README 明确说它只是 Craft Anything 自己拒绝提供哪些工具的规则，不隔离电脑；编码 agent 仍以你的身份运行。且 Claude Code 之外的 agent 在聊天场景并不都受 Clean room 约束。
- 默认 Clean room 之外，Aider 的原生运行甚至直接拒绝 Clean room（0.7.0 发布说明）。

**REA 默认更松：**
- 没有 Clean room/Deep 开关，装上即全部工具可用。
- 官方 MCP 契约原文：**“REA does not require permission grants or per-call approval flags.”** 只有 setup 改配置/装 Hopper 前会打印计划并要求确认；之后是否弹确认由你的 MCP 客户端自己决定。
- 工具上的 `destructiveHint`、`executesForeignCode`、`mutatesDevice` 等只是**提示**，官方明说 “hints, not authorization controls”。`mutatesDevice` 覆盖 push/install/uninstall/start/stop Android 设备；`executesForeignCode` 覆盖 process/LLDB/Electron/browser/原生 UI 场景。
- 也就是说：**动态调试、Frida、GDB/Rizin、ADB 设备操作、浏览器/Electron 观察，REA 不设二次门禁**，由 agent 和客户端自行约束。

**结论：默认技术权限 REA 更大、限制更小；craft-anything 把“看内部”做成了显式开关，但切到 Deep 后同样全开。**

## 3. 文档/社区立场层

- **REA DISCLAIMER.md 非常明确**：不支持且不会帮助——绕过 DRM、license checks、anti-cheat 或其他技术保护；开发游戏外挂/篡改在线服务；绕过未授权系统的认证、bot protection、访问控制；复制专有代码/资产；规避 AI 提供商策略；转卖/共享 AI 账号。相关 issue 会被直接关闭甚至移出社区。还强调：公开可得、持有文件、能访问调试端点 ≠ 获授权；对 agent 执行的行为负责。
- **craft-anything README** 简短些：只用于你拥有或获许可检查的软件；**“It never bypasses DRM, logins or anti-cheat.”** 重建时除非确认拥有/获许可，不得复制 logo、照片、文字。

**所以若把“限制”理解为“项目公开表态愿意支持到什么程度”：REA 的限制写得更细、更严；craft-anything 的默认产品行为更保守，但表态更简短。**

## 4. 第三方工具与系统权限层

- **REA 明确受第三方许可约束**：IDA Pro/Hex-Rays、Hopper、JEB 等必须合法获得并获授权；REA 不提供 license/key/激活；试用版/demo 仍受厂商条款约束（包括自动化、输出分享限制）；破解副本、盗用 key、未授权共享 key 均不被授权。
- craft-anything 自带纯 Rust 引擎，基础功能对外部商业工具依赖小；Deep 模式可用 Ghidra（开源），另会调用 Vineflower、JADX、Apktool、JEB、tshark、Frida、rtl_433 等外部程序，各自有许可。
- 两者都**以你的用户权限运行**，不会给你提权；区别只是“产品让不让 agent 调这些工具”。

---

# 二、逆向范围对比

## 数量口径

| 项目 | 工具数 | 说明 |
|---|---|---|
| craft-anything | **315 个引擎工具，17 个 toolset**（官方 `docs/tools.md`），另有 `rebuild_*`、`assets_key_*`、`ai_models_*`、`setup_*` 等 AI/setup 层工具；README 概称约 320 | 每个工具同时是 MCP 工具、CLI 命令、agent 可调工具 |
| REA | **288 个 MCP 工具**（我导入 npm `rea-agents@7.2.0` 的 `dist/contracts/toolContracts.js`，统计 `TOOL_CONTRACTS` 得 288，未含适配层 `discover_tools` 等） | 另有 CLI 命令；默认全量广告，可选 `hot-cold` 目录按需加载 |

数量上 craft-anything 名义更多，但**两者统计口径不同，且“注册的工具数”不等于全部开箱可用**。

## 分领域谁更强

| 领域 | craft-anything | REA | 胜者 |
|---|---|---|---|
| **原生二进制反汇编/伪 C** | 自带 Rust 引擎；Deep 可加 Ghidra；native 组 55 个工具（函数/字符串/xref/调用图/值流/跨版本函数对齐/写注释/书签等） | 依赖外部 provider：Hopper、Ghidra、IDA、Binary Ninja、Kuna；9 个 native + 30 个二进制诊断工具，含 Mach-O/PE/ELF 细节、DWARF、unwind、hardening、toolchain 识别 | **深度/专业度 REA**（能用 IDA/Hopper/BN）；**零依赖开箱 craft-anything** |
| **.NET / Java / Android 静态** | .NET 8 工具（IL/结构为主，另列 ILSpy 反编译）；Java 6（Vineflower 已对真实 JAR 验证）；Android 静态 14（JADX/Apktool/JEB 路径审计时部分未验证） | .NET managed 工具 + native boundary + 应用图；JVM 元数据/类/JAR；Android JADX + Apktool + JEB + JNI bindings + Flutter/Dart AOT | **REA 略广**；craft-anything 的 Java 实测更透明 |
| **JavaScript / Electron / Web** | 24 个 browser + 11 个 javascript + 11 个 application 工具：页面 JS 分析、代码覆盖率、standin 后端、快照/像素对比、登录态保存、Electron fuses、源码恢复、source map | 9 browser + 6 Electron + 若干 JS 运行时/网络捕获工具：页面/包分析、runtime reconcile、源码恢复、WebMCP、网络捕获、截图区域 diff | **craft-anything 更偏“重建+像素验证”**；REA 偏“观察+证据” |
| **固件 / 嵌入式 / 复古平台** | firmware regions/extract、UEFI、PE/ELF、Unity/Unreal、packet、radio、Go/Rust/WASM 等，formats 38 | **极广**：UEFI/NVRAM、Binwalk/Unblob、Android OTA/sparse/vbmeta/erofs/ext/romfs、Image4、Game Boy/GBA/NDS/N64/Mega Drive/PS-X EXE、Amiga Hunk、Classic Mac PEF、Java Card CAP、Lua bytecode、Erlang BEAM、MetaTrader EX4/EX5、LabVIEW、UniFFI、PyInstaller、Python wheels、Deno/Bun 独立二进制等 | **REA 明显更广** |
| **游戏逆向** | Unity assets/bundle/IL2CPP、Unreal pak/IoStore、Godot 重建、IL2CPP metadata | Unity/IL2CPP、Godot PCK、Ren'Py、Switch NSO/NRO、多主机 ROM、N64/GBA/NDS 等 | **REA 偏静态格式；craft-anything 偏重建 Unity/Unreal/Godot 游戏** |
| **动态调试 / 运行时** | GDB/Rizin 调试会话、Frida 9 工具、窗口/UI 捕获、Apple 调用观察、ADB 设备操作；但审计时 runtime 0 个已验证、Frida 4 个未验证 | Frida 9、GDB 4、Rizin 4、Cutter、进程行为捕获（Linux/macOS PTY）、原生调用/UI 观察、浏览器/Electron 场景、ADB 24 | **REA 更成熟**；craft-anything 多数 runtime 工具尚未真机验证 |
| **抓包 / 日志 / 数据库 / 取证** | pcap/pcapng 内置解码、tshark、radio 解码、SQLite | TShark 4.x/5.x、capinfos、sigrok 逻辑信号、Kubernetes audit logs、Windows EVTX、NTFS journal、Prefetch/LNK、SQLite、Playwright trace、.NET trace、崩溃记录 | **REA 明显更广** |
| **AI 模型/权重文件** | `ai_weights` 类只读元数据 | GGUF/safetensors/shard index/PyTorch/pickle declarations 静态检查 | **REA 略细** |
| **从逆向到“造一个自己的”** | Study→Build→Check→Ready；网站三屏宽检查、可访问性、登录态；Unity/Unreal/Godot 重建；生成图片/3D（需自备 fal.ai key）；重建声明校验 | 主要到“解释特性 + 证据 + 恢复代码片段”，官方 show case 有 DX-Ball 声像函数恢复为 C 并用 3,205 用例核对；无内置整站/整 App 构建流水线 | **craft-anything 完胜** |
| **练习/评测环境** | 无特别强调 | “build computer” 工具组（10 个）：搭建本地可操作环境、录制、检查、导出，用于 agent 训练/评测 | **REA 独有** |

---

# 三、平台、安装与工程维度

| 维度 | craft-anything | REA |
|---|---|---|
| 主要语言/形态 | 纯 Rust；桌面 GUI（egui）+ CLI + MCP server + Web WASM viewer | TypeScript/Node；CLI + MCP server（无自带桌面 GUI） |
| 平台 | Windows x64/arm64、macOS、Linux（AppImage/deb/rpm/Flatpak/Arch 包，另有 riscv64 构建）、FreeBSD x86_64/aarch64、Web | Linux x64/arm64、macOS arm64/x64、Windows x64（**实验性、只读 Ghidra + IDA**，无 Hopper/native Kuna/live terminal capture）、Windows arm64 受限（Ghidra/JADX/JS worker 需 x64 Node）、WSL2 可用于 Linux 工作流 |
| 运行依赖 | Rust 1.97+ 构建；预编译安装包；内置引擎基本自足；Deep 可装 Ghidra；外部可选 Vineflower/tshark/Frida 等 | Node `^22.23.4 \|\| ^24.22.1 \|\| >=26.12.1` + npm；`npx rea-agents setup` 会改 agent 配置（先备份）；npm 包解压约 **210 MB、11,551 个文件**（压缩包 51 MB）；可选依赖 Frida 17.31.1；深度反编译要自装 Ghidra/Hopper/IDA/BN/Kuna/JEB |
| 上手难度 | 低：有 GUI 和预编译包，点选目标即可；Advanced 工作台再深入 | 中高：终端/npm、装 provider、配 MCP、读大量文档（mcp-contracts 224 KB） |
| 版本/成熟度 | **v0.7.0（2026-12-08）**；README 自认 early alpha；创建于 2026-10-31，约 2 个月大 | **rea-agents 7.2.0（2026-12-17）**；创建于 2026-04-14，约 8.5 个月；7.2.0 一次发布含 1,327 commits / 1,300 merged PRs，并带多项 breaking changes |
| 发布节奏/稳定性 | 早期快速迭代；0.7.0 号称 1,100+ 改动、修复 50+ 问题；很多能力“已写未 live 跑” | 迭代更猛、工程化重；有大量 `verify-real-*` 真机验证脚本；但破坏性变更频繁（CLI 参数、工具返回结构等） |
| 文档 | README 多语言、`tools.md` 自动生成、`tool-status.md` 审计、`claude-code.md`、`STATUS.md` | VitePress 文档站、安装/CLI/MCP 契约/支持目标/限制清单/各 provider 指南；非常细但体量大 |
| 扩展性 | 插件：MCP servers + WASM components（需 wasm-plugins 构建选项） | 多 provider 适配、自定义 MCP 注册、hot/cold 工具目录、可加 IDA bridge/JEB MCP 等 |
| 费用 | 软件免费；构建用你自己的 Claude Code 等订阅或 API key；图片/3D 可选 fal.ai key | 软件 MIT 免费；深度分析可能需自购 IDA/Hopper/JEB；AI 由你的 agent 账单承担 |

---

# 四、Agent 集成与工作流

- **craft-anything**：自己是“AI 应用”，主推 Claude Code 当 builder（运行你本机未修改的 `claude`，用你自己的登录，不碰账号）；另支持/已发现 Codex、GitHub Copilot、Grok Build、Kimi Code CLI、Gemini CLI、Qwen Code、opencode、goose、Hermes、Maki、Devin、Aider、ZCode，以及 **DeepSeek Harness on Windows**（0.7.0 发布说明新增发现）。但 README 明确部分适配器只是写好、未 live 验证；API-key 后端目前只做问答分析，不直接构建。
- **REA**：定位是给现有 coding agent 装“逆向的手和眼”。npm 包含对 Claude Code、Codex、Copilot、Gemini、Grok、Qwen、Cline、OpenCode、Pi、Hermes、DeepSeek、CommandCode 等客户端的验证脚本/配置路径；也支持手工注册 MCP。另有 `verify:deepseek-client`，对 DSH 有明确适配痕迹。
- **审批体验**：craft-anything 有图形化审批卡片（Allow once / Always for this project / Don't allow），可按项目把 web、命令、项目外文件、push/publish、删除、系统修改分别设为 allow/ask/refuse；但官方也承认 `commands: allow` 时 builder 以你的权限跑任意命令，审批“不是墙”。REA 没有内建审批，全靠 MCP 客户端。

---

# 五、证据链与可信度

- **REA**：结构化的 Evidence 契约是核心卖点——每次工具返回带 `evidence_id`、摘要/完整视图、分页、覆盖率与局限、证据包导入导出、缓存复用、完整性校验；比较类工具要求证据同一家族；还明确“部分结果不能证明删除/不存在”。缺点：体系复杂，契约严格，升级常有 breaking changes。
- **craft-anything**：也有 evidence 记录（confidence/coverage/limitations）、unknowns、ledger、coverage evaluate、rebuild claim check、报告；但官方 `tool-status.md` 的审计（2026-10-16，Windows 11 真实输入）显示不少工具尚未验证：
  - Runtime：0 verified / 5 unverified
  - Frida：5 verified / 4 unverified
  - Android device (adb)：2 verified / 23 unverified
  - Apple：8 verified / 6 unverified（多为合成 Mach-O/plist）
  - Android 静态：9 verified / 4 unverified
  - 之后新增 16 个工具，含 GDB/Rizin/objdump/tshark 等
  - 内置引擎在真实 stripped 二进制上做了修复与回归（Go 函数名、函数边界、字符串切分等），但仍是 alpha。

**可信度：REA 的验证与证据体系更成体系；craft-anything 更坦诚地公开了哪些没验证，但实际可用面要打折看。**

---

# 六、热度与体量快照（2026-12-27 抓取 GitHub API）

| 指标 | craft-anything | REA |
|---|---|---|
| Stars | 56,236 | **511,938** |
| Forks | 10,967 | **121,566** |
| Watchers/Subscribers | 257 | **1,885** |
| Open issues | 726 | 990 |
| 创建时间 | 2026-10-31 | 2026-04-14 |
| 最近 push | 2026-12-26 | 2026-12-27 |
| 仓库体积 | 37,294 KB | 419,428 KB |
| 最新版本 | v0.7.0（12-08） | rea-agents 7.2.0（12-17） |
| 主题标签 | 无 | agent-skills、ai、android、claude-code、cli、cpp、dsh-plugin、java、javascript、linux、mcp、nodejs、python、rust、typescript 等 |

说明：两个项目的星数都非常高（REA 51 万星已是 GitHub 顶级量级），热度只能说明关注度，不能直接等同于质量或安全性；尤其 craft-anything 仅两个月大。

---

# 七、风险与限制清单

**craft-anything 的风险点：**
- Early alpha，部分功能只对替身/合成样本测过。
- Clean room 只是工具级规则，不是沙箱；切 Deep 或 agent 自带工具可能绕过预期边界。
- builder 执行命令以你的身份运行；`commands: allow` 默认信任 builder；npm install 等依赖安装会执行代码（README 建议 `--ignore-scripts`）。
- 插件（MCP server、WASM）扩大攻击面。
- 自动生成的素材/重建结果可能涉及版权/商标，需自行确认。

**REA 的风险点：**
- 没有内建逐调用审批；Frida/GDB/ADB 安装/卸载/推文件/启停 App 等操作直接按请求执行。
- 第三方商业工具授权风险自担；试用版自动化限制、输出分享限制需遵守厂商条款。
- Windows x64 支持实验性、能力受限；Windows arm64 更受限。
- Node/npm 依赖树巨大（210 MB 解压），供应链面大；官方提醒只从仓库、rea.tools、npm `rea-agents` 获取。
- 结果可能不完整/错误，需人工复核证据。
- 高频 breaking changes，升级需读迁移指南。

---

# 八、最终建议

1. **只比“纯逆向权限与限制”**：**REA 赢**——默认没有 Clean room 和审批门禁，动态调试/设备操作全开放。
2. **只比“可逆向的目标种类”**：**REA 略赢**——尤其是固件、复古主机、取证日志、冷门格式、多反编译器供应商。
3. **比“从逆向到重建的完整能力”**：**craft-anything 赢**——GUI、内置引擎、网站/App/游戏重建、像素与行为对比、素材生成，是完整产品。
4. **比“书面立场谁更宽松”**：**REA 的限制写得更多更明确**；两者都不支持绕过 DRM/许可校验/反作弊。许可证层面 craft-anything 的 MIT/Apache 双许可略优。
5. **结合你的 Windows 环境**：想省事、要 GUI 和开箱即用 → 先用 **craft-anything**（记得开 Deep 模式，并了解审批并非沙箱）；想做专业原生逆向、愿意装 Ghidra/IDA 或走 WSL2/Linux → 上 **REA**。两者并不冲突，可以同时作为 MCP 工具接入你的 coding agent。

> 口径说明：以上为 2026-12-27 抓取的 README、DISCLAIMER、`docs/tools.md`、`docs/tool-status.md`、`docs/claude-code.md`、`docs/reference/supported-targets.md`、`mcp-contracts.md`、npm 包 `rea-agents@7.2.0` 源码及 GitHub API 元数据；REA 工具数 288 为实测导入 `TOOL_CONTRACTS` 所得，craft-anything 315 为其官方生成文档数字。两个项目迭代都很快，具体能力以你安装时的版本为准。