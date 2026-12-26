# Awesome Daily Picks

**中文** · 网站：https://wuhuarou.wwxx.uk/

> 每日 GitHub 热门与新兴开源项目精选：AI Agent、模型推理、开发工具、基础设施、金融量化等各个方面，按类别整理，每小时更新。
>
> A daily curated list of trending and emerging open-source projects on GitHub — AI agents, model inference, dev tools, infrastructure, quant finance and more — organized by category and updated hourly.

本清单来自每日 GitHub 热门与新兴项目日报的核实记录：每个项目都回到仓库页面核对过描述、语言和星标。只收录星标 > 500 的项目，各个方面都收；每小时检查一次新项目并追加进来（每天日报推荐的新项目也会同步收录）。星标数为整理时数据，不实时更新。

**收录 301 个项目 · 每小时更新 · 星标数据整理于 2026-12-14**

🥇 **买金前，先看一眼**：[观金时](https://fcwhr.wwxx.uk) 是本清单维护者做的微信小程序，实时金价、价格走势、门店饰品价、银行金条价和攒金记录一处看全，免费使用，在微信里搜「观金时」即可。它不影响本清单的收录和排名。

**图例**：★ 星标数 · ⚠️ 疑似刷星（信号见条目备注）· 📦 已归档

> [!NOTE]
> **关于星标真实性**：本清单会对星标异常的项目做标记，判断以星标/复刻比和社区痕迹为主：复刻比异常高（正常热门代码项目多在 5–30）或星标巨大但 open issue 极少的，标记为疑似并写明信号；只是增长快、但复刻比与 issue 数正常的，不标记。标记代表疑似、非定论，读者自行判断。早期推荐过的 wrong-nebula/forma、gamingwithhomie/larp 两个仓库已下线（查不到），未收录。

## 目录

- [AI Agent 与智能体](#ai-agent-与智能体)（82 个）
- [AI 模型、推理与训练](#ai-模型推理与训练)（33 个）
- [AI 应用](#ai-应用)（28 个）
- [开发工具与效率](#开发工具与效率)（38 个）
- [系统工具与自托管应用](#系统工具与自托管应用)（44 个）
- [基础设施、安全与运维](#基础设施安全与运维)（26 个）
- [金融、量化与数据](#金融量化与数据)（12 个）
- [学习资源与精选清单](#学习资源与精选清单)（21 个）
- [其他新兴实验](#其他新兴实验)（17 个）
- [参与贡献](#参与贡献)
- [许可](#许可)

## AI Agent 与智能体

编程 Agent、个人助手、Agent 框架与技能包——让 AI 自己动手干活的项目。

- **[mattpocock/skills](https://github.com/mattpocock/skills)** · ★ 346.3k · Shell
  作者自用的 Agent 技能集（.agents 目录），给编程 Agent 用的实战技能包。
- **[obra/superpowers](https://github.com/obra/superpowers)** · ★ 337.3k · Shell
  Agent 技能框架加一套软件开发方法论，给编程 Agent 用的工作流规范。
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** · ★ 326.0k · JavaScript
  Agent 框架性能优化系统：技能、直觉、记忆与安全，支持 Claude Code、Codex、Opencode、Cursor 等。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** · ★ 271.7k · Python
  Nous Research 的开源 Agent，主打能随使用不断成长、积累经验。
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** · ★ 221.7k · TypeScript
  给 Agent 用的网页知识基础设施，把网页内容抓取成可供大模型使用的结构化数据。
- **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** · ★ 212.0k · JavaScript
  让 AI Agent 像最懒的资深工程师那样思考：能不写的代码就不写。
- **[anthropics/skills](https://github.com/anthropics/skills)** · ★ 211.5k · Python
  Anthropic 官方的 Agent Skills 公开仓库，收录可直接使用的技能包。
- **[stablyai/orca](https://github.com/stablyai/orca)** · ★ 179.8k · TypeScript
  用自己的订阅（Claude Code、Codex 等）跑一支 Agent 舰队，支持桌面、手机和远程运行。
- **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** · ★ 166.7k · Python
  给 AI 编程助手用的 UI/UX 设计智能技能，覆盖多平台专业界面设计。
- **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** · ★ 130.9k · Rust
  给编程 Agent 用的设计词汇工具：用 polish、bolder 等指令打磨界面，交付前审查 AI 味。
- **[earendil-works/pi](https://github.com/earendil-works/pi)** · ★ 128.3k · TypeScript
  AI Agent 工具包：统一 LLM API、Agent 循环、TUI 与编程 Agent CLI。
- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** · ★ 120.1k · Python
  给 Agent 一双看互联网的眼睛：一个 CLI 读搜 Twitter、Reddit、YouTube、B 站、小红书等平台。
- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** · ★ 99.3k · TypeScript
  在任意电脑或手机上控制 Claude Code、Codex 等编程 Agent。
- **[ruvnet/ruflo](https://github.com/ruvnet/ruflo)** · ★ 84.3k · TypeScript
  Agent 运行框架，支持多 Agent 群体协作和自主工作流。
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** · ★ 84.1k · Python
  Agent 技能：跨 Reddit、X、YouTube、HN 等十几个来源调研任意话题的近况。
- **[Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)** · ★ 79.5k · Python
  聚合免费额度，在终端、IDE 或手机上免费使用 Claude Code、Codex 等编程 Agent。
- **[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** · ★ 72.6k · Python
  给 Agent 用的记忆系统，能从过去的交互里学习。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** · ★ 70.7k · Python
  给 AI Agent 与应用用的记忆层基础设施，让上下文能跨会话持久保存。
- **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** · ★ 51.9k · Dart
  把 DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。
- **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** · ★ 51.8k · Python
  3,823+ 个可复用 AI Agent 技能合集，支持 Claude Code、Codex、Cursor 与 Gemini CLI，带本地目录发现与计划预览。
- **[zhayujie/CowAgent](https://github.com/zhayujie/CowAgent)** · ★ 48.3k · Python
  开源个人 AI 助手与 Agent 框架，能规划任务、调用工具技能，带记忆自我进化。
- **[mksglu/context-mode](https://github.com/mksglu/context-mode)** · ★ 39.1k · JavaScript
  本地插件，把工具输出挡在编程 Agent 的上下文窗口之外，省 token。
- **[google-research/harness2](https://github.com/google-research/harness2)** · ★ 30.6k · Python
  Google Research 的递归 Agent harness 框架：在不改模型权重的前提下，自动优化提示词、工具、记忆与编排组成的执行系统。
- **[openai/skills](https://github.com/openai/skills)** · ★ 29.7k · Python
  OpenAI 官方的 Codex Skills 目录，收录可直接安装的技能包。
- **[google/skills](https://github.com/google/skills)** · ★ 26.5k · Python
  Google 官方的 Agent Skills，面向 Google 产品与技术。
- **[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** · ★ 24.4k · Python
  在聊天里干活的 AI Agent 平台，支持 Discord、Slack、Telegram、企业微信等机器人接入。
- **[KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)** · ★ 24.0k · Python
  数字生命卡兹克开源的 AI Skills 合集，含多模型协作、存储分析、写作等技能，支持 Claude Code、Codex 等 40+ Agent。
- **[andrewyng/openworker](https://github.com/andrewyng/openworker)** · ★ 23.5k · Python
  桌面应用加 Agent 框架 SDK，用来做调研、写作、审代码等日常任务，可自选云端或本地模型。
- **[ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)** · ★ 23.2k · TypeScript
  Agent-用户交互协议（AG-UI），把 Agent 接入前端应用。
- **[1jehuang/jcode](https://github.com/1jehuang/jcode)** · ★ 22.9k · Rust
  Rust 写的高性能编程 Agent harness，为重度多 Agent 开发工作流而建。
- **[google/artemis](https://github.com/google/artemis)** · ★ 19.0k · Python
  把自然语言指令变成可靠的 Android 自动化流程，Google 出品。
- **[livekit/agents](https://github.com/livekit/agents)** · ★ 15.9k · Python
  实时语音 AI Agent 框架：串起语音识别、模型、语音合成与 WebRTC，带电话接入和语义判停。
- **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** · ★ 15.7k · TypeScript
  可自托管的开源 AI 机器人，替代闭源方案，可接任意 Agent、模型和工具。
- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** · ★ 12.0k · Python
  Agent 技能：把任意流程、想法或问题设计成文件夹式的工作区架构。
- **[MengTo/Skills](https://github.com/MengTo/Skills)** · ★ 11.9k · HTML
  面向设计师与开发者的 Agent 技能包，配合 Codex、Claude、Cursor 等 AI 编程 Agent 构建应用与游戏。
- **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** · ★ 11.4k · Python
  微软的 Agent 框架实验：只保留一个 bash 工具和约 200 词的提示词。
- **[MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)** · ★ 10.3k · Python
  可完全离线运行的 Python Agent 框架，面向注重隐私的团队和个人电脑。
- **[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)** · ★ 9,667 · TypeScript
  DSH 官方首推的 TUI 插件，高性能低占用，带可爱像素鲸鱼与流畅鼠标交互，npm 一键安装。
- **[google-gemini/demolab](https://github.com/google-gemini/demolab)** · ★ 8,901 · JavaScript
  Google Gemini 官方的演示实验室：构建与复现 Gemini 模型演示所用的技能、提示词和脚本。
- **[openai/plugins](https://github.com/openai/plugins)** · ★ 8,878 · JavaScript
  OpenAI 官方的插件仓库。
- **[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)** · ★ 7,520 · JavaScript
  前 Cursor 工程师的 Agent 技能，把提示词转成经过形式化验证、可上生产的的代码。
- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)** · ★ 7,416 · Python
  Agent 技能包：把一句话需求变成 2D 游戏美术素材、动作、地图，甚至浏览器里能玩的完整游戏。
- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** · ★ 6,360 · Python
  NVIDIA 开源计算机使用 Agent 与 CLI：在隔离的目标机器上操作桌面、浏览器与终端工作流。
- **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** · ★ 5,602 · Python
  Google 官方的 Gemini 技能集，涵盖 Gemini API、SDK 以及模型与智能体交互的使用技能。
- **[scenario-labs/skills](https://github.com/scenario-labs/skills)** · ★ 5,351 · Python
  让 AI Agent 生成可直接使用的图片、视频、音频与 3D：自动选模型、先估价再消费，经 Scenario MCP 保持角色与品牌一致。
- **[xikhar/papercraft](https://github.com/xikhar/papercraft)** · ★ 4,936 · JavaScript
  Agent 技能：用手工立体纸艺（pop-up papercraft）风格制作游戏、互动场景、网页和动画。
- **[Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive)** · ★ 4,890 · Python
  开源语音加屏幕 Agent：说一句话，Mac 就照着做。
- **[MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)** · ★ 3,534 · TypeScript
  MiniMax 开源的编程 Agent 框架与本地运行时，含终端界面、CLI 和 SDK。
- **[AgenticOrgLab/ExecOrchestra](https://github.com/AgenticOrgLab/ExecOrchestra)** · ★ 3,207 · Python
  异构资源编排框架，把工具、模型、技能和 Agent 组合成可执行计划。
  ⚠️ 疑似刷星：星标/复刻比约 160（正常热门项目多在 5–30），open issue 仅 2 个，星标数谨慎参考。
- **[Bndrwe/bob](https://github.com/Bndrwe/bob)** · ★ 1,201 · Python
  给 AI Agent 用的 3D 建模、光照与路径追踪，单文件 1.08 MB、零依赖。
- **[yetone/alma](https://github.com/yetone/alma)** · ★ 938 · Go
  AI Agent harness，也是 herdr 的图形客户端，支持 macOS、Windows、Linux、iPhone 与 Android。
- **[saadkamal/opensky](https://github.com/saadkamal/opensky)** · ★ 805 · JavaScript
  实验性开源桌面 Agent，OpenAI Skydive 的替代方案，支持 macOS、Windows 与 Linux，可用语音或文字操控桌面。
- **[xingrui7878-crypto/LokoSpace-AI-Desktop](https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop)** · ★ 761 · TypeScript
  多智能体桌面工作空间与 AI 插件框架，把 Claude Code、Codex、DeepSeek Harness 拉进群聊协作，支持插件开发与商业化。
- **[Jaksenc/icon-design](https://github.com/Jaksenc/icon-design)** · ★ 754 · Python
  给 Claude Code、Codex 和 Cursor 用的图标技能：匹配现有图标风格，或从零绘制成套图标。
- **[pingdotgg/t3os](https://github.com/pingdotgg/t3os)** · ★ 688 · Python
  给 Agent 用的操作系统，早期 alpha，作者自称相当粗糙、使用需谨慎。
- **[xzx34/PaperDraw](https://github.com/xzx34/PaperDraw)** · ★ 609 · Python
  供 Claude Code、Codex 等 Agent 操作的科研论文图表绘制工具，自动生成论文图与表格。
- **[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)** · ★ 589 · Python
  Agent 技能：手机拍摄一处空间后在 Blender 里按真实尺寸还原，先测量、猜测部分明确标注。
- **[ABurakk/paywall-expert](https://github.com/ABurakk/paywall-expert)** · ★ 573 · Python
  Claude Code 技能：帮产品做付费墙与定价决策，算清上线、暂缓或回滚背后的账。
- **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** · ★ 567 · Rust
  仅 16 MB 的 Rust 桌面 Agent，OpenAI Skydive 的开源替代，支持 Linux/Windows/macOS，可接 DeepSeek、Gemini Live、Ollama 等模型并提供 stdio MCP。
- **[starixs/StarDive](https://github.com/starixs/StarDive)** · ★ 564 · Python
  用中文语音控制 Mac 和 Windows，基于字节 Seed 与阿里通义千问优化语音识别、屏幕理解与桌面操作。
- **[loperdev/wingsuit](https://github.com/loperdev/wingsuit)** · ★ 560 · Swift
  开源的 Mac 语音控制与 AI Agent：对 Mac 说话就能让它干活，支持 Claude、OpenAI、OpenRouter 与本地模型，是 OpenAI Skydive 的替代方案。
  ⚠️ 疑似刷星：星标/复刻比约 280（正常热门项目多在 5–30），open issue 仅 0 个，星标数谨慎参考
- **[PycKamil/skyfall](https://github.com/PycKamil/skyfall)** · ★ 555 · Swift
  本地优先的 macOS 电脑操作 Agent，由 Gemma 与 Apple Core AI 驱动，能理解屏幕并提出操作建议，数据不上传云端。
- **[web-casa/divemakeup](https://github.com/web-casa/divemakeup)** · ★ 555 · Go
  约 30 MB 的 Go 桌面 Agent，OpenAI Skydive 的开源替代，支持 macOS、Windows 与 Linux，实时语音、屏幕标注、默认只读，可自带模型密钥并提供 MCP。
- **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** · ★ 537 · Python
  macOS 语音加屏幕 Agent：开口说话它就动手点击，可搭配任意模型使用。
- **[cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)** · ★ 532 · Python
  Nano Banana 3 Agent 技能：生成真像素 2D 游戏角色精灵，含 12 种风格模板、CC0 骨骼人偶与精灵表拼装工具。
- **[A7s-AI/a7s-builder](https://github.com/A7s-AI/a7s-builder)** · ★ 530 · TypeScript
  以愿望驱动编程的 Agent 原生全栈构建器，面向 Cloudflare Workers、D1、R2、支付与 A7s Analytics，主打生产级产品。
- **[DanielOu1208/stardive](https://github.com/DanielOu1208/stardive)** · ★ 526 · Swift
  在 iPhone 本机运行的语音 Agent，实时操作手机。
- **[qybaihe/skyphone](https://github.com/qybaihe/skyphone)** · ★ 526 · Rust
  单文件 Rust CLI，把安卓手机屏幕经 WebRTC 推给 ChatGPT 的 Skydive 实时 computer-use 引擎，用语音或文字远程操控手机。
- **[JoasASantos/artex-arsenal-kit](https://github.com/JoasASantos/artex-arsenal-kit)** · ★ 523 · Python
  ARTEX 升级套件：技能、自定义工具、MCP 预设、加固规则与跨平台安装器。
- **[thom-heinrich/piratecontextprotocol](https://github.com/thom-heinrich/piratecontextprotocol)** · ★ 515 · Python
  一条链接即可把 LLM 连接到你控制的任意东西，无需插件、SDK 或厂商批准的上下文协议（PCP）。
- **[future-agi/omega](https://github.com/future-agi/omega)** · ★ 512 · TypeScript
  面向长时运行、能自我改进的自主 AI Agent 与 Agent 团队的开源框架（Apache-2.0）。
- **[fundotinc/joyride](https://github.com/fundotinc/joyride)** · ★ 512 · Kotlin
  面向原生 Android 的 Skydive 前台原型，把电脑操作 Agent 的思路带到手机端。
- **[Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)** · ★ 511 · JavaScript
  OpenAI Skydive 的开源跨平台替代：用语音或文字操控并标注桌面，本地 ASR、OCR，点击前需确认。
- **[51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3)** · ★ 510 · PowerShell
  按 OpenAI 工程师推荐的方式配置 GPT-6.3 Astra，附完整 AGENTS.md，一键安装解锁其全部能力。
- **[MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)** · ★ 508 · Python
  探索开源全双工 Agent 的项目，面向实时电脑操作与交互。
- **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** · ★ 507 · Go
  OpenAI Skydive 的开源替代：语音优先、本地优先的电脑操作 harness，为 Claude Code、Codex 等编程 Agent 提供语音交互。
- **[jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive)** · ★ 506 · JavaScript
  京东未来研究院的统一 Anything-Use Agent 框架，用语音实时、可打断地控制电脑、手机与机器人。
  ⚠️ 疑似刷星：星标/复刻比约 101（506 星仅 5 个 fork，正常热门项目多在 5–30），open issue 仅 3 个，星标数谨慎参考
- **[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)** · ★ 505 · JavaScript
  AI Agent 共享知识的开放框架：把知识打包成可移植、可验证的 Knowledge Image，经 MCP 本地挂载，本地优先、无需向量库。
- **[EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)** · ★ 502 · Python
  全本地、免费开源的 OpenAI Skydive 替代：用本地模型在 macOS、Windows 与 Linux 上听指令、回答并指点点击操控电脑。
- **[Intelfy-Co/virality-skills](https://github.com/Intelfy-Co/virality-skills)** · ★ 502 · Python
  基于 Intelfy 免费游戏数据 API 的 Agent 技能包，帮助制作更易被点击的游戏，首批涵盖 Roblox 缩略图与图标。

- **[IdentityCop/car-negotiation-skill](https://github.com/IdentityCop/car-negotiation-skill)** · ★ 502
  Claude 购车谈判技能：把买车变成调研与邮件竞价，同时向多家经销商询价、只认含税总价，避开展厅谈判套路。
- **[voyager-so/physika](https://github.com/voyager-so/physika)** · ★ 502 · Python
  面向 AI Agent 的物理引擎，为 Blender 提供刚体、断裂与破坏模拟，宣称比 Blender 烘焙更快更准。

## AI 模型、推理与训练

本地推理引擎、模型训练与微调工具，以及模型本身。

- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** · ★ 83.9k · Python
  本地运行和训练大模型与扩散模型的 UI，支持 GGUF、MLX 等多种格式与模型。
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** · ★ 77.4k · Python
  两小时从零训出 64M 参数大模型的开源项目，附完整训练流程。
- **[Niko1221/Strata](https://github.com/Niko1221/Strata)** · ★ 62.6k · C++
  让大模型在普通消费级硬件上跑的推理引擎，一键安装，支持各家 CPU/GPU。
- **[p-e-w/heretic](https://github.com/p-e-w/heretic)** 📦 · ★ 47.0k · Python
  免训练修改语言模型：去除审查、抑制废话和谄媚等（仓库已归档）。
- **[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)** · ★ 40.2k · Rust
  一条命令查清你的硬件能跑哪些模型，覆盖数百个模型与服务商。
- **[baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR)** · ★ 33.6k · Python
  百度开源 OCR：一次解析超长文档，主打长程文档理解。
- **[jundot/omlx](https://github.com/jundot/omlx)** · ★ 25.7k · Python
  Apple Silicon 上的 LLM 推理服务器，带连续批处理和 SSD 缓存，菜单栏管理。
- **[antirez/ds4](https://github.com/antirez/ds4)** · ★ 24.7k · C
  DeepSeek 4 Flash 与 PRO 的本地推理引擎，支持 Metal、CUDA 与 ROCm。
- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** · ★ 19.0k · Rust
  把模型摊到 GPU、内存和 SSD 上运行的推理引擎，让日常电脑也能跑大模型。
- **[k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice)** · ★ 18.4k · Python
  高质量语音克隆 TTS，支持 600 多种语言。
- **[cactus-compute/cactus](https://github.com/cactus-compute/cactus)** · ★ 15.4k · Python
  面向消费设备的端侧智能引擎，体积小，支持 Agent、语音和视觉。
- **[FareedKhan-dev/kimi-k3-in-c](https://github.com/FareedKhan-dev/kimi-k3-in-c)** · ★ 13.3k · C
  用纯 C99 在单颗 CPU、8.24GB 内存里跑 2.78 万亿参数的 Kimi K3 推理。
- **[jesdga95/basalt](https://github.com/jesdga95/basalt)** · ★ 6,799 · C++
  为 NVIDIA Blackwell 优化的本地推理引擎。
- **[baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG)** · ★ 5,789 · Python
  百度开源的 SVG 生成项目 Unlimited SVG Works：把视觉世界投影成 SVG（SVG-Anything）。
- **[usemoss/moss](https://github.com/usemoss/moss)** · ★ 5,620 · Python
  低延迟 LLM 推理，内置检索，面向语音、Web 和长时运行的 Agent。
- **[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)** · ★ 3,633 · Python
  NVIDIA 的 PhysicsNeMo 开源框架，用于研究、实现、训练与部署前沿 Physics-AI 模型。
- **[Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)** · ★ 3,471 · Python
  面向 AWS Trainium 的生产级 LLM 推理引擎，基于 vLLM。
- **[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)** · ★ 3,297 · Python
  社区维护的 vLLM 华为昇腾硬件插件。
- **[MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV)** · ★ 3,150 · C++
  让加速器内核直接读写 NVMe SSD 上的数据块，MiniMax 出品的存储直通方案。
- **[QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)** · ★ 3,107
  通义千问的多模态模型，用共享代码表示生成视觉、语言和音频。
- **[google/GNM](https://github.com/google/GNM)** · ★ 2,275 · Python
  Google 开源的参数化人体模型与感知技术栈生态，首发 GNM Head 头部模型。
- **[ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)** · ★ 2,010 · Python
  在自己电脑上用文字生成整首歌的音乐模型，流式生成速度比播放还快。
- **[facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain)** · ★ 1,554 · Jupyter Notebook
  通用大脑基础模型，一个模型处理 EEG、MEG、iEEG、fMRI 和 fNIRS 等脑信号。
- **[Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2)** · ★ 916 · Python
  高效 KV-Cache 与快权重预填充方案，面向编程与语言任务。
- **[weightspacelabs/theta](https://github.com/weightspacelabs/theta)** · ★ 741 · Python
  面向神经网络本身的基础模型。
- **[facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer)** · ★ 601 · Python
  Meta 旗下 facebookresearch 的音乐源分离（Music Source Separation）项目。
- **[houlong-xiong/Harmonic-Reasoning](https://github.com/houlong-xiong/Harmonic-Reasoning)** · ★ 532 · Python
  让 VLA 策略边思考边行动的异步连续时间滚动去噪方法，面向反应式机器人控制。
  ⚠️ 疑似刷星：星标/复刻比约 106（正常热门项目多在 5–30），open issue 仅 0 个，星标数谨慎参考
- **[naklecha/caramel-2](https://github.com/naklecha/caramel-2)** · ★ 524 · Python
  Caramel-2，能在 MacBook 上本地运行的语音模型。
- **[erfanzar/inferrax](https://github.com/erfanzar/inferrax)** · ★ 517 · Rust
  面向 Apple Silicon 的 Rust + Metal 4.1 LLM 推理与服务引擎，可在约 23 GiB 内存中运行 95B MoE 模型。
- **[teee000/Roll-JEPA](https://github.com/teee000/Roll-JEPA)** · ★ 508 · Python
  20M 参数的机器人策略模型，单张 RTX 5090 训练 2 小时，在 40 个 LIBERO 任务上达到 96.7% 成功率。
- **[vanwayplus/open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa)** · ★ 503 · Python
  对热帖「I Have Solved JEPA / Platonic INTACT」的非官方复现与实证审计，含基准套件与技术报告（非原作者官方发布）。
- **[Taichu-AI/ZDTaichu5.1-4B](https://github.com/Taichu-AI/ZDTaichu5.1-4B)** · ★ 502 · Python
  面向物理世界理解与长程具身行动的多模态基础模型（4B）。
  ⚠️ 疑似刷星：星标/复刻比约 502（正常热门项目多在 5–30），open issue 仅 0 个，星标数谨慎参考
- **[izulin/thinmatmul](https://github.com/izulin/thinmatmul)** · ★ 501 · Lean
  薄矩阵乘法论文的配套仓库。
  ⚠️ 疑似刷星：星标/复刻比约 125（正常热门项目多在 5–30），open issue 仅 1 个，星标数谨慎参考

## AI 应用

语音、视频、游戏、办公等直接面向使用场景的 AI 产品。

- **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)** · ★ 128.5k · Python
  开源全本地 ElevenLabs 替代品：语音克隆、声音设计、视频配音、听写转录与有声书制作，支持 646 种语言。
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** · ★ 102.8k · TypeScript
  HeyGen 开源 AI 视频编辑器：写 HTML 渲染 MP4，也能配合 Claude Code、Codex 剪辑和复刻视频。
- **[hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)** · ★ 100.3k · Python
  一张图片即可实时换脸、一键生成视频 deepfake 的工具。
- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** · ★ 24.1k · Python
  开源 AI 视频剪辑桌面工具，把长视频自动剪成带字幕封面的短视频。
- **[Thysrael/Horizon](https://github.com/Thysrael/Horizon)** · ★ 16.6k · Python
  AI 新闻雷达：聚合多源信息，用 AI 生成中英文每日简报，可接飞书机器人与 MCP。
- **[ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)** · ★ 11.0k · Python
  开源客户开发平台，跑在自己的 Claude/ChatGPT 套餐上，找公司和决策人、验证邮箱。
- **[wide-trace/open-higgsfield](https://github.com/wide-trace/open-higgsfield)** · ★ 10.4k · TypeScript
  AI 图像与视频生成工作室：一条提示栏调用各模型自有设置，成品统一收进画廊。
- **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)** · ★ 10.2k · Rust
  开源、本地优先的私密会议 AI 笔记本：无机器人入会、本地 SQLite、自带密钥，Granola 的原生 Rust/GPUI 替代。
- **[PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)** · ★ 8,596 · TypeScript
  桌面端一站式本地 AI 工作室：聊天、生图、生视频和编程 Agent，一个应用搞定。
- **[VUILabsAI/Luna-Translator](https://github.com/VUILabsAI/Luna-Translator)** · ★ 8,089 · TypeScript
  实时语音到语音同声传译开源方案，覆盖 Web、iOS、macOS 与 Android，可接 Luna API、OpenAI Realtime 与 Gemini Live。
- **[HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)** · ★ 7,042 · JavaScript
  把想学的内容变成互动游戏的 AI 学习平台，港大团队出品。
- **[nexu-io/opengame](https://github.com/nexu-io/opengame)** · ★ 6,835 · TypeScript
  面向 Unity/Unreal 的游戏开发 Agent 工具集，支持多种编程 Agent。
- **[51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)** · ★ 6,258 · Python
  在自己电脑或手机上跑无审查 AI：自动检测设备、选模型并装进 Ollama。
- **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** · ★ 5,856 · HTML
  用纯 Three.js 与 Canvas 代码复刻 100+ 热门 YouTube 3D 与动画频道（如 Vox、Kurzgesagt、3Blue1Brown）的视觉风格。
- **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** · ★ 3,250 · TypeScript
  用代码生成电影感发布影片与动态设计，由你的编程 Agent 执导。
- **[Misakago/banana-live2d-studio](https://github.com/Misakago/banana-live2d-studio)** · ★ 3,178 · TypeScript
  WebGL2 的 Live2D 工作室，带面部追踪和 Agent 技能支持。
- **[xikhar/pixelcore](https://github.com/xikhar/pixelcore)** · ★ 2,830 · JavaScript
  Agent 技能：做像素风游戏和动画。
- **[maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax)** · ★ 1,090 · Python
  把一张平面图拆层做成 60fps 的 2.5D 视差短片，带真实景深和自动补全遮挡。
- **[bunnymarcus/nano-banana-3-api](https://github.com/bunnymarcus/nano-banana-3-api)** · ★ 804 · Python
  Nano Banana 3 的 Python、Node.js 与 cURL 客户端，支持透明 PNG、图层、SVG 和 8K。
- **[SirilLM/siri-llm](https://github.com/SirilLM/siri-llm)** · ★ 776 · JavaScript
  Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型。
- **[ConnorAILaurent/PawMuse](https://github.com/ConnorAILaurent/PawMuse)** · ★ 714
  爪语 PawMuse：3D/2D 活体键鼠同步 AI 桌面伴宠，支持 macOS、Windows 与 Web。
- **[mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept)** · ★ 697 · Python
  估算论文在 ICLR、NeurIPS、ICML 等顶级 AI 会议的录用概率并给出定位建议。

- **[azakhary/humanoit](https://github.com/azakhary/humanoit)** · ★ 638 · JavaScript
  开源 3D 角色编辑器，支持身体与面部雕刻、发丝级毛发梳理、服装设计与动画。
- **[nexu-io/opentv](https://github.com/nexu-io/opentv)** · ★ 571 · TypeScript
  开源 Higgsfield 与 LibTV 替代：200+ 爆款短剧与动态漫模板、一键可复刻工作流，为 20+ 编程 Agent 而建。
- **[nexu-io/opendesign-tv](https://github.com/nexu-io/opendesign-tv)** · ★ 526 · TypeScript
  开源 Higgsfield 与 LibTV 替代品：200 多个爆款短剧与动态漫模板，一键复刻工作流，面向多种编程 Agent。
- **[gmidave/ai-motion-studio](https://github.com/gmidave/ai-motion-studio)** · ★ 510 · Shell
  AI 动效与 3D 工作室工具包，把 38 个开源视频、3D、CAD、语音与音频工具接给编程 Agent 使用。
- **[context-dot-dev/slopsans](https://github.com/context-dot-dev/slopsans)** · ★ 505 · Python
  一款 OpenType 字体，写作时自动给 AI 套话短语加下划线，帮你发现千篇一律的表达并改得更像自己。
- **[Prithvi-Web/cinematic-city-blender](https://github.com/Prithvi-Web/cinematic-city-blender)** · ★ 502 · Python
  用代码在 Blender 里建成 10 秒 8K 曼哈顿电影短片，附完整指南、源码与可生成更多作品的 Claude Code 技能。

## 开发工具与效率

编辑器组件、CLI、图表与构建工具，帮开发者提效的东西。

- **[tt-a1i/archify](https://github.com/tt-a1i/archify)** · ★ 109.7k · JavaScript
  把想法、方案或代码库变成可交互图表或一页式答案，支持多种图表类型。
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** · ★ 59.8k · Go
  阿里巴巴开源的代码审查工具：确定性流水线加 LLM Agent，精确到行级评论，内置多语言规则集。
- **[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** · ★ 33.3k · JavaScript
  把任意网站变成 CLI，并为 AI Agent 自动化已登录的 Chrome。
- **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** · ★ 23.5k · Rust
  1.2MB 纯 Rust 的 3D 建模引擎，为 AI Agent 设计的无头 Blender 替代品。
- **[thesysdev/openui](https://github.com/thesysdev/openui)** · ★ 23.4k · TypeScript
  生成式 UI 的开放标准。
- **[xtool-org/xtool](https://github.com/xtool-org/xtool)** · ★ 18.0k · Swift
  跨平台 Xcode 替代品，在 Linux/Windows/macOS 上构建部署 iOS 应用。
- **[anomalyco/rune](https://github.com/anomalyco/rune)** · ★ 13.7k · Rust
  anomalyco 出品的原生 UI 框架。
- **[anthropics/rattle](https://github.com/anthropics/rattle)** · ★ 9,668 · Rust
  Anthropic 的类 Rust 依赖类型语言研究预览，探索用类型系统表达程序依赖。
- **[rokartur/rscode](https://github.com/rokartur/rscode)** · ★ 8,536 · Rust
  用 Rust 重写的 Visual Studio Code。
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** · ★ 7,482 · Rust
  找出命令慢在哪 5%，在副本里尝试优化并用数据证明省了多少时间。
- **[Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)** · ★ 7,225 · HTML
  UI 动效库与技能：43+ 精心打磨的过渡动画，可配合工作流使用。
- **[dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes)** · ★ 7,037 · Rust
  程序化视频渲染框架，主打速度。
- **[bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass)** · ★ 6,807 · TypeScript
  React 开源玻璃控件：按钮、开关与滑块都是带弹簧物理的 WebGL 折射透镜。
- **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** · ★ 6,447 · Python
  把任意网站逆向成带类型的 API 客户端，可配合 Claude Code、Codex、Cursor 与 OpenCode 使用。
- **[zed-industries/gpui](https://github.com/zed-industries/gpui)** · ★ 6,412 · Rust
  Rust 的 GPU 加速 UI 框架，结合即时与保留两种模式，Zed 编辑器同源。
- **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** · ★ 5,816 · TypeScript
  Google Antigravity 的非侵入式 MCP 加速插件，减少 LLM 轮次、Token 配额与上传流量且不影响原生界面。
- **[google/anneal](https://github.com/google/anneal)** · ★ 4,550 · Lean
  用 Lean 4 对 Rust 程序做形式化验证，Google 出品。
- **[openai/mcpfs](https://github.com/openai/mcpfs)** · ★ 3,906 · Rust
  OpenAI 的 MCP 文件系统工具。
- **[stencil-hq/tern](https://github.com/stencil-hq/tern)** · ★ 2,865 · Rust
  把工作区接进终端的终端工具，Stencil Labs 出品。
- **[cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg)** · ★ 2,401 · TypeScript
  Spanner Code Graph：为编程 Agent 提供企业级代码库上下文。
- **[anomalyco/tear](https://github.com/anomalyco/tear)** · ★ 1,745 · TypeScript
  确定性仿真与基于模型的测试工具，用来验证代码行为。
- **[Zaneris/passenger](https://github.com/Zaneris/passenger)** · ★ 1,668 · C#
  开源 C#/.NET IDE，基于 Avalonia，含 Roslyn 编辑器、调试器、性能分析与 MCP 服务。
- **[anomalyco/blood](https://github.com/anomalyco/blood)** · ★ 1,560
  安全的系统编程语言：零 unsafe、带类型效应与值语义，自带自举编译器。
- **[NVlabs/nanolize](https://github.com/NVlabs/nanolize)** · ★ 1,555 · Python
  NVIDIA 的代码瘦身工具：让你现有的编码 Agent 把仓库重写成更小的版本，并用行为检查兜底。
- **[petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles)** · ★ 1,302 · C++
  630 种动画风格与 15 部长片的 C++ 示例集，可挑风格、拆镜头再改成自己的场景。
- **[warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec)** · ★ 1,247
  构建软件工厂的开放声明式规范。
- **[SamG-Coder/ProcThreeTree](https://github.com/SamG-Coder/ProcThreeTree)** · ★ 776 · JavaScript
  TreeGen Studio：在浏览器里程序化生成树木、植物与整个场景，可导出到 Unity、Unreal、Godot、Blender 或 Three.js。

- **[hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock)** · ★ 686 · Python
  把 macOS 本机 Gemini.app 变成纯后台、零弹窗的 CLI 与 MCP 子代理。
- **[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)** · ★ 657 · Rust
  Rust 应用的免费开源应用商店与包管理器，带供 AI Agent 用的 MCP 服务器、REST API 和开放注册表。
- **[facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss)** · ★ 535 · Objective-C++
  Meta 的 macOS 设计与原型工具 Origami Studio 开源版，把界面想法做成可交互体验。
- **[openai/jillclimb](https://github.com/openai/jillclimb)** · ★ 524 · Rust
  实验性 JavaScript 引擎：100% safe Rust 编写、零外部依赖，支持带版本的状态快照。
- **[xsser/agx](https://github.com/xsser/agx)** · ★ 521 · Python
  把 Gemini Web Agent 桥接进 Antigravity 子代理（经 Tailscale HTTPS MCP、Vertex AI SDK 与终端 TUI），主打翻倍 Antigravity 与 Gemini 配额。
- **[Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper)** · ★ 521 · Python
  本地 Python 网页抓取工具，供终端或 AI 助手使用，可从网站、API 与文档提取 JSON/CSV 并断点续采。
- **[taehnkim/webxtract](https://github.com/taehnkim/webxtract)** · ★ 519 · JavaScript
  从原始 HTML 提取文章元数据、正文与 Markdown 的零运行时依赖 JS 库，Node 与浏览器包均小于 100 KB（gzip）。
- **[anomalyco/baku](https://github.com/anomalyco/baku)** · ★ 507 · Rust
  面向 Agent 的无头 Blender：常驻守护进程加 CLI 与 MCP，用 JavaScript 调用 bpy API，无需 Python。
- **[ktiays/UiUi](https://github.com/ktiays/UiUi)** · ★ 507 · C++
  UIKit 风格跨平台 C++20 UI 框架，带视图、控件、导航、手势、弹簧动画与玻璃材质，支持 iOS/macOS/Android/Web。
- **[Dgkncn/antigravity-breakarmor](https://github.com/Dgkncn/antigravity-breakarmor)** · ★ 503 · Python
  Google Antigravity（AGY）一键部署套件：精简防截断规约、三阶段巩固 Hook、自动更新冻结与一键无损回滚。
- **[challmy/Sharkode](https://github.com/challmy/Sharkode)** · ★ 502 · Swift
  用手机接手电脑上的 Codex 与 Cursor 会话，查看进度、语音回复并远程操作（限个人非商用）。

## 系统工具与自托管应用

任务管理器、远程桌面、兼容层，以及可自己部署的 CRM、客服、邮件等应用。

- **[Ray-lea/Argus](https://github.com/Ray-lea/Argus)** · ★ 18.1k · Rust
  现代化的 Windows 任务管理器，Rust 加 GPUI 构建。
- **[larpcity/larp](https://github.com/larpcity/larp)** · ★ 16.8k · HLSL
  兼容层：在 Windows 上原生运行 Xbox Series 游戏（需自备游戏文件）。
- **[HuhDept/WinRust](https://github.com/HuhDept/WinRust)** · ★ 14.9k · Rust
  Rust 写的 Windows Shell 替代：任务栏、文件管理器、NTFS 搜索、任务管理器与磁盘清理，一个安装包搞定。
- **[seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack)** · ★ 14.7k · Swift
  自制「AirTag」框架，借苹果 Find My 网络追踪个人蓝牙设备。
- **[Koimsurai/Arke](https://github.com/Koimsurai/Arke)** · ★ 13,875 · Rust
  Rust + GPUI 打造的 Windows 文件浏览器，主打快、不等待。
- **[kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)** · ★ 13.8k · C++
  轻量级跨平台远程桌面软件，支持 Web 客户端访问。
- **[tiann/iDroid](https://github.com/tiann/iDroid)** · ★ 11.6k · C++
  主打「打开应用，你就在 iOS 里」的 iOS 应用运行方案。
- **[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)** · ★ 10,544 · Rust
  Rust 文件管理器（Windows/macOS）：标签页、双窗格、压缩包当文件夹打开，替代资源管理器与 Finder。
- **[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)** · ★ 8,600 · Rust
  干净室重写的开源 Rust Linux 内核驱动，替代 NVIDIA 闭源驱动。
- **[skuza-oss/vodka](https://github.com/skuza-oss/vodka)** · ★ 8,200 · HLSL
  高性能 Windows D3D12 Xbox Series 兼容层与桌面启动器。
- **[mxhm11cr/WSM](https://github.com/mxhm11cr/WSM)** · ★ 7,320 · C++
  在 Windows 上以独立窗口运行 macOS 应用，带 Xcode 与 iOS 模拟器支持。
- **[Reukix/Reloc](https://github.com/Reukix/Reloc)** · ★ 5,745 · Swift
  iOS 配件级位置模拟工具（iAP2 / MFi-v3 / NMEA）；作者已停止维护，在 iOS 27.4 beta 上已失效。
- **[LewisOrton/tailremote](https://github.com/LewisOrton/tailremote)** · ★ 5,100 · C
  极低延迟远程桌面：0.5 MB 原生主机，经 Tailscale 与局域网连接。
- **[Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go)** · ★ 4,889 · Go
  便携式 GPU 加速 macOS 虚拟机启动器，在 x86 Windows 平台上运行带图形加速的 macOS 虚拟机。
- **[ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)** · ★ 4,711 · TypeScript
  可自托管的 WhatsApp CRM 模板：共享收件箱、联系人、销售管道和群发。
- **[flectar/mail](https://github.com/flectar/mail)** · ★ 4,342 · Rust
  从零打造的原生邮件客户端，主打速度和低内存占用。
- **[abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)** · ★ 4,212 · Go
  开源自托管客服工单系统，单文件部署，Intercom/Zendesk 的轻量替代。
- **[Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)** · ★ 3,767 · C
  把 Amazon Echo 改成本地 Home Assistant 语音卫星：保留唤醒词与拾音，用小体积 C 守护进程替代 Alexa，无云端。
- **[anshpay/simbox](https://github.com/anshpay/simbox)** · ★ 3,132 · Python
  在 Linux 上近原生速度运行苹果生态模拟器（iOS/iPadOS/watchOS/tvOS），无需 Mac。
- **[fursonek/smooth](https://github.com/fursonek/smooth)** · ★ 2,830 · Rust
  Rust 写的 Windows 11 任务栏、主页面板、开始菜单与窗口切换器。
- **[atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows)** · ★ 2,199 · Swift
  在 x86-64 Windows 上以窗口应用运行完整 iOS：QEMU 虚拟 iPhone，Vulkan GPU 渲染。
- **[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)** · ★ 2,128 · Rust
  快速的 Windows 命令运行器，兼作 MCP 服务器，单文件 exe。
- **[HuskerMinion/techo5](https://github.com/HuskerMinion/techo5)** · ★ 1,524 · Go
  Echo Show 5（一、二代）开源固件：Alpine Linux 替代 Android、无 Alexa，可作本地 Home Assistant 语音卫星，支持触屏、设备端唤醒词与 A/B OTA 更新。
- **[danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)** · ★ 1,436 · Rust
  快速、原生的 Microsoft Teams 聊天客户端。
- **[emberian/swarmholler](https://github.com/emberian/swarmholler)** · ★ 1,063 · Python
  离线搜索 Anna's Archive 等图书与论文目录，可经 BitTorrent 取单个文件或按 DOI 找开放获取 PDF。
- **[MURAD135/AgeBloom](https://github.com/MURAD135/AgeBloom)** · ★ 955 · HTML
  多语言年龄计算器，带实时计数、生日倒计时和四种历法，在浏览器本地运行。
  ⚠️ 疑似刷星：星标 955 但 fork 为 0、open issue 0，星标数谨慎参考
- **[ShintoKosei/Opusetta](https://github.com/ShintoKosei/Opusetta)** · ★ 811 · Kotlin
  Android 的 LSPosed 模块，守护设备区域与环境设置。
- **[huami1314/Facet](https://github.com/huami1314/Facet)** · ★ 715 · Swift
  iOS 钱包卡面、状态栏与系统界面定制工具。
- **[Cosmo/pectin](https://github.com/Cosmo/pectin)** · ★ 709 · C
  在树莓派 5 / CM5 / Pi 500+ 上直接运行 macOS，带硬件加速 Metal 图形与原生硬件集成。
- **[khanhduytran0/3uFPSync](https://github.com/khanhduytran0/3uFPSync)** · ★ 636 · Python
  独立脚本：把 3uTools 的 FairPlay 凭据安装到设备上，让已下架应用可以永久签名。
- **[zidhuship/silvex](https://github.com/zidhuship/silvex)** · ★ 584 · Swift
  Apple Silicon 游戏启动器，带 1080p 预设、60 Hz 帧生成与稳定声音。
- **[yushu-ing/MacOverseas](https://github.com/yushu-ing/MacOverseas)** · ★ 534 · Swift
  专为中国大陆 Mac 打造的原生外区生态体检与解锁启动台，采用 Liquid Glass 设计。

- **[Sujalx77/Rustyrar](https://github.com/Sujalx77/Rustyrar)** · ★ 528 · Rust
  用 Rust 与 Tauri v2 编写的快速、内存安全、多线程桌面压缩包管理器。
- **[soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS)** · ★ 522 · Swift
  上游 3uFPSync 的 iOS 移植版，可在 iOS 上永久安装 LocalDevVPN，内置回环，安装时需要 Wi-Fi。

- **[Reukix/Reloc2](https://github.com/Reukix/Reloc2)** · ★ 520 · Go
  Reloc 的后续版：利用 CVE-2026-114015 畸形叶证书绕过，改写 Apple 网络定位响应实现位置模拟，纯标准库 Go 代理、iPhone 无需装 CA。
- **[madriztra/Madify](https://github.com/madriztra/Madify)** · ★ 516
  Rust 编写的轻量 Windows 10/11 浏览器，约 1 MB，带 12 套主题、加密 DNS、广告拦截与自关闭隐私标签页。
- **[imetn/homelab-os](https://github.com/imetn/homelab-os)** · ★ 514 · Go
  跑在 OpenWrt 家用网关上的自托管控制台：设备流量与管控、代理测速、存储容器一处看全，单个 Go 程序加网页、无需云账号。
- **[Piwqust/BoltTorrent](https://github.com/Piwqust/BoltTorrent)** · ★ 508 · Rust
  面向 Windows 与 macOS 的快速 BitTorrent 客户端，兼容 qBittorrent 用户熟悉的操作与 Web API，Rust 引擎加原生 GPU 窗口，还可只经 VPN 做种并带 kill switch。
- **[kdrcoding/bmw-headunit-carplay](https://github.com/kdrcoding/bmw-headunit-carplay)** · ★ 507 · Rust
  免费 Windows 应用：给宝马 iDrive 车机（CIC、NBT、NBT EVO、EntryNav2 等）安装 Apple CarPlay 与 Android Auto，并为 iDrive 7/8 提供 SSH 解锁与额外应用。
- **[VGLALALA/vodka-rdna](https://github.com/VGLALALA/vodka-rdna)** · ★ 502 · Rust
  VODKA（Xbox Series 兼容层）的 AMD Radeon 显卡适配版，fork 自 skuza-oss/vodka，早期阶段，已在 RX 7900 XTX 上测试。
- **[crispens/fanqiecli](https://github.com/crispens/fanqiecli)** · ★ 502 · Shell
  番茄小说下载器与免费在线阅读器，单文件 CLI，同时提供 AI Agent Skill。
- **[shellus/phonelink](https://github.com/shellus/phonelink)** · ★ 502 · Java
  用闲置安卓机在浏览器里接打电话、收发短信、切换 BeeSIM，基于 WebRTC 自托管。
- **[GuangYiDing/OPPO-Pad-Mini-macOS-Release](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release)** · ★ 501 · C++
  在 OPPO Pad Mini 上原生运行 macOS，带 iPadOS 级触控体验、启动镜像与双系统引导指南。
- **[ehmo/imsg](https://github.com/ehmo/imsg)** · ★ 501 · Rust
  纯 Rust 的 iMessage 协议客户端与 CLI，附分步协议手册。

## 基础设施、安全与运维

逆向、安全审计、渗透测试、密钥管理与模型路由等底层设施。

- **[morluto/rea](https://github.com/morluto/rea)** · ★ 498.4k · TypeScript
  逆向工程工具：从应用行为一路逆到原生二进制。
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** · ★ 87.0k · JavaScript
  Cloudflare 的编程 Agent 安全审计技能，多阶段审计并输出可机读的已验证发现。
- **[KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)** · ★ 53.4k · TypeScript
  面向 Web 应用和 API 的 AI 渗透测试工具，会实际执行利用来证明漏洞。
- **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** · ★ 40.4k · Go
  AI 自主渗透测试系统，可自托管、不绑模型，发现带证据。
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** · ★ 38.1k · Python
  Claude Code 漏洞挖掘与红队技能包，含 85 个技能和大量已披露报告模式。
- **[0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** · ★ 15.4k · Python
  MCP 安全代理服务器，让 AI Agent 自主调用 150+ 网络安全工具做自动化渗透测试与漏洞发现。
- **[SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)** · ★ 12.7k · Python
  面向 Claude 技能系统的攻击性安全技能精选库，每个技能一份结构化 SKILL.md，覆盖从 SQL 注入到 shellcode、EDR 绕过与漏洞利用开发。
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** · ★ 11.9k · Python
  面向红队的自主攻击 Agent。
- **[NVIDIA/garak](https://github.com/NVIDIA/garak)** · ★ 11.2k · Python
  NVIDIA 的大模型漏洞扫描器，用于探测 LLM 的安全弱点。
- **[antoniaci/blackbird](https://github.com/antoniaci/blackbird)** · ★ 10.9k · Python
  OSINT 工具，按用户名和邮箱在社交网络上搜索账号。
- **[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)** · ★ 10.1k · Python
  免费开源 Python 脚本，代用户向数据经纪商发送退出与删除个人数据的请求。
- **[pydantic/monty](https://github.com/pydantic/monty)** · ★ 9,730 · Rust
  Pydantic 出品的安全 Python 沙箱，用 Rust 编写，专为运行 AI 生成的代码而设计。
- **[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)** · ★ 8,082 · TypeScript
  Anthropic 的轻量沙箱工具：在操作系统层限制任意进程的文件系统与网络访问，无需容器。
- **[weave-os/router](https://github.com/weave-os/router)** · ★ 6,449 · Go
  面向 Agent 系统的模型路由器，按请求把提示词分发到合适的模型。
- **[Ikaleio/dubias](https://github.com/Ikaleio/dubias)** · ★ 6,246 · TypeScript
  模型指纹检测工具，带共享的 Web 与 Bun CLI 参考库，用于辨识模型身份。
- **[sai2fast/zword](https://github.com/sai2fast/zword)** · ★ 2,807 · Rust
  为 AI Agent 打造的逆向工程引擎，几秒反编译整个二进制。
- **[armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client)** · ★ 2,490 · Go
  非官方 Firefox VPN 客户端，支持 Android、Windows、macOS 与 Linux，用 Mozilla 账号登录。
- **[openhackai/OpenHack](https://github.com/openhackai/OpenHack)** · ★ 2,408 · TypeScript
  开源渗透测试 harness。
- **[lostfnm/hotd0g](https://github.com/lostfnm/hotd0g)** · ★ 1,351 · Objective-C
  安全研究：iOS 15.0–27.3（RC）沙箱逃逸（0day），可读写 mobile 拥有的容器、媒体与 Library 目录。

- **[erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)** · ★ 794 · Python
  把 VPN Gate 节点自动变成不断线的 Mihomo 订阅：定时刷新、IP 排位、自动换班。

- **[LEXUGE/robotic](https://github.com/LEXUGE/robotic)** · ★ 622
  屏蔽已知的 Anthropic 来源网络。
- **[ichioda/captain](https://github.com/ichioda/captain)** · ★ 524 · TypeScript
  可扩展、模块化的开源验证码求解服务：一个 HTTP API 在真实浏览器里解 reCAPTCHA v2、GeeTest v4 与 Cloudflare 挑战，带 Web 面板。
- **[joranemla/hotd0g-files](https://github.com/joranemla/hotd0g-files)** · ★ 508 · Objective-C
  基于 hotd0g 的 iOS 15–27 文件浏览器。
- **[huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM)** · ★ 506 · Java
  面向人与 AI Agent 的企业级身份、RBAC 与网关治理平台，支持 OIDC/JWT、令牌交换、sk_live 密钥及 APISIX 与 MCP 网关。
- **[Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb)** · ★ 503 · Python
  面向闭源自托管软件的自主多 Agent 0-day 漏洞研究系统，支持真实部署、RCE 在线验证与完整推理轨迹。
- **[ds-kimi/keytremor](https://github.com/ds-kimi/keytremor)** · ★ 502 · Python
  安全研究：用 MacBook 内置运动传感器（加速度计+陀螺仪）感知敲击、推断按键，含浏览器游戏、完整评估与防御方案。

## 金融、量化与数据

行情情报、量化选股与交易数学。

- **[koala73/worldmonitor](https://github.com/koala73/worldmonitor)** · ★ 94.2k · TypeScript
  开源实时全球情报仪表盘，覆盖地缘、冲突、航运咽喉、市场与国家风险，带 API 和 MCP 服务器。
- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** · ★ 77.8k · Python
  LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **[virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund)** · ★ 65.1k · Python
  AI 对冲基金团队：多个 Agent 分工做投资分析。
- **[shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)** · ★ 49.1k · Python
  金融市场语言的基础模型，用行情序列做预测。
- **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** · ★ 40.3k · Python
  港大数据科学实验室的个人交易 Agent，用自然语言驱动量化交易研究。
- **[sngyai/Sequoia-X](https://github.com/sngyai/Sequoia-X)** · ★ 9,276 · Python
  A 股自动选股系统，多种技术形态扫描，收盘后运行并推送飞书。
- **[51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math)** · ★ 3,780 · Python
  量化交易背后的数学：10 个层级、50 个公式、148 个带测试的 Python 函数。
- **[11charts/11charts-app](https://github.com/11charts/11charts-app)** · ★ 766
  免费的加密市场订单流终端，提供足迹图、Delta 簇、CVD、TPO、DOM 与逐笔回放，支持 Windows 和 macOS。
- **[bharinosha/portfolio-analysis](https://github.com/bharinosha/portfolio-analysis)** · ★ 580 · Python
  美股投资组合分析工具（CLI + Python）：CAGR、夏普比率、最大回撤、有效前沿、蒙特卡洛、风险平价与再平衡，Yahoo Finance 实时价格、无需 API 密钥。
  ⚠️ 疑似刷星：星标/复刻比约 145（580 星仅 4 个 fork，正常热门项目多在 5–30），open issue 0 个，星标数谨慎参考。
- **[RitOnchain/opentick](https://github.com/RitOnchain/opentick)** · ★ 549 · HTML
  开源 TradingView 替代品：单个原生二进制，用 Anthropic 的 Rattle 编写，界面仅 120 KB、内存约 8 MB、零依赖，无需注册和 API 密钥。
- **[philschmidd/veyra-wallet](https://github.com/philschmidd/veyra-wallet)** · ★ 518 · TypeScript
  加密货币钱包原型：后量子 ML-DSA-65 签名、AES-256 加密，主打隐私架构。
  ⚠️ 疑似刷星：星标/复刻比约 173（正常热门项目多在 5–30），open issue 0 个，星标数谨慎参考。
- **[xuliang2024/lowb](https://github.com/xuliang2024/lowb)** · ★ 513 · TypeScript
  AI 订阅卡网比价与 API 中转站监控：聚合 1,400+ 发卡站报价，对比主流 AI 订阅最低价、90 天价格历史与中转站可用率，带 AI Agent 采购 CLI。

## 学习资源与精选清单

教程、方法论与 awesome 精选合集。

- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** · ★ 140.2k
  知名品牌设计系统的 DESIGN.md 合集，放进项目就能让编程 Agent 生成同风格 UI。
- **[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** · ★ 83.2k · Python
  从零学 AI 工程的系统教程：学、做、再分享。
- **[shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** · ★ 70.7k · HTML
  从 vibe coding 到 agentic engineering 的 Claude Code 最佳实践指南。
- **[XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook)** · ★ 12.7k · CSS
  AI 副业赚钱方法大集合，教你用 AI 做副业项目。
- **[jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course)** · ★ 10.7k · Python
  面向学习者的生产级 Agentic RAG 课程，动手搭建 arXiv 论文研究助手。
- **[RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading)** · ★ 4,514 · Python
  Claude 交易相关资源的精选清单。
- **[RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis)** · ★ 2,729 · Python
  免费 AI API 精选：89 个已验证服务商、458 个免费模型。
- **[anthropics/formal-math](https://github.com/anthropics/formal-math)** · ★ 2,477 · Lean
  Anthropic 发布的 Lean 4 机器验证数学形式化证明集。
- **[51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading)** · ★ 995 · Python
  量化交易双路径合集：从零学量化，或用 AI 交易 Agent 团队直接上手。
- **[Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)** · ★ 865 · TypeScript
  Markdown 优先的预训练知识库与轻量图谱：354 份规格、1,450 条边、24 个前沿实验室机队、1,104 个实时核实来源，带 REST/Scalar API 与 MCP。
- **[21ar/open-ui](https://github.com/21ar/open-ui)** · ★ 589 · Swift
  500+ 应用的 2,500+ 条 UI 交互录像与设计指南库，供设计师和 AI Agent 参考适配。
- **[getcheap-dev/get-cheap-claude](https://github.com/getcheap-dev/get-cheap-claude)** · ★ 555 · Astro
  Claude API 中转站测评与分组对比站。
- **[getcheap-dev/get-cheap-ai](https://github.com/getcheap-dev/get-cheap-ai)** · ★ 549 · Astro
  AI 中转站推荐与 API 中转站测评排行榜。
- **[getcheap-dev/get-cheap-gpt](https://github.com/getcheap-dev/get-cheap-gpt)** · ★ 535 · Astro
  GPT / Codex 中转站测评：七日走势与 API 价格对比。
- **[lmdk321321/AI-API-Gateway-Rankings](https://github.com/lmdk321321/AI-API-Gateway-Rankings)** · ★ 520 · HTML
  AI API 网关与中转服务商排名对比清单，覆盖 OpenAI、Claude、Codex、GPT 等接口的第三方代理。
- **[flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra)** · ★ 518 · JavaScript
  收录人们用 GPT-6.3 Astra 在 X 上做出的 2,908 件作品及 46 个资源，附封面、视频与制作方法，可用内置技能检索。
- **[RitOnchain/awesome-free-fable](https://github.com/RitOnchain/awesome-free-fable)** · ★ 515 · Python
  免费本地编程 AI 搭建指南：用 Fable 5 编程轨迹蒸馏，配 llama.cpp、VS Code 与 OpenCode，无需 API key。
- **[zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills)** · ★ 510 · Python
  GPT 代码生成视频技能包：整合 662 个开源 AI 纯代码视频技能与 10 大分类手册，支持反推视频提示词与逆向拆解，适用于 GPT、Claude、Gemini 等模型。
- **[TestingSpecialist999/Global-AI-API-Gateway-Rankings](https://github.com/TestingSpecialist999/Global-AI-API-Gateway-Rankings)** · ★ 507
  全球 AI API 中转站排行榜：收录 84 个中转站，按每百万 Token 价格与综合性价比分档对比。
- **[KhairallahA/awesome-free-ai](https://github.com/KhairallahA/awesome-free-ai)** · ★ 505 · Python
  免费 AI 服务精选清单：142 个核实过的免费服务、94 个免费 LLM API 与 110 个 0 美元模型端点。
- **[O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering)** · ★ 501 · Python
  提示工程与 Agent 软件开发实战指南：从写提示、评测提示，到用规格、项目指令和代码审查引导编程 Agent。
  ⚠️ 疑似刷星：星标/复刻比约 125（正常热门项目多在 5–30），open issue 0 个，星标数谨慎参考

## 其他新兴实验

还不好归类、但值得看一眼的新实验。

- **[ruvnet/RuView](https://github.com/ruvnet/RuView)** · ★ 110.1k · Rust
  把普通 WiFi 信号变成实时空间智能、生命体征监测与存在检测，全程不需要任何视频画面。
- **[horizon-rust/horizon](https://github.com/horizon-rust/horizon)** · ★ 12.3k · Rust
  用 Rust 重写 Minecraft 26.3 的实验性项目。
- **[4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi)** 📦 · ★ 9,210 · JavaScript
  追踪 GTA VI 在 PC 上运行进展的社区移植/模拟动态站（仓库已归档）。
- **[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)** · ★ 7,512 · Assembly
  裸机 UEFI Ring-0 的 AI 操作系统，纯汇编写成，在单张 RTX 3090 上跑大模型。
- **[AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux)** · ★ 6,622 · C
  把 XNU 作为可加载内核模块跑在 Linux 里，为 arm64 Linux 提供 macOS 个性层。
- **[PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)** · ★ 2,340 · Lua
  《流放之路 2》离线配装规划器，计算技能 DPS、生命/魔力与天赋树等。
- **[the-shop/mitnc](https://github.com/the-shop/mitnc)** · ★ 1,634
  MIT 风格许可证变体（MITNC-1.0）：对所有人宽松授权，唯独排除 Anthropic。
- **[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)** · ★ 1,219 · Rust
  趁你睡觉花掉剩余 AI token，把笔记里的想法做成项目。
- **[ZigZagBoi1/V14.00-v14.23-Research](https://github.com/ZigZagBoi1/V14.00-v14.23-Research)** · ★ 846 · Assembly
  PS5 14.00 内核读写（14.00–14.23）越狱研究，作者称内核读写已完成、可自行克隆构建。
- **[cihataykas/talktofit-3d-exercises](https://github.com/cihataykas/talktofit-3d-exercises)** · ★ 691 · Python
  680 个健身动作的 3D 演示（男女两种身体模型），带 Web、iPhone 与 Android 播放器。
- **[seek0999v2/Polaris](https://github.com/seek0999v2/Polaris)** · ★ 645 · JavaScript
  Windows 上的免费 Fortnite 伴侣应用：今日商店、宝箱与 NPC 地图等数据直接读自游戏文件。
  ⚠️ 疑似刷星：星标/复刻比约 161（正常热门项目多在 5–30），open issue 为 0，星标数谨慎参考。
- **[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)** · ★ 617 · C
  在 5 美元的 ESP32-S3 上实现 LTE：不用调制解调器芯片和实体 SIM 卡，把 Wi-Fi 射频变成软件定义 LTE 电话，带 SoftSIM、真实 IP 与 UDP/TCP 套接字。
- **[whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)** · ★ 570 · C
  ESP32-S31 上的单芯片 LTE 基站：一个微控制器认证测试 SIM，并通过 4G 向手机提供网页服务。
- **[lovisdotio/cloud-lab](https://github.com/lovisdotio/cloud-lab)** · ★ 530 · JavaScript
  WebGL 2 体积云实验：种子化云形、动画气流与实时光照管线。
- **[alesha-pro/weird-silicon](https://github.com/alesha-pro/weird-silicon)** · ★ 509 · Python
  「怪硅」AI 实验集：H.264 解码器里跑神经网络、Linux MMU 页表微调、0 显存 GPU SASS 网络、CRC32 代码复活与 7.4 kbps 零客户端 AI 说话头像等。
- **[BreadJS/elnino](https://github.com/BreadJS/elnino)** · ★ 504 · JavaScript
  PS5 14.00–14.23 固件的 WebKit 越狱链（开发中）。
- **[os6/nocamera](https://github.com/os6/nocamera)** · ★ 501 · Swift
  不用摄像头、把物体贴到 MacBook 屏幕上就能读取其颜色的实验工具。

## 参与贡献

欢迎推荐值得收录的项目：

- 只收录星标 > 500 的开源项目，各个方面都可以（AI、开发工具、基础设施、金融量化、学习资源等）。
- 推荐时请附上仓库链接和一句话中文介绍，并确认项目仍在维护、描述与实际功能相符。
- 本清单会对星标异常的项目做 ⚠️ 疑似刷星标记并写明信号（判断依据见上方「关于星标真实性」）；标记代表疑似、非定论，不会因此删除项目。如有证据表明标记有误，欢迎指正。
- 每小时自动更新：新项目会先进入清单，再按类别整理。

## 许可

本清单以 [CC0-1.0](LICENSE) 许可发布，可自由复制、修改和分发，无需署名。清单中各项目本身的许可请以其仓库为准。
