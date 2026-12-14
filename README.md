# Awesome Daily Picks

每日 GitHub 热门与新兴开源项目精选，按类别整理，每小时更新。
项目来自每日日报的核实记录（每条标注了推荐日期），星标数为整理时（2026-12-14）的数据，之后会变化。

**收录规则**：只收录星标 > 500 的项目。

**关于星标真实性**：本仓库会对星标异常的项目做标记，判断依据包括星标/复刻比（正常热门代码项目多在 5–30）、增长速度与仓库年龄是否匹配（如创建 1 个月内破万星、3 个月内破 5 万星）、社区活跃痕迹（如 open issue 数）。疑似项目的条目末尾带 ⚠️ 并写明信号。标记代表疑似、非定论，读者自行判断。

## 目录

- [AI Agent 与智能体](#ai-agent-与智能体)（23 个）
- [AI 模型、推理与训练](#ai-模型推理与训练)（13 个）
- [AI 应用](#ai-应用)（9 个）
- [开发工具与效率](#开发工具与效率)（12 个）
- [系统工具与自托管应用](#系统工具与自托管应用)（12 个）
- [基础设施、安全与运维](#基础设施安全与运维)（9 个）
- [金融、量化与数据](#金融量化与数据)（5 个）
- [学习资源与精选清单](#学习资源与精选清单)（6 个）
- [其他新兴实验](#其他新兴实验)（3 个）
- [更新说明](#更新说明)

## AI Agent 与智能体

- [mattpocock/skills](https://github.com/mattpocock/skills) ⭐ 346,334 · Shell — 作者自用的 Agent 技能集（.agents 目录），给编程 Agent 用的实战技能包。（推荐于 2026-12-06）
- [obra/superpowers](https://github.com/obra/superpowers) ⭐ 337,347 · Shell — Agent 技能框架加一套软件开发方法论，给编程 Agent 用的工作流规范。（推荐于 2026-12-13）
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) ⭐ 271,670 · Python — Nous Research 的开源 Agent，主打能随使用不断成长、积累经验。（推荐于 2026-12-11）
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) ⭐ 211,991 · JavaScript — 让 AI Agent 像最懒的资深工程师那样思考：能不写的代码就不写。（推荐于 2026-12-12）
- [stablyai/orca](https://github.com/stablyai/orca) ⭐ 179,765 · TypeScript — 用自己的订阅（Claude Code、Codex 等）跑一支 Agent 舰队，支持桌面、手机和远程运行。（推荐于 2026-12-07）
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) ⭐ 120,083 · Python — 给 Agent 一双看互联网的眼睛：一个 CLI 读搜 Twitter、Reddit、YouTube、B 站、小红书等平台。（推荐于 2026-12-09）
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) ⭐ 99,342 · TypeScript — 在任意电脑或手机上控制 Claude Code、Codex 等编程 Agent。（推荐于 2026-12-13）
- [ruvnet/ruflo](https://github.com/ruvnet/ruflo) ⭐ 84,266 · TypeScript — Agent 运行框架，支持多 Agent 群体协作和自主工作流。（推荐于 2026-12-09）
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) ⭐ 84,138 · Python — Agent 技能：跨 Reddit、X、YouTube、HN 等十几个来源调研任意话题的近况。（推荐于 2026-12-07）
- [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) ⭐ 79,502 · Python — 聚合免费额度，在终端、IDE 或手机上免费使用 Claude Code、Codex 等编程 Agent。（推荐于 2026-12-06）
- [hindsightai/hindsight](https://github.com/hindsightai/hindsight) ⭐ 72,570 · Python — 给 Agent 用的记忆系统，能从过去的交互里学习。（推荐于 2026-12-09）
- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⭐ 51,885 · Dart — 把 DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。（推荐于 2026-12-14）⚠️ 疑似刷星：创建约 1.5 个月即 5.2 万星，增长异常快；不过复刻比与 issue 数正常，星标数谨慎参考。
- [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) ⭐ 48,332 · Python — 开源个人 AI 助手与 Agent 框架，能规划任务、调用工具技能，带记忆自我进化。（推荐于 2026-12-09）
- [mksglu/context-mode](https://github.com/mksglu/context-mode) ⭐ 39,087 · JavaScript — 本地插件，把工具输出挡在编程 Agent 的上下文窗口之外，省 token。（推荐于 2026-12-10）
- [langbot-app/LangBot](https://github.com/langbot-app/LangBot) ⭐ 24,419 · Python — 在聊天里干活的 AI Agent 平台，支持 Discord、Slack、Telegram、企业微信等机器人接入。（推荐于 2026-12-10）
- [andrewyng/openworker](https://github.com/andrewyng/openworker) ⭐ 23,471 · Python — 桌面应用加 Agent 框架 SDK，用来做调研、写作、审代码等日常任务，可自选云端或本地模型。（推荐于 2026-12-07）
- [google/artemis](https://github.com/google/artemis) ⭐ 19,031 · Python — 把自然语言指令变成可靠的 Android 自动化流程，Google 出品。（推荐于 2026-12-11）
- [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) ⭐ 15,713 · TypeScript — 可自托管的开源 AI 机器人，替代闭源方案，可接任意 Agent、模型和工具。（推荐于 2026-12-13）
- [RinDig/icm-architect](https://github.com/RinDig/icm-architect) ⭐ 12,007 · Python — Agent 技能：把任意流程、想法或问题设计成文件夹式的工作区架构。（推荐于 2026-12-06）
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) ⭐ 11,363 · Python — 微软的 Agent 框架实验：只保留一个 bash 工具和约 200 词的提示词。（推荐于 2026-12-08）
- [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) ⭐ 10,291 · Python — 可完全离线运行的 Python Agent 框架，面向注重隐私的团队和个人电脑。（推荐于 2026-12-12）
- [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) ⭐ 3,534 · TypeScript — MiniMax 开源的编程 Agent 框架与本地运行时，含终端界面、CLI 和 SDK。（推荐于 2026-12-11）
- [AgenticOrgLab/ExecOrchestra](https://github.com/AgenticOrgLab/ExecOrchestra) ⭐ 3,207 · Python — 异构资源编排框架，把工具、模型、技能和 Agent 组合成可执行计划。（推荐于 2026-12-10）⚠️ 疑似刷星：星标/复刻比约 160（正常热门项目多在 5–30），open issue 仅 2 个，星标数谨慎参考。

## AI 模型、推理与训练

- [unslothai/unsloth](https://github.com/unslothai/unsloth) ⭐ 83,856 · Python — 本地运行和训练大模型与扩散模型的 UI，支持 GGUF、MLX 等多种格式与模型。（推荐于 2026-12-06）
- [Niko1221/Strata](https://github.com/Niko1221/Strata) ⭐ 62,609 · C++ — 让大模型在普通消费级硬件上跑的推理引擎，一键安装，支持各家 CPU/GPU。（推荐于 2026-12-06）⚠️ 疑似刷星：创建不到 3 个月即 6.2 万星，增长异常快；不过复刻比正常、issue 很多，星标数谨慎参考。
- [p-e-w/heretic](https://github.com/p-e-w/heretic) ⭐ 47,028 · Python — 免训练修改语言模型：去除审查、抑制废话和谄媚等（仓库已归档）。（推荐于 2026-12-07）
- [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) ⭐ 40,203 · Rust — 一条命令查清你的硬件能跑哪些模型，覆盖数百个模型与服务商。（推荐于 2026-12-14）
- [jundot/omlx](https://github.com/jundot/omlx) ⭐ 25,670 · Python — Apple Silicon 上的 LLM 推理服务器，带连续批处理和 SSD 缓存，菜单栏管理。（推荐于 2026-12-06）
- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) ⭐ 19,029 · Rust — 把模型摊到 GPU、内存和 SSD 上运行的推理引擎，让日常电脑也能跑大模型。（推荐于 2026-12-08）
- [cactus-compute/cactus](https://github.com/cactus-compute/cactus) ⭐ 15,442 · Python — 面向消费设备的端侧智能引擎，体积小，支持 Agent、语音和视觉。（推荐于 2026-12-09）
- [FareedKhan-dev/kimi-k3-in-c](https://github.com/FareedKhan-dev/kimi-k3-in-c) ⭐ 13,296 · C — 用纯 C99 在单颗 CPU、8.24GB 内存里跑 2.78 万亿参数的 Kimi K3 推理。（推荐于 2026-12-13）
- [jesdga95/basalt](https://github.com/jesdga95/basalt) ⭐ 6,799 · C++ — 为 NVIDIA Blackwell 优化的本地推理引擎。（推荐于 2026-12-07）
- [usemoss/moss](https://github.com/usemoss/moss) ⭐ 5,620 · Python — 低延迟 LLM 推理，内置检索，面向语音、Web 和长时运行的 Agent。（推荐于 2026-12-10）
- [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) ⭐ 3,471 · Python — 面向 AWS Trainium 的生产级 LLM 推理引擎，基于 vLLM。（推荐于 2026-12-10）
- [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) ⭐ 3,150 · C++ — 让加速器内核直接读写 NVMe SSD 上的数据块，MiniMax 出品的存储直通方案。（推荐于 2026-12-12）
- [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) ⭐ 3,107 — 通义千问的多模态模型，用共享代码表示生成视觉、语言和音频。（推荐于 2026-12-12）

## AI 应用

- [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) ⭐ 64,588 · Python — B 站开源的少样本语音克隆 TTS，1 分钟语音就能训练出不错的合成模型。（推荐于 2026-12-08）
- [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) ⭐ 24,075 · Python — 开源 AI 视频剪辑桌面工具，把长视频自动剪成带字幕封面的短视频。（推荐于 2026-12-07）
- [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) ⭐ 11,003 · Python — 开源客户开发平台，跑在自己的 Claude/ChatGPT 套餐上，找公司和决策人、验证邮箱。（推荐于 2026-12-10）
- [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) ⭐ 8,596 · TypeScript — 桌面端一站式本地 AI 工作室：聊天、生图、生视频和编程 Agent，一个应用搞定。（推荐于 2026-12-10）
- [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) ⭐ 7,042 · JavaScript — 把想学的内容变成互动游戏的 AI 学习平台，港大团队出品。（推荐于 2026-12-08）
- [nexu-io/opengame](https://github.com/nexu-io/opengame) ⭐ 6,835 · TypeScript — 面向 Unity/Unreal 的游戏开发 Agent 工具集，支持多种编程 Agent。（推荐于 2026-12-09）
- [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) ⭐ 6,258 · Python — 在自己电脑或手机上跑无审查 AI：自动检测设备、选模型并装进 Ollama。（推荐于 2026-12-11）
- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) ⭐ 3,093 · TypeScript — WebGL2 的 Live2D 工作室，带面部追踪和 Agent 技能支持。（推荐于 2026-12-11）
- [xikhar/pixelcore](https://github.com/xikhar/pixelcore) ⭐ 2,830 · JavaScript — Agent 技能：做像素风游戏和动画。（推荐于 2026-12-12）

## 开发工具与效率

- [tt-a1i/archify](https://github.com/tt-a1i/archify) ⭐ 109,675 · JavaScript — 把想法、方案或代码库变成可交互图表或一页式答案，支持多种图表类型。（推荐于 2026-12-08）
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) ⭐ 63,573 · TypeScript — Chrome DevTools 的 MCP 服务器，让编程 Agent 能调试浏览器。（推荐于 2026-12-06）
- [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) ⭐ 33,336 · JavaScript — 把任意网站变成 CLI，并为 AI Agent 自动化已登录的 Chrome。（推荐于 2026-12-08）
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) ⭐ 23,543 · Rust — 1.2MB 纯 Rust 的 3D 建模引擎，为 AI Agent 设计的无头 Blender 替代品。（推荐于 2026-12-09）⚠️ 疑似刷星：创建 11 天即 2.3 万星，增长异常快；不过复刻比与 issue 数正常，星标数谨慎参考。
- [thesysdev/openui](https://github.com/thesysdev/openui) ⭐ 23,408 · TypeScript — 生成式 UI 的开放标准。（推荐于 2026-12-07）
- [xtool-org/xtool](https://github.com/xtool-org/xtool) ⭐ 18,040 · Swift — 跨平台 Xcode 替代品，在 Linux/Windows/macOS 上构建部署 iOS 应用。（推荐于 2026-12-12）
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) ⭐ 7,482 · Rust — 找出命令慢在哪 5%，在副本里尝试优化并用数据证明省了多少时间。（推荐于 2026-12-13）
- [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) ⭐ 7,037 · Rust — 程序化视频渲染框架，主打速度。（推荐于 2026-12-12）
- [zed-industries/gpui](https://github.com/zed-industries/gpui) ⭐ 6,412 · Rust — Rust 的 GPU 加速 UI 框架，结合即时与保留两种模式，Zed 编辑器同源。（推荐于 2026-12-11）
- [google/anneal](https://github.com/google/anneal) ⭐ 4,550 · Lean — 用 Lean 4 对 Rust 程序做形式化验证，Google 出品。（推荐于 2026-12-10）
- [openai/mcpfs](https://github.com/openai/mcpfs) ⭐ 3,906 · Rust — OpenAI 的 MCP 文件系统工具。（推荐于 2026-12-13）
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) ⭐ 686 · Python — 把 macOS 本机 Gemini.app 变成纯后台、零弹窗的 CLI 与 MCP 子代理。（推荐于 2026-12-14）

## 系统工具与自托管应用

- [Ray-lea/Argus](https://github.com/Ray-lea/Argus) ⭐ 18,118 · Rust — 现代化的 Windows 任务管理器，Rust 加 GPUI 构建。（推荐于 2026-12-14）
- [larpcity/larp](https://github.com/larpcity/larp) ⭐ 16,752 · HLSL — 兼容层：在 Windows 上原生运行 Xbox Series 游戏（需自备游戏文件）。（推荐于 2026-12-08）⚠️ 疑似刷星：创建约一周即 1.6 万星，增长异常快；不过复刻比与 issue 数正常，星标数谨慎参考。
- [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) ⭐ 13,777 · C++ — 轻量级跨平台远程桌面软件，支持 Web 客户端访问。（推荐于 2026-12-07）
- [tiann/iDroid](https://github.com/tiann/iDroid) ⭐ 11,557 · C++ — 主打「打开应用，你就在 iOS 里」的 iOS 应用运行方案。（2026-12-10 首次推荐，1,482 星；2026-12-13 星标涨至 10,090 再次推荐）⚠️ 疑似刷星：创建不到一周即破万星，增长异常快；不过复刻比与 issue 数正常，星标数谨慎参考。
- [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) ⭐ 8,600 · Rust — 干净室重写的开源 Rust Linux 内核驱动，替代 NVIDIA 闭源驱动。（推荐于 2026-12-13）
- [skuza-oss/vodka](https://github.com/skuza-oss/vodka) ⭐ 8,200 · HLSL — 高性能 Windows D3D12 Xbox Series 兼容层与桌面启动器。（推荐于 2026-12-12）
- [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) ⭐ 7,320 · C++ — 在 Windows 上以独立窗口运行 macOS 应用，带 Xcode 与 iOS 模拟器支持。（推荐于 2026-12-12）
- [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) ⭐ 4,711 · TypeScript — 可自托管的 WhatsApp CRM 模板：共享收件箱、联系人、销售管道和群发。（推荐于 2026-12-07）
- [flectar/mail](https://github.com/flectar/mail) ⭐ 4,342 · Rust — 从零打造的原生邮件客户端，主打速度和低内存占用。（推荐于 2026-12-08）
- [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) ⭐ 4,212 · Go — 开源自托管客服工单系统，单文件部署，Intercom/Zendesk 的轻量替代。（推荐于 2026-12-14）
- [anshpay/simbox](https://github.com/anshpay/simbox) ⭐ 3,132 · Python — 在 Linux 上近原生速度运行苹果生态模拟器（iOS/iPadOS/watchOS/tvOS），无需 Mac。（推荐于 2026-12-14）
- [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) ⭐ 2,128 · Rust — 快速的 Windows 命令运行器，兼作 MCP 服务器，单文件 exe。（推荐于 2026-12-11）

## 基础设施、安全与运维

- [morluto/rea](https://github.com/morluto/rea) ⭐ 498,443 · TypeScript — 逆向工程工具：从应用行为一路逆到原生二进制。（推荐于 2026-12-08）
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) ⭐ 87,046 · JavaScript — Cloudflare 的编程 Agent 安全审计技能，多阶段审计并输出可机读的已验证发现。（推荐于 2026-12-12）
- [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) ⭐ 53,416 · TypeScript — 面向 Web 应用和 API 的 AI 渗透测试工具，会实际执行利用来证明漏洞。（推荐于 2026-12-14）
- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) ⭐ 40,361 · Go — AI 自主渗透测试系统，可自托管、不绑模型，发现带证据。（推荐于 2026-12-08）
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) ⭐ 38,148 · Python — Claude Code 漏洞挖掘与红队技能包，含 85 个技能和大量已披露报告模式。（推荐于 2026-12-13）
- [Infisical/infisical](https://github.com/Infisical/infisical) ⭐ 34,018 · TypeScript — 开源的密钥、证书与访问管理平台。（推荐于 2026-12-06）
- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) ⭐ 11,924 · Python — 面向红队的自主攻击 Agent。（推荐于 2026-12-07）
- [weave-os/router](https://github.com/weave-os/router) ⭐ 6,449 · Go — 面向 Agent 系统的模型路由器，按请求把提示词分发到合适的模型。（推荐于 2026-12-12）
- [sai2fast/zword](https://github.com/sai2fast/zword) ⭐ 2,807 · Rust — 为 AI Agent 打造的逆向工程引擎，几秒反编译整个二进制。（推荐于 2026-12-11）

## 金融、量化与数据

- [koala73/worldmonitor](https://github.com/koala73/worldmonitor) ⭐ 94,177 · TypeScript — 开源实时全球情报仪表盘，覆盖地缘、冲突、航运咽喉、市场与国家风险，带 API 和 MCP 服务器。（推荐于 2026-12-11）
- [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) ⭐ 65,105 · Python — AI 对冲基金团队：多个 Agent 分工做投资分析。（推荐于 2026-12-09）
- [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) ⭐ 49,072 · Python — 金融市场语言的基础模型，用行情序列做预测。（推荐于 2026-12-14）
- [sngyai/Sequoia-X](https://github.com/sngyai/Sequoia-X) ⭐ 9,276 · Python — A 股自动选股系统，多种技术形态扫描，收盘后运行并推送飞书。（推荐于 2026-12-07）
- [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) ⭐ 3,780 · Python — 量化交易背后的数学：10 个层级、50 个公式、148 个带测试的 Python 函数。（推荐于 2026-12-12）

## 学习资源与精选清单

- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) ⭐ 140,153 — 知名品牌设计系统的 DESIGN.md 合集，放进项目就能让编程 Agent 生成同风格 UI。（推荐于 2026-12-06）
- [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) ⭐ 83,182 · Python — 从零学 AI 工程的系统教程：学、做、再分享。（推荐于 2026-12-09）
- [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook) ⭐ 12,714 · CSS — AI 副业赚钱方法大集合，教你用 AI 做副业项目。（推荐于 2026-12-11）
- [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) ⭐ 4,514 · Python — Claude 交易相关资源的精选清单。（推荐于 2026-12-10）
- [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) ⭐ 2,729 · Python — 免费 AI API 精选：89 个已验证服务商、458 个免费模型。（推荐于 2026-12-14）
- [anthropics/formal-math](https://github.com/anthropics/formal-math) ⭐ 2,477 · Lean — Anthropic 发布的 Lean 4 机器验证数学形式化证明集。（推荐于 2026-12-07）

## 其他新兴实验

- [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) ⭐ 9,210 · JavaScript — 追踪 GTA VI 在 PC 上运行进展的社区移植/模拟动态站（仓库已归档）。（推荐于 2026-12-13）
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) ⭐ 7,512 · Assembly — 裸机 UEFI Ring-0 的 AI 操作系统，纯汇编写成，在单张 RTX 3090 上跑大模型。（推荐于 2026-12-09）
- [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) ⭐ 1,219 · Rust — 趁你睡觉花掉剩余 AI token，把笔记里的想法做成项目。（推荐于 2026-12-14）

## 更新说明

- 每小时检查一次新项目并追加进来（每天日报推荐的新项目也会同步收录），仍按星标 > 500 的规则收录，并做同样的星标真实性核查。
- 星标数为整理时数据（2026-12-14），不实时更新；推荐日期为该项目首次出现在日报的日期。
- 早期推荐过的 wrong-nebula/forma、gamingwithhomie/larp 两个仓库已下线（查不到），未收录。
