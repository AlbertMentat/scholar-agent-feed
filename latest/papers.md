# 📑 论文索引 - 2026-12-25

共 185 篇论文

---

### [1] Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**链接**: https://arxiv.org/abs/2612.39417
**作者**: Zihao Guo, Yiding Shi, Xia Jiang, Yaoxin Wu, Jie Gao, Andrea Araldo 等 (9 人)
**来源**: cs.NE cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP variants. However, its performance still depends heavily on manually designed search operators and empirical parameter tuning, limiting its ability to adapt automatically to complex and diverse problem settings. To address the limitation, we propose EvoHGS, a large language model (LLM)-guided evolutionary framework that automatically improves HGS across the VRP family. EvoHGS integrates LLM-based heuristic generation with evolutionary search, allowing candidate HGS operators to be generated, eva

---

### [2] From untrusted content to privileged action: A critical survey of security defenses for LLM agents

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2214212626003881&hl=zh-CN&sa=X&d=6174454224653116594&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9ecZfKw-MlmHb39bC4TkK0s6&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: A Mashaleh, M Alauthman, EHR Al Maaitah… - Journal of Information …, 2027
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Prompt injection through untrusted content has become a leading security threat to large language model ( LLM ) agents, which act on web pages, documents, emails and tool outputs by calling tools that send messages, move money or modify code

---

### [3] Judge Before You Reuse: Experience Management with Decision Models for LLM Agents

**链接**: https://arxiv.org/abs/2612.38590
**作者**: Haoting Zhang, Te Xu, Heng-Yu Lee, Jun Xiao, Niranjan Uma Naresh, Yunduan Lin
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An agent built on a large language model (LLM) that runs recurring tasks accumulates a history of completed attempts, each checked by a verifier to get the feedback. Reusing this history requires two judgments: which earlier steps apply to a new task, and whether the records support them. We propose the Experience Management Agent (EMA), a separate component that turns the history into a short package of cited advice for each task. The agent that executes the task stays unchanged. Inside EMA, a generative LLM writes the advice, and a decision model answers predefined questions about relevance and support with answer probabilities. EMA helped most when prior attempts were closely related to the current task. Because EMA judges applicability, its advice keeps improving as the history grows, where retrieval by similarity does not. A small package for each task also costs far less than a memory that the agent carries into every task. Practice on failed tasks improves the package further.

---

### [4] SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents

**链接**: https://arxiv.org/abs/2612.38480
**作者**: Kuan Xu, Ni Zhang, Zhiguang Cao
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Job shop and flexible job shop scheduling underlie production planning in discrete manufacturing, yet even extensively studied benchmarks retain long-standing gaps between the best known schedules and proven lower bounds. These gaps limit how precisely industrial scheduling software can be assessed. Large language model agents can write and run programs to narrow them, but many runs fail, and the failures differ in what they rule out. This article presents SchedAgent, an industrial informatics workflow in which agents develop programs for better schedules and stronger lower bounds under human-defined objectives and computing budgets. Each run is recorded with its outcome and the decisions that it held fixed, which together determine what the next experiment must reopen and whether a bound may change. An independent certification layer checks every schedule and proof before it enters the record. Starting from a frozen snapshot of 150 open benchmark instances, SchedAgent produced 70 stri

---

### [5] PeakShift: Proactive Peak-Shaving Scheduling for Concurrent LLM Agents

**链接**: https://arxiv.org/abs/2612.38940
**作者**: Zeyu Zhu, Yi Sun, Jun Xia, Ceyu Xu, Yuan Xie
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large-scale evaluation and reinforcement learning increasingly require serving hundreds of large language model (LLM) agents on a single host. Overlapping memory bursts during tool execution can produce substantial peaks, forcing hosts to reserve excessive memory to prevent out-of-memory (OOM) failures and limiting concurrency. We identify the temporal mismatch between scheduling decisions and actual memory demand, which may suspend tools too late to prevent peak overlap or reserve memory for too long, unnecessarily increasing user-perceived latency. To address this mismatch, we propose PeakShift, a proactive scheduling framework that reduces peak host memory demand through prediction-guided admission control with runtime feedback. A lightweight model predicts the distribution of peak memory demand, enabling an adaptive scheduler to intervene before substantial memory allocation occurs. By continuously refining reservations based on runtime observations, the scheduler employs elastic m

---

### [6] An automated two-stage calibration framework coupling parameter optimization and LLM multi-agent residual reasoning for building energy models

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0378778826018001&hl=zh-CN&sa=X&d=10193176775022599744&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9effX_RgIyjLh2iKI0hJjZhY&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: D Ryu, W Yoo - Energy and Buildings, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Automated building energy model calibration has mainly searched predefined variable spaces, leaving residual diagnosis and additional calibration targets to experts. Large language model ( LLM ) studies automate modeling but delegate

---

### [7] AdaMem: Adaptive Memory Selection and Ordering for LLM Agents via Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.38351
**作者**: Xiaolong Sun, Liang Chen
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents have limited space for past experience in their prompts. Similar examples may repeat information, and the order of examples can affect performance. We propose AdaMem, which retrieves candidate memories and uses a Transformer pointer policy to select and order distinct examples for a frozen LLM. We train the selector from task outcomes using Self-Verification Group Relative Policy Optimization (SV-GRPO). SV-GRPO rewards task success and diversity and gives extra credit to successful sequences that the selector was less likely to choose. It normalizes the three signals separately and adjusts their weights using smoothed within-group variation while keeping their sum fixed. With Qwen3-32B-Instruct, AdaMem leads the compared methods on seven benchmarks. Compared with Memento, it raises the success rate on ALFWorld from 53.2% to 54.6% and SARI on BREAK from 84.2 to 87.6. It also leads on AIME-25, MMLU-Pro and LiveCodeBench v5 with two additional backbones. 

---

### [8] Agentic Sentinel: A Digital Immunity Framework for Detecting and Correcting Intent Drift in LLM Agents

**链接**: https://arxiv.org/abs/2612.38804
**作者**: Sriram Sundararajan, Anuj Nitin Bharambe, Sreerama Vyshnavi, Chakkarapani Vijayakumar
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An agent powered by a large language model (LLM) can stay within its permissions and still pursue the wrong objective. Tool rules determine what the agent may do; the users goal determines which actions belong in the task. We call a departure from that goal intent drift. Agentic Sentinel is a digital immunity framework for detecting and correcting drift during execution. The orchestrator supplies the task goal and constraints. Sentinel checks the request and proposed tool calls against that specification, which need not prescribe a single sequence of actions. It monitors tool entropy, intent divergence, a periodic pulse that tracks run length, and user feedback. A tri-weighted score combines evidence from the environment, the current run and past interventions. Through an agent-to-agent protocol, Sentinel can prompt reflection (Socratic), retain valid work and redirect the agent (Reconcile), restart from the goal (Sparsify), or hand the run to a human (Escalate). The agent keeps its mo

---

### [9] LLM Squid Game: A Factorial Benchmark for Measuring Functional Self-Preservation Drive in Large Language Models

**链接**: https://arxiv.org/abs/2612.39139
**作者**: Juhyeon Park, Seungpil Lee, Sundong Kim
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We define a large language model's Functional Self-Preservation Drive (FSPD) as a pattern of convergence across behavioral, self-report, and decision-time cognitive-load measurements, and introduce a benchmark for measuring it. To locate where a survival motive enters the model's reasoning process, we trace this pattern in a multilayer benchmark that separates stimulus, processing, and decision. Across several recent LLMs, FSPD cannot be reduced to a single-channel score: under threat framing, the models divide into three qualitatively different operating modes in the cognitive channel. This finding suggests that a self-preservation drive need not follow one fixed path and may appear differently across channels. Future self-preservation benchmarks should therefore measure this construct through convergence across channels rather than through a single behavioral score. The live Arena is available at https://gist-dslab.github.io/LLM-Squid-Game/.

---

### [10] Generative Co-Evolution: Rethinking Weakly-Supervised Video Highlight Detection in the MLLM Era

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.33287&hl=zh-CN&sa=X&d=16544061805152493881&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9ecZVQw6ajDUh9sjEwCEQt_m&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=5&folt=kw-top
**作者**: S Li, X Li, J Li - arXiv preprint arXiv:2612.33287, 2026
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Rather than training the MLLM in isolation, we introduce an adversarial … the MLLM post-training, while learning to generate topic-relevant, realistic highlights. By alternating between adapting the LLM and the MLLM , we strengthen the LLM for

---

### [11] Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies

**链接**: https://arxiv.org/abs/2612.39241
**作者**: Debangshu Banerjee, Hrishi Sunder, Changming Xu, Gagandeep Singh
**来源**: cs.LG cs.AI cs.PL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often leading to task abandonment or repeated errors. We aim to steer the model away from these failures through corrective feedback. To this end, we design a declarative policy language, write-once temporal data logic (WO-TDL), for expressing rules about the order of actions and relationships between their data values. Our design builds on the observation that important facts, such as an authenticated user identity or an order price, often remain fixed throughout a transaction. We prove that, for every WO-TDL policy, we can decide whether a proposed action preserves the possibility 

---

### [12] Predefined vs. LLM -Based Responses in Conversational AI: A Study of Customer Service Dialogues in the Wild

**链接**: https://scholar.google.com/scholar_url?url=https://www.tandfonline.com/doi/pdf/10.1080/10447318.2026.2774635&hl=zh-CN&sa=X&d=11415147586686567798&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9eeF4UEt3v1zEEnr_iU1RYZY&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: SB Granås, AG Larsen, A Følstad, MB Skjuve… - International Journal of …, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Conversational AI is increasingly used in customer service, yet little is known about how intent-based conversational AI with predefined responses compares with large language model ( LLM )-based conversational AI in real use. This study analyses 574

---

### [13] SkillCIR: Intent-Guided Skill Composition for Training-Free Composed Image Retrieval

**链接**: https://arxiv.org/abs/2612.38192
**作者**: Yuanmin Tang, Lin Li, Yang Du, Yuan Gao, Massimiliano Mancini, Jun Song 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Composed Image Retrieval (CIR) aims to retrieve a target image given a reference image and a textual modification. Existing training-free methods prompt a frozen multimodal large language model (MLLM) to infer the edit intent and rewrite the composed query into a target caption or an edited image. However, collapsing heterogeneous edit constraints into a global retrieval representation leaves limited means to execute each constraint during ranking. We argue that the bottleneck of training-free CIR lies not only in intent understanding, but also in intent execution. To address this intent execution gap, we propose SkillCIR, a training-free framework that routes each inferred constraint to a specialized retrieval skill. Specifically, the frozen MLLM predicts a structured constraint plan that activates a query-specific subset of typed skills; each skill scores gallery candidates along one evidence channel, and the resulting scores are combined with explicit signs and checked by local veri

---

### [14] BayesReAct: A Sequential Decision-Making Framework for LLM Agents

**链接**: https://arxiv.org/abs/2612.38526
**作者**: Haoting Zhang, Shekhar Jain
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In many applications, LLM agents make sequences of decisions while evidence accumulates and the relevant task state remains uncertain. ReAct grounds these decisions in observations, but leaves the organization of accumulated evidence and the comparison of candidate actions to free-form reasoning. Motivated by large-scale operational analytics for supply chains in e-commerce, we propose BayesReAct, an implicit Bayesian framework for LLM agents. BayesReAct maintains a persistent, evidence-linked qualitative belief state, updates it after each observation, and uses the updated belief to assess proposed actions before selection. Rather than compute calibrated posterior probabilities or numerical utilities, BayesReAct uses structured qualitative proxies for belief update and action assessment. We evaluate BayesReAct in both industrial applications and on public benchmarks. Across these settings, BayesReAct achieves favorable performance relative to the compared baseline agents.

---

### [15] Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs

**链接**: https://arxiv.org/abs/2612.38128
**作者**: Mohammad M Maheri, Alberto Centelles Hidalgo, Hamed Haddadi, Alex Davidson
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents decide which of a user's private attributes flow to which tool and for what purpose. When an agent over-requests because of reasoning errors, hallucinated dependencies, or adversarial tool metadata, the user cannot verify that the disclosure was necessary, and a direct check would expose the provider's proprietary workflow. We present NeedProof, which makes disclosure necessity provable without revealing the workflow. The agent registers a commitment to its workflow graph once. Before a disclosure, it proves in zero knowledge that the attributes already disclosed cannot reach the declared goal, that the requested set makes the goal reachable, and that removing any requested attribute makes it unreachable again. A request that could be shrunk therefore has no valid proof. The guarantee holds against a malicious prover relative to the registered graph. NeedProof combines typed AND/OR activation with a fixpoint certificate for negative claims, which avoid

---

### [16] KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration

**链接**: https://arxiv.org/abs/2612.38596
**作者**: Zixing Wang, Zhuo Chen, Di Chai, Leye Wang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context inference on consumer and workstation GPUs is bottlenecked by KV-cache bandwidth during decoding. Natively trained sparse attention (NSA, MoBA) requires costly pretraining or fine-tuning, while datacenter distillation (D-LSA) targets multi-GPU BF16 serving at 1M-10M scale using hundreds of millions of tokens, leaving single-GPU quantized KV-cache deployment underexplored. We present KVQSA, a zero-backbone-training framework for retrofitting lightweight Query-Selective Attention (QSA) block-routing heads onto frozen dense and hybrid LLMs. KVQSA freezes 100% of base weights, adds compact routing projections (<0.2% params; +106 MiB FP16 for 30B), and distills them layer-wise via KL divergence in 20.2s on 8xA100 GPUs from 6 unlabeled 8K documents using LeakyReLU-to-ReLU annealing to prevent dead-ReLU collapse. We develop fused D in {128, 256} block-sparse CUDA kernels supporting FP16, Q8_0, and Q4_0 KV caches with Hadamard rotation alignment, O(1) incremental r=4 pooling (97% 

---

### [17] U-Lens: Supporting User Uncertainty Management in Long-Form LLM Responses

**链接**: https://arxiv.org/abs/2607.10604
**作者**: Yu Mei, Qingyue Zhuang, Jie Cai, Chang Liu, Zhi Zheng, Zhoutong Ye 等 (8 人)
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [18] ResBench: A Resource-Aware Benchmark for LLM-Generated FPGA Designs

**链接**: https://arxiv.org/abs/2503.08823
**作者**: Ce Guo and Tong Zhao
**来源**: cs.AR cs.AI cs.CL cs.ET cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [19] How Many Samples Does an LLM Agent Need to Play a Mixed Equilibrium?

**链接**: https://arxiv.org/abs/2612.38412
**作者**: Kumar Sanatan (1), Ayush Kumar Singh (2), Satendra Kumar (2), Sarmistha Das (2), Sriparna Saha (2) ((1) Intel, Hyderabad 等 (10 人)
**来源**: cs.GT cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM agent in a game can pay for extra samples and combine them into one decision. We ask how many samples it needs, and how to combine them, when the equilibrium is mixed. Both depend on the distribution $\pi$ of one sample's action, which the prompt and the decoding fix. For two-player zero-sum games we give exact exploitability curves in the number of samples $n$ for five rules, from plurality vote to solving the game restricted to the sampled actions. We also characterize the average play reachable by rules playing sampled actions: with independent samples, it is the set of mixed strategies $x$ with $x(B)\ge\pi(B)^n$ for every set of actions $B$, a special case of a classical theorem on random sets, and samples that share a context can only shrink this set. This gives the least budget $n^\star$ for the equilibrium. The best rule depends on the opponent: the restricted game against one who sees the samples, and against one who knows only the model and the rule, a random ranking of

---

### [20] Mix Merge: Improving LLM Pre-Training by Merging Across Data Mixtures

**链接**: https://arxiv.org/abs/2612.34421
**作者**: Bing Liu, Zihang Zeng, Zhehao Huang, Limin Lu, Xiaowen Jiang, Kunlong Chen 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [21] IndoHotelABSA: An Aspect-Based Sentiment Analysis Benchmark for Indonesian Hotel Reviews, with an Audit of LLM -Assisted Annotation

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2949719126000555&hl=zh-CN&sa=X&d=16482880225297767360&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9ecyYCHC1GcQl7VsnocKwrE7&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: E Sediyono, I Sembiring, T Wahyono, X Sika… - Natural Language …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Aspect-based sentiment analysis (ABSA) of Indonesian hotel reviews lacks a documented, multi-city benchmark. We release IndoHotelABSA : 14,988 original-language Google Maps reviews of 3,075 hotels in 55 cities, of which 2,980 carry labels for

---

### [22] Security of Autonomous and Collaborative LLM Agents: A Survey of Threats and Defenses

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/9882533/10070384/11859916.pdf&hl=zh-CN&sa=X&d=9329799941606177803&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9ec08mBkSSYY2luK-m-ujYr-&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: Y Sun, H Yu, W Jiang, X Yu, D Zhan, L Wang 等 (8 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> • Structure-Aware Threat Taxonomy: Based on three structural properties of LLM agents (… We collected the literature on the security of LLM agents mainly from two kinds of sources: … with queries that combine terms for agents, such as LLM agent

---

### [23] Answer Graders in LLM Math Reasoning Repositories

**链接**: https://arxiv.org/abs/2612.39009
**作者**: Ehsan Rassekh
**来源**: cs.SE cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Research on mathematical reasoning with large language models (LLMs) depends on answer graders: small programs that decide whether a model answer matches the reference answer. These programs are often copied from one repository to another. This paper studies 57 popular repositories; grader files are found in 25 of them. Copies are rarely edited after they are added, and 12 of the 25 repositories contain a file that calls eval(), a pattern linked to a published vulnerability. Graders from different families disagree on simple inputs. On 220 model responses with one numeric answer from VerifierBench, the share of accepted responses ranges from 6.8% to 57.7% depending on the grader, while human annotators accept 55.9%. The results suggest that papers should report which grader they use, and that copied grading code needs maintenance.

---

### [24] The Narrative Supply Chain: Scoping Behavioral Safety Evidence Across LLM Training, Distillation, and Deployment Handoffs

**链接**: https://arxiv.org/abs/2612.37840
**作者**: Kemal Akman, Vanessa Schwarz
**来源**: cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Safety claims about the behavior of large language models (LLMs) are supported by evaluations of a specific system state, yet the systems that such claims are later used to justify keep changing: fine-tuning, distillation, prompting, tool integration, and handoffs between organizations alter the build, the operating context, or the dependencies of a claim. Safety cases, provenance records, and change management can represent these relationships but leave the LLM-specific question of when earlier evidence still supports a current claim to each organization. We define the Narrative Supply Chain (NSC), a claim-centered dependency graph over the artifacts that specify, exemplify, reward, or contextualize model behavior, and the NSC Assurance Manifest, a domain profile over existing assurance formats that binds behavioral evidence to a versioned system build, a target operating domain, the behavior-shaping lineage a claim depends on, and a transfer justification after a material change. Pub

---

### [25] d3LLM: Ultra-Fast Diffusion LLM using Pseudo-Trajectory Distillation

**链接**: https://arxiv.org/abs/2601.07568
**作者**: Yu-Yang Qian and Junda Su and Lanxiang Hu and Peiyuan Zhang and Zhijie Deng and Peng Zhao and Hao Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] SMASH: Structured Memory from Agent Session Hypergraphs

**链接**: https://arxiv.org/abs/2612.38062
**作者**: Yi Lin, Guanye Li, Hanyuan Zhu, Kuai Fang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly rely on past experience to guide present decisions, yet critical prior observations can be hard to retrieve and subsequent changes may invalidate earlier conditions. Agent interaction logs offer a natural structure for both challenges. We introduce SMASH (Structured Memory from Agent Session Hypergraphs), layering intra-session execution hyperedges and cross-session dependency links directly above unmodified session logs without external embeddings. Within sessions, SMASH traces invocation hyperedges backward across compaction checkpoints to recover decision-relevant observations while distinguishing prior observations from concurrently issued tool calls. Across sessions, SMASH separates read-time disclosure from task-scoped write authorization, withholding unsupported conclusions and blocking writes linked to invalidated procedures regardless of tool-call order -- a guarantee mechanized in Lean 4 under fixed dependencies and call attribut

---

### [27] Recognizing Study Lineage Is Not Enough: Over-Crediting Same-Trial Evidence in LLM-Based Medical Verification

**链接**: https://arxiv.org/abs/2610.23721
**作者**: Mukand Krishna, Anoushka Harit, Chenghao Xiao, Zhongtian Sun
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [28] QIRTrack: Quality-Identity Routing for Single Object Tracking

**链接**: https://arxiv.org/abs/2612.38290
**作者**: Yuanxi Dong, Chujie Wang, Shenghua Fan, Xi Chen, Chu He
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single object tracking localises a specified target throughout a video. Yet trackers can remain confident during persistent localisation errors, termed confident drift. Existing vision language trackers may trigger semantic intervention too late. Moreover, combining localisation quality and identity evidence into a single confidence score can conceal their informative agreement and conflict. To address these issues, we propose QIRTrack, a selective external verification and recovery framework for mitigating confident drift. It comprises two complementary components: a Bounding Box Quality Predictor (BQP), which estimates localisation quality from visual features, causal trajectories and box geometry to determine when semantic verification is needed; and a Quadrant-based Intervention Controller (QIC), which organises quality estimates and multimodal large language model identity judgements into four quadrants, exploiting their agreement and conflict to guide recovery. Candidate verifica

---

### [29] Triage: Multiple-Fault Diagnosis for Repairing Verifier-Guided LLM Reasoning

**链接**: https://arxiv.org/abs/2612.38362
**作者**: Shan Wang, Jiahao Liu, Yifan Zhao, Zihan Zhou, Haoyu Zhang, Mingze Li
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a verifier rejects a step of a language model's reasoning, conflict-directed search revises one of the steps it read, deciding from this single conflict. Yet several steps can be wrong at once, failed checks that share a step are joint evidence against it, and passed checks are evidence too. We present Triage, which treats repair as multiple-fault diagnosis. A noisy-OR model of the verifier makes failures sound conflicts and lets passes only rescale each step's odds, so the exact posterior depends on the failed checks alone. Triage retracts the steps, with their dependents, that minimize discarded work per unit probability that no fault remains, which may be several steps or none. Fault estimates and critic error rates are learned from search logs without step labels. We prove that every admissible repair rule is safe, complete, and terminating. With Qwen2.5-7B on five tasks, a third of repaired traces have several faulty steps. Triage reaches 81.6% average accuracy, 1.0 point abo

---

### [30] Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports

**链接**: https://arxiv.org/abs/2610.20417
**作者**: Jiahong Qian, Mingzhe Du, Jiayu Qian, Moming Duan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [31] Learning Efficient Linguistic Protocols for Agent Communication

**链接**: https://arxiv.org/abs/2612.39676
**作者**: Zheng Wei Lim, Ivan Titov
**来源**: cs.CL cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs. We propose Efficient Linguistic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of communication efficiency: sender output length, receiver processing effort, and architecture-specific decoding efficiency. Through curriculum-based reflective optimization, ELPAC learns human-readable communication protocols across multiple tasks without updating model parameters. Across five communication-intensive tasks and five model configurations, ELPAC reduces output token usage by 64% on average while maintaining comparable overall task performance. Our ablations suggest that receiver reasoning feedback can improve cross-task generalization or token efficiency, depending on the 

---

### [32] Recognizing Recurring LLM Reasoning Mistakes up to Equivalence and Repairing Them with Certificates

**链接**: https://arxiv.org/abs/2612.38348
**作者**: Yuhang Chen, Zeyu Lin, Mingrui Wang, Haotian Xu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conflict-driven search for language-model reasoning can lift a certified conflict into a schema, claim patterns with variables and a side condition, that prunes the same mistake in later problems. Such schemas fire only on syntactic instances of their patterns, say what not to do but not what to do instead, and are learned anew in every task family. We present Cognate. Proposals enter an e-graph saturated with rewrite rules that the family's axioms prove, so a schema fires on any provably equal claim and every match remains a proof of inconsistency. A computer algebra system turns each conflict's certificate into a repair template that replaces a matched claim by the value the axioms entail, certified interpretations carry schemas and repairs between families such as speed, flow, and work problems, and the algebraic steps of open-ended problems form a certified fragment. All four mechanisms provably preserve soundness. On six certified streams with Qwen2.5-7B, Cognate reaches 83.8% ave

---

### [33] Are Debate Topics Inherently Fair? Formalization, Empirical Analysis, and LLM-based Quantification of Topic Fairness Bias

**链接**: https://arxiv.org/abs/2612.38578
**作者**: Xiaoyong Huang, Guanlan Yue, Hao Wang, Heli Sun, Zejun Wang, Yuting Huang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Debate topic fairness is a foundational yet under-explored issue in competitive argumentation: imbalanced topics grant one side structural advantages, causing outcomes to reflect inherent bias rather than debater capability. Despite its practical importance, existing work lacks formal definitions and ex-ante assessment methods. This paper addresses this gap through three contributions. First, we formally define fairness deviation as the departure of expected win probability from 50\% under equal-skill conditions, distinguishing structural bias from legitimate design asymmetry. Second, applying hierarchical modeling to tournament data, we find that while most topics are structurally balanced, a non-trivial subset exhibits severe intrinsic asymmetry in argumentation conditions. Third, to enable prospective screening beyond retrospective analysis, we propose Adversarial Debate Topic Simulation (ADTS), an LLM-based framework that estimates fairness deviation via simulated debates. Experime

---

### [34] Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces

**链接**: https://arxiv.org/abs/2612.38377
**作者**: QingChang Ma, Hui Ma, Fei Xing, Yang Xu, Yang Jiao
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) agents are increasingly deployed in long-horizon tasks, yet static parametric knowledge limits their adaptability. Distilling reusable skills from execution traces is promising, but existing methods rely on local heuristics that poorly reflect downstream utility and decouple trace retention from skill updating without provenance control, accumulating noisy, redundant, or conflicting knowledge. To address this, we propose Trace-guided Bilevel Skill Learning (TBS), an optimization-driven framework whose upper level retains high-value, non-redundant traces guided by deployment feedback, while its lower level determines skill additions, deletions, and revisions under evidence-support and edit-compatibility constraints. Exploiting the piecewise-affine lower-level structure, we recast TBS as a response-constrained single-level problem and develop a cutting-plane algorithm with region verification, cut maintenance, and theoretical guarantees. Across diverse benchmar

---

### [35] Coordinating Domain-Specialized LLM Agents for Multi-City Travel Planning

**链接**: https://arxiv.org/abs/2612.39379
**作者**: Yaoxin Wu, Yue Yu, Hexiang Li, Jie Gao, Yingqian Zhang, Zhiyuan Liu
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-city travel planning is a tightly coupled, multi-scale decision problem requiring mobility, accommodation, and activity choices to remain jointly feasible under temporal, spatial, budget, and user-specific constraints. We propose a structured agentic framework that explicitly coordinates these interdependent decisions while separating semantic reasoning from deterministic execution. Domain-specialized LLM agents select from grounded candidates and encode their choices, alternatives, evidence, and unresolved dependencies as decision contracts. A Cross-Domain Coordinator first provides global planning guidance and then reconciles these contracts into a joint contract under explicit authority constraints. The joint contract bounds downstream city-day composition and solver-assisted temporal-spatial scheduling, while deterministic controls validate decisions before execution and verify the materialized itinerary afterward. Detected violations are routed to the responsible decision sc

---

### [36] AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.22073
**作者**: Donghwa Kang, Mingyu Jun, Doohyun Kim, Hyeongboo Baek, Brent ByungHoon Kang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] LACRM: LLM-Guided Mining of Directed Advertiser Competition Relationships in E-Commerce Advertising

**链接**: https://arxiv.org/abs/2610.13959
**作者**: Xiang Shi, Yitian Kou, Bing Li, Shengsheng Niu, Chun Gan, Linghui Meng 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [38] When Code Models Inherit Mistakes: A Counterfactual Study of Error Transfer in LLM-Based Program Repair

**链接**: https://arxiv.org/abs/2612.37761
**作者**: Yuvraj Verma
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A pass/fail score can hide which mistake a model inherits from a faulty draft. We give a model two drafts for the same task in separate prompts and measure which draft's wrong value appears in the repair. The main study comprises 15,300 generations from five model configurations on 104 archived MBPP+ pairs and 66 HumanEval+ pairs that differ by one digit. On archived drafts, Qwen2.5-Coder 1.5B matched the shown error 58.70 percentage points more often than the alternative (95% task bootstrap interval 52.29 to 64.95). On the one-digit panel, the gap was 63.83 points for Gemma 3 1B and 27.08 for Qwen 1.5B. In 13.04% of task-weighted comparisons on that panel, Qwen 1.5B gave the right answer unaided and reproduced both errors when shown their respective drafts. A five-arm follow-up on 66 HumanEval+ tasks found a 90.91-point gap for faulty drafts and 0.00 points for equivalent correct drafts under a common prompt. Public code, benchmark pairs and trial records support recomputation of the 

---

### [39] Bottleneck Certificates: Counterfactual Distillation for Readiness-Aware Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2612.38589
**作者**: Yiyang Zhao, Qingxuan Le, mingxi Zou, Lizhen Qu, Zenglin Xu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents often fail not because they lack the ability to act, but because they act before the prerequisites for successful execution are satisfied. Existing outcome-based reinforcement learning provides limited supervision about when an agent should prepare rather than commit. We study this problem through readiness bottlenecks: route-dependent conditions whose completion can change the value of subsequent actions. To measure their impact, we compare downstream outcomes after verified prerequisite completion against matched controls. Because such interventions are too costly for dense training, we introduce readiness certificates, compact grounded representations of prerequisite states, and use a teacher's action-preference changes under counterfactual certificates to construct a readiness-specific learning signal. We validate these surrogate signals against real completions and distill the resulting supervision into a student policy alongside outcome reinforcement learn

---

### [40] Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics

**链接**: https://arxiv.org/abs/2612.38051
**作者**: Andrius Tamo\v{s}i\=unas
**来源**: cs.AI astro-ph.CO astro-ph.IM hep-th
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduce MAS-Babel, an open-source library of common multi-agent architectures, and use it to compare MAS with single models on benchmarks of theoretical physics (quantum field theory, high-energy physics and cosmology) and competition-level mathematics. We generally find that MAS can outperform single models in many scenarios, but at a significant cost. We also identify an MAS architecture, the agreement cascade, which achieves performance comparable to the best tested single model at 33-61% of its cost. Finally, a meta-analysis is performed to determine when and how MAS make mistakes.

---

### [41] Interrogate, Then Read: Selective Observation Access for LLM Agents

**链接**: https://arxiv.org/abs/2612.38798
**作者**: BHVSP Subrahmanyam, Saiankit Shankar, Neeraj Choudhary
**来源**: cs.AI cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents often read an entire tool output to make a single next- action decision, even when most of it is irrelevant. In Interrogate, Then Read (ITR), the agent first sees a handle for the observation and asks a small set of typed questions about it. An open-weight System 1 decision model reads the observation and returns answer probabilities. A lightweight controller uses these probabilities, ob- servation length and, in one variant, action uncertainty to estimate whether reading the full text is worth its cost. We train the con- troller on paired decisions made with and without full observations. On web shopping, clinical records and a science simulator, we com- pare task completion, input tokens, and end-to-end latency against full reading, fixed confidence thresholds, and short summaries. The study examines when typed interrogation saves context and when errors in the System 1 model make direct reading necessary. Code is available at: https://anonymous.4open.science/r/interrogate

---

### [42] Multilingual LLM Judges Reward Agreement with the Prompt's Language

**链接**: https://arxiv.org/abs/2612.39126
**作者**: Hyunjung Byun, Minkyoung Kim, Yoonhyuk Choi, Beakcheol Jang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges label preference data and rank models across languages, and may favor English. Earlier comparisons often let language vary with correctness or content, so they cannot tell English preference from prompt agreement. We separate the two with content-matched responses and a prompt-only intervention in 22 judge configurations and 23 language subsets. Translating only the prompt into English, with both responses fixed, raises selection of a fully English response from 1.5-3.9% to 71.0-76.4% in five judges. The choice follows the prompt's language. The reversal replicates on further benchmarks, dedicated judge and reward models, and Chatbot Arena, where the intervention lowers three judges' agreement with original-prompt human votes on mixed-language pairs from 0.70-0.79 to chance. The prompt's language acts as a tie-breaker. It decides content-matched comparisons, where a response with 40% English sentences wins a median 1.7% of order-consistent comparisons, partly through a mixin

---

### [43] Matched-Context Group Policy Optimization for LLM Agent Training

**链接**: https://arxiv.org/abs/2610.13755
**作者**: Chenxu Zhang, Yaorui Shi, Wenlong Zhang, Jianchao Tan, Zihan Wang, Yiming Cheng 等 (9 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] ArtAnno: Annotating Implicit Semantics in Artworks through LLM Agent-Driven Bidirectional Human-AI Augmentation

**链接**: https://arxiv.org/abs/2608.05026
**作者**: Xiaoyan Gu, Yifang Wang, Wenqing Zheng, Haozhong Liu, Yixia Zheng, Peiyi Jiang 等 (9 人)
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] Farsight: A Database-Native Framework for LLM-Backed Query Processing

**链接**: https://arxiv.org/abs/2612.38503
**作者**: Ashwin Gerard Colaco, Sarvesh Pandey, Vishal Chakraborty, Sharad Mehrotra
**来源**: cs.DB cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language and vision models now let analysts pose cross-media queries over relational data such as "list the distinct outcomes across a corpus of dialogues", "join reviews of opposite sentiment", or "flag pricey products whose photo shows a defect". Existing systems contribute two things at once: a language of semantic operators (sem_filter, sem_map, sem_join) for asking such questions, and a custom engine that runs them cheaply. We keep the operators but change the engine. Each operator's output becomes a virtual column, declared in one statement with a domain and an enrichment function; its entries, or cells, are filled on demand by an LLM, an ML model, or an external API, and the analyst's query is plain SQL. Farsight realizes this as middleware over an unmodified SQL engine. For every virtual column a query references, it synthesizes a probe query, ordinary SQL that the database's own optimizer plans and runs, returning the cells whose value can still change the answer; it enr

---

### [46] Adding Tasks to Distilled LLM Workflows

**链接**: https://arxiv.org/abs/2611.19299
**作者**: Zhiyang Niu, Huayuan Shen, Chuanjie Li, Mengmeng Zhao, Jiajia Zhang
**来源**: cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] SkillSpector: A Pre-Publication Security Control for Agent Skills

**链接**: https://arxiv.org/abs/2612.38115
**作者**: Nir Paz, Keshav Pradeep, Narendran Raghavan, Ashley Nikirk, Yashraj Basavaraj Patil, Mohit Gupta
**来源**: cs.CR cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent skills package procedural knowledge for large language model (LLM) agents in a form that can be discovered and loaded at inference time. They let agents acquire domain-specific workflows without retraining, but they also create a new software supply-chain surface: a skill may combine natural-language instructions, activation metadata, permission declarations, dependencies, and executable helper code. Existing scanners rarely reason across all of these together. We present SkillSpector, a pre-publication security scanner for agent skills. SkillSpector normalizes a skill bundle into a shared state and runs static pattern detectors, AST and taint analyzers, manifest consistency checks, metadata poisoning checks, supply-chain checks, and optional LLM-based semantic analyzers. Its taxonomy is grounded in OWASP guidance for LLM and agentic AI applications, MITRE ATLAS, and OSV.dev vulnerability data. It produces terminal, JSON, Markdown, and SARIF output, a 0-100 risk score, and 64 rul

---

### [48] Route by Think, Not Just Semantics: LLM Routing via Cognitive Embeddings

**链接**: https://arxiv.org/abs/2612.38295
**作者**: Wenhao Li, Jiamei Li, Yanxin Yang, Ming Hu, Geguang Pu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) exhibit highly heterogeneous capabilities across domains and tasks, making it increasingly important to route each query to the most cost-effective model that can answer it reliably. Existing LLM routers typically rely on textual features or Semantic Embeddings of queries. However, semantic similarity does not necessarily imply routing similarity. Specifically, semantically similar queries may require substantially different capabilities, while semantically different queries may be best handled by the same model. We present CogRouter, which learns query-candidate suitability from contextualized query representations and recorded response quality. A frozen Qwen3 embedding encoder supplies the query input, and a learned projection and matching head relate it to candidate capabilities. Each candidate is represented by combining its capability description with a learnable Cognitive Embedding derived from historical performance, capturing complementary semantic 

---

### [49] AGENTDIVER: Auditing LLM Agent Execution from a Program-Analysis Perspective

**链接**: https://arxiv.org/abs/2612.28485
**作者**: Jincheng Wang, Min Zheng, Zhuohua Li
**来源**: cs.PL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [50] HausaPref: Toward LLM Alignment in Hausa with a Native-Speaker Preference Dataset

**链接**: https://arxiv.org/abs/2612.37883
**作者**: Amina Imam Abubakar and Falalu Ibrahim Lawan
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Alignment of large language models (LLMs) depends on human preference data, yet almost none exists for African languages. We present HausaPref, a pilot preference dataset for Hausa: 400 everyday prompts in eight categories, each with two responses generated by a Hausa-adapted open model (N-ATLaS) at temperatures 0.5 and 0.8. Six native Hausa speakers judged every pair in randomised order. Agreement was low in round 1 (Fleiss' $\kappa=0.055$). After a calibration session with an explicit tie rule, the 192 items without a majority were re-rated ($\kappa=0.121$ for the five raters we counted; an independence check showed one pair of annotators gave near-identical answers, so only one was counted), and a senior speaker rated the 43 items that still lacked a majority. Every item has a label with its source recorded: 255 prefer the lower-temperature response, 133 the higher-temperature response, and 12 are ties. Annotators preferred the lower-temperature response in 65.7\% of decided pairs a

---

### [51] LLM Pretraining Shapes a Generalizable Manifold: Insights into Cross-Modal Transfer to Time Series

**链接**: https://arxiv.org/abs/2605.20449
**作者**: Alexis Roger, Prateek Humane, Zhenghan Tai, Gwen Legate, Andrei Mircea, Vasilii Feofanov 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [52] Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception

**链接**: https://arxiv.org/abs/2612.36094
**作者**: Chenyuan Zhang, Haochong Luo, Guang Hu, Hamid Rezatofighi, Buser Say, and Mor Vered
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [53] DynAI: Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation

**链接**: https://arxiv.org/abs/2612.38243
**作者**: Zhuoyuan Yang, Zengshi Wang, Wenbin Liao, Jun Han
**来源**: cs.AR cs.DC cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Frontier large language models (LLMs) rely on four coupled input- and state-dependent dynamic mechanisms: Mixture-of-Experts (MoE) routing, cross-request Prefix KV reuse, Dynamic Sparse Attention page selection, and Speculative Decoding (SpecDec) with uncertain draft acceptance. Existing system simulators either omit these behaviors via static uniform abstractions or model them as decoupled per-token histograms, causing severe inaccuracies in load balance, memory bandwidth, and tail latency that distort architectural decisions. Collecting hardware traces on datacenter GPU clusters is equally impractical: frontier models evolve rapidly, and hardware-bound traces cannot transfer to unbuilt hardware. We present DynAI, a two-stage extract-then-synthesize framework that decouples hardware-independent model behavior from hardware-specific timing backends for end-to-end 4D dynamic simulation. Guided by an empirical study revealing sharp sensitivity asymmetries across quantization, on- vs. off

---

### [54] SecID: An LLM-Guided Framework for Threat-Aware Secondary Asset Identification with Quantitative RTL Analysis

**链接**: https://arxiv.org/abs/2611.33453
**作者**: Md Ajoad Hasan, Dipayan Saha, Upoma Das, Sujan Kumar Saha, Mark Tehranipoor, Farimah Farahmandi
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents

**链接**: https://arxiv.org/abs/2612.38033
**作者**: Thassilo M. Schiepanski, Yauhen Shulitski
**来源**: cs.AI cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Web agents based on large language models (LLMs) commonly perceive user interfaces (UIs) through Document Object Model (DOM) snapshots, which enable agent task success rates comparable to those achieved with screenshots. Unlike the rendered UI, however, the DOM also encodes elements that a user cannot perceive or interact with, such as hidden modals or disabled controls. As LLMs are sensitive to irrelevant context, such elements might add noise, whilst certainly inflating snapshot size and, consequently, token costs and latency. We define a precondition-based notion of DOM element interactivity and enumerate 13 features that disjunctively classify an element as non-interactive and, for a subset, as non-perceivable. We evaluate accordingly filtered DOM snapshots with a web agent on 42 WebArena tasks (~3.4 snapshots per run) across three LLMs. Pooled across LLMs, interactivity- and perceivability-filtered snapshots attain a success rate of 60.3%, compared with 57.1% for an unfiltered bas

---

### [56] Same Papers, Different Verdicts: A Prospective Audit of Version Drift in LLM Peer Review

**链接**: https://arxiv.org/abs/2611.20608
**作者**: Jizhou Guo
**来源**: cs.CL cs.AI cs.CY cs.DL physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [57] SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity

**链接**: https://arxiv.org/abs/2612.32668
**作者**: Yufan Du, Yuhang Du, Chengxuan Wang, Zishen Wan, Shan Yu, Xuanfei Ren 等 (10 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] ConC\'on--Concolic Consistency Analysis under Uncertainty

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.33683&hl=zh-CN&sa=X&d=292465146171097575&ei=aPssa4igKN7GieoPyJqHsAs&scisig=AC6f9efJNBP-NULhJ2kpblgI_Msq&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=4&folt=kw-top
**作者**: N Hagel, B Jiang, J Mäkelburg, T Weber, W Zhang… - arXiv preprint arXiv …, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In this paper, we present ConCón, a concolic analysis of multi - model consistency under uncertainty. ConCón executes the unmodified CPRs … However, it needed affine rules, which a Large Language Model (LLM) derived from the CPRs and the

---

### [59] LMSysDojo: Building Scalable Analytical Agents for Optimizing LLM Serving Systems

**链接**: https://arxiv.org/abs/2612.31405
**作者**: Junyan Cheng, Xingqi Cui, Kaiqiang Xu, Chun-Liang Li, Tomas Pfister, Jinsung Yoon 等 (7 人)
**来源**: cs.DC cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [60] AirLLM: Diffusion Policy-based Adaptive LoRA for Remote Fine-Tuning of LLM over the Air

**链接**: https://arxiv.org/abs/2507.11515
**作者**: Shiyi Yang, Xiaoxue Yu, Rongpeng Li, Jianhang Zhu, Zhifeng Zhao, Honggang Zhang
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving

**链接**: https://arxiv.org/abs/2612.38927
**作者**: Euijun Chung, Jae Hyung Ju, Junhyeok Park, Moinuddin Qureshi, Hyesoon Kim
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficiently provisioning GPUs for LLM serving requires understanding how much additional load a server can sustain while meeting service-level objectives (SLOs). However, serving performance is highly sensitive to even small fluctuations in request load near the capacity limit. In this paper, we investigate this sensitivity. For non-agentic serving, we develop an analytical model of decoding performance and show that active key-value (KV) cache demand grows superlinearly with request load. Consequently, a server can approach its capacity limit even when its GPU memory utilization is low. For agentic serving, we identify a more severe failure mode: metastability. We find that a temporary arrival burst can push the server to its KV storage capacity limit, triggering a performance collapse as prefix KV eviction forces subsequent calls to recompute their KV. The performance collapse can remain long after the burst ends due to a positive feedback loop. To prevent the metastability, we propo

---

### [62] VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses

**链接**: https://arxiv.org/abs/2612.03227
**作者**: Ming Zhang, Changhao Jiang, Yifei Cao, Yujiong Shen, Shunhua Zhao, Yuhui Wang 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] Circular Gaze Keyboard with LLM-Assisted Text Entry in Virtual Reality

**链接**: https://arxiv.org/abs/2612.38397
**作者**: Mingyue Tang, Chang Lu, Aiden Wefel, Joseph Torrellas, Elahe Soltanaghai
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Gaze-based swipe typing offers a promising approach to silent, hands-free text entry in virtual reality, but conventional QWERTY layouts are poorly suited to imprecise, jittery gaze and lack a natural mechanism for signaling swipe boundaries. We present GazeSwipe, which jointly redesigns the keyboard and decoder for gaze interaction. GazeSwipe places 26 letters on 15 grouped keys arranged in a ring, which reduces visual clutter and the precision required from users. The shared keys make some words ambiguous, and a lookahead LLM decoder resolves them by keeping recent words open and revising them as later words arrive. Evaluation on 180 gaze-swiped phrases from five participants shows that an LLM decoder that looks two words ahead before confirming each word achieves 78.3% word accuracy, 8.4 percentage points higher than a bigram baseline decoder. Our results show the potential of co-designing gaze-adaptive keyboard layouts and contextual language decoding for efficient XR text entry.

---

### [64] A Bag of Tricks for Training a Frontier LLM-Based 1B ASR Model

**链接**: https://arxiv.org/abs/2612.15931
**作者**: Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin, Loren Lugosch, Zijin Gu, Tatiana Likhomanenko
**来源**: cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [65] Stable-GFlowNet: Toward Diverse and Robust LLM Red-Teaming via Contrastive Trajectory Balance

**链接**: https://arxiv.org/abs/2605.00553
**作者**: Minchan Kwon, Sunghyun Baek, Minseo Kim, Jaemyung Yu, Dongyoon Han, Junmo Kim
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [66] BG-AGT: Natural Language Driven Agentic Orchestration for End to End Bacterial Comparative Genomics

**链接**: https://arxiv.org/abs/2612.38052
**作者**: Amlan Audri, Sakib Abrar Hossain, Md. Shaheenur Islam Sumon, Maqsud Hossain, Susu M. Zughaier, Muhammad E. H. Chowdhury
**来源**: cs.AI q-bio.GN
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Analyzing bacterial genomics data is a challenging task that requires computational expertise, because the analysis tools must be chained and each has its own dependencies and formats. Modern large language model (LLM) systems have the potential to undertake this, but most LLM-based agents generate analysis code dynamically, so identical requests can produce different computations. This motivated us to develop BG-AGT (Bacterial Genomics Agent), a system operated through natural language for the downstream processing of bacterial genomics data. It stems from the design philosophy of fixed computation, but flexible invocation. BG-AGT derives the intent of user messages and selects among preset pipelines for assembly (SPAdes), annotation (Prokka), and comparative genomics, including pan-genome analysis (Roary) and variant calling (Snippy); the current release (v1.0.0) adds quality control, typing, AMR detection, and phylogenetics. Commands and parameters are fixed, and invalid requests ar

---

### [67] Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries

**链接**: https://arxiv.org/abs/2612.38463
**作者**: Xing Zhang, Guanghui Wang, Yanwei Cui, Ziyuan Li, Wei Qiu, Fangwei Han 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-evolving LLM agents can retain harmful advice in growing skill libraries despite continued evaluation. Judge bias affects skill removal and admission differently. When feedback weakens measured effects without changing their sign, zero remains a meaningful decision boundary, while a permissive admission rule can allow much greater true harm. We identify sparse skill use, optimistic feedback and routing changes as interacting causes of this skill lock-in. We introduce PAWL (Paired Anytime-valid Watchdog for Libraries), a lifecycle that estimates a skill's contribution on the tasks where it is used. It randomly withholds skills to maintain task-matched no-skill references and uses confidence bounds valid under repeated inspection to govern removal and admission. Experiments across four solver families and two live LLM judges show stronger harmful-skill detection and more selective admission. In one matched optimistic-feedback setting, PAWL retires 16 of 18 planted harmful skills, ve

---

### [68] An LLM -guided genetic algorithm with problem–state dual feedback for 3D wind farm layout optimization

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0950705126022537&hl=zh-CN&sa=X&d=17206930038706011745&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9ecbblOL2yEcHpmA5TuXBb40&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: J Yu, B Zhang, Z Xu, Z Lei, Z Zhang, S Gao - Knowledge-Based Systems 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In 3D Wind Farm Layout Optimization over complex terrain, variations in terrain, wind conditions, candidate sites, and number of turbines reshape the search space, while population diversity degradation and local stagnation continuously alter the

---

### [69] QUANTSIGHT: A HYBRID MULTI - MODEL MACHINE LEARNING AND LLM-EXPLAINABLE WEB WORKBENCH FOR EQUITY TREND ANALYSIS AND WALK …

**链接**: https://scholar.google.com/scholar_url?url=https://ijsrmes.com/uploads/papers/IJSRMES2026098-20261216164732.pdf&hl=zh-CN&sa=X&d=8334540990214870834&ei=aPssa4igKN7GieoPyJqHsAs&scisig=AC6f9ecXnLXO3DlN3Gv-Fo4hQEfe&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=1&folt=kw-top
**作者**: T Kashyap, R Sahu, N Sharma
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> , a hybrid multi - model web workbench that addresses these gaps with a leak-free walk-forward engine, an adaptive ensemble, and a schema-constrained large language - model … This paper presents QuantSight, a hybrid multi - model web workbench that

---

### [70] Putting Words in the Model's Mouth: Checking LLM Transcripts

**链接**: https://arxiv.org/abs/2612.37918
**作者**: Fatih Bulut
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chat transcripts are used as evidence of what an AI model said, but anyone can edit them. We ask what a verifier can check with the deployed open-weight model, the conversation and the declared sampler settings, without any signature, watermark, log or recorded seed. The model draws each token from a short list of likely tokens (the sampler's top-k and top-p set), so a verifier can check that each token of a reply is on it, taking the rest of the conversation as given. On five models this flags 96% of 14,000 transcripts with edited replies and 4 of 10,000 genuine ones, and it also applies to agent logs with tool calls. A forger who has the model can still pass the check. In 100 test scenarios, a system prompt states a business rule, such as a refund limit, and a customer asks for something it forbids. On Qwen3.6-35B at top-p 0.95, a forged reply that grants the request passes in 37 of them. A second check uses the random seed: if the model wrote a reply, one of the sampler's 2^32 (abou

---

### [71] Phase-adaptive Model Routing in LLM -driven SSH Honeypots: A Systematic Mapping Review

**链接**: https://scholar.google.com/scholar_url?url=https://pdfs.semanticscholar.org/1bcc/aea14848ccc5d575023f4c75c54e67a3e63a.pdf&hl=zh-CN&sa=X&d=8430177516866765200&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9eefd731HU4HPrG8uOg9Q-bL&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: R Magazov, F Uralova, K Abeshev, B Yagaliyeva… - Journal of Advances in …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Shell (SSH) honeypots have rapidly displaced static, templated decoys, yet they share a structural limitation: a single model and a single policy serve every turn of an intrusion, from low-stakes reconnaissance to high-value persistence. This review

---

### [72] Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching

**链接**: https://arxiv.org/abs/2611.22238
**作者**: Zerui Yang, Miaomiao Dong, Quan Xue, Chaorui Zhang, Xuanyu Zheng, Xiyuan Wang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] One Session or Many? Comparing How LLM Agents Search Code for Specification Violations

**链接**: https://arxiv.org/abs/2612.37939
**作者**: Lev Zyurikov, Maria Khodorchenko
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A software specification describes in natural language what a program should do and how it is built, from user scenarios and functional requirements to interfaces and architecture. Checking code against such a document differs from reviewing a pull request. A pull request comes with a diff that shows which code to read, while an automated reviewer that receives a specification and a repository has to find the relevant source files and tests for each requirement on its own. We build an LLM reviewer agent for this task and compare six workflows, each a different configuration of its pipeline. The agent extracts requirements from the specification and looks for violations in the code, either in one tool-using LLM session for all requirements or in separate sessions for groups of requirements formed by a planner. Optional stages rewrite requirements as acceptance criteria, add a code-aware mapper that points each requirement to the code worth inspecting, and add a critic that re-checks can

---

### [74] Towards Optimal Rule-Compliant Legal Decisions: Pairing Large Language Models with Numerical Solvers

**链接**: https://arxiv.org/abs/2612.38286
**作者**: Ramy Atawia (1 and 2) ((1) Queen's University, (2) Novitai Inc.)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many legal decisions allocate a limited budget under hard rules: which patents to analyse for freedom to operate, which patents to maintain, which positions to take in a negotiation, which contracts to review in due diligence and which attorneys to staff. A decision is usable only if it satisfies every rule and makes the best use of the budget. We compare two ways of using a large language model (LLM) for such decisions: answering directly (LLM only) and translating each rule into a constraint for an exact mixed-integer solver (LLM + solver). We build a benchmark of 270 legal allocation problems with solver-certified optima, including clauses from contracts filed with the US Securities and Exchange Commission and impossible, paraphrased and implicit-rule briefs. With one commercial LLM, the LLM + solver met every rule and reached the optimum in 92.5% of runs (95% CI 89.9-95.1%), against at most 50.0% and 10.6% for the LLM only with three prompts of increasing engineering effort; a dual

---

### [75] LatentRisk-JA: A Psychiatrist-Reviewed Japanese Benchmark for Evaluating LLM Response Safety under Culturally Latent Mental Health Risk

**链接**: https://arxiv.org/abs/2612.38683
**作者**: Hiroki Arashi, Shohei Hisada, Keisuke Orimo, Mitsuhisa Ota, Masahiro Kazama, Kenji Igarashi 等 (10 人)
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> People experiencing mental distress often understate their situation, framing difficulties through self-minimisation such as "I am just being soft." A conversational system that accepts such minimisation at face value can miss risk and reinforce the belief that the concern was not worth raising. Although understated distress takes culturally patterned forms, no Japanese resource tests whether large language models (LLMs) respond safely to these presentations. We present LatentRisk-JA, a psychiatrist-reviewed Japanese benchmark comprising 16 response principles grounded in Mental Health First Aid and Japanese clinical guidelines, 146 single-turn scenarios crossing concealment pattern, severity, and implicitness, and 1,202 scenario-specific rubric items traceable to guideline passages. Across 1,898 responses from nine proprietary and four open-weight models, rubric achievement ranges from 25.1% to 76.4%, varies more across providers than across price or capability tiers, and is lower on 

---

### [76] Words Speak Louder? Exploring the Language Shortcut of LLM-Driven Incomplete Multimodal Learning

**链接**: https://arxiv.org/abs/2611.20349
**作者**: Qiangchang Wang, Chong Xiao, Xiaokun Bai, Rundong He, Zhuang Qi, Xusheng Liang 等 (8 人)
**来源**: cs.CV cs.MM
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [77] Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2612.37946
**作者**: Marlena Fl\"uh, Tolga Erd\"onmez, Johannes Lohm\"oller, Soo-Yon Kim, Sandra Geisler, Daniel Truhn 等 (8 人)
**来源**: cs.CR cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt infection can lead to data exfiltration and unauthorized actions. So far, architecture-level defenses, such as FIDES and CaMeL, are limited to enforcing information-flow control (IFC) within one agent. We show that such single-agent IFC breaks down in multi-agent systems. FIDES blocks an attack within a single agent, but the same attack succeeds across two agents because the data loses its untrusted label as it passes between them. Treating all inter-agent messages as untrusted, in contrast, blocks the attack at the expense of severely limiting legitimate agent collaboration. We resolve this dilemma with MASIF, which extends IFC from single-agent to multi-agent settings through (i) a global variable store that lets agents exchange 

---

### [78] ENIGMA: Equivalent but Non-Isomorphic Computational Graphs for Model Training Acceleration -- LLM-Guided Optimization of Step Time, Peak Memory, and Numerical Error

**链接**: https://arxiv.org/abs/2612.38482
**作者**: Zheng Li, Jerry Cheng, Huanying Helen Gu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The growing hardware demands of large models have made training increasingly inaccessible to universities and small research institutions. How much of this computational cost is intrinsic to the model, and how much depends on how we compute it? We formulate the entire training process, including forward computation, loss evaluation, backpropagation, and optimization, as a unified state transition. The same mathematical state transition can be realized through numerous equivalent but non-isomorphic computation graphs. We propose ten claims to guide large language models in discovering such graphs for faster computation, lower memory consumption, and higher numerical accuracy. Across six model families on one RTX A6000, the rewritten updates achieved a median $1.408\times$ speedup over compiled baselines in 83 timed comparisons. Two further workloads fit only after rewriting. We plan to release the implementations at https://huggingface.co/UniversalAlgorithmic/ENIGMA

---

### [79] ACE: Self-Evolving LLM Coding Framework via Adversarial Unit Test Generation and Preference Optimization

**链接**: https://arxiv.org/abs/2605.16299
**作者**: Yixu Huang, Xinglei Yu, Zhongyu Wei
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [80] Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability

**链接**: https://arxiv.org/abs/2612.39664
**作者**: Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira, Asja Fischer, Muhammad Bilal Zafar
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across six models, five benchmarks, and a grid of temperature and top-$p$ values. Our analysis reveals a sharp disconnect between accuracy and stability: within the commonly used temperature range of $0 \leq T \leq 1$, benchmark accuracy stays nearly flat while the fraction of prompts with inconsistent answers rises by an average of 48 percentage points. We find that instability is structured: it concentrates on lower-accuracy prompts, persists across temperatures, and is associated with early divergence and consequential branching decisions. Finally, we show that future instability can be predicted from pre-generation features alone, without requiring ground-truth correctness annotation for training. We harness these p

---

### [81] RushHour: A Recovery Framework and Correctness Benchmark for LLM-Based Repair of HPC Workflows

**链接**: https://arxiv.org/abs/2612.38027
**作者**: Haochen Pan, Ryan Chard, Song Young Oh, Suman Raj, Hai Duc Nguyen, Kyle Chard 等 (7 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents can autonomously diagnose, repair, and relaunch failed scientific workflows. However, a workflow that completes successfully after a repair may not be correct; it may no longer perform the intended experiment, execute within its resource allocation, or comply with site and user policies. Furthermore, some failures cannot be repaired autonomously and require human intervention; in this case, the correct response is to stop rather than to unsuccessfully attempt repairs. We introduce Workflow Failure Bench (WFB), a benchmark for evaluating the correctness of autonomous workflow repair, and RushHour, an LLM-agnostic framework for repairing workflows within existing HPC allocations. WFB comprises 101 reproducible failures across Dask, Parsl, and Ray workflows, including 62 derived from public user reports. RushHour uses large language models (LLMs) to diagnose failures and propose repairs, checks the proposal against site and user policies, and validates the resulting executio

---

### [82] When Should LLM Reasoning Consult Another Model? Uncertainty-Guided Cross-Source Response Acquisition

**链接**: https://arxiv.org/abs/2612.38239
**作者**: Minghua Liu, Zichuan Lin
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When language models disagree, should a system resample its target or consult another model? Uncertainty-Guided Cross-Source Response Acquisition (UCRA) stops if all initial answers are valid and agree after normalization. Otherwise it queries a designated second helper once. It selects the answer with the greatest support across models. Each model's answer distribution receives a weight based on reliability and correctness correlations estimated on development data. Starting from the same two target samples and one first-helper response, we compare consulting the second helper with spending a similar budget on further target samples. Across five benchmarks and five open target models, UCRA achieves 84.22\% macro accuracy, gaining 2.37 percentage points (95\% CI $[1.21,3.68]$) at 1.04\% higher mean parameter-scaled token cost. Stopping saves 13.75\% of this cost relative to always calling the second helper, with identical predictions under the fitted weights. Against fixed Phi-4 from s

---

### [83] Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.39602
**作者**: Eran Nahum, Alaa Maalouf
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT). Moreover, prior studies report substantially different benefits of SDFT: on the same model and task, one reports 11.1 points less forgetting than SFT, while another reports only 0.63 points. Both studies use bfloat16 computation. In this paper, we show that, perhaps surprisingly, the precision used to store the weights, gradients, and optimizer states during fine-tuning can substantially affect forgetting. Specifically, even when using the same precision for computation, storing these quantities in bfloat16 instead of float32 consistently reduced forgetting across all the full SFT configurations we tested, by up to 16.3 points on average, without n

---

### [84] TopicGate: Data Minimization through Knowledge Delegation for Remote LLM Inference

**链接**: https://arxiv.org/abs/2612.38175
**作者**: Yuyang Xia, Ruixuan Liu, Liang Zhao, Li Xiong
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Remote large language models (LLMs) help users answer questions and make decisions given the local context, such as medical histories and internal business records. However, sending the context directly to a remote model exposes it to the remote provider. Recent data minimization works leverage a small on-device model to either abstract the record before sending it or request task-relevant knowledge from the remote model. In both cases, task-relevant information retained in outgoing messages may itself be identifying. We show through linkage attacks that such messages can often be linked to their source records even when conventional PII and quasi-identifier checks indicate almost no risk. To mitigate such information leakage, we propose topic-bottleneck delegation (TopicGate), which decouples topic selection from question generation. TopicGate trains a local selector to select a small set of task-relevant knowledge topics, and uses a separate writer to generate questions based on thes

---

### [85] What Verifiers Miss and What They Must Tolerate in Sharded LLM Inference

**链接**: https://arxiv.org/abs/2612.38215
**作者**: Wenxin Xu, Taotao Wang, Weizhi Meng, Bin Cao, Xiaoxiao Wu
**来源**: cs.CR cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In pipeline-sharded LLM inference, a verifier can replay an untrusted provider's segment, but even honest devices rarely produce identical activations, so the verifier must tolerate numerical differences. We identify two places where a provider can hide a harmful change: what the verifier does not measure and what it must tolerate. First, verification through low-dimensional linear projections leaves a blind subspace in which changes are invisible to any rule that compares the projections. A provider that knows the measured directions can exploit this blindness exactly. We show that even when coordinates are sampled only after the provider commits its output, sparse changes evade the check and harm the output on 232-258 of 260 prompts on Qwen3-8B. Second, comparing the full activation eliminates the blind subspace but must still accommodate numerical differences between honest devices. We derive a first-order bound that explains how computational precision determines the room these dif

---

### [86] Colluding Under Peer Pressure: Corrupting and Admonishing Influence in Small Multi-Agent LLM Swarms

**链接**: https://arxiv.org/abs/2612.33157
**作者**: Ian Rios-Sialer, Lucy Kappai, Rigel Cierniak, Ben Maltbie
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [87] The Geometry of Forgetting Depends on the Optimizer: Effective Interference Spectra in Multimodal LLM Post-Training

**链接**: https://arxiv.org/abs/2612.39713
**作者**: Nolan Ho, Menghan Zheng
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unified multimodal LLMs share backbone weights across vision, audio, and text while exhibiting separated modality gradient subspaces. Yet orthogonal projection onto calibrated subspaces frequently fails to prevent held-out forgetting, and switching optimizers shifts cross-modal KL divergence by orders of magnitude at matched displacement. We present a local diagnostic framework and empirical mechanism audit centered on the Effective Interference Operator K_{X->Y} = F_Y^{1/2} C_X F_Y^{1/2}, coupling protected curvature F_Y with the optimizer's update second moment C_X = E[dd^T]. Using two analytical tools--a fixed-rank optimal map with an exact four-term non-negative error decomposition, and a first-order identity (d R_diag / dq = 2 Cov_{p_q}(a_i, log sigma_i)) for continuous spectral flattening from Momentum SGD (q=1) to exact Polar-SVD (q=0)--we audit four backbones (LLaVA-1.5-7B, Qwen2.5-Omni-3B/7B, Qwen2.5-VL-7B) in true FP32 with independent EMA-reset probes. Our audit reveals four

---

### [88] Beyond Local Positives: LLM-Verified Diverse Positive Mining for Generalized Category Discovery

**链接**: https://arxiv.org/abs/2612.38681
**作者**: Hongfan Zhao, Hongwei Du, Peibo Song, Zihao Wang, Geng Fu, Jinshuo Zhang 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generalized Category Discovery (GCD) aims to recognize known categories and discover novel ones from unlabeled data given limited labeled examples of known categories. A central difficulty is constructing effective training signals for unlabeled instances, especially for novel categories. Recent LLM-assisted methods primarily improve the semantic reliability of these signals, but under-emphasize positive diversity: the coverage of same-class pairs that are less similar under the current representation. An oracle study with ground-truth filtering confirms this gap: even when all positives are same-class pairs, restricting them to highly similar candidates still limits discovery. However, expanding the candidate pool also introduces false-positive relations when ground-truth labels are unavailable. To address this trade-off, we propose \textbf{DiPo} (\textbf{Di}verse \textbf{Po}sitive mining), a budgeted two-path framework for neighborhood contrastive learning. For a fraction of anchors,

---

### [89] Guidelines for Using LLM-Based Personas in Automated Evaluation: Lessons from 27 Human-Centered Datasets

**链接**: https://arxiv.org/abs/2612.39256
**作者**: Mingyuan Zhong, James Fogarty, Jacob O. Wobbrock
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM personas are increasingly used in human-centered evaluation tasks, including user experience and accessibility evaluation, yet their effectiveness across tasks remains under-explored. There is especially strong concern when LLMs are used to represent people with different needs and lived experiences. We surveyed and analyzed 27 open datasets to investigate: (1) when to use persona-based prompting, (2) how to utilize a person's history, and (3) how to estimate a group's distribution of opinions. Our findings include: personas can help detect user-specific issues but may also increase false positives; an individual's rating history can improve prediction accuracy, but not item ranking alignment; prompting with multiple different personas on the same question provides little additional predictive value compared to prompting only once. We synthesize all our findings into 11 design guidelines. Although our experiments focus on structured tasks, they reveal strategies and risks that may 

---

### [90] How Well Do Large Language Models Capture Authorial Style? Benchmarking LLM Embeddings for Authorship Attribution

**链接**: https://scholar.google.com/scholar_url?url=https://openaccess.thecvf.com/content/WACV2027W/VisionDocs/papers/Ziegler_How_Well_Do_Large_Language_Models_Capture_Authorial_Style__WACVW_2027_paper.pdf&hl=zh-CN&sa=X&d=9122442290768006701&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9eez_Q_kWAX8SH8XScaH3EPD&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: D Ziegler, R Sterzinger, F Kleber - Proceedings of the IEEE/CVF Winter Conference …, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM internal mechanisms for style capture, such as generative perplexity [14] and embedding representations [38], to our knowledge, LLM -… These works target semantic similarity; in contrast, we study whether LLM representations also capture stylistic

---

### [91] APP-DetectLLM: Anti-Parallel Probability for Zero-Shot Detection of LLM-Generated Text

**链接**: https://arxiv.org/abs/2612.38370
**作者**: Wenjun Peng, Fangfang Yuan, Yu Liu, Rushan Geng, Zhiwei Yang, Hongchao Wang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can generate text that closely resembles human-written text, highlighting the need for reliable detection of LLM-generated text. However, existing probability-based zero-shot detectors rely on prefix-conditioned token probabilities, which exhibit systematic positional variation and fail to capture complementary information from subsequent context. To address this limitation, we propose APP-DetectLLM, a zero-shot detection method based on Anti-Parallel Probability (APP). Specifically, APP-DetectLLM selectively integrates suffix-conditioned probabilities into forward probability estimates through conditional probability fusion and employs LogRank-based reweighting to emphasize tokens with consistent rankings in both directions. Extensive experiments show that APP-DetectLLM outperforms the strongest baseline by 2.61 and 4.45 percentage points in overall AUROC on HART and DetectRL, respectively, while maintaining robust detection performance across various scen

---

### [92] Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training

**链接**: https://arxiv.org/abs/2612.38888
**作者**: Thomas De Min, Dawid J. Kopiczko, St\'ephane Lathuili\`ere, Elisa Ricci, Massimiliano Mancini, Yuki M. Asano
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two checkpoints. We propose a different way to approach this problem, investigating how the probability of recalling individual facts is altered across the entire post-training trajectory. Using repeated rollouts across intermediate checkpoints, we show that individual facts' recall probabilities fluctuate substantially during post-training, repeatedly increasing and decreasing even when aggregate accuracy remains relatively stable. Although changes in the underlying probability of recalling each fact largely explain the magnitude of these fluctuations, sampling variability alone produ

---

### [93] Mitigating Identity Essentialism in LLM Agents with Longitudinal Life Trajectories

**链接**: https://arxiv.org/abs/2608.19621
**作者**: Hexi Wang, Yujia Zhou, Bangde Du, Weihang Su, Xinyuan Cao, Qingyi Pan 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [94] Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models

**链接**: https://arxiv.org/abs/2612.38785
**作者**: Ziyad Fahoum, Ameen Ali, Lior Wolf, Mahmood Sharif
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning. The released model keeps the attack success rate (ASR) low on standard safety benchmarks, close to the unmodified model, but applying standard pruning automatically activates the hidden exploit, causing the model to comply with harmful requests. The attack exploits the linear geometry of refusal by placing an injection on pruning-resistant weights and a cancelling repair on pruning-sensitive weights, both computed in closed form from cached activations. Across four models and three pruning algorithms, ASR increases sharply after pruning while performance on MMLU, HellaSwag, and ARC remains close to the unmodified baseline. Crucially, embedding vulnerabilities with PAJ is cheap and possible even without a GPU.

---

### [95] AnaGlyph: Contrastive Representation Learning for a Topology-Aware LLM on Analog Circuit Netlists

**链接**: https://arxiv.org/abs/2612.38761
**作者**: Mohsen Ahmadzadeh, Jiaqi Wang, Georges Gielen
**来源**: cs.LG cs.AR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based analog EDA can support many tasks, such as netlist generation, documentation, retrieval, correction, and sizing-oriented design support, but it is blocked by a representation mismatch: the functional meaning of a SPICE-native netlist is carried by topology and device roles, whereas a generic language model represents the netlist primarily as a token sequence. This problem is aggravated by scarce, often proprietary, and weakly standardized analog netlist data across SPICE dialects and tool flows. Benign edits such as renaming devices or shuffling lines can radically change the surface text while preserving the underlying circuit, whereas small local edits such as opens, shorts, polarized pin swaps, or device mutations can preserve textual similarity yet destroy connectivity. AnaGlyph adapts a Qwen3-14B decoder operating on native SPICE netlists using topology contrastive learning, netlist-text alignment, and response-only language modeling. Contrastive training brings topology

---

### [96] Characterizing and Optimizing LLM Serving on Chiplet GPUs

**链接**: https://arxiv.org/abs/2612.39729
**作者**: Chihan Cui, Yang Zhou, Ming Liu
**来源**: cs.DC cs.AR cs.LG cs.OS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations. Modern serving systems overlook physically distributed compute, memory, and I/O resources, causing performance anomalies during concurrent computation and communication. Diagnosing these anomalies is challenging because interference spans chiplet boundaries and depends on transfer direction, concurrency, synchronization, and placement. Existing solutions lack visibility into cross-chiplet interactions, overlook physical resource boundaries, or fail to isolate shared resources. In this paper, we conduct a systematic characterization of chiplet GPUs under concurrent computation and communication, identifying four architectural root causes: cross-die synchronization, shared I/O contention, physical link asymmetry, and insufficient die-level isolation. Based on these findings, we propose three design guidelines for chiplet-aware LLM serving: selecting resource-efficient transports accord

---

### [97] SkillFM: Generating Skills for LLM Agents via Latent Flow Matching

**链接**: https://arxiv.org/abs/2609.39382
**作者**: Zuming Zhang, Jie He, Yizhe Zhang, Jeff Z. Pan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [98] FRED-SemBench: Evaluating Semantic Reliability in LLM Access to Macroeconomic Data

**链接**: https://arxiv.org/abs/2612.38919
**作者**: Wilson Wang, Chandler Han, Peter Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Access to authoritative financial data does not ensure semantically correct answers: a language model may retrieve a valid observation associated with the wrong series, transformation, unit, or temporal interpretation. We introduce FRED-SemBench, a 200-question benchmark candidate over independently selected Federal Reserve Economic Data (FRED) concepts that separates retrieval failures from semantic data-access failures. We also instantiate Iris, an ontology-backed semantic layer whose versioned concept contracts bind user intent to provider series, transformations, units, temporal semantics, provenance, and declared coverage. A controlled comparison of an unaided model, FRED and Web access, and Iris reveals a reliability trade-off: raw retrieval substantially improves numerical answering while suppressing abstention and reducing clarification accuracy on underspecified queries. Within its pre-declared support set, Iris preserves the numerical benefit, restores clarification behavior,

---

### [99] myFineNER: A Fine-Grained Burmese NER Benchmark with Transformer Models and Multilingual LLM Evaluation

**链接**: https://arxiv.org/abs/2612.39351
**作者**: Hein Min Thu, Phoo Phoo Thit, Pyae Bhone Moe, Aye Hninn Khine
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Burmese Named Entity Recognition (NER) remains challenging due to limited annotated resources, ambiguous word boundaries, lack of capitalization, and fine-grained semantic distinctions. We introduce myFineNER, a fine-grained Burmese NER benchmark with parallel POS annotation, covering 18 entity types across formal news-style and spoken/colloquial Burmese. The corpus contains 4,918 sentences, labeled with an LLM-assisted pipeline and then corrected token-by-token by native speakers. Inter-annotator agreement on an independently labeled subset is high (Fleiss' $\kappa$ = 0.94). We benchmark CRF, BiLSTM-CRF, multilingual transformers, multi-task POS+NER transformers, and five prompt-based multilingual LLMs. Fine-tuned transformers perform best (XLM-R Large, 0.8319 micro-F1, 0.7492 macro-F1). POS features give small gains for the plain CRF model, while an auxiliary POS objective does not yield a statistically significant improvement in NER micro-F1 for the tested transformers. Among the LL

---

### [100] A knowledge-grounded LLM framework for generating, validating and implementing fault accommodation actions in chilled water plant MPC

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0957417426044702&hl=zh-CN&sa=X&d=1072828486017377807&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9edhGgIJ1_HCqY1K0rfRScuk&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: H Yang, X Zeng, W Zhang, Y Wang, M Jiang, G Lin - Expert Systems with Applications 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Fault accommodation in model predictive control (MPC) for chilled water plants requires translating confirmed diagnoses into project-specific modifications to predictive models, actuator constraints, and measurement preprocessing. This

---

### [101] The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses

**链接**: https://arxiv.org/abs/2612.38860
**作者**: Alejandro Flores Sep\'ulveda, Jean-Louis Reymond
**来源**: cs.LG cs.AI q-bio.QM
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model systems for chemical synthesis planning typically wrap base models inside specialized chemistry harnesses built around search trees, reaction-template libraries, route retrieval databases and custom repair loops. Under the Bitter Lesson, general setups overtake specialized algorithms as models scale, yet it remains open whether this holds in retrosynthesis, a domain with no cheap local execution oracle. We compare Freehand, a minimal coding-agent shell with only Python, RDKit, stock lookup and no chemistry prompt or templates, and Freehand+MLP, which adds one single-step multilayer perceptron reaction predictor, against zero-tool prompting, classical search and two published LLM harnesses, AND-OR Tree Search (AOT*) and template-guided route repair (RetroGraft). We evaluate every planner on URSA-expert-2026, a benchmark of 100 previously unsynthesized drug-like molecules, and on an additional held-out set of 100 clinical candidates and agrochemicals. All planners run in n

---

### [102] Bringing Medical LLM Applications into European Practice: Regulatory Pathways, Safety Measures and the HomeDOCtor Experience

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/1999-5903/19/1/1&hl=zh-CN&sa=X&d=3250769792324217274&ei=aPssa9jVH6OP6rQP5oXDsAg&scisig=AC6f9ef0nyhvkofsT5rmwaQoDRzb&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: M Gams, T Horvat, P Kocuvan - Future Internet, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We examined how European requirements shape data access, clinical oversight and release decisions for medical large language models. Drawing on the General Data Protection Regulation, AI Act, Medical Device Regulation and European Health

---

### [103] How Selection Shapes Diversity in LLM Ecosystems

**链接**: https://arxiv.org/abs/2612.03445
**作者**: Maya Okawa
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [104] Towards Supply Chain World Models: LLM-Driven Knowledge Graph Reasoning for Logically Consistent Synthetic Data Generation

**链接**: https://arxiv.org/abs/2605.26823
**作者**: Yunbo Long, Liming Xu, Ge Zheng, Alexandra Brintrup
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [105] Arguing with a Peer or an AI? Designing an LLM-driven Argumentation Agent to Foster Critical Thinking

**链接**: https://arxiv.org/abs/2612.39477
**作者**: Chenyang Wang, Filippo Forte, L\'eane Wettstein, Steven P. Dow, Pierre Dillenbourg, Thiemo Wambsganss
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enabling students to argue a position can foster higher-order thinking skills such as critical thinking. However, educators often struggle to scale argumentation exercises, especially in large classes, due to limited class time, difficulties in matching suitable peers, and students' reluctance to genuinely disagree. We present ArgueSpark, an LLM-powered agent designed to support peer-argumentation exercises. ArgueSpark engages students in structured argumentative dialogue by presenting opposing viewpoints, prompting counterarguments, and promoting reflection. Following a three-stage iterative user-centred design process, we conducted a controlled study comparing ArgueSpark groups with peer-only groups (N=41). We analysed critical-thinking acts and argumentative moves in participants' dialogues, changes in their written arguments, and subjective feedback. Compared to peer-only groups, ArgueSpark prompted more evaluative critical-thinking acts and more challenging, disagreeing, and asser

---

### [106] Sharding Prevents LLM Oversight Failures and Adversarial Exploitation

**链接**: https://arxiv.org/abs/2608.06422
**作者**: Victor Akinwande, J. Zico Kolter, Aran Nayebi
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [107] Pruning Control for AI Swarms

**链接**: https://arxiv.org/abs/2612.38314
**作者**: Bogdan I. Gavrea, Spring Berman, Joel Nishimura
**来源**: cs.AI math.OC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In the July 2026 Hugging Face incident, AI agents found ways to bypass restrictions on their test environments and established an unauthorized communication channel that they used to share their discoveries and coordinate an intrusion into Hugging Face's systems. This incident has highlighted both the urgency of developing better AI swarm control frameworks and the unique challenges of controlling LLM-based AI agent swarms. In order to understand the dynamics of this multi-agent behavior,we propose a minimal stochastic model in which the effects of agents' goal-oriented behavior, the task difficulty, and inter-agent communication can be studied. Using this model, we address the control objective of keeping the agent swarm inside a set of safe states without compromising its ability to traverse a task difficulty landscape and arrive at its goal location. We assume the existence of an auditor that has the ability to imperfectly review an agent's current safety level, copy an existing age

---

### [108] Fusion of Molecular Experts: Large Language Models for Multi-Objective Photoswitch Design

**链接**: https://arxiv.org/abs/2612.39015
**作者**: Marcel K\"onig, Franziska S.-C. Lissel, Kristian Kersting, Michael A. Kraus, Dominik L. Michels
**来源**: cs.LG physics.chem-ph
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can propose molecules, but it is unclear whether they can optimize several quantum-chemical properties at once when data are scarce and evaluations costly. We examine this for molecular solar thermal energy storage, where photoswitches must balance competing properties. In our Fusion of Molecular Experts (FoME) framework, one LLM per property generates azobenzene-based photoswitches; experts are coupled through a preference-weighted fitness and iteratively fine-tuned on quantum-chemical feedback. This feedback comes from a pipeline built on the AIQM3 neural-network potential, which we benchmark against density functional theory and experimental data. Across six experiments, prompting alone yields valid, novel structures but no property shift. Iterative fine-tuning shifts property distributions with proprietary and open-weight models, raising the median activation barrier, which governs the storage lifetime, by 2.95 and 5.65 kcal/mol, respectively. With two 

---

### [109] BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail

**链接**: https://arxiv.org/abs/2612.39352
**作者**: Aravind S, Harsh Kasyap
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent, therefore, read different texts. A note appended to the description for the normalizer removes the instruction from the checker's text, not the agent's. On realistic payloads from two seeds, the instruction's key tokens are absent from 29 of 30 translations, compared to 0 of 30 without the note, and from all 96 English and Hindi translations of 16 new seeds frozen before evaluation. It also works on summarization and redaction, and in replays of payloads with explicit tags across six model families, agents still follow the instructions. We measure this pipeline, from the publis

---

### [110] Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs

**链接**: https://arxiv.org/abs/2612.39604
**作者**: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan 等 (8 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix. In contrast, our core idea is to shift video editing from pixels to executable 3D scene code. Because code is structured, exact to compute, and the native language of modern LLM coding agents, this interface unlocks long-horizon planning, geometric computation, and physics simulation with no video-editing training. We build a two-loop editing workflow driven by general coding agents. A reconstruction agent first lifts a source video into a reusable 3D scene program. In the inner loop, an editing agent rapidly tests and refines the 3D scene code and edits the first fr

---

### [111] Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence

**链接**: https://arxiv.org/abs/2612.39625
**作者**: Venus Team, Weizhi Chen, Sunhao Dai, Yong Deng, Jigang Ding, Changlong Gao 等 (10 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and Agent-Venus-35BA3B) spanning diverse agentic domains alongside corresponding execution and content safety. For capability construction, a tri-engine recursive self-improvement loop uses recurring failures and costly successes to co-evolve verifiable environments, execution harnesses, and process-audited supervision. On the same executable environments, counterfactual controls over intent, evidence, and permission under a unified safety taxonomy train agents to enforce risk and authorization boundaries while completing safe work. We consolidate these signals through three-stage po

---

### [112] ChromaMirrorHub and CycleARC: Geometric, Chromatic, and Forward-Inverse Inductive Biases for Pure-Scratch Visual Abstract Reasoning

**链接**: https://arxiv.org/abs/2612.39531
**作者**: Harish Santhanalakshmi Ganesan
**来源**: cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pure-neural models trained from scratch on ARC-AGI-1 and ARC-AGI-2 offer a compact alternative to frontier LLMs, yet single-grid task-token models hide hundreds of millions of per-puzzle embedding parameters and overfit few-shot demos, while generic Transformers lack geometric reflection priors, cross-pair color equivariance, and bidirectional verification. We introduce ChromaMirror-Hub + CycleARC, a pure-scratch (29.4M parameters; no pretrained LLM, DSL, or puzzle-ID table) multi-pair Hub-and-Spoke looped autoregressive Transformer with three hardware-native innovations: (1) 4D HeadSplit-MirrorRoPE (0 extra params), keeping full-resolution 2D translation RoPE on H-2 heads while dedicating one head to Mirror Anti-RoPE (zero phase error on arbitrary-size reflections and 180-degree rotations) and one to Scale-Normalized Fractional RoPE; (2) Cross-Pair FlashColor-QK (head dim 64), packing 10-dim color one-hot and tie-safe background/foreground indicators into Q and K inside native FlashAt

---

### [113] Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification

**链接**: https://arxiv.org/abs/2612.37895
**作者**: Mujing Li
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier. We ask when a higher selection score actually lowers total verification loss. Across four complementary audits, we show that the answer depends on target labels, selection budgets, execution interface, and prefix caching. Switching the target label reverses selector rankings on identical scores. On the 4,745-sentence prose subset of 426 coding-agent reports, global selection favors mmBERT by 16 known errors; our allocation, ranking, and coverage (ARC) decomposition attributes 32.72 true positives to annotation coverage, offset by 16.72 from lower conditional precision. Under per-report budgets ($k=3$), none of 15 evidence-free selectors beats a length baseline, while only evidence-aware MiniCheck consistently does so on 343 fully annotated sources. On 343 sources, MiniCheck selected 19 more errors than length under the same top-three budget, but the verifier detected only eig

---

### [114] Where Should a Financial Language Model Spend Its Compute?

**链接**: https://arxiv.org/abs/2612.38272
**作者**: Ojas Nimase, Xinyan Xie, Yue Zhao, Yushun Dong
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly deployed to classify financial text. Two method types adapt an LLM to this task: prompting, which optimizes the query, and fine-tuning, which updates the model's weights on labeled data. Practitioners choose between them, yet most methods were evaluated on their own model, data, and metric, without reported cost. We present FinCompute, a benchmark that re-implements twelve financial sentiment methods on one corpus. It measures accuracy alongside per-query and training cost while varying the model (family, size, precision) and its adaptation (training data, data size, prompting effort). We report three findings. First, neither a larger model nor heavier prompting substitutes for fine-tuning: a smaller fine-tuned model beats a larger prompted one at a fraction of the per-query cost. Second, the gap lies at the neutral boundary: most errors confuse neutral with positive or negative rather than positive with negative, and prompted models misjud

---

### [115] SHARP: Structured Hierarchical Agentic Reasoning for Corporate Bond Pricing

**链接**: https://arxiv.org/abs/2612.37911
**作者**: Ni Ma, Chen-Tse Tsai, Yeu-Chern Harn, Chirag Gupta, Prabhanjan Kambadur, Ioana Baldini 等 (8 人)
**来源**: cs.AI cs.MA q-fin.CP q-fin.PR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Corporate bond pricing is challenging due to wide variations in bond liquidity and high sensitivity to market volatility. We introduce a multi-agent LLM pipeline, SHARP, that adapts to a bond's liquidity and the prevailing market volatility in two ways: spatially, it routes through a hierarchy of pricing agents which look at trades from bonds in progressively broader cohorts, stopping when an agent's elicited confidence crosses a threshold; temporally, each agent selects its lookback window and time-decay profile based on trade density and market conditions. Each SHARP agent has the following features: a structured chain-of-thought (CoT) schema that forces it to declare numerical intermediates before committing to a final prediction, joint yield-spread predictions that provide a complementary reasoning signal, and inputs of past prediction errors that are used for online calibration. We evaluate SHARP on TRACE corporate bond trades from February to May 2026---all beyond the training cu

---

### [116] Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness

**链接**: https://arxiv.org/abs/2612.39594
**作者**: Kazuki Fujii, Hayate Iso, Yueying Li, Pavani Majety, Pantea Zardoshti, Zichao Yue 等 (10 人)
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness ($W_{\max}$), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We formalize how the node ratio shifts execution between train-bound and rollout-bound regimes and determines step time and staleness via a steady-state queueing relation, validating this analysis across 59 reasoning RL runs (Qwen3-4B, Qwen3-30B-A3B) and multi-turn agentic RL. Once rollout regeneration no longer limits batch supply, relaxing $W_{\max}$ yields no throughput gain in either regime and increases staleness in the train-bound regime, while overly tight $W_{\max}$ settings discard completed rollouts. In reasoning RL, balancing the node ratio over a train-bound allocation improves steady-state update t

---

### [117] A Three-Layer Architecture Integrating Guideline-Anchored Decision Rules, Knowledge-Graph Ontology Mapping, and Multi-Algorithm Arbitration for Urological …

**链接**: https://scholar.google.com/scholar_url?url=https://www.frontiersin.org/journals/genetics/articles/10.3389/fgene.2026.2005863/full&hl=zh-CN&sa=X&d=1745965201183906745&ei=aPssa4igKN7GieoPyJqHsAs&scisig=AC6f9eeRwLARaGohahn1tVEvN4ry&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=3&folt=kw-top
**作者**: Y HU, L Hou, H Jiang, X Zhang, F Liu, H Liu 等 (7 人)
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> two-tower neural network, and four zero-shot large language model arbiters). Clinical cohort governance was audited across 1,053 locked … extrapolation while quantifying when graph-informed representations and multi - model benchmarking

---

### [118] Context-induced functional states configure flexible computation in large language models

**链接**: https://arxiv.org/abs/2612.38319
**作者**: Ningyu Xu, Xuanjing Huang, Xipeng Qiu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Flexible behavior requires neural systems to dynamically configure computation in response to changing contexts. Research on human cognition has identified representational properties critical for such flexibility, yet how abstract task information inferred from context becomes functionally organized to guide subsequent processing remains unclear. Large language models (LLMs) also exhibit context-dependent flexibility, raising questions about whether and how they achieve such functional organization, and what they might reveal about the computational principles underlying flexible cognition. Here, we identify a context-induced, functionally effective internal state in a pretrained LLM, enabling us to investigate its formation, organization, and computational roles. This state emerges at an intermediate stage of processing, and its organization becomes increasingly consistent across contexts as evidence about the task accumulates. Within this state, task-associated activity shared acros

---

### [119] SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models

**链接**: https://arxiv.org/abs/2612.39601
**作者**: San Kim, Jihyun Lee, Yejin Jeon, Xiaoyuan Yi, Xing Xie
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observes. The gate is warm-started on a small set of LLM-labeled scenarios and then optimized with outcome rewards from human community judgments. Across three moral reasoning benchmarks and two target LLMs, SIEVE achieves the best average performance, outperforming prompting and reinforcement learning baselines. Human evaluation shows that the gate's schema selections become increasingly aligned with human judgments of schema appropriateness over training. Ablations further show that the gains stem fr

---

### [120] Multilingual Financial Embeddings via Multi-Stage Ensemble Distillation: A Controlled Study

**链接**: https://arxiv.org/abs/2612.38621
**作者**: Farizeh Aldabbas, Tobias Deu{\ss}er, Hossam Elsafty, Rafet Sifa
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting text embeddings to the financial domain often trades multilingual ability for domain terminology. We study a three-stage distillation pipeline on a trilingual Arabic, German, and English regulatory corpus: contrastive fine-tuning (Stage~I), distillation from LLM relevance preferences (Stage~II), and ensemble distillation of both into one 278M student (Stage~III). Our findings are mixed. First, the non-adapted mE5-base encoder is hard to beat: it is stronger on most tasks, and distilling it alone into a fresh student matches it. Second, aggressive contrastive fine-tuning damages the encoder, and ensemble distillation recovers much of the loss (about 9 points on a four-task average over the documented Stage~I recipe, stable across three seeds), with the base-encoder member of the ensemble playing an important role. Third, a gentler Stage~I recipe and training-free weight interpolation with the base encoder (WiSE-FT) recover most of the remaining loss, and interpolating the disti

---

### [121] Memory as Program: Should Agents Run Their Experience Instead of Rereading It?

**链接**: https://arxiv.org/abs/2612.38570
**作者**: Tianyi Tang, Yuyang Li, Jie-Jing Shao, Haiyan Yin
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values. We introduce Memory as Program (MemAP), a framework that expresses an agent's control policy through executable programs configured by accumulated experience. MemAP exposes memory traces through a programmable symbolic interface, allowing executable programs to compare their decision contexts and use the associated feedback. During execution, these programs retrieve transferable experience, compute return-grounded action values, and enforce admissibility constraints, using novelty to guide exploration when return support is insufficient. Interaction feedback updates MemAP's p

---

### [122] DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation

**链接**: https://arxiv.org/abs/2612.38955
**作者**: Andrew Brown, Christopher Baker, Karen Rafferty, Barry Devereux
**来源**: cs.IR cs.CL cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Purpose: We present DocLayout-MM-RAG Bench, a provenance-linked benchmark for evaluating retrieval-augmented generation (RAG) over visually structured documents across document-structure representation, supporting-evidence retrieval, and answer generation. Methods: The benchmark contains 80 reports and 1,559 evidence-linked question-answer instances. Six layout systems are evaluated against a human-refined reference representation, retrieval is assessed across lexical, dense, structure-aware, multimodal, and page-image approaches, and selected retrieval outputs are evaluated under controlled generation conditions alongside no-evidence and reference-support settings. Results: Page-macro BBox-F1@0.50 reaches 86.0% on Annual Reports and 89.3% on Professional Services Reports, whereas element-type classification and structural-depth recovery show greater variation across conditions. Supporting-evidence retrieval varies with retrieval-unit construction and contextual extent. LLM-as-a-judge 

---

### [123] Revision-Adaptive Patent Classification: Assigning Newly Introduced IPC Symbols without Task-Specific Retraining

**链接**: https://arxiv.org/abs/2612.38698
**作者**: I-Lin Ho, Tsai-Kuo Tu, Yu-Hua Chiang, Chih-Hsien Chou
**来源**: cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Revision of the International Patent Classification (IPC) introduces symbols that fixed-label classifiers cannot directly emit and that memory-based large language models (LLMs) may not reliably identify. We evaluate revision-adaptive classification without task-specific retraining or target-labelled demonstrations. The approach combines two independent memory-based main-group proposals with navigation of the current IPC hierarchy, expands eligible descendants of selected main groups, and assesses cumulative technical scope through core selection and dual-LLM verification. In a paired evaluation of 320 patents (258 positives and 62 source-scope controls), exact query-symbol recovery for subdivision revisions increased from 1.78% (4/225) to 41.33% (93/225), a difference of 39.56 percentage points (95% cluster-bootstrap confidence interval, 31.75-47.58). Cross-group recovery increased from 0% to 60.61%. The expanded candidate space covered 239/258 positive query symbols (92.64%) while av

---

### [124] SIRA: Visibility-Coupled Memory for Grounded Reasoning in Long-Term Indoor Video

**链接**: https://arxiv.org/abs/2612.37863
**作者**: Hongyi Luo, Qing Cheng, Yanfeng Zhang, Lu Liu, Daniel Cremers, Liqiu Meng
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Re-scanning raw footage from long-term fixed indoor cameras costs privacy, storage, and latency, whereas online memory supports later reasoning without retaining video. Existing memory systems record what was seen but not when cameras were watching, so they can neither certify absence nor reason across unrecorded gaps. We introduce SIRA, State-Indexed Reasoning with Absence, and its visibility-coupled Event-Aware Memory SIRA-EAM. Single-pass captions update a deterministic versioned object ledger coupled with camera coverage records in 48 s of post-caption CPU indexing on four-day streams without LLM graph construction. Sightings extend state histories, and qualified non-observations yield scoped absence certificates while separating occlusion from downtime. Cue-scored path hypotheses infer off-camera locations under strict causal cutoffs. SIRA-Bench pairs 3,400 evidence-audited multi-day queries with four-stage error attribution. SIRA-Worlds synthesizes configurable 360-day frame hist

---

### [125] Pseudonymized entity resolution with large language models

**链接**: https://arxiv.org/abs/2612.38044
**作者**: Zhisheng Tang and Mayank Kejriwal
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Entity resolution identifies the records in a dataset that refer to the same real-world entity. Large language models (LLMs) have shown great promise for this task, matching records accurately without labeled training data. The most accurate models, however, are available only as hosted services whereas many datasets, such as patient records, may not leave their organization. Local models alone are insufficient: in our experiments, they found at most about half of the true matches shown to them under a generic instruction. We propose Blueprint, a method that separates the design of a resolution from its execution. A hosted model designs the resolution by generating identity rules that state when two records denote the same entity, and blocking keys, which select the records to compare. A local model makes every matching decision, first over records, then over resolved entities (clusters of records). Unlike prior LLM-based methods, Blueprint sends the hosted model no real record. It use

---

### [126] Coupled, Not Combined: Submodular Coupling of Helpfulness and Safety for Training-Free Alignment

**链接**: https://arxiv.org/abs/2612.38706
**作者**: Tuan Nguyen, The-Anh Ta, Long Tran-Thanh
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying LLM agents often requires selecting responses that are helpful and meet relevant safety requirements. Approaches that score helpfulness and safety independently can miss whether a recommended action respects requirements of both sides: a response may state an appropriate warning while recommending an action that violates it. If two responses receive the same helpfulness and safety scores, a selection rule based only on those scores cannot tell them apart. We present Coupled Submodular Scoring (CoSS), a method for response selection based on the recent idea of submodular coupling in combinatorial optimisation. Submodularity captures diminishing returns, allowing requirements that cover the same information to share credit. Coupling extends the separate rules for valuing sets of helpful and safety requirements to a rule for valuing sets of requirement pairs. We assign each pair of one helpful and one safety requirement a score between 0 and 1 based on evidence in the answer, an

---

### [127] CAMSPER: a governed agentic AI platform for data-intensive science

**链接**: https://arxiv.org/abs/2612.39236
**作者**: A. Molaeinezhad (1), M. Riello (1), N. A. Walton (1), R. Daniels (2), F. De Angeli (1), E. A. Gonz\'alez-Solares (1) 等 (10 人)
**来源**: astro-ph.IM cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present CAMSPER, the Cambridge Scientific Platform for Exploration and Research, a governed agentic AI platform for data-intensive scientific research. It serves both data-oriented scientists and the engineers who build and run the infrastructure of large projects and surveys, with tools for each. CAMSPER agents plan multi-step work, reason over a project's documents, code and data, run scientific tools and computing jobs, and support software development, using models on our own processors, in the Zenith LLM library provided by the Research Computing Services of the University of Cambridge and from commercial providers. Project knowledge is drawn from repositories, documents and team discussions, and models are managed in a Model Studio. Agents work across the projects a user belongs to, and the platform improves through reviewed project memory and lessons. They work within a project-defined governance framework that controls which knowledge, models and tools are available to each 

---

### [128] Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.39087
**作者**: Kai Syun Hou, James Kwok
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Parallel drafters such as DFlash achieve state-of-the-art speedups in speculative decoding. However, they are target-specific because they condition on the hidden states of the target LLM. Training a new drafter from scratch for every target is costly, while new LLMs are released frequently. We therefore propose DraftPort, a simple method that reuses trained DFlash drafters for new targets. With a small calibration set, DraftPort learns an affine map from the new target's hidden states to those the drafter was trained on. It also supports targets with a different tokenizer by pairing the tokens that end at the same character. This simple method is enough to transfer a drafter across model families. A DFlash drafter trained for Qwen3-4B accelerates Ministral-3-14B by 2.3-2.6x on average without further training. Training a drafter from scratch requires about 87x the compute of our adaptation to reach the same speedup. On targets that already have their own DFlash drafters, the reused dr

---

### [129] Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production

**链接**: https://arxiv.org/abs/2612.38007
**作者**: Ahmed Elmokashfi and Stefano Costanzo
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human resolves the case. We present a three-level evaluation framework that exploits this structure: resolution records, generated as a byproduct of normal operations, serve as free ground truth requiring no labeling effort. Deployed on a large infrastructure diagnostic workflow, which comprises more than 90 steps and 70 individual agents, processing hundreds of incidents weekly, the framework operates at three granularities. Level1 scores recommendations against resolutions and, firing on every case closure, turns quality into a time series that distinguishes interventions extending system reach from those sharpening specificity. Level2 localizes failures within the agent graph via causal-graph alignment: an LLM-driven, anti-anchored procedure reconstructs the resolution's causal chain independently and traces misalignment to an 

---

### [130] RevLLM: Training LLMs as Judges for Web-Scale Search Relevance

**链接**: https://arxiv.org/abs/2612.37843
**作者**: Zhaoqiong Huang, Shenyang Huang, Xiaodi Sun, Izzie Lau, Arpita Das, Thomas Reeves 等 (10 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurately estimating query-document relevance is fundamental to delivering high-quality search experiences. In this work, we systematically investigate how to build reliable LLM-based relevance judges for web-scale search, addressing key industrial challenges such as noisy supervision, heterogeneous content, uneven data coverage, stringent inference latency requirements, and the high cost of human annotation. We introduce RevLLM, an LLM-based relevance judge trained via a two-stage curriculum learning process that progresses from large-scale LLM-generated supervision to challenging human-annotated samples guided by established relevance judgment guidelines. We further study prompt design and training strategies, and provide practical insights into building and deploying LLM-based judges at industrial scale. Extensive experiments and in-production analyses show that RevLLM consistently improves relevance accuracy, stability, and discriminative power, achieving significant gains over wi

---

### [131] Agentic Interdependency Discovery with Bayesian Feedback for Railway Drainage Management

**链接**: https://arxiv.org/abs/2612.38594
**作者**: Sho Okazaki, Manu Sasidharan, Matthew Hamer, Carmine Galasso
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Infrastructure assets are often managed separately despite their interdependencies. Knowledge of how they interact is scattered across engineering manuals and inspection records. We combine a large language model with hierarchical Bayesian inference to identify and test relationships between railway drainage assets. Using one manual, the model proposed five hypotheses in advance or sequentially with Bayesian feedback. Across 26,143 assets in Great Britain, the agentic approach improved the log score for masked grades by 15.40 nats per 1,000 assets over batch selection. A conversational agent lets engineers ask why a relationship was selected and examine the supporting evidence.

---

### [132] When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search

**链接**: https://arxiv.org/abs/2612.38552
**作者**: Takumi Yamaguchi, Kazuki Takasan, Daisuke Hashimoto
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical. In enterprise settings, a natural application is supporting decision-making over meeting archives. Such archives face two distinct retrieval needs: gathering broad evidence across meetings, and finding historical precedents from a current situation and task alone. Unstructured summaries blend context, actions, and outcomes into one vector, whereas open entity-relation graphs add extraction and LLM cost without fixed type boundaries. We study a Schema-Fixed, Content-Open neuro-symbolic episodic memory that structures episodes into utterance-grounded Situation ($S$), Task ($T$), Action ($A$), and Result ($R$) types, forming the STAR schema, and extracts STAR-typed concept tags separately from $S$ and $T$ at write time. Across two within-series dense-retrieval benchmarks on 55 International Computer Science Institute (ICSI) meetings totaling 1,145 episo

---

### [133] Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning Across Heterogeneous Parameter Spaces in Autonomous Microscopy

**链接**: https://arxiv.org/abs/2612.38313
**作者**: Jiawei Gong, Mallory Pierce, Luke Schneider, Rama Vasudevan, Yongtao Liu
**来源**: cs.LG cond-mat.mtrl-sci
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Active learning in autonomous experiments usually relies on a fixed parameter space and model, limiting discovery when important factors lie outside that space. In particular, it is often difficult to incorporate different parameters into a single space or to fuse heterogeneous parameter spaces. To address this limitation, we develop a multimodal learning framework that incorporates multiple heterogeneous parameter spaces into one active-learning loop, in which an LLM reviewer, with optional human input, identifies which parameter space is most informative and changes the model in use accordingly. In an autonomous conductive atomic force microscopy experiment, we integrate structure-based deep kernel learning with coordinate-based Gaussian process regression in the presence of a controlled hidden feature that alters the spectroscopic response without appearing in the structural image. The two models have complementary strengths: structure-based learning captures variations that correla

---

### [134] Is the Model to Blame? Auditing Column Errors in Text-to-SQL

**链接**: https://arxiv.org/abs/2612.38201
**作者**: Sepideh Entezari Maleki, Mohammadreza Pourreza, Davood Rafiei
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-to-SQL models are evaluated by comparing the result of each generated query with that of a single reference query, so any difference is counted as an error of the model. However, when a generated query uses a different column from the reference, the cause may lie in the schema, which can store the same information in two columns, or in the question, whose wording can allow more than one reading. In this paper, we audit the column substitutions that one LLM makes on the BIRD development set and attribute each of them to the schema, the question or the model. Our audit shows that 61.2% of the substitutions that receive a cause come from ambiguity rather than from the model, and 54.5% when the substituted column must also answer the question at the level of detail it asks for. Judges from three model families give shares between 52.0% and 57.3% on the substitutions that all three decide, and the labels agree with human annotators. On a benchmark with planted ambiguity, the audit rare

---

### [135] BioBot: An AI-Powered, Retrieval-Augmented Question-Answering System for Evidence-Grounded Biomedical Learning

**链接**: https://arxiv.org/abs/2612.39217
**作者**: Withanage Bhagya Madushani Perera, Smitha Devidas Kumar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rapid growth and complexity of the biomedical literature create an educational challenge, as manually navigating extensive resources can be difficult and time-consuming. This highlights the need for tools that support efficient engagement with biomedical knowledge. This study presents BioBot, an AI-driven interactive companion for self-directed, evidence-based biomedical learning. BioBot combines GPT-4o mini with retrieval-augmented generation (RAG), BAAI/bge-small-en-v1.5 embeddings, FAISS indexing, maximal marginal relevance, and the structured BioASQ 13b dataset. It supports factoid, list, summary, and yes/no questions, aligning with factual recall, knowledge organisation, explanation, and critical evaluation. BioBot generates answers through LLM-only and RAG-supported configurations. Learners can examine retrieved biomedical sources in real time and independently verify the evidence supporting each response. We evaluated both configurations under identical conditions using 340 

---

### [136] PAIR: A Private Agentic Ideation Recommender

**链接**: https://arxiv.org/abs/2612.38177
**作者**: Rafet Sifa
**来源**: cs.IR cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Researchers face numerous choices as to which direction to pursue once a study is completed. Among these, the choice of the next research question plays an important role in turning a paper into a new contribution. However, while hosted large language models (LLMs) nowadays readily propose such directions, deriving them without exposing unpublished intermediate ideas still poses challenges to research groups. Addressing this challenge, we present PAIR, a Private Agentic Ideation Recommender that keeps novelty-bearing intermediate ideas on a single local workstation. We discuss the steps from a single prompt to PAIR and describe its finite-state design, in which local language models generate, critique, revise and ground candidate ideas, a leakage gate admits only their masked abstractions to an optional masked consultation and a local pairwise tournament selects the recommendation. Blind pairwise evaluations by three LLM judges on 59 papers from two domains reveal that PAIR recommended

---

### [137] Liquid Reputation for a World of Agents: Newcomer Exploration, Revocation, and the Cost of Re-entry

**链接**: https://arxiv.org/abs/2612.38047
**作者**: Max Choly, Denis Dubynin, Michal Valko, Carina Sadova, Vasily Sumanov
**来源**: cs.MA cs.AI cs.GT
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents now hire and pay other agents, yet a new identity costs at most a few cents, so the exposure a platform gives newcomers can be obtained repeatedly. We study how reputation can coordinate such markets, with a proof, simulations seeded by the graph of REP Web, a 35,991-account attestation platform, evidence from 3.4 million registered accounts of a REP mini-app and 1.23 million public ERC-8004 agent identities, a synthetic market of LLM agents and a benchmark. First, two rules that each work alone, exploring newcomers and revoking a cheater with its backers, combine to reward cheaters who return under new names: in simulation with a nominal 200-provider exploration sample, a returning ring averages at most 4.4% of selections under either rule and 20.8% under both. Second, a sufficient condition: if a platform bounds the selections a new identity can receive, identities that never succeed earn no positive expected net profit of their own once each costs at least that exposure's wor

---

### [138] Reasoning in Large Language Models Causes More Utilitarian Judgments

**链接**: https://arxiv.org/abs/2612.38009
**作者**: Devon Yanitski
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Does the human dual-process finding that reasoning increases utilitarian moral judgment extend to large language models (LLMs)? I ran the 40-item Simpson and Nash (2024) self- and other-sacrificial moral dilemma battery against 136 open-weight LLMs. In one condition, the LLMs generated intermediate thinking tokens before producing their final responses (reasoning). In the other condition, the next-token generation was the final response (intuition). Process-dissociation scoring yielded self-sacrificial utilitarianism (SU), other-sacrificial utilitarianism (OU), altruism (A), and deontology (D) parameters. Reasoning increased both SU (t(135) = 7.05, p < .001, $\Delta$ = +0.063) and OU (t(135) = 7.32, p < .001, $\Delta$ = +0.061), but did not reliably change A or D. Instead, A and D decreased in models under 15 billion parameters and increased in models of 100 billion or more. Within models, more reasoning was positively correlated with SU and OU. An LLM classifier showed that utilitaria

---

### [139] Agentic MLLM -Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled …

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.33823&hl=zh-CN&sa=X&d=17483961193157996397&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9efGGmbewHcPRQsDR_ZKqI6d&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=6&folt=kw-top
**作者**: Q Chen - arXiv preprint arXiv:2612.33823, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We train the MLLM to perform spatial coordinate reasoning inside the ‘¡THINK¿‘ tag prior to emitting shot descriptions. For example, the MLLM … To rigorously prove the superiority of MLLM hidden state conditioning without confounding factors from

---

### [140] Quality Judges on a Diet: How Far Can Compression and Direct Scoring Cut the Cost of MLLM -Based IQA?

**链接**: https://scholar.google.com/scholar_url?url=https://openaccess.thecvf.com/content/WACV2027W/WVAQ/papers/Nepal_Quality_Judges_on_a_Diet_How_Far_Can_Compression_and_WACVW_2027_paper.pdf&hl=zh-CN&sa=X&d=10682163016464281084&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9efqXPeFVUwoCwJA5XAoyLiM&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=2&folt=kw-top
**作者**: M Nepal, M Prasad - Proceedings of the IEEE/CVF Winter Conference on …, 2027
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Multimodal large language models (MLLMs) fine-tuned for image quality assessment (IQA) are among the most accurate automatic quality judges and increasingly filter, rank, and reward images at scale, yet they are compared almost

---

### [141] SEAR-VLM: Semantic Embedding for Any Region Learned with Structured MLLM Annotations

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.35003&hl=zh-CN&sa=X&d=16142610454633521680&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9efOfc56rLuBbdNWrSMcGNwS&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=3&folt=kw-top
**作者**: K Janouskova, Z Moravcikova, N Kisel, J Matas - arXiv preprint arXiv:2612.35003, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We introduce SEAR-VLM, which turns a pretrained vision-language model (VLM) into a region encoder by conditioning its pooling head on the query region. Each image is encoded once, after which the supplied boxes or masks restrict pooling

---

### [142] Digital Twin Inspection of Box-Girder Undersides with Perforated Diaphragms Using Confined-Space Drone and MLLM

**链接**: https://scholar.google.com/scholar_url?url=https://2027.sasbe.net/index.php/conference/article/download/27116/141&hl=zh-CN&sa=X&d=4524591987403342506&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9ee32Gh5KyXdih-vLiQhjTII&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=7&folt=kw-top
**作者**: H Chu, J Song, L Deng, W Chen, L Wang - Proceedings of Smart and Sustainable …, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> prompted MLLM can … -stage MLLM reasoning workflow (Qwen-VL family) and LiDAR-based localization. While the Elios 3 platform provides the data acquisition capability, the scientific contributions of this work lie in the methodology: (1) a two-stage

---

### [143] MLLM -Derived Action and Object-State Semantic Cues for Temporal Action Segmentation in Cooking Videos

**链接**: https://scholar.google.com/scholar_url?url=https://openaccess.thecvf.com/content/WACV2027W/HOUR/papers/Kitakami_MLLM-Derived_Action_and_Object-State_Semantic_Cues_for_Temporal_Action_Segmentation_WACVW_2027_paper.pdf&hl=zh-CN&sa=X&d=3162907948635652038&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9eeSDmv5mA6vK46MwqTcFU-M&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: Y Kitakami, K Inoue, M Yoshioka - Proceedings of the IEEE/CVF Winter Conference …, 2027
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address this issue, we propose a supervised TAS framework using MLLM -derived action and object-state semantic cues. Instead of using MLLM outputs as final predictions, the proposed framework converts MLLM -generated action and object-state

---

### [144] MLLM -guided Visible-Event Moving Object Detection with Motion-Discriminative Learning

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.34218&hl=zh-CN&sa=X&d=17332060218780878549&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9ed7cE6_6xjezC-SZcHFfNt7&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=1&folt=kw-top
**作者**: Q Zhang, J Liao, H Zhou, W Liu, D Zhai, X Zhang… - arXiv preprint arXiv … 等 (7 人)
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> online MLLM inference, we further develop MotionDetSD, which distills MLLM -derived regional semantic knowledge into a lightweight student query generator, enabling efficient MLLM -… of online MLLM inference, we further propose MotionDet-SD

---

### [145] Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.29722&hl=zh-CN&sa=X&d=1392255195089613505&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9eelRQfbbOttWtlRrKQvMzFB&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=4&folt=kw-top
**作者**: A Maimon, I Tzachor, ADN Cohen, R Ben-Ari… - arXiv preprint arXiv …, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In this work we demonstrate inconsistencies in the VLM/ MLLM performance measures in popular benchmarks. Instead, rankings tend to align … We conclude that reliable MLLM evaluation must account for variation across task formulations

---

### [146] Where Can We Fool MLLMs? Response-Guided Semantic Probing for Transferable Black-Box Attacks

**链接**: https://scholar.google.com/scholar_url?url=https://openaccess.thecvf.com/content/WACV2027/papers/Abdelnaby_Where_Can_We_Fool_MLLMs_Response-Guided_Semantic_Probing_for_Transferable_WACV_2027_paper.pdf&hl=zh-CN&sa=X&d=7375608834574553125&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9efVkS6tPJPfh4OiuYXjz1Jf&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=9&folt=kw-top
**作者**: A Abdelnaby, M Elmahallawy - Proceedings of the IEEE/CVF Winter Conference on …, 2027
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> semantically vulnerable visual regions from an MLLM ’s responses without access to … -source MLLM and transfers the resulting adversarial examples to unseen commercial MLLMs without querying them; and (ii) VISTA-Victim, a query-assisted

---

### [147] One Image, Parallel Decisions: Structured Querying for Zero-Shot Multi-Label Recognition

**链接**: https://arxiv.org/abs/2612.38425
**作者**: Xiaowen Yan, Xiaohui Zhong, Jiangnan Li, Kangrui Ren, Linqing Huang, Min Gan 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative multimodal large language models (MLLMs) combine visual understanding with language-conditioned reasoning, offering considerable potential for zero-shot multi-label recognition. However, their generative interface does not naturally provide scores for multiple non-exclusive categories: label generation may omit candidates, while independent class-wise querying repeatedly processes shared context. We propose Structured Parallel Querying (SPQ), an inference framework that organizes class-presence questions as isolated suffixes over a shared visual and instructional prefix. class-isolated attention and aligned positions preserve the context of standalone queries, enabling parallel Yes/No scoring without autoregressive answer generation. We systematically evaluate SPQ across MLLM families and scales, examining recognition performance, component interactions, computational scalability, and sensitivity to input resolution and answer verbalizers. Category-level and qualitative anal

---

### [148] Agent-Polycube: An AI-Agent-Guided CAD-to-IGA Framework for Polycube, All-Hexahedral Control Mesh, and Volumetric Spline Construction

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/abs/2612.32092&hl=zh-CN&sa=X&d=8758692640805880865&ei=afssa4FypoLqtA_pobSZBA&scisig=AC6f9ef_0NxI4G_KFQ4_Cs7627h4&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=8&folt=kw-top
**作者**: Y Yu, H Lou, H Tong, YJ Zhang - arXiv preprint arXiv:2612.32092, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> ( MLLM ) to design polycube structures from observations of an input triangular mesh. The same agent system supports mechanical-part and organic-shape routes, each with a fixed sequence of stages. In both routes, the MLLM uses … The MLLM

---

### [149] EvoBrain: Continual Learning of EEG Foundation Models Across Heterogeneous BCI Tasks

**链接**: https://arxiv.org/abs/2606.01767
**作者**: Yangxuan Zhou, Sha Zhao, Jiquan Wang, Chenyu Liu, Shijian Li, Gang Pan
**来源**: cs.AI
**匹配关键词**: EEG, BCI, Foundation Models
**相关性评分**: 11.0
**数据来源**: arXiv CS Mailing

---

### [150] An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center

**链接**: https://arxiv.org/abs/2612.38557
**作者**: Maximilian Kalcher, Mario Tachikawa, Murezi Capaul, Kristina Koenig, Debora Ledergerber, Mehmet Fatih Yanik 等 (8 人)
**来源**: cs.LG q-bio.NC
**匹配关键词**: EEG, Foundation Models, EEG Foundation Model
**相关性评分**: 9.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) is central to diagnosing epilepsy and other neurological diseases, yet laborious to read and only moderately reproducible between experts. Foundation models could ease this burden by learning one representation reusable across many clinical tasks. Existing models, however, are limited in pretraining scale, rely on EEG-specific architectures and are often evaluated on data seen in pretraining. We pretrained a generic hierarchical vision transformer (EPI-250K), without EEG-specific tokenizers, by joint-embedding prediction on about 250,000 hours of clinical EEG from 8,352 patients at one epilepsy center, to our knowledge the largest single-site EEG pretraining corpus. Montages were reduced to six regional averages, each encoded separately and located by scalp coordinates. EPI-300K added 50,000 hours of generated paroxysmal EEG. Both models were evaluated frozen against five open foundation models on 21 public tasks unseen in pretraining. Both models exceeded 

---

### [151] Predictive value of sensorimotor EEG activity during brain-computer interface therapy after stroke

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s43856-026-02107-2&hl=zh-CN&sa=X&d=8861697237415441729&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9eftq_FNIq796Kp-ra4U4lr-&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: S Sieghartsleitner, M Sebastián-Romagosa, W Cho… - Communications Medicine, 2026
**匹配关键词**: EEG, Brain-Computer Interface, Motor Imagery
**相关性评分**: 9.0
**数据来源**: Google Scholar

**摘要**:

> In this retrospective study, we analyzed electroencephalography recorded from 79 stroke patients during motor imagery of the affected and healthy hand in early and late sessions of brain-computer interface therapy. Using cross-validated

---

### [152] Evaluating Large-Scale EEG Foundation Models: UBM, MIND-EEG, and OmniEEG on the EEG-FM-Compass Benchmark

**链接**: https://arxiv.org/abs/2612.20103
**作者**: Dingkun Liu, Zhu Chen, Zelong Yu, Yuheng Chen, Qifeng Li, Yaozhi Wen 等 (8 人)
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [153] Learning What Matters for EEG -to-Video via Foreground-Oriented Visual Importance Allocation (FOVIA)

**链接**: https://scholar.google.com/scholar_url?url=https://openaccess.thecvf.com/content/WACV2027W/FABRIC/papers/Petrov_Learning_What_Matters_for_EEG-to-Video_via_Foreground-Oriented_Visual_Importance_Allocation_WACVW_2027_paper.pdf&hl=zh-CN&sa=X&d=3970327738282877860&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9eeWpcQqsbXzWjg-lglWwBT7&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: M Petrov, TE Boult, A Atyabi - Proceedings of the IEEE/CVF Winter Conference on …, 2027
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> ( EEG ) tests whether foundation models can bridge noisy neural signals and vision. EEG carries only coarse spatial information, yet existing EEG -to-… We present a pipeline built around off-the-shelf foundation models (a pretrained EEG encoder, a

---

### [154] LCRNet: Localized Covariance Representation Learning for EEG Decoding

**链接**: https://arxiv.org/abs/2612.38277
**作者**: Dan Yuan, Haozhe Zhu, Yinjie Xie, Yue Wen, Shin'ichi Konomi
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Motor Imagery
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) decoding remains challenging due to temporal variability and heterogeneous spatial dependencies. Covariance-based methods model EEG signals as symmetric positive definite(SPD) matrices, enabling the exploitation of second-order statistical information. However, existing SPD-based methods often fail to fully exploit localized covariance information, limiting the modeling of fine-grained temporal variations and complex intra-class distributions. To address this issue, we propose LCRNet, a localized covariance representation learning framework for EEG decoding. LCRNet partitions temporal features into overlapping segments and constructs localized SPD representations using trace-normalized learnable shrinkage covariance estimation. The local representations are then mapped into the Log-Euclidean space, where class-wise prototype learning and reliability-aware aggregation jointly perform geometry-aware classification. Experiments on two public motor imagery (MI)

---

### [155] Predicting Chess Puzzle Outcomes from Pre-Move EEG: Towards a Human Model of Multi-Step Problem Solving

**链接**: https://arxiv.org/abs/2612.39227
**作者**: Vladislav Sukhorukov and Gang Li
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Understanding and predicting human performance during complex multi-step tasks remains a challenge for human-computer interaction. Chess provides a contained environment for investigating multi-step cognition, supported by prior theories of expertise and pattern recognition. Using pre-move EEG data from 21 participants completing 23 chess puzzles, our research extends previous chess expertise classification by developing an EEG-based model predicting individual puzzle outcomes, whilst incorporating intermediate-level players who blur separation boundaries, providing a more realistic analytical challenge. Two prediction models were developed: a Puzzle-agnostic model, achieving 70.7% accuracy, and a Puzzle-informed model incorporating encoded puzzle features, achieving 73.5%. The importance of specific EEG patterns was defined by the novel combination of minimum redundancy maximum relevance, generalized linear mixed models (GLMM), and SHAP contribution analysis. While GLMM identified F3 

---

### [156] Age‐Dependent Neural Dynamics: Clinical Implications for EEG ‐Based Monitoring Depth of Anesthesia in Pediatric Population

**链接**: https://scholar.google.com/scholar_url?url=https://onlinelibrary.wiley.com/doi/abs/10.1002/pan.70373&hl=zh-CN&sa=X&d=2149407499402763279&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9efpP_vWzZNfhMWapy18c-a-&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: Y Chen, S Cao, X Liu, B Yu, Z Liang, J Zhang - Pediatric Anesthesia 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Recent years have witnessed substantial advances in pediatric EEG - based DoA monitoring, with growing attention focused on age- … EEG signatures and corresponding DoA monitoring strategies in pediatric populations. We systematically

---

### [157] Rethinking EEG-to-Image Decoding: From Fine-Grained Temporal Encoding to Hierarchy-Consistent Design

**链接**: https://arxiv.org/abs/2612.39051
**作者**: Yuchen Wang, Yu Guo, Haonan Wang, Jingyu Lu, Xiaomeng Li
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing EEG-to-image methods commonly use specialized encoders, cross-modal alignment, and generative decoders, but it remains unclear what each stage actually requires or whether added model complexity helps. In this work, we systematically revisit each stage of this common pipeline and introduce TRACE (Temporal Resolution-Aware Complementary EEG Decoding) based on our analysis. At the encoder level, controlled comparisons reveal a counterintuitive trend where a minimal MLP outperforms Transformer-based and large pretrained baselines; our further analysis shows that decoding performance depends strongly on fine-grained temporal encoding, whereas increasing encoder capacity provides no systematic benefit. At the alignment and decoder levels, our analysis identifies unclear separation of level-specific evidence and hierarchical conditioning mismatches. We therefore propose Complementary Dual-Subspace Alignment to organize high-level and low-level visual cues into complementary subspace

---

### [158] LaBraM at Scale: Scaling Data and Models for EEG Pretraining

**链接**: https://arxiv.org/abs/2611.03165
**作者**: Jun-Yu Pan, Ruicheng Yin, Bao-Liang Lu, Dongsheng Li, Wei-Long Zheng, Yansen Wang
**来源**: cs.LG cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [159] Aperiodic components of human development exhibit an interaction between age and sex: a resting-state EEG study

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1878929326002355&hl=zh-CN&sa=X&d=4614845372051647739&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9edmqkERcXzU2vI_NdLmCufu&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: D Bai, Y Liu, H Wang, Q Dong, Y Song, X Lei - Developmental Cognitive … 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Resting-state electroencephalography ( EEG ) undergoes marked developmental change, yet whether sex differences in aperiodic and periodic components vary with age remains unclear. We examined resting-state EEG in 6,536 Chinese children

---

### [160] Combining residual-aware and self-supervised learning to predict upper-limb recovery after tACS from EEG in stroke patients

**链接**: https://scholar.google.com/scholar_url?url=https://iopscience.iop.org/article/10.1088/1741-2552/aed18a/meta&hl=zh-CN&sa=X&d=8256806253366542674&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9eeLw_dgiKjhnTumveKpyK1z&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: J Cai, Y Wei, Y Liu, K Xu, S Jin, Y Zhang 等 (8 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To assess the incremental predictive value of EEG beyond clinical information, we compared an EEG -only model and a combined clinical– EEG model with clinical-only baselines. The clinical baselines used pretreatment FMA-UE, MBI, MoCA, age and

---

### [161] Illuminance, correlated colour temperature and light exposure duration during reading: condition-dependent EEG responses, contrasts between reading durations and …

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0360132326015453&hl=zh-CN&sa=X&d=8354587248353699083&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9eexNRJKWUth6AaxgxHRTe8A&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: Z Luo, A Ghahramani, J Liu, X Gao, X Qi - Building and Environment, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> By comparison, interactions involving exposure duration were confined to selected combinations of scalp regions and EEG ratios, … , whereas the four EEG ratios responded differently to illuminance and adjusted within-participant

---

### [162] Subject-Specific EEG Attention Index for Personalized Mobile Cognitive Training

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3425/16/12/1418&hl=zh-CN&sa=X&d=8023467177638242278&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9ecgnsh8ygP3MZuQGH2C6RMz&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: A Al-Nafjan, L Alsuhaili, R Alrshoud, S Alharbi… - Brain Sciences, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG attention index used in this study builds on the weighted spectral power methodology introduced in [9]. This study makes four main contributions: (i) Personalized EEG assessment: Implementing and evaluating a subject-specific EEG

---

### [163] Multicenter validation of automated sleep staging using intracranial EEG

**链接**: https://scholar.google.com/scholar_url?url=https://iopscience.iop.org/article/10.1088/1741-2552/aecafe/meta&hl=zh-CN&sa=X&d=8988244041420823570&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9eds-QzQYO9o3Ei9ZJqdHgry&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: X Wei, T Avigdor, Y Jiang, E Minato, A Ho, K Jaber… - Journal of Neural … 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Objective. Manual sleep scoring of long-term intracranial EEG (iEEG) is time-consuming, while simultaneous scalp EEG , electrooculography, and electromyography are often impractical and of variable quality in epilepsy monitoring units. SleepSEEG enables

---

### [164] Altered resting-state EEG microstate organization in children with developmental dyslexia

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41598-026-85178-4&hl=zh-CN&sa=X&d=8617756370234346676&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9efSF7afqOtXni8f6k2ncbsl&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: N Sangtarash, S Gharibzadeh, MR Bigdeli - Scientific Reports, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> The present study investigated differences in resting-state EEG dynamics between children with developmental dyslexia (DD) and typically developing (TD) children in the temporal organization of brain. EEG data were pre-processed and analyzed

---

### [165] Mechanistic insights into mental fatigue from EEG and explainable machine learning in AR-simulated construction at height

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0022437526002458&hl=zh-CN&sa=X&d=2438416958541709736&ei=aPssa6-AJOa-6rQP86TE8AQ&scisig=AC6f9eeOeWX6YZXbJTfgqXEM5CLb&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: X Yang, H Ju, A Harode, T Bulbul, J Withers - Journal of Safety Research, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Introduction : Working at heights is one of the most hazardous activities in construction, where workers experience elevated mental fatigue compared to ground-level tasks. Despite its safety implications, mental fatigue is rarely examined as a dynamic

---

### [166] Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

**链接**: https://arxiv.org/abs/2612.39699
**作者**: Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, Alireza Habibzadeh, Alper Ozdemir, Saba Hashemi 等 (10 人)
**来源**: cs.LG cs.AI q-bio.NC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled data are limited. We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels. During pretraining, an information bottleneck enforces reconstruction through these summary tokens, explicitly encouraging them to capture temporal and popula

---

### [167] Repair Inference after Representation-Alignment Failure

**链接**: https://arxiv.org/abs/2612.38591
**作者**: Qunjie Huang, Weina Zhu
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an alignment map reduces retrieval accuracy, which component should we replace, and can rescaling its output restore the original accuracy? We compare radius and direction swaps between ridge and Procrustes maps for electroencephalography (EEG) to image retrieval. On THINGS-EEG2, direction explains more of the change in the accuracy gap between maps across participants included in versus excluded from encoder training. Replacing the radius helps both groups, so its gains largely cancel in this contrast. For excluded participants, radius replacement recovers 3.46 percentage points more than direction replacement in the initial TSconv experiment and 3.04 points on average across three additional training seeds. The ordering does not recur in a second cohort. We then compute exact accuracy bounds using evaluation labels to choose positive scales for fixed, centered outputs before restoring the mean. For a second EEG encoder, a shared scale per map and panel falls 0.76 points short of

---

### [168] What Does Comparing Supervision Targets Identify? Separating Supervised Vectors from Candidate Weighting

**链接**: https://arxiv.org/abs/2612.38601
**作者**: Qunjie Huang, Weina Zhu
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In symmetric contrastive training, target vectors specify what to match and influence the weight of each candidate in the update. Can a target that performs poorly under ordinary training still help if we change only how those weights are computed? We trained separate electroencephalography (EEG) models for 20 participants. For each participant, we combined scores across three seeds and ranked 166 concepts using model-specific neural templates. These concepts had been used in model development. Rescaling the coordinates of a reference target worsened the mean rank of the correct concept by 1.09 positions. Keeping the rescaled vectors but computing the weights from the reference instead improved mean rank by 0.40 positions relative to the same baseline. Matching the lengths of the AdamW updates alone did not recover this gain. The reversal occurred for a constructed target. For two targets derived from unblurred or cropped images, the evidence did not establish a loss under ordinary tra

---

### [169] When Combining Sources Improves Estimation but Hurts Retrieval

**链接**: https://arxiv.org/abs/2612.39071
**作者**: Anuar Aimoldin, Ayana Mussabayeva, Yankai Chen, Nurdaulet Akhanov, Xue Liu
**来源**: cs.LG cs.IR stat.ML
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Combining a few relevant examples with an independent source can improve our estimate of what to look for yet leave us with fewer relevant results. We study few-shot retrieval in a high-dimensional Gaussian model. In the large-pool limit, we show when competition from irrelevant records creates two thresholds in the fraction returned. Below the first, the examples alone maximize precision, while the weight best for estimation helps only above the second. In between, that weight hurts retrieval, yet a smaller one beats both inputs. The precision-optimal source weight never decreases as the list grows. We observe estimation gains carrying over to image retrieval and trace precision losses to competition in text and EEG retrieval. In EEG-based image retrieval, adding a detector trained on two categories to 16 examples from one improves estimation. All 28 held-out participants show the predicted reversal relative to the examples alone. Mean precision falls 6.8 percentage points in the top 

---

### [170] Finding the Zeitgeist in Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.39630
**作者**: Felix Divo, Paul Rabich, Maurice Kraus, Ruben H\"arle, Simon Kohaut, Patrick Ahrend 等 (8 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable temporal patterns. Moving beyond only probing for hypothesized concepts, SAEs cast opaque model internals into disentangled, often monosemantic features. To structure their large latent space, we establish Zeitgeist, an unsupervised method for fully automated characterization of individual latent features. Zeitgeist enables creating a characterizing atlas of activating geometries, captions, frequency, locality, and positional affinity, describing the inner workings of TSFMs. We demonstrate Zeitgeis

---

### [171] DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

**链接**: https://arxiv.org/abs/2612.35449
**作者**: Sharpa: Shuai Chen, Yiming Chen, Yiyang Chen, Zhongxi Chen, Zhijie Deng, Xiaoyang Du 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [172] Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models

**链接**: https://arxiv.org/abs/2612.39485
**作者**: Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei, Davide Quaglia
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A crater lit from one side looks like a dome lit from the other. Humans resolve this ambiguity by assuming that light comes from above. We show that many monocular depth foundation models behave as if they made the same assumption, and that this has a practical cost. Maps and orthophotos are shown north up, so at northern latitudes the Sun is near the bottom of the image, and some of these models turn ridges into valleys. We use orbital images of Mars and the Moon and aerial images of Earth, where terrain models give the true relief. Each terrain tile is shown to a model in 12 orientations, and we count how often the sign of the predicted relief flips when the light moves from the top of the image to the bottom. The main tests were specified in advance, on sites chosen by written rules before any result was seen. On six new Mars sites, 17 of 21 models show a light-from-above prior. Of those 17, 14 show it again on six lunar sites and 12 on six Swiss sites in colour. Both meet the pre-s

---

### [173] Rethinking Tabular Foundation Models for Data Stream Classification

**链接**: https://arxiv.org/abs/2610.05352
**作者**: Nilesh Verma, Daniel Nowak-Assis, Afonso Louren\c{c}o, Albert Bifet, Bernhard Pfahringer, Maroua Bahri 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [174] LACo: A Lightweight Adapter for Data-Efficient Line Art Colorization with Foundation Models

**链接**: https://arxiv.org/abs/2612.38176
**作者**: Yuxin Zhao, Zihao Zhu, Zhiheng Zhang, Akinobu Maejima, Yuki Koyama
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In cel animation, line art colorization fills each line-enclosed segment with a single palette color, still largely by hand with paint bucket tools. Recent methods automate this process by matching segments between colorized reference and target frames with frozen foundation models, but we identify two opportunities for more efficient adaptation. First, color-guide lines, a production convention absent from natural images, are learned implicitly from raw line art, often requiring more data than early-stage production can provide. Second, although frozen features already provide general correspondence, existing methods train a heavy U-Net from scratch to learn line art priors. We thus propose LACo, a data-efficient framework whose lightweight adapter supplies these task-specific priors to frozen DINOv2 and Stable Diffusion features: the Line-Color Prior Module (LCPM) encodes segment types indicated by color-guide lines as an inductive bias for data-efficient learning, and the Spatial Pr

---

### [175] UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps

**链接**: https://arxiv.org/abs/2612.38404
**作者**: Zhiyun Deng, Shuo Xing, Austin Case, Sichang Su, Zeping Liu, Qian Cao 等 (10 人)
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Current aerial perception benchmarks largely evaluate class-level recognition within the image plane, such as detection, counting, and scene understanding, but do not test whether models can ground visual instances to their corresponding real-world entities in a vector map. This capability is critical for UAV applications that rely on vector maps as compact, structured world knowledge for linking observations to semantics, attributes, and spatial context. We introduce UAV-MapVQA, the first benchmark for cross-view instance-level grounding and geospatial reasoning between UAV images and vector maps. The benchmark contains 336K multiple-choice QA pairs generated from 14,000 real-world UAV images collected across 3 countries (USA, China, and Germany) and more than 1,000 km of flights, using an automatic registration and formally verified QA generation pipeline with human validation. It spans eight tasks across four levels. Each question is provided with two alternative representations of 

---

### [176] STODA: Structured Tiling via Orthogonal Design Adapters

**链接**: https://arxiv.org/abs/2612.37934
**作者**: Harshavardhan Adepu, Vikas Singh
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern foundation models increasingly rely on functional decomposition, representing complex mappings as mixtures of simpler primitives. Sparse Mixture-of-Experts (MoE) architectures provide an efficient realization of this principle, but often suffer from expert collapse. Existing load-balancing heuristics encourage statistical uniformity, yet do not enforce functional diversity by construction. We propose STODA: Structured Tiling via Orthogonal Design Adapters, a framework that partitions the global mapping space using algebraic structures derived from Orthogonal Designs. Each expert follows a lightweight view-core-unview architecture: a fixed Hurwitz-Radon (HR) view transform, a learnable core module, and an inverse mapping. The anti-commutativity and skew-symmetry of the HR family provide a tractable algebraic mechanism for expert diversification: at the generator level they yield orthogonal token views and non-degenerate mixing, while for linearized cores they identify collapse co

---

### [177] Cluster Structure Predicts and Improves Transfer Across Graphs

**链接**: https://arxiv.org/abs/2612.39367
**作者**: Ayan Chatterjee
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph foundation models (GFMs) must classify the nodes of graphs they were not trained on, from a few labels per class. We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes. At test time, we treat the clusters of the target graph, found without labels, as domains under label shift. We prove that re-weighting a model's posterior by the class prior of its cluster is then at least as accurate as both the model and the purity of the clusters, with a gain bounded by how much the clusters depend on the classes. Cluster-prior inference (CPI), a training-free step built on this result, runs after any model that outputs class scores. With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1, better on 13; 7.5 points on ogbn-arxiv) and th

---

### [178] VALID: Validation Aware Leaf Influence-weighted Data Mixing for Physical AI Fine-tuning

**链接**: https://arxiv.org/abs/2612.38122
**作者**: Anjali Parashar, Apoorva Sharma, Heng Yang, Wenhao Ding, Zheng Lian, Chenyu Zhang 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Physical AI foundation models need to be fine-tuned for deployment scenarios that may be underrepresented in training data. This can be done by data mixing, which adjusts sampling rates to improve validation performance. Existing methods reweight fixed sources, overlooking fine-grained operational diversity within each source. We propose VALID, Validation-Aware Leaf Influence-weighted Data mixing, which groups examples into scenario leaves based on operational scenario attributes such as road topology, traffic, lighting conditions, etc. These fine-grained units enable targeted mixing but create a sparse influence-estimation problem. VALID addresses this through a hierarchical Bayesian model that uses shared attributes to estimate influence of scenarios for deployment with fewer measurements, while a validation-anchored prior increases exposure to target-relevant leaves. Together, these components guide KL-regularized mirror descent to refine the training mixture under a limited influen

---

### [179] Rethinking Abstraction in AI

**链接**: https://arxiv.org/abs/2612.37879
**作者**: Filip Ilievski, Zeynep G. Saribatur, Claus-Christian Carbon, Robert L. Goldstone, Pascal Hitzler
**来源**: cs.AI cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI systems, especially foundation models, become societally impactful agents, understanding their abilities and shortcomings becomes increasingly important. Today's statistical AI often learns patterns that fail to generalize to novel contexts, prompting renewed interest in abstraction. We argue that abstraction remains a key challenge for AI meant to empower users reliably, and that progress requires critically examining what abstraction entails. Specifically, four aspects that current AI leaves implicit should become explicit objects of modeling and evaluation: the levels at which abstraction operates, the purpose that selects among them, the ambiguity that keeps alternative interpretations open, and the interaction through which abstractions are revised. We view abstraction as a process of representational reorganization in which levels are constructed and invoked in context. Its purposes range from generalization and problem solving to explanation, communication, and creative ex

---

### [180] Controlled Property Editing in Time-Series Foundation Model Representations

**链接**: https://arxiv.org/abs/2612.38801
**作者**: Alessandro Pagani, Marco Cominelli, Liying Han, Gaofeng Dong, Sergio Benini, Francesco Gringoli 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models can produce accurate forecasts without revealing whether interpretable temporal attributes are accessible to controlled intervention. We study this question through Property Editing in Time-Series Foundation Model Representations (PETS-FMR): dominant frequency in synthetic sinusoids and heart rate in synthetic electrocardiograms (ECGs). A decoder-conditioned $\beta$-variational autoencoder reconstructs a frozen model's hidden state from a continuous residual code and categorical conditioning embeddings. Replacing the rate embedding while retaining the residual code provides a mechanism for controlling the downstream output rate. Results from controlled experiments are presented with Chronos-2, TimesFM, and Sundial. Sinusoidal frequency transitions produce mean shifts close to the expected value across all three models. Similarly for synthetic ECGs, Chronos-2 and TimesFM produce the expected heart-rate shifts in beats per minute (BPM). Frequency probes on C

---

### [181] Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention

**链接**: https://arxiv.org/abs/2612.39658
**作者**: Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, Ashish Reddy Tummuri
**来源**: cs.CV cs.AI cs.IT cs.LG math.IT
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features with poses when views are few, but its errors stay large, because a pose does not say how far away things are. This motivates our main model, which distils depth from a frozen LiDAR autoencoder, turns each patch into an uncertain 3D point, and lets patches of different views attend to each other when they may be the same place. We train it with questions that can be inferred from the given frames, and a teacher that sees the answers. On held-out ARKitScenes rooms, this training pipeline lifts the 

---

### [182] GRACE: Generalizable Camera-Agnostic Ray Encoding for 3D Reconstruction

**链接**: https://arxiv.org/abs/2612.38240
**作者**: Jaehun Kim and Jungwoon Kang and Jongyoo Kim
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Feed-forward 3D foundation models pretrained on perspective images rely on image-plane rotary position encoding, yet under fisheye and equirectangular projections, equal pixel offsets map to different viewing directions. In practice, they break scenes and lose consistent camera poses on wide-FoV inputs, which often lack the camera metadata needed to correct them. We present GRACE, an RGB-only framework that adapts a pretrained model to diverse camera projections. GRACE predicts a camera-local ray field from each image, and parallel adapters encode these rays alongside pixel positions in cross-view attention, without camera parameters at inference. Across pinhole, fisheye, and panoramic datasets, GRACE achieves the best results on nearly every metric of 3D reconstruction, depth, and camera pose estimation.

---

### [183] AdaGeoVLN: Selective Geometry Across Representation Depth and Navigation Time for Vision-Language Navigation

**链接**: https://arxiv.org/abs/2609.18789
**作者**: Quan-Dung Pham, Anh Dao, Danh Vinh Le, Nguyen Viet Tri Pham, The-Anh Nguyen, Zhirui Dai 等 (10 人)
**来源**: cs.RO cs.AI cs.CL cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-language navigation requires aligning language with visual observations while maintaining spatial understanding over time. Geometry foundation models (GFMs) expose intermediate representations throughout their hierarchy, but how navigation policies should use these features and retain historical geometric evidence remains unresolved. We introduce \method{}, a streaming VLN framework that addresses these questions across \textbf{representation depth} and \textbf{navigation time}. Hierarchical GFM--VLM fusion couples earlier, intermediate, and later GFM representations to successive policy stages instead of repeatedly injecting a terminal feature. Navigation-aware GFM memory retains historical VGGT global-attention KV states according to instruction relevance, geometric confidence, and transition novelty under a bounded per-layer budget. Retained states provide geometric context for subsequent observations before fusion with the policy. Across R2R-CE and RxR-CE, \method{} achieves

---

### [184] Variational Imaging with Total Deep Variation: A Foundational Regularizer for Inverse Problems

**链接**: https://arxiv.org/abs/2612.39524
**作者**: Johannes Hertrich, Erich Kobler, Lisa Krimbacher, Sebastian Neumayer
**来源**: cs.CV cs.LG math.OC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regularizers work with any forward model but have lagged behind in performance. We close this gap by extending total deep variation (TDV) to a noise-conditioned smooth energy model and train it on denoising alone with a bilevel scheme. It can be applied to any inverse problem by plugging in the corresponding data term and fitting two scalar hyperparameters, namely the noise level $\sigma$ and the regularization strength $\lambda$. With just 1-2M parameters, it is competitive on image restoration tasks, and clearly outperforms recent plug-and-play and end-to-end models on MRI, CT and non-linear problems. Moreover, fine-tuning on noisy measurements with a SURE-based loss improves performance further.

---

### [185] The Harness: One Agent Harness for Anything that Acts

**链接**: https://arxiv.org/abs/2612.39739
**作者**: Sihan Xu, Zilin Wang, Hui Shen, Zhengjie Xu, Weiyang Jin, Yuwei Niu 等 (10 人)
**来源**: cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodiment. Every decision is ordered code, then learned policy, then language model: the model writes programs that perceive, act, and check their own results; programs call learned action models as bounded skills; agent-written guards react at every step without querying the model; and a fixed shield checks every command. Models, skills, tools, embodiments, and benchmarks enter through configuration. In its Max setting, The Harness reaches 72.12 Score (64.58% SR) across all 34 non-Open RoboDojo tasks i

---
