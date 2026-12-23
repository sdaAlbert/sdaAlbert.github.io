---
title: "Skydive's AI Infrastructure Lesson: Build Agents as Real-Time Systems"
date: 2026-12-23
permalink: /posts/skydive-realtime-ai-infra/en/
lang: en
translations:
  zh: /posts/skydive-realtime-ai-infra/
  en: /posts/skydive-realtime-ai-infra/en/
author_profile: false
read_time: true
excerpt: "What Skydive discloses about streaming audio and video, inference, desktop control, and live safety—and how vLLM-Omni, Aero Realtime, AOI, and Freefall illuminate the broader systems problems."
tags:
  - AI Infrastructure
  - Agents
  - Computer Use
  - Multimodal AI
---

Skydive’s headline numbers are striking. In a test that measures how quickly it can react to new information and click, the Default tier is reported to be 17× faster than the previous computer-use path, and the Fastest tier 26× faster. The comparison uses the same GPT‑6.1 Terra model, with the old path on the Fast tier; Fastest consumes more usage. On OSWorld 2.1, accuracy was similar while task time fell from about 11 minutes to about 2. The first figure measures time from a new observation to an action; the second measures a complete task. Neither means the model generates tokens 17× faster. [OpenAI: Meet Skydive](https://openai.com/index/meet-skydive/)

The AI infrastructure story starts with two changes OpenAI has described publicly: it optimized the inference stack to stream real-time audio and images to the model, and rebuilt the software connecting the model to the desktop for speed and real-time control. The action-response test holds the model constant, which points to changes across the computer-use path; it does not isolate the contribution of inference serving, video input, or desktop dispatch. OpenAI has not disclosed the transport protocol, frame-rate policy, serving topology, or cache implementation. It also attributes the broader experience to speed, accuracy, and computer-use alignment advances in the GPT‑6 family. Infra is a key part of the result, but the public evidence does not split the 17× gain by subsystem. [GPT‑6 model family and Skydive engineering](https://openai.com/index/meet-skydive/)

## What Skydive has disclosed about its engineering

Traditional computer-use systems often work in turns: capture a screenshot, send it to the model, wait for an action, execute it, and then request another screenshot. Skydive instead streams live video of the entire desktop, so the model can continue to see changes while an action is running. Spoken input goes directly to the model as a stream. OpenAI says Skydive often begins the first step before the user has finished describing the task, and users can switch between voice and text within one session. [How Skydive works](https://openai.com/index/meet-skydive/)

Skydive can also place text, drawings, and annotations over the desktop, then use on-screen text for faster feedback. Users can guide, change, or interrupt a task within the same session. From a systems perspective, observation, inference, and execution no longer need to wait on a chain of completed requests. New frames can arrive while the previous action runs; the model can reason over changes through time; and the user can redirect the agent mid-task. The inference stack and desktop connector must handle multimodal streams, real-time actions, and session state together. Any component that waits for a request to finish before processing the next event recreates a latency barrier.

OpenAI has also described real-time safety controls. Skydive uses a faster two-step system to monitor model responses and computer actions, intervening when it detects harmful behavior or actions misaligned with user intent. User input takes priority over agent input, and moving the mouse lets a user take control. Actions such as sending a message or permanently deleting files pause for review. Screen images, video, and microphone audio are not retained; when a safety check flags a concern, the system may retain a transcript, a text summary of the screen, and an action record. [Skydive safety overview](https://openai.com/index/meet-skydive/) [GPT‑6.1 Terra system card: Skydive safeguards](https://deploymentsafety.openai.com/gpt-6-1-terra/system-safeguards)

This is central to understanding Skydive: safety checks are part of the real-time path. As inference gets faster, risk checks cannot wait until the whole task is over. User-input preemption, action blocking, confirmation pauses, and privacy rules all have to keep up with the action rate. OpenAI has described these goals, but not how the two monitors divide the work or exactly when they intervene for each action type.

## Why closed-loop latency matters more than token/s

A desktop agent’s action latency can be broken down as:

~~~text
observe new state → transport and queue → model processing → generate an executable action → safety check → dispatch to client → application response
~~~

A turn-based architecture stops at several boundaries to wait for the next request. A real-time system keeps frames, audio, model output, safety checks, and desktop execution moving and overlapping, while ensuring that actions are based on recent enough screen state. What users feel is how long it takes to produce the first safe, useful action after the screen changes—not how many tokens a model can generate in an idle benchmark.

An OSWorld-Human analysis of Agent S2 trajectories found that planning and reflection calls to large models accounted for 75% to 94% of task latency in the evaluated workloads. As tasks take more steps, screenshots and planning history also make later calls more expensive. [OSWorld-Human study](https://mlsys.org/2026/papers/7f5fea40-f686-565a-b578-4c8a9a9dd970) This helps explain why optimizing mouse injection or image encoding alone may not produce a large task-level gain: total time is often dominated by repeated inference, waiting, and growing context.

The public Skydive design can be abstracted as a feedback loop. The diagram shows the product’s disclosed boundaries, not its internal service topology:

~~~mermaid
flowchart LR
    U[User speech and text] --> S
    C[Live desktop video] --> S[Real-time multimodal session and inference]
    S --> M[Real-time safety monitoring]
    M -->|allow| E[Desktop action execution]
    M -->|block or request review| H[User control / confirmation]
    E -->|new frame during execution| C
    U -->|interrupt or redirect| S
    U -->|mouse and keyboard take priority| H
~~~

## Multimodal serving must manage sessions, stages, and backlog

Continuous input takes more than opening a WebSocket. A session needs to associate each audio or video segment with the right user, action stage, and context. If the model cannot keep up, queued frames and audio become stale. An agent can still have an active stream while no longer operating in real time.

The [vLLM-Omni Live Sessions API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/live_sessions_api/) represents a Live session as a resumable request, with input units streamed as updates to the model. It exposes session and input-backlog limits. If audio queued behind the model exceeds the configured maximum backlog, the server ends the session instead of keeping increasingly stale input indefinitely. This is an important real-time tradeoff: queue limits, session capacity, and context windows determine whether a service can keep observations fresh.

Another useful idea in vLLM-Omni is to split multimodal models into independently scheduled execution stages. In Qwen3-Omni, Thinker handles understanding and planning, Talker generates text and audio-code tokens, and Code2Wav synthesizes the waveform. Audio chunks can pass asynchronously between stages. Because stages differ in compute, cache, and batching behavior, the runtime needs stage-level scheduling, data transport, cancellation, and ordered output. [vLLM-Omni architecture](https://docs.vllm.ai/projects/vllm-omni/en/stable/design/architecture_overview/)

This also changes which performance metrics infrastructure teams should report. Text serving can track time to the first text token (TTFT) and the interval between later tokens (TPOT). Streaming audio needs time to the first media packet (TTFP) and real-time factor (RTF: processing time divided by generated audio duration). Task-oriented services also need end-to-end latency (E2EL), concurrent throughput, and session backlog. Stage-wise execution and asynchronous chunking mainly reduce first-packet delay and improve overlap; batching and CUDA Graphs more directly improve end-to-end time and throughput. A single token/s metric cannot describe every output path. [vLLM-Omni metrics and asynchronous stages](https://docs.vllm.ai/projects/vllm-omni/en/stable/design/architecture_overview/)

## Incremental inference needs temporal alignment and cache boundaries

Recomputing the full history every time a video frame arrives makes compute and KV cache grow throughout a session. Aero Realtime demonstrates a model and inference path designed together: audio, video, and text output share a temporal grid, with each roughly 80 ms audio slot corresponding to one prediction step. Inference appends only the newest slot, carries forward the previous output state, and reuses the KV cache (key-value cache, which stores intermediate state for already processed tokens). The paper reports a median processing lag of 84 ms and P95 of 173 ms while processing a continuous 20-minute video stream on four NVIDIA A6000 GPUs. [Aero Realtime paper](https://arxiv.org/abs/2608.08469) [Aero Realtime code](https://github.com/kcz358/aero-realtime)

This shows how a multimodal real-time system can put “when to speak, what to say, and what it sees” on one timeline instead of restarting from an empty context each turn. These numbers cannot be compared directly with Skydive’s 17× response-time result: the model, hardware, inputs, outputs, and timing definitions differ. Aero demonstrates one incremental inference mechanism; it is not evidence of Skydive’s internal implementation.

## The observation layer determines whether an agent can keep up

Sending every frame to a large model increases visual tokens, context length, and inference load. Taking a screenshot only after each action can miss prompts, animations, or speech that appear between actions. The Agent-Computer Observation Interface (AOI) is a model-agnostic observation layer: it selects keyframes between actions, transcribes audio only when speech is detected, and asks the computer-use model to narrate new visual changes as text. That text stays in the task history after older images are pruned. [AOI paper](https://arxiv.org/abs/2606.29472) [AOI implementation](https://github.com/19PINE-AI/aoi)

On DynaCU-Bench, which contains 100 dynamic browser tasks and 50 static controls, AOI reports a 17 to 48 percentage-point success-rate improvement over screenshot baselines without retraining. This measures task success, not end-to-end latency. The paper’s ablation finds that keyframe selection itself is not the main source of improvement; persistent visual narration is. On the newer Gemini 3 Flash model, adding keyframe images can even hurt by diluting image-token attention. Observation policies therefore need to be chosen for each model and workload; more frames do not automatically produce better real-time understanding. [AOI results and ablations](https://arxiv.org/abs/2606.29472)

Freefall provides a code-level reference for the client-side feedback loop; it shows one feasible orchestration approach, not Skydive’s implementation. It uses ScreenCaptureKit for continuous capture and sends frames when pixels change. In its standard mode, the planner streams commands line by line. As soon as a complete line arrives, the system starts an asynchronous safety check; the executor waits for approval before dispatching the action. Live mode is a separate real-time session preview. [Freefall brain loop](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/brain/loop.py) [Freefall screen capture](https://github.com/walidboulanouar/freefall/blob/main/app/Sources/FreefallClient/Capture.swift)

Freefall’s offline ablations also separate different kinds of speed. Starting an app server early, with a simulated 1.5-second cold start, moves the search task’s median first-action time from 2,453 ms to 917 ms. Showing the click target before the safety check finishes moves visible feedback about 405 ms earlier, while the actual action time barely changes. Change gating on a busy screen sends fewer screenshots to the model while task completion time stays roughly flat. The benchmark uses fixed-delay stand-ins and no real model or network, so it validates critical-path orchestration rather than real API end-to-end performance. [Freefall benchmarks](https://github.com/walidboulanouar/freefall/blob/main/BENCHMARKS.md)

## Real-time safety and execution share one infrastructure path

Skydive’s real-time safeguards, user takeover, and confirmation for high-impact actions show why a low-latency system cannot default to “finish the task, then check it.” Planning, risk assessment, client dispatch, and human interruption need explicit timing relationships. The system also needs to stop remaining actions and give user input priority over agent actions. Policies may vary by action risk, but safety signals have to arrive before the execution boundary. [Skydive safeguards](https://deploymentsafety.openai.com/gpt-6-1-terra/system-safeguards)

The desktop application is also part of the total latency. Page loads, preview rendering, and application rate limits can become the bottleneck; OpenAI lists these as Skydive limitations. [Skydive limitations](https://openai.com/index/meet-skydive/) Real-time evaluation therefore needs to track first safe action, full task time, success rate, input freshness, P95 latency, session backlog, and per-task cost together. User-perceived speed, fresh state, correct task completion, and sustainable concurrency are different views of the same loop.

The most useful AI infrastructure lesson from Skydive is to optimize the end-to-end path from continuous observation to safe execution. Its disclosed approach combines streaming audio and video, a rebuilt inference stack and desktop connector, real-time safety monitoring, and user takeover. vLLM-Omni shows session and stage scheduling; Aero shows incremental multimodal inference; AOI shows selective observation; and Freefall shows client-to-executor orchestration in code. Together they point to an architecture where state keeps updating, stages overlap, input age is bounded, and actions remain inside a safety boundary.

For embodied agents, these mechanisms apply to task planning and perception orchestration: continuously ingest environment state, detect when a plan has gone stale, and coordinate model and tool stages. Physical execution still needs local controllers for high-frequency feedback and deterministic safety constraints. Desktop speed results do not establish robot-control capability. Skydive has not solved embodied AI; it makes real-time closed-loop design a measurable engineering problem.

## References

- [Meet Skydive — OpenAI](https://openai.com/index/meet-skydive/)
- [GPT‑6.1 Terra system card: Skydive safeguards](https://deploymentsafety.openai.com/gpt-6-1-terra/system-safeguards)
- [OSWorld-Human: Benchmarking the Efficiency of Computer-Use Agents](https://mlsys.org/2026/papers/7f5fea40-f686-565a-b578-4c8a9a9dd970)
- [vLLM-Omni architecture](https://docs.vllm.ai/projects/vllm-omni/en/stable/design/architecture_overview/)
- [vLLM-Omni Live Sessions API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/live_sessions_api/)
- [Aero Realtime paper](https://arxiv.org/abs/2608.08469) · [code](https://github.com/kcz358/aero-realtime)
- [AOI paper](https://arxiv.org/abs/2606.29472) · [code](https://github.com/19PINE-AI/aoi)
- [Freefall source](https://github.com/walidboulanouar/freefall) · [benchmarks](https://github.com/walidboulanouar/freefall/blob/main/BENCHMARKS.md)
