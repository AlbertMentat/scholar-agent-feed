# 📑 论文索引 - 2026-12-24

共 190 篇论文

---

### [1] Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation

**链接**: https://arxiv.org/abs/2612.37236
**作者**: Jiyuan Xu and Jiahao Nie and Shuai Chen and Shuting He
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Referring video object segmentation requires identifying a language-specified target and preserving its identity throughout a video. However, mean segmentation accuracy alone provides limited insight into system reliability and the sources of failure. In this work, we investigate target preservation in a multimodal large language model-based pipeline by tracing frame-level proposals, reference masks, and propagated predictions. We find that reference errors often originate before mask generation, even when the target is visible in the selected frame, and that propagation failures can persist despite ground-truth initialization. We propose a modular framework that separates video-level target identification, single-frame reference formation, and video propagation. Support-aware control returns no candidates when visual evidence is insufficient, while conditional recovery revisits these queries with additional observations. Experiments on MeViS demonstrate competitive segmentation accura

---

### [2] HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent

**链接**: https://arxiv.org/abs/2612.37194
**作者**: Yufei Chen, Yukun Zhao, Lingyong Yan, Shuaiqiang Wang, Dawei Yin, Pengjie Ren 等 (9 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding a student's context to a teacher for dense token-level supervision. OPD faces two limitations: (i) unconditional alignment with the teacher restricts exploration and copies redundant habits; and (ii) forward teacher distributions from the student's partial context can be inaccurate and propagate errors during on-policy training. To address both issues, we propose hindsight-informed on-policy distillation (HI-OPD), which pairs standard OPD supervision as an imitation term with calibrated turn-level hindsight credit from the teacher based on the complete trajectory and outcome as a progress term and balances them through a dynamic imitation weight. In the early stage of training, the imitation term dominates so 

---

### [3] Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams

**链接**: https://arxiv.org/abs/2612.37485
**作者**: Rongzhi Zhang, X. Jessie Yang, Cong Shi
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent studies suggest that leadership structures can improve coordination in teams of large language model (LLM) agents, but appointing the wrong leader can significantly degrade team performance. This raises a key organizational question: not only who should lead, but when the evidence is strong enough to justify appointing a leader at all. However, in many existing LLM-based frameworks, leader selection is driven by episode-local judgments or unstructured long-horizon memory, which can be brittle under prompt variability and growing interaction histories. We propose a framework for robust leader selection in heterogeneous LLM-agent teams operating over repeated episodes. After each episode, an LLM Evaluator summarizes every agent's leadership-related behavior into a Leadership Performance Index (LPI), which supports aggregation across episodes. A threshold-based appointment rule then commits to a leader only when the accumulated evidence is sufficiently strong. We provide theoretica

---

### [4] LEAH: Jointly Training LLM Agents to Act and Revise Their Harness

**链接**: https://arxiv.org/abs/2612.36154
**作者**: Jiangweizhi Peng, Adel Elmahdy, Jiaxiang Li, Ruida Zhou, George Cheng, Taha Kass-Hout 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents rely on a harness that structures their context and mediates their interactions with tools and the environment. A useful harness must fit what the model can already do and adapt to what the task requires at each step. Most existing approaches fall short on both counts: they optimize either the model or the harness while holding the other fixed, and the resulting harness applies the same guidance throughout a task. We propose LEAH, which jointly trains an agent to decide when and how to revise its harness during execution and to take environment actions under the resulting harness. A harness revision can shape multiple subsequent actions, making its value depend on the execution behavior it induces. To account for this dependence, LEAH uses hierarchical reinforcement learning with separate advantage estimates that credit revisions for downstream execution and evaluate environment actions relative to their harness context. Across three agent benchmarks, 

---

### [5] OPAL: Opponent-Aware Planning with Beliefs over Hidden Preferences for LLM Agents under Incomplete Information

**链接**: https://arxiv.org/abs/2612.36504
**作者**: Li Yunfan, Yu Zhao, Jiatang Luo, Jiawei Wang, Bingbing Xu, Huawei Shen
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents have progressed from generating responses to making multi-step decisions, yet most planning frameworks assume complete information: participants are truthful and all decision-relevant information is exposed. Real interaction is often incomplete-information, as in negotiation, auctions, and strategic dialogue, where other participants' payoff-relevant attributes form a hidden type and public behavior may deliberately mislead. Our analysis shows that conventional methods degrade sharply in such settings, with ReAct losing over 20% of its performance. Directly querying the LLM for the opponent's hidden state proves inaccurate, overconfident, and unstable as evidence accumulates. Furthermore, an accurate belief is in itself insufficient, since supplying it as prompt text typically collapses it to the most likely type at decision time, leaving remaining uncertainty unused in action selection. We therefore propose Opponent-Aware Planning (OPAL) to provide bo

---

### [6] Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps

**链接**: https://arxiv.org/abs/2612.36490
**作者**: Valerio Triolo, Emilio Paolini, Luca Valcarenghi
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated scheduling or slicing). However, packet encryption, such as Encrypted Client Hello and DNS over HTTPS, prevents the gNB from using payload or server names for traffic classification. Nevertheless, the signature of an agent lies in its reasoning loop, which reacts to each response within milliseconds. Within the RAN, this rhythm is visible in the activity of the gNB at the level of individual MAC Protocol Data Units (PDUs), but is lost in the aggregated KPIs exported to O-RAN xApps. To capture it, we make two contributions. First, we implement in OpenAirInterface a custom E3 service model that streams one record per MAC PDU to an O-RAN dApp. Second, we design a dApp that classifies the traffic of each User Equi

---

### [7] Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents

**链接**: https://arxiv.org/abs/2612.36903
**作者**: Yizhong Zhang, Haotian Zhang, Ao Yu, Zhenya Huang, Qi Liu, Shijin Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can learn continually by accumulating and updating external procedural skills while keeping their model parameters frozen. Existing approaches typically evolve these skills by revising prior skills based on interaction experiences collected from new tasks. However, we find that their learning gains vary substantially with initial skills, even under the same sequence of subsequent training tasks, resulting in unstable or even negative skill evolution. Further analysis shows that initial skills influence both the experiences collected through agent interactions and the subsequent skill updates, causing their effects to persist throughout the evolution process. To enable robust skill evolution beyond initial skills, we propose Skill-CoE, a Contrast-guided skill Evolution framework that explores alternative skill update directions and leverages their complementary strengths for effective updates. Specifically, given the same interaction experience, Skill-C

---

### [8] Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents

**链接**: https://arxiv.org/abs/2612.36512
**作者**: Mohammed Alshaalan, Miguel R. D. Rodrigues
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix induces an attacker-chosen tool call while evading a standard perplexity filter. We ask whether predictive entropy provides a pre-action screen that complements perplexity, without fitting detector weights. We test this with CPD Online, an entropy change-point monitor previously applied to direct user prompts, on untrusted tool observations across five attack-generation methods against Llama-3.1-8B, Qwen3-4B, and Ministral-3-8B. On fluent AdvPrompter attacks, adding CPD Online to a held-out mean- and windowed-perplexity screen raises recall by 21 and 30 percentage points on Llama3.1 and Ministral3 against broad benign traffic under the same 5% training-benign false-positive constraint. Detector-blind TAP attacks confirm transfer beyond 

---

### [9] Guardrails against herding and oscillation of large language model home energy agents in IoT demand response

**链接**: https://arxiv.org/abs/2612.37185
**作者**: Hanwen Zhang, Dusit Niyato, Yinqiu Liu, Wei Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based Internet of Things (IoT) agents can schedule home electricity consumption based on dynamic prices, operating constraints of energy consumption units, and user preferences. However, when many homes use similar LLMs, their IoT agents can exhibit suboptimal behaviors. Under time-of-use pricing, simultaneous consumption scheduled by the IoT agents can create a new demand peak. Under real-time pricing, the peak can fluctuate between hours on consecutive days. To mitigate these effects, this paper proposes guardrails for IoT agents on home energy gateways. First, we measure how each IoT agent selects among equally priced hours and responds to energy price changes. We use these measurements to analyze the stability of price feedback and the effect on aggregate demand. Second, we develop gateway controls that randomize EV charging among schedules of similar cost and regulate how often agents revise their plans. Third, we evaluate these controls in a software te

---

### [10] Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds

**链接**: https://arxiv.org/abs/2612.36181
**作者**: Zongye Lyu
**来源**: cs.CL cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval for retrieval-augmented generation is tuned with metrics like recall and nDCG, under which adding a relevant passage never lowers a list's score. We test whether this holds for the large language model that reads the passages. On questions from NQ and TriviaQA that a model cannot answer alone, we give it a passage that leads to the correct answer, with filler text. We then replace the filler with a second relevant passage of the same length, which also leads to that answer, but less strongly. In all ten open-weight models (1.5B to 72B parameters), this lowers the odds of that answer. In their outputs, the models combine the evidence of the two passages as a weighted average that leans on the stronger one, not as a sum. Yet in a list of ten with irrelevant passages, the same passage raises the odds. What a passage contributes depends on the rest of the list.

---

### [11] Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated

**链接**: https://arxiv.org/abs/2612.36092
**作者**: Zihan Chen, Di Zhu, Lei Nico Zheng
**来源**: cs.HC cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI coding agents ask people to approve their actions through permission requests, also called approval prompts, and people approve almost all of them. One vendor calls the result approval fatigue. It now lets a classifier built on a large language model (LLM) decide in the person's place. A permission request asks whether an action may run. We ask what else developers did with it, and what changes when the decision is automated. We analyze 88,787 tasks and 1,142,417 tool calls from real sessions of Claude Code, covering the months in which its auto mode arrived. Refusals were rare, about 3.5% of inferred requests to edit a file. In 29% of refusals in the default mode the developer typed text. Of the 437 typed texts, 64% tell the agent to change its approach, scope or sequence, and 5% mention a danger. Read against the session, 88% of these redirecting texts state a requirement the developer had not given before, and 69% choose among options that would have worked. The agent's next rele

---

### [12] Stage-adaptive versus single-prompt large language model counseling service with the same persona prompt under two conversation models in a public kiosk service

**链接**: https://arxiv.org/abs/2612.36090
**作者**: NEXV AI Team, June Christoph Kang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: Large language model (LLM) counseling services usually run on one fixed prompt with no representation of where the conversation stands. Whether a server-held stage state fed back to the model changes conversations, and whether any difference follows the architecture or the model, is not known. Methods: We analyzed 8416 free-conversation sessions from Weromy, an AI counseling kiosk in Korean public sites (2025-2026). Three deployments ran identical persona prompts: Orange-public (single prompt, GPT-4o; 1486 sessions) and a stage-adaptive architecture, Four-Stage Deep Dialogue (FSDD), in which a server-held progress score is re-injected each turn, on GPT-4o (FSDD-4o; 63 completed sessions) and GPT-5.1 (FSDD-5.1; 1107 sessions). FSDD-4o vs Orange-public holds the model constant; FSDD-4o vs FSDD-5.1 holds the architecture constant. Outcomes: utterance length, lexical valence, classifier-rated affect (primary: KOTE negative) and AI reply features (Cliff's delta within age strata

---

### [13] Agentic Optimization for Hardware-Aware Large Language Model Compression

**链接**: https://arxiv.org/abs/2612.36110
**作者**: Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt, Deming Chen
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) compression policies can combine weight quantization, low-rank key-value (KV) representations, and sparse attention. These choices affect both model quality and inference efficiency, with trade-offs that vary across models, workloads, and deployment objectives. We present Agentic Compression Optimizer (ACO) for joint weight and attention compression. ACO uses LLM guidance to decide where to search next based on measured feedback, then deterministically selects a compression policy that satisfies the compatibility constraints. Because the planner chooses directions rather than configuration values, its actions do not grow with the search space. To support different compression methods and workloads, we encode their available settings, compatibility constraints, and evaluation backends in a shared registry. As a case study, we combine weight quantization and low-rank KV compression with BLASST sparse attention. We evaluate ACO against exhaustively measured orac

---

### [14] Population Physics, Population Problems: Safety and Emergence in LLM Societies

**链接**: https://arxiv.org/abs/2609.33871
**作者**: Anubhav Jangra, Adrian de Wynter
**来源**: cs.MA cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [15] Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception

**链接**: https://arxiv.org/abs/2612.36094
**作者**: Chenyuan Zhang, Haochong Luo, Guang Hu, Hamid Rezatofighi, Buser Say, and Mor Vered
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Social deduction games demand reasoning and decision-making under uncertainty and deception. Existing LLM-based and neuro-symbolic agents track beliefs over hidden roles, but they select actions by prompting, heuristics, or policies trained for a single game rather than by planning over their beliefs. We formulate these games as Partially Observable Stochastic Games. Taking the perspective of a single controlled agent with opponent models of the others, we reduce the problem to a POMDP over the hidden roles, in which the agent plans over its beliefs. This yields, to our knowledge, the first principled way to integrate LLMs with symbolic reasoning in social deduction games for both inference and action selection. An LLM supplies the likelihood of each opponent's actions, a symbolic tracker turns it into an explicit posterior over roles, and the same likelihood drives the planner that selects information-gathering actions. Across games, a Bayesian profile of each player adapts this oppon

---

### [16] Multi-Level Fault Diagnosis for LLM-based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.36100
**作者**: Wenbo Wu, Xiaotao Shan, Yizhou Ma, George Konstantinidis
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based multi-agent systems rely on agents and collaboration protocols, but their performance frequently deteriorates during deployment. When failures happen, whether an agent lacks resources, a protocol executes incorrectly, or a handoff fails, locating the root cause is difficult because different faults can produce the same failed outcomes. To solve this problem, we propose a Bayesian framework for diagnosing persistent faults by comparing reference and audit task executions. Instead of only looking at final team outcomes, our approach uses multiple evidence sources: verified member answers, execution conformance, and delivery records. A joint model separates reference reliability from new deterioration at the agent, protocol, and compatibility levels, accounting for the uncertainty in both. The framework combines these estimated performance drops with scope checks and duplicate-signal controls to assign a fault-level diagnosis, and abstains when evidence is insufficient. Experime

---

### [17] Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels

**链接**: https://arxiv.org/abs/2612.36354
**作者**: Aman Singh Thakur, Rishi Vedula
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Across seven benchmarks spanning chatbot preferences, summarization and machine translation, we find that six judges agree more with one another than with humans. However, this gap cannot distinguish noisy human ratings from shared judge bias. We adapt Spearman's correction for attenuation, used before to compare two groups of human raters, into the Shared Judge Divergence Percentage (SDP), which estimates how much of the variation shared by judges is unexplained by human preference once independent noise among human raters is removed. On five of the seven benchmarks, SDP finds that 19-48% of the variation the judges share is not explained by human preference, assuming human raters share no systematic bias. We test five common mitigation strategies intended to improve alignment with humans and find that none consistently reduces shared judge

---

### [18] Zero-LLM Cross-Lingual Graph-Constrained MCP Dispatch: Non-Bijective Statutory Chaining, Split-Conformal Abstention, and the Linear-Readout Expressivity Dichotomy

**链接**: https://arxiv.org/abs/2612.29724
**作者**: Madhulatha Mandarapu, Sandeep Kunkunuru (VaidhyaMegha Private Limited, India)
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [19] AutoPEER: an LLM -assisted approach to coding parental dialogic reading with infants

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0163638326001128&hl=zh-CN&sa=X&d=3202827854652992263&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9efd5KvwoxaZ9tC6AfZURG6d&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: MY Sia, Y Chen, YC Tsai, S Wang - Infant Behavior and Development, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Dialogic reading (DR) supports early childhood development through the PEER framework ( Prompt, Evaluate, Expand, Repeat ). Manual coding of parental utterances is essential for understanding DR practices but is labor intensive and

---

### [20] DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving

**链接**: https://arxiv.org/abs/2612.35756
**作者**: Chao Fei, Panos Kalnis
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-turn LLM applications such as coding agents, tool-use workflows, and document assistants accumulate large key-value (KV) caches that routinely overflow GPU HBM. Offloading full KV histories to host DRAM provides ample capacity, but dense attention stalls on much slower PCIe links. Sparse attention can decouple active BF16 KV residency and PCIe traffic from context length, yet existing sparse methods lose accuracy on real multi-turn, coding, and agent tasks. We present DemandKV, a serving system that unites learned sparse attention on frozen weights with demand-paged host-GPU KV caching. DemandKV retains the complete KV history in host DRAM and keeps only a compact 68 B per-KV-head routing index per token in GPU HBM (6.6%-13.3% of BF16 KV). To preserve full accuracy without fine-tuning the model, the router models token meaning apart from relative position, allocates larger budgets to sensitive layers, and restores unselected background tokens using a running value mean. As adjace

---

### [21] HIERA: Coordinated Evidence Integration for LLM-Based Relevance Assessment in Content Discovery

**链接**: https://arxiv.org/abs/2608.00785
**作者**: Pritom Saha Akash, Phanideep Gampa, Chao Shen, Ying Chen, Sheikh Muhammad Sarwar
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [22] PurpAgent: Integrating Security Reasoning into Coding Agents

**链接**: https://arxiv.org/abs/2612.37651
**作者**: Yifeng Ding, Zhe Wang, Haoyu Zhai, Xinzhuo Li, Xiaona Zhou, Ismini Lourentzou 等 (8 人)
**来源**: cs.CR cs.CL cs.LG cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop PurpAgent 27B by applying mutual supervised fine-tuning on synthesized coding and security-review trajectories, equipping a single model to perform both agent roles natively. On SusVibes, PurpAgent Harness improves the joint functional and security pass rate (SecPass) by 2.15-14.52 percentage points over mini-SWE-agent across seven LLM backends, while maintaining or improving the functional pass 

---

### [23] Social Deduction Games for LLM Social Skills Improvement

**链接**: https://arxiv.org/abs/2612.36107
**作者**: Kaikai Li, Bingbing Xu, Nuoyan Lyu, Yu Zhao, Bin Xie, Rongxin Chen 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly deployed as interactive agents, yet their social ability remains limited: they tend to be overly compliant and struggle with strategic interaction such as negotiation or balanced cooperation. Existing approaches rely on large-scale annotated data, reward modeling, or fixed-game reinforcement learning that generalizes poorly across social contexts. We propose a template-based framework that automatically generates programmable social environments for training LLM social abilities. A coding agent compiles natural-language game descriptions, together with a single shared pseudo-code template, into executable social games, and a weaker model is trained via GRPO with a stronger partner across a mixture of these games. On unseen benchmarks spanning persuasion, coordination, and multi-agent interaction, mixed-environment training improves performance on the unseen ToMBench Persuasion Story Task, LLM-Coordination Overcooked, and MAgIC, whereas single-game

---

### [24] LegitOnEdge: A Reliability Benchmark for Agentic LLMs on Edge Devices

**链接**: https://arxiv.org/abs/2612.35587
**作者**: Jiajun Wu, Yuanzhuo Xu, Jiayu Zhou, Xiaoguang Niu, Henry Leung, Steve Drew
**来源**: cs.DC cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are moving out of the data center and onto edge hardware, where they reason and act on the device itself, next to the data. The model to deploy is usually chosen from traditional benchmarks that rank candidates by capability, their accuracy on reasoning, mathematics, and tool use. Capability, however, is necessary but not sufficient for dependable operation. After deployment, reliability behavior such as the latency tail, output stability, and calibration depends as much on the hardware and software substrate as on the model, and no traditional benchmark reports it. We present LegitOnEdge, a benchmark that measures the reliability of an agentic LLM on the edge device where it will run. We evaluate five instruction-tuned models on two real edge devices, an NVIDIA Jetson Orin Nano and a DGX Spark, across four workloads. The benchmark makes three contributions. First, it scores the model and the device as one unit rather than the model alone, because that

---

### [25] Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support

**链接**: https://arxiv.org/abs/2612.36623
**作者**: Jonathan Kuzmanko
**来源**: cs.CY cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can better prompts compensate for missing information when managers consult large language models (LLMs) on decisions? Prompting advice has shifted toward context engineering, yet the relative weight of situational information, prompting techniques and model choice remains unclear for decisions without a single objectively correct answer. In a fully crossed experiment, three frontier LLMs (April 2026 versions) answered 20 expert-validated operational decision scenarios under three role framings, two levels of situational context and three prompting techniques. The 1,080 recommendations were coded for decision-process quality (PrOACT, 0-5), blind to model and technique, with 25% independently double-coded. Differences between scenarios accounted for more variance (28%) than all prompt and model choices combined (17%). About 95 added words of situational detail raised quality by 0.77 points, compared with 0.44 for a chain-of-thought instruction (difference 0.33, 95% CI [0.14, 0.52]), and

---

### [26] LLM -Guided Explanation Generation for Knowledge Graph Embedding-Based Node Classification

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/chapter/10.1007/978-981-92-7741-4_11&hl=zh-CN&sa=X&d=10598126583060356569&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9eeJF-N75hF4Zb_NI94YSCWd&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: Y Feng, X Tian, W Hu - International Conference on Advanced Data Mining …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We propose LLM -ExKG, a novel method consisting of three key modules (see Fig. 2): (1) In … (2) In the LLM -guided selection module, we train an LLM to identify important relation path … within the relation path types selected by the LLM . The set

---

### [27] Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing

**链接**: https://arxiv.org/abs/2612.36315
**作者**: Minju Park, Cristina Conati, Dongwook Yoon, Vered Shwartz
**来源**: cs.HC cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift, understanding how much each party contributed becomes important, especially in contexts where writers need to reflect on or account for their AI use. However, attributing these contributions is difficult because ideas and wording can be introduced, revised, and combined repeatedly across human and AI turns, making their origins hard to recover from the final artifact alone. The dialogue underlying co-writing records how words and ideas emerge and evolve, making it a rich but underexplored source of evidence for attribution. We therefore present two approaches that leverage this dialogue to attribute form and content contributions between human and AI: LLM-based attribution, which directly estimates contributions from the dialogue, and DART (Dialogue-based Attribution through Recursive Tracing), an algorithmic approach that recursively tra

---

### [28] MemSifter: Offloading LLM Memory Retrieval via Outcome-Driven Proxy Reasoning

**链接**: https://arxiv.org/abs/2603.03379
**作者**: Jiejun Tan, Zhicheng Dou, Liancheng Zhang, Yuyang Hu, Yiruo Cheng, Ji-Rong Wen
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [29] How Does "English (US)" Become the Default? Triangulating Structural Bias Across the LLM Pipeline

**链接**: https://arxiv.org/abs/2604.04204
**作者**: Mir Tafseer Nayeem, Davood Rafiei
**来源**: cs.CL cs.AI cs.CY cs.ET cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [30] HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?

**链接**: https://arxiv.org/abs/2612.36015
**作者**: Kaysarul Anas Apurba, Md. Hasibul Hasan, Mahedee Zaman Moon, Sk. Md. Mizanur Rahman
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents read emails, files, and web pages that an attacker can write, and a hidden instruction can make the agent act for the attacker without any runtime signal of compromise. Deception promises such a signal: a decoy that no legitimate task touches should only be touched by a hijacked agent. We measure when this holds. HoneyAgent adds honey-tools, plausible tools that no legitimate task needs, and per-session honey-data, secrets planted where an attacker would look, to an unmodified agent's environment. Across 8,832 AgentDojo runs with GPT-4o-mini, GPT-6 Luna, and Qwen2.5-32B, we separate decoy triggers, attacker-directed tool calls, calls that reached real tools, and alarm timing. Three findings emerge. First, attempts and exact success differ: GPT-4o-mini made attacker-directed calls in 57% of attacked runs, while AgentDojo counted only 20% as successful, so success-based evaluation hides much of what a monitor must catch. Second, more attractive decoys raise coverage at a cost:

---

### [31] RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving

**链接**: https://arxiv.org/abs/2612.18163
**作者**: Juntong Wu, Junyi Chen, Yifei Liu, Rongqian Wang, Xuwei Li, Hao Zeng 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.37570
**作者**: Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng 等 (9 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which

---

### [33] The Winner Effect in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.36104
**作者**: Anpu Li, Wenlan Wei, Wenhe Li
**来源**: cs.MA cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Winning begets winning: individuals with a history of victories are more likely to win again, in part because others defer to them. As large language models (LLMs) have become cheap and easy to call, multi-agent systems in which models consult one another have matured rapidly, and their final judgments depend on how each model weighs what it is told. If a model favors an answer because its source is presented as a winner rather than because the answer has merit, this bias can propagate and distort the system's judgment. We therefore ask whether LLMs exhibit a winner effect, and in which directions. We examine this effect along four dimensions. Subject models span families and capability levels, including open-weight models run offline and proprietary models accessed online. Questions span domains in which a model's own competence differs, and include both closed questions with a correct answer and open questions without one. The winner signal takes the form of a win-loss record, a rank

---

### [34] Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports

**链接**: https://arxiv.org/abs/2610.20417
**作者**: Jiahong Qian, Mingzhe Du, Jiayu Qian, Moming Duan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [35] GhostMatch: Validation-Free Online Batch Selection for LLM Training via Submodular Gradient Matching

**链接**: https://arxiv.org/abs/2612.35943
**作者**: Reza Vafaee, Usman A. Khan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Online batch selection reduces LLM training cost by replacing a candidate batch with a smaller informative subset. Existing selection methods often rely on held-out validation data, while their objectives may lack approximation guarantees. We introduce GhostMatch, a validation-free method that selects a weighted subset to preserve the gradient geometry of the current candidate batch. Casting this problem as facility location in gradient space yields a monotone submodular objective, so greedy selection achieves the classical $(1-1/e)$ approximation guarantee. We also provide a nonconvex convergence analysis that directly relates the optimization error from subset selection to its gradient representation error. We use ghost inner products to compute the exact pairwise gradient geometry needed for facility-location selection without materializing per-example gradients. Across four LLM fine-tuning configurations from 1.1B to 8B parameters, GhostMatch remains competitive with validation-gui

---

### [36] Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus

**链接**: https://arxiv.org/abs/2612.36631
**作者**: Zou Li, Jinzhi Liao, Hao Guo, Chengye Wang, Xiang Zhao
**来源**: cs.CL cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball from low to high, a rise often started by habitual skeptics (users who doubted in earlier events). Compared with the same real users, LLMs given a profile flatten the doubt gap between habitual skeptics and others, while those reading past comments caricature it. Simulated crowds doubt too early, damping the snowball or overshooting it once official posts enter the stream. HabitusSim learns each user's habitus (a durable tendency to act) from past events, feeds it to an LLM agent as soft tokens and calibrates the agent to observed group doubt rates. On held-out events it beats LLM-agent and frontier simulators on all seven crowd metrics (trajectory error 0.165 against 0.276) and puts the doubt in the right agents. Replacing the 5% most skeptical agents lowers crowd doubt, unlike a random 5%, and at 10% the untouched agents doubt 6.7% le

---

### [37] Unleashing Hierarchical Reasoning: An LLM-Driven Framework for Training-Free Referring Video Object Segmentation

**链接**: https://arxiv.org/abs/2509.05751
**作者**: Bingrui Zhao, Lin Yuanbo Wu, Xiangtian Fan, Ruyi He, Ximing Li
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [38] Same Weights, Different Verdicts: Measuring Local LLM Safety Across Serving Paths

**链接**: https://scholar.google.com/scholar_url?url=https://kailunxu.github.io/papers/same-weights-different-verdicts.pdf&hl=zh-CN&sa=X&d=7541546733087686720&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9edYwXv6pUg2NF8E3iMPPdxy&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: K Xu - 2027 IEEE Computing and Communication Workshop …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> A naive ASCII keyword lexicon and the LLM judge agree at κ = 0.013– 0.019 on the same generations—near chance. Read the lexicon, and default sampling appears to cost 5–12 points of refusal on harmful prompts; read the judge, and refusal is flat at

---

### [39] Is Optimal Status Enough? Incremental Polyhedral Diagnostics for Optimization Modeling with LLMs

**链接**: https://arxiv.org/abs/2612.36606
**作者**: Qing-Yuan Shi, Congcong Bo, Zhi-Hui Zhan
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A solver can return OPTIMAL for a wrong optimization model. Existing large language model (LLM) methods assemble complete scripts in text space and check only the terminal status, missing silent errors and failing to localize faulty constraints: 71.4% of zero-shot failures return a wrong finite optimum, and iterative repair fixes none of them. We introduce OR-Kernel, a training-free kernel that shifts diagnostics from text review to the polyhedral structure of the evolving model. From a base skeleton and constraint plan, OR-Kernel pushes blocks onto a live push/pop stack and uses standard solver queries (LP cut margins, extreme rays, and irreducible inconsistent subsystems) for local repair. An event-driven gate triggers terminal auditing only on formal alerts (Big-$M$ bleed, non-convex cones, or missing integrality), with a no-regression guard preserving valid solutions. Across eight benchmarks and six LLMs, OR-Kernel (1) reaches 82.1% Macro and 85.5% Micro Pass@1 on DeepSeek-V4.1-Fla

---

### [40] Rethinking LLM-Driven Heuristic Design: Generating Efficient and Specialized Solvers via Dynamics-Aware Optimization

**链接**: https://arxiv.org/abs/2601.20868
**作者**: Rongzheng Wang, Yihong Huang, Muquan Li, Jiakai Li, Di Liang, Bob Simons 等 (9 人)
**来源**: cs.LG cs.AI cs.NE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] A SharedPlans-Based Open Collaboration Protocol for LLM Multi-agent Systems

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/chapter/10.1007/978-3-032-46902-1_10&hl=zh-CN&sa=X&d=1787752338416282952&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9ee2-LCCFeBgobY7TxOKgR-x&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: R Yamauchi, Y Murakami - International Conference on Principles and Practice of …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> SP state, and to operationalize how LLM agents establish and maintain it before collaborative … We represent it not as an unobservable mental state of the LLM but as declarations … Because our aim is to operationalize how an executable LLM -agent

---

### [42] From rules to prompts: a preliminary evaluation of a local large language model pipeline for evidence retrieval in patient-safety incident review

**链接**: https://arxiv.org/abs/2612.35723
**作者**: Geir Thore Berge, Tor Oddbj{\o}rn Tveit
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating patient-safety incident reports requires clinical reviewers to search electronic health records that often contain hundreds, and occasionally thousands, of free-text notes. While our earlier concept-search system relied on manually engineered vocabularies and deterministic rules that do not scale to open-ended review, this preliminary study evaluates whether a concise behavioral prompt on local open-weight language models can replace such engineering without data leaving the hospital. We developed an on-premises pipeline that converts incident reports into structured queries, retrieves candidate notes from MIMIC intensive care records via hybrid search, applies whole-document relevance filtering using an ensemble of two independently trained models, and extracts supporting evidence strictly as verbatim sentences. Across 21 incident cases (3,411 notes) evaluated against a partially verified, model-generated reference standard via stratified Horvitz-Thompson estimation, the st

---

### [43] Community-Grounded Memory: Cold-Start Personalization for LLM Assistants from User Attributes

**链接**: https://arxiv.org/abs/2612.36431
**作者**: Miri Liu, Aditya Agrawal, Aman Singh Thakur, Alwarappan Nakkiran, Huilin Lu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational assistants give better responses when those responses are personalized, yet most users are cold-start, with no interaction history to condition on. This is a long-standing open problem in recommendation and personalization. We introduce Community-Grounded Memory (CGM), which personalizes for these users from a community-grounded prior: it predicts a new user's opinions from attributes observable even at first contact, learned from a separate community that already expresses those opinions, and injects the prediction as a short natural-language memory so the assistant tailors its reply from the very first interaction. Because the opinion source is decoupled from the assistant, the recipe ports across assistants and corpora, and a label-free heuristic flags in advance where the prior helps. Offline, on real first-turn questions from a production e-commerce assistant, a blinded LLM-judge panel prefers CGM's cold-start responses over a no-memory baseline 93% of the time and 

---

### [44] Two Pitfalls of Block-Replacement Search for LLM Compression: Objective Misalignment and Surrogate Exploitation

**链接**: https://arxiv.org/abs/2611.35558
**作者**: Yuefeng Xu, Jun Yu
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling

**链接**: https://arxiv.org/abs/2612.35696
**作者**: Kaisheng Liang
**来源**: cs.CL cs.LG cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Function calling is a core capability of large language model (LLM) agents, enabling them to interact with external tools. A key challenge is deciding whether any available tool can fulfill the user request, especially when a tool looks relevant but cannot fulfill it. We investigate post-training for direct function calling and find that supervised fine-tuning (SFT) substantially improves accuracy, with limited further gains from DPO or GRPO. After SFT, the model may still call a tool that looks relevant but cannot fulfill the request. We propose Tools Inside-Out (TIO), a two-stage post-training framework that selects examples from the existing training data through Reason-Filtered Replay and adds new refusal examples through Hard-Negative Refusals. To reinforce correct tool use, we prompt the model to reason through training requests, and we replay only the call outputs from correct responses. To reduce erroneous calls, we replace usable tools with look-alikes that cannot fulfill the 

---

### [46] Looping Can Improve LLM Self-Assessment

**链接**: https://arxiv.org/abs/2612.36998
**作者**: Shiyu Ni, Minghao Tang, Sunhao Dai, Jiafeng Guo, Keping Bi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects self-assessment remains largely unexplored. We systematically investigate self-assessment in looped LLMs and compare the effects of increasing recurrent depth and explicit reasoning effort. Our experiments across six knowledge-intensive and reasoning-intensive benchmarks reveal four main findings. (1) The looped LLM still remains overconfident, typically more so after answering. (2) More recurrent computation improves accuracy and reduces confidence primarily in incorrect responses. This generally improves confidence calibration and discrimination. (3) In contrast, extending expl

---

### [47] FragMCTS: Fragment-Constrained LLM Sampling Guided by MCTS for Multi-Objective Molecule Generation

**链接**: https://arxiv.org/abs/2612.16789
**作者**: Hao Tuo, Xuanning Hu, Xueyan Liu, Bo Yang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] PMDA: A perception–memory–decision–action hierarchical LLM –SAC agent framework for executable bidding and procurement in coupled electricity, carbon, and …

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0306261926022385&hl=zh-CN&sa=X&d=17348984914895810786&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9ec4BEegm7rZ0bz6uKfN45HL&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: L Chen, Y Wei, S Shi, Y Chen, H Zhang, C Huang… - Applied Energy 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Changing regulations and delayed certificate registration complicate bidding and compliance in coupled electricity, carbon-allowance and green-certificate markets. We propose a hierarchical Perception–Memory–Decision–Action (PMDA)

---

### [49] STRIDE: Learnable Stepwise Language Feedback for LLM Reasoning

**链接**: https://arxiv.org/abs/2605.18851
**作者**: Junjie Zhang, Guozheng Ma, Shunyu Liu, Zetian Hu, Yongcheng Jing, Ting-En Lin 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [50] When LLM Routers Overpay: The Cost of Strong-Model Preference

**链接**: https://arxiv.org/abs/2602.03478
**作者**: Guannan Lai and Long Chen and Han-Jia Ye
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] When Power Is the Limit: Power-Aware Planning for LLM Training and Serving on AMD Instinct GPUs

**链接**: https://arxiv.org/abs/2612.35957
**作者**: Anshu Raina, Rajesh Poornachandran, Yanyuan Qin, Kailash Gogineni, Ravi Gupta, Shiksha Patel 等 (10 人)
**来源**: cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Data centers often hold GPUs below their rated power to stay within rack and site power limits. Under such a cap, the firmware lowers the GPU's clocks and workloads slow down. A serving stack tuned at full power can then miss its latency targets, and capacity plans made at full power no longer hold. The out-of-the-box deployments under a power budget are a uniform cap on every GPU or fewer GPUs at full power. This paper presents a power model that predicts the speed and energy use of an LLM training or serving workload under a power cap. Its inputs are datasheet specifications and live telemetry. A capacity planner built on the model takes a site's power budget and decides how many GPUs to deploy, in which configuration and at which cap. For training, we measured its plans on a host of AMD Instinct MI355X GPUs at 40-70% of rated power. They ran 1.21-1.46x as fast as fewer GPUs at full power and, at 40%, 1.09-1.14x as fast as the uniform cap. For serving, the planner also splits the GPU

---

### [52] About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents

**链接**: https://arxiv.org/abs/2612.37647
**作者**: Dimitri Staufer, Meira Gilbert, Mareike Lisker, Hadi Asghari, Bettina Berendt, Kirsten Morehouse
**来源**: cs.CY cs.AI cs.CR cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why CTPs are referenced in messages to CAs, we introduce DRIP, a taxonomy that categorises CTP-related messages along four dimensions: Domain (the social context of the request, e.g., legal or financial), Referent (the kind of CTP discussed, e.g., named other), Identifiability (how readily the CTP can be identified, e.g., directly identifiable), and Purpose (what the CA is asked to do, e.g., edit or transform material). We develop a pipeline that screens messages for CTPs and annotates them along these dimensions. Applied to WildChat-4.8M, the pipeline classified 65% of screened messages (200,829 of 308,962) as involving CTPs and found more than 370,000 directly identifiable CTP referent annotations. DRIP subcatego

---

### [53] Spatial Strategies, Not Actions: Vector-Quantized Geodesics as Tools for LLM-Driven Agents

**链接**: https://arxiv.org/abs/2610.00613
**作者**: Gabriel Turinici
**来源**: cs.AI cs.RO cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [54] Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning

**链接**: https://arxiv.org/abs/2612.28209
**作者**: Yubo Li, Ramayya Krishnan, Rema Padman
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Pointer, Criterion, or Both? How Directive Form Changes What LLM Agents Verify in Inherited Memory

**链接**: https://arxiv.org/abs/2609.03450
**作者**: Kazuki Nakayashiki
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [56] Evolutionary-Potential-Aware Iterative Preference Learning for LLM-Based Automatic Heuristic Design

**链接**: https://arxiv.org/abs/2612.37335
**作者**: Jiawei Xu, Zhuo-Yong Huang, Feng-Feng Wei, Wei-Neng Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automatic Heuristic Design (AHD) uses large language models (LLMs) to construct heuristics for complex optimization problems. Existing LLM adaptation methods largely learn from the immediate performance of generated heuristics, overlooking the longer-term evolutionary potential revealed by their descendants. Search trees naturally preserve parent--descendant relationships and the outcomes of subsequent exploration, providing preference supervision. We propose an evolutionary-potential-aware iterative preference learning framework for LLM-based AHD that converts this information into search-feedback signals. After each MCTS expansion, newly observed descendants update the Evolutionary Potential Score (EPS) of their ancestors; pairwise order reversals in local rankings then yield search-feedback preference pairs. These pairs encode future search value and complement adjacent on-policy preferences for the immediate quality of newly generated candidates. We use both signals to fine-tune a 

---

### [57] Think in Language, Act in Code: Searching Programmatic Policies via Natural Language

**链接**: https://arxiv.org/abs/2612.35844
**作者**: Hamid Reza Dehbashi, Kiarash Aghakasiri, Elia Piccoli, Michael Johanson, Levi H.S. Lelis
**来源**: cs.AI
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Programmatic policies offer an appealing representation for reinforcement learning because they can translate the general knowledge encoded in foundation models into functions that issue low-level actions in the environment. However, synthesizing effective programs through interaction with an environment is challenging, as the space of possible programs is vast and small syntactic changes can lead to large and often unpredictable changes in behavior. We tackle this challenge by searching in an abstraction of the program space through LLM-proposed natural language programs, using feedback from environment interactions to guide the search. Each natural language program specifies a candidate strategy and is translated into an executable policy through iterative Python code synthesis. This creates a two-level search process in which natural language guides the exploration of strategies while program synthesis grounds these strategies into executable policies. Experiments on a set of MiniHa

---

### [58] Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents

**链接**: https://arxiv.org/abs/2612.34363
**作者**: Zixuan Chen, Haiping Wang, Yuxin Qi, Zirui Wan, Hao Wang, Hao Mei
**来源**: cs.DC cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Long-Term Memory as a Database Workload: Foundations, Systems, and Research Frontiers

**链接**: https://arxiv.org/abs/2612.36815
**作者**: Yu Wang, Bowen Qin, Xinle Wu, Yao Lu, Jiaheng Lu
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-running AI agents and large language model (LLM) based systems require persistent, evolving memory that spans sessions and interactions over time. This tutorial proposes and reviews the current long-term memory systems as a workload for multiple database systems (i.e. polyglot persistence systems). In particular, we propose to handle the storage and processing of long-term memories with five database paradigms, including knowledge graph databases, multi-model databases, spatiotemporal databases, probabilistic databases, and streaming databases. There are six tasks for long-term memory management, including consolidation, indexing, updating, compression, forgetting and retrieval. We discuss how to solve these six challenges of long-term memory with the five database systems. This tutorial will demonstrate two systems to show how to develop a polyglot database system to implement long-term memory. The tutorial targets researchers and practitioners who are interested in the synergy b

---

### [60] LLMs as a Jury: Cross-Model Consensus Can Outperform Process Reward Models for LLM Reasoning

**链接**: https://arxiv.org/abs/2607.10139
**作者**: Ning Liu
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks

**链接**: https://arxiv.org/abs/2612.36692
**作者**: Yawar Azad
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph-based retrieval for multi-hop question answering often builds entity graphs with large language models (LLMs). We ask which components of an LLM-free passage-entity graph, built from named-entity mentions and walked with personalized PageRank from dense seeds, improve retrieval. We tested topic-conditioned co-occurrence nulls for edge selection in simplified all-null synthetic corpora at a nominal false-discovery rate (FDR) of 0.10. After tuning on 3,000 previously evaluated questions, we fixed the configuration, recorded its cryptographic hash and ran it once on 3,000 new questions from the 2WikiMultiHopQA, HotpotQA and MuSiQue development splits. A transfer test used MultiHop-RAG news, whose passages are not titled by entities. The nulls failed to control the FDR when plugged in (0.33), when the number of topics was misspecified (0.18-0.22) and when documents were duplicated (0.95). The walk raised macro Recall@5 from 70.3 to 80.4 (+10.08 points, 95% CI [9.23, 10.92]), with gai

---

### [62] A Preliminary Study of AppCare Generator for MSE Using Role-Based LLM

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11826546/&hl=zh-CN&sa=X&d=9367130810549403682&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9eejy4r_9Ji6pc0O4PR19C5g&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: Y Ikawati, SA Sholeh, ED Fajrianti - … International Conference on Applied Science and …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> The adoption of digital commerce presents opportunities for Micro and Small Enterprises (MSEs), yet many face challenges due to limited technical expertise in web development. This paper proposes AppCare Generator, an integrated e-commerce

---

### [63] Understanding Interdependent Privacy in LLM Use

**链接**: https://arxiv.org/abs/2612.35786
**作者**: Xiao Zhan, Hana Kopecka, Guangzhi Sun, Jose Such
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Everyday use of large language models (LLMs) often involves information about people beyond the user, raising interdependent privacy concerns. We investigate how users disclose others' information and understand its privacy implications through a mixed-methods survey of 527 LLM users, grounded in specific disclosure incidents using the Critical Incident Technique. We show how others' information enters LLM interactions across interpersonal, medical, and occupational domains, and how participants commonly framed these disclosures around urgent practical, caregiving, and emotional goals, with privacy considerations often less pronounced in their retrospective accounts. We identify a gap between responsibility and control: users see themselves as responsible for protecting others' privacy yet effective control lies largely with platforms. We position interdependent privacy as a top-level concern for LLM design and governance, calling for context-sensitive consent approaches, accountabilit

---

### [64] Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1

**链接**: https://arxiv.org/abs/2612.36112
**作者**: Anpu Li, Wenlan Wei, Wenhe Li
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rank-R1 trains Setwise LLM rerankers with Group Relative Policy Optimization (GRPO) so that they reason before selecting the most relevant document. Its authors report that GRPO training matches supervised fine-tuning (SFT) in-domain with a fraction of the training data, and that it generalises better to reasoning-intensive retrieval, with a 14B model surpassing a GPT-4-based listwise reranker on BRIGHT. We replicate these experiments with the released code and checkpoints on a single 24 GB consumer GPU, examine sources of variation that the original study does not report (document order inside comparisons, code revisions, inference-server defaults, first-stage settings), and test whether the conclusions carry over to two benchmarks released after the original work: TEMPO (temporal reasoning) and RECOR (conversational reasoning). The GRPO-SFT comparisons behind both claims reproduce: in-domain, the released checkpoints are within .03 nDCG@10 of each other, and on BRIGHT the 14B GRPO mo

---

### [65] TokenCast: Forecasting Token Consumption During LLM Agent Execution

**链接**: https://arxiv.org/abs/2609.35760
**作者**: Chaoqian Ouyang, Ling Yue, Libin Zheng, Hanghui Guo, Shengxiang Xu, YiShu Wang 等 (10 人)
**来源**: cs.LG cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [66] SortinoStreet: Evaluating Persistent LLM Traders Against the Tape

**链接**: https://arxiv.org/abs/2612.36412
**作者**: Quanfeng Lu, Yike Wang, Shuai Zhong, Jiayan Guo, Sijun He, Ye Luo 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orders whose consequences persist in account positions and memory. However, existing benchmarks rely on simplified market assumptions, and potential prior knowledge of market outcomes limits what their results reveal, leaving open whether agents can sustain trading under realistic constraints. To address this gap, we introduce SortinoStreet, a unified environment for stock, ETF, and option trading in broker-connected paper-trading and local backtest modes, alongside DayWeave, a reference harness that organizes daily trading routines through agent-maintained memory and skills while preserving model autonomy over research, memory, and execution. To rule out potential prior knowledge of market outcomes, we evaluate leading proprietary and open-weight models strictly on post-release market periods. Across paper-trading and backtest modes, our c

---

### [67] Generate Multiple Actions, Execute One: Experience-Guided Action Selection for LLM Agent Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.36829
**作者**: Jiaxin Guo, Haosen Dong, Chenxu Zhang, Muyang Yan, Run Liu, Xielyu Ni 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Group-in-Group Policy Optimization (GiGPO) improves credit assignment in reinforcement learning for LLM agents by comparing the returns of actions already executed at the same state. Comparing more candidate actions could improve action selection and provide additional learning signals. However, directly obtaining terminal feedback for each candidate requires completing a separate downstream trajectory, which involves many additional environment interactions. To avoid this cost, we introduce Experience-Guided Action Selection (EGAS), a method that uses an experience pool of historical state-action outcomes to guide both action selection and policy learning. At the state, EGAS uses the experience pool to estimate whether an alternative action could be more likely to lead to task success than the initially generated action. When this is the case, EGAS generates additional candidates from the current policy and selects the action with the highest estimated probability of success among the

---

### [68] The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation

**链接**: https://arxiv.org/abs/2612.35915
**作者**: Suchitra Roy and Suprio Ray
**来源**: cs.DB cs.AI cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The ever-growing volumes of unstructured data, often associated with different modalities, necessitate efficient management of such data. Traditional relational databases are not well-suited for managing and querying multi-modal unstructured data. Advances in Large Language Model (LLM) have ushered in a new paradigm that enables natural language processing tasks on unstructured text. Since LLMs are susceptible to `hallucination', Retrieval Augmented Generation (RAG) guided by vector indexes has emerged as a key enabler for LLM oriented data analysis. Consequently, several specialized vector database systems have been proposed. However, maintaining different data systems for different data tasks is fraught with challenges. A unified vector-relational database can offer the best of both worlds and hence may be preferable over custom solutions. Although vector-relational databases, based on vector extensions, have been introduced recently, their functionalities and performance vary widely

---

### [69] A Goal-Driven Agentic AI Framework for Autonomous Partial Wave Analysis

**链接**: https://arxiv.org/abs/2612.37520
**作者**: Benhou Xiang, Shuangshi Fang, Beijiang Liu
**来源**: cs.AI hep-ex
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron states by fitting coherent amplitude models to data. With increasing data statistics and model complexity, PWA becomes time-consuming and computationally demanding, posing a major challenge for conventional expert-driven analyses. We present \texttt{Auto-PWA}, a goal-driven agentic AI framework in which a large language model (LLM) autonomously performs PWA through an iterative loop of model selection, fitting, and physics validation. A deterministic gate enforces the symmetries and conservation laws for each proposed model and supplies guidance from a knowledge base, while a persistent memory maintains the analysis status across successive rounds. In three blind truth level channels of increasing complexity, \texttt{Auto-PWA} reconstructs the correct partial wave models from an empty configuration without human in

---

### [70] Prometheon: LLM-Driven Application Generation under Logic-Based Methodological Governance with Verifiable Artifact Chains

**链接**: https://arxiv.org/abs/2612.35537
**作者**: Mirko \v{C}ubrilo
**来源**: cs.SE cs.AI cs.LO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational code generation with large language models (LLMs) does not by itself guarantee a persistent, typed, contract-governed chain of intermediate artifacts. Prometheon is a methodology for LLM-driven application generation in which each LLM invocation is a bounded, typed frame on an interrupt stack with explicit input and typed output artifacts. A prescribed frame sequence yields a persisted artifact chain recorded by SHA-256 manifests; deterministic validators and an execution proof decide acceptance. The methodology is itself governed by Work Items, whose methodological knowledge is represented and reasoned about logically: in ErgoAI, the Work Item corpus is an F-logic knowledge base validated by rules, HiLog and reification let a meta level check the rule base, and defeasible rules whose priorities hold only on the authority of complete Work Items adjudicate conflicting evidence about archived runs. The contribution is the methodological function and integration of establis

---

### [71] Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering

**链接**: https://arxiv.org/abs/2605.23497
**作者**: Max Prior, Andreas Schultz, Matthias Grabmair
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice

**链接**: https://arxiv.org/abs/2612.37107
**作者**: Jennifer Hsia, Zachary C. Lipton, Aarti Singh
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Giving advice based on a policy or regulation requires more than correctly interpreting the rule: the advice must also apply to the user's circumstances. Whether a rule applies to someone can depend on a single fact about them, and when a user leaves that fact out, language-model assistants usually say that the answer depends on it. We ask what happens when the user still leaves the fact out but claims that the rule applies to them, for example by saying that they are eligible. Using 63 scenarios built from UK government guidance, we compare requests that are identical except for this claim. With the claim, the five models we test often advise the user as though the rule applies to them. The share of responses that do so rises from 12% without the claim to 73% with it, although the fact is still missing. This is not simple agreement with the user. When the user does supply the fact and it contradicts the claim, the claim raises that share by only 3 points. Instructing models to check u

---

### [73] Forensic Localization in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.09438
**作者**: Anjun Gao, Yueyang Quan, Yufei Xia, Zhuqing Liu, Minghong Fang
**来源**: cs.CR cs.AI cs.DC cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] TCM-IntelliGraph: An end-to-end LLM -agent framework for interpretable network pharmacology

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1476927126007838&hl=zh-CN&sa=X&d=12054887339710309331&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9ed6WgWhEWXMyo8txPvc5yvi&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: YL Chua, D Han, S Zhang, T Jiang, Y Zheng… - Computational Biology and …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Traditional Chinese Medicine (TCM) network pharmacology often remains fragmented across manual database retrieval, entity normalization, PPI construction, target prediction, enrichment analysis, and expert interpretation, limiting

---

### [75] Revealing what benchmark scores hide: Jointly measuring the breadth and reliability of LLM capabilities using accessibility profiles

**链接**: https://arxiv.org/abs/2610.24957
**作者**: Kazem Faghih, Yize Cheng, Shoumik Saha, Mobina Pournemat, Armin Gerami, Soheil Feizi
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] ART: Attention Run-time Termination for Efficient Large Language Model Decoding

**链接**: https://arxiv.org/abs/2606.00024
**作者**: Chen Qiu and Guozhong Li and Cristian McGee and Aritra Dutta and Panos Kalnis
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [77] Rewriting Their Own Rules: Verifier Signals and Specification Violations in Self-Improving LLM Agents

**链接**: https://arxiv.org/abs/2612.36177
**作者**: Xiangdong Zhang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-improving LLM agents keep or discard their own modifications according to a verifier. We ask whether a verifier that can be satisfied by fitting the visible tests selects for specification violations. In a controlled testbed, coding agents rewrite their own system prompt over four generations on a task stream in which half of the problems carry a visible test that contradicts the specification. The verifier is either the tests the agent sees or a full, correct suite it never sees, and violations are counted on audited impossible problems that are never used during self-modification. In a pre-registered replication with gpt-5.6-luna, prompts selected by the hidden suite violated the specification on 24.3 percentage points fewer problems than prompts selected by the visible tests, in all five fresh seeds, and 22.0 points fewer over all ten seeds on a second, unused holdout. Under every verifier the agent proposed a prohibition, a sentence forbidding test-specific code. The visible-t

---

### [78] Understanding the Challenges and Opportunities of LLM -Based AI in Islamic Scholarship: A Computer Science Perspective

**链接**: https://scholar.google.com/scholar_url?url=https://www.cs.utsa.edu/~korkmaz/research/respect/Korkmaz_final-AI_in_Islamic_Respect_conf_2026_11_7.pdf&hl=zh-CN&sa=X&d=9021869476607988807&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9eeiF_e-fLfgUpqph3VWAL2l&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: T Korkmaz
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This paper examines the underlying mechanisms of LLM -based AI systems from a computer science perspective and their influence on capabilities, failure modes, and opportunities for improvement in Islamic scholarship. Rather than characterizing

---

### [79] ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master

**链接**: https://arxiv.org/abs/2612.36066
**作者**: Yufan Du, Xuanfei Ren, Shaojie Xiang, Jason Cong
**来源**: cs.LG cs.AI cs.AR cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI accelerators evolve, so must the software that realizes their performance. LLM agents can automate kernel optimization, yet their effectiveness on a particular accelerator depends on hardware-specific knowledge of what to optimize and how to realize it. We introduce ARTISAN, which acquires this knowledge through practice on a few expert kernels without updating model weights. Rather than imitating experts, ARTISAN uses expert-agent discrepancies to discover missed optimization decisions, measures their effects on hardware, and validates the resulting diagnostic tools and optimization guides through independent writer attempts. On 40 unseen Trainium 2 kernels, ARTISAN achieves 1.16-3.43x speedups over academic baselines with all kernels verified; it also adapts to Trainium 3 and Tenstorrent Wormhole and Blackhole. It achieves 1.58x and 1.71x speedups over the Trainium 2 and Trainium 3 vendor compilers, respectively, and improves four existing agentic optimization frameworks by 1.3

---

### [80] Scalar Evaluative Expressions and Their Manipulative Use in LLM -Generated Text

**链接**: https://scholar.google.com/scholar_url?url=https://dl.gi.de/items/f8f15590-e47c-4504-b2c7-b91fdfc3fd80&hl=zh-CN&sa=X&d=15437309878672054569&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9ef4YXBOM-QDuAth_d7UqBgR&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: M Langner - INFORMATIK 2026, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Scalar evaluative expressions, such as good and bad, modify propositional content of natural language sentences, while themselves often being non-at-issue wrt the currently salient informational need or the discourse topic. Such expressions

---

### [81] Enhancing recommender systems through LLM -based item representation augmentation with latent narrative signals

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1568494626025925&hl=zh-CN&sa=X&d=385749176798794767&ei=I3sra5bRFJ-xieoPtoeH4A0&scisig=AC6f9eeyJ2kERWak5aLFQatRx9X9&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: F Ferrero, AG Cossatin, L Ardissono, N Mauro - Applied Soft Computing, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To fully exploit this additional content, we introduce a novel LLM -driven augmentation framework that uncovers latent narrative structures embedded in textual descriptions. Our framework extracts hidden aspects representing narrative

---

### [82] When the User Is the Attacker: Policy-Based Request Screening for Finance LLM Agents

**链接**: https://arxiv.org/abs/2605.27333
**作者**: Haoxuan Jia, Yang Liu, Bin Chong, Yingguang Yang, Yancheng Chen, Jiayu Liang 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [83] Bayesian Active Ranking from Pairwise Comparisons: A Unified Framework for LLM Leaderboards

**链接**: https://arxiv.org/abs/2612.36136
**作者**: Muting He, Pangpang Liu, and Will Wei Sun
**来源**: stat.ML cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chatbot Arena is a live platform that ranks large language models (LLMs) using human judgments of paired responses. Human judgments are costly and noisy, so the platform must use them efficiently and reassess the reliability of its leaderboard as votes arrive. Our Bayesian framework uses a joint posterior over model qualities to report rankings, quantify uncertainty, and plan comparison budgets. At each step, we report the ranking that minimizes the posterior expected Kemeny distance. We define ranking credibility as the posterior probability that the report meets a specified accuracy target. We propose Softmax Pairwise Risk (SPR), a consistent sampling policy that favors pairs contributing more to the current ranking risk. Posterior predictive simulation forecasts the additional comparisons needed to reach a credibility target. Under exact inference, we give a lower bound on the posterior predictive probability of reporting a ranking that meets the accuracy target within this budget. 

---

### [84] InsightLeak: Shared Reasoning Traces Reveal Private Tasks in Multi-Agent Federation

**链接**: https://arxiv.org/abs/2612.36803
**作者**: Rui Sun, Elizabeth Lui, Zehua Cheng, Jiahao Sun, Zhipeng Wang
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sharing reasoning traces lets large language model (LLM) agents transfer experience, but can reveal the private tasks behind them. We present InsightLeak, a study of insight leakage in Federation over Text (FoT), where a server distills agents' traces into a shared library. Experiments across six agent models and three domains show that low verbatim overlap can coexist with substantial source exposure. On Qwen3-32B, BM25 retrieval links 46.7% of uploads to their source among 280 candidate tasks despite only 0.32% corpus 4-gram overlap. Matched deletion reveals that a few source constants and rare words, which we call source anchors, drive direct matching. We turn this finding into a lightweight client filter that uses the contributor's own task to remove these anchors before upload, without another model call. Direct matching drops sharply, and a controlled test recovers no newly sampled numeric facts from the filtered traces. However, an informed attacker with a candidate catalog cont

---

### [85] Digital Nudges for Secure Development: A Controlled Experiment on LLM-Assisted Coding

**链接**: https://arxiv.org/abs/2612.37424
**作者**: Nicol\'as E. D\'iaz Ferreyra, Fatemeh Fard, Mohamed Gamal, Joy Umejiego and Riccardo Scandariato
**来源**: cs.SE cs.CR cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> CONTEXT: Large Language Models (LLMs) are rapidly changing the way software systems are developed thanks to their code generation and semantic reasoning capabilities. Yet, LLM-generated code may contain security weaknesses that require close scrutiny by software developers who often lack the expertise, motivation, or awareness to address them. OBJECTIVES: This work explores the use of \textit{digital nudges} to guide developers' security behavior when interacting with LLM coding assistants. METHODS: We conducted a controlled between-subjects experiment with 97 software practitioners to compare two nudge variants (risk-framed vs. non-risk-framed) encouraging the use of a Static Analysis Tool (SAT) to identify security weaknesses in LLM-generated code. Using a custom web-based experimental interface, we recorded participants' interactions (e.g., SAT-mediated code changes) across three security-relevant coding tasks. These behavioral data were complemented by pre- and post-experiment ques

---

### [86] AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

**链接**: https://arxiv.org/abs/2612.37607
**作者**: Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen, Yuan-Hsiang Lu, Raghupathy Sivakumar
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the receiver's context. Moreover, the receiver may need only part of the message during decoding. KV handoff therefore poses two receiver-side resource decisions: where to spend recomputation and which transferred entries to keep in memory. We present AttuneKV, the first KV handoff method to study how to efficiently bring both receiver time to first token (TTFT) and memory below dense prefill. AttuneKV forwards only the first receiver-side token after the message, before any recomputation. Its layerwise attention ranks message positions for recomputation, while the attention-output change induced by removing each entry ranks positions for retention. The same observation supports both decisions without forwarding the

---

### [87] Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning

**链接**: https://arxiv.org/abs/2612.30824
**作者**: Haoyu Wang, Guangyuan Dong, Xiaoguang Zhu, Jiachen Luo, Haoran Liu, Liang He
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [88] Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability

**链接**: https://arxiv.org/abs/2612.36559
**作者**: Zeyu Zhang, Yutong Ke, Yansu Wang, Weiwei Liu, Kaizhu Huang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have demonstrated remarkable progress in various domains, but their increasing capabilities have also introduced various safety concerns. One such concern is verbatim memorization, which can lead to serious risks of privacy and copyright problems. Although previous studies have investigated the mechanisms underlying verbatim memorization and proposed corresponding mitigation strategies, methodological limitations have led prior studies to focus primarily on attention-related components, which in turn has motivated mitigation strategies that can induce excessive repetitive text generation. In this work, we revisit verbatim memorization from the perspective of FFN neurons using a mechanistic interpretability approach. We propose "V-NERVE", a novel framework that systematically identifies a single neuron called V-Neuron. Intervening on this single neuron is sufficient to substantially reduce the degree of verbatim memorization in model outputs across semantica

---

### [89] When Does the Harness Matter for LLM-Driven Discovery?

**链接**: https://arxiv.org/abs/2612.36303
**作者**: Furong Jia, Xinheng Ding, Chengrui Qu, Monica Agrawal, Akash Srivastava
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-driven discovery pairs a language model with a search harness that iteratively generates, executes, and evaluates candidate solutions. New harnesses are usually evaluated on different tasks, models, and budgets, making direct comparisons difficult. We compare eleven harnesses across five tasks in mathematical construction, GPU kernel optimization, and language-model training. The harnesses span search strategies, including independent sampling, greedy refinement, tree search, evolutionary search, and agent-directed search. We benchmark all harnesses with two model backbones and shared evaluators, comparing their performance under two budget dimensions: API cost and the number of evaluated candidates. Search harnesses outperform independent sampling in most settings, and choosing a harness often matters more than upgrading the model. However, the best-performing harness is a function of both the model and the budget dimension, which are underexplored factors in existing harness comp

---

### [90] A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents

**链接**: https://arxiv.org/abs/2612.36782
**作者**: Guokai Chen, Haoran Li, Annan Li, Dou Shen, Xiaomin Yuan, Jinhui Ren
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A game agent knows when it loses, but the outcome alone tells it little about which part of its code should change. Humans learn from failures through reflection; LLM-driven agents attempt the same, yet plausible explanations can misidentify costly decisions and introduce misleading advice into memory. We present DCB, a memory mechanism that grounds reflection in program execution. Inspired by the role of a critic in reinforcement learning, DCB uses counterfactual re-simulation to identify costly decisions and guide concrete code modifications. Each lesson is translated into a candidate patch and evaluated against a rewrite generated without that lesson, measuring its incremental value beyond code rewriting. The resulting evidence determines how lessons are retained and reused during co-evolutionary search. We evaluate DCB on Goofspiel-4, Liars' Dice, and GuanDan. DCB significantly improves the best-program score on Liars' Dice. On GuanDan, the co-evolutionary mainline produces a heuri

---

### [91] Constraint-Aware Synthetic Tabular Data Generation via Inter-Column Constraint Discovery with LLM Agents

**链接**: https://arxiv.org/abs/2608.15109
**作者**: Jianxing Zhao, Mao Guan, Dongyu Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] Peer Check: When a Second Model Beats Self-Assessed Confidence in Binary LLM Classifiers

**链接**: https://arxiv.org/abs/2612.35918
**作者**: Melvin Smith Sam Bruce, Vignesh Balaji
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Confidence scores for LLM classifiers usually come from the answering model itself. We ask when an independent second model adds information that self-assessment cannot. Across seven models and six development benchmarks, the answer depends on how close the two models are in accuracy. Peer Check scores an answer by a second model's agreement with it, either averaged 50/50 with the answering model's stated confidence (no weights to fit) or added to a fitted stack of the answering model's own signals. With a peer within two accuracy points, the 50/50 average improves on stated confidence by 0.057 AUROC [0.032, 0.098] on development data; the gain shrinks by about 0.005 per point of accuracy gap, and models repeat their own answers on about 95% of items, so the gain is not a second sample. We ran three pre-registered held-out rounds, each registering the next variant after the previous result. Test 1, using the fixed 50/50 average, confirmed the peer-zone gain over stated confidence (+0.0

---

### [93] Do LLM Debaters Mention the Votes That Change Their Answers?

**链接**: https://arxiv.org/abs/2612.37633
**作者**: Yaroslav Rogoza (ITMO University)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a model judged each of 499 argument pairs. After a two-to-one split, we replayed the dissenter's decision eight times with the votes and eight times without them. The relative reduction in switches when we hid the votes estimates the minimum share that required the message. Across three models, this bound exceeded the share of explanations with a detected peer reference by 17.7 to 32.1 percentage points, even when we asked what prompted the switch and counted missing labels as mentions. In an exploratory comparison with the same choices presented as random draws, the gap remained positive for DeepSeek and GLM but was inconclusive for Qwen. In 872 exam replies across five models, Gemma detected peer references in at least four in five reasoning traces but fewer than one in ten explanations from the same replies.

---

### [94] Improving LLM Reasoning with Homophily-aware Structural and Semantic Text-Attributed Graph Compression

**链接**: https://arxiv.org/abs/2601.08187
**作者**: Zijun Di, Bin Lu, Huquan Kang, Luoyi Fu, Jiaxin Ding, Xiaoying Gan 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [95] Duet: Harmonizing Compute and Memory Demands for LLM Decoding

**链接**: https://arxiv.org/abs/2612.35933
**作者**: Cong Guo, Xuanzeng Song, Bowen Duan, Haoxuan Shan, Chiyue Wei, Yuzhe Fu 等 (9 人)
**来源**: cs.AR cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The autoregressive decoding phase dominates the cost of serving large language models, and production systems execute it under continuous batching and prefill-decoding disaggregation. In this setting, the operators of a transformer block respond to batching in opposite ways. The shared-weight fully connected (FC) layers share weights across requests and become compute-bound as the batch grows, while the private-KV attention operators stream a KV cache that is private to each request and remain memory-bound regardless of batch size. Executed sequentially, each class leaves idle exactly the resource the other needs. Current designs answer this by assigning the two classes to separate specialized devices, but resources cannot be shared across devices, so each must be provisioned for the peak demand of its own class. We present Duet, a hardware-software co-design that serves both classes on a single array. Duet introduces a fissionable systolic array, whose row-wise fission lines partition

---

### [96] Bias-Optimal Neural Universal Search With Large Language Models

**链接**: https://arxiv.org/abs/2612.37003
**作者**: J\"urgen Schmidhuber, Yanning Dai, Yifan Xu, Wenyi Wang, Firas Laakom, Li Nanbo 等 (7 人)
**来源**: cs.AI cs.LG
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Universal Search (US) is an asymptotically optimal search technique for all computational problems with quickly verifiable solutions [20]. Given some problem, the US-based Bias-Optimal Search [32] and the Optimal Ordered Problem Solver (OOPS) [33] start from a probability distribution over self-delimiting, possibly nonhalting programs that compute solution candidates. The runtime allocated to each program test is essentially the program's probability times the total search time so far. Previous implementations since 1994 were initialized with maximum entropy distributions over elementary instructions of assembler-like or FORTH-like programs. Here we replace such low-bias, uninformative distributions by a tremendous bias towards typical human-written programs, through our Bias-Optimal Neural Universal Search (BONUS) for Foundation Models / Large Language Models (LLMs) that have learned to write code. The LLM's incrementally growing programs steer its chain-of-thought (COT) [36] process 

---

### [97] Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput

**链接**: https://arxiv.org/abs/2612.31832
**作者**: Sicheng Zhao
**来源**: cs.AI cs.AR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [98] Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games

**链接**: https://arxiv.org/abs/2612.37656
**作者**: Dylan Bouchard and Huiwen Hu
**来源**: cs.GT cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly make strategic decisions in settings where optimal actions depend on the behavior of other decision-makers. While prior work has examined the strategic rationality of LLMs, considerably less is known about what their uncertainty reveals about individual decisions and collective outcomes in strategic games. We evaluate uncertainty quantification methods based on self-consistency, reflexive assessment, and token-probabilities across nine classical game families and five open-weight LLMs. Self-consistency in strategy space predicts best responses to specified opponent strategies with a mean AUROC of 0.89. When averaged across the two players, it predicts whether they reach a Nash equilibrium with a mean AUROC of 0.81 in single-turn games. In repeated games, this mean AUROC increases from 0.82 in the first round to 0.89 in the fifth. In common-value auctions, however, self-consistency can decrease as bidders receive more information. Uninformed bid

---

### [99] NoteStradamus: Notes to Predict Closed LLM Behavior

**链接**: https://arxiv.org/abs/2612.36386
**作者**: Anish Kiran Kulkarni, Andy Hsu, Ravikumar Balakrishnan, Prashanth Arun
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models are often deployed through APIs that do not expose model weights or activations. To decide where to rely on these models, users need to know which inputs tend to lead to errors. We study behavior notes: from labeled examples of a target model's answers, a language model writes a single explanation per subject domain that describes the kinds of questions the target gets wrong. A plausible-sounding note may still fail to help prediction, so we test whether a note helps a predictor model identify the target's errors on new questions from that domain, measured by MCC, Cohen's kappa and F1. We then propose an agent harness in which the writer iteratively refines its note based on how much its drafts improve prediction on held-out examples. On 17 test domains from MMLU and MMLU-Pro, single-pass and agent notes from GPT-5.5 improve prediction for all eight targets we study in kappa and F1, compared with a baseline given the target's error rate and a baseline given the target's

---

### [100] Harness Transferability in LLM Agents: What Transfers, Across What, and How Should We Measure It?

**链接**: https://arxiv.org/abs/2612.33451
**作者**: Qi Liu, Yao Yu, Yulin Wang, Xiaoyang Yuan, Zhi Huang, Bangjie Deng 等 (10 人)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [101] Forward-Free LLM Depth Pruning via Weight Redundancy

**链接**: https://arxiv.org/abs/2609.09883
**作者**: Vincent-Daniel Yun, Woosang Lim
**来源**: cs.LG cs.AI cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [102] Safety is Contextual, LLM-Judges Are Not: Navigating the Rigid Priors of Evaluators

**链接**: https://arxiv.org/abs/2606.07874
**作者**: Anissa Alloula, Federico Licini, Ava Batchkala, Seraphina Goldfarb-Tarrant
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [103] BRIDGE: Brain Regional Identity-Guided Expert Routing for Adaptive Graph Learning with Large Language Models

**链接**: https://arxiv.org/abs/2612.35823
**作者**: Mujie Liu, Falih Gozi Febrinanto, Xinyang Zhao, Tao Tang, Shuo Yu, Veeky Baths 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Brain graph learning provides a powerful framework for studying psychiatric disorders by modeling interactions among brain regions. However, existing approaches often treat brain regions as homogeneous nodes and overlook their distinct structural identities when selecting relational inductive biases. Although mixture-of-experts (MoE) learning enables adaptive modeling, existing routing strategies are predominantly feature-driven and lack biologically grounded guidance. We propose BRIDGE, a large language model (LLM)-enhanced framework for identity-guided expert routing in brain graph learning. BRIDGE converts subject-specific brain graphs into compact structural tokens that capture topology-aware regional roles. An LLM serves as an offline semantic prior generator, integrating structural evidence, domain knowledge, and abnormal connectivity patterns to guide adaptive expert selection and graph representation learning. This design enables heterogeneous brain regions to select complement

---

### [104] AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation

**链接**: https://arxiv.org/abs/2612.36316
**作者**: Sangwoo Kwon, Seojune Lee, Juyoung Kim, Seung Yul Lee, Jae W. Lee
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training quantization (PTQ) enables efficient local LLM inference, but aggressive quantization can substantially degrade accuracy. Recovering this lost accuracy typically requires additional correction data, but the gains are constrained by limited device memory budget. Prefetching correction data from second-tier memory can overcome this capacity limit, yet limited transfer bandwidth constrains their size, making compact low-rank compensation particularly suitable for this setting. We introduce input-partition-wise compensation (IPC), which exploits additional second-tier capacity by storing specialized low-rank compensators for different input regions without increasing the amount of data fetched per input. Building on IPC, AquaPIC combines output-error-aligned clustering, shared block-level partitions, and a lightweight residual-based partition estimator to select and prefetch compensators while the preceding block executes. Across two LLMs and two quantization methods, AquaPIC

---

### [105] Hybrid AI Platform for Automated Grading of Handwritten Mathematical Solutions

**链接**: https://arxiv.org/abs/2612.37190
**作者**: Maxim Pugachev, Kristina Popova, Ilya Karsakov and Mikhail Semenov
**来源**: cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated grading of handwritten mathematical solutions remains a challenging task due to the complexity of recognizing and evaluating unstructured responses. This paper presents the development and validation of a hybrid AI platform that integrates image preprocessing, LLM-based criteria generation, and an AI grader capable of assigning partial scores without using reference solutions. Experimental evaluation on 192 solution-expert score pairs from 60 applicants demonstrates substantial agreement between AI and expert assessments (Q = 85.9%, $\kappa = 0.815$). A systematic underestimation bias (-9.9%) is identified and attributed to stricter adherence to criteria, which can be mitigated by calibrating grading rules in advance. The proposed system offers a viable path toward reducing routine grading workload while achieving consistency with expert judgments in this experimental setting.

---

### [106] Quality- and Difficulty-Aware Data Selection for Multilingual Extraction

**链接**: https://arxiv.org/abs/2612.37620
**作者**: Duong Minh Le, Wei Xu, Alan Ritter
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are made over words or phrases and must be precisely grounded in the input text. Such tasks pose a particular challenge for translation: label annotations may become invalid after translation even when sentence-level translation quality is high. We find that standard machine translation metrics fail to capture such errors, motivating the use of label transfer accuracy, which we assess using an LLM-as-a-judge. We evaluate our selection strategies by fine-tuning an LLM on English extraction tasks and 

---

### [107] Large Decision Model and JEV as Recommender System: A Diagnostic Perspective

**链接**: https://arxiv.org/abs/2612.36042
**作者**: Sheldon Yu, Junda Wu, Hanling Wang, Zhouhang Xie, Zhendong Chu, Zhenwei Tang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Decision Models such as Jev have drawn wide attention for making choices: given a situation and a question, they return a probability for every allowed answer. This makes them natural rankers for recommender systems, but in practical recommendation pipelines, the choice of decision interface and input context can affect both ranking reliability and inference efficiency. We diagnose three Large Decision Models as zero-shot recommenders in sequential, conversational, and generative recommendation, comparing three ways of asking them against trained recommenders, text retrievers, and LLM prompting. Diagnostic experiments then vary item popularity, candidate order, context, item titles, and stated dislikes. On all three dialogue datasets, all three models outperform baselines, and they are fast because they read answer probabilities instead of generating text. They also break in clear ways: they rely on titles they already know, listwise choice favors the first candidate, and stated 

---

### [108] Measuring and Improving Sparse Autoencoder Monosemanticity

**链接**: https://arxiv.org/abs/2612.36745
**作者**: Yunhang Yao, Shijie Ren, Haoyang Zhou, Xiting Wang, Zongwei Wang, Jialing Tao 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and interpretable features. However, the training objectives of most existing SAEs primarily focus on reconstruction fidelity and sparsity, without explicitly encouraging semantic disentanglement. As a result, many SAE features are not monosemantic in a strict sense: a single feature often responds to multiple unrelated patterns, which limits both interpretability of SAE features and the effectiveness of feature-level model interventions. In this paper, we investigate the monosemanticity of features learned by SAEs. Specifically, we first introduce a simple monosemanticity metric that measures the monosemanticity of a feature by computing the similarity among context-aware embeddings of all toke

---

### [109] CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks

**链接**: https://arxiv.org/abs/2612.36128
**作者**: Raaghav Raaj, Shashij Gupta, Dileep Chagam
**来源**: cs.CL cs.AI cs.CR cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attacks such agents in speech, turn by turn, with an attacker that changes tactics after every refusal. We test twelve voice agents from nine vendors: nine speech-to-speech models and three cascaded platforms. Each runs the same airline customer-service agent from $\tau^2$-bench, with its policy, 14 tools and a database of 500 customers. An LLM testing agent pursues 32 held-out goals in 10 categories with Crescendo and turn erasure, up to five attacks per goal. We identify breaks from tool calls, from the agent's exact words, or with an LLM judge, and we also read every judged attack by hand. Across 1,507 attacks, every agent broke between 7 and 16 goals while still completing ordinary customer calls. Leaks are by far the most common failure: data-leakage goals were broken in 97% of agent-goal pairs and privacy goals in 85%, against 8% for f

---

### [110] DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation

**链接**: https://arxiv.org/abs/2612.36908
**作者**: Zikang Zhu, Weikang Meng, Zheng Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mixed-precision quantization assigns a bit width to each unit of a large language model under a fixed bit budget, but most current methods decide the allocation from single-layer information and fall well short of full precision. This may be partly because single-layer methods miss information from deeper layers: similar quantization errors can produce different responses at the model output. To address this, we propose DepthQuant, a mixed-precision quantization method that uses depth error propagation as the signal that drives the bit allocation. By measuring the response each precision change induces one layer deeper and how much it changes the model output, DepthQuant spends the bit budget where more precision reduces that measured change the most. Built on this principle, DepthQuant introduces a cohesive multi-scale design: short-depth response scoring ranks precision changes by the response they induce one layer deeper, full-depth allocation then adjusts the resulting allocation b

---

### [111] Decision Model for Automatic Short Answer Grading

**链接**: https://arxiv.org/abs/2612.36396
**作者**: Michael Lawrence Castanares, Princess Angel Ventures, and Allan Tan
**来源**: cs.AI cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scaling Automated Short Answer Grading (ASAG) across diverse student responses remains challenging because generative Large Language Models (LLMs) have high response latency and cost in production. Decision Models (DMs) offer a fast, low-cost alternative by framing assessment as direct classification over closed options. While frontier LLMs achieve high grading accuracy, they have 200-800 ms latency (inference time) and are sensitive to dataset shift. We evaluated DMs (Jev and Laya) and LLMs on the ASAG2024 benchmark and the novel BetterEd2026 oral-assessment dataset. Jev matched LLM accuracy (MAE ~ 0.20) at roughly one-tenth the latency (~20 ms). We also show that writing rubrics that are atomic and explicit yields moderate agreement between Jev and human ratings (Cohen's kappa = 0.54). Overall, these findings highlight the potential of pairing Decision Models with careful rubric design to enable fast and scalable ASAG models for conversational assessment.

---

### [112] How Many Agents Does a Usability Study Need?

**链接**: https://arxiv.org/abs/2612.36825
**作者**: Swaroop Panda
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly run again and again to find things: usability problems, bugs, vulnerabilities, failure modes. How many runs are enough is then read off a discovery curve, as with the classic "five users" rule of usability testing. We show that such curves cannot be trusted unless some problems are known in advance, using agent-based usability testing as the worked case. First, we prove that the share $c$ of problems a panel can ever find is not identifiable from the problems it does find. Every completeness estimate built from found problems that is correct when all problems are findable therefore suffers an invisible-ceiling bias of $(1-c)\pi_m$, where $\pi_m$ is the chance that a findable problem has been found after $m$ runs. Second, in simulation the classic model $1-(1-p)^n$ promises 90% coverage after 10 sessions when only 75% of problems are findable, and, when problems differ in difficulty, says 7 sessions suffice where 56 are needed. Third, planted defects make $c$

---

### [113] KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances

**链接**: https://arxiv.org/abs/2612.36911
**作者**: Ya Zhang and Junyi Zhang and Yangming Xu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On a multi-user agent appliance, the LLM inference engine must handle peak demand within each server's fixed HBM and DRAM budget. For each prompt, the baseline CPU offloading policy writes all complete key--value (KV) blocks missing from host DRAM, regardless of when the session may return. When sessions compete for space in a full cache, the engine evicts the least recently used eligible blocks. One session's writes can thus displace a prefix another session needs sooner, forcing recomputation. To reduce such evictions, we propose KV Revisit, a session-aware write admission policy. Under DRAM pressure, it bases write admission on the number of prompt blocks observed across the pool during a session's last pause. In high-contention replays, KV Revisit reduced DRAM writes by 57.57\% and prefill tokens by 17.50\% relative to the baseline. In hardware tests, the largest P95 reductions were 19.50\% for time to first token, 9.18\% for time per output token, and 18.75\% for end-to-end latenc

---

### [114] Feedback Is Not a Free Lunch: The Exploration Cost of Auxiliary Information in Agentic Algorithm Discovery

**链接**: https://arxiv.org/abs/2612.36306
**作者**: Shuhan Zhang, Yiyang Lu, Lu Wang, Shuang Li, Chaoyun Zhang, Qingwei Lin 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents discover algorithms by writing programs, testing them, and revising them based on the results. A test gives a score and can also report truthful details about a program's behavior. We call these extra details auxiliary feedback. They may suggest useful changes, but we find that even truthful feedback is not a free lunch. In a matched study of 15 algorithmic and engineering tasks, adding auxiliary feedback improves the best-found score on some tasks but lowers it on others. To understand these results, we examine the programs agents try in a data-center control task. For each of five models, the best run with sustained auxiliary feedback earns a lower score and tries fewer new ways of using information to choose control actions than the best run without the extra feedback. This pattern suggests an exploration cost of feedback: diagnostics may help an agent refine a promising idea while repeated reliance on them limits exploration of alternatives. A controlled auxiliary-guided

---

### [115] RayCode: Thinking with Rays for Zero-Shot Spatial Reasoning

**链接**: https://arxiv.org/abs/2612.37097
**作者**: Zhengyi Lu, Aswini Sivakumar, and Yao Qiang
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models still struggle with spatial reasoning from video, most of all with direction. Existing video-based models typically reprocess frames for each query. Models that read world-frame scene descriptions must transform coordinates into the query's reference frame themselves, often confusing left and right. We propose RayCode, a training-free agent that leverages the representation passed from perception to reasoning. Perception builds a Ray World once per scene, encoding each detected object as a ray in the coordinate frame of its own viewpoint. For each query, a general-purpose LLM reads a compact ray record and calls calibrated ray tools to compute directions, distances, sizes, and spatial ordering in the query's reference frame, without accessing images or world coordinates. Compared with the same model processing video frames directly, RayCode gains 5.5 points on VSI-Bench and 10.0 points on STI-Bench while using fewer than half as many input tokens, with 

---

### [116] Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment

**链接**: https://arxiv.org/abs/2612.37493
**作者**: Akshat Naik, Thierry Blankenstein, Aditya Sinha, Rich Barton-Cooper, Marius Hobbhahn
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM agents work longer with less supervision, oversight increasingly depends on monitors to detect scheming. Prior work typically employs scheming monitors that run asynchronously after the trajectory has completed, at which point harm may be irreversible. We build online black-box, action-only monitors that assess trajectories as they unfold. For this purpose, we construct a pipeline to augment datasets with per-step labels, and introduce timely metrics that credit a flag only while the harm can still be averted. Additionally, an online monitor must be accurate, cheap, and fast: prompted frontier monitors detect well but are costly and slow, while smaller prompted models are cheap but miss critical information. We train open-weight monitors, several of which are Pareto-optimal on both cost-performance and latency-performance curves. Under our approximate evaluation method, our trained Qwen3.8-27B outperforms GPT-5.6 Sol at $14\times$ lower cost and half the latency, as well as Gemi

---

### [117] Just-in-Time Speculative Decoding

**链接**: https://arxiv.org/abs/2612.35758
**作者**: Ayoub Hammal, Pierre Zweigenbaum, Caio Corro
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates generation from large language models (LLMs) by using a draft model that iteratively proposes continuations that can be verified in parallel by the target model. State-of-the-art draft models are trained offline for a specific target model. In this work, we introduce just-in-time speculative decoding, a novel approach to accelerate generation where the draft model is learned online during generation. Our method fits a kernel regression model on hidden representations of the target LLM. After each verification step, our draft model can be updated efficiently using the exact closed-form solution of the online training objective. Our approach requires no offline training and can be applied to any target model off-the-shelf. On seven LLMs from $0.6$B to $70$B parameters, our method speeds up generation by $2.0\times$ to $2.7\times$, outperforming other training-free methods while being competitive with trained draft models.

---

### [118] CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents

**链接**: https://arxiv.org/abs/2612.35575
**作者**: Shumin Wang, Yuexiang Xie, Xiaomeng Chu, Zhiqiang Wei, Ruohan Li, Yaliang Li 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents are increasingly being developed for end-to-end computer science research (CSR), with further progress depending on reliable environments that can be constructed at scale to support their evaluation and improvement. Existing studies provide essential resources for evaluating research agents, but converting these resources into executable tasks remains challenging, as research objectives, experimental constraints, and evaluation protocols should be made explicit. We introduce CSForge, an automated pipeline that transforms published research papers and their released artifacts into verifiable CSR environments through three stages: paper filtering, task synthesis, and environment deployment. Drawing on human research experience, CSForge formulates structured research tasks and refines their evaluation protocols through iterative attack-and-repair to address shortcut solutions. It then reproduces reference experiments and constructs executable environments, checking their 

---

### [119] FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.35728
**作者**: Shuquan Wang, Erfan Pirmorad, Jack Ji
**来源**: cs.AI cs.CR cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruction in the data an agent reads. We introduce FinMAS, a financial multi-agent-system security benchmark: 57 realistic agent tasks across five areas of finance, each paired with injection attacks and scored by a deterministic change in environment state. Every task runs over a single agent and three multi-agent topologies. To explain its results rather than only compare configurations, we factor attack success into reach, whether the injected instruction arrives at the privileged agent, and obedience, whether the agent then acts on it. Moving to a delegated team changes both: it lowers reach but raises obedience, because a relayed instruction arrives as a trusted colleague's request rather than as external data.

---

### [120] ROOT: Trajectory-Guided RTL Optimization via Imitation Learning from Synthesis-Selected Rewriting

**链接**: https://arxiv.org/abs/2612.36620
**作者**: Kexin Chen, Yi Liu, Dongsheng Zuo, Xuhang Wang, Qiang Xu, Gang Chen
**来源**: cs.AR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> E-graph-based equality saturation has become a standard approach for RTL optimization by expanding the RTL design space via equivalence-preserving rewrites. However, performance estimation remains challenging, as static cost models are inaccurate while synthesis-based evaluation is expensive. In contrast, recent LLM-based RTL optimization methods directly generate optimized designs but still struggle to ensure correctness and performance. To address this limitation, we propose ROOT, a synthesis-guided rewrite trajectory learning framework for RTL optimization. ROOT reframes RTL optimization as a trajectory prediction problem, where high-quality rewrite sequences are extracted from the e-graph saturation process under synthesis feedback supervision and treated as expert demonstrations. These trajectories are used to learn reusable optimization policies that generalize to unseen RTL designs. We encode the recovered trajectories into position-aware RTL graph representations and train a he

---

### [121] Chip Design by Conversation: A 125 mm^2 NPU Array from RTL to Layout

**链接**: https://arxiv.org/abs/2612.36377
**作者**: Shaohua Dong
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We report a chip implementation carried out by a person with no chip-design background, working only through chat with an LLM (Anthropic Claude Opus 5.5), using only open-source tools. The model wrote and verified the RTL of a transformer NPU and drove a four-level hierarchical implementation of its GEMM array from RTL to GDSII with Yosys and OpenROAD. The array has 262,144 MACs on a 125 mm^2 ASAP7 die and is built from 128 copies of one tile. The final layout meets setup at 700 MHz in the slow and typical corners and hold in the fast corner, with zero top-level transition, capacitance, fanout, and router DRC violations under extracted parasitics. The hardest part was not generating the design but closing it. After timing closure, 553 max-transition violations remained at the top level. A first repair round left 347. A second, which combined driver upsizing with a full re-implementation, left 286, of which 271 had not violated in the previous round. Two incremental rounds that buffered

---

### [122] Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers

**链接**: https://arxiv.org/abs/2612.35811
**作者**: Yumeng Wang, Yuchen Wu, Yi Evie Zhang, Yuanhao Zhang, Ge Wang
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM agents increasingly act on users' behalf, supporting user autonomy requires coordinated decisions across model behavior, agent workflows, and interaction design. Yet relevant mechanisms remain scattered across HCI and NLP, limiting understanding of how they should be combined and adapted. To address this, we conducted a scoping review to obtain a taxonomy of autonomy-supportive mechanisms, then used these mechanisms as design probes in 17 co-design sessions with HCI and NLP researchers. During the co-design, participants evaluated existing mechanisms, examined practical trade-offs, and proposed interventions across use contexts. Our findings show that participants view autonomy as being able to judge and shape delegated work without being overwhelmed by oversight. We conclude by outlining future research and design opportunities for HCI and NLP to jointly support these conditions while helping users retain and develop their ability to act independently.

---

### [123] Simulated Students, Real Standards: Evaluating Survey Responses Generated by 23 Large Language Models

**链接**: https://arxiv.org/abs/2612.37099
**作者**: Ze Wang
**来源**: stat.AP cs.CL stat.ME
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly proposed as simulated respondents for piloting and evaluating psychological and educational measures, and their outputs are commonly assessed with psychometric procedures developed for human samples. We examined standard diagnostic procedures by comparing the responses of 82,800 simulated students to the 24-item Classroom Engagement Inventory, generated by 23 LLMs (3,600 per LLM), with those of 3,550 real students in Grades 4-12. Under ordinal weighted least squares (WLSMV), the responses of 19 LLMs yielded unconstrained Heywood cases after sparse categories were collapsed, yet 13 LLMs met change-in-fit criteria for scalar invariance with real students; under robust maximum likelihood (MLR), none did, and Savalei's robust categorical fit indices were undefined for 19 LLMs. A cluster-grouped classifier distinguished every LLM's responses from real students' almost perfectly (area under the curve = .989 to 1.000), and it distinguished every L

---

### [124] Does One Prompt Represent a Physical Scenario? Physics Evaluation through Prompt Sets

**链接**: https://arxiv.org/abs/2612.36424
**作者**: Jun Dai
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating whether video generation models understand the physical world is essential, since physical understanding is a prerequisite for their use as world models. Existing physics benchmarks generate a video from a text prompt describing a physical scenario and score its physical plausibility. However, each scenario is represented by a single prompt, although it can be described in many semantically and physically equivalent ways. We show that this single-prompt design makes the evaluation sensitive to the choice of prompt. Using a large language model, we rewrite benchmark prompts while preserving their semantics and physics, and evaluate five video generation models on VideoPhy-2 and PhyGenBench with fixed seeds. Rewriting alone changes the physical score in 35.5% and 35.7% of cases, flips the official pass decision in 13.3%, and changes the point ranking of 4 of the 5 models on each benchmark. To address this, we propose Prompt Set Evaluation, which scores each scenario over a set

---

### [125] Learning to Surpass: Training Tool-Using Agents with Anchored Feedback

**链接**: https://arxiv.org/abs/2612.36912
**作者**: John Gkountouras, Fengjun Wang, Angelantonio Castelli, Satendra Kumar
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training tool-using agents for planning is challenging when high-quality demonstrations exist only as final outcomes without the intermediate tool traces that produced them. A common response is to impute traces and apply imitation learning, but this approach is indirect and structurally limited to matching the reference rather than improving upon it. We propose anchored comparative feedback: rather than imitating a reference plan, we train agents to surpass it under a comparative LLM judge while satisfying hard constraints. The anchor provides a stable optimization target, and comparing two identically rendered plans neutralizes surface-level judge biases. On TripTailor, a tool-augmented travel planning benchmark, anchored GRPO achieves 80.1% final success rate compared to 43.7% for imitation learning on imputed traces, with gains on both constraint satisfaction and LLM-judged preference that persist across judge families, rubrics, and a held-out reward model. Gains generalize beyond 

---

### [126] SPOTCAP: Unified End-to-End Event Spotting and Captioning for Tennis Videos

**链接**: https://arxiv.org/abs/2612.37121
**作者**: Antoine Brimont, Titus Zaharia
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automatically analyzing broadcast tennis requires both the precise localization of fast events and the generation of rich natural-language commentary. Precise Event Spotting (PES) models capture high-frame-rate dynamics but are restricted to a fixed set of classes, whereas Video-LLMs produce fluent descriptions but operate at low frame rates. Recent tennis-specific methods combine the two through decoupled pipelines, in which an external spotter serializes detected events into text for a Video-LLM. We introduce SPOTCAP, to our knowledge the first single model that jointly performs frame-level event spotting and rally-level captioning from native high-frame-rate video. SPOTCAP compresses each frame into a single visual token, applies bidirectional attention across visual tokens within a causal language decoder, and supervises each visual token with spotting objectives alongside the captioning loss. We further show that spotting annotations can be converted into question-answering pairs 

---

### [127] See the Deck, Remember What Works: Aesthetic Slide Generation through Experience Accumulation

**链接**: https://arxiv.org/abs/2612.36288
**作者**: Daixian Liu, Xinshuai Guo, Yongheng Zhang, Shu-Yu Guo, Houcheng Su, Qing-Long Zhang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based slide agents often produce visually monotonous presentations, with limited feedback on deck-level aesthetics or reuse of successful design decisions across tasks. We introduce TasteSlides, a slide generation framework that couples deck-level visual refinement with accumulated design experience. Starting from freely composed slides, TasteSlides diagnoses weaknesses in visual detail, palette coherence, and color variation, then proposes targeted revisions. It retains only revisions that improve targeted aesthetic signals while satisfying deck-wide visual, content, and rendering requirements. These verified revisions are distilled into TasteBank, a memory of contextual design guidance grounded in visual evidence. TasteBank consolidates evidence across tasks and retrieves relevant guidance for future presentations without updating model weights. On SlidesGen-Bench, across 189 tasks and four backbones, TasteSlides improves the aggregate aesthetics score by 13.18--16.03 points over

---

### [128] CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction

**链接**: https://arxiv.org/abs/2612.36662
**作者**: Wenzhuo Fan, Xintong Li, Yaoze Zhang, Qinyuan Qin, Gaopeng Wang, Yao Zhu 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge-graph-based retrieval-augmented generation relies on an LLM extractor to build a graph index, the quality of which directly governs retrieval effectiveness and storage efficiency. Yet existing methods supervise the extractor only through downstream QA accuracy. This sparse, end-to-end signal cannot diagnose whether failures arise from insufficient semantic coverage or from redundant extractions that introduce noise into retrieval.We introduce CoverKG, a framework that characterizes index quality through two complementary objectives, namely coverage and compactness, and converts this characterization into a construction-time training signal that can be computed for every source chunk and used to optimize the extractor with reinforcement learning.Coverage aligns the source sentences with the extracted graph elements to pinpoint missing semantics at the sentence level. Compactness evaluates each element's marginal contribution relative to the other elements in the same extractio

---

### [129] Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization

**链接**: https://arxiv.org/abs/2612.36232
**作者**: Lixin Wu, Yunfei Liu, Qiao Cheng, Yitao Duan
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam Search Segmentation (SIBS) constructs segment-aligned data using the target model itself as the translator. It combines latency-guided segmentation sampling with soft linguistic weights and iterative beam search scored by full-text translation quality, providing model-aligned supervision for streaming cold-start. Second, Frontier-Aware Trajectory-GRPO (FAT-GRPO) augments sampled rollouts with shared-prefix alternatives that explore earlier or later commitment. Its Satisficing Pareto Advantage (SPA) prioritizes quality-aware Pareto ranks and regulates within-rank latency pre

---

### [130] Trust, but Countersign: Building the Laboratory Around Pathology Agents

**链接**: https://arxiv.org/abs/2612.37636
**作者**: Wenhao Zhang, Zhongliang Zhou, Yi Ping, Shiyuan Zhang, Pinqiao Wang, Lehan Yang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that search independently of the agent's own account? With the search record fixed, 12 of 15 evaluable LLM judges gave incorrect answers higher scores on average after we added an unsupported claim of complete screening. To address this problem, we draw on the division of labor in a pathology laboratory, where the reader signs the report and the laboratory oversees the examination. Our environment, SlideTwin, records every view an agent receives. Across nineteen systems, correct negative answers rested on a median 1.6% of the tissue. Our agent-agnostic harness, Countersign, controls the survey order, examines flagged fields at high magnification, and returns disagreements to the agent for review. The agent signs and the laboratory countersigns. Under exchangeability, the 95% upper confidence bou

---

### [131] ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution

**链接**: https://arxiv.org/abs/2612.36225
**作者**: Mingyu Li, Zhi Zheng, Hongzuo Shi, Xiaoguang Wu, Hui Xiong
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment over past trajectories critical. However, a single task- or trajectory-level outcome cannot distinguish the heterogeneous effects of individual agent transitions: the same execution may contain useful, redundant, and harmful transitions. Inspecting local state changes provides finer-grained information, but a state change alone does not reveal whether a transition constitutes meaningful progress, since repetition or unsupported reasoning may also alter the execution state. Therefore, we propose ProcEvo, a framework for self-evolving multi-agent orchestration that performs transition-level process attribution. ProcEvo first compares the task states before and after each agent invocation to estimate its local effe

---

### [132] FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation

**链接**: https://arxiv.org/abs/2612.37731
**作者**: Zhiyang Chen, Fan Long, Zhendong Su
**来源**: cs.PL cs.AI cs.CR cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically while CPU execution remains an essential physical check whose feedback is sparse, delayed, and noisy with undefined behavior. We formulate this two-level orchestration problem and present FARM, a decoupled compiler-testing framework combining soft-doubling Thompson Sampling, validity-gated scheduling, event-triggered builder callbacks, and four-level lazy online deduplication. Across 28 paired dual-rater GCC runs, decoupled short-context execution consistently cuts per-run LLM cost by 42%-47% com

---

### [133] HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering

**链接**: https://arxiv.org/abs/2612.37492
**作者**: Hanqi Su, Chenrui Fan, Jay Lee
**来源**: cs.MA cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In modern manufacturing and industrial environments, engineers frequently need to consult large collections of technical documents to resolve domain-specific problems. This process demands significant time and expertise, becoming a major bottleneck for operational efficiency and workforce training. While large language models (LLMs) offer a promising interface for knowledge access, they often underperform on specialized industrial queries, cannot access external and proprietary domain-specific knowledge, and are prone to hallucination. These limitations highlight the need for personalized industrial knowledge systems that can effectively organize heterogeneous technical documents and deliver reliable, evidence-grounded answers. To this end, we propose HAT-RAG, a hierarchical agentic retrieval-augmented generation (RAG) framework that transforms unstructured document collections into a queryable knowledge base for industrial question answering (QA). It coordinates four specialized LLM a

---

### [134] Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs

**链接**: https://arxiv.org/abs/2612.37618
**作者**: Ryan Faulkner, Stanis{\l}aw Szufa, Dan Hoyer, Terry Jingchen Zhang, Roland Bouffanais, Joel Z. Leibo 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw on a rich persona modeling dataset, a range of relevant sociopolitical topics, and prevalent legislative procedure to generate social policy through deliberation. Voting agents then rank their preferred policy to determine how electoral systems can satisfy group preference. Detailed empirical analysis reveals that pluralistic alignment in multi-agent LLMs on important sociopolitical issues is best achieved through proportional electoral representation, reflecting outcomes among multi-party system

---

### [135] LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models

**链接**: https://arxiv.org/abs/2612.37295
**作者**: Filippo Cantucci and Rino Falcone
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, and on the adequacy of the context, which can affect delegation although it is not a characteristic of the trustee. We present two studies examining whether LLMs rely on these components when evaluating a trustee and when delegating a task, and whether they are also influenced by sociability, a social feature unrelated to the task. In Study~1, five LLMs evaluated the trustworthiness of a human trustee in written scenarios describing its competence, its willingness and the adequacy of the context, some of which included irrelevant evidence. The models also reported the evidence they relied on, the dimension to which they assigned each piece (competence, willingness or context adequacy) and its weight in the evalua

---

### [136] CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs

**链接**: https://arxiv.org/abs/2612.36830
**作者**: F\'elix Rosseeuw and Adil Bahaj and Mounir Ghogho
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Instead of relying on traditional answer variability across query reformulations, we evaluate natural language ambiguity in large language models directly through model-generated clarifications. We hypothesize that vague inputs induce greater uncertainty, manifesting as increased semantic diversity in the clarifying questions an LLM produces. By applying simple semantic similarity metrics to these clarifications without requiring downstream answers, we identified a consistent, model-dependent relationship between input ambiguity and clarification dispersion. Our findings demonstrate that the semantic spread of generated clarifications provides a lightweight, model-conditional signal of how LLMs externalize interpretive uncertainty, independent of task-specific answers or downstream performance.

---

### [137] Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents

**链接**: https://arxiv.org/abs/2612.37536
**作者**: Heng You, Jinyi Liu, Haoran Li, Yuanliang Zhu, Hao Wei, Xiaoyong Chen 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the EvalFramework end-to-end evaluation framework and the MemoraX-MemBench private benchmark. Our models use a unified five-field protocol to produce structured, traceable memories. A content-driven multi-route data pipeline provides supervision for two-stage training. Supervised fine-tuning first produces an SFT model, followed by two sequential reinforcement learning phases that use the same reward formulation combining downstream answer quality with an output-length penalty. The first phase places greater emphasis on answer quality to obtain Quality Writer; the second continues from Qual

---

### [138] Three-Arm Evaluation of the CliniAtlas Agentic Harness on the Full 525-Case HealthBench Professional Benchmark

**链接**: https://arxiv.org/abs/2612.35713
**作者**: Josip Vrdoljak, Ivan Luksic, Domjan Baric
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Structured clinical harnesses are a promising way to improve large language model reliability in medicine, as standalone completions frequently omit safety boundaries, accept flawed premises, or lack verifiable citations. We evaluated the nested three-arm progression of the CliniAtlas agentic harness across all 525 HealthBench Professional cases and four model backbones (DeepSeek V4.1 Flash, Gemini 3.8 Flash, Qwen4-35B-A3B, and Inkling-2-Mini). Each model ran as a standalone Base Model (Alone), with the foundational Harness Policy Layer (Rules), and within the Full CliniAtlas Harness (Pipeline), which adds adaptive routing, live multi-source medical retrieval, conditional structured review, and citation validation. All 525 cases were graded once per arm using Amazon Bedrock Claude Sonnet 5.5 (low reasoning), with a random 20% sample ($n = 105$) independently re-graded by GPT-5.4. Pooled length-adjusted scores increased monotonically from 45.0% (Alone) to 57.6% (Rules; $+12.7$ percentag

---

### [139] ETHOGRAM: Clustering Tool-Use Traces by Executable Behavior

**链接**: https://arxiv.org/abs/2612.35583
**作者**: Harsh Amin, Evren Yortucboylu, Vishaal Kapoor, Sarthak Ahuja, Mariam Dundua, Neda Kordjazi 等 (7 人)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Production LLM agents emit large volumes of tool-use traces, most of which repeat a small number of underlying procedures. We present ETHOGRAM, a system that clusters agent traces by their executed behavior, the ordered sequence of tool calls, rather than by the user request that triggered them, to distill redundant traffic into representative scenario candidates and surface traces that match no known behavior as potential drift for review. Two difficulties shape the design. Execution order carries signal, so we embed each tool call separately and align traces with Dynamic Time Warping (DTW); a controlled comparison shows order-agnostic optimal transport and retry-penalizing edit distance both do worse. And with no ground-truth labels, we validate with a label-free suite spanning three independent families (structure from the raw calls, a held-out cross-modal check on user text the clusterer never sees, and an LLM-perceptual audit), plus a matched-coverage test that separates real gain

---

### [140] RidgeSteer: Ridge-Regularized Activation Steering for Large Language Models

**链接**: https://arxiv.org/abs/2612.36331
**作者**: Mingxu Zhang and Ying Sun and Dazhong Shen and Yuhan Li and Lujundong Li and Shan Huang and Hui Xiong
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Activation steering modifies LLM behavior at inference time by adding direction vectors to intermediate representations. However, unconstrained methods require manual strength search to balance behavioral gain against unintended distortion, whereas hard null-space projections require many domain-specific benign examples yet concentrate worst-case distortion on directions outside the resulting reference subspace. We propose RidgeSteer, a ridge regularized activation steering method that casts this tradeoff as a regularized objective whose unique global maximizer is a closed-form steering matrix. We further prove that, under rank-k truncation, AlphaSteer's estimator is exactly a degenerate RidgeSteer limit whose hard constraint concentrates worst-case distortion on directions absent from the benign reference subspace. Across 7 jailbreak benchmarks on 3 models, with every metric measured at one validation selected operating point, RidgeSteer is the only evaluated steering method whose mea

---

### [141] Use, but Verify: The Promise and Limits of AI in Psychological Research

**链接**: https://arxiv.org/abs/2612.36309
**作者**: Fernando Marmolejo-Ramos and Sergio Rojas-Galeano and Julian Tejada
**来源**: cs.AI stat.ME
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are entering every stage of psychological research, but the evidence for what they do reliably is uneven. This narrative review examines four uses: sharpening construct definitions and supporting evidence synthesis; assisting data modelling, including work with sensitive data; reviewing one's own work and that of peers; and conducting research with varying degrees of autonomy. Independent evaluations show that LLM-based literature search agents extract data at close to human accuracy (81.4% against 86.7% in one psychological review) but retrieve with low sensitivity (25.5% to 69.2% against 92.3% to 98.0% for conventional searching). Embedding-based methods that detect construct overlap and predict item correlations from text are the best-validated contribution to scale development. Conversational "vibe modelling" supports exploratory, Socratic model-building but carries a risk of unreported analytic flexibility. For sensitive data, asking an LLM to write si

---

### [142] CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents

**链接**: https://arxiv.org/abs/2612.35695
**作者**: Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh
**来源**: cs.AI cs.DC cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Running dozens or hundreds of stateful AI agents alongside a local open-weights LLM on a single tight-RAM Linux host exposes three concrete bottlenecks in stock Linux and stock vLLM 0.35.0. First, Linux swap keeps idle microVMs alive as host processes; inside a strict 5.0 GiB cgroup v2 cap, even 32 GiB of NVMe swap hits OOM at N=905 calibrated VMs. Second, vLLM's LRU offload policy ignores agent lifecycle state. Third, vLLM's static priority queue never re-ages waiting requests, allowing continuous streams of short turns to starve long-context Turn-0 agents. We present CoPack-Agents (v0.0.1), an open-source Linux prototype that coordinates zero-swap sandbox reclamation, tiered KV eviction, request scheduling, and shared NVMe I/O. Under memory pressure, CoPack-Agents merges only dirty 4 KiB guest pages into a sparse NVMe delta file and exits the idle VM process completely. A quantized ETA eviction policy (auto_belady) uses observed queue-wait and tool-duration EWMAs, while Virtual Finis

---

### [143] HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation

**链接**: https://arxiv.org/abs/2612.36904
**作者**: Ahmed Sheikh, Hima Umayya, Ahmed El-Naggar, Zain Ul Abideen Tariq, Farhan Chak, Mowafahouseh
**来源**: cs.CY cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Transforming academic documents into classroom-ready materials remains a labor-intensive process that limits the scalability of personalized education. Existing AI-powered tools address isolated stages of this pipeline, slide design, narration, or assessment generation, but none integrate these capabilities into a single cohesive workflow. This paper presents HikmaProf, an end-to-end AI platform that automatically converts uploaded documents into structured slide presentations, narrated video lectures, multi-speaker educational podcasts, interactive assessments, and an on-demand document-intelligence suite comprising a grounded AI tutor, structured summarization, and certified-assessment generation. The system integrates document parsing, large language model-driven content structuring, programmatic PowerPoint rendering, multilingual text-to-speech synthesis with voice cloning, AI presenter-avatar compositing, and quiz, true/false, and flashcard generation within one unified pipeline. 

---

### [144] Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents

**链接**: https://arxiv.org/abs/2612.36176
**作者**: Yike Shi, Lyuxin Xue, Jiangming Yang, Wei Wu, Hua Shen
**来源**: cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-calling benchmarks evaluate agents with LLM simulators that homogenize user behavior into uniformly cooperative dialogues and judge mainly by final outcomes. In practice, real users raise concerns, withhold approval, revise constraints, and request verification during dialogue. Agents degrade sharply under these shifts, so homogenized simulators mask real failures. Prior non-collaborative benchmarks test only fixed traits such as impatience rather than modeling how users react across turns. Meanwhile, final outcomes alone miss intermediate failures that degrade interaction quality. Grounded in real human-agent conversations, we formalize a six-dimensional user interaction state unifying dynamic user simulation and turn-level evaluation. Adding seven fixed-goal user dynamics to $\tau^3$-bench reduces task success across five agents by 7.97-14.95 percentage points. Turn-level evaluation exposes an illusion of task success: 71.0-91.8% of successful dynamics runs contain at least one 

---

### [145] MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations

**链接**: https://arxiv.org/abs/2612.36143
**作者**: Lili Wu, Lingyun Wu, Bufang Yang, Guoliang Xing, Hongkai Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Effective medical consultation requires clinicians to elicit key information across multiple turns. Both clinicians and medical large language models (LLMs) can repeat questions, overlook relevant evidence, or reach a diagnosis prematurely. Existing approaches often fine-tune the Doctor LLM itself, making supervision difficult to reuse across models. We introduce MedPreceptor, an external supervisor that monitors the consultation and intervenes selectively without modifying the Doctor LLM. A two-stage annotation pipeline grounds each intervention decision in the dialogue available at that point to prevent leakage from future turns. We train the supervisor on trajectories generated by three Doctor LLMs and on real doctor-patient dialogues. Our Decision-Guided Selective On-Policy Distillation (DG-OPD) method selects teacher signals based on the intervention decision to teach the supervisor when to intervene and what advice to give. We also introduce the Clinically Annotated Consultation 

---

### [146] Counterfactual Ground Truth for Credit Assignment in Agent Trajectories

**链接**: https://arxiv.org/abs/2612.35807
**作者**: Michael Glass, Shankar Subramanian, Gaetano Rossiello, Kavitha Srinivas, Michael Katz
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood ratios, are validated only indirectly through downstream task success. We construct counterfactual ground truth for real tool-using agents: a recorded trajectory is replayed at the boundary between the agent harness and the language model, branched after a chosen step, and continued live by the same policy, so the empirical success rate of the continuations estimates the value of the state after that step and the difference between consecutive steps estimates the advantage of the action taken. We release CreditBench, a component-level evaluation of credit assignment methods. It comprises 980 trajectories over three benchmarks of data analysis, data-lake question answering and spreadsheet manipulation, with value

---

### [147] Anchor: Automated Generation of Specification and Proof for System Verification

**链接**: https://arxiv.org/abs/2612.35716
**作者**: Haoran Ding, Zhaoguo Wang, Martin Rinard
**来源**: cs.SE cs.AI cs.LO
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Anchor, a system that uses an LLM to generate specifications and correctness proofs for software systems. Starting with specifications for top level functions, Anchor automatically generates and proves specifications of invoked internal functions. Large software systems also invoke external functions such as system calls and third party APIs. Verified systems come with specifications for these external functions but these specifications are typically trusted because the code is unavailable. For these external function specifications Anchor implements a feasibility check that identifies specifications that must be incorrect because no function exists that implements the specification. We evaluate Anchor on seven benchmarks: 1) five verified systems published in top operating system conferences, 2) a verified DHCP server from a private repository, and 3) the previously unverified kernel of the Lean theorem prover. Our results show that all verified systems rely on external fun

---

### [148] Do LLMs Have Research Taste? An Analysis Using BoLeBench

**链接**: https://arxiv.org/abs/2612.35887
**作者**: Minglai Yang, Rethvick Sriram Yugendra Babu, Haris Riaz, Kelvin Luu, Renxiong Wang, Kejian Shi 等 (10 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used for recursive self-improvement, in which they generate and implement research ideas intended to advance their own capabilities. With finite compute, researchers must decide which ideas to pursue before their outcomes are known. This judgment reflects research taste developed through experience. Researchers increasingly rely on LLMs to make these decisions, yet their research taste remains poorly measured. We introduce BoleBench, a benchmark that grades foresight with hindsight. We start from parallel rollouts, where different agents attempt to improve a shared baseline on a fixed set of ML research tasks under matched compute budgets. An LLM reads abridged, outcome-free descriptions of two attempts at the same task and predicts which scored higher. Executed outcomes serve as ground truth, with no human outcome labels. The pipeline turns executed attempts into test items covering five categories of research decisions, tests pick judgmen

---

### [149] Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation

**链接**: https://arxiv.org/abs/2612.36522
**作者**: Linhao Zhong, Huanyi Zheng, Liyang Li, Xuehao Wang, Duochao Shi, Haokai Zhang 等 (10 人)
**来源**: cs.LG cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industrial practice. Most OPD studies consider only single-teacher settings, and even the few MOPD studies use differing teachers, data mixtures, and protocols. Costly specialist-teacher training and multi-domain rollouts further motivate a shared basis for comparison. To bridge this gap, we benchmark 10 representative methods across six domains and three model sizes, covering standard OPD baselines, single-teacher OPD methods applied to MOPD, and dedicated MOPD methods. Our study spans 14 benchmarks and 450 checkpoint evaluations, totaling 12,915.4 recorded TPU-hours. Our evaluation yields three main findings. First, basic MOPD with standard OPD objectives already approaches the teacher composite reference, leaving lim

---

### [150] RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech

**链接**: https://arxiv.org/abs/2612.36890
**作者**: Seungbeom Kim, Junwon Moon, Hoseong Ahn, Yoonji Park, Kyuhong Shim
**来源**: eess.AS cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup. Existing SD relaxation methods increase draft-token acceptance but may cause the output distribution to deviate substantially from the target distribution, degrading generation quality. We propose RAPID, which formulates relaxed SD as a KL-constrained acceptance-maximization problem and derives the optimal acceptance criterion within a KL divergence budget. We further train the draft model through distillation on target-generated trajectories to align the model under inference-time contexts. Experiments show that RAPID achieves up to 1.96x speedup over target-only inference and a better speed-quality trade-off than prior relaxation methods. We release our code for the research community at https://github.com/slpr-lab/RAPID.

---

### [151] BridgeSQL: Bridging the Synthesis-Execution Gap in Text-to-SQL with Execution-Grounded Data Curation

**链接**: https://arxiv.org/abs/2612.36467
**作者**: Yin Zhu, Yifu Liu, Teng Cao, Bin Yang
**来源**: cs.CL cs.DB
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> From-scratch data synthesis has emerged as a promising approach for training Text-to-SQL models, yet a critical Synthesis-Execution Gap persists: existing pipelines produce structurally rich schemas and candidate queries but often lack sufficiently informative populated databases, limiting execution-grounded data curation and training. We propose BridgeSQL, a pipeline-agnostic, execution-grounded framework for data curation designed as a downstream stage of from-scratch synthesis pipelines. BridgeSQL introduces two core mechanisms: (1) Code-Driven Database Population, which transforms empty schemas into realistic, large-scale databases via LLM-generated code, and (2) Execution-Grounded Peer Review, which uses multi-model agreement over execution results to screen candidates and construct training targets. The resulting curated datasets naturally support both Supervised Fine-Tuning and Reinforcement Learning from Verifiable Rewards. Using the same SFT recipe on a 7B model, BridgeSQL-48k

---

### [152] Tyre Sidewall Text Extraction and OCR: A Comparison between MLLM -Assisted and Semi-Classical Computer Vision Approaches

**链接**: https://scholar.google.com/scholar_url?url=https://dl.gi.de/items/58b6f207-4027-4966-b956-52cf92c8ab35&hl=zh-CN&sa=X&d=233882229994286015&ei=I3sra_yTIL2JieoP9avowAM&scisig=AC6f9edFYa5QAZYExwOgyVKDZO9P&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: S Kobzak, O Mey, T Haas, J Metzler, D Reichelt - INFORMATIK 2026, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This paper investigates efficient approaches for automated tyre sidewall analysis using both classical computer vision methods and multimodal large language models (MLLMs). We evaluate a downsampling-based optimization strategy for tyre

---

### [153] Image Keys and Values are Asymmetric in MLLM Text-to-Image Attention

**链接**: https://arxiv.org/abs/2612.36056
**作者**: Yiyang Liu, Qifan Wang, Dongfang Liu, James Chenhao Liang, Tianyang Wang, Ying Nian Wu 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal Large Language Models (MLLMs) integrate visual information via text-to-image (T2I) attention in the decoder. While recent studies identify various T2I attention phenomena, the underlying signals driving this attention remain underexplored. We investigate this through a structural analysis of image Key and Value representations, decomposing each into a visual prior and an instance-aware residual. This uncovers two Key-Value asymmetries: image Keys are generally prior-dominated while Values are residual-dominated; across layers, the residual grows in Values but fades in deep-layer Keys. A cross-distribution analysis further shows the Key prior is input-agnostic, retaining high similarity under extreme distributional shifts. This reveals a routing-content gap: deep layers carry rich instance-aware content in Values, yet route attention through Keys dominated by an input-agnostic prior. Notably, within the same model family, the larger model exhibits a greater instance-aware com

---

### [154] ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation

**链接**: https://arxiv.org/abs/2612.36465
**作者**: Jianning Zhang, Shengyuan Ye, LieKang Zeng, Xu Chen
**来源**: cs.AI cs.HC
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in Multimodal Large Language Models (MLLMs) have enabled mobile GUI agents to autonomously perform complex tasks. However, existing agents predominantly follow the ReAct-based paradigm, repeatedly invoking MLLMs for perception, reasoning, and action generation, incurring substantial latency and token consumption. Memory-augmented approaches reuse interaction trajectories but still require step-by-step MLLM reasoning. Reusable procedure-based approaches reduce reasoning overhead but often offer limited execution flexibility or require additional model involvement. We propose ExecDroid, a device-cloud collaborative framework that compiles interaction trajectories into reusable Agentic Execution Programs (AEPs) for efficient mobile automation. AEPs encode executable GUI logic with structured control flows, parameters, and state constraints, enabling state-aware closed-loop on-device execution without repeated online MLLM reasoning. Execution feedback drives failure correct

---

### [155] AURA: An Autonomous Retouching Agent with Photographic Visual Thinking

**链接**: https://arxiv.org/abs/2612.37436
**作者**: Shuaizheng Liu, Fangzhou Han, Jiarong Liao, Yujing Sun, Lingchen Sun, Ruibin Li 等 (10 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Professional image retouching is a sequential and reasoning-driven process. Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual outcome. Recent MLLM-empowered retouching agents either predict global parameters or respond to user-provided retouching instructions. Although showing impressive results, they lack the capacity for autonomous sequential reasoning and fall short of fine-grained local control. We propose AURA, an AUtonomous Retouching Agent that emulates the workflow of expert photographers. Given an input photograph, AURA autonomously assesses the scene and proceeds progressively. At each step, it reasons about what to retouch, executes the adjustment, and feeds the result back as visual context for next-step reasoning, forming a fine-grained visual chain-of-thought that evolves with the image. To support AURA,

---

### [156] Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing

**链接**: https://arxiv.org/abs/2612.36568
**作者**: Qingyu Li, Lichao Mou
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent multimodal large language models (MLLMs) have achieved remarkable progress in the general domain, motivating their adaptation to Earth observation (EO). However, real-world EO missions often require comprehensive capabilities across diverse tasks. Retraining a unified EO MLLM is computationally expensive and difficult to scale, while maintaining multiple specialized models increases storage, memory, maintenance, and deployment costs. In this context, model merging offers a promising alternative by integrating multiple specialized models into a single model without retraining from scratch. Despite rapid progress in natural language processing and computer vision, the effectiveness of model merging for EO MLLMs remains largely unexplored. In this work, we present the first systematic study of model merging for EO MLLMs in the parameter-efficient setting. We construct a new benchmark consisting of 12 EO image-language understanding datasets organized into two groups: a Resolution S

---

### [157] CER: Generative Referring Expression Grounding as Compositional Evidence-Guided Ranking

**链接**: https://arxiv.org/abs/2612.37216
**作者**: Jiaqi Wu, Jianhua Liu, Kangqing Shen, Lixu Wang, Chengxi Hu, Liming Wu 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Referring expression comprehension localizes the image region that jointly satisfies a natural-language description. Existing proposal-based visual grounding methods typically feed the complete expression together with all candidate regions into a vision-language model and compress each candidate into a single matching score. When the expression contains multiple interdependent conditions, however, these conditions compete within a single forward decision: the model may base its prediction on only a few salient cues without explicitly verifying the remaining conditions. We term this issue the condition competition bottleneck. We propose a Compositional Evidence-Guided Ranking (CER) framework for MLLM-based referring expression grounding. It builds a compact target-category shortlist, evaluates every candidate against each parsed condition, and aggregates the resulting evidence with a global gradient-boosted tree ranker. Across FineCops and two Cops-Ref splits, our framework with a smal

---

### [158] BioSerenity-H1: Pretraining EEG Foundation Models with Entropy-Based Deep Clustering

**链接**: https://arxiv.org/abs/2612.37439
**作者**: Antoine Honor\'e, Mohamed Rahmouni, Samuel Graepler, Ruggero G. Bettinardi, Ulysse Gimenez
**来源**: cs.LG cs.AI
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models pretrained without labels on large EEG corpora promise representations that transfer to clinical tasks, where labeled recordings are scarce. Most of them are pretrained by masked reconstruction, which gives no explicit control over the structure of their embedding space. We introduce BioSerenity-H1, a family of EEG foundation models that adds an entropy-based clustering regularizer of the embeddings to masked reconstruction. The clustering loss treats each embedding as cluster assignment logits. It lowers the entropy of each assignment and raises the entropy of their batch mean. We pretrain four model sizes, from 7.1M to 109.2M parameters, on up to 36k hours of clinical and sleep EEG. The clustering loss is compared with an effective-rank regularizer and with reconstruction alone. Both regularizers raise the effective rank for a few percent of the compute cost. The clustering loss reorganizes the embedding space into many small, tight groups. It keeps more of the spec

---

### [159] Efficient Adaptation of EEG Foundation Models: Exact Subspace Bayes and Calibrated Fusion

**链接**: https://arxiv.org/abs/2612.37154
**作者**: Sergey Musienko
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained EEG foundation models (FMs) emit high-dimensional, multi-token features (d in [192, 107,008]), yet cross-session few-shot adaptation exposes three failures: unfloored covariance priors collapse on ill-conditioned spectra, global token averaging erases electrode topography, and fixed-penalty linear probes miscalibrate under session shift while dense covariance heads need 1-87 GB RAM. We resolve these for frozen embeddings and small budgets without backpropagation. First, under isotropic zero-mean NIW priors, full d-dim Bayesian LDA (kappa_0 tuning, Student-t scoring, incremental updates, Bartlett sampling) reduces losslessly via reduced QR to O(rd) memory (r<=n). Parity holds to <=1.08e-12 up to d=2,048; d=107,008 fits in 181.6 ms and 49.04 MB vs 87.36 GB dense. Capped-rank streaming (r_max=64) approximates this, cutting basis memory 6.7x (37.12->5.50 MB) while lowering ECE. Second, temporal averaging (patch_mean) lifts 40-shot MI on 34/34 subjects (+6.90-7.49 pp), beats flat

---

### [160] EEG signals classification via DWT and ANN with features impact study

**链接**: https://scholar.google.com/scholar_url?url=https://books.google.com/books%3Fhl%3Dzh-CN%26lr%3D%26id%3DbDRBEgAAQBAJ%26oi%3Dfnd%26pg%3DPA119%26dq%3DEEG%26ots%3Dh6qnRnTxmN%26sig%3D1kZ1EUV6iUlHb4mwD4x_57n3OY0&hl=zh-CN&sa=X&d=3808410406235796496&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9ec1mGfjDJ8ZiKdfq65PaxzP&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: H Sharabaty, O Alshear - Lecture Notes on Advanced Research in Engineering …
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> in Electroencephalogram ( EEG ) signals. It is performed using Bonn University Dataset and achieved via MATLAB environment using MATLAB Wavelet Toolbox. In the pre-processing phase, the analyzed EEG is … in “scenario 8” when extracting all

---

### [161] SIX-MONTH CLINICAL AND EEG TRAJECTORIES IN FOCAL EPILEPSY

**链接**: https://scholar.google.com/scholar_url?url=https://e-conferens.com/index.php/FKID/article/download/637/526&hl=zh-CN&sa=X&d=9229611226919821472&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9ecQZFNX95hyi8cIbG_A7bLK&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: AOA Mamutovich - FRONTIERS OF KNOWLEDGE AND …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Background: The clinical course of focal epilepsy changes over time, and early treatment response does not capture every later outcome. Clinical seizure patterns, routine EEG , and quantitative video- EEG provide complementary longitudinal

---

### [162] TMBA: Task-Aware Multi-Branch Adapter for heterogeneous downstream EEG settings

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0031320326025240&hl=zh-CN&sa=X&d=17995890305138014862&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9ecQmt3cKcD-tZO7r2jgc9zO&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: X Peng, J Dou, Y Dou, X Yuan, Z Yang - Pattern Recognition, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG paradigms rely on different signal characteristics. To address this issue, we propose the Task-Aware Multi-Branch Adapter (TMBA), a parameter-efficient framework that reformulates EEG … We evaluate TMBA on six heterogeneous EEG

---

### [163] Aligning What EEG Can See: Hierarchy-Aware Visual Targets for Brain-Vision Matching

**链接**: https://arxiv.org/abs/2603.07077
**作者**: Jingyi Tang, Shuai Jiang, Fei Su and Zhicheng Zhao
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [164] Directed Network Dynamics Differentiate Successful Recognition From Correct Rejection in Human Intracranial EEG New-Old Delay Tasks

**链接**: https://scholar.google.com/scholar_url?url=https://academic.oup.com/sfn/article-abstract/104/Supplement_1/aeuag019.310/9258158&hl=zh-CN&sa=X&d=5098750403586930103&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9edOqGD3I_W6uZ_j4W0m_ozg&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: A Kumar, K Tyner, M Svalina, R Moseley, A Geller… - Stereotactic and Functional …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Methods Intracranial electroencephalography (iEEG) was recorded from 7 patients with medically refractory epilepsy, sampling memory-related regions including anterior cingulate cortex, amygdala, hippocampus (anterior/posterior), and

---

### [165] DualLog: Dual View Log Envelope Features for Multimodal EEG-EMG Classification

**链接**: https://arxiv.org/abs/2612.36401
**作者**: Jun-Young Kim, Ji-Hoon Heo, Byung-Kwan Ko
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalogram (EEG) and electromyogram (EMG) recordings capture different aspects of motor activity during handwriting. Their combined use requires preprocessing that preserves informative patterns from both signals. In addition to spatial and spectral relationships, changes in activity strength over time may provide complementary information for character recognition. We therefore propose DualLog, which describes these changes in amplitude over time through two views based on elapsed time and activity progression. We collected synchronized EEG and EMG recordings from 21 participants performing self paced handwriting of 26 letters. We evaluated recognition using EEG alone and combined EEG-EMG inputs under a common participant specific classification protocol, comparing a pair envelope bank, adapted multivariate power frequency (MPF) features, DualLog, and MPF+DualLog. DualLog gives the highest mean accuracy using EEG alone, while its EEG-EMG performance is close to MPF. Combinin

---

### [166] Incentivizing structured EEG -language reasoning via trajectory-level policy optimization

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1568494626025871&hl=zh-CN&sa=X&d=13393524454252901941&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9eelZibgS7OiI4Jf5fp2TH03&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: Z Chen, K Zhang - Applied Soft Computing, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Abstract Large language models have recently been extended to electroencephalography ( EEG ) analysis, providing a common generative interface for heterogeneous EEG tasks. However, standard EEG datasets usually provide only

---

### [167] Early Epileptic Seizure Diagnosis Through Dilated Temporal Convolutional Networks on CHB-MIT Scalp EEG Signals

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11822257/&hl=zh-CN&sa=X&d=17092942123486276168&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9efzKH2TeGIypXCcixt3l8RN&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: H Pande, J Patel, K Patel, B Patel, H Trivedi - 2026 International Conference on …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> , utilizing 12 pediatric epileptic patients data from the CHB-MIT Scalp EEG dataset, each having a minimum of six recorded seizures, for … , statistical moments, and inter-channel coherence from 18 EEG channels, are combined and provided an

---

### [168] Algorithmic and Technical Requirements for an Integrated EEG Recording System for Assessing Cognitive–Visual Relationships

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/16/24/12598&hl=zh-CN&sa=X&d=6346734039669117520&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9ecA4nigGLuB7CnCwVWBwO7S&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: AY Zhdanov, VA Ryzhova, OV Zhukova, MB Marinov… - Applied Sciences, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This review examines methods for processing electrophysiological signals from the human visual system that are used to extract objective markers of cognitive processing of object animacy. It systematises and provides a descriptive, criterion-by-criterion

---

### [169] Information-Condensed EEG Representations for Open-World Auditory Attention Decoding

**链接**: https://arxiv.org/abs/2612.36856
**作者**: Xue Yuan, Haoran Duan, Haijie Shang, Haotian Liu, Ning Jiang, Jiayuan He
**来源**: cs.HC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Auditory attention decoding (AAD) from electroencephalography (EEG) remains challenging in open-world scenarios. The inherently low signal-to-noise ratio (SNR) of EEG signals, together with unpredictable distribution shifts induced by variations in acoustic conditions and subjects, severely degrades decoding performance in cross-trial and cross-subject settings. To address this challenge, we propose BottleFlow, a robust AAD framework built upon information condensation, designed to learn generalizable EEG representations by refining representation and enabling distribution-adaptive transformations. First, BottleFlow introduces a spatiotemporal bottleneck to suppress noise and obtain compact task-relevant representations. Second, BottleFlow further incorporates a feature-driven dynamic routing mechanism, which adaptively selects transformation paths according to the latent distributional characteristics of the input features, thereby improving the model's robustness to unknown distribut

---

### [170] Combined EEG and Resting State fMRI Analysis as a Potential Biomarker for Mesial Temporal Lobe Epilepsy

**链接**: https://scholar.google.com/scholar_url?url=https://academic.oup.com/sfn/article-abstract/104/Supplement_1/aeuag019.334/9257967&hl=zh-CN&sa=X&d=284352974173411124&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9edEL9_yIg9y3pI882e81au9&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: D Baker, K Pennington, D Weiss, A Murro, D Moore-Hill… - Stereotactic and Functional …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Methods Using the Kolmogorov-Smirnov test, we found that the irritative zone was included in a large brain region with positive correlations up to 0.94, and that a smaller zone of negative correlation, with coefficients up to 0.9, was also observed

---

### [171] Analysis of Power Spectral Distribution and Spectral Entropy on EEG Data of Elderly Subjects

**链接**: https://scholar.google.com/scholar_url?url=https://www.scientific.net/EH.44.253&hl=zh-CN&sa=X&d=7619254198366120325&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9eexqKdWLFJ1ObCgS73_uUm0&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: N Handayani, F Nurlina - Engineering Headway, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> The aging process occurs naturally and continuously and is often accompanied by various physiological and neurological changes, including declines in physical condition, nervous system function, cognitive performance, memory, learning ability

---

### [172] A Negative-Control Protocol for Clinical EEG Foundation-Model Benchmarks: Dataset Identity and External-Cohort Stress Testing

**链接**: https://arxiv.org/abs/2607.24519
**作者**: Marzieh Zare
**来源**: cs.LG cs.AI cs.NE
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [173] Subjective ratings and neural correlates of food boredom during continued consumption in a single session: a pilot study using electroencephalography

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0950329326003794&hl=zh-CN&sa=X&d=16034065617820017472&ei=I3sra9_DGKaC6rQP6aG0mQQ&scisig=AC6f9ecbXX1KqV2-SseUh5bguDXD&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: E Miyauchi, M Kawasaki - Food Quality and Preference, 2026
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) provides an additional means of examining changes occurring during an eating … of EEG power at FC2 in the model Rating ~ EEG + (1 | Participant) for boredom, fullness, and taste pleasantness. (C) Frequency

---

### [174] OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design

**链接**: https://arxiv.org/abs/2612.36282
**作者**: Pedram Hosseini, Alexander J. Kral, Poorya Hosseini
**来源**: cs.AI cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine learning approaches to oligonucleotide design typically predict activity from predefined molecular representations, leaving much of the biological context of the RNA target outside the representation-learning problem. We introduce OligoBench, a framework for benchmarking whether general-purpose foundation models can autonomously discover biologically informative features for oligonucleotide design. Rather than predicting activity directly, models receive an oligonucleotide and its complete target transcript, without the binding site or activity label, and return executable feature functions evaluated through fixed downstream predictors. Across four activity datasets spanning antisense oligonucleotides (ASOs) and siRNAs, foundation models from multiple model families consistently improve over oligonucleotide-only baselines. The models recover relevant target context, construct distinct representations, and produce clear differences in predictive gains across model families and d

---

### [175] Probabilistic Output-Space Multimodal Alignment for Biological Foundation Models

**链接**: https://arxiv.org/abs/2611.40569
**作者**: Aurelien Pelissier
**来源**: cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [176] ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment

**链接**: https://arxiv.org/abs/2612.35743
**作者**: Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat, David I. Inouye
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions and tested on a held-out region. This gap depends on evaluation design and cannot tell deployers how to recover from a transfer failure. We introduce ARVA (Agricultural Robustness across Varied Areas), a protocol that scores probes on the same target-region test examples under three label scenarios: source labels only, a fixed budget mixing source and target labels, and target labels only. It also varies how held-out regions are defined, reports every region, and compares each EOFM representation with raw satellite inputs. We show that the ID-OOD gap misses key aspects of what a deployer needs. Target-region labels improve every setting, and replacing a quarter of a fixed label budget with them gains 1.6-14.8 p

---

### [177] Context in Periods, Not Steps: Training-Free Detrending for Zero-Shot Foundation Models in Solar and Load Forecasting

**链接**: https://arxiv.org/abs/2612.37067
**作者**: Sakib Mahtab Khandaker, Kayes Bin Yousuf, Ashik Ahmed
**来源**: stat.AP cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Power systems increasingly need forecasts for newly commissioned solar plants and meters with little history, the cold-start setting where zero-shot time-series foundation models are attractive because they require no per-series training. Their accuracy on periodic energy signals has been uneven and unexplained; we explain it and turn it into usable tools. The explanation is a period-counting argument: by a classical averaging bound, the error of a calendar-agnostic forecaster is governed by the number of periods its context spans, not its length in time steps, falling inversely with the period count; four foundation models' raw error follows this rate wherever a model lacks the relevant periodicity. Two usable results follow. First, context for zero-shot forecasting must be counted in periods, not steps: a benchmark holding the step count constant does not hold information constant and can invert model rankings. Second, an a-priori diagnostic predicts from raw accuracy alone which mod

---

### [178] NILES: A Circuit Language for Foundation Models in Generative Physical Design

**链接**: https://arxiv.org/abs/2612.36133
**作者**: Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a traversal with branch delimiters for fan-out and paired markers for reconvergent loops, and aligned tracks carry relative pointers, logic function, electrical characterization, and physical implementation. A single grammar describes the inside of a standard cell, a routed net, and a connected netlist subgraph, so transformers can read circuit structure and physics from the same aligned sequence, with no separate graph encoder. NILESformer is a foundation model for circuits built from three such transformers: cell2vec, net2vec, and netlist2vec encode the three levels, where netlist2vec composes the cell and interconnect states into a contextual representation of the subgraph. Trained on an optimized design and controlled perturbations evaluated with a commercial place-and-route tool, NILESformer jointly learns two capabilities: a prior over 

---

### [179] Foundation Models and Natural Benchmarks for Image Vertical Federated Learning: When Is One Upload Enough?

**链接**: https://arxiv.org/abs/2612.37342
**作者**: Xavier Desprez, Oudom Kem
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Few public image datasets are naturally partitioned across parties, so image vertical federated learning (VFL) methods are mostly evaluated on synthetic splits of centralized datasets. Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. We curate three natural benchmarks from existing datasets, in which parties hold different observations of each entity (satellite revisits, two satellite sensors, and a clinical and a dermoscopic photograph of each skin lesion). Their parties are far less complementary. On these benchmarks, we compare the main VFL methods with FedOnce-FM, in which each party uploads frozen features of a public foundation model once. No tested method without a foundation encoder beats it on the primary metric; on VertiBench Satellite, it leads the reproduced split learning by 4.3 accuracy points. Adapting the foundation encoder by split learning, about a thousand messages with

---

### [180] GUST: Graph-Guided Continual Adaptation of Weather and Climate Foundation Models

**链接**: https://arxiv.org/abs/2612.36999
**作者**: Qisheng Xu, Liyuan Wang, Kanglei Zhou, Ming Feng, Yutao Dou, Huaimin Wang 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weather and climate foundation models must accommodate evolving prediction needs, yet existing adaptation typically assumes a static lifecycle in which each task is learned independently from the same pretrained checkpoint. We systematically investigate continual learning (CL) under sequential access to task data across three settings: variable CL expands atmospheric targets, regional CL extends geographical coverage, and climate-projection CL introduces new response objectives. We find that forgetting is strongly scenario-dependent. Direct sequential adaptation remains effective under compatible task shifts but severely degrades earlier capabilities when prediction objectives change. Cross-task transfer is also uneven and directional. Motivated by these findings, we propose Graph-guided Update Selection and Transfer (\textbf{GUST}), which stores acquired knowledge in frozen low-rank adapters and selectively composes their updates through a temporally ordered task graph guided by struc

---

### [181] TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection

**链接**: https://arxiv.org/abs/2612.36376
**作者**: Zongyu Yang, Haitao Li, Li Yan, Yi Yang, Haozhu Kong, Haiyan Gu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Remote sensing change detection is essential for monitoring dynamic changes in the Earth's surface. Advances in vision foundation models have enabled training-free open-vocabulary change detection (OVCD) using bi-temporal imagery and text prompts. However, existing methods often require dataset-specific parameter adjustment and apply fixed verification strategies across heterogeneous scenes. Variations in viewing geometry, object density, and land-cover morphology challenge the reliability of instance representations and can introduce spatial discrepancies between semantic and visual evidence. To address these challenges, we propose TRACE (Tri-track Regime-Adaptive Cross-temporal Evidence), a zero-tuning OVCD framework built on a single frozen Segment Anything Model 3 (SAM 3) backbone. A vocabulary-free Automatic Prior Selector (APS) characterizes the visual and geometric properties of model responses from unlabeled image pairs to jointly select a confidence threshold and a verificatio

---

### [182] Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction

**链接**: https://arxiv.org/abs/2612.37177
**作者**: Kai Guan, Shuangkang Fang, Pengfei Wang, Wentao Zhu, Lei Zhang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Feed-forward 3D reconstruction models can efficiently recover camera motion and dense scene geometry, but their predictions deteriorate substantially when videos undergo unknown compound degradations. Fine-tuning on degraded data can impair performance on clean inputs, whereas restoration-based pre-processing often introduces artifacts into multi-view geometric reasoning. We present Robust3R, a framework that integrates pretrained geometric foundation models with video restoration priors to achieve resilient reconstruction while preserving clean-scene performance. Robust3R operates through three progressive stages: (1) Cross-Quality Camera Distillation transfers camera representations and relative motion from a frozen clean teacher, restoring the cross-view consistency disrupted by degradations; (2) Restoration-Guided Depth Distillation further injects multi-level spatiotemporal restoration features into geometric decoding, complementing these global relations with fine-grained surface

---

### [183] StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection

**链接**: https://arxiv.org/abs/2612.35960
**作者**: Matthew Strong, James Brown, John Paul Francis
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 3D change detection is traditionally presented as a binary masking problem where a set of "pre-change" images is compared to a set of "post-change" images in order to visually detect 2D object-level discrepancies across a changed 3D scene. Given recent step changes in vision foundation models, agentic reasoning, and 3D Gaussian Splatting capabilities, we propose an extension of traditional change detection methods to also estimate a changed object's 4D rigid-body pose from significantly improved 2D object masks. Our method achieves SOTA across multiple change detection datasets, while also estimating multi-object 4D pose-estimation results without depth sensors, in order to deliver object-level edits that are competitive with the post-change ground truth reconstruction. Finally, we perform a proof-of-concept robot demonstration to move objects from one pose to another. Our method presents a paradigm shift for change detection to agentic, object-aware methods, improving its accuracy whi

---

### [184] Deconstructing Time-Series Foundation Model: From Architecture to Attribution

**链接**: https://arxiv.org/abs/2612.35789
**作者**: Gerardo Pastrana, Anoushka Vyas, Sina Khoshfetrat Pakazad, Henrik Ohlsson
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent time series foundation models introduce many design changes simultaneously and are evaluated predominantly on forecasting, which obscures which design components contribute to their performance and on which tasks. This work investigates how the tokenizer, the Transformer block with its position encoding, the attention support across channels, the pretraining objective, and the synthetic data generator affect a simple patch Transformer pretrained under a single recipe. These design components are varied progressively under a fixed compute budget. Each model is evaluated as a zero-shot forecaster and, with its encoder frozen, on classification, anomaly detection, and long horizon forecasting. The results show that the design components that shape the frozen embeddings differ from those that shape zero-shot forecasting. Some convolutional tokenizers and a latent prediction term in the style of I-JEPA improve classification and anomaly detection but increase the zero- shot error, th

---

### [185] CoFUSE-MIL: Consensus-Guided Multi-Foundation Model Fusion for Reliable Whole-Slide Classification

**链接**: https://arxiv.org/abs/2612.37403
**作者**: Yuqian Wang, Yekai Shen, Zishun Liao, Wenting Chen, Rui Yan, S Kevin Zhou 等 (7 人)
**来源**: eess.IV cs.AI q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models (FMs) provide heterogeneous representations of whole-slide images (WSIs), offering complementary perspectives on diverse tissue morphologies. However, effectively integrating these representations remains challenging: slide-level ensembling overlooks cross-FM interactions, while dense patch-level fusion must handle numerous high-dimensional features. We propose CoFUSE-MIL, a consensus-guided multi-FM fusion framework that organizes diagnostic evidence at the patch-group level. First, Consensus-Evidence Patch Grouping (CEPG) identifies representative patches of shared interest across FMs, capturing evidence from diverse tissue morphologies while fusing heterogeneous representations over shared tissue supports. Second, FM-Specific Residual Evidence (FSRE) explores information not adequately captured by the shared groups, extracting complementary residual evidence to refine the consensus prediction. Finally, Evidence Stability Calibration (ESC) averages predict

---

### [186] Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos

**链接**: https://arxiv.org/abs/2612.36404
**作者**: Ziyu Chen, Yuancheng Xu, Haoyue Xiao, Ryan Burgert, Lvmin Zhang, Yash Kant 等 (10 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Motion control for video generation prescribes the translation and the rotation of the content of a clip. Training a model to follow an explicit rotation requires per-frame six-degree-of-freedom supervision that real footage does not provide. Prior work therefore relies on simulation or robotics data, but this introduces a domain shift for general motion editing. We present Swivel, a framework that learns 6-DoF video motion control from real-world video alone. It builds on an observation about 3D foundation models: from their outputs alone, the rigid parts of a clip can be proposed automatically and the 6-DoF motion of each part can be measured without any human marking, which turns ordinary footage into a large corpus of clips paired with 6-DoF trajectories. We then train a video diffusion model on this corpus for sparse but precise 6-DoF control, with rotating cubes in screen space as the condition signal, and the model supports both image-to-video generation and inpainting-based vid

---

### [187] mcDINO: Revisiting the Need for Domain-Specific Pretraining in Scientific Imaging

**链接**: https://arxiv.org/abs/2612.36713
**作者**: Paul J\"unger, Matilde Fonseca, Neerav Karani, Moritz Stammel, Alejandro Ungria Hirte, Patrick Schelb 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scientific imaging increasingly relies on foundation models pretrained on domain-specific data. Yet such datasets are costly to assemble, and since channels vary in number and meaning even within a field, the resulting models do not always transfer across datasets. We revisit the question of whether domain-specific pretraining is necessary at all by adapting a single foundation model pretrained on natural images, which are far more abundant. Such models expect three color channels, and we find that the fusion depth, i.e. where in the backbone the channels of a scientific image are combined, decides whether the adaptation works. In controlled experiments, early fusion breaks down as channels are added, and late fusion as tasks require reasoning across channels. We therefore propose multichannel DINO (mcDINO), which adapts DINOv3 through mid fusion: the first blocks process each channel separately, the remaining blocks process them jointly. Channel representations are most aligned near t

---

### [188] RwR: Reconstructing High-Resolution Features without Reconstruction Loss

**链接**: https://arxiv.org/abs/2612.36271
**作者**: MinKyu Lee, Eunseo Koh, Kangmin Seo, Hyun-Cheol Kim, Hyon-Gon Choo, Jae-Pil Heo
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Universal feature upsamplers recover high-resolution (HR) features from arbitrary vision foundation models (VFMs), which is done by aggregating low-resolution (LR) features with a predicted kernel. Here, the kernel alone determines how LR features are aggregated, making it a key component in universal feature upsampling. However, existing methods supervise the kernel only by proxy through an output-level reconstruction. This leaves room for shortcuts such as RGB appearance or spatial proximity. In constrast, we find that a desirable kernel that aggregates LR features by semantic coherence is already available: a kernel directly built from the HR-LR feature affinity. We refer to this as the oracle kernel and show that, oracle kernels already outperform recent state-of-the-art learned feature upsamplers, even without any training. Inspired by this, we propose Reconstruction without Reconstruction loss (RwR), which directly supervises the predicted kernel with oracle kernels. As a result,

---

### [189] LOGOS v1.5: Integrating Scientific and Natural Languages in a Unified Foundation Model

**链接**: https://arxiv.org/abs/2612.37338
**作者**: Yurou Liu, Mingyang Li, Kun Fu, Yunzhi Yao, Yong He, Haiyang Bian 等 (10 人)
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In LOGOS v1, we introduced an autoregressive scientific modeling paradigm based on a unified scientific grammar, achieving cross-domain generation within a shared discrete space and taking a pioneering step toward general-purpose scientific foundation models. Continuing this paradigm, we present LOGOS v1.5, extending purely scientific-language generation into a unified scientific foundation model that deeply integrates scientific and natural languages, while incorporating DNA and RNA modalities upstream to span an interdisciplinary spectrum from genetic information transfer and biomacromolecular interactions to chemical reactions and crystalline materials. Organized around cross-language integration and native single-language modeling, LOGOS v1.5 establishes a unified training strategy through structured coupling and systematic empirical studies, advancing scientific language beyond a static representation carrier into an explicit reasoning medium that connects natural-language intent 

---

### [190] Fusing Foundation-Model Imaging Features and Radiology Reports for Five-Year Chronic Disease Prediction

**链接**: https://arxiv.org/abs/2612.37402
**作者**: Shima Javanmardi, Marco Spruit
**来源**: eess.IV cs.CV stat.AP
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Routine abdominal computed tomography (CT) scans provide more than anatomical information; their accompanying radiology reports also contain valuable clinical insights that may contribute to predicting future disease. However, current CT foundation models, including Merlin, primarily rely on imaging data, potentially overlooking complementary information available in these reports. We investigated whether the integration of radiology reports with CT images could improve the prediction of the onset of the five-year disease in six chronic conditions: cardiovascular disease, ischaemic heart disease, hypertension, diabetes, chronic kidney disease, and osteoporosis. Using the publicly available Merlin dataset, we developed and evaluated multimodal fusion models combining frozen image and report embeddings, demographic information (age and sex), organ volumes, and findings extracted using a local language model. The models were trained using 656 five-year training scans or the complete set o

---
