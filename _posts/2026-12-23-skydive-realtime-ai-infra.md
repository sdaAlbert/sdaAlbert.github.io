---
title: "Skydive 的 AI Infra 启发：把 Agent 做成实时系统"
date: 2026-12-23
permalink: /posts/skydive-realtime-ai-infra/
lang: zh-CN
translations:
  zh: /posts/skydive-realtime-ai-infra/
  en: /posts/skydive-realtime-ai-infra/en/
author_profile: false
read_time: true
excerpt: "从 Skydive 披露的实时音视频、推理与桌面连接、安全监控，拆解实时 Agent 的闭环延迟，并用 vLLM-Omni、Aero、AOI 和 Freefall 对照通用系统机制。"
tags:
  - AI Infrastructure
  - Agents
  - Computer Use
  - Multimodal AI
---
Skydive 发布里最抓眼球的数字是：在“看到新信息后点击”的测试中，Default 档比旧版 computer use 快 17 倍，Fastest 档快 26 倍；对照使用同一个 GPT‑6.1 Terra 模型，旧版路径为 Fast 档，Fastest 档消耗更多使用额度。在 OSWorld 2.1 上，准确率相近，单任务用时约从 11 分钟降到 2 分钟。前一项测的是新观察到动作，后一项测的是完整任务。它们说明系统级响应和任务效率提升很大，不能直接解读成模型 token/s 快了 17 倍。[OpenAI：Meet Skydive](https://openai.com/index/meet-skydive/)

Skydive 的 AI Infra 价值，首先在于 OpenAI 公开说了它重做了两层：为实时音频和图像流优化推理栈；从头重建模型与桌面之间的软件，强调速度和实时控制。动作响应测试使用同一个模型作为对照，说明收益来自整条 computer-use 路径的变化；但公开资料没有逐项消融推理服务、视频输入或客户端派发的贡献，也没有披露传输协议、帧率策略、推理服务拓扑或缓存实现。OpenAI 同时把体验进步归于 GPT‑6 系列在速度、准确率和 computer-use 对齐方面的进展。因此，Infra 是关键组成部分，公开证据还不能把 17 倍拆分到某一层。[GPT‑6 模型系列说明](https://openai.com/index/meet-skydive/)[Skydive 工程说明](https://openai.com/index/meet-skydive/)

## Skydive 明确披露了哪些工程变化

旧式 computer use 通常按轮次工作：抓一张截图，发给模型，等模型返回动作，执行后再请求一张截图。Skydive 改成持续发送整个桌面的实时视频；动作运行时，模型也能继续看到屏幕变化。用户说话时，音频以流的形式直接进入模型。OpenAI 还说，Skydive 经常会在用户还没描述完任务时就开始第一步，语音与文字也能在同一会话中切换。[Skydive 工作方式](https://openai.com/index/meet-skydive/)

Skydive 还可以在桌面上叠加文字、图形和标注，并用屏幕文字快速反馈，用户可以在同一会话里引导、修改或打断任务。从系统角度，这意味着观察、推理和执行不必再严格排成几个互相等待的请求。新帧可以在前一个动作进行期间到达；模型可以围绕连续输入理解时间变化；用户能在 Agent 执行中途打断或改方向。推理栈与电脑连接软件必须一起处理多模态流、实时动作和会话状态，任何一段仍按“请求结束后再处理”的方式工作，都会重新形成等待屏障。

官方也披露了实时安全控制：Skydive 用一个更快的两步系统实时监控模型响应和电脑操作，发现有害或偏离用户意图的行为时介入；用户输入优先于 Agent 输入，用户移动鼠标即可接管；发送消息、永久删除文件等动作会暂停并请求确认。屏幕图像、视频和麦克风音频不会被保存；如果安全检查标记风险，系统可能保留转写、屏幕文字摘要和操作记录。[Skydive 安全说明](https://openai.com/index/meet-skydive/) [GPT‑6.1 Terra system card：Skydive safeguards](https://deploymentsafety.openai.com/gpt-6-1-terra/system-safeguards)

这部分是理解 Skydive 的关键：安全检查也是实时路径的一部分。推理越快，风险检查越不能等整段任务完成后再做；用户输入抢占、风险拦截、确认等待和隐私保留策略都必须跟上动作速度。OpenAI 公开了这些控制目标，但没有披露两步监控系统内部怎样分工、在每种动作的哪个时点拦截。

## 为什么闭环时延比 token/s 更接近用户感受

一个桌面 Agent 的动作时延可以拆成：

~~~text
观察新状态 → 传输与排队 → 模型处理 → 生成可执行动作 → 风险检查 → 客户端派发 → 应用反馈
~~~

传统架构会在多个边界停下来等下一轮请求。实时系统的思路是让帧、音频、模型输出、安全检查和桌面执行尽量流动并重叠，同时保证动作对应的是足够新的屏幕状态。用户感受到的是“屏幕变了之后，多久出现第一个安全有效的动作”，而不是模型在空闲生成测试里每秒能输出多少 token。

OSWorld-Human 对 Agent S2 的轨迹分析发现，规划和反思型模型调用占所测任务总延迟的 75% 至 94%；任务步骤越多，历史截图和计划记录也会增加后续调用的负担。[OSWorld-Human 研究](https://mlsys.org/2026/papers/7f5fea40-f686-565a-b578-4c8a9a9dd970) 这解释了为什么单独优化鼠标注入或图片编码不一定带来明显的任务提速：总时间通常被多轮推理、等待和上下文增长主导。

可以把 Skydive 的公开架构抽象成一个反馈环。下图表达的是产品披露的边界，不代表其内部服务拓扑：

~~~mermaid
flowchart LR
    U[用户语音与文字] --> S
    C[桌面视频流] --> S[实时多模态会话与推理]
    S --> M[实时安全监控]
    M -->|放行| E[桌面动作执行]
    M -->|拦截或确认| H[用户接管 / 确认]
    E -->|执行中的新画面| C
    U -->|打断或改方向| S
    U -->|鼠标与键盘优先| H
~~~

## 多模态服务要管理会话、阶段和积压

持续输入不是把 WebSocket 接上就完成了。会话要知道每段音频和视频属于哪个用户、动作阶段和上下文；当模型处理速度跟不上输入速度时，队列会积累旧画面和旧音频。Agent 若依据过期观察行动，系统仍然“有流”，却已经失去实时性。

[vLLM-Omni 的 Live Sessions API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/live_sessions_api/) 把一次 Live 会话表示为可续接的请求，输入单元作为持续更新流入模型。它提供会话数量和输入积压上限；如果排在模型后面的音频超过配置的最大积压时间，服务会结束会话，而不是无限保留越来越过时的输入。这是实时服务中的重要取舍：队列上限、会话容量和上下文窗口共同决定系统能否保持新鲜度。

vLLM-Omni 的另一项启发是把多模态模型拆成可独立调度的执行阶段。以 Qwen3-Omni 为例，Thinker、Talker、Code2Wav 分别负责理解与规划、生成文本和音频编码、合成波形；阶段之间可以异步交接音频片段。不同阶段的算力、缓存和批处理方式不同，因此运行时要提供阶段级调度、数据传输、取消和有序输出，而不是把整个模型当成一个不可分的推理调用。[vLLM-Omni 架构](https://docs.vllm.ai/projects/vllm-omni/en/stable/design/architecture_overview/)

这也改变了 Infra 团队该报告的性能指标：文字模型可看首个文本 token 延迟（TTFT）和后续 token 间隔（TPOT）；流式音频要看首个媒体包延迟（TTFP）与实时系数（RTF，即处理时间除以生成音频时长）；任务型服务还要看端到端延迟（E2EL）、并发吞吐和会话积压。阶段化与异步分块通常改善首包等待和阶段重叠，批处理、CUDA Graph 等则更多改善端到端时间与吞吐。不同的输出路径不能都拿 token/s 衡量。[vLLM-Omni 指标与异步阶段说明](https://docs.vllm.ai/projects/vllm-omni/en/stable/design/architecture_overview/)

## 增量推理需要时间对齐，也需要缓存边界

实时视频每来一帧就重算全部历史，计算量和 KV cache 都会不断增长。Aero Realtime 展示了模型与推理方式共同设计的一条路线：把音频、视频和文本输出对齐到同一时间网格，每个约 80 毫秒的音频片段对应一个预测步；推理时只追加最新片段，沿用上一个输出状态并复用 KV cache（键值缓存，用来保存已处理历史 token 的中间状态）。论文报告称，在 4 张 NVIDIA A6000 上持续处理 20 分钟视频流时，中位处理滞后为 84 毫秒，P95 为 173 毫秒。[Aero Realtime 论文](https://arxiv.org/abs/2608.08469) [Aero Realtime 代码](https://github.com/kcz358/aero-realtime)

它说明多模态实时系统可以把“何时说、说什么、看到什么”放进同一条时间线上，避免每轮从空上下文重新开始。这些数字不能直接和 Skydive 的 17 倍响应时间比较：模型、硬件、输入、输出和计时定义都不同。它展示的是一种增量推理机制，不是 Skydive 内部实现的证据。

## 观察层也决定 Agent 能否跟上环境

持续把所有画面送给大模型会增加视觉 token、上下文长度和推理负载；只在动作后截屏又会错过动作之间出现的提示、动画和语音。Agent-Computer Observation Interface（AOI）提供了模型无关的观察层：在动作之间选取关键画面；只有检测到语音时才转写音频；再让 computer-use 模型把新视觉变化叙述成文字，图片裁剪出上下文后，文字记录仍留在任务轨迹中。[AOI 论文](https://arxiv.org/abs/2606.29472) [AOI 开源实现](https://github.com/19PINE-AI/aoi)

AOI 在包含 100 个动态浏览器任务和 50 个静态对照的 DynaCU-Bench 上报告了比截图基线高 17 至 48 个百分点的成功率，且不需要重新训练。这个数字衡量的是任务成功率，不是端到端延迟。论文的消融还指出，关键帧筛选本身不是主要收益来源，持续的视觉文字叙述才是；对较新的 Gemini 3 Flash，加入关键帧图像甚至会因图像 token 稀释而降低表现。这说明观察策略要按模型和任务选择，不能简单地把更多画面等同于更好的实时理解。[AOI 论文结果与消融](https://arxiv.org/abs/2606.29472)

Freefall 提供了一个客户端闭环的代码级参考，展示一种可行编排方式；它不能说明 Skydive 使用了相同实现。它用 ScreenCaptureKit 持续采集并根据像素变化发送帧；常规模式的规划器逐行输出命令，完整的一行到达时就启动异步安全检查，执行器等检查通过后才派发动作；Live mode 则是独立的实时会话预览。[Freefall brain loop](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/brain/loop.py) [Freefall screen capture](https://github.com/walidboulanouar/freefall/blob/main/app/Sources/FreefallClient/Capture.swift)

Freefall 的离线消融也帮助区分不同“快”：提前启动一个带有模拟 1.5 秒冷启动的 app-server，把搜索首个动作的中位数从 2,453 毫秒降到 917 毫秒；在安全检查结束前显示点击目标，让目标反馈提前约 405 毫秒，但实际动作时间基本没变；忙屏变化门控减少送给模型的截图，任务完成时间则大致持平。基准明确使用固定延迟替身、没有真实模型或网络，因此它可以验证关键路径编排的作用，不能当成真实 API 端到端性能成绩。[Freefall 基准](https://github.com/walidboulanouar/freefall/blob/main/BENCHMARKS.md)

## 实时安全与执行边界属于同一套 Infra

Skydive 披露的实时安全监控、用户随时接管和高影响动作确认，说明低延迟系统不能把“算完再检查”当成默认路径。动作计划、风险判断、客户端派发和人类中断需要有清楚的时序关系，系统也要能停止剩余操作，并把用户输入置于 Agent 动作之上。具体策略可能因动作风险而变化，但安全信号必须在执行边界前及时到达。[Skydive safeguards](https://deploymentsafety.openai.com/gpt-6-1-terra/system-safeguards)

桌面应用本身仍是总时延的一部分。网页加载、预览渲染和应用对操作速率的限制，都可能成为瓶颈；OpenAI 也把它列为 Skydive 的局限。[Skydive limitations](https://openai.com/index/meet-skydive/) 因此，实时 Agent 的评估至少应同时看首个安全动作、完整任务时间、成功率、输入新鲜度、P95 延迟、会话积压和每任务成本。用户体验快、系统数据新、任务做对和服务能承载并发，是同一个闭环的不同面。

这也是 Skydive 对 AI Infra 最值得关注的启发：把优化对象从单模型推理扩展为“持续观察到安全执行”的端到端系统。Skydive 已公开的做法是实时音视频输入、重建推理与桌面连接软件、把安全监控推进到实时路径，并让用户可以随时接管。vLLM-Omni 展示了会话和阶段调度，Aero 展示了增量多模态推理，AOI 展示了观察筛选，Freefall 展示了客户端到执行器的代码级编排。它们共同指向一种架构：状态持续更新，阶段可以重叠，输入有新鲜度上限，动作受安全边界约束。

对具身 Agent，这些机制适用于任务规划和感知编排层：连续接收环境状态、及时判断旧计划是否过期、协调模型和工具阶段。物理执行仍需本地控制器承担高频反馈与确定性安全约束，不能把桌面操作的速度结果直接外推成机器人控制能力。Skydive 没有证明具身问题已经被解决；它把实时闭环应当怎样设计，变成了一个可测量、可对照的工程问题。

## 参考资料

- [Meet Skydive — OpenAI](https://openai.com/index/meet-skydive/)
- [GPT‑6.1 Terra system card：Skydive safeguards](https://deploymentsafety.openai.com/gpt-6-1-terra/system-safeguards)
- [OSWorld-Human: Benchmarking the Efficiency of Computer-Use Agents](https://mlsys.org/2026/papers/7f5fea40-f686-565a-b578-4c8a9a9dd970)
- [vLLM-Omni 架构文档](https://docs.vllm.ai/projects/vllm-omni/en/stable/design/architecture_overview/)
- [vLLM-Omni Live Sessions API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/live_sessions_api/)
- [Aero Realtime 论文](https://arxiv.org/abs/2608.08469) · [代码](https://github.com/kcz358/aero-realtime)
- [AOI 论文](https://arxiv.org/abs/2606.29472) · [代码](https://github.com/19PINE-AI/aoi)
- [Freefall 源码](https://github.com/walidboulanouar/freefall) · [基准](https://github.com/walidboulanouar/freefall/blob/main/BENCHMARKS.md)
