# 📑 论文索引 - 2026-12-17

共 183 篇论文

---

### [1] DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems

**链接**: https://arxiv.org/abs/2612.23651
**作者**: Seokjin Hwang, Kiwan Maeng
**来源**: cs.CR cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix im

---

### [2] Self-Evolving LLM Counseling Agents with Auditable Human-in-the-Loop Control

**链接**: https://arxiv.org/abs/2612.23032
**作者**: Joongho Ahn, Moonsoo Kim
**来源**: cs.HC cs.CL cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents in client-facing services should improve without regressing on what already works, yet frequent revisions and shifting evaluation criteria make changes hard to trace. This paper presents a controlled self-evolution loop for LLM counseling agents and applies it to five employment counselors of a Korean artificial intelligence (AI) service. In each cycle, an AI coding assistant drafts revised counselor instructions; simulated clients converse with baseline and revised versions; a blind LLM judge, supplemented by code checks in later runs, scores the dialogues; and the revision is promoted automatically only if it passes decision rules stated before each run. Changes were tested singly, combined, then bundled into redesigns. Human reviewers set the direction of revisions and read the dialogues, and release is reserved for management. Forty-two runs, with the main comparisons re-judged under one rubric by judges from two vendors, address four research ques

---

### [3] What large language model responses to psychological tests can support: stability and language effects on attitude and mental-state measures

**链接**: https://arxiv.org/abs/2612.24347
**作者**: Thi Phuong Anh Dang, Kangning Du, Ming Zhao, Ted Ruffman, Jie Kang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used in psychological research as stand-ins for human participants and as respondents to psychological tests. Such uses assume that LLM answers follow human response patterns, do not depend on the test's language and repeat when the test is repeated. To test these assumptions, 27 LLMs completed two social dominance orientation scales (SDO6 and SDO7(s)) and the Very Short Authoritarianism scale (VSA), with SDO6 also in Chinese, and 21 completed the Reading the Mind in the Eyes Test (RMET). Every item was presented five times in separate requests without conversation history. On average, the models rejected group-based hierarchy, more strongly than the human samples cited, and leaned slightly against authoritarianism; RMET accuracy (74%) was close to a published adult mean (equivalence not established). However, attitude scores varied less across models than across people, and responses to 11 of the 36 RMET items would not have met the criter

---

### [4] What's Lost in Leaderboards? Use-Case-Specific Criteria for Preference-Based LLM Leaderboards

**链接**: https://arxiv.org/abs/2612.23694
**作者**: Rachel M. Kim, Megan Li, Anna Kawakami, Fernando Diaz, Hoda Heidari
**来源**: cs.CL cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human preference-based leaderboards have become a central approach for evaluating generative AI (GenAI) models. However, these leaderboards record only which response users prefer while obscuring the reasons why, limiting the interpretability, usefulness, and validity of rankings. In this paper, we investigate the criteria underlying binary preference judgments in leaderboard-like settings across three common large language model (LLM) use cases: searching for specific information, editing provided text, and reflecting on personal relationships. Using an exploratory mixed-methods design combining 24 think-aloud interviews and a survey of 448 LLM users, we derive and validate comprehensive evaluation criteria for each use case. We find that most criteria are unique to specific use cases, rather than shared across use cases. Through a comparative analysis, we find that users surface unique criteria which are neither captured in previous papers nor derivable using computational methods fr

---

### [5] An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification

**链接**: https://arxiv.org/abs/2612.22966
**作者**: Haoxuan Liu, Mingjiu Yang, Yaxuan Bo, Xuesong Shen, Liyuan Jiang, Ming Kong
**来源**: cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To address issues in applying large language model (LLM) agents to long-cycle mechanical design, such as knowledge retrieved via retrieval-augmented generation (RAG) not being enforced as computational prerequisites, unreliable representation of engineering states through dialogue history, outdated results propagating due to lack of dependency-aware failure mechanisms for parameter changes, and process standards relying on fragile prompting rather than code-level enforcement, this paper proposes an evidence-constrained multi-agent framework based on LLMs to support auditable mechanical design. The framework introduces a constructive auditability paradigm comprising three interrelated mechanisms: evidence admission rules, which require every parameter to carry source, justification, rationale, and lifecycle status before downstream propagation; a dependency-aware recursive failure mechanism that recursively flags affected computations and geometric data as expired upon input changes; an

---

### [6] Hidden Confidence: Certified LLM Judgment via Adaptive Representation Search

**链接**: https://arxiv.org/abs/2612.24822
**作者**: Yanji He, Tao Zhong, Wei Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model (LLM) grades answers, which grades can we accept without human review? At similar levels of confidence, some grades closely match human scores while others differ sharply. Certified Adaptive Representation Search (CARS) trains several predictors to estimate this gap from the frozen model's hidden states. Each ranks grades by predicted error, smallest first. Reviewers score one random sample per batch. CARS uses this audit to test how far down each list it can go while limiting the average error. It stops at the first failed test on each list and selects the largest group that passes. Across five benchmarks, each audit covered 350 source items (5%) and all their grades. We set the limit on mean normalized absolute error to 0.30. The probability that CARS certifies any group above this limit is at most 0.10. Over 300 paired in-distribution audits, we measured the share of unaudited grades we could accept. It averaged 0.152 with output-token entropy, 0.246 with

---

### [7] From LLM Simulations to Targeting Decisions:Cross-Group Calibration

**链接**: https://arxiv.org/abs/2612.23922
**作者**: Zhenkang Peng, Ying Rong, Renyu Zhang
**来源**: stat.ML cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With few experimental observations per customer group, firms may overlook profitable targeting opportunities. We develop Cross-Group Calibration (CGC), which pools differences between observed outcomes and large language model (LLM) predictions to correct group-specific treatment effect estimates. Under linear calibration, we show that CGC outperforms within-group calibration in total targeting reward with probability approaching one as the number of groups grows. This result holds at a fixed sample size per group when groups with the same observed characteristics need sufficiently similar corrections and each group has enough paired LLM predictions. We also derive a lower bound on the expected reward gain for a fixed number of groups. We evaluate CGC with two LLMs using 30 labeled Expedia searches in each of 18 groups. With either model, linear CGC captures about 11% of the optimal reward estimated from the full public sample. Within-group calibration and decisions based on experiment

---

### [8] CompJudge: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation

**链接**: https://arxiv.org/abs/2612.23734
**作者**: Nam Hyeon-Woo, Wenbin Ouyang, Ciprian Corneanu
**来源**: cs.CV
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Subject-driven generation (SDG) evaluation using multi-modal LLMs (MLLMs) provides better interpretability and stronger alignment with human judgment than traditional embedding-based methods. However, MLLM-as-a-Judge scores are limited in differentiating between error and error-free SDG images. In this paper, we propose CompJudge, which overcomes these limitations by introducing comparative capabilities to MLLM-as-a-Judge and recalibrating scores based on comparison results. To rigorously evaluate the correctness of SDG evaluators, we introduce CompILIAS, a diagnostic benchmark of triplets (reference, identity-preserving image, identity-degraded image) with verified binary ground-truth labels indicating whether the SDG image preserves the reference identity. We demonstrate improvements of SDG evaluation over existing approaches: 8.9pp on CompILIAS and 10.62--15.98pp on the DreamBench++ dataset. These improvements consistently generalize across diverse MLLM backbones and across subject 

---

### [9] Coordinated Participatory Sensing in Cities through Large Language Model Agents

**链接**: https://arxiv.org/abs/2612.23952
**作者**: Xusen Guo, Mingxing Peng, Hai Yang, Fan Zhang, Flora Salim, Jun Ma 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities, using role-specific large language model (LLM) agents to coordinate route generation, participant recruitment, and plan adaptation under explicit mobility and environmental constraints. We evaluate CoSense in mobility-grounded simulations using vehicle and bicycle-sharing data from five cities. Across three task scales, the framework improves coverage utility by 6.8--16.9% over comparison methods, with clearer gains in medium and large settings. Cross-city analyses indicate spatial coverage gains depend on available mobility opportunities, while repeated-task experiments reveal differences between recruitment balance and participant travel burden. CoSense also adapts feasible sensing plans to changing partici

---

### [10] An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining

**链接**: https://arxiv.org/abs/2612.24264
**作者**: Mingkang Zhang, Wenlei Xiao, Songyuan Xue
**来源**: cs.CE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what was planned for it, and how execution compared with the plan. This paper presents a large language model (LLM) agent harness for plan-execution question answering in STEP-NC-based CNC machining. The harness is the program around the LLM. It processes and checks the data, while the model only interprets the question and writes the answer. The harness links the STEP-NC plan and the execution data through the workingstep. It gives the agent typed query tools that return evidence, reports data availability and checks the numbers in each answer. We evaluated it on 1245 automatically scored questions over 24 machining tasks from four production machine tools with different CNC systems. The harness answered 97.5% correc

---

### [11] Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games

**链接**: https://arxiv.org/abs/2612.23339
**作者**: Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Bo Su, Ziyao Chen
**来源**: cs.CR cs.AI cs.LG cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and o

---

### [12] Estimating LLM Serving Latency Near and Beyond the Training Data

**链接**: https://arxiv.org/abs/2612.25078
**作者**: Yasmin Moslem, John D. Kelleher
**来源**: cs.PF cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured. In this work, we investigate how the error of such estimates changes when the GPU, the model, or the deployment's configuration differs from the training data, and how much one measured run on the target GPU improves them. We predict time per output token (TPOT) with a roofline bound computed from public specifications and with learned corrections to it. We hold out GPUs, GPU families, models, and attention designs from 3,286 runs of the public InferenceX benchmark. We then test the methods blind on five batches of our own measurements on eleven GPUs, released as ServeRoofline-Bench. Near the training data, the learned methods have median TPOT errors of 11.7 to 12.4%, against 68.5% for the bound. On our runs, corrections trained on InferenceX alone overestimate latency on about nine runs in ten. Most InferenceX runs serve large models on four or eight G

---

### [13] HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction

**链接**: https://arxiv.org/abs/2612.24578
**作者**: Yating Pan, Qi Su, Jun Wang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) now support quantitative history through information extraction and data analysis, especially in intellectual history. Yet three limitations hinder their adoption in historical research: existing work (i) operationalizes ideas as lexical forms rather than the broader, more abstract constructs historians study; (ii) stays confined to information extraction or diachronic case studies, leaving long-horizon historical patterns out of reach; and (iii) rarely traces findings back to sources for interpretation. To address these gaps, we propose HistCaliper, a scholar-calibrated, LLM-driven framework for large-scale idea graph induction and quantitative historical analysis. Guided by a research protocol reconciled among domain scholars, LLMs induce source-grounded idea graphs from historical texts, which HistCaliper organizes into macro-level representations with computable features for long-horizon historical discovery. We apply it to Chinese and Latin classics sp

---

### [14] Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning

**链接**: https://arxiv.org/abs/2612.05414
**作者**: Qunhui Zhang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [15] VeriMA: Memory-Enhanced LLM Agents for Verilog Code Generation

**链接**: https://arxiv.org/abs/2612.23601
**作者**: Zhao Yuxin, Zhang Zhiqin, Zhang Ni, Hu Jinhai, Lin Zhuoyi, Cao Zhiguang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based Verilog code generation has shown promise in reducing manual hardware design effort, but current agent-based systems still struggle with complex Register-Transfer Level (RTL) tasks. Simulation feedback is often routed as raw failure information, repairs are weakly grounded in signal behavior, and iterative debugging can revisit ineffective edits. We propose VeriMA, a memory-enhanced multi-agent framework for RTL generation built around route-aware context orchestration, structured evidence feedback, and scope-aware memory. VeriMA routes retrieved candidates, design knowledge, verification results, waveform traces, and previous attempts across the staged agentic workflow. It converts waveform mismatches into semantic evidence for targeted repair and separates loop-local, task-local, and cross-task memory to reduce repetitive ineffective repairs. Experiments show that VeriMA surpasses current methods, achieving a 99.4% syntax pass rate and 97.4% functional pass rate on VerilogE

---

### [16] Embedding Geometry Shapes LLM Routing: Tracing Failure Modes and Improving Generalization

**链接**: https://arxiv.org/abs/2610.19198
**作者**: Leonardo Torti, Emanuele Rimoldi, Tomer Galanti, Tomaso Poggio, Pierfrancesco Beneventano
**来源**: cs.AI cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [17] Easier to Mislead Than to Correct: Harmful and Beneficial Revision in LLM Conformity

**链接**: https://arxiv.org/abs/2606.01637
**作者**: Jiaming Qu, Lucheng Fu, Yibo Hu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [18] From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents

**链接**: https://arxiv.org/abs/2612.23819
**作者**: Harsh Vishwakarma, KN Ajay Shastri, Pranoy Panda, Ankush Agarwal, Ganesh Senrayan, Vartika Sengar 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise applications are often closed source, leaving their internal business logic inaccessible. This creates a challenge for LLM-based agents which must learn to interact with them to perform application-specific tasks. Learning directly on live enterprise applications requires repeated trial-and-error that is generally restricted, while training on generic synthesized environments may not transfer to a specific application: in our experiments, it raises Qwen3-8B's execution accuracy only from 0.31 to 0.34. Fortunately, information describing enterprise dynamics often already exists in user manuals, which describe the application's workflows, i.e., the ordered sequences of user actions required to complete a task (e.g., submitting and approving a leave request). The challenge is converting these natural language descriptions and app screenshots, spread across many pages, into a form agents can both consult and interact with. We introduce Enterprise Emulation System (EES), a framew

---

### [19] Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control

**链接**: https://arxiv.org/abs/2612.23741
**作者**: Yongxin Zhang, Xiaodong Ma, Shuai Song, Yipeng Liu, Zihao Zhan, Songyan Guo 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a longer task. Post-training a VLA to follow such instructions reliably is challenging. Fine-tuning on pooled demonstrations can improve one skill while a previously learned grasp gets forgotten. To address these difficulties, we use verbs and verb phrases as action-type labels for individual movements in 356 hours of teleoperated demonstrations on the Astribot S1. A bandit adjusts the sampling probability of each of 15 action-types based on its validation loss. Compared with fixed sampling, the 

---

### [20] SoloSpec: Turning Any LLM into Its Own Diffusion Drafter

**链接**: https://arxiv.org/abs/2612.23239
**作者**: Pavlo Molchanov, Ali Taghibakhshi, Gongfan Fang, Yonggan Fu, Shih-Yang Liu, Jindong Jiang 等 (10 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We show that a frozen autoregressive (AR) model can serve as its own speculative drafter. SoloSpec trains only a LoRA on the attention layers: with it on, the model drafts a block bidirectionally in one forward pass; with it off, the same weights verify the block causally, preserving the output distribution. It needs no separate draft model, no extra KV cache (reuses from verifier), and adds up to 19x fewer parameters than released external drafters. SoloSpec introduces (1) a prediction carry that seeds each draft with the verifier's distributions on rejected tokens, (2) a new training objective that maximizes the expected accepted length, (3) LiteTree, a learned head that re-scores draft candidates for tree verification, (4) lossy drafting (lower precision, fewer experts, sparse attention) under exact verification, and (5) a one-pass variant that verifies one block while drafting the next in a single forward pass. Across seven dense, MoE, hybrid, looped, and diffusion-trained targets 

---

### [21] Residual Thinking Injection: Rethinking Soft Token Signals for LLM Reasoning Enhancement

**链接**: https://arxiv.org/abs/2612.14564
**作者**: Xuanbo Su, Guangyuan Dong, Tao Zhu, Hao Luo, Jiahui Qu, Kaijie Chen 等 (9 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [22] From Flat Logs to Causal Graphs: Hierarchical Failure Attribution for LLM-based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2602.23701
**作者**: Yawen Wang, Wenjie Wu, Junjie Wang, Qing Wang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [23] Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts

**链接**: https://arxiv.org/abs/2612.24715
**作者**: Abdulazeez Mohammed, Narin Bilal, Buse Yaren Kazangirler, Alimata Olabissi, Dini Zinatou, Ammar Mohammed
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Guardrails for large language model (LLM) chatbots must catch harmful requests and jailbreaks, avoid refusing safe prompts, and add little latency to every request. Lightweight classifiers are fast but brittle under distribution shift, while LLM-based guards are more robust but slow and billed per call. We study a two-stage cascade in which UltraBERT-150M, an encoder fine-tuned on ToxicChat, scores every prompt locally and defers only its least-confident prompts to JEV, a closed decision model served remotely. We formalize the cascade's error, latency, and cost, showing that routing by validation quantiles is invariant to calibration, that the cascade beats a component on a metric exactly when it defers the region where that component errs, and that the deferral budget determines which model sets tail latency. With a 10% validation budget, the cascade sends about 8% of ToxicChat test prompts to JEV and reaches an F1 score of 83.5 (single encoder) and 84.8 (ensemble), significantly abov

---

### [24] DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.23924
**作者**: Steven Lee, Xudong Yang, Yurun Miao, Gang Kou, Jiang Zhu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding reduces large language model (LLM) inference latency by drafting tokens that a target model verifies in parallel. In code editing, program repair, and multi-turn dialogue, outputs often copy long passages from the request's context, but a few newly generated tokens can break the prefix match that retrieval-based drafting needs. We introduce DraftBridge, a drafter-agnostic retrieval extension that attaches to an existing neural drafter (the host). DraftBridge uses prefixes of the host's draft as exact-match queries into the prompt and committed output, merges the retrieved continuations with the host's candidates into one shared-prefix tree under a common verification budget, and skips the host draft when a retrieved continuation is available and the host's measured drafting cost is high. One fixed rule serves every host. We attach DraftBridge to five hosts from four drafter families (independent draft model, EAGLE-3, SWIFT, DFlash, and CaDDTree) on two 8B targets. 

---

### [25] TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making

**链接**: https://arxiv.org/abs/2612.23566
**作者**: Shaolei Zhang, Shiqi Meng, Ju Fan
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous financial trading aims to make market-informed decisions that generate returns, imposing two competing requirements on large language model (LLM)-based agents: adapting to the external market dynamism of each trading day while preserving internal logic fidelity in how specialist analyses are combined. Existing methods either rely on predefined workflows, which limits their adaptability to dynamic market conditions, or employ flexible multi-agent frameworks that lack explicit financial collaboration logic. In this paper, inspired by how human financial teams reach daily decisions, we propose TradingTeam, a multi-agent trading system that jointly addresses external market dynamism and internal logic fidelity through dynamic multi-agent instantiation and programmatic orchestration over a financial intermediate representation (IR). Specifically, at each decision point, a meta agent first instantiates a team of specialists tailored to the current market state from a shared agent 

---

### [26] Beyond the Best Guess: Improving LLM Solution Coverage with Evolution Strategies

**链接**: https://arxiv.org/abs/2608.12679
**作者**: Conor F. Hayes, Elliot Meyerson, Kajetan Schweighofer, Roberto Dailey, Babak Hodjat, Risto Miikkulainen 等 (7 人)
**来源**: cs.AI cs.NE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [27] When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators

**链接**: https://arxiv.org/abs/2612.24649
**作者**: Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd, Yftah Ziser
**来源**: cs.CL cs.AI cs.GT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-b

---

### [28] Mind the Gap: A Diagnostic Study of Hybrid ICD Coding

**链接**: https://arxiv.org/abs/2612.23415
**作者**: Zhisheng Sa, Leibo Liu, Sanja Lujic, Louisa Jorm, Oscar Perez-Concha
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated International Classification of Diseases (ICD) coding balances precision on common codes with coverage of rare and unseen codes. Supervised discriminative classifiers perform well on frequent codes but cannot predict codes outside their training set, whereas large language model (LLM) pipelines can retrieve from a broader codebook but are more expensive and less precise on common codes. We investigate whether a hybrid system resolves this trade-off. We build a two-stage hybrid and use it as a diagnostic instrument to find where the pipeline fails, and why. Oracle ablations on MIMIC-III and MIMIC-IV identify the LLM band verifier as the main bottleneck. Across prompts, the precision of accepted band codes stays at 0.22 to -.25 on MIMIC-III, near the 0.19 base rate: prompts shift the trade-off between false accepts and false rejects without improving separation. Ten prompt variants and a six-fold larger verifier do not fix it in our tests, and retrieval upgrades address a diffe

---

### [29] MIA: Runtime-Reconfigurable Access to Model Internals in LLM Inference Engines

**链接**: https://arxiv.org/abs/2612.22967
**作者**: Yunhua Fang, Ching-Yun Ko, Sarathkrishna Swaminathan, Tong Zhang, Pin-Yu Chen
**来源**: cs.DC cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Models (LLMs) and agents see broader deployment, runtime-time monitoring and intervention become increasingly important. This requires an inference engine to accept diverse requests asking for different layers, tokens, and vectors within one batched step, while meeting the latency targets. However, existing inference engines, which are primarily optimized for high-throughput text generation, are not designed to handle such heterogeneous request efficiently. Recent systems narrow this gap, but each pays for it by trading either throughput, write access, model support, or internal types. Therefore, we present MIA, a plugin for native vLLM server that captures and steers model internals at near-native efficiency. MIA consists of two primary parts, a Scheduler and a Courier. Before each step, the Scheduler decides what each request should read or write based on the batch and turns that decision into a routing entry. The GPU then replays the CUDA graph that reads and write

---

### [30] Expert-driven generation of synthetic longitudinal disease cohort data with agentic large language models

**链接**: https://arxiv.org/abs/2612.23491
**作者**: Nadine Binder, Michelle Pfaffenlehner, Susanne Weber, Fabian Kabus, Sibylle Frase, Emiel van den Hoven 等 (10 人)
**来源**: stat.AP cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Synthetic longitudinal disease cohort data with known ground truth would allow evaluating whether artificial intelligence (AI) approaches can uncover clinically valid patterns, but such benchmarks are scarce. We propose a workflow combining an expert elicitation framework for the disease process, treatment patterns, and observation schedules with large language model (LLM) agents that complete a code template and textual specification, selecting and calibrating the parameters of the generating model. We demonstrate the workflow for multiple sclerosis (MS), using a published disease model, and for chronic obstructive pulmonary disease (COPD), using agent-driven calibration against summary statistics from real clinical routine data. Across 20 independent runs per use case, the agents' parameter selections followed the published model (MS) or satisfied pre-specified calibration criteria (COPD), yielding clinically plausible patterns. Agentic generation within a formalized expert specifica

---

### [31] How Communication Resource Disparities Hinder Cooperation and Coordination among Autonomous LLM Agents

**链接**: https://arxiv.org/abs/2612.24761
**作者**: Keita Nishimoto
**来源**: cs.MA cs.AI cs.NI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems increasingly employ large language models (LLMs) as the decision-making mechanisms of autonomous agents that communicate to accomplish tasks cooperatively. This raises the question of whether such agents can readily establish cooperative relationships in real-world environments. Much prior work assumes that computational and communication resources are abundant and equitably distributed among agents. When agents operate in physical environments, however, the resources available to the LLMs controlling them may be constrained and unequally distributed. Autonomous LLM agents may discover and exploit these disparities, taking advantage of resource-constrained agents and thereby hindering cooperation. We focus on communication-resource disparities and propose an Iterated Game with Communication Latency framework to model such situations. Through simulations of LLM agents playing this game, we examine how communication latency and latency disparity affect cooperative beh

---

### [32] Validate, Diagnose, Distill: Meaning-First Evaluation of LLM Text Simplification for Accessible Psychosocial Counselling

**链接**: https://arxiv.org/abs/2612.23275
**作者**: Eric Rudolph, Philipp Steigerwald, Jens Albrecht
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For readers with cognitive or language impairments, text-based psychosocial counselling is often written in inaccessibly complex German. Our mobile counselling app therefore translates counsellor messages into simplified language on demand. The scenario is critical because a simplification error can distort therapeutic meaning. We present a three-stage study (validate, diagnose, distill) of this setting and show that the simplifications that an LLM judge scores better often lose more meaning. Validate: against 1,465 human ratings, a pairwise LLM judge prompted with the domain's plain-language rules reaches the correlation of trained raters and is robust to position bias and self-preference. Diagnose: a critic-refine loop (the loop) built from this judge wins its duels. But the criterion favours simplicity over meaning preservation, and in counselling an omission may remain invisible to the reader. When we score meaning first, the verdict flips in the duels that meaning decides: the loo

---

### [33] HeavyWater and SimplexWater: Distortion-Free LLM Watermarks for Low-Entropy Next-Token Predictions

**链接**: https://arxiv.org/abs/2506.06409
**作者**: Dor Tsur, Carol Xuan Long, Claudio Mayrink Verdun, Hsiang Hsu, Chen-Fu Chen, Haim Permuter 等 (8 人)
**来源**: cs.CR cs.AI cs.CL cs.CY cs.IT cs.LG math.IT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [34] Training LLM Agents to Recover from Tool-Response Interruptions

**链接**: https://arxiv.org/abs/2612.23508
**作者**: Sirui Chen, Yutian Chen, Yuting Luo, Yu Wang, Beier Zhu, Hanwang Zhang 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the cor

---

### [35] Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL

**链接**: https://arxiv.org/abs/2612.24687
**作者**: Zijing Zhang, Xufang Luo, Zhiyuan He, Dongsheng Li, Yuqing Yang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct inductive biases in problem decomposition and tool use, yielding complementary task type specific strengths. This orchestration monoculture therefore prevents agents from learning jointly from diverse reasoning strategies and limits generalization across tasks. We therefore introduce Multi-Orchestration Reinforcement Learning (MORL), which jointly trains a shared policy over a fixed pool of structurally diverse orchestrations through independent per-orchestration GRPO groups. We further observe that the training value of an orchestration drifts as the policy's capability grows, so early winners may cap the long-run ceiling or even collapse, while complex orchestrations only pay off once the policy can exploit the

---

### [36] Tunable Tool-Call Rates in LLM Agents via Representation Steering

**链接**: https://arxiv.org/abs/2608.25198
**作者**: Yuqi Chen, Vincent Siu, Yang Liu, Dawn Song, Chenguang Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] Not to Break, but to Attest: Adversarial-style Probes for Privacy-Preserving LLM Verification

**链接**: https://arxiv.org/abs/2608.27954
**作者**: Cameron Wilding, Mina Shaker, Fatemeh Ganji
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [38] JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets

**链接**: https://arxiv.org/abs/2612.10937
**作者**: Chao Li, Yong Guan, Yingying Yu, Zhiyang Wang
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [39] Evidence-Bound Is Not Evidence-Sufficient: Quote-Gated Findings and In-Code Scope Enforcement in an LLM Security-Testing Agent

**链接**: https://arxiv.org/abs/2612.23195
**作者**: Juhani Merilehto
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents built on large language models (LLMs) now run security tools against live systems. Their safeguards usually live in the prompt, so the model is trusted to stay in scope and to report only what it observed. We evaluate the opposite design in ARTEX Lite, an open-source agent that enforces both properties in code: every connection passes a deny-by-default scope gate, and a finding is accepted only if each quote it cites occurs verbatim in a stored response. Across 29 runs (29.2M tokens) with two GLM models against OWASP Juice Shop, the VAmPI vulnerable API and a hardened VAmPI control, we adjudicated all 230 accepted findings by hand against their stored evidence. The quote gate works as designed: it rejected 14 of 269 report attempts (fabricated or misremembered quotes), and the agent re-cited correctly in 12 of those. Yet 18 accepted findings (7.8%) are not supported by the evidence they cite, even though every quote is genuine. In 16 of the 18 the claim concerns authentication o

---

### [40] To Add Is Machine, To Delete Is Human: Measuring and Mitigating Deletion Avoidance in LLM Code Editing

**链接**: https://arxiv.org/abs/2607.28887
**作者**: Amir M. Ebrahimi, Mohammed Mehedi Hasan, Aaditya Bhatia, Gopi Krishnan Rajbahadur, Ahmed E. Hassan
**来源**: cs.SE cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization

**链接**: https://arxiv.org/abs/2612.23217
**作者**: Lin Gao, Ziqi Liu, Zhe Xiao
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners. Free-scope agents mix several changes in one edit, so it is unclear which change helped, and the edit history of every kernel is hard to read. Staged agents follow a preset order and cannot track a bottleneck that moves as the kernel is optimized. We propose decision ownership, which gives each of these decisions a clear owner. We implement this principle in MEAKO, Mixture of Expert Agents for Kernel Optimization. Tuning decisions are divided into optimization directions, and each direction belongs to one expert, which bundles the related changes within its direction into one edit, using its own profile filter, playbook, and private memory. Search decisions belong to an LLM router: at each step it reads the profiles and lineages of the candidate kernels, selects one from the dynamic pool, and hands it off acr

---

### [42] When Fabricated Risk Histories Alter LLM Trading Decisions

**链接**: https://arxiv.org/abs/2612.22990
**作者**: Weicheng Xue
**来源**: q-fin.TR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM trading agents often receive summaries of their own fills, rejected orders, and risk interventions. We ask what happens when that recalled history reports violations that never entered the broker-side journal. A read-time intervention alters recalled copies without rewriting the journal. Paired runs start from the same portfolio, follow the same generated prices and execution rules, and then evolve as closed-loop trajectories. Across 1,620 runs with DeepSeek-v4-pro and GLM-5, we compare clean and fabricated histories under two user prompts and three synthetic market regimes. In the directive-removed batches, a 0.75 corruption dose is associated with less active decisions by both models on upward and trendless paths. These API contrasts assume stable provider behavior across arm collection dates. All eight primary effects in those two regimes have $q\leq .0127$; no effect is detected on downward paths. The instructed estimates are larger, but the prompt modes were collected sequenti

---

### [43] Let Solvers Reason and Models Understand: Proof-Obligation-Guided Bridging

**链接**: https://arxiv.org/abs/2612.22994
**作者**: Huan Sun, Zhongyu Huang, Chaozhou Li, Zhekai Chen, Youbang Sun, ChaoChao Lu 等 (7 人)
**来源**: cs.AI cs.LG cs.LO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neuro-symbolic approaches aim to combine the flexible language understanding of neural models with the rigorous reasoning of symbolic solvers. These approaches typically use a large language model (LLM) to translate the problem expressed in natural language (NL) into formal representations and a symbolic solver to reason over these representations. However, even when individual NL statements are faithfully formalized, their semantically related expressions may still be mapped to symbolically unrelated predicates, leading to failures in downstream symbolic reasoning. To overcome this challenge, we propose Proof-Obligation-Guided Bridging (POGB). During autoformalization, POGB maintains a grounding table that records the NL semantic grounding for each formal element. When the solver encounters an unresolved proof obligation, POGB identifies candidate semantic bridges and uses an LLM to evaluate them against the recorded grounding information, thereby recovering semantic relations missing

---

### [44] Debate to Deceive: Poisoning LLM's Fact-Checking via Game-Theoretic Multi-Agent Debate

**链接**: https://arxiv.org/abs/2611.08756
**作者**: Liting Huang and Huizhi Liang and Yi Lei and Xingjun Ma and Varun Ojha
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] SMetric: Rethink LLM Scheduling for Serving Agents with Balanced Session-centric Scheduling

**链接**: https://arxiv.org/abs/2607.08565
**作者**: Jiahao Wang, Kaizhan Lin, Kaixi Zhang, Jinbo Han, Xingda Wei, Sijie Shen 等 (9 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment

**链接**: https://arxiv.org/abs/2612.24434
**作者**: Yongyao Wang, Ziqi Miao, Xie Yu, Jingyuan Wang, Chao Li, Lijun Li
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human mobility generation aims to synthesize realistic point-of-interest (POI) trajectories for individual users, which requires a model to capture both transferable mobility regularities and fine-grained POI decision processes. Existing Large Language Model (LLM) approaches typically use a single policy to jointly optimize these two objectives, potentially causing gradient conflicts. Meanwhile, standard rollout-level reinforcement learning overlooks the heterogeneity of POI decisions, thereby introducing noisy credit signals. To address this challenge, we propose MobiWeaver, a hierarchical multi-agent framework for human mobility generation. MobiWeaver decomposes generation into a city-agnostic planner that predicts coarse itineraries and a tool-augmented searcher that grounds these itineraries to concrete trajectories. To stabilize training, we further introduce Tool-Anchored Credit Policy Optimization (TACPO). TACPO localizes POI-related action tokens and converts rollout-level adva

---

### [47] SALTQ: Saliency-Allocated Low-Bit Trainability for Quantized LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.24385
**作者**: Jingze Ge, Yun Liu, Wanqi Dong, Xue Geng
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning for deployment below 4 bits should directly produce a uniform low-bit weight-only checkpoint of integer codes and per-group quantization parameters, without an adapter branch or FP16 columns. We propose SALTQ, which allocates trainability by saliency within the deployed representation. A second-order analysis of the task loss shows that the columns where rounding costs the most loss are also those where a fine-tuning update moves the output the most, namely the few input columns with the largest activation energy, so that repairing the quantization error and adapting to the task can share one set of trainable columns. SALTQ makes these salient columns fully trainable at the deployment bit-width. In every other quantization group it trains only the zero-point, whose gradient pools within the group and is therefore almost free, whereas training the scales or the integer codes would require the full weight gradient. A channel permutation gathers the salient columns into comple

---

### [48] Crossing the Margin Cliff: Toward Relearn-Robust LLM Unlearning via Margin Calibration

**链接**: https://arxiv.org/abs/2607.27836
**作者**: Xiangyu Yin, Jiaxu Liu, Zhen Chen, Chih-Hong Cheng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] Team Navigator: An LLM-powered Facilitator for Group Deliberation in Multidisciplinary Team Meetings

**链接**: https://arxiv.org/abs/2612.12369
**作者**: Yueqing Xuan, Kacper Sokol, Danula Hettiachchi
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [50] VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents

**链接**: https://arxiv.org/abs/2612.23724
**作者**: Zenan Li, Ziran Yang, Mike He, Zhaoyu Li, Aarti Gupta, Kaiyu Yang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validat

---

### [51] Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports

**链接**: https://arxiv.org/abs/2610.20417
**作者**: Jiahong Qian, Mingzhe Du, Jiayu Qian, Moming Duan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [52] Activation-Steered Personas in Task-Oriented LLM Agent Simulations

**链接**: https://arxiv.org/abs/2612.25072
**作者**: Maryam Shoaeinaeini, Bernardo Rodrigues, Adib Mosharrof, A.B. Siddique, Brent Harrison
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly used to simulate user and system behavior in task-oriented dialogue (TOD), yet personality control remains largely prompt-based, making trait expression hard to regulate across turns. We investigate activation steering as an inference-time mechanism for inducing and adapting personality in TOD simulation. User-side steering (US) applies fixed Big Five trait-pole vectors with scalar coefficients to generate users of varying trait intensity, while system-side adaptive steering (SA) predicts per-turn coefficients from context to adapt the system agent. We evaluate four conditions (Baseline, SA, US, US+SA) on the Schema-Guided Dialogue benchmark across Restaurants and Movies, using Qwen2.5-7B-Instruct as the primary model and Llama-3.1-8B-Instruct for robustness. Activation-level personality control affects TOD behavior, but its benefits depend on domain, trait observability, and steering strength. SA improves task metrics slightly, with larger gains 

---

### [53] CIFR: Reinforcing Persona Robustness and Fidelity

**链接**: https://arxiv.org/abs/2612.23695
**作者**: Rui Xu, Yinghui Xu, Libo Wu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Persona prompting, which instructs a large language model (LLM) to answer as a person with a given identity, systematically distorts model behaviour. An irrelevant identity leaks stereotypes into unrelated reasoning, while a relevant identity is often ignored. Prompt-based debiasing is repeatedly shown ineffective, and inference-time methods flatten all persona behaviour, erasing legitimate personalization along with the leak. We argue that the reason is a tension between the requirements themselves: a persona model owes an expertise advantage to a matching identity, robustness to irrelevant attributes, and fidelity to graded ones, yet any procedure that makes a model ignore an identity also erases the expertise signal that makes personas useful. We propose CIFR, a reinforcement-learning method that operationalizes these desiderata as a reward. For each item, CIFR rolls out neutral, irrelevant, and relevant personas, then penalizes decision shift under the irrelevant persona (counterfa

---

### [54] From Stateless to Situated: Building a Psychological World for LLM-Based Agents

**链接**: https://arxiv.org/abs/2603.25031
**作者**: Boning Zhao, Clover Hu, Xinnuo Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Client-Side Measurement of Free-Tier LLM Inference: Server-Side TTFT Tails and Reasoning Overhead across Three Providers

**链接**: https://arxiv.org/abs/2612.22965
**作者**: Feilian Huang (Independent Researcher)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> From 6,604 client-side probe samples (2026-09-25 to 2026-09-29, one request per provider every 3 minutes; Groq gpt-oss-20b, Gemini flash-lite, Mistral ministral-3b) we report a three-way 429 forensics result. Groq's 36.2% refusal rate is our own 200k/day token-quota exhaustion: the probe oversubscribed its token budget 1.52x (631.3 tokens/request = ~317 requests/day vs 480/day cadence). Gemini's 23.6% refusals are free-tier request-quota exhaustion, episodic by day; the probe's ~480 requests/day cannot exhaust the 500/day limit alone, and per-day cumulative analysis mathematically requires a co-consumer, matching other experiments' logs. Mistral's single 429 is genuine provider-side backend_out_of_capacity. A fourth phenomenon is genuinely provider-side: on 09-28 Gemini returned 107 HTTP 5xx, 11 timeouts, 71 slow samples with zero 429s, a 5xx storm peaking 06:00-09:00 PDT, then a slow-tail episode peaking 11:00-14:00 PDT. This forces an explicit retraction: our earlier headline that Ge

---

### [56] Before You Interpret the Profile: Validity Scaling for LLM Metacognitive Self-Report

**链接**: https://arxiv.org/abs/2604.17707
**作者**: Jon-Paul Cacioli
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [57] Quantifying the Sources of Instability in LLM-Based Stance Analysis of Public Discourse

**链接**: https://arxiv.org/abs/2607.10846
**作者**: Bo Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] Quantum Range Query for Spatial--Temporal--Semantic Trajectory Data with LLM-Enriched Place Summaries

**链接**: https://arxiv.org/abs/2612.23792
**作者**: Hao Li, Zhihang Liu, Jinlin Wu, and Xiao Huang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficient range querying is fundamental to large-scale trajectory data analysis, yet classical spatial indexes remain constrained by the cost of identifying and retrieving matching records. Emerging quantum algorithms offer new opportunities for accelerating data retrieval, but their application to multidimensional spatial--temporal--semantic trajectory data remains underexplored. This paper introduces Quantum Range Query (QRQ), a hybrid quantum--classical framework that integrates classical spatial indexing with quantum search and LLM-enriched place semantics. QRQ extends three established index structures, namely KD-tree, packed R-tree, and TB-tree, by combining classical geometric pruning with quantum random-access memory (QRAM) and amplitude amplification to prepare matching records in quantum superposition. An additional semantic layer incorporates hierarchical place categories and LLM-generated place summaries to support spatial--temporal--semantic retrieval. Experiments on four 

---

### [59] Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked

**链接**: https://arxiv.org/abs/2612.16607
**作者**: Feng Wei
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [60] Modular Representation Steering for Multi-Attribute LLM Alignment

**链接**: https://arxiv.org/abs/2612.24285
**作者**: Chaojian Shi, Renhong Huang, Xulan Qiu, Jiawei Zhou, Yunsong Zhou
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Aligning large language models (LLMs) with multiple behavioral objectives from a certain corpus remains challenging, as joint optimization of attributes often leads to interference and trade-offs. While recent representation steering methods enable lightweight control over individual behaviors through hidden-state interventions, their composability for multi-attribute alignment remains underexplored. We present POLAR (Poly-attribute Alignment via modular Representation steering), a modular framework that composes independently trained alignment interventions within a frozen LLM. To mitigate conflicts between steering modules, we introduce calibrated and compatibility-aware intervention composition in hidden-state space. Experiments across heterogeneous alignment attributes show that POLAR achieves the best overall trade-off, with a 37.4% improvement in average rank over the strongest multi-attribute baseline while preserving response quality and controllability. The code and data will 

---

### [61] PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection

**链接**: https://arxiv.org/abs/2612.23078
**作者**: Yichen Sun, Tailun Chen, Yan Wang, Liheng Zheng, Qirui Liu, Bingyu Zhu 等 (10 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have demonstrated remarkable capabilities, yet are vulnerable to generating harmful content, particularly when exposed to implicit malicious prompts that leverage seemingly innocuous terms with risk background knowledge. Existing guardrail approaches primarily focus on explicit harmful content but struggle with these implicit threats. We introduce the concept of Contextual Implicit Harmful Prompts and present ImplicitHarmBench, a novel benchmark of 10K prompts derived from 200 background events across 9 malicious categories that test guardrails' ability to detect implicit malice. Through causal analysis, we identify confounding factors in conventional guardrail approaches and propose PreGuard, a novel framework that incorporates external structured knowledge and reasoning paths as instrumental variables to overcome these limitations. PreGuard extracts entities from input prompts, retrieves associated background knowledge, and employs logical reasoning to as

---

### [62] LLM Judges as Raters: A Pre-Registered Audit of Severity, Halo, Reliability, and Version Instability in LLM Essay Scoring on Public Corpora

**链接**: https://arxiv.org/abs/2608.29517
**作者**: Veerendra Kumar Sunkavalli
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] From Search to Policy: Thompson Sampling Trees for Robust LLM Code Refinement

**链接**: https://arxiv.org/abs/2510.06878
**作者**: Daria Ozerova, Ekaterina Trofimova
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [64] CoRE: An Agentic Framework for Relational Schema Evolution

**链接**: https://arxiv.org/abs/2612.23517
**作者**: Runze Li, Hanchen Wang, Ying Zhang, Wenjie Zhang
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a new table arrives at a relational database (RDB), the system must determine whether to insert its rows into an existing relation, extend that relation with new attributes, or create a new relation. Schema correspondences can suggest related columns, but do not determine the role of the incoming rows or the structural changes needed to accommodate them. We formulate this task as incoming-table-driven RDB evolution and present CoRE, a hybrid agentic framework combining semantic profiling and relational candidate selection with joint database-level evolution reasoning. CoRE compiles the inferred transformation into an explicit proposal and assesses a before-and-after preview through deterministic structural checks and large language model (LLM)-based semantic plausibility assessment. Across 1,100 controlled cases spanning four database benchmarks, CoRE achieves the highest decision macro-F1, target-table accuracy, and proposal F1 among the evaluated methods, exceeding a single-shot

---

### [65] More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

**链接**: https://arxiv.org/abs/2612.24280
**作者**: Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin 等 (7 人)
**来源**: cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, and each added agent repeats every shared fact once more, so shared facts gain weight as the system grows; scripted confederates confirm that repeating shared facts lowers accuracy while repeating a hidden fact raises it. Existing remedies decide what to say from the sender's side, without seeing who holds what. We introduce a back-channel that makes holdings visible, so that each fact reaches the decision once: agents broadcast 8-byte fingerprints of their facts and relay only what some recipien

---

### [66] Criterion-Level LLM Judging Improves Human Alignment in Enterprise Evaluation

**链接**: https://arxiv.org/abs/2612.24087
**作者**: Adam Niedzia{\l}kowski, Patryk Skalski, Bartosz Zi\'o{\l}ko, Konrad Wadas, Damian Jaglowski, Jakub Zawadzki 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For enterprises to adopt LLMs, repeatable and explainable evaluation is critical. We study LLM-as-a-judge evaluation with binary criteria, and compare four mechanisms by which a judge can score the same checklist: Aggregated-Score, Aggregated-Count, Batched and Per-Criterion. All four are run against the same frozen answers on an anonymized proprietary dataset from Ocado production quality gate (63 question-answer pairs, 182 Subject Matter Expert (SME)-authored criteria), with 100 runs per mechanism and two judges from different providers, Gemini and Sonnet.

---

### [67] SEA: Stateful Execution Environment for Conversational Big Data Analytics

**链接**: https://arxiv.org/abs/2612.24641
**作者**: Rohit Kumar, Ajay Anil Kumar
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly applied to data analytics, but existing systems often treat each user request independently, leading to inefficiency and fragmented multi-turn interactions. We argue that effective agents must operate within environments that encode the inherent structure of the domain. In the case of conversational big data analytics, this structure follows a predictable workflow - from data discovery to subsetting, analysis, and presentation. This reframes the agent's role from complex, open-ended planning to a more tractable task: strategically selecting where to resume a structured process to maximize state reuse. To this end, we introduce the Stateful Execution Environment (SEA), a framework that models this workflow as a directed acyclic graph and separates high-latency data subsetting from low-latency insight generation. A dual-representation state model enables the LLM-based planner to reason over lightweight symbolic summaries while execution 

---

### [68] PACE-LM: Calibrating Confidence In Cloud Incident Diagnosis By LLM Agents

**链接**: https://arxiv.org/abs/2309.05833
**作者**: Dylan Zhang, Xuchao Zhang, Chetan Bansal, Pedro Las-Casas, Rodrigo Fonseca, Saravan Rajmohan
**来源**: cs.CL cs.AI cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [69] Retry Safety in LLM Agents: Do Models Use or Misuse Idempotency Keys and Record Lookups?

**链接**: https://arxiv.org/abs/2612.22975
**作者**: Boao Dong
**来源**: cs.DC cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a side-effecting tool call fails with an unknown outcome, a blind retry can duplicate the effect, while never retrying leaves the work undone. We ask whether LLM agents use three levers an API can offer: a lookup that shows whether the operation happened, an optional idempotency key, and the error message. SafeRetry-Bench pairs fault and control variants of 30 tasks over three backend semantics, and varies whether the lookup shows the record itself or only an aggregate such as a count. Across 6,840 runs of six agent configurations, agents with a record lookup rarely duplicated (0-7% of fault runs with a vague error and no key). With only an aggregate, every agent got worse: some resent (up to 70% unsafe), others stopped (up to 82%), and 95% of the runs that duplicated ended with a success report. The other two levers did not close this gap: error messages traded duplicates for stops, and in exploratory analysis the key helped only agents that sent it with the first write, while th

---

### [70] Moral Competence Before Moral Content: Why LLM Agents Lack the Prerequisites for Coherent Alignment

**链接**: https://arxiv.org/abs/2609.05036
**作者**: Arno Libert, Derck W.E. Prinzhorn, Daan R. Henselmans
**来源**: cs.AI cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] Asymmetric 2D Transform-Coding Autoencoders for Low-Compute LLM Weight Compression

**链接**: https://arxiv.org/abs/2612.23087
**作者**: Harsh Kumar
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Compressing the weights of Large Language Models (LLMs) with learned autoencoders promises a single tiny shared codec instead of per-layer codebooks or heavy matrix factorizations. However, we identify two barriers that limit naive weight autoencoders: (1) continuous dimensionality-reducing bottlenecks (2x latent reduction in FP16) hit an information-theoretic approx 3.01 dB Signal-to-Noise Ratio (SNR) ceiling because trained LLM weight tiles are locally near-white rather than low-pass like natural images; and (2) standard Conv2d/ConvTranspose2d codecs require hundreds of multiply-accumulate operations (MACs) per reconstructed weight, making dequantization far costlier than microscaling formats such as MXFP6. We propose 2D-TCAE (2D Transform-Coding Autoencoder), an asymmetric single-codec architecture shared across all target linear layers of an LLM. Offline, a depthwise-separable 2D Conv encoder (98.5 MACs/weight) predicts residual outlier-smoothing corrections around an orthogonal 4x

---

### [72] AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout

**链接**: https://arxiv.org/abs/2612.24915
**作者**: Tianrun Gou, Qingyao Yang, Vincent Xu, Charles Chen, Kevin Li, Bei Yu 等 (8 人)
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Binary verification gives no credit for repairing a broken connection if another remains open. Nominal simulation can miss failures under device mismatch. We introduce AMS-LayoutBench, a benchmark for language model agents on 18 fixed analog and mixed-signal netlists in SKY130. We score design rule compliance at individual locations and connectivity on the extracted circuit graph. In controlled tests on all 18 netlists, reconnecting a gate raised the connectivity score in 98.6% of cases where other connections remained open. For layouts that pass physical verification, paired simulations isolate the effect of spatial gradients at fixed local mismatch. Across 216 attempts by four agents, 39 of the 77 layouts that passed without mismatch also passed under mismatch. Even with three attempts per circuit, each agent solved at least one third fewer circuits under mismatch.

---

### [73] Understanding LLM Failures in Cyberbullying Detection and Participant-Role Classification

**链接**: https://arxiv.org/abs/2612.23378
**作者**: Layla Payton, Manuel Sandoval, Sam Kramer, Juan Rosendo, Satyaki Sikdar, Yasin Silva 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliable cyberbullying analysis requires not only detecting harmful interactions but also identifying each participant's role. We evaluate large language models (LLMs) on these tasks by comparing model-generated annotations with human annotations of Instagram conversations under a multi-role classification scheme. Our accountability-oriented evaluation combines quantitative mismatch analysis, qualitative failure analysis, model-reported certainty, and prompting interventions. We organize recurrent errors into four mechanisms: pragmatic and social-meaning failure, surface-language interpretation failure, conversational and role-reasoning failure, and contextual decision errors. These errors indicate that toxic or negative language alone does not reliably determine interactional roles, particularly when distinguishing bullies from aggressive defenders or reasoning about multiparty and external incidents. The models also frequently express high certainty when assigning incorrect roles, ra

---

### [74] LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering Design

**链接**: https://arxiv.org/abs/2612.23474
**作者**: Amir Behbahanian, Kyungjin Moon
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model agents can now drive engineering software, but they often stop short of a finished design, repeat failed steps or need a person to close the loop. We built Pallas14, an environment in which an agent drives five engineering programs (KiCad, ngspice, FreeCAD, Elmer and openEMS) through the Model Context Protocol, and tested two ideas. The first is experience kept with each tool: rules and write-ups that the agent records after each run and reads before the next. After the agent built 15 training boards, it built 15 unseen boards twice each, with and without this experience. With experience, 16 of 30 runs passed every required check, against 8 of 30 without (paired two-sided exact Wilcoxon test, p = 0.035). Experience removed most design rule violations, but not the unconnected pads that the agent's own check could not see. The second idea is passing design files directly between the programs. One request took a regulator board through all five programs with no person betwe

---

### [75] Why Formal Monitors Fail: Attack Distribution Entropy as a Coverage Bound for LTL-Based LLM Agent Safety

**链接**: https://arxiv.org/abs/2608.01388
**作者**: Ruiyang Zhang
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] Defense-in-Depth at the Perception-Reasoning Interface of LLM-Centric Agentic UAV Swarms

**链接**: https://arxiv.org/abs/2610.03319
**作者**: Mohammadhossein Homaei, Yousef Emami, Sajad Homayoun, Rahim Taheri, Hao Zhou, Miguel Gutierrez Gaitan 等 (7 人)
**来源**: cs.CR cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [77] Adaptive Execution for Out-of-Core LLM Inference

**链接**: https://arxiv.org/abs/2612.22987
**作者**: Jiawei Luo, Di Wu, Simon Dobson, Blesson Varghese
**来源**: cs.PF cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Out-of-core LLM inference enables a single compute platform to run an LLM whose weights exceed its available memory by loading weights from storage during inference. However, repeated weight loading can stall computation and slow down inference. Existing systems mitigate this limitation through three strategies: reducing weight I/O, overlapping weight loading with computation, and loading weights in parallel. We uncover a previously overlooked source of performance variation: the choice and configuration of these strategies (the execution plan) must account for the LLM, device, and changing runtime conditions; otherwise, inference may see little speedup or even become slower. We present AdapLLM, which coordinates the three strategies through a novel layer-wise asynchronous weight-loading framework, deployment-aware planning, and runtime execution adaptation. Across 16 LLM--device combinations, AdapLLM outperforms all evaluated baselines, achieving up to 2.58x speedup over default llama

---

### [78] SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents

**链接**: https://arxiv.org/abs/2612.12436
**作者**: Qiang Yu, Chuanyi Liu
**来源**: cs.CR cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [79] SpeCo: Unifying Draft Model Training for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.23918
**作者**: Peixiang Tan, Shuang Li, Runping Chen, Shuai Yuan, Jihuan Li, Yiran Xiong 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL). However, newly released target models require standalone drafter training, while policy updates during RL may rapidly degrade fixed drafters. We introduce SpeCo, a unified framework supporting both standalone pre-training and online co-training alongside iteratively updated RL policies. For standalone training, SpeCo decouples target feature generation from drafter optimization via asynchronous execution and reference-based delivery. For online co-training, SpeCo reuses rollout responses and captures target features during existing old-policy computations, eliminating redundant forward passes. Furthermore, acceptance-guided control and coordinated weight publication minimize adaptation overhead across synchronous and asynchronous RL, while Bubble Time overlaps drafter updates with rollout idle windows. By reusing RL computation and hiding adaptation

---

### [80] Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation

**链接**: https://arxiv.org/abs/2612.23106
**作者**: Samrudh Vandakudari, Pranav Aggarwal
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM threat-modelling tools are usually scored by coverage: the fraction of an expert's threat list that the model reproduces, as decided by an LLM judge. Coverage cannot tell a threat model written for this system from one that would fit any system. We add three cheap controls to an existing benchmark, ACSE-Eval: a swap test, which scores each output against a different system's expert list; a fixed checklist of 20 generic STRIDE cloud threats, scored like a model; and two model-free component templates that attach canned threats to the system's own components. Lenient coverage, our approximation of common practice, does not reliably separate the checklist from nine frontier and open-weight models: one judge ranks it first of ten, another eighth. Under a strict, component-aware judge, validated on near-miss decoys and in moderate agreement with adjudicated human labels (kappa 0.44-0.57), every model's swap-discounted specificity beats the checklist's by +0.43 to +0.68 on 20 pilot syste

---

### [81] CSPO: Hidden-State Cloud Geometry for Semi-Supervised Preference Optimization in LLM Reasoning

**链接**: https://arxiv.org/abs/2608.01014
**作者**: Yuzhou Liu, Xiyang Hu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [82] EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations for LLM Agents

**链接**: https://arxiv.org/abs/2612.17597
**作者**: Hyesung Jeon, Horia Margarit, Khushi Gupta, Jinwon Lee, Jae-Joon Kim
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [83] Human-LLM Workflows in Knowledge Engineering: Patterns, Design Dimensions and Opportunities

**链接**: https://arxiv.org/abs/2612.23005
**作者**: Lise Stork, Yihang Zhao, Antonio De Santis, David Corsar, Alexis Ellis, Arpita Gado 等 (10 人)
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge Engineering (KE) requires knowledge engineers and subject matter experts (SMEs) to collaborate effectively to translate human expertise into formal semantic representations, a process that is difficult, time-consuming, and costly. Hybrid workflows that integrate large language models (LLMs) with human expertise aim to combine the complementary strengths of each: seeking to enhance reliability while improving scalability. Fully realising this potential, however, requires a more systematic consideration of how work is decomposed, allocated, and coordinated across human and LLM agents. This paper examines hybrid human-LLM workflows through the lens of crowdsourcing and human-AI interaction research, two fields that have studied these questions extensively. We derive design dimensions and operationalise them as a coding scheme for annotating hybrid KE workflow papers. Our analysis of 25 papers reveals that in current practice, workflows are predominantly sequential pipelines orga

---

### [84] What Does an LLM Know about a Corgi? Discovering Interpretable Visual Properties through Self-Guided Counterexample Reasoning

**链接**: https://arxiv.org/abs/2612.23368
**作者**: Jihyeon Je, William Wells Speiser, Hsueh-Ti Derek Liu, Jiajun Wu, Leonidas Guibas, R. Kenny Jones 等 (7 人)
**来源**: cs.CV cs.AI cs.GR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The classical view defines a concept by a set of properties that together determine class membership. For instance, to distinguish a corgi from other types of dogs, a person might check that "its legs are short" or "its body is elongated". We investigate whether LLMs can discover class-defining property sets from a text description. A property set can fail to define a class by either being too permissive or too restrictive. Thus, our approach iteratively asks an LLM to propose counterexamples that expose missing or overly restrictive properties. A non-member that satisfies the set indicates a new property should be added, while a valid member that violates a property indicates that the property should be relaxed. We direct the LLM to express each property in a predicate logic DSL, so we can simplify the set and identify logical issues (e.g. contradictions). On visual concepts from four domains we show that our algorithm produces human-interpretable properties that determine class membe

---

### [85] Initializing Kolmogorov-Arnold Networks by Weight-Space Programming

**链接**: https://arxiv.org/abs/2612.23884
**作者**: Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki and Takashi Sano
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Kolmogorov-Arnold Networks (KANs) learn a univariate function on every edge, and where their training ends depends strongly on where it starts. Rigas et al.\ showed this dependence and improved training by choosing the scale of the initial weights, which they linked to a well-conditioned neural tangent kernel (NTK). A scale, however, carries no information about the target, so every random start must still find the univariate pieces the target is made of. We instead initialize KANs by weight-space programming (WSP): a large language model (LLM) sees 40 samples of the target and writes all KAN weights in one reply, without tools or gradients, and standard training starts from these weights. In exploratory experiments on 57 random compositions generated for this study, with 100 training points, WSP initialization makes KAN training more reliable. Under L-BFGS, 2\% of written runs end above half the error of a constant predictor, against 10\% from the \texttt{pykan} default and 13--27\% f

---

### [86] CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

**链接**: https://arxiv.org/abs/2612.24625
**作者**: Enhao Huang, Kaichun Hu, Yiming Li, Mengze Hong, Di Jiang, Wangze Ni 等 (8 人)
**来源**: cs.AI cs.DB
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption breaks whenever the evidence only partially orders the versions (a fact recorded late, an unverified report, an undated statement) or when a fact depends on another that has since changed; the memory then returns a confident but unsupported answer. To address this issue, we propose CertMem, a memory that answers with certain answers, a notion from the theory of inconsistent databases. Specifically, CertMem stores what an LLM extracts from each session as versions under key constraints, dependency rules and deletions, orders them by a partial priority derived from source and

---

### [87] AnalogTriage: Repair-Routing Orchestration for Analog Circuit Generation with LLM Agents

**链接**: https://arxiv.org/abs/2612.23942
**作者**: Yundeng Li, Yuxin Zhao, Zhiqin Zhang, Zhuoyi Lin, Zhiguang Cao
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural-language analog-circuit generation must choose both a valid topology and continuous device values, yet simulator-based functional checkers often return only sparse verdicts. Domain-specific analog-design agents, including AnalogCoder-Pro, combine simulator feedback with generative and optimization loops. General-purpose frontier coding agents such as Claude Code and Codex provide broad tool use without analog-specific diagnostics. Across both classes, simulator feedback drives iteration without a checker-aligned policy for choosing numerical repair, localized netlist editing, or broader topology repair. We present AnalogTriage, a checker-aligned repair-routing framework for orchestrating agentic analog-circuit generation. Its verified numerical-repair path searches continuous device values at fixed topology and accepts a repair only after the official checker re-evaluates the materialized circuit. For validated device-level families, checker-aligned generated probing (ProbGen) 

---

### [88] Controlled Knowledge Engineering for Taxonomy Induction with Tool-Grounded LLM Agents and Runtime-Adaptive Policies

**链接**: https://arxiv.org/abs/2611.13966
**作者**: Jonas Limniatis, Bennet Schaarmann, Georg Reuber, Robert Stahlbock
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] Mixture-of-Quants: Hosting High-Precision LLMs at Low-Precision Memory Bandwidth

**链接**: https://arxiv.org/abs/2612.23031
**作者**: Junade Ali and Chris Hicks
**来源**: cs.DC cs.LG cs.PF
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Serving a Large Language Model (LLM) to a single user is bound by memory bandwidth: every generated token requires the entire weight set to be read from memory. Quantising weights to 4 bits halves the traffic of an 8-bit model but measurably degrades reasoning. We propose Mixture-of-Quants (MoQ), which exploits the observation that at each decode step the difference between the 4-bit model's two highest token probabilities indicates whether the 8-bit weights would produce a different output. By default, MoQ decodes each new token at 4 bits. Only when the top-2 softmax margin falls below a threshold is the token recomputed from the 8-bit weights. The 8-bit weights are stored as the 4-bit plane plus a 4-bit residual, so the store is the same size as an 8-bit model but only 4 bits per weight are read on the majority of tokens. Across three 27B-31B parameter architectures and $\approx$300,000 scored positions, the margin predicts 4-bit/8-bit disagreement with AUROC of 0.93-0.95, catching 8

---

### [90] When to Write, Revise, and Retire: Asset Lifecycle Management for LLM Agents

**链接**: https://arxiv.org/abs/2612.08291
**作者**: Yang Zhou, Chao Feng, Can Jin, Zihan Dong, Shiyu Zhao, Yuhan Xia 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [91] CompliBench: Benchmarking LLM Judges for Compliance Violation Detection in Dialogue Systems

**链接**: https://arxiv.org/abs/2604.12312
**作者**: Jingbo Yang, Guanyu Yao, Bairu Hou, Xinghan Yang, Nikolai Glushnev, Iwona Bialynicka-Birula 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] ReSight: Agentic Tracking for Referring Video Object Segmentation

**链接**: https://arxiv.org/abs/2612.25148
**作者**: Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receiv

---

### [93] From Natural-Language Questions to Auditable Packet Evidence with an Agentic LLM

**链接**: https://arxiv.org/abs/2612.24427
**作者**: Carlota de la Vega-Soriano, Irene Gos\'alvez-White, Roberto Mag\'an-Carri\'on and Pedro Garc\'ia-Teodoro
**来源**: cs.NI cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Interpreting packet captures involves manually selecting protocol views, inspecting fields, and correlating packets, a process that becomes increasingly impractical as alert volumes grow. We present an on-premises agentic pipeline that translates natural-language analysis intents into actionable insights, grounded in auditable packet-level evidence. An analyst submits a query through a chat interface, where an agent orchestrator directs a locally hosted LLM to invoke Model Context Protocol (MCP) tools and follow a skill that specifies how to locate the capture and select relevant views. The tools apply predefined, protocol-specific Wireshark display filters, preventing the model from generating filters or accessing raw packet bytes, while the server independently logs every tool invocation, decoupled from the model's textual output. In an evaluation comprising five questions about an Nmap scan capture, the model selected the expected views in all cases, producing three correct answers,

---

### [94] When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces

**链接**: https://arxiv.org/abs/2612.23685
**作者**: Chaitanya Anne, Deepthi Sai Anantaneni, Satya Chalavadi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Debugging an LLM agent means reading traces that hold personal data, and the redaction pipeline decides what the debugger can still see. We compare ten redaction views of agent traces on diagnosis and privacy, using a synthetic support-agent testbed, a trained probe, four LLM judges, Microsoft Presidio, and identity mistakes made by real LLM agents. Identity faults survive redaction only if the view keeps the comparison that defines them. Typed placeholders (<EMAIL>) hid 94-100% of injected identity faults from three judges and all natural identity mistakes in a prespecified held-out study (0 of 79 named, against 35 on full traces). Numbered placeholders (<EMAIL_1>) kept the injected faults but only 15 of the 79 natural ones, because agents told customers apart by partial identifiers ("phone ends in 5349") that placeholders sever. Our main contribution, derived tokens that tie such a fragment to the token of its full value (<PHONE_2.last4>), raised this to 27 of 79 (prespecified primar

---

### [95] From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics

**链接**: https://arxiv.org/abs/2612.25066
**作者**: Max Rizzuto, Dinah Rabe, Khoa Lam, Benjamin Lange, and Shea Brown
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Third-party AI assurance has been the subject of many recent proposals and initiatives as AI system behavior has come under increasing public and legal scrutiny. Many evaluations that are the subject of assurance rely on an LLM-as-a-judge because the volume and complexity of AI outputs make full human review infeasible. LLM judges can misclassify outputs, but existing evaluations commonly report the judge's raw pass rates with a confidence interval that treats the judge as error-free. That raw rate is biased in a direction that is unknown without calibration, and the confidence interval omits the uncertainty in estimating the judge's error rates, which dominate uncertainty when calibration data are scarce. The resulting metric is evidence about the judge as much as about the system under evaluation and is not suitable evidence for assurance conclusions about system behavior. We restate an established correction for this biased estimator and show its consequences for assurance practice 

---

### [96] When Evaluators of AI Agents Disagree: An Empirical Study of Native Scoring, LLM Judges, and Commit-Boundary Checks on tau2-bench

**链接**: https://arxiv.org/abs/2611.14581
**作者**: Sungbin Im
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [97] Pareto Frontier of LLM Test-Time Compute: Adaptive Rollouts and Voting Under Token Budgets

**链接**: https://arxiv.org/abs/2612.23018
**作者**: Zhenyu Wang, Xiaozhi Zhu, Yifan Hu
**来源**: cs.PF cs.CL cs.LG math.OC stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models improve test-time accuracy by generating multiple rollouts and aggregating these answers. As generating additional rollouts consumes more tokens, test-time compute faces a fundamental cost-accuracy trade-off, naturally raising the question: given a fixed token budget, how to allocate the budget to maximize accuracy? Existing approaches typically adapt the number of rollouts for each query while keeping the voting rule fixed, i.e., the rule used to aggregate the generated rollouts into a final answer. As different voting rules can favor different queries and induce different accuracy ceilings, we show that the voting rule itself should also adapt across queries. In particular, commonly used fixed voting rules such as self-consistency and best-of-$n$ are special cases of a unified Boltzmann-weighted vote family, parameterized by a scalar $\tau \geq 0$. We therefore formulate an adaptive query-dependent choice of jointly the number of rollouts and the voting rule und

---

### [98] RHyVE: Competence-Aware Verification and Phase-Aware Deployment for LLM-Generated Reward Hypotheses

**链接**: https://arxiv.org/abs/2604.28056
**作者**: Feiyu Wu, Xu Zheng, Zhuocheng Wang, Yi ming Dai, Hui Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [99] WonderEcon: An Interactive LLM-Agent System for Simulating Economies

**链接**: https://arxiv.org/abs/2612.24956
**作者**: Jing Qian, Boyu Liu, Wenyuan Gu, Hang Ruan, Cheng Huo, Junjie Yang 等 (9 人)
**来源**: physics.soc-ph cs.AI econ.GN q-fin.EC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How an economic shock propagates through the heterogeneous decisions of diverse economic roles and emerges as aggregate fluctuations is a central question in economics. Traditional agent-based models hard-code behavioral rules and cannot read language, while recent LLM-agent simulations often omit explicit belief formation, endogenous price formation, or mechanism-grounded state transitions, and rarely let a human step into the loop. We present WonderEcon, a configurable, LLM-driven yet economic-rule-grounded multi-agent simulation system in which households, firms, commercial banks, a central bank, and a government interact across five markets, forming a self-consistent macroeconomic loop. Every agent decides through a four-step natural-language pipeline, reading real news alongside structured data, with every step observable. A player mode, with dedicated scene and character modeling, lets a human take over one household agent, yielding a counterfactual comparison and the Economic Pe

---

### [100] Why LLM Unlearning Is Fragile? A Curvature Perspective and Low-Curvature Unlearning

**链接**: https://arxiv.org/abs/2605.11685
**作者**: Zeguan Xiao, Xuanzhe Xu, Yun Chen, Yong Wang, Jian Yang, Yanqing Hu 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [101] Concurrent Criterion Validation of a Validity Screen for LLM Confidence Signals via Selective Prediction

**链接**: https://arxiv.org/abs/2604.17716
**作者**: Jon-Paul Cacioli
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [102] EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback

**链接**: https://arxiv.org/abs/2612.24603
**作者**: Junyi Bian, Chenghao Yang, Haipang Wu, Qiang Wang, Jitao Sang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework that compresses black-box LLM capabilities into a compact 0.8B student by reusing the same sparse feedback across evolution, distillation, and reinforcement learning. In Stage 1 (Evolve), sparse feedback drives a black-box LLM (deepseek-v4.1-flash) to evolve a deduplicated portfolio of 22 strategy teachers that annotate 9,500 unlabeled contexts (D_U). In Stage 2 (Distill), we train a Qwen3.5-0.8B student on per-teacher hard pseudo-label streams rather than small-dev calibrated soft targets while isolating held-out gold labels from SFT. In Stage 3 (Reinforce), we apply few-shot RL on held-out gold feedback anchored by forward KL on D_U toward smoothed multi-teacher votes (optionally blended with unlabeled self-ens

---

### [103] Scraping with Jev: hybrid web extraction with structured decisions

**链接**: https://arxiv.org/abs/2612.23053
**作者**: Harshee Jignesh Shah, Vaibhav Mishra, and Jiya Jignesh Shah
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A growing fraction of production data pipelines, retrieval systems, and language-model agents depend on structured information extracted from the public web. The dominant implementation calls a large language model (LLM) once per page to produce typed records. This substitutes inference workload for parsing workload: cost scales with traffic, outputs vary across runs, and the model occasionally emits values absent from the source page. We revisit classical supervised wrapper induction and pair it with a structured decision model (Jev) whose typed quality flag is used not just as a signal but as a dispatcher: pages Jev marks "healthy" are returned by the deterministic extractor; the rest are re-extracted with an LLM. On 8,000 held-out pages across all eight SWDE verticals, the dispatched hybrid achieves mean per-page F1 of 0.709, versus 0.591 for the deterministic extractor alone and 0.556 for zero-shot gpt-4o-mini alone through the same API gateway. A hierarchical bootstrap over sites 

---

### [104] From Description to Interactive VR Scene: An LLM Agent for Authoring Immersive Experiences

**链接**: https://arxiv.org/abs/2612.23044
**作者**: Rongqian Chen, Allison Andreyev, Xuan Wang, Jianan Jiang, Bin Li, Tian Lan
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Authoring interactive immersive scenes for healthcare training and patient education today requires sustained collaboration between developers, 3D-modeling artists, and clinicians, putting immersive medical visualization out of reach for most domain experts. We present an LLM-based multi-module agent that turns a single natural-language description into a fully populated, interactive VR scene, lowering the authoring barrier from code and 3D tooling to natural language commands. A closed loop between a Python reasoning core and a Unity runtime combines a frontier-LLM planner with lightweight VLM critics grounded in three orthogonal screenshots. A separate interaction layer compiles affordances and story logic into a JSON so runtime response is LLM-free. Across fifteen diverse healthcare scenarios (45 trials), the agent recovers the correct object set in every scene at 5.1 frontier-LLM calls and 113 s per trial, and generates coherent multi-beat story lines averaging 5.0 beats per scenar

---

### [105] Learning Coordination from Drift in LLM-Based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.20517
**作者**: Sangeun Park, Guhyeon Kang, Minhae Kwon
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [106] KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU

**链接**: https://arxiv.org/abs/2612.24105
**作者**: Yuheng Si, Jiacheng Lu, Lingyi Du, Linye Lyu, Haoji Liu, Yuyue Huang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators. However, existing benchmarks provide limited insight into how effectively LLMs optimize performance-critical operators across diverse hardware platforms under a common evaluation protocol. We introduce KernelRank, a comprehensive benchmark for evaluating how LLMs optimize kernels through recursive self-improvement (RSI). Hotspot-20 covers 20 kernel optimization tasks from language, image, and video workloads with 114 test cases. We evaluate eight LLMs on an NVIDIA GPU, Zhenwu 810E, and Ascend 950PR, with 80 counted candidate evaluations per search trajectory. For each search with a valid candidate, we independently retest the fastest eligible implementation against device-local PyTorch eager. Our results reve

---

### [107] Betting on Truth: Shaping LLM Metacognitive Confidence through Game-Theoretic Incentives and Batch Contrast

**链接**: https://arxiv.org/abs/2612.23649
**作者**: Hang Gao, Dimitris N. Metaxas
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) may possess internal signals correlated with answer correctness, yet these signals are not necessarily expressed faithfully through verbalized confidence. We argue that LLM metacognition should therefore be viewed not only as an intrinsic model capability but also as an elicited behavior shaped by external rules, incentives, and interaction contexts. Motivated by this perspective, we formulate confidence elicitation as a game theoretic mechanism design problem. Building on classical proper scoring principles, we introduce a correctness enhanced Brier payoff as a training free protocol that explicitly communicates the consequences of answer correctness and confidence misreporting. Its normative optimum corresponds to answer specific truthful probability reporting for an ideal expected payoff maximizer. We further introduce Batch contrastive elicitation, which presents multiple questions jointly and provides a local reference set to compare knowledge familiar

---

### [108] Large Language Model-Assisted Adaptive Heuristic Search for Agile Earth Observation Satellite Scheduling

**链接**: https://arxiv.org/abs/2611.04458
**作者**: He Wang, Yeye Liu, Ruijie Li, Xuemei Jiang, Junyu Wu, Lining Liu Zhuoqi Man 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [109] Steering by Osmosis: LLM Behavior Can Be Implicitly Steered Through Context

**链接**: https://arxiv.org/abs/2612.14954
**作者**: Zhanzhi Lou, Xijia Lou, Yilei Jiang, Qian Wang, Hui Chen, Bryan Hooi 等 (7 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [110] Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling

**链接**: https://arxiv.org/abs/2612.24593
**作者**: Qiankun Zhong, Hiromu Yakura, Prateek Gupta, Thomas Eisenmann, Iyad Rahwan
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As artificial intelligence agents become embedded in social and organisational infrastructure, understanding how their collective behaviour emerges and whether cooperation can be sustained amid complex interactions becomes increasingly important. Human societies develop cooperative norms and behaviours through social learning, sanctioning, and communication. Building on that, we develop a theory-driven pipeline that combines an agent-based model (ABM) grounded in cultural evolutionary theory and organisational studies and LLM simulations to test how these mechanisms shape collective outcomes among artificial agents. In a common-pool resource game, ABMs identify ecological conditions that favor cooperation, while LLM simulations show that social learning and collective norm formation can support cooperation, providing mechanistic explanations for agents' normative beliefs and group behaviours beyond default behavioural tendencies of different models. We then apply the pipeline to a job-

---

### [111] RhetoriFact: Disentangling Rhetorical Invariance and Factual Discrimination in Evidence-Grounded LLM Judges

**链接**: https://arxiv.org/abs/2612.20370
**作者**: Juan Xu, Yicheng Liu, Kaitao Song
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [112] SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery

**链接**: https://arxiv.org/abs/2612.23293
**作者**: Shenyang Huang, Aissatou Diallo, Gael Gendron, Alessandro Palmas, Pierre-Luc St-Charles, Yoshua Bengio 等 (7 人)
**来源**: cs.LG cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are pre-trained on third-party data collected from sources that are difficult and costly to filter. This creates opportunities for malicious actors to influence model behavior. Prior work has shown that web-scale training datasets can be poisoned and that poisoning-induced behaviors often survive subsequent alignment training stages. Existing defenses include detecting and filtering suspicious data prior to training, or repairing compromised models through a dedicated training stage. Here, we investigate whether resilience to poisoning can instead be built directly into the pre-training process. We introduce SCoRe (Source-Conditioned Recovery), which tags pre-training documents with a source quality label, and adds a small set of benign question-answering examples where a dedicated recovery token precedes the correct answer. During pre-training, the source labels provide a signal that distinguishes high quality corpora (unlikely to be contaminated) from lower quality ones. The rec

---

### [113] ReScope-H: Breakpoint-Driven Minimal-Disruption Plan Repair for Heterogeneous Multi-Robot Collaboration

**链接**: https://arxiv.org/abs/2612.23704
**作者**: Qinglin Li, Xianqiang Zhu, Xueqin Huang, Yuechao Zang, Cheng Zhu, Sheng Zhang 等 (7 人)
**来源**: cs.RO cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Heterogeneous multi-robot teams frequently fail during long-horizon execution when local physical disturbances, such as partially closed doors, blocked single-lane corridors, or posture-dependent clearance violations, break nominal plan preconditions. Static symbolic planners ignore how doorway geometry and arm posture jointly govern traversability, whereas unconstrained LLM planners lack explicit impact boundaries and often resort to costly global replanning or prolonged trial-and-error after minor faults. We present ReScope-H, a breakpoint-driven plan repair framework that separates deterministic impact bounding from bounded LLM patch generation. ReScope-H couples symbolic preconditions with posture-dependent geometric feasibility and distinguishes confirmed failures from unverified states through bounded active observation. Once a breakpoint is confirmed, it uses the plan dependency graph to bound the causal side effects of both the failure and candidate patches, escalating from loc

---

### [114] Beyond Voting: Learning Internal Correction from Answer Competition

**链接**: https://arxiv.org/abs/2612.23653
**作者**: Xu Tang, Kun Wang, Haolang Lu, Wenbing Tao
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model is sampled repeatedly for the same question, the resulting outputs can expose a reachable target alongside a recurrent competitor. Such output variation is commonly used for post-hoc voting, verification, or reranking. A question that remains insufficiently explored is whether such output variation also reveals reusable internal answer competition that can support correction from within the model, rather than merely providing candidates for selection. In this work, we propose Mean Branch-Contrast Correction (MBCC), which contrasts a target with a competitor, computes the target-over-competitor gradient of the likelihood margin at the prompt-final post-block residual state, and aggregates these gradients across training examples into a fixed correction direction. For each held-out prompt, MBCC performs a frozen prefill-only intervention with one hooked prompt prefill and one small relative-additive update at each layer of a frozen five-layer window; the ten s

---

### [115] Bridging the Visual-to-Code Gap in Android Fault Localization via Polyglot Code Graphs

**链接**: https://arxiv.org/abs/2612.23051
**作者**: Hridya Dhulipala, Tien N. Nguyen
**来源**: cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Functional UI bugs in Android apps are difficult to localize because they manifest as incorrect GUI behavior rather than crashes or exceptions, and their root causes often span UI interactions, XML layouts, Kotlin/Java code, resource bindings, and framework callbacks. We present Raven, a framework for localizing such bugs from issue reports. It uses a vision-language model to reconstruct UI interaction sequences from reproduction steps, screenshots, or videos, and adaptively replays them on an Android emulator to ground GUI-level symptoms in runtime evidence. It then builds an execution-guided Polyglot Heterogeneous Dependency Graph (HDG) by combining parser-derived candidate dependencies, emulator execution, and validated LLM-assisted cross-artifact links among UI actions, widgets, XML layouts, resources, Kotlin/Java code, generated bindings, and lifecycle callbacks. Finally, Raven performs iterative graph-guided root-cause analysis, progressively traversing execution-grounded HDG dep

---

### [116] TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents

**链接**: https://arxiv.org/abs/2612.23755
**作者**: Dingjie Song, Yutong Dai, Kai Mei, Lichao Sun, Zeyuan Chen, Ran Xu
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly used to solve tasks in terminal environments, yet they still make frequent mistakes. These failures are a valuable learning signal, because the same kinds of errors, such as declaring success without checking the output, recur across otherwise unrelated tasks. Prior work uses such failures as feedback at inference time, fine-tunes on corrected trajectories, or synthesizes new tasks around the capability that failed. However, none of them makes the agent revisit the situation in which it erred and learn to act correctly there. We introduce TraceGym, a fully automated pipeline that turns an agent's failures into executable training environments, each placing the agent back in a situation where it made a wrong decision so that it can learn the right one. It has three stages. Failure diagnosis distills the agent's errors into failure contracts, reusable specifications of a wrong decision and its correct alternative. Environment synthesis recreates each contract 

---

### [117] OPTAgent: From Standalone Solvers to Deployment-Aware Solver Ecosystems

**链接**: https://arxiv.org/abs/2612.23020
**作者**: Hanyang Jiang, Changkun Guan, Miao Li, Danlin Li, Sikai Cheng, Pascal Van Hentenryck 等 (7 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Much of numerical optimization research develops and evaluates individual algorithms or solver components within fixed problem settings. As a result, continued advances in numerical optimization have steadily expanded the toolbox of potential solver methods, configurations, and complementary procedures. This has made it increasingly difficult to identify which method to use on a particular problem instance. Moreover, available computational resources add an important dimension to method selection and configuration, in particular when many problems must be solved in a limited amount of time using shared resources. To address this challenge, we introduce OPTAgent, an agentic policy-synthesis framework that leverages LLMs to construct method selection and configuration policies from a toolbox of optimization solvers. During offline discovery, an LLM proposes and searches a space of compact decision-tree policies that allocates a computational budget to method(s) and their configurations t

---

### [118] Cascade-Balanced Optimization: Learning to Interact with Rules for E-commerce Relevance Modeling

**链接**: https://arxiv.org/abs/2612.22992
**作者**: Xizi Luo, Xiangjiang Tang, Yifan Ma, Li Huang, Weida Zhu, Renqian Zhang 等 (7 人)
**来源**: cs.IR cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> E-commerce search relevance often depends on fine-grained domain rules, yet existing large language model approaches typically determine rule use through prompting, external retrieval, or reward design. We introduce a learned rule interaction mechanism in which the model selects applicable rules for each query-item pair from a compact index, and the environment returns their full texts for subsequent reasoning and staged decisions. The resulting structured trajectories vary substantially in both component length and decision depth, causing standard token-level objectives to implicitly couple optimization weight with token count and trajectory depth. To address this issue, we propose Cascade-Balanced Optimization (CBO), which hierarchically normalizes objectives across semantic units and active decision stages. We instantiate CBO for both supervised fine-tuning and group relative policy optimization. On an industrial benchmark containing 60K query-item pairs, our method achieves 85.83% 

---

### [119] Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving

**链接**: https://arxiv.org/abs/2612.23374
**作者**: Zhijie Qiao, Xiangzhong Ye, Kunda Yang, Jiawei Wang, Henry X. Liu
**来源**: cs.CV cs.ET
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scenario mining retrieves events of interest from large collections of multimodal autonomous vehicle (AV) driving logs. Existing methods struggle to identify and evaluate the evidence required by open-ended natural-language queries with sufficient accuracy and efficiency. To address this limitation, we present Argonaut, an evidence-aware framework for natural-language scenario mining. In Argonaut, a large language model planner identifies the evidence required by each query and selects the appropriate retrieval pathway. For queries defined by structured evidence such as actor motion and map geometry, the symbolic matching pathway translates open-ended descriptions into logical combinations of predefined atomic functions and evaluates them deterministically. For queries requiring visual evidence such as object appearance or scene context, the visual reasoning pathway uses a vision-language model to localize events directly in camera footage and link the observed actors to their 3D track

---

### [120] Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes

**链接**: https://arxiv.org/abs/2612.24258
**作者**: Rishi Ravikumar, Riza Batista-Navarro
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose a highly efficient method for sequence labelling with decoder LLMs. Inspired by System-1 decision models, it uses independent probes to decide a label for each token in parallel, directly on the KV cache. It labels text up to $63\times$ faster and trains up to $2.8\times$ faster, while matching or exceeding the accuracy of fine-tuned LLM baselines across four open-weight models and three benchmarks. Probe independence also enables early exit and training subsampling for further efficiency gains, as well as selective labelling, streaming and corrective labelling, making the method well-suited to LLM applications, including agents, where labelling must keep pace with generation at low latency and cost.

---

### [121] SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming

**链接**: https://arxiv.org/abs/2612.23759
**作者**: Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi, Jian Cao, Ping Guo
**来源**: cs.CL cs.AI cs.CE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The b

---

### [122] Do AI Reviewers Ask for More? Experiment Requests and Reviewer Follow-Up in Peer Review

**链接**: https://arxiv.org/abs/2612.23720
**作者**: Zijun Zhang, Yupei Yang, Yifan Ma, Shikui Tu
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reviews generated by large language models (LLMs) are increasingly common: a detector labels about one fifth of reviews at the International Conference on Learning Representations (ICLR) 2026 as fully AI-generated. Experiment requests are a review's costliest demand on authors, yet few studies have measured both how many experiments AI-generated reviews request and how reviewers respond once authors run them. We pair AI-generated and human-written reviews of the same paper from ICLR 2024 to 2026. An LLM extracts each experiment request and labels the authors' response; human annotators validate samples. Across 3,000 review pairs from 2026, AI-generated reviews made 1.12 more new-experiment requests per review than human-written reviews. Among AI-edited reviews, only heavily edited ones differed significantly. Four LLMs reviewing some of these papers on their own also made more requests, even under a length limit. In 2026, authors ran more experiments for AI-generated reviews, yet these

---

### [123] FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory

**链接**: https://arxiv.org/abs/2612.23709
**作者**: Ruibo Song and Ce Li and Ethan X. Fang and Junwei Lu and Zhuoran Yang and Dirk Bergemann
**来源**: cs.AI cs.CL cs.LG econ.TH
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}

---

### [124] Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.23699
**作者**: Rui Guo, Xiandong Zhao, Tiantian Han, Lu Tian
**来源**: cs.LG cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution. Despite the computational benefits of eliminating sequential drafting, the resulting one-pass design creates two structural challenges: the drafter must gather rich target context at once without excessive capture and aggregation overhead, and differentiate all mask slots without iterative feedback. In response, we present DFusion, a plug-and-play architecture that co-designs training and serving to address both bottlenecks. SSM (Sparsity-driven Source Mixing) enriches target-feature conditioning and learns sparse source mixtures, which are accumulated directly in the target forward pass to reduce serving overhead. SlotMix introduces signed per-channel slot operators at residual boundaries, enabling efficient differentiation of draft slots. In addition, DFusion can be smoot

---

### [125] Reverse-Verify-then-Forward: Building Optimal Synthetic Data for Training Small Language Models on Incremental Clinical Note Generation

**链接**: https://arxiv.org/abs/2612.24101
**作者**: Tathagata Raha, Clement Christophe, Praveenkumar Kanithi, Ronnie Rajan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training a small language model for incremental clinical note generation requires intermediate document states: partial notes reflecting what should be documented after each segment of a conversation. These do not exist in any standard dataset. We treat their generation as a pipeline engineering problem. Using five frontier language models as both generators and evaluators, we work through each design decision: which model writes the best initial notes, whether intermediates should be built forward from scratch or peeled back from the complete note, which model verifies most reliably, and how to filter for quality. This required nearly 20,000 LLM-as-judge assessments across 2,000 clinical conversations and four note templates. We validate each decision by fine-tuning a 0.6B-parameter model on the resulting synthetic data. A judge reliability analysis adapted from the Cross-Examination Framework identifies the most calibrated evaluator for driving pipeline choices. Full-scale validation

---

### [126] How Far Can Associative Learning Take a Pretrained Language Model?

**链接**: https://arxiv.org/abs/2612.23547
**作者**: Maxwell Fung and Arman Omidvar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent in-place inference-time training methods on Large Language Models (LLMs) have demonstrated improved long-context reading comprehension and basic fact recall. These inference-time training methods update the MLP's incoming weights as soon as its activations are computed, learning by strengthening associations between concepts in the text, rather than through prediction error. This raises the question: how far can associative learning take an LLM? In this work, we introduce the Hebbian Update, and investigate the extent of new capabilities LLMs can acquire by learning through it. We ran 3 experiments on Qwen2.5-1.5B to investigate this. 1) We invented 512 facts. Qwen performed associative updates as it read each complete fact. Compared to the frozen Qwen accuracy of 0%, the updated model recalled 98.4% of newly assigned facts (504 of 512), storing 32 facts at a time. But can it teach LLMs more complex, generalized behaviors beyond fact memorization? 2) We test this by inventing ne

---

### [127] An Approach to Quantifying the Impact of Artificial Intelligence on the Sciences: Perspectives from Biomedicine

**链接**: https://arxiv.org/abs/2612.23016
**作者**: Francis Simpatico and Ashia Livaudais
**来源**: cs.CY cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine learning (ML) is ubiquitous in biomedical science, yet prior evidence on its implementation relies almost entirely on manual systematic reviews that do not scale beyond a few hundred papers. We present a literature-scale audit using an LLM-based pipeline to screen 27,200 open-access biomedical papers from OpenAlex---11,736 classified as using ML---against failure modes from published leakage taxonomies. The pipeline incorporates a frequency-matched non-ML comparison arm, cross-model-family validation of classification labels, blind human review of a stratified validation set, and a sandboxed execution audit following every code-availability claim in the cohort to its source. Of 2,056 papers claiming available code, 640 (31\%) still resolve, 18 release code matching the paper's methods, and exactly one builds and executes in an isolated sandbox. Even that single paper leaves its headline result unverifiable because the released code omits the producing analysis. Yet ML papers ac

---

### [128] CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining

**链接**: https://arxiv.org/abs/2612.23219
**作者**: Gaochen Wu, Yuehan Jin, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei 等 (7 人)
**来源**: cs.LG cs.AI cs.CE cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in which they are discovered. Existing LLM-based methods either orchestrate frozen, typically proprietary LLMs in multi-agent frameworks, accumulating experience in external memory rather than in model weights, or train a single agent with reinforcement learning driven solely by sparse trajectory-level rewards, which provide only coarse credit assignment over long-horizon interactions. We propose CoCo-Alpha, a continual co-evolving framework that formulates alpha mining as a long-horizon agentic task with partially observable Markov decision processes and trains a single LLM agent through interaction with the stock markets. CoCo-Alpha lets the agent analyze and summarize its own agent-market interaction histories 

---

### [129] Akvan: An AI Worm with no Off Switch --- and No Clear Way to Find One

**链接**: https://arxiv.org/abs/2612.24445
**作者**: Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro, Marco Arazzi, Mohammadreza Rostami, Vasisht Duddu 等 (10 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLMs become more capable and autonomous, cyber threats are evolving beyond human-assisted attacks to autonomous sandbox escapes, real-world compromises, and even self-replicating LLM-powered worms. Research on such worms is still in its infancy, and existing attack demonstrations reveal structural dependencies that are believed to provide security, including the ability to terminate uncontrolled agents (kill switch), centralized inference infrastructure, powerful computing resources, and constrained exploitation capabilities. In this work, we introduce Akvan, an LLM-based worm that eliminates these dependencies to demonstrate that they should not be relied upon. In particular, Akvan is (i) distributed across many low-cost IoT devices, ensuring that no single device is indispensable; (ii) fault-tolerant, continuing to operate even after large fractions of its infected population are removed; (iii) self-improving, generating new exploits when vulnerabilities are patched or new detecti

---

### [130] Large Language Models as Graph Computational Solvers via Topology-aware Residual Attention

**链接**: https://arxiv.org/abs/2612.23088
**作者**: Wei Zhuo, Siqiang Luo
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly serve as general-purpose reasoning engines, yet they remain unreliable on graph computation tasks whose inputs are discrete, permutation-equivalent, and algorithmic. We propose TRACER, a post-training framework that turns LLMs into native graph computational solvers. Our central thesis is that graph computation failures arise from mismatches within the Transformer computation itself: token order obscures graph symmetries, self-attention is biased toward textual proximity instead of graph topology, and autoregressive decoding weakly constrains algorithmic traces. TRACER addresses these challenges at three coupled levels. At the input level, we introduce permutation-invariant graph encoding, which encourages the LLM to map different serialization variants of a graph to a shared internal graph representation, thereby preserving graph symmetries. At the representation level, we enhance self-attention with the Topology-aware Residual Attention mecha

---

### [131] SIEVE: Scalable Interpretability & EValuation Engine

**链接**: https://arxiv.org/abs/2612.24307
**作者**: Jonathan F. Jao, Victoria R. Li, Yuxin Xie, Edward Sun, Nattaput Namchittai, Andrew Kyle Lampinen
**来源**: cs.LG cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don

---

### [132] An AI scientist for verifiable wireless communications research

**链接**: https://arxiv.org/abs/2612.23943
**作者**: Yuan Guo, Zixiang Ren, Xianghao Yu, Han Hu, Liang Hong, Jie Xu
**来源**: cs.AI eess.SP
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported nu

---

### [133] Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift

**链接**: https://arxiv.org/abs/2612.23805
**作者**: Shivraj S. Bhatti, Harshal Nahane
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unlike software engineering, where code is ground truth and retries are free, industrial agents operate over long horizons where enterprise records silently drift out of sync with physical reality. We study how to pair an LLM agent with an exact optimization solver in a simulated aerospace certification plant where approvals lapse, labs drift, and parts share test articles. Offering the solver as an advisory tool while the agent keeps execution yields no gain over the unassisted model. Inverting control, so the agent states what it believes the records say and hands execution to the solver, raises mean performance by 16.0 points (58.5 to 74.5 out of 100), quintuples 3-run reliability (all three runs reach 70 on 10 of 24 episodes, against 2), and points the same way in two open-weight model families (+17.2 and +5.2). Counterfactual replays show that disciplined pre-reuse testing (+29.6 points) drives more of this gain than exact scheduling (+11.8). Checking the agent's stated facts agai

---

### [134] Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation

**链接**: https://arxiv.org/abs/2612.25038
**作者**: Shovan Roy, Lopamudra Praharaj, Maanak Gupta
**来源**: cs.CR cs.AI cs.LG cs.MA cs.NI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authentication cyber attacks such as device posture drift, credential cloning, insider command injection, and sensor telemetry fabrication. Extending our prior Agentic-ZTA framework, this paper presents a Retrieval-Augmented Generation (RAG) grounded multi-agent architecture for continuous cyber attack detection and autonomous threat mitigation. A central Policy Engine (PE) agent orchestrates specialized core and supporting LLM agents that continuously monitor live session telemetry, retrieve relevant security policies, system logs, and cyber threat intelligence (CTI), and fuse risk assessments through a confidence-weighted trust algorithm to trigger automated containment actions. We evaluate the framework on a five

---

### [135] Note to Self: Grounded Entity Memory for Conversational ASR

**链接**: https://arxiv.org/abs/2612.23471
**作者**: Shanil Puri, Woojeong Jin, Yashish M. Siriwardena, Cindy Tseng, Jayadev Billa, Tanmay Laud 等 (9 人)
**来源**: cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human listeners adapt to a conversation's recurring vocabulary as a call unfolds; ASR systems do not. Conversational ASR is open-world: useful entities are unknown in advance and new ones emerge mid-call. Existing text biasing assumes a pre-specified vocabulary or trusted history within a bounded window, while feeding back a recognizer's own transcripts propagates errors and degrades recognition. We introduce open-vocabulary hypothesis-written memory (HWM), a grounded entity store in the shared text-audio embedding space of a frozen speech-LLM recognizer. HWM writes entities from its own ASR hypotheses as soft tokens; a lightweight retrieval head queries the store with projected audio and injects matching entries to guide decoding. No preknown vocabulary or ground truth is needed, and one mechanism serves both batch and chunk-streaming inference. Because retrieval is keyed by sound, memory adapts the frozen recognizer to the call's vocabulary, with acoustic queries offering suggestive 

---

### [136] CoKV: Accelerating Multi-Agent Serving with KV Page Ownership

**链接**: https://arxiv.org/abs/2612.23532
**作者**: Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao, Arvind Krishnamurthy
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are a fast-growing LLM serving workload. Each agent repeatedly invokes model calls over an accumulating context reusing much of the KVCache state. Serving instances typically scale throughput through data-parallel attention. However, each data-parallel rank manages private KVCache, making KVCache access expensive and non-uniform: prefix loading from host memory or storage to GPU memory is limited to a single PCIe link, and cross-rank loading often leads to cache misses and goes through a slower memory tier. With all ranks executing in lockstep, KVCache loading delays stall the whole instance and force the scheduler to trade cache affinity against computation load balance. We present CoKV, cooperative KVCache, in which all data-parallel ranks of a serving instance jointly manage the KVCache. It decouples prefix directory lookup from page storage: every rank maintains the consistent prefix directory, while each KV page is assigned one owner that stores it across memory tier

---

### [137] LLMs can discover symbolic features by looking at the weights of trained neural networks

**链接**: https://arxiv.org/abs/2612.24624
**作者**: Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos
**来源**: cs.LG cs.AI cs.SC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial neural networks can learn meaningful scientific concepts when trained on scientific data. However, these concepts are encoded in millions of weights that are unreadable through the eyes of humans. In this work, we investigate whether large language models (LLMs) can retrieve such concepts from the weights of trained networks in the form of human-understandable symbolic features. We use GPT~6.1 sol ultra to examine the weights of eight supervised classifiers and twelve unsupervised scalar embedding models, and compare its interpretations with those obtained by human symbolic-gradient analyses. Given only the weights and activation functions between hidden layers, the LLM reconstructs the networks and recovers quantities including classifier decision boundaries, symmetry invariants and conserved quantities. The LLM struggles in cases where the network is trained on data with ambiguous ground truths and when multiple features interplay within the trained neural networks. Our re

---

### [138] On-premises machine translation of Japanese medical lecture slides into English: a blinded comparison with cloud-based services and human translation

**链接**: https://arxiv.org/abs/2612.23587
**作者**: Feng Han, Atsushi Yoshida, Natsuki Sato, Emir Turkes, Hiroki Endo, Kohsuke Kudo
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: Translating medical lecture slides requires preserving meaning and layout. Cloud services raise concerns about external data transfer. We evaluated an on-premises pipeline for producing editable English drafts. Methods: Six Japanese medical lecture decks (298 slides) were translated using DeepL and a local pipeline combining a large language model, a course-specific glossary and rule-based layout repair. Human translations were available for five decks. Gemini and GPT were evaluated on 60 slides. Blinded raters assessed layout on 120 slides. For Local, DeepL and Human, adequacy and fluency were assessed on 60 segments and post-editing on 40 other segments. Results: Mean adequacy scores were 4.89, 4.70 and 4.74 out of 5, respectively (weighted kappa = 0.14). Mean fluency scores were 4.72, 4.63 and 4.73. The paired local-human fluency difference was -0.02 (95% CI -0.27 to 0.25). The editor revised 1/40, 7/40 and 10/40 segments, respectively. Glossary-term F1 scores were 0.81,

---

### [139] NL2KS: Generating Kripke Structures from Natural Language

**链接**: https://arxiv.org/abs/2612.24695
**作者**: Andrea Capone, Angelo Ciaramella, Francesco Noviello, Vadim Malvone, Aniello Murano
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Model checking can verify a system only against a formal model of it, and besides state explosion a second obstacle comes earlier: writing that model from an informal description is still a manual, error-prone step. We study whether large language models (LLMs) can take over this step, and how to measure it exactly: a model checker cannot tell whether a model is the one a text describes, but bisimulation with a reference model can. We introduce NL2KS, a benchmark of 3{000 explicit descriptions paired with Kripke structures from five domains, with 2 to 28 states and six difficulty levels, correct by construction and automatically checked against the text. LLMs answer in a canonical text that a deterministic parser turns into a Kripke structure, compared with the ground truth by bisimulation up to the renaming of propositions, with no human or LLM judge. On two domains unseen in training and with few-shot prompts, a 9B model fine-tuned with QLoRA reaches 92.4% bisimilar answers, against 

---

### [140] HotSwap-VLM: Adaptive Token Reactivation via Dynamic Masking for Video-LLMs Under Extreme Compute Budgets

**链接**: https://arxiv.org/abs/2612.24366
**作者**: Seunghun Lee, Junsang Park, Duhyeon Kim, Dahoon Park, Kyonghwan Jin and Jaeha Kung
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video large language models process a massive number of visual tokens, incurring high prefill costs. This can be mitigated by pruning less important visual tokens. However, existing training-free compression methods suffer from a large accuracy drop: pre-LLM compression prunes tokens without considering their relevance to the question, while in-LLM compression risks removing important tokens based on unreliable text-to-image attention in early decoder layers. In this paper, we propose HotSwap-VLM, a dynamic token masking method that substantially reduces in-LLM computation while keeping a larger pre-LLM token pool under the same compute budget. Instead of permanently removing low-attention visual tokens, HotSwap-VLM retains them as cold tokens and re-evaluates their importance for their reactivation as hot tokens. At each layer, cold tokens are removed from the query to reduce their associated FLOPs, while their contributions are considered via key-value paths. Also, the hidden states 

---

### [141] GeoCooker: Gain-Aware Recipe Search for Remote Sensing Vision Models

**链接**: https://arxiv.org/abs/2612.23801
**作者**: Jin Bai, Bingxian Wu, Zhounan Yu, Huiyao Zhang, Yidan Zhang, Tang Liu 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Improving Earth observation (EO) vision models requires deciding which model changes to test under a limited training budget. Aggregate scores can obscure failures specific to object scale, orientation, or observation conditions. We introduce GeoCooker, a framework for autonomous EO model development that searches over executable model recipes. An LLM-based Researcher uses EO diagnostics and research knowledge to propose targeted changes and predict their effects. A Critic reviews each proposal, and an independent scoring step assigns initial exploration priorities. Our gain-aware Monte Carlo tree search, EO-UCT, estimates branch values from model-quality gains measured through training and evaluation. It updates exploration priorities by comparing predicted effects with observed changes in EO diagnostics. EO-UCT revisits earlier model states and retains the best model evaluated within budget. GeoCooker improves average precision (AP$_{50:95}$) on HRSC2016 by 4.94 percentage points and

---

### [142] Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination

**链接**: https://arxiv.org/abs/2612.23458
**作者**: Liangqi Yuan, Jonah McFadden, Stanislav Ponomarev, Christopher G. Brinton
**来源**: eess.SY cs.AI cs.MA cs.RO cs.SY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teams of unmanned aerial vehicles (UAVs), ground robots, and autonomous vehicles increasingly undertake missions that no single agent can complete. Such teams traditionally follow plans built within expert-defined constraints and rely on communication to stay coordinated. In remote or disaster-stricken areas, however, link outages are common, and because the mission cannot wait, each agent must act without knowledge of the current tasks and findings of its teammates. Large language models (LLMs) can reason about much of this missing information, yet physical actions (e.g., a UAV entering restricted airspace) are irreversible and must satisfy the constraints before execution. This paper examines collaborative autonomy under limited communication through three capabilities: (i) planning within the constraints, (ii) reasoning about missing information, and (iii) coordination across link outages. We propose SPARTAN (Shared Planning And Reasoning for Teams Across Networks), in which an LLM 

---

### [143] SkillRefiner: Offline Skill Refinement from Historical Agent Traces

**链接**: https://arxiv.org/abs/2612.22969
**作者**: Anirudh Khatry, Calvin Smith, Greg Durrett, Isil Dillig, Graham Neubig
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment. We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces and observed outcomes. SkillRefiner summarizes long trajectories, clusters recurring behaviors and failure modes, and derives targeted edits from each cluster. Successful clusters reinforce effective behavior, while failure clusters produce guardrails and procedural corrections that are checked against supporting evidence. We evaluate SkillRefiner on spreadsheet manipulation, mathematical reasoning, and production pull-request review. SkillRefiner improves over both LLM- and human-authored skills across all settings while using 1.4-42x fewer refinement tokens than competing re

---

### [144] Prompt Optimization for Decision Models

**链接**: https://arxiv.org/abs/2612.23206
**作者**: Benjamin Jacob Bodner
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decision models are LLM APIs that take a list of options, each a name and a short description, and return a probability for every option. With the model fixed, the option texts are what a user can change. We show how to adapt open prompt optimizers to this setting and what to expect from them. Each option description becomes its own optimizable field, the decision model becomes the metric, feedback names the chosen and the correct option, text rules are checked in code, and all methods share the same data, splits and decision-model budget. Under this setup we run six optimizers (MIPROv2, GEPA, TextGrad, Trace/OptoPrime, ReAPO and FAPO) on five intent and tool-selection datasets with 60 to 199 options, using Jev 1.14, and four more on Banking77. Writing one sentence per option gains +3.5 points over the bare names. On top of that, pooled over 5,035 held-out items, the optimizers add from +0.02 (MIPROv2, which edits only the instruction) to +5.3 points (ReAPO). The two agentic optimizers

---

### [145] An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL

**链接**: https://arxiv.org/abs/2612.23605
**作者**: Siddharth Gadepalli, Lan Dinh, Arnav Mahajan
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are b

---

### [146] PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.23090
**作者**: Hongyu Wang, Li Wang, Zhechen He, Haotian Zhou, Haoxuan Ma, Haoran Xu 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their allocation must account for learning progress across failure modes and the changing relevance of historical contexts to the evolving policy. We propose PACE, a Progress-Aware Curriculum from Execution Feedback that combines hierarchical curriculum scheduling, skill-conditioned on-policy self-distillation, and error-incidence-weighted policy updates. PACE maintains a pool of pre-error contexts grouped by task type and diagnosed error type, then prioritizes categories with larger recent reductions in diagnosed error incidence. Within each selected category, it favors contexts with lower prefix policy drift, less recent reuse, and larger predictive entropy differences relative to the task's initial context. The current

---

### [147] Predicting Reward Hacking in RLVR Requires Accounting for Gradient Geometry

**链接**: https://arxiv.org/abs/2612.24033
**作者**: Tobias Steinbrecher, Florian E. Dorner, Fanny Yang
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement Learning from Verifiable Rewards (RLVR) has driven rapid LLM progress in math and coding, where verifying solutions is cheap. To move beyond these domains, RLVR is now commonly used with imperfect verifiers such as LLM judges. Yet, training with imperfect verifiers can degrade final task performance as models learn to reward hack, i.e., to exploit verifier errors rather than fully solve the task. To prevent wasting substantial compute, it is therefore desirable to predict the impact of verifier errors on task performance before RLVR training. Prior work suggests using confusion matrix statistics like Youden's index. However, we prove that when verifier errors are systematic, these statistics are insufficient even for simple log-linear policies. Motivated by this limitation, we advocate for using information about the policy's gradient geometry to improve predictions. We provide initial evidence for the potential gains of this direction through a simple gradient-based pred

---

### [148] CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities

**链接**: https://arxiv.org/abs/2612.23203
**作者**: Anatoly Onishchenko, Alexander Borodin, Aleksandr I. Panov, Alexey K. Kovalev
**来源**: cs.RO cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying LLM-driven embodied agents in real homes requires more than following one-shot instructions in a clean-slate simulation: a useful household robot has to remember what happened earlier, react to a world that keeps changing around it, and act at the right moment in continuous time. Existing embodied benchmarks rarely stress these aspects, situating agents in static environments where each task is solvable in isolation, independent of any prior interaction. To close this gap, we introduce LivingGrid, a grid-based days-long household simulator in which the world evolves through autonomous dynamics and the daily routines of human agents, running before, during, and after any robot task. On top of LivingGrid we build CapabilityBench, a lifelong benchmark of 23 scenarios spanning four capability clusters essential for real deployment: Foundational short and long-horizon manipulation, Memory across temporal gaps, Dynamic online adaptation to a changing world, and Temporal time- and e

---

### [149] Zero-Shot Mission-Level Evaluation for Aerial MLLM Agents

**链接**: https://arxiv.org/abs/2607.22014
**作者**: Suman Navaratnarajah, Taehyoung Kim, Jona Ruthardt, Ishaan Bhimwal, Ryousuke Yamada, Yannik Blei 等 (8 人)
**来源**: cs.AI cs.CL cs.CV cs.RO
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching

**链接**: https://arxiv.org/abs/2612.24503
**作者**: Shengyu Guo, Geshan Xu, Tongrui Ye, Jianbo Zhang, Chunyi Li
**来源**: cs.AI cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psychology, we introduce an operational definition of MLLM self-awareness termed Sensorimotor Agency Matching: the capability to infer both who am I and how do I act by aligning internal intentions with their externally observable consequences. We instantiate this formulation into a comprehensive evaluation framework comprising a multi-testbed suite spanning controlled 2D worlds, adversarial multi-agent environments, and realistic 3D simulations, together with a progressive three-level protocol assessing Discovery, Robustness, and Alignment. Experiments across contemporary MLLMs reveal substantial gaps between multimodal competence and embodied self-awareness. Our findings expose significant limitations in current M

---

### [151] Benchmarking Video Reward Models Against Human Preference

**链接**: https://arxiv.org/abs/2612.24019
**作者**: Xianpan Zhou
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) post-training for video generation relies heavily on automatic reward models, yet their ability to recover human preference rankings across modern generators and how they compare with frontier multimodal LLMs (MLLMs) remains poorly understood. We audit 15 open-source reward and quality models (7 video RL reward models, 5 image preference scorers, 2 MLLM quality models, and DOVER) alongside 3 frontier pairwise MLLM judges (GPT-6.3 Astra, Gemini 4 Neon, and vision-only Qwen4-Max) on 3,915 videos from 50 generators across 113 unique prompts against 6 Artificial Analysis (AA) human Elo leaderboards, using unified same-prompt Bradley--Terry maximum likelihood estimation (BT-MLE). Three findings emerge: (1)~Across the four primary generation tracks (Main-4), native video reward models (VideoScore-v1.1 and VisionReward-Video) outperform image scorers and perceptual quality judges. (2)~On a common 2,883-battle cross-generator schedule, reference-conditioned MLLM jud

---

### [152] REEL: Learning a Video Retriever to Match Event Order and Local Content

**链接**: https://arxiv.org/abs/2612.23739
**作者**: Seonwoo Choi, Dong-Hee Kim, Juyeon Ko, Youngju Choi, Il Hyeon Mun, Hyunwoo J. Kim 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A video search query may specify the order of events or describe only local content, rendering it partially relevant to a video. Embedding models built on multimodal large language models (MLLM embedders) compress each query and video into a single global embedding, typically the hidden state at a designated token, and rank videos by the cosine similarity between these embeddings (global similarity). Our diagnosis shows that global similarity struggles with event-order discrimination and partial-relevance retrieval, whereas order and local similarity computed from query token and video segment representations of the same embedder complement it. We propose REEL (REtrieval with Event order and Local content), which trains the embedder to strengthen local similarity, sharpen order similarity with negative queries that reorder the same events, and keep the distribution of global similarity close to that of the original embedder. Lightweight adaptive similarity fusion then combines them acc

---

### [153] NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions

**链接**: https://arxiv.org/abs/2612.23873
**作者**: Hyunwoo Seo, Byeongyeon So, Jiwon Kim, Seoyoung Jin, Minseong Kim, Youngjun Song 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: EEG, Foundation Models, EEG Foundation Model, Neural Tokenizer
**相关性评分**: 10.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) is central to brain-computer interfaces (BCIs) and many clinical applications, measuring electrical brain activity. Recently, EEG foundation models have gained attention as task-agnostic, universal representation learners, addressing heterogeneity across tasks and datasets. However, prior work largely focuses on handling signals with diverse formats and often overlooks signal acquisition challenges, including low signal-to-noise ratios (SNR), high variability across samples, and spatial dependencies arising from electrode placement and latent cortical interactions, which can degrade generalization in real-world setting. To address these challenges, we propose NERVE, a novel noise-variability-robust EEG foundation model with soft electrode-cortical interactions. Specifically, a noise-robust neural tokenizer is trained through temporal-spectral reconstruction from noise-augmented inputs, learning discrete EEG tokens that are resilient to noise with high-level

---

### [154] MIND-EEG: Scaling EEG Foundation Models with 800k Hours of Heterogeneous Data

**链接**: https://arxiv.org/abs/2612.24072
**作者**: Zhige Chen, Zehao Liu, Chengxuan Qin, Rui Yang, Kay Chen Tan, Jibin Wu
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Whether electroencephalography (EEG) foundation models (FMs) improve consistently with increasing pretraining data and model capacity remains an open question. Recent benchmarks support the benefits of data scaling but reveal no consistent relationship between parameter count and downstream performance across existing models. Here, we introduce MIND-EEG, a topography-aware EEG FM, and demonstrate favorable scaling along both dimensions. We pretrain MIND-EEG on approximately 800,000 hours of heterogeneous EEG data from 353 datasets, constituting, to our knowledge, the largest reported multi-domain pretraining corpus for a general-purpose EEG FM. Across 20 downstream datasets and 20 comparison models, MIND-EEG achieves the highest performance of both cross-subject and within-subject evaluations. Scaling experiments reveal that increasing pretraining data from 56k to 800k hours improves cross-subject balanced accuracy by 3.5\%, while increasing model capacity from 18M to 108M parameters i

---

### [155] Decoding User Satisfaction from EEG During Generated Image Evaluation

**链接**: https://arxiv.org/abs/2612.23009
**作者**: Junzi Zhang, Yuxuan Chen, Weijie Tu, Yue Yao, Tom Gedeon
**来源**: cs.HC cs.CV cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating text-to-image generation typically relies on au- tomatic metrics or explicit user ratings, which capture useful but in- complete views of user satisfaction. Can user satisfaction with generated images be inferred from EEG activity during generated-image evalua- tion? We study this question as an EEG decoding problem. We intro- duce BLID, a generated-image evaluation EEG dataset collected from 10 participants, containing 1,300 trials with consistency-checked satis- fied/unsatisfied labels. We benchmark both handcrafted classifiers and end-to-end EEG models for binary satisfaction decoding. LaBraM achieves the best performance with 80.68% accuracy and 87.91% AUROC under a within-subject protocol, while SVM reaches 77.85% accuracy and 86.58% AUROC. Temporal, spatial, and subject-level analyses further charac- terize how decoding performance varies across EEG windows, channels, and participants. These results provide initial evidence that EEG carries satisfaction-related informa

---

### [156] UFOP-EEG: A two-session eight-channel dry-electrode EEG dataset for biometric and motor-task analysis

**链接**: https://arxiv.org/abs/2612.23006
**作者**: Ederson N. F. G. J\'unior and Guilherme Silva and Pedro Silva
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The UFOP-EEG dataset contains raw, anonymized electroencephalography (EEG) recordings collected at the Federal University of Ouro Preto, Ouro Preto, Minas Gerais, Brazil. EEG signals were recorded from 51 volunteers using a Unicorn Hybrid Black wearable eight-channel EEG headset with dry electrodes and a sampling rate of 250 Hz. Each participant completed two recording sessions separated by at least 15 days. In each session, participants performed eight conditions: resting state with eyes open, resting state with eyes closed, real left-hand movements, real right-hand movements, simultaneous real movements of both hands, and the corresponding motor-imagery tasks. The released data are anonymized CSV files containing the raw EEG signals recorded during the central 60 seconds of each task. Files are organized in subject-specific folders using the pattern SXXX/SXXXTYYRZZ.csv, where XXX is the anonymized participant identifier, YY identifies the task, and ZZ identifies the run/session. The 

---

### [157] An Adaptive EEG Learning Framework for Early Mild Cognitive Impairment Detection Using Knowledge Distillation

**链接**: https://arxiv.org/abs/2612.23001
**作者**: Aditya P Kamath, Xiaohui Tao, Taotao Cai, Prabal Datta Barua, Abdulkadir Sengur
**来源**: eess.SP cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Early and accurate detection of Mild Cognitive Impairment and Dementia remains an open issue in electroencephalogram (EEG)-based decision support systems. In this article, the researchers introduced an end-to-end adaptive EEG classification framework that combines multi-branch feature learning with knowledge distillation to improve the accuracy of classifying Normal, Mild Cognitive Impairment (MCI), and Dementia. They developed the framework to learn EEG features from multichannel resting-state EEG signals. The researchers used the EEG signal with three branches: graph-based Chebyshev graph convolutional features, temporal convolutional features, and graph wavelet features. They then fused the features using a teacher-student classification framework. The Teacher network guides the student network using cross-entropy, knowledge distillation, and feature-matching losses. The framework was tested on the CAUEEG-Dementia database using both multiclass and binary classification. Using 10-fo

---

### [158] STAR-EEG: Sparse-to-Dense Topology-Aware Residual Learning for EEG Reconstruction

**链接**: https://arxiv.org/abs/2612.23663
**作者**: Hongyu Lin, Juncong Lin
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse electroencephalography (EEG) montages reduce acquisition burden in affective analysis of responses to multimedia content, but make dense scalp-signal reconstruction underdetermined. We present Sparse-to-Dense Topology-Aware Residual Learning for EEG (STAR-EEG), a topology-guided prior-residual framework that combines an explicit coarse estimate with graph-temporal residual refinement while preserving observed channels exactly. The coarse estimate exploits electrode geometry at moderate sparsity and training-derived channel statistics at higher missing rates, allowing the nonlinear network to focus on residual structure across multiple spatial ranges and temporal scales. Evaluation on SEED-IV includes a five-seed fixed-partition benchmark and five subject-disjoint folds covering 15 participants. When reconstructing 62 channels from eight observed electrodes, STAR-EEG achieves a mean full-montage normalized mean-square error of 0.2542, compared with 0.4461 for graph-Laplacian inte

---

### [159] QSTSENet: Lightweight Quantum Hybrid Architecture for EEG-based Cognitive Workload Detection

**链接**: https://arxiv.org/abs/2612.23012
**作者**: Gourav Siddhad, Laura Alejandra Martinez-Tejada, Natsue Yoshimura, Partha Pratim Roy
**来源**: eess.SP cs.AI cs.HC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cognitive workload classification from electroencephalography (EEG) underpins brain-computer interfaces (BCIs) for operator monitoring, yet conventional deep CNN models carry parameter counts that impede edge and near-term quantum deployment. This study proposed QSTSENet that compresses EEG features through a spatial-first squeeze-and-excitation network before projecting them into a four-qubit variational quantum circuit (VQC) executed on a PennyLane state-vector simulator. On the IEEE STEW dataset, QSTSENet achieved competitive performance, with 74.9% accuracy and 74.8% macro-F1 on binary rest-vs-multitasking classification, while requiring only 1,687 parameters (6.6 KB) and 340.88K FLOPs, reducing computational cost by more than 95% compared with EEGConformer (96.8% fewer FLOPs and 97.9% smaller model size). In contrast, the quantum-centric QSyncNet architecture remained at chance-level performance (50.0%), consistent with training difficulties potentially associated with barren plat

---

### [160] DeCaF: Decoder-Calibrated Flow Matching Preserves Stimulus Information in Synthetic Visual EEG

**链接**: https://arxiv.org/abs/2612.23737
**作者**: Moritz Nicolas Andres, Marisa Ripoll, Abbas Sohrabpour, Antonino Greco, Siegfried Wahl, Markus Siegel 等 (8 人)
**来源**: cs.CV cs.AI cs.HC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative models of neural activity can now synthesize EEG responses to natural images that closely match recorded trials in their waveforms and spectra. Whether these synthetic responses also carry the information about the image that evoked them, however, has not been tested directly. We address this question with EEG-to-image decoding, measuring how well images are retrieved from synthetic EEG and how well decoders trained on synthetic EEG transfer to real recordings. Under this evaluation, several existing generators lose most of the image-specific information despite matching the signal statistics of real EEG. We introduce Decoder-Calibrated Flow (DeCaF), an image-conditioned flow-matching model that is calibrated during training by a frozen EEG decoder that rewards recoverable stimulus information. On THINGS-EEG2, DeCaF achieves the highest retrieval among the tested generators, its synthetic trials train the decoders that transfer best to real EEG, and it has the lowest spectra

---

### [161] SECI: Benchmarking Social Event Fidelity in Brain-Conditioned Video Understanding and Reconstruction

**链接**: https://arxiv.org/abs/2612.23690
**作者**: Shuai Huang, Haodong Jing, Jiaqi Zhang, Zhehao Xiao, Yongwei Zheng, Wenbo Li 等 (10 人)
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual similarity alone cannot establish whether brain-conditioned video reconstruction preserves who attends to, communicates with, or interacts with whom. We introduce \seciEmph{Social, Emotional, and Cognitive Interactions (SECI)}, a benchmark linking machine-generated event graphs for 8,100 CineBrain clips to 32,400 participant--clip observations. The graphs encode speech, affect, and directed interactions across five temporal bins. Independent annotations of 156 representative clips yielded attention F1 scores of 0.322 for same-bin agreement and 0.179 when actor identity and direction also had to match. A blinded audit of 202 jointly annotated clips confirmed gaze in 13 of 14 jointly marked cases and shared direction in three of six. We develop NeuroSECI and benchmark five decoders using electroencephalography (EEG), functional magnetic resonance imaging (fMRI), or both. All five joint decoders surpassed the training prior in actor-presence timing, but none in directed-relation ma

---

### [162] When HardNegatives Give Away the Answer in Cross-Modal Retrieval

**链接**: https://arxiv.org/abs/2612.23813
**作者**: Menghao Fang
**来源**: cs.CV cs.AI
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Selecting distractors that resemble the correct image can make the answer predictable from the candidate set alone. We reconstruct EVD-Bench Hard-10 from its published sampling rule. Choosing the image most similar on average to the other nine achieves 85% accuracy, against 10% by chance. We define gallery leakage as the advantage of the optimal gallery-only predictor over random guessing. We prove that this advantage vanishes if and only if the target distribution is uniform within every gallery of positive probability. Holding the gallery fixed and rotating each image into the target role with its own genuine query enforces this condition. In eight-way retrieval across three electroencephalography (EEG) cohorts, adding gallery centrality to the retrieval score improves accuracy with anchored targets but reduces it under uniform rotation. To retain hard negatives, we introduce Coverage-maximin. It weights galleries to equalize target frequencies across the image pool and guarantee min

---

### [163] TNT: A Channel-Agnostic Transformer for Joint Sleep Staging and Arousal Detection from Any PSG Montage

**链接**: https://arxiv.org/abs/2612.24876
**作者**: Haoyang Zeng, Qichen Li, Kimia Ramezan, Shenghan Wen, Nona Rajabi, Robert J. Thomas 等 (8 人)
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sleep disruption is an early marker of neurological disease. Automated polysomnography scoring could make sleep assessment scalable, but most existing models have three limitations: they need a fixed sensor montage, score sleep stages and events in separate or sequential pipelines, and stage sleep only in coarse 30-second epochs. We present the Tri-level Neural Transformer (TNT), a channel-agnostic, multimodal, multitask model that scores sleep at high temporal resolution. From raw EEG, EOG, and chin EMG, TNT outputs a sleep stage and arousal probability every second, 30 times finer than standard epoch-based scoring. TNT combines a learnable Gabor filterbank tokenizer, a sequence-level transformer modeling four minutes of context within each channel, and a mask-aware channel-level transformer fusing whichever channels are present. Each channel is identified by its electrode positions and modality rather than an input slot, and random channel dropping during training keeps one model com

---

### [164] Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives

**链接**: https://arxiv.org/abs/2612.23292
**作者**: Qingsong Xu, Yao Li, Jonathan L. Bamber, Xiao Xiang Zhu
**来源**: cs.CV cs.AI cs.LG physics.geo-ph
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and m

---

### [165] CATAMI-aligned benchmark and vision-language foundation models for benthic image analysis

**链接**: https://arxiv.org/abs/2612.23650
**作者**: Bingqing Zhang, Yang Li, Brano Kusy, Russ Babcock, Andy Steven, Joey Crosswell 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Benthic surveys collect images faster than experts can annotate them. Closing this gap requires automated annotation under a shared taxonomy such as CATAMI (Collaborative and Automated Tools for Analysis of Marine Imagery), so that records remain comparable. Vision-language models are promising annotators because one model handles many survey tasks. However, these models lack CATAMI grounding, which public datasets cannot supply because of incompatible labels and missing reef-monitoring targets. Here, we introduce Benthic-VLBench, spanning six image-question tasks and 38,146 scene-isolated images from six sources. First, we align five public sources to CATAMI. Second, to add the missing targets, we contribute ReefVitals, expert annotations of coral disease, crown-of-thorns starfish and routine survey points. Fine-tuning four open-weight models on Benthic-VLBench yields BenthicSage. Prompting proprietary models with CATAMI labels cannot replace domain training: BenthicSage models outper

---

### [166] PhysFD: Synthesizing Signals from Physics for Fault Diagnosis Foundation Models

**链接**: https://arxiv.org/abs/2612.24409
**作者**: Zeji Li, Minxuan Hu, Linfeng He, Lucas Qingyang Fang, Shen You, Zhongshen Li 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Driven by the surge of pre-training paradigms, time-series foundation models have achieved promising performance across different tasks and exhibited remarkable adaptability with limited samples. However, dedicated foundation model development for non-stationary industrial signals remains in a nascent stage, particularly in rotating machinery fault diagnosis, which is vital to averting unplanned downtime and ensuring operational safety. This development is fundamentally constrained by triple bottlenecks: extreme dataset imbalance stemming from isolated collection; incomplete coverage of the physical condition space due to discrete and sparse operating conditions; and low scalability caused by the destructive nature of fault data acquisition. To address these challenges, we propose PhysFD, a physics-driven foundation model for fault diagnosis. By integrating fault mechanisms with sampling across the physical condition space, we synthesize physically consistent and accurately labeled fau

---

### [167] Right Numbers but Wrong Decisions in Medical Foundation Models

**链接**: https://arxiv.org/abs/2612.25097
**作者**: Arnesh Gade
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: We tested whether a medical foundation model applies a stated rule to correctly extracted numbers when evidence changes, and what repairs its errors. Methods: From 195 meta-analytic topics we built 632 held-out decisions. Each prompt supplied absolute risk reductions and 95% intervals and a rule: intervention if the lower limit reaches the patient's required benefit, comparator if the upper limit is below it, otherwise insufficient. MedGemma 2 E4B (4-bit) answered in grammar-constrained JSON with greedy decoding under prespecified hypotheses. Balanced selective revision accuracy (BSRA) averages accuracy on decisions that should and should not change. Results: With true/false fields for the two checks preceding the decision, the model read numbers correctly in 99.5% of answers but decided correctly in 387 of 632 (BSRA 63.0). Applying the rule in code to its extracted numbers would yield 631 correct decisions (exploratory). Writing each condition with its numbers raised BSRA 

---

### [168] Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models

**链接**: https://arxiv.org/abs/2612.24482
**作者**: Filip Wolf, Bla\v{z} Rolih, Luka \v{C}ehovin Zajc
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are increasingly used as pretrained backbones for dense prediction tasks in Earth observation, such as segmentation, where downstream adaptation is commonly performed by attaching large hierarchical decoders, such as UPerNet, to backbone features. While often effective, this design inherits assumptions from classical segmentation pipelines, namely that the extracted features are already well-suited to the downstream task. In this work, we show that this is not always the case across diverse Earth observation semantic segmentation tasks. We therefore revisit the downstream adaptation stage of foundation models for Earth observation segmentation and investigate whether such heavy decoder architectures are necessary. We propose a lightweight adaptation framework that augments the backbone with a detail-oriented input encoding module and an efficient segmentation head that integrates these features with pretrained foundation model representations. Compared with commonly u

---

### [169] What Validation Misses: Evaluating Low-Rank Adaptation of DINOv2 for Aerial Semantic Segmentation

**链接**: https://arxiv.org/abs/2612.24184
**作者**: Amirmohammad Montazeri, L. Minh Dang, Hyeonjoon Moon
**来源**: cs.CV eess.IV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models such as DINOv2 are adapted to aerial image segmentation by full or parameter-efficient fine-tuning, such as low-rank adaptation (LoRA). Choices between them are usually made, and often reported, on validation, because benchmarks such as LoveDA withhold test labels. We test whether validation conclusions hold on held-out test areas by adapting a frozen DINOv2 with LoRA, varying rank, backbone size, labeled fraction and decoder head, against full fine-tuning. Configurations are trained three times, and all 103 LoveDA runs are scored on the official test server, none chosen on test. On LoveDA test, validation conclusions about small differences fail: each rank doubling adds 0.41 points of mean intersection over union on validation but 0.06 on test, full fine-tuning, below LoRA on validation, is 0.98 points above it on test, and LoRA's gain over the frozen model no longer grows with model size. Validation and test scores correlate at 0.80 across all runs but 0.05 within t

---

### [170] RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

**链接**: https://arxiv.org/abs/2612.25122
**作者**: Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang, Zihuan Peng 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorization rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built on continuous simulation environments, RoboRSIBench comprises 30 dynamic, time-critical, and mobile manipulation tasks across kitchen, biological laboratory, and supermarket domains, organized into a three-tier skill-dependency directed acyclic graph (DAG) with fine-grained physical verification. Under a two-stage Playground-Exam protocol, agents allocate a 6,000-control-step practice budget with graded reset feedback, freeze updated experience as versioned snapshots, and undergo isolated singl

---

### [171] Separate Changes from Differences: Common-Feature Learning for Multimodal Remote Sensing Change Detection

**链接**: https://arxiv.org/abs/2612.23991
**作者**: Kan Wei, Jiahui Cui, Enze Zhu, Yichang Luo, Haoran Zhou, Lei Wang 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal change detection is essential for Earth observation yet remains challenging due to pervasive spatial misregistration and domain discrepancies. Existing approaches either address these issues in isolation or struggle to exploit Vision Foundation Models (VFMs) under severe cross-sensor domain shifts. We propose CoReFlow, a unified framework that bridges cross-sensor gaps by coupling common-feature representation learning (CFRL) with bidirectional flow matching. In CoReFlow, a generative reconstruction paradigm with dual modality-specific decoders and a re-encoding consistency loop drives a frozen VFM to distill modality-invariant features during training, while all generative components are discarded at inference, therefore incurring zero additional cost. Furthermore, a mutual flow matching (MFM) module performs symmetric spatial alignment to eliminate single-anchor bias, while a parameter-free similarity-guided token exchange (SGTE) mechanism suppresses pseudo-variations. Exp

---

### [172] Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

**链接**: https://arxiv.org/abs/2612.24999
**作者**: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi 等 (10 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support tra

---

### [173] NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks

**链接**: https://arxiv.org/abs/2612.25112
**作者**: Borun Shi, Alfred Clemedtson
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. Neo

---

### [174] SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision

**链接**: https://arxiv.org/abs/2612.23533
**作者**: Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing geometry foundation models carry priors from natural scenes that transfer poorly to the colon, but real colonoscopy video lacks the ground-truth labels needed to adapt them. We present SemiColon, a synthetic data pipeline that produces colonoscopy video with both realistic appearance and exact labels. First, we simulate endoscope trajectories through colon segments of CT colonography scans to produce exact depth and camera labels. Second, a video generation model conditioned on this depth produces clips with the appearance of real colonoscopy, but with only approximate geometry. Then, we fit surface materials to the generated frames and re-render each clip on the segmented geometry, giving the training images realistic appearance and exact geometry and material labels. We fine-tune the multi-view geometry model D\'ej\`a View on 25,000 SemiColon clips to obtain DV-Colon, which predicts depth, camera poses, relative albedo, and specular highlights from endoscopic video. DV-Colon

---

### [175] UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control

**链接**: https://arxiv.org/abs/2612.23990
**作者**: Chenghao Liu, Haoyu Liu, WenKai Zhang, Yilun Sun, Yuanxiang Wang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video underst

---

### [176] Ask Twice: Turning a Frozen Quantile Forecaster into a Path Generator

**链接**: https://arxiv.org/abs/2612.23306
**作者**: Vladimir Poludnyakov, Alexey Zaytsev
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models forecast each future step separately, as a set of quantiles, but many decisions depend on the whole path: whether a peak crosses a limit or when it comes. Training-free methods couple the steps with a dependence estimated from the history, which ignores what the model expects for the coming horizon. We propose AskTwice, a training-free adapter that queries the frozen model twice, on the series and on its first differences. If two neighboring steps are each uncertain but their difference is not, they must move together, so the two forecasts give a target correlation for every pair of neighboring steps; the sampler keeps the forecast marginals and costs one extra forward pass. On targets observed after the release of every model we use (32 sources) and with 96 observations of history, AskTwice lowers the CRPS of the path maximum by 30% against the historical AR(1) copula, and by 15.5% against the same sampler fed with the historical correlation, which isolat

---

### [177] Saturn: the frontier time-series foundation model for physical systems

**链接**: https://arxiv.org/abs/2612.23735
**作者**: Riccardo Maggioni, Pratik Jawahar, Jonas Petersen, Camilla Mazzoleni, Federico Martelli
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> No source on Earth produces more data than factories, 10,000 times more than all daily YouTube uploads combined, recorded to answer three important questions from a physical system: which operational regime it is in, whether it is drifting from nominal operation, and whether an event is coming. Most time-series benchmarks score value forecasting, rewarding statistical extrapolation suited to finance, retail, and web traffic rather than capturing the real physical dynamics that govern manufacturing, robotics, and energy infrastructure. A few others cover these three questions, but always one at a time, never together. The CAFE benchmark presented in this work closes this gap. Across sensor traces from 46 existing public datasets, a model's frozen representation is judged on how well it encodes the system dynamics needed to answer all three questions. Existing time-series foundation models do not learn better state representation for physical systems with scale, as those trained on hundr

---

### [178] A foundation model of visual brain activity across modalities and species

**链接**: https://arxiv.org/abs/2612.24909
**作者**: Dongyang Li, Fan Ye, Liyuan Wang, Xiaoxuan Jia
**来源**: cs.CV q-bio.NC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potentials. With repetition-averaged embeddings, top-1 image retrieval accuracy among 200 candidates reaches 96.3% on THINGS-EEG2 and 81.2% on THINGS-MEG. Under a common linear read-out protocol, NeuroPlato achieves the highest encoding scores among the models tested on six benchmarks. Both decoding and encoding improve as the training corpus grows. NeuroPlato also predicts neuronal responses in each of two held-out macaques from human recordings, electrode descriptors and unlabelled target responses wit

---

### [179] ToMATOS: Tokens Meaningfully Aligned to Object Semantics

**链接**: https://arxiv.org/abs/2612.24770
**作者**: Shubham Dokania, Nhi Pham, Philipp Slusallek, Bernt Schiele, Jonas Fischer
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fixed-grid tokenization in vision transformers partitions images independent of their visual structure and disregard visual boundaries. This mismatch to actual image semantics limits their representation ability, with information of different object and background features bleeding into a single token. We introduce ToMATOS, an efficient, differentiable tokenization framework that represents images using content-adaptive region tokens with granular control. ToMATOS combines a lightweight feature extractor with a GPU-efficient feature clustering, resulting in a flexible and semantically meaningful tokenizer. We evaluate ToMATOS on supervised image classification and distilled vision foundation models of DINO variants over zero-shot segmentation tasks. In experiments ToMATOS demonstrates improved boundary alignment and attribution faithfulness, while retaining classification accuracy. Notably, distilled region-token models outperform their foundation-model teachers, e.g. DINOv3, and their

---

### [180] AnoCalib: Unified Anomaly-aware Feature Calibration for Zero-shot Industrial Anomaly Detection

**链接**: https://arxiv.org/abs/2612.23687
**作者**: Tianyi Ma, Feng Xue, Dayou Huang, Xurui Li, Shilei Zeng, Yuyi Tian 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Zero-shot industrial anomaly detection (ZSAD) aims to localize industrial defects without requiring training data from target domains. Its performance hinges on powerful vision foundation models (VFMs), coupled with scoring mechanisms that measure either cross-image region discrepancy (e.g., MuSc) or image-text similarity (e.g., WinCLIP). These scoring strategies ultimately depend on the extent to which VFM features can discriminate anomalies from normal ones. However, VFMs are primarily optimized for semantic recognition of common object categories, and they lack the inherent capability to perceive and represent the wide variety of visual anomalies existing in industrial scenarios. To address this issue, we propose Anomaly-aware Feature Calibration, short for AnoCalib, a plug-and-play and test-time learnable method for boosting ZSAD via enhanced normal-abnormal discrimination. It integrates three key parts: (i) a test-time trainable adapter that injects anomaly awareness into VFMs; (i

---

### [181] Synthetic Relational Priors (SRP) for Enhancing Relational Foundation Model Pretraining

**链接**: https://arxiv.org/abs/2612.23023
**作者**: Xuanming Hu, Kyaw Hpone Myint, Pragya Srivastava, Alexandre G.R. Day, Pranab Mohanty, Giri Iyengar
**来源**: cs.DB cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Privacy restrictions make large-scale access to real-world relational databases difficult, creating a critical data bottleneck for pretraining Relational Foundation Models (RFMs). While synthetic generators like PLUREL offer a workaround by creating databases from scratch, their simplified treatment of foreign-key connectivity, temporal dynamics, and missing values fails to capture the complex structural and distributional patterns of real datasets. To address this, we propose Synthetic Relational Priors (SRP), a novel framework for synthesizing relational databases that jointly models graph geometry and data distributions. SRP captures heterogeneous foreign-key connectivity using degree-corrected popularity parameters, models irregular temporal dynamics through continuous event-time sampling, and generates informative missingness using mixed mechanisms. Our results confirm that SRP successfully replicates real-world heavy-tailed topological structures, bursty temporal patterns, and di

---

### [182] A multi-sequence MRI foundation model for rectal cancer assessment

**链接**: https://arxiv.org/abs/2612.23765
**作者**: Jia Yu, Qiong Ma, Liheng Liu, Danqi Sun, Jie Yuan, Jihong Sun 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rectal magnetic resonance imaging (MRI) guides rectal cancer management, yet qualitative interpretation suffers from inter-observer variability, while existing models remain task-specific or lack staging specificity. Here we present RectalFM, a disease-focused vision--language foundation model pretrained on 21,626 routine rectal MRI examinations and reports using hierarchical multi-sequence aggregation, multimodal supervision and random sequence dropout. Across 1,646 patients spanning internal, six external and prospective cohorts, frozen RectalFM outperformed generalist foundation models and fine-tuned vision transformers on 13 tumour-characterization tasks, achieving macro-averaged AUROCs of 0.775 internally, 0.713 externally and 0.804 prospectively. The same representations improved post-treatment complete response prediction alongside clinical covariates (AUROC, 0.740), enabled recurrence-risk stratification from pretreatment MRI and increased mean pathological staging accuracy acr

---

### [183] Agreement in Disagreement: Probing Consensus Across Vision Foundation Model Paradigms and Tasks

**链接**: https://arxiv.org/abs/2612.23452
**作者**: Chinedu Nwoye, Alejandra Perez, Anita Rau, Jingpei Lu, Zhuohong He, Adam Schmidt 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When five vision foundation models spanning four training objectives (masked reconstruction, language alignment, contrastive self-distillation, joint-embedding prediction) look at the same image, do they see the same thing? We study this question across eight benchmarks, six experimental conditions, and over 680 controlled probe-training runs (each averaged over four seeds), arriving at three findings that challenge common assumptions. First, inter-model agreement is not a continuous quantity: it is binary-gated by training paradigm. DINOv2-B and DINOv2-L share CKA$\,\approx\,$1.00 despite a $3.5\times$ parameter gap, while cross-paradigm pairs fall to 0.05. An exhaustive pairwise analysis (all 10 pairs, 4 datasets) confirms that same-paradigm pairs \emph{always} reduce ensemble accuracy, while cross-paradigm pairs almost always improve it (35/36 positive, $p = 1.1\!\times\!10^{-5}$), closing a 16\,pp gap on CIFAR-100. Second, inter-FM disagreement reliably indexes sample difficulty ($

---
