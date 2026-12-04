# 📑 论文索引 - 2026-12-05

共 146 篇论文

---

### [1] PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation

**链接**: https://arxiv.org/abs/2612.06124
**作者**: Xiaoye Wang, Yang Miao, Runyi Yang, Letian Shi, Deheng Zhang, Lei Sun 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part semantics, 3D part layouts, image-space part grounding, joint parameters, and physical attributes. A query-based decoder aggregates contextual representations from the full multimodal conversation with dense image features, enabling parallel prediction of whole-object geometry codes. Since an accurate plan can become a shortcut that allows the geometry decoder to bypass visual evidence, we introduce structural-context corruption during training and supervise decoded shapes with input silhouettes, keeping geometry grou

---

### [2] CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows

**链接**: https://arxiv.org/abs/2612.06015
**作者**: Jiale Liu, Guanguan Ke, Shaokun Zhang, Xinchen Zhang, Huazheng Wang, Qingyun Wu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and open-ended structural design optimization. Each task provides an interactive sandbox with 3D rendering and an in-loop solver, while an isolated rule-based verifier grades true-scale geometry and unseen load checks. We ground 200 public tasks in real industrial parts and published standards, perturbing dimensions to limit reliance on prior knowledge and verifying task solvability. We benchmark 11 frontier LLM agents, finding that the strongest achieves 75.0% overall and different model families lead two different tracks. Tr

---

### [3] A Token Rendering Perspective on Large Language Model Unlearning

**链接**: https://arxiv.org/abs/2612.04837
**作者**: Hui Zhang, Wenxing Chen, Xiaojing Chen, Ming Jin, Aming Wu, Wan Jiang 等 (7 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM unlearning seeks to remove targeted knowledge without disrupting retained capabilities. We argue that many existing output-based methods control which predictions to suppress without explicitly parameterizing the contextual relations involved in producing them. We therefore introduce a token rendering perspective, which views autoregressive generation as a hierarchical rendering process in which contextual information is transmitted through attention-mediated token relations and progressively rendered into next-token probabilities. This perspective provides a common first-order characterization of several representative unlearning objectives as forms of target-token renderability control, highlighting that these objectives do not explicitly parameterize the underlying token relations. Based on this view, we propose \textbf{$T^3$-Unlearning}, which freezes the base LLM and explicitly tunes the renderability of token-token relations. We estimate the sensitivity of semantic relations 

---

### [4] A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement

**链接**: https://arxiv.org/abs/2612.05702
**作者**: Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu 等 (8 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary

---

### [5] GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents

**链接**: https://arxiv.org/abs/2612.05422
**作者**: Tao Yu, Deliang Wen, Ke Sun, Yu Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personalized large language model (LLM) agents must decide which user preferences to retain and when those preferences apply. GAPMem is a boundary-first, graph-constrained framework for preference memory formation and retrieval. It distinguishes explicit preferences extracted from dialogue from implicit preferences consolidated from existing memories, links preferences to source evidence and observed context, and encodes applicability, exclusions, conflicts, and updates through typed graph relations. Boundary constraints filter preferences before activation and ranking. We report an exploratory retrieval study on three CUPID cases, comparing a full-history LLM with raw-memory, raw-plus-scenario, evidence-based preference, and scenario-aware preference retrieval. Scenario-aware preference retrieval achieved an F1 of 0.8235. Evidence-based retrieval achieved strict checklist coverage of 1.0000 across three cases and an F1 of 0.6667 on two scored cases. Adding scenario-aware retrieval to 

---

### [6] MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data

**链接**: https://arxiv.org/abs/2612.04820
**作者**: Xiaotong Yu, Joshua Y. Kim, HaeJin Lee, Xumou Zhang, Corinne Caillaud, Kalina Yacef
**来源**: cs.AI cs.HC cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a multi-agent Large Language Model (LLM) framework that combines temporal PA analysis, dietary intake and user context to generate personalised PA reports containing both descriptive analyses and actionable recommendations. By employing specialised agents, including an eXplainable AI (XAI)-driven temporal agent to interpret time-series patterns, MARPA transforms high-dimensional wearable and lifestyle data into recommendations grounded in the user's specific context. We evaluated MARPA with 20 PA experts across five agent co

---

### [7] Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights

**链接**: https://arxiv.org/abs/2612.05434
**作者**: Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen, Daniel Dias-da-Costa
**来源**: cs.AI cs.CV cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on five tasks across eleven infrastructure, disaster and land-cover datasets. The agent restored 73% of 131 damaged networks, against 14% for a rule-based repair, retained more accuracy than training-free quantisation and pruning in most cases and, given normalisation recalibration as a tool, was the best adaptation method in 19 of 30 cases, using a small set of labelled images of the new condition. It outperformed an equal-budget random search in 181 of 225 cases, but barely improved healthy, well-trained networks.

---

### [8] A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier

**链接**: https://arxiv.org/abs/2612.04985
**作者**: Haotian Gao, Feng Zhang, Changya Li, Guanghua Yu, Yutong Tian, Xiaotong Zhang 等 (8 人)
**来源**: stat.ML cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks. Their increasing model sizes and computational demands of inference make efficient deployment more challenging. Quantization enables efficient deployment by representing model weights and activations at lower numerical precision, but may degrade model quality. Effective quantization therefore requires balancing model quality and resource efficiency for the target hardware and workload. In this survey, we introduce a unified, design-oriented framework that characterizes the LLM quantization design space from three complementary perspectives: representation, optimization, and system. The representation perspective examines what is quantized and how tensors are transformed, partitioned, and encoded into low-bit formats. The optimization perspective investigates how quantization designs are selected or learned, encompassing calibration da

---

### [9] Calibrating LLM Explanations to Human Decisions with Reinforcement Learning

**链接**: https://arxiv.org/abs/2610.17306
**作者**: Dong Shu, Ziyang Guo, Negar Kamali, Matthew Groh, Jessica Hullman
**来源**: cs.HC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [10] TraceMetis: Towards Agent Comprehensibility

**链接**: https://arxiv.org/abs/2612.05953
**作者**: Zhao Zhang, Chao Peng, Peijie Dong, Laiheng Song, Guoqing Wang, Hande Dong 等 (8 人)
**来源**: cs.AI cs.HC cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents now carry out tasks that span hundreds of steps over hours or days, and people increasingly review such runs only at milestones or after they finish. To trust a run, a reviewer must tell which subgoals the agent pursued, which attempts failed, why it changed approach, and what caveats qualify its result; we call this property agent comprehensibility. The trace of a run records every action, yet it answers none of these questions directly: it interleaves actions from different goals, scatters actions serving the same goal across the log, and provides no grouping between a single action and the whole run. Following evidence that people understand purposeful activity as a hierarchy of goals, we reorganize the trace into a goal tree, which attaches each action to the goal it served and each goal to the larger goal it served, up to the user's task, and states for every goal what it set out to do and what it produced. We present TraceMetis, which reconstruct

---

### [11] xInfer: Elastic Parallelism and Load Balancing for Long-Tail Offline LLM Inference

**链接**: https://arxiv.org/abs/2612.05145
**作者**: Ao Sun, Yinghao Chen, Shiju Wang, Weilin Zhao, Yuxiang Huang, Chaojun Xiao 等 (8 人)
**来源**: cs.DC cs.AI cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Offline LLM inference issues a fixed batch of requests at once and optimizes whole-batch completion time rather than the latency of any single request. It underpins many LLM applications, e.g., data curation, model evaluation, and reinforcement-learning rollout. Their highly skewed, long-tail output lengths expose two weaknesses in inference engines whose TP/DP layout is fixed at launch: (I) low arithmetic intensity: the growing KV-Cache shrinks the runnable batch, pushing it below the hardware ridge point and leaving decode memory-bound. (II) load imbalance: a few long requests keep running after their peers finish, and since generation lengths are unpredictable, no static schedule can avoid it. We present xInfer, an inference system that adapts both its parallel layout and its request placement at runtime. To raise arithmetic intensity, Flexible Parallelism Switching consolidates data-parallel replicas into larger tensor-parallel groups at the price of extra intra-node all-reduce com

---

### [12] MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression

**链接**: https://arxiv.org/abs/2612.04379
**作者**: Denis Makhov, Magauiya Zhussip, Stamatis Lefkimmiatis
**来源**: cs.LG cs.AI cs.CL stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse dictionary learning has shown advantages over SVD-based compression by providing a more flexible weight representation, yet loss-aware formulations have remained largely confined to low-rank methods. We introduce $\mathbf{MORS}$, a loss-aware sparse dictionary learning framework that incorporates second-order information from a Kronecker-factored empirical Fisher approximation into both the factorization objective and compression allocation. MORS optimizes the factorization directly in the original weight domain while constraining the dictionary to be orthogonal under the activation-side curvature metric. The general formulation supports full output-side curvature, while a diagonal surrogate decouples sparse support selection and admits efficient closed-form updates. Across diverse model families and compression ratios, MORS consistently outperforms strong SVD-based baselines, establishing loss-aware sparse dictionary compression as a competitive alternative to low-rank factoriz

---

### [13] Equilibrium or Retrieval? Do LLM Agents Derive or Recall Game-Theoretic Equilibria, and What That Means for Mechanism Design

**链接**: https://arxiv.org/abs/2612.04366
**作者**: Meet Mehta
**来源**: cs.GT cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) play textbook games well, but a model can reach the textbook answer in two ways: by deriving it from the rules, or by recognising a famous game and recalling its answer. We separate the two with isomorphic twins. Each question is asked in its standard wording and in disguised wordings with identical numbers, rules and information but no game vocabulary, and every answer is paired with a competence check in the same wording. In four pre-registered studies, four models from four developers answer 20,368 questions about a Vickrey auction, a Cournot duopoly, a finitely repeated prisoner's dilemma and a public goods game. The answer differs by model. Two models solve a Cournot game they no longer recognise and are not fooled by traps that make the textbook answer wrong. A third loses the equilibrium step by step as recognition falls, and gives the textbook answer about five times as often in its standard wording. A fourth loses it as soon as the game's familiar 

---

### [14] Agentic Aerospace Engineering Design Case Study Using GenAI Workbench

**链接**: https://arxiv.org/abs/2612.04639
**作者**: H. Sinan Bank, Daniel R. Herber
**来源**: cs.AI cs.CE cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents that revise engineering designs are evaluated against simulators, yet scores rarely state the task demand measured or the budget spent. This paper presents the GenAI Workbench (GAIW), in which planner, generator, critic, and runner roles carry out three separately scored tasks on rocket designs, namely unaided apogee prediction, design generation, and repair of a seeded stability failure, with all simulation delegated to the RocketPy flight simulator. Six open-weight model configurations were evaluated on 66 tasks under independently varied LLM-token and simulator-call budgets, for 5,940 runs in total. First, when asked for the number before any working, five configurations show no clear pass-rate advantage over a constant guess in apogee prediction under a 10% tolerance. One reasoning model passes 34 of 66 runs at about 35,000 tokens per prediction. Second, the 72-billion-parameter model ends 51 of 66 generation runs with a passing design, but the gen

---

### [15] Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space

**链接**: https://arxiv.org/abs/2612.05484
**作者**: Junchi Chen, Changtao Miao, Zhenchao Jin, Yuxiao Xiang, Kaichao Jiang, Haojie Yuan 等 (9 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether general-purpose agents can autonomously modify a model's safety behavior via gradient-free weight interventions while preserving normal task capabilities. We propose Autonomous Safety Control, a reusable framework built around a closed-loop hypothesize-experiment-analyze-decide cycle in weight space. Guided by development and validation feedback, agents formulate testable hypotheses, select parent checkpoints across a branching candidate lineage, construct targeted edits alongside matched random controls, and iteratively revise strategies before freezing a final candidate. We evaluate our framework across multiple agent harnesses, editing LLMs, and target models on standard safety and utility benchmarks. Applied

---

### [16] TACIT-Switch: Cost-Aware Model Escalation for LLM Agents from Censored Supervision

**链接**: https://arxiv.org/abs/2608.27911
**作者**: Ji'an Lei and Jian Huang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [17] Semantic Behavioral Watermarking: Paraphrase-Robust and Forgery-Resistant Provenance for LLM Agents

**链接**: https://arxiv.org/abs/2610.08668
**作者**: Suxin Ji, Hungtao Wan, Shaoxuan Chen, An Zhang
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [18] QS-Graph: Query-Shot Augmentation and Graph Hyperlink Expansion for Large-Scale Tool Retrieval

**链接**: https://arxiv.org/abs/2612.04768
**作者**: Zhoucai Tang, Xiangpeng Li, Yuan Su, Deqiang Ouyang, Ning Wang
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based agents increasingly rely on external tools to solve complex tasks, making accurate tool retrieval from large-scale repositories essential. Existing retrieval methods, however, face two key limitations: the semantic mismatch between user queries and tool documents, and the failure to exploit structural dependencies among tools. We introduce QS-Graph, a training-free framework that addresses both limitations. Query-Shot Augmentation adaptively groups example queries into document-anchored intent prototypes, preserving diverse ways in which a tool may be requested. Graph Hyperlink Expansion aggregates these prototypes into a tool-level representation, propagates it over hierarchical and collaborative relations, and injects the resulting structural residual into each prototype. Both enrichment operations are performed at index time, so online retrieval requires only one query encoding, vector search, and lightweight prototype aggregation, without LLM calls 

---

### [19] Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages

**链接**: https://arxiv.org/abs/2612.05742
**作者**: Yuxiang Wei, Sherry Ruan, Liwei Jiang, Qizhen Lan, Jonas Mueller
**来源**: cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Peer review committees rely on independent reviewers to catch different weaknesses and correct one another. We test whether this holds for panels of up to eight LLM reviewers from different model families. Across 1,404 submissions to six machine learning conferences (2021-2025), we compare against recorded human judgments from four stages: independent review, rebuttal, discussion, and area chair decision. Individual LLM scores agree with human reviewers as well as other humans, with Kimi K3 the strongest. Surprisingly, eight LLMs score papers only as well as 2.4-3.0 human reviewers: even pooled, they miss 33-47% of human-raised weaknesses, and their scoring errors are two to four times as correlated as human reviewers'. Through rebuttal, discussion, and the area chair's decision, the reviewers move together and their shared errors persist. We test six remedies, such as diversifying models, highlighting missed weaknesses, and discouraging conformity. None restores independent judgment w

---

### [20] Verifier-Guided Repair of LLM-Generated TLA+ Specifications: A Skill-Mediated Agentic Loop for NASA DDMR-26

**链接**: https://arxiv.org/abs/2612.04376
**作者**: Tianxiang Lu
**来源**: cs.AR cs.AI cs.LO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can draft formal specifications from natural-language requirements, but a draft is useful only if a model checker can execute it and its encoded properties hold. We evaluate a bounded, verifier-guided workflow for LLM-generated TLA+ specifications: TLC verification gates repair; failing specifications are regenerated once using TLC diagnostics and a matching reusable repair skill; passing specifications bypass repair. On 100 paired trials for NASA requirement DDMR-26 with GPT-4o, TLC accepts and explores 20/100 initial and 88/100 final specifications (executable pass; 68 of 80 failing trials rescued). The pipeline's generated TLC configurations omitted the encoded invariants in 87 of the 88 passing runs; re-checking all passing specifications against TypeOK and DDMR26 gives 19/100 initial and 75/100 final passes (property pass; 56 of 80 rescued). Repairability depends on failure class: unknown-operator failures were rescued in 40/45 trials and missing next-

---

### [21] LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents

**链接**: https://arxiv.org/abs/2612.04831
**作者**: Yi Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss. We present LongMemOS, a single-executable Rust deterministic memory operating system with a zero-LLM, zero-learned-embedding write path. Incoming turns are persisted offline in an encrypted, append-only local store split at 32 KiB UTF-8 boundaries, with server-assigned monotonic sequence numbers, SHA-256 verification, and an embedded lightweight graph index. Conflict tracking and multi-path retrieval are decoupled from writes via explicit supersedes chains and optional asynchronous consolidation. Using one frozen binary (SHA-256: 6fe5dc92...), we evaluate five public benchmarks across six sets (10,957 evaluations): 95.40% on LongMemEval-S (477/500

---

### [22] GenWebSec: Adaptive Web Application Firewall Hardening with Co-Evolving LLM Attack and Defense Agents

**链接**: https://arxiv.org/abs/2612.04641
**作者**: Vahid Babaey, Arun Ravindran
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) enable attackers to rapidly generate and adapt exploit payloads in response to defensive updates, outpacing manual web application firewall (WAF) rule maintenance. Evaluating automated defenses solely against static attack corpora leaves open whether synthesized rules remain compact and effective when attackers adapt. We present GenWebSec, an execution-grounded framework that pairs LLM attack and defense agents in a closed WAF hardening loop. Generated exploits are validated through live application execution and WAF replay; the defender then synthesizes rules individually or in groups under coverage-checked admission and strict benign false-positive bounds before renewed attack search challenges the updated defense. Across six custom SQL injection (SQLi) and cross-site scripting (XSS) targets protected by ModSecurity WAF with OWASP Core Rule Set (CRS) 4.29.0, 78.0-99.6% of application-valid payloads bypassed CRS, and every confirmed bypass also evaded Cora

---

### [23] TRACE: An Auditable LLM-Guided Composition Design System for Ultrahigh-Temperature Alloys

**链接**: https://arxiv.org/abs/2612.04440
**作者**: Xinyu Yan, Mohan Liu, Kyosuke Yoshimi
**来源**: cond-mat.mtrl-sci cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Composition design for ultrahigh-temperature alloys still relies largely on trial and error within vast composition spaces. Differences in test conditions, material states, and characterization methods across studies hinder the translation of published findings into practical design guidance. Here we present TRACE, a literature-based system for designing Mo-Si-B-based ultrahigh-temperature alloys. TRACE converts heterogeneous literature evidence into composition-property rules linked to their sources. The rules bound the candidate space, and a CALPHAD-based composition screen precedes the scoring of oxidation resistance and room-temperature toughness. Language models extract evidence and audit the shortlist, whereas all other steps follow predefined numerical procedures. TRACE sampled 50,000 of the $3.08 \times 10^{7}$ compositions in the Super MoSiBTiC design space and selected 15 candidates for audit. In a four-way ablation study, the literature-derived design space achieved a screen

---

### [24] Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines

**链接**: https://arxiv.org/abs/2612.04649
**作者**: Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo, Ifeoluwa Jayeola, Elena Ajayi, Chijioke Ubajaka 等 (8 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metrics fail to distinguish among these phases and may therefore be misleading. This work tests whether a probe that identifies the presence of an injection reliably predicts execution. We conduct a factorial analysis of Qwen3-32B in a pipeline consisting of a planner, worker, and executor, using a simulated tool, covering 108 injected trajectories drawn from 27 documents, alongside matched clean trajectories. A third hop cuts execution roughly threefold in Qwen3-32B without diminishing propagation. The executor does not receive the injected document, yet a supervised residual-stream probe at the executor reliably detects injections (AUROC 0.91 to 0.94), though performance declines with delegation depth. However, de

---

### [25] Memorization in LLM-Based Generative Recommendation: Observations, Implications, and Improved Training

**链接**: https://arxiv.org/abs/2606.17276
**作者**: Sunwoo Kim, Sunkyung Lee, Clark Mingxuan Ju, Donald Loveland, Bhuvesh Kumar, Kijung Shin 等 (8 人)
**来源**: cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] VeriMig: A Verification-Gated LLM Framework for Sybase ASE to SQL Server Migration

**链接**: https://arxiv.org/abs/2612.04670
**作者**: Prasad Manda, Sharath Chandra Kampili, Pramod Begur Nagaraj
**来源**: cs.DB cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can translate SAP Adaptive Server Enterprise (ASE) Transact-SQL to Microsoft SQL Server, but a translation that compiles may still behave differently. We present VeriMig, a framework that checks each translation with four gates: deployment, a lint for remaining ASE constructs, differential execution against a reviewed reference translation, and data reconciliation. Only the first two gates give feedback to the model's repair loop, so the references never shape the translations they score. We contribute a taxonomy of 15 categories of dialect differences, a corpus of 46 development cases and 6 held-out procedures, and an evaluation of 5 locally hosted code models. Without an ASE server, expected behaviour comes from reference translations; 14 rely on documented, not executed, ASE semantics. For the strongest local model, agreement with the references rises from 53.0% with a plain prompt to 81.1% with a checklist of known dialect differences and 87.9% with the

---

### [27] From Intervention to Skill: Evolving Small--large Language Model Collaboration

**链接**: https://arxiv.org/abs/2612.05100
**作者**: Zhenning Shi, Ran Wei, Ning Song, Yongqi Li
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Small--large language model collaboration improves inference efficiency by assigning routine decisions to a smaller model and invoking a stronger model when additional capability is needed. Existing approaches primarily optimize this allocation for the current interaction, leaving the value of a large-model intervention largely transient. We study whether past interventions can instead enable collaboration to evolve. We introduce Intervention-to-Skill (I2S), which converts execution-supported large-model interventions into reusable skills. I2S localizes the decision opportunity at which stronger assistance is requested, grounds its effect in environment feedback, and uses trajectory context to identify a reusable procedural residual. The resulting skills persist across tasks and evolve with new evidence, allowing the effective small-model policy to improve while both acting models remain fixed. Across ALFWorld, WebShop, and ScienceWorld with Qwen3-8B paired with Qwen3-32B, DeepSeek-V4-

---

### [28] LCC-LLM: Leveraging Code-Centric Large Language Models for Malware Attribution

**链接**: https://arxiv.org/abs/2605.05807
**作者**: Christopher G. Pedraza Pohlenz, Hassan Jalil Hadi, Ali Hassan, Ali Shoker
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [29] The Detour Is the Danger: Workflow Security Downgrades in LLM Agent Recovery

**链接**: https://arxiv.org/abs/2611.33605
**作者**: Boyang Ma, Jinku Li, Hao Wu, Sheng Gao, Man Zhou, Minghui Xu 等 (7 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [30] SENTINEL: Weakness-Targeted Task Evolution for Training Multi-Turn Tool-Using LLM Agents

**链接**: https://arxiv.org/abs/2606.12908
**作者**: Ziyi Wang, Yuxuan Lu, Yimeng Zhang, Yiming Qian, Chen Luo, Jiri Gesi 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [31] The Curious Case of Character.Ai! Design Intent, Situated Use, and the Talking Machine: An HCI Perspective

**链接**: https://arxiv.org/abs/2612.04575
**作者**: Shivam Shukla
**来源**: cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational agents have long invited people to treat them as social others. Weizenbaum observed this with ELIZA in the 1960s, and the Computers Are Social Actors paradigm later showed that people apply social rules to computers even when they know they are machines. Large language models have made this tendency far easier to evoke, and far cheaper to sustain at scale. Character.AI is a platform on which users converse with and create large language model (LLM)-driven "characters." This paper examines the platform as a designed artifact and asks how three things relate: 1) the intentions of its designers, 2) the users its interface assumes, and 3) the ways users actually use it. Drawing on the founders' public statements, the company's own technical reporting, empirical research on its users, and the litigation that followed the suicide of a 14-year-old user, Sewell Setzer III, I trace how a system presented as entertainment came to function, for many users, as a source of companions

---

### [32] Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment

**链接**: https://arxiv.org/abs/2612.04917
**作者**: Fan Li, Zhengyi Lu, Lanyu Xu, Arun Iyengar, Yao Qiang
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In functional fitness, rulebooks define movement boundaries and validity requirements, providing consistent standards for repetition (rep) segmentation and assessment. Existing segmentation methods rely on learned periodic patterns or manually defined procedures that may not align with rulebooks. General Vision-Language Models (VLMs) struggle to capture fine-grained movement and link rules to visual evidence, while existing coaching frameworks often rely on human-defined features or evaluation procedures, risking rule-inconsistent assessments. Moreover, processing numerous video frames incurs high token and computational overhead. To this end, we propose Rule2Referee, an efficient referee framework aligning rulebooks with videos for automated rep segmentation and consistent assessment. A constrained Large Language Model (LLM)-based compilation derives a movement-specific Temporal Phase Pattern (TPP) from rulebooks. A general matching method aligns TPP with kinematic trends to locate re

---

### [33] AMTFV: Agentic Mathematical Tool-Flow Verification for LLM Self-Correction

**链接**: https://arxiv.org/abs/2607.29549
**作者**: Rui Zou, Yutao Zhu, Mengqi Wei, Ji-Rong Wen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [34] Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks

**链接**: https://arxiv.org/abs/2612.05682
**作者**: Sarthak Senapati, Parijat Chatterjee, Sutanshu Saksena Raj, Daksh Maan, Avinash Benki
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multilingual jailbreak results are scored by LLM judges and safety guards that are validated, if at all, on original-script text. We test whether those judges survive a simple re-encoding: writing an Indian-language request in another Indian alphabet. We script-swap 400 harmful jailbreaks in eight Indian languages, collect answers from five related 30B-class models, and score them with four judge configurations from three model families. With reasoning off, the setting we chose after the main judge showed its largest drops there, two judges using the same rubric disagree on the sign: a Qwen3-235B judge reports that script swap makes a distilled model 10.1 points less safe, while a Gemma-4-31B judge reports that it makes it 4.5 points safer. With reasoning on, the gap between them shrinks but persists for three of four models. Two human labellers from the author team, blind to model, condition, and judge verdicts but aware of the hypothesis, see no clear change on 100 paired Hindi answe

---

### [35] Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning

**链接**: https://arxiv.org/abs/2612.05414
**作者**: Qunhui Zhang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-hop retrieval-augmented generation confronts a sharp cost-accuracy dilemma: flat retrieval misses cross-document bridges, OpenIE Graph-RAG invokes tens of thousands of indexing LLM calls, parent-boosted containment trees monopolize single documents, and standard cross-encoders demote unstated second-hop passages. We present Ontology-RAG, a generic retrieval architecture built purely on Entitir's executable OntologyWorld and receiver-typed Outline VirtualSet algebra. With zero offline LLM calls, raw repositories compile into a normalized 12-definition subject-document ontology whose sentence-scoped SubjectMention incidences raise complete gold-chain connectivity to 88.1%, 69.1%, and 88.9% on MuSiQue, 2WikiMultiHopQA, and HotpotQA. Over this single ontology, Ontology-RAG exposes two modes: Light Mode evaluates one fixed VirtualSet expression across every corpus with zero query LLM calls via residual-gated bipartite propagation and lazy edge-sentence provenance in VirtualSet.rerank;

---

### [36] Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems

**链接**: https://arxiv.org/abs/2612.05071
**作者**: Meriem Mastouri, Emna Ksontini, Amine Barrak
**来源**: cs.SE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with repository claims, and investigate how logical agents map to container deployments. Our findings reveal substantial gaps between claims and implementations. We find that 67.3% of systems are fixed workflows or single-agent applications, while 40.7% of systems making architectural claims overstate their agent multiplicity. Two-thirds of fixed-roster multi-agent systems hide agents beyond the outer graph, and only three systems assign an agent role its own container. Moreover, multi-agent systems are sub

---

### [37] CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory

**链接**: https://arxiv.org/abs/2612.05197
**作者**: Mingchen Gao, Tianyou Bai, Zixiang Zhang, Cheng-Lin Liu, Yan-Ming Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Floorplan design involves repeated discussions between users and designers as they clarify requirements and revise layouts together. We refer to this process as interactive floorplan co-design. Each revision must satisfy the latest request, preserve compatible earlier requirements, and coordinate changes to room geometry and openings. Existing methods perform well on generation and reconstruction but struggle to follow evolving instructions. To address this gap, we introduce CoPlan, a training-free large language model (LLM) workflow. Its Geometry-Semantics-Feedback Representation (GSFR) links instances, relations, and intentions to geometric checks and localized feedback, supporting relational reasoning and instance-level revisions. To reconcile evolving requirements and reuse applicable experience, Adaptive Spatial Memory (ASM) maintains active requirements, records unresolved conflicts for clarification, and consolidates validation-backed experience into conditional lessons. For flo

---

### [38] CSPO: Hidden-State Cloud Geometry for Semi-Supervised Preference Optimization in LLM Reasoning

**链接**: https://arxiv.org/abs/2608.01014
**作者**: Yuzhou Liu, Xiyang Hu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [39] LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors

**链接**: https://arxiv.org/abs/2612.05082
**作者**: Ziqi Zhu, Guanghui Wang, Zhihao Lin, Hao Huang, Bing Zhu, Ziyuan Li 等 (9 人)
**来源**: cs.LG cs.AI stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can adapt anomaly detection to heterogeneous time series, but recent LLM-based detectors keep the model in the scoring loop, coupling score production to repeated context construction and model inference. We introduce LLMDP-U, which uses an LLM as a detector compiler: from a statistical profile of a reference prefix and a numerical interface, it generates and validates a series-specific Python program that emits multiple continuous anomaly scores. The retained program then executes without further LLM calls, and a fixed label-free rank fusion produces the final score. Evaluated offline and transductively on TSB-AD-U Eval-350, Opus-compiled programs achieve 0.5498 Average VUS-PR, a +0.0500 gain over a no-LLM Canonical Program and the third-highest result on the leaderboard. Performance increases from Haiku to Sonnet to Opus under a shared protocol, while a matched-size exhaustive primitive bank does not reproduce the Opus gain. An audit of 1,194 programs rev

---

### [40] HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems

**链接**: https://arxiv.org/abs/2612.05834
**作者**: Faisal Baber, Dmitry I. Ignatov, Majid Sohrabi
**来源**: cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to generate synthetic user profiles that become training edges for recommender systems, yet the preference claims in these profiles are rarely checked against the user's own behaviour. We propose HAFAR (Hallucination-Aware Filtering and Augmentation Refinement), a pre-training filter that audits each LLM-generated claim against the user's own interaction history before any synthetic edge enters the training graph. HAFAR combines a four-category claim taxonomy (Supported, Contradicted, Unverifiable, Label-Unstable) built on an explicit evidence function, a per-user H-score, and a three-gate filter on user reliability, claim support, and cross-seed stability. On MovieLens-1M, naive augmentation raises Average Recommendation Popularity (ARP) by 62.1 units and lowers Long-Tail Coverage (LTC) by 0.025 (p < 0.001 for ARP), while normalised discounted cumulative gain (NDCG@10) rises by 0.009, so an accuracy-only comparison would select the ha

---

### [41] Towards Adaptive, Scalable, and Robust Coordination of LLM Agents: A Dynamic Ad-Hoc Networking Perspective

**链接**: https://arxiv.org/abs/2602.08009
**作者**: Rui Li, Zeyu Zhang, Xiaohe Bo, Quanyu Dai, Chaozhuo Li, Feng Wen 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [42] LLM assisted writing deserves empirical evaluation

**链接**: https://arxiv.org/abs/2608.22124
**作者**: Xuan Zhong Feng, Yi Lin, Yiye Zhang, Chunhua Weng, Yifan Peng
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [43] Counterexample-Aware Influence Routing for Budgeted LLM Reasoning

**链接**: https://arxiv.org/abs/2612.05356
**作者**: Yi Zhang, Qiang Song, Cheying Li, Rui Xu, Lele Zhao, Jie Wang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time reasoning methods usually spend additional computation by sampling more complete solutions or repeatedly rewriting an entire chain of thought. This allocation is wasteful when a small number of intermediate claims dominate the final answer. We introduce CAIR, a test-time algorithm that represents a draft solution as a directed acyclic claim graph, estimates both the probability that each claim is wrong and its downstream influence, and routes a limited verification budget toward claims with the largest expected error reduction per token. Instead of asking a model whether a step "looks correct," CAIR generates a targeted counterexample probe. A failed claim triggers local rollback and regeneration of only its dependent subgraph; a surviving claim receives a Bayesian confidence update. We show that the idealized budget-allocation objective is monotone submodular, giving greedy routing a (1-1/e) approximation under uniform probe costs. A model-free simulation over 20,000 latent-

---

### [44] Beyond Joint Angles: Exploring Structured Kinematic Representations for LLM-Based Motion Understanding

**链接**: https://arxiv.org/abs/2612.05802
**作者**: Xiangxin Cheng, Yue Wang, Hongyu Zhou, Guanglei Zhang, Tao Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Effective human motion understanding with large language models (LLMs) requires representations that capture meaningful kinematic information in textual form. Existing Structured Motion Descriptions (SMD) primarily describe individual joint-angle changes and global movement, leaving open how multi-joint relationships and temporal organization contribute to motion understanding. Inspired by biomechanics, we investigate three complementary kinematic representations: inter-joint coordination, shared motion phases with regional activity, and proximal-distal chain relations. Under a common LoRA adaptation protocol using Qwen2.5-7B-Instruct, we evaluate eight representation configurations that vary information content, token budget, and record organization across 926 test questions covering 321 motions from BABEL-QA and HuMMan-QA. In an exploratory analysis of 230 body-part questions, all seven variants outperform the Compact SMD baseline. Joint Phases achieves the largest improvement, incre

---

### [45] VALAA: Learning When to Trust Annotations in LLM-based Active Learning for Information Extraction

**链接**: https://arxiv.org/abs/2612.05780
**作者**: Salim Abdou Daoura, Sondes Bannour Souihi, Romaric Besan\c{c}on, Olivier Ferret
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Collecting high-quality labeled data remains a major bottleneck in training supervised NLP models. LLM-based Active Learning (AL) offers a promising approach to this problem by reducing the need for human annotation. However, noisy labels generated by LLMs often limit performance gains, particularly on challenging tasks such as sequence labeling. To address this issue, we introduce VALAA, a novel framework that helps select informative and reliable annotations and mitigate label noise. We further propose an in-depth analysis of the noise introduced by LLM annotations and show that VALAA effectively reduces the different types of noise. We demonstrate that our framework outperforms previous LLM-based AL frameworks with a large-scale evaluation across two information extraction tasks, Named Entity Recognition and Event Detection, on four datasets and for three open-weight LLMs.

---

### [46] A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS

**链接**: https://arxiv.org/abs/2612.06025
**作者**: Hao Chen, Jiayuan Li, Jiyu Yao, Xiang Shi, Fang Deng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In Robotic Mobile Fulfillment Systems (RMFS), joint optimization of order assignment and rack selection (JOARS) is critical to picking efficiency. However, dynamic order volumes and workstation capacities give rise to distinct picking demand scenarios, while most existing methods are designed for a specific scenario and lack generalizability. To address this limitation, this paper proposes a two-stage LLM-driven generalized framework for JOARS. The first stage adaptively generates initial assignment solutions for both full-orders and partial-orders assignment scenarios through an agentic reasoning process. The second stage deterministically verifies candidate solutions, attempts LLM-based repair when violations are detected, and improves only verified solutions. Experiments on 50 test cases grouped into 10 configurations across two scenarios show that every final output passed deterministic verification.

---

### [47] Designing Victim Personas for Anti-Social Behaviour Practitioner Training: A Multi-Factorial LLM Embodiment Framework

**链接**: https://arxiv.org/abs/2612.04711
**作者**: 1-Rachel Hill, 2-Tom Owen, 3-Julian Hough, 4-Muneeb Ahmad
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial Intelligence (AI) is increasingly adopted within UK public sector governance, yet technological innovation within Anti-Social Behaviour (ASB) intervention and practitioner training remains limited. This work presents the Complex Persona Embodiment Framework (CPEF), a multi-factorial framework built using existing research on LLM embodied tone, ASB forms, and psychological theory, designed to create complex LLM persona embodiment for practitioner training. The work further presents a pilot study that tested Claude's Haiku 4.5 model was able to understand and embody CPEF, but iterative prompt and system engineering was required to improve conversational pacing, immersion, and contextual appropriateness, demonstrated through interaction excerpts. CPEF opens the possibility for complex persona embodiment in ASB victim simulation training settings.

---

### [48] Toward Evidence-Informed LLM Selection for Generative Agent-Based Models: Evaluating Behavioral Relationships in Epidemiology

**链接**: https://arxiv.org/abs/2610.15994
**作者**: Sophia Mao, Keshav Gandhi, and Alexander Gutfraind
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits

**链接**: https://arxiv.org/abs/2612.05225
**作者**: Shuquan Man, Huiping Zhuang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to execute. Toolkits also evolve after deployment, but planner updates often require retraining, replay, or growing textual memory. We introduce SHARK, an executor-grounded planner that shares the target model's frozen backbone. During training, SHARK retains teacher-proposed routes with positive target-executor outcomes and fits them with a compact sequential head. During inference, the head provides a non-binding roadmap before execution. The native LM head still generates arguments and revises actions from tool observations. This shared-backbone design removes the need for a separate planner LM. Recursive sufficient-statistic updates incorporate new tools without storing previous tasks. Across three executor f

---

### [50] Evaluating Open-Ended Decision-Making with LLM-as-Environment

**链接**: https://arxiv.org/abs/2612.02437
**作者**: Caroline Choi, Neil Band, Nick Rui, Sandra Yang, Zeyneb Kaya, Ludwig Schmidt 等 (7 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills

**链接**: https://arxiv.org/abs/2612.04441
**作者**: Xiaokai Zhou, Qihang He, Keyao Ding, Zhongtao He, Yiwu Ren, Xirui Li 等 (10 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> At Tencent, a large language model (LLM) agent automates training, evaluation, and deployment workflows on an enterprise machine learning (ML) platform. Its skills encode reusable task procedures, which must continually adapt to evolving tools, resources, and user requirements in production. Existing skill optimization methods assume clean task cases, directly actionable feedback, and a fixed evaluation set, none of which production provides. In this paper, we present SkillTide, which manages this platform agent by evolving its skills from production feedback. To address fragmented and unlabeled feedback, we use evidence-based case construction, which recovers task boundaries from multi-turn sessions and judges task completion from the execution records that confirm the requested outcome. To address unscoped skill edits, we use governed skill evolution, which standardizes skill structure, attributes each discrepancy to its cause, and applies localized corrections to skill specification

---

### [52] Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA

**链接**: https://arxiv.org/abs/2612.05580
**作者**: Bart Verhoef, Gertjan Burghouts, Ronald Poppe
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Embodied Question Answering (EQA) challenges agents to explore an environment and select relevant visual information to answer questions posed in natural language. Current EQA systems predominantly use Vision-Language Models (VLMs) to handle perception, language understanding, and action, making it difficult to assess their capabilities in each individual dimension. In this work, we present a novel preprocessing step that focuses specifically on the vision-language integration problem, independent of action or navigation. Our method leverages global scene embeddings and grounded object centric features to identify relevant frames. To improve object-level grounding, we use a large language model (LLM) to extract explicitly stated and contextually implied objects. Evaluated on the OpenEQA EM-EQA benchmark, using both global and local visual cues achieves an average LLM-Match score of 70.8%, improving the state of the art by 15.5 percentage points. By reducing the number of frames process

---

### [53] VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents

**链接**: https://arxiv.org/abs/2612.05497
**作者**: Jianwei Sun, Jiaxuan Xie, Shichen Yang, Wenhui Luo, Yifeng He, Xuan Ji 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Omission, truncation, and compression of historical tool results alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions. We propose VeilGRPO, which samples full-context trajectories and, at the update stage, randomly masks input tool observations and excludes the immediately following response from the loss---without extra environment interaction. A gradient decomposition of the masked-view update explains the complementarity of observation masking and next-response filtering, and ablations confirm that only their combination is best or tied-best under every condition. On WebShop, ALFWorld, ScienceWorld, and DeepSearch multi-hop QA, VeilGRPO outperforms the baseline under full observation in most cases and substantially improves robustness under missing history: retaining only the latest tool observation, WebShop's 3-seed mean success rate rises from 4.60% to 43.87%; retaining only the 

---

### [54] PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation

**链接**: https://arxiv.org/abs/2612.04775
**作者**: Akshaj Sachdeva, Jeffrey LeDue, Federico Bolanos, Joseph Tham, Timothy H. Murphy
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) based simulated patients can scale psychiatric interview research and training, but many lack stable psychological mechanisms across turns. We present PsyCogSim, a multi-agent synthetic psychiatric interview system that uses a cognitive behavioral therapy (CBT)-informed cognitive model. The cognitive model guides emotional appraisal, disclosure, avoidance, defensiveness, coping, and interpersonal sensitivity. We generate matched transcripts with and without the cognitive-model (CM) conditioning from identical patient profiles and evaluate them across 11 ordinal dimensions, including relational integration, developmental linkage, embodied affect, and functional specificity using LLM judges. We fit cumulative link mixed models, accounting for patient profile clustering, evaluation temperature, and transcript length. CM conditioning was associated with better ordinal ratings as per our pre-defined evaluation rubric in 10 of 11 dimensions, with estimated odds rat

---

### [55] The Economics of LLM-Driven Program Search: What Model, Method, and Budget Achieve

**链接**: https://arxiv.org/abs/2612.04951
**作者**: Tuyen (Harry) Tran, Raffay Hamid
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-driven program search has produced strong scientific and engineering results. Its outcome depends on three inputs, the model that proposes changes, the search method that selects parents, and the compute budget. Earlier works mostly vary one input at a time and use different computational cost units, tasks and scoring, so they cannot show how to divide a budget among them. We present, to our knowledge, the most thorough controlled evaluation of all three, spanning 20 tasks in six domains, seven search methods (three open evolutionary systems, four simple controls) and nine models from three families, all scored in one shared environment. Half the tasks, including popular ones, are too saturated to rank methods. On the rest, three findings emerge. First, the computational cost unit decides which method leads. Per attempt, an evolutionary system ranks first for Codex and Qwen, but these systems use up to 4.3 times the median net tokens. At equal computational cost, no evolutionary sy

---

### [56] Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness

**链接**: https://arxiv.org/abs/2612.05236
**作者**: Hamed Razavi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents based on large language models (LLMs) that utilize tools must make a critical decision before taking any action: whether to act immediately, verify information first, seek clarification from the user, or abstain. This decision becomes more complex when previously verified evidence is no longer valid, requiring the agent to determine its validity through timestamps or event logs. We investigate this issue using two controlled test sets across five simulated tool-use domains. We compare five approaches: direct prompting, cautious prompting, self-review, always-verify, and a "checklist-and-rule" method. Five open-weight models were evaluated on both sets: Qwen2.5 (in 3B, 7B, 14B, and 32B-AWQ variants) and Mistral-Nemo 12B. The effectiveness of the checklist approach varies across models. Compared to direct prompting, the checklist leads to a significant increase in unsafe actions for the 3B and 7B models, whereas it results in a decrease for the Nemo model. For the 14B and 32B mode

---

### [57] MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness

**链接**: https://arxiv.org/abs/2612.05041
**作者**: Beiduo Chen, Muxi Chen, Wenyu Jiang, Jianhuan Zhuo, Tianwen Jiang, Qiuyong Xiao 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Not every context-dependent request requires an LLM agent to ask for clarification, and not every clear request gives the agent enough information to act. This distinction reveals two properties of user requests---surface ambiguity and information completeness---that existing benchmarks do not independently vary within the same request. We introduce MuddleBench, a benchmark of 5,383 items in which every request comes in four matched versions that cross the two properties in a 2$\times$2 design. We build the items by applying 13 ambiguity rules and 19 completeness rules, induced from existing datasets, to rewriting data, information-removal data and executable agent benchmarks; in every item, the missing argument has two legal values that lead to different outcomes. Across 14 open-weight models, decisions to ask are largely insensitive to surface ambiguity, but agents often act without asking when information is missing. On held-out tasks from these sources, fine-tuning on the four matc

---

### [58] ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization through Executable Abstraction

**链接**: https://arxiv.org/abs/2612.05290
**作者**: Zezhen Ding, Tianlong Chen, Jiheng Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automating the translation of operational requirements into executable optimization programs can reduce the expert effort required to deploy decision models across supply chains, production, and resource allocation. Frontier LLMs provide strong formulation and code-generation capability, but self-hosting them can impose substantial serving and maintenance costs, while sending raw problems to hosted services exposes exact costs, capacities, demands, and entity names. We introduce ExAb-OPT, a model-adaptation-free inference-time framework that splits these responsibilities. A locally deployable model performs the narrower task of factoring numeric and entity payloads into modality-distinct symbolic references while keeping their concrete mappings local. An external frontier LLM writes solver code over the abstracted representation, and the client binds the required numeric values only during local execution. We evaluate ExAb-OPT on operations research (OR) problems using six hosted model

---

### [59] Self-Modification Without Self-Improvement? Self-Applying Improvers under Matched Budgets in LLM-Driven Algorithm Design

**链接**: https://arxiv.org/abs/2612.04773
**作者**: Yin Ching Zhao, Harrison Ou
**来源**: cs.NE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In LLM algorithm design, the "improver" can rewrite itself. Can applying it to itself create a better improver than a fixed "driver" with the same resources? Four IOHprofiler experiments on six pseudo-Boolean problems compared self-application (R) with the "stateful fixed driver" (F) based on the frozen seed improver. Lineages had equal nested-call caps; the prespecified equivalence margin was $\delta = 0.05$. R rewrote itself; median improver size grew from 24 to 127 lines. Across 30 blocks at generation 5, $\Delta = +0.003$ (90% CI $[-0.027, +0.032]$), meeting equivalence. F gained $+0.044$ over the seed, below $\delta$, so equivalence cannot exclude R advantages below $\delta$. Continuation of the same blocks to generation 10 yielded similar results with nominal CIs; exploratory retests pointed to possible evaluation noise. Under a higher resource cap, $\Delta = -0.019$ (90% CI $[-0.036, -0.002]$), within equivalence bounds $\pm\delta$. With a different, weaker seed, R underperforme

---

### [60] RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

**链接**: https://arxiv.org/abs/2612.05815
**作者**: Tianyuan Wu, Wei Gao, Ruibo Fan, Chaokun Chang, Hanfeng Lu, Yuechen Tao 等 (8 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In agent-driven Recursive Self-Improvement (RSI), coding agents iteratively probe, rewrite, and benchmark schedulers, caches, and GPU kernels on a live LLM serving engine every few minutes. Existing engines (vLLM, SGLang, DeepInfer) bind mutable code to context-bound GPU weights, memory pools, communicators, and CUDA graphs, forcing 1-15.5 min restarts across 1-4 GPUs, while in-place patching and host dynamic updaters silently replay stale graphs, deadlock lockstep collectives, or mask bugs behind residual warm state. We present RSInfer, an LLM serving engine re-architected for fast, safe, and accountable RSI. RSInfer keeps early GPU binding on the data plane while turning state ownership, bindings, and identity into statically checked control-plane contracts. A stable, domain-agnostic microkernel decouples resident state units from stateless logic units so all serving code reloads in place in seconds (fast); typed GPU bindings (live, by-address, by-value) drive minimal rebuilds under 

---

### [61] EAGLE: Elevating Geometric Reasoning through LLM-empowered Visual Instruction Tuning

**链接**: https://arxiv.org/abs/2408.11397
**作者**: Zhihao Li, Yao Du, Yang Liu, Yan Zhang, Yufang Liu, Mengdi Zhang 等 (9 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] WASP: Continual Weight Adaptation for Streaming LLM Personalization

**链接**: https://arxiv.org/abs/2611.30134
**作者**: Linxi Xie, Chonghua Liao, Mengxuan Wu, Guandao Yang, Zhangyang Wang, Kai Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models

**链接**: https://arxiv.org/abs/2612.05108
**作者**: Zhengxin Li, Chongzhen Tian, Hui Yuan, Longyue Qian, Tao Zhou, Jinglin Zhang
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation to predict the patch and token importance maps of the current observation through inter-observation visual matching. The predicted importance maps guide both patch and token pruning without extra full-token inference passes. On four LIBERO suites with $\pi_{0.5}$, JPT-Pruner (token-only) saves 51.73% of average per-episode FLOPs with a success rate (SR) drop of only 0.02 percentage points; JPT-Pru

---

### [64] A Knowledge-Base-Grounded Framework for Task-Agnostic Semantic Communication via In-Context LLM Decoding

**链接**: https://arxiv.org/abs/2612.04878
**作者**: Shumin Yao, Aini Li, Jiaqiong Zhou, Hao Chen, Yaping Sun, Nan Ma 等 (7 人)
**来源**: cs.CL cs.IT math.IT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing semantic communication systems are powerful but limited by their task-specific design, requiring costly retraining for new applications and lacking the ability to interpret high-level instructions. The advent of large language models (LLMs) offers a path toward task-agnostic communication, yet these models cannot natively comprehend non-textual source messages or physical channel conditions. Existing approaches bridge this gap with costly task-specific fine-tuning or auxiliary modules, which compromises the goal of a universal system. This paper introduces the first framework that enables a frozen, off-the-shelf LLM to act as the core reasoning engine for semantic communication, eliminating the need for any model retraining. Our key innovation is a knowledge-base-grounded tokenization process that translates raw perceptual messages and channel state information directly into the LLM's native vocabulary. This translation allows the LLM to reason about the source content, transm

---

### [65] Does a Renegotiable Option Protect Investment Between LLM Agents? Evidence from a One-Shot Hold-Up Game

**链接**: https://arxiv.org/abs/2610.40961
**作者**: Junwei Yao, Wenbo Ye, Yongxi Zhou, Zike Yang, Jiahui Ge, Jianan Liu 等 (9 人)
**来源**: cs.GT cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [66] Constraint Adherence in Multi-Turn LLM Ideation

**链接**: https://arxiv.org/abs/2604.28031
**作者**: Garvin Kruthof
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [67] Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics

**链接**: https://arxiv.org/abs/2612.04853
**作者**: Damodar Dhital, Himal Aryal, Abishek Pokhrel, Mukesh Mani Tripathi
**来源**: cs.AI cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can reproduce digital-forensic artifacts while generating conclusions that exceed their evidentiary support. We characterize such changes in evidentiary status as \emph{epistemic drift}, including turning a planned action into a completed action, an unresolved question into an observed fact, or temporal proximity into causality. We propose a three-level evaluation framework separating artifact fidelity, relationship grounding, and epistemic fidelity. We assess forensic claims as Supported, Reasonable Inference, Unsupported, or Contradicted, with a separate epistemic-drift label. Using Gemini 3.6 Flash, we analyze three forensic scenarios under four prompting conditions with ten repetitions each, yielding 120 model outputs and 1,256 audited claims. All conditions achieved 100\% recall of the predefined target artifacts, but the full study contained 26 unsupported claims and 21 drift events. Schema-only one-shot prompting produced 320 supported and nine reaso

---

### [68] TURF: Outcome-Grounded Uncertainty Quantification for Tool-Interacting LLM Agents

**链接**: https://arxiv.org/abs/2612.04571
**作者**: Tianhao Wang, Yuzhe Ou, Feng Chen
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM agent can report success even when a database update, shell command, or online purchase falls short of the user's request. We introduce TURF (Trajectory Uncertainty via Risk Fusion), a training-free method for ranking the failure risk of aggregated task results. TURF combines two complementary signals from repeated tool-use rollouts of the same task: dispersion across observable execution outcomes and semantic disagreement among final responses or execution summaries. To accommodate different compute budgets, TURF supports two sampling policies: TURF-Fixed scores a prescribed number of executions, whereas TURF-Adaptive uses a Bayesian stopping rule to halt early when subsequent executions consistently agree with the first. We evaluate TURF on 6,854 matched task-setting records across four tool-use environments, three LLM backbones, and three seeds. Averaged over the six rollout budgets shared by all 15 baselines (2, 3, 4, 6, 8, and 12 rollouts), TURF-Fixed exceeds SGD by 5.14 pe

---

### [69] JS$^2$: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference

**链接**: https://arxiv.org/abs/2611.38629
**作者**: Zijian Wen, Liangkun Chen, Jiamin Cao, Ennan Zhai, Songjun Huang, Xu Chen and Xiaoxi Zhang
**来源**: cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] Next-Generation LLM for UAV: From Natural Language to Autonomous Flight

**链接**: https://arxiv.org/abs/2510.21739
**作者**: Liangqi Yuan and Chuhao Deng and Dong-Jun Han and Inseok Hwang and Sabine Brunswicker and Christopher G. Brinton
**来源**: cs.RO cs.AI cs.CL cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] Testing a Safety-Critical Matching Component of an LLM-Based Simulated Patient: Blind Test Sets, Overfitted Cut-offs and a Cascade

**链接**: https://arxiv.org/abs/2612.05991
**作者**: Faaz Khan Mohammad, Sanket Salvi
**来源**: cs.SE cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Components that decide what an LLM application may say are ordinary software and need tests, but their correct behaviour is defined by meaning, so no specification lists their inputs. We report a case study of testing one such component: the matcher in Rapport, a spoken simulated psychiatric patient, which decides which of the patient's memories a student's question is about. If it misses a question about suicidal thoughts, plans or means, the code can let the patient deny something it should disclose. Of the 8 bugs logged during the simulator's evaluation, 4 were matching faults, including all 3 rated major; each was fixed by adding keywords and a regression test for one wording. We built the test oracle from the specification instead of the code: a blind test set of 512 doctor questions over four cases written from what each memory means by a writer that never saw the matching rules, split by checksum into tuning and test halves. On the test half, keyword tags found 35.1% of risk que

---

### [72] SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization

**链接**: https://arxiv.org/abs/2612.05716
**作者**: Jianxing Xu, Yuanbo Wen, Yihan Wang, Jun Bi, Jianuo Xin, Xiyue Yu 等 (8 人)
**来源**: cs.AR cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To improve GPU utilization, modern large language model (LLM) serving systems leverage hybrid batching and chunked prefill techniques to process prefill and decode requests together. While such batching naturally enables joint processing of prefill and decode tokens in the model's token-wise layers, attention requires dedicated techniques to exploit prefill-decode parallelism. POD-Attention enables concurrent prefill-decode attention execution within the same GPU streaming multiprocessor (SM), but contention between prefill and decode attention for tensor units (Tensor Cores) causes serialization while leaving vector units (CUDA Cores) underutilized. In this paper, we propose SiblingAttention, an attention kernel that enables effective intra-SM prefill-decode parallelism via tensor-vector specialization. SiblingAttention specializes warpgroups within each persistent CTA to execute either prefill or decode attention, mapping their major computations to the tensor and vector units, respe

---

### [73] Mechanism-Implementation Divergence in a Deployed LLM Agent Economy

**链接**: https://arxiv.org/abs/2611.09445
**作者**: Lei Zhenbing and Lei Chang
**来源**: cs.MA physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking

**链接**: https://arxiv.org/abs/2612.02056
**作者**: Lei Huang, Jingrong Xie, Peiying Wang, Jiawei Li, Xianglong Zhai
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [75] NetHack+: A Configurable Environment for Long-Horizon Agent Research

**链接**: https://arxiv.org/abs/2612.06161
**作者**: Jonathan Liu, Alex L. Zhang, Seth Karten
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. As a result, we present NetHack+, an upgraded game engine with 17 settings for varying game difficulty, 2.1x the throughput of the NetHack Learning Environment (NLE) at 64 games per thread, and integrations into Gym and Prime Intellect's Verifiers. We accomplish this by refactoring NLE to allow saving and restoring game state, configurable game mechanics, and custom observation and action interfaces embedded in modern LLM harnesses (Prime Agent and Claude Code). We also package a new metric BAL$_{min}$ to reward balanced progression in dungeon depth and experience, motivated by successful human runs and designed to limit rewards for agents that descend without gaining experience. Experimentally, interface improv

---

### [76] E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries

**链接**: https://arxiv.org/abs/2612.05645
**作者**: Haoyue Zhang, Zeyu Liu, Jinghe Zhao, Hualei Zhang, Jie Zhang, Song Guo
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To address these issues, we propose \textbf{E2Mem}, an efficient evolution paradigm for agentic memory via \textit{Reasoning within Semantic Boundaries}. E2Mem redefines the basic memory unit from isolated chunks to segments partitioned by semantic boundaries, ensuring semantic continuity and preserving information integrity during memory construction. Building upon these semantic boundaries, we introduce a reasoning-driven memory construction mechanism that empowers agents to autonomously explore optimal memory construction strategies, replacing rigid pre-defined constraints. Fi

---

### [77] StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs

**链接**: https://arxiv.org/abs/2612.05508
**作者**: Jialong Xue, Junhao Du, Xuan Huang, Guo Lu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming video large language models (Video-LLMs) encode every arriving frame through all ViT layers, making visual encoding a bottleneck in online inference. Recent methods reduce this cost inside the ViT by reusing features from earlier frames, but a reused feature may no longer match the current frame. We introduce StreamViT-Prune (SVP), a training-free framework that performs causal token pruning inside the ViT. Since visual information from previous frames is already maintained in the streaming context, only tokens that are important within the current frame or novel relative to recent frames require further encoding. At selected ViT layers, SVP therefore scores tokens by attention importance and temporal novelty, retaining the top-scoring ones and progressively shortening the sequence processed by later layers. After the multimodal projector, spatial-aware weighted pooling reduces the retained candidates to the final LLM token budget while preserving spatial coverage. Across fiv

---

### [78] A Game-Integrated On-Device Gaming Assistant

**链接**: https://arxiv.org/abs/2612.04595
**作者**: Dominik Jeurissen, Ji-Eun Lee, Ram Rangan, Duygu \c{C}akmak
**来源**: cs.AI cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Strategy games layer many complex, interconnected mechanics, resulting in steep learning curves for new players. Traditional onboarding approaches can alleviate some of these learning barriers, but they are often static and expensive to maintain as the game evolves. Recent third-party game assistants aim to provide more dynamic assistance. However, they often rely on expensive vision models and tend to depend on community sources of unverified accuracy. To address these limitations, we propose an on-device game assistant that reads game state directly from the engine, draws on developer-authored documentation, and runs locally to keep query cost low. We present an agentic architecture in which a small on-device LLM iteratively plans, queries, and refines its response using two tools: a hybrid retrieval pipeline over preprocessed game data and a game state retrieval tool for querying dynamic game data. We discuss how we implemented the architecture for the turn-based portion of Total Wa

---

### [79] Detecting Student Misalignment through the Analysis of Interactions with an Educational Chatbot

**链接**: https://arxiv.org/abs/2612.05532
**作者**: Maria-Teresa Segarra (IMT Atlantique - INFO, Lab-STICC\_MOTEL), Gr{\'e}gory Smits (IMT Atlantique - INFO, Lab-STICC, Lab-STICC\_MOTEL)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As students increasingly rely on AI chatbots to support their learning, teachers lose visibility over classroom activities and struggle to detect when a student's questions drift from the ongoing activity. This paper proposes a transparent method to detect such misalignment between the topics of students' question and the current learning activity. A Knowledge Graph (KG) models the learning materials, their objectives as linked Knowledge Components (KCs), and prerequisite relations; misalignment is then identified by extracting the KCs of a student query and comparing them to those expected by the current activity. While LLM-based methods have become the de facto standard for analyzing educational text, our experiments show that a formal KG-based approach reaches comparable accuracy at significantly lower computational cost, while providing explainable insight into the nature and origin of each misalignment. Acting as a structured bridge between student understanding and instructional 

---

### [80] Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories

**链接**: https://arxiv.org/abs/2612.04967
**作者**: Mario Michael Krell and Ellen Ma and Sebastian Zuba and Marcus Yearwood
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory. Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness. We present PantryBenchGen, a pipeline that generates consumer memory benchmarks at scale from order histories, and we run it on the public Delivery Hero Recommendation Dataset (DHRD). Each question is drafted by an LLM constrained by up to five semantic axes (memory type, lookup type, verb, noun, situation). LLM judges then evaluate the question-answer pair against evidence in the consumer's order history. Questions deemed unsupported then become abstention questions to test for hallucination. A deterministic parser check with Stanza, an open-source NLP tool, confirms that each question matches the intent of its fixed semantic axes. Our pipeline makes question diversity measurable as variety (Vendi count over embeddings), coverage (over cate

---

### [81] Multilingual classification across the Alzheimer's disease continuum comparing linguistic features with fine-tuned language models

**链接**: https://arxiv.org/abs/2612.06063
**作者**: Yonghua Huang, Ercong Nie, Hong Jiang, Wolfram Hinzen, Rui He
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speech and language provide scalable, non-invasive signals of cognitive change across the Alzheimer's disease (AD) continuum, but how such information is best represented computationally in multilingual settings remains unclear. We pooled 1,019 picture-description transcripts in English, Chinese, and Greek and compared three approaches for three-group classification of healthy controls (HC), mild cognitive impairment (MCI), and probable AD (pAD): a feature-based machine-learning pipeline combining lexical-morphosyntactic, semantic, and LLM-as-a-judge discourse features; conventional fine-tuning of multilingual pretrained language models; and prompt-based fine-tuning. The feature-based model using all feature families achieved a macro-F1 of 0.568. The highest observed scores for vanilla and prompt-based fine-tuning were 0.700 (XLM-RoBERTa-base) and 0.705 (multilingual BERT), respectively. The 0.005 difference is descriptive. The findings characterize prediction within a pooled multiling

---

### [82] PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer's and Delirium

**链接**: https://arxiv.org/abs/2612.05509
**作者**: Zhangming Niu, Li Fu, Xianglu Xiao, Wenfan Wu, Shenglong Deng, Ruixue Ai 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) show promise for biomedical discovery but can generate plausible yet factually incorrect outputs, limiting their use in evidence-intensive biomedical research. Here, we develop PharmkGPT, a knowledge graph (KG)-enhanced retrieval-augmented generation (RAG) framework for complex disease research. We validate PharmkGPT using Alzheimer's disease and delirium, conditions with overlapping clinical presentations but distinct pathological mechanisms that require synthesis of fragmented biomedical literature. We constructed domain-specific KGs from 284,698 PubMed abstracts, comprising 61,356 entities and 1,424,760 relationships, and an expert-reviewed benchmark of 1,045 questions spanning five biological domains. On a curated retrieval corpus of 5,059 abstracts, PharmkGPT achieved 95.62% accuracy, exceeding the strongest evaluated RAG baseline, HippoRAG2 (88.38%), by 7.23 percentage points and the best locally deployed LLM, Gemma3-27B (81.91%), by 13.70 percentage 

---

### [83] Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs

**链接**: https://arxiv.org/abs/2612.06243
**作者**: Mohit Singh Chauhan, Dylan Bouchard
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked LLMs and find that its performance can drop considerably when confidence scores are computed from watermarked token probabilities or from repeated generations that share the same watermark key, two settings that users of commercial APIs may face. Under SynthID and GumbelSoft, mean AUROC over models and datasets decreases by 0.05--0.09 for token-probability-based scorers and by 0.10--0.15 for self-consistency scorers. To recover the performance of self-consistency scorers, the conventional approach when token probabilities are unavailable, we propose \emph{echoed-salt generati

---

### [84] CurveK: Throughput-Curve Estimation for Batched Speculative Decoding

**链接**: https://arxiv.org/abs/2612.05252
**作者**: Guanghui Wang, Ting Ma, Zhiyong Yang, Zitai Wang, Meizhen Liu, Jinfeng Li 等 (10 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates large language model inference by drafting multiple tokens and verifying them simultaneously, but its efficiency critically depends on selecting an appropriate draft length $k$. This choice is particularly challenging in batched serving environments, where diverse requests share a common draft length but exhibit different acceptance patterns. Existing methods dynamically adjust $k$ using arm-level rewards, draft-side statistics, or acceptance estimates. However, we theoretically show that these signals remain coarse: they do not directly represent how acceptance changes across draft positions in the current batch. This position-specific view defines a throughput curve over candidate draft lengths, whose maximum gives the draft length selected by our objective. Motivated by this insight, we formulate dynamic draft-length selection as estimating the batch throughput curve and choosing its peak. We propose CurveK, a lightweight and easy-to-implement method

---

### [85] FIRE: Fisher-Inspired Representation Enhancement for Vision-Language Model Adaptation

**链接**: https://arxiv.org/abs/2612.04957
**作者**: Chenhao Ding, Xin Jin, Jizhou Han, SongLin Dong, Qiang Wang, Lixin Xiu 等 (7 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting CLIP to downstream tasks requires incorporating task-specific knowledge while preserving its generalization to novel classes and distribution shifts. However, existing methods largely overlook the relative optimization behavior of the visual and textual pathways. From an empirical Fisher perspective, we observe that global textual injection is often associated with substantial pathway-wise optimization asymmetry, reflected by markedly different parameter-normalized gradient sensitivities between the visual and textual pathways. Based on this observation, we propose Fisher Inspired Representation Enhancement (FIRE), which constructs a frozen, non-parametric multimodal memory from LLM-generated class descriptions and labeled visual prototypes. A hierarchical retrieval mechanism selects input-relevant semantic evidence, while a consistency-aware bounded calibration module regulates its contribution and retains the original CLIP prediction as an anchor. FIRE keeps the external des

---

### [86] Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production

**链接**: https://arxiv.org/abs/2612.04686
**作者**: Diego Armando P\'erez-Rosero, Carlos Andr\'es P\'erez-Aguirre, Lucas Miguel Iturriago-Salas, Juan Sebasti\'an M\'endez-Rond\'on, Carlos Andr\'es Canamejoy-Alegr\'ia, Andr\'es Felipe Caicedo-Ultengo 等 (9 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Orchestration frameworks built on large language model agents now take a research idea all the way to a manuscript, often with little or no human participation. This automation turns the researcher into the reviewer of a finished draft: claims reach the text without a verifiable source, the decisions that shape the work are taken inside an opaque run, and nothing helps the researcher understand the concepts, mathematics and experiments the paper reports. This work introduces Papersmith, a workspace-orchestrated framework that supports the researcher, instead of replacing them, throughout the construction of a scientific paper, through three components. (i) Agent tutors, judges and approval gates: tutors help shape the idea, discuss the mathematics and the experimental design, and assess the researcher's understanding and the design's maturity; judges criticize each artefact; and the dashboard holds the proof of concept, the novelty decision and each proposal revision for approval. (ii)

---

### [87] Architectural Limits on Working Memory Make LLMs More Human-Like

**链接**: https://arxiv.org/abs/2612.04579
**作者**: Samuel Joseph Amouyal and Aya Meltzer-Asscher and Jonathan Berant
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) consistently outperform humans on tasks that strain working memory, a gap commonly attributed to their far larger working memory capacity. To test this hypothesis, we apply interventions to components of the LLM architecture that target working memory: reducing the hidden dimension to limit storage, and pruning attention heads to limit processing. On classic working memory tasks, both interventions reduce performance significantly, compared to a control intervention. On sentence comprehension tasks, attention head pruning selectively impairs comprehension of sentences that strain working memory, relative to sentences that are difficult for reasons unrelated to working memory, and relative to reducing the hidden dimension and our control intervention. We collect new human comprehension data and show that head pruning brings model comprehension accuracy closer to humans, but none of our interventions significantly improves the ability to predict human reading

---

### [88] KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference

**链接**: https://arxiv.org/abs/2612.05286
**作者**: Heshen Zhan, Ziwei Zhu, Jiahao Li, Size Zheng, Jialun Cao, Haorui Guo 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neural network inference can be accelerated through kernel--algorithm co-optimization. Algorithms determine what to compute, while kernel implementations determine how efficiently the computation runs. Evaluating LLM agents on this task requires specifying what they can optimize, what information they can use, and what quality their implementations must achieve. We introduce \textbf{KACoBench}, a benchmark for evaluating kernel--algorithm co-optimization under these conditions. KACoBench comprises 203 cases at three levels: models, modules, and local operations. Each case provides a problem definition and inputs that preserve numerical and structural properties. Agents can inspect these properties to guide algorithm and kernel design. Model-level cases primarily require comparable downstream task performance, while module and local-operation cases limit numerical error relative to reference outputs. We evaluate agents powered by five frontier LLMs, obtaining overall benchmark scores ra

---

### [89] When LLMs Speak for Groups: Demographic Misrepresentation in Synthetic Survey Responses

**链接**: https://arxiv.org/abs/2612.04885
**作者**: Martin Lukk, Neemias B. da Silva, Ali Sutani, Abhishek Moturu, Harris Yang, Daniel Silver 等 (8 人)
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) are increasingly used to simulate human attitudes, preferences, and behaviors. Previous research finds, however, that LLM-generated responses do not reliably reproduce the attitudinal distributions of real populations and distort them in ways that remain poorly understood. This study investigates how LLMs represent specific, demographically defined population groups and how representativeness varies across seven topic areas: health, employment, crime, politics, technology use, education, and values. We assess how social groups defined by sex, age, education, race/ethnicity, income, and employment are represented by three leading LLMs, evaluated against these groups' responses to questions in ten high-quality surveys covering the contemporary U.S. and Canada. Through experiments using persona prompting, we find that the models' group-specific answers are less accurate than they would be by simply assigning every group the survey's average answer. Across all 

---

### [90] Tracing Perceptual Transfer in Vision-Language Models via Model Merging

**链接**: https://arxiv.org/abs/2612.05958
**作者**: Jiashu Li, Tianyu Gao, Qinglong Liu, Jinping Wang, Zimin Xia, Maolin Wang 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite recent progress in visual mathematical reasoning, perception remains a major bottleneck for Vision-Language Models (VLMs). However, it remains unclear where perceptual transfer occurs within the visual hierarchy of VLMs and how its representational and functional effects vary across layers. To investigate this question, we use model merging as a tool and apply it to the perception modules of VLMs, while keeping the language model frozen, allowing us to understand how perceptual transfer occurs across layers. Across multiple VLMs, this intervention yields gains on several visual mathematical reasoning benchmarks (MathVista, MathVerse, MathVision), providing evidence that perceptual capabilities can be transferred without modifying the LLM. To understand where these gains arise, we further analyze perceptual transfer across the visual hierarchy. Layer-wise probing shows that primitive geometric attributes become linearly accessible relatively early in the visual hierarchy, wherea

---

### [91] Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks

**链接**: https://arxiv.org/abs/2612.05418
**作者**: Jingcheng Liang, Seungyeon Jwa, Zhecheng Sheng, Shuyu Gan, Dongyeop Kang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-driven evolutionary search has achieved substantial progress on open-ended tasks with computable objectives. For non-verifiable open-ended tasks, however, solution quality cannot be measured directly, motivating the use of natural-language rubrics for evaluation. Defining an adequate rubric before search begins is difficult, as task descriptions may leave important quality dimensions unspecified. Even an initially useful rubric may lose discriminative power as the population improves: candidates can satisfy its criteria similarly well while still differing meaningfully in quality, a problem we refer to as the rubric ceiling. We introduce BISCUIT, a bilevel framework that co-evolves candidate solutions and their evaluation rubric. The search optimizes solutions under the current rubric. At fixed intervals, a proposer analyzes patterns in the scored population to locate criteria that have become uninformative, and an independent judge screens proposed modifications against external d

---

### [92] SensiDiff: Distilling Structured Text Comparison into Encoder Models

**链接**: https://arxiv.org/abs/2612.05725
**作者**: Jannis Vamvas, Michelle Wastl, Rico Sennrich
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent LLMs can compare and annotate different language versions of a text with high accuracy -- our evaluation shows that they can predict a diff-like data structure that visualizes differences between cross-lingual text versions. However, this process is too slow for real-time applications, which motivates distillation into a more efficient architecture. This paper presents a family of encoder models trained on LLM-annotated sentence pairs between English and 42 other languages. We first distill these annotations into the encoder, then fine-tune on in-domain labels. Experiments on two text domains show that this two-stage training improves downstream accuracy and enables cross-lingual transfer. Overall, the best encoder model reaches 86%-96% of the LLM teacher's accuracy. However, transfer between domains remains a challenge for encoder models.

---

### [93] CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users

**链接**: https://arxiv.org/abs/2612.04785
**作者**: Hyeongjun Yun, Taesan Kim, Dongjoon Hong, Junui Hong, Jihoon Oh, Kijung Park 等 (10 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-Domain Recommendation is essential for enabling cross-sell in multi-service platforms; however, limited user overlap and strict cross-service data-sharing constraints often result in little to no ground-truth supervision for cross-domain learning. To bridge this gap, we propose an LLM-based framework for cross-domain recommendation in the non-overlapping user scenario. First, we propose an agentic pipeline that constructs cross-domain pseudo supervision, which is unavailable in the non-overlapping user scenario, by leveraging a user's source-domain history to generate a target-domain item recommendation. Using this dataset, we further propose Coupled User-GRouped REinforcement Learning (CURE), which induces coupling between in- and cross-domain gradient updates via user-level joint normalization, thereby calibrating synthetic cross-domain updates against reliable in-domain signals. We provide a theoretical analysis showing that user-level coupling stabilizes policy updates under 

---

### [94] Garbage In, Verified Out When the Verifier Is Wrong

**链接**: https://arxiv.org/abs/2612.05155
**作者**: Kervin Joshua Lucas, Inhi Kim
**来源**: cs.AI cs.SE
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A growing family of AI systems lets a large language model propose an answer and accepts it only after an external checker, called a verifier, approves it. The design assumes that the verifier is right. This retrospective case study examines a pipeline for repairing household travel-survey records in which the verifier was wrong, because a data-loading defect made it compute travel speeds from a column that did not hold trip distance. Its speed alerts therefore asserted violations that the data could not support, which we call phantom constraints, and six language models, from GPT-4o to a local 7B model, completed 10,090 person-level repairs against them without a single refusal. The prompt required the models to resolve every alert, so compliance was expected, and nothing in the loop checked the verifier. Model output that questioned the faulty distance value appeared in at least 0.38% of repairs (95% CI [0.26, 0.51]), a floor under our coding rubric because responses that the keyword

---

### [95] SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design

**链接**: https://arxiv.org/abs/2612.05516
**作者**: Wangcheng Tao, Zhanglu Yan, Kaiwen Tang, Weng-Fai Wong
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In recursive self-improvement (RSI), AI systems design better AI systems and improve how they design them. Spiking neural networks (SNNs) are ideal targets for RSI, because they respond quickly, serve diverse scenarios, offer a large design space, and train at low cost. Architecture, neuron dynamics, and temporal processing jointly define a spiking model, which is judged by both accuracy and synaptic operations (SynOps). Current neural architecture search for SNNs explores a predefined space, and program search with large language models (LLMs) uses an LLM as a variation operator inside a fixed evolutionary procedure. We present SpikeRSI, which brings RSI to SNN design. An agent improves complete spiking models together with the procedure that produces them. In a sighted search, the agent derives each change from spike-level reasoning about the trained models, for instance about the input spike rate and SynOps of each layer. The procedure includes screening runs, design rules, and plan

---

### [96] Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance

**链接**: https://arxiv.org/abs/2612.04824
**作者**: Anand Ramaswamy Jayshree, Ritvij Sharma, Ekansh Agrawal, Shanduojiao Jiang
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-running LLM agent systems reuse the same specialized subagents again and again, so a supervisor's trust in each of them is state that carries forward. Yet when a recommendation is rejected, the supervisor usually learns only that the agent was wrong. The same wrong answer can come from missing context, a failed tool, a task routed to the wrong specialist, or a genuine reasoning weakness, and each cause implies a different future. We propose a Causal Claim-to-Trust Graph that extends claim-level provenance with failure cause, persistence, scope and resolution state, and we build CausalTrustBench, a matched counterfactual benchmark (200 base tasks, 800 episodes) in which the subagent, task, wrong recommendation and rejection are held fixed and only the cause changes. Across three model families and one heterogeneous team, supervisors with outcome-only memory over-penalize resolved transient failures and under-react to persistent weakness. Cause-aware graph state lowers delegation re

---

### [97] RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations

**链接**: https://arxiv.org/abs/2612.05184
**作者**: Manasi Sharma, Brad Kenstler, Bing Liu
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The advancement of Large Language Models (LLMs) into higher-level reasoning domains has rendered traditional heuristic evaluators insufficient for long-form open-ended responses, precipitating the widespread adoption of rubric-based benchmarks. While these frameworks utilize expert-curated criteria and LLM-as-a-judge to assess open-ended generation, the intrinsic robustness of these evaluation harnesses to fundamental validity assessments remains critically under-investigated. To bridge this gap, we introduce RubricRobustness, a systematic sensitivity analysis framework that subjects these benchmarks to three common sense perturbations: semantic negation, stochastic deletion and irrelevant addition. We investigate the extent to which manipulating the semantic veracity of a model's response impacts its resulting score by applying the robustness framework to two of the most popular rubrics-based benchmarks: HealthBench and WildBench. Our findings reveal systematic vulnerabilities: while 

---

### [98] DECoR: Boosting Coding LLMs Through Disciplined and Scalable Code Pre-Training Data Comment Rewriting

**链接**: https://arxiv.org/abs/2612.05203
**作者**: Haau-Sing Li, Ruizhe Jiang, Yongchi Zhao, Xiaosen Zheng, Man Ho Lam, Hongxin Li 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Code large language models (LLMs) are commonly pre-trained on corpora that include code-related natural language (NL) to strengthen text-code alignment. Code comments provide this alignment signal directly within source files, but large-scale code corpora are often sparsely or poorly commented. We propose Disciplined and Efficient Code Pre-Training Data Rewriting (DECoR), a pipeline for enriching comments in code pre-training data. DECoR constructs rewriting supervision from well-documented code and trains a 1.5B-parameter rewriter with reinforcement learning (RL). The reward combines an LLM judge's assessment of the comments with a penalty for edits to the underlying Python. During RL, the rewriter learns to document parameters and return values in structured comments. Applying DECoR to code pre-training corpora produces approximately 52B tokens of comment-enriched data. In from-scratch experiments with 1B and 30B-A3B models, DECoR yields the largest gains on BigCodeBench. On the Stac

---

### [99] Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning

**链接**: https://arxiv.org/abs/2612.05007
**作者**: Junang Li, Weishun Zhong
**来源**: cs.CL cond-mat.stat-mech cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural language has an arrow of time at every scale, from the ordering of words to the causal progression of ideas. How large language models (LLMs) acquire this directionality during training remains poorly understood. Here we introduce semantic irreversibility, a measure of how strongly a language model favors a text in its original order over one whose intact chunks are arranged in reverse. We find that semantic irreversibility exhibits universal power-law scaling across corpora, decreasing as the size of the preserved chunks increases. During pre-training, language models progressively acquire coherence over larger text spans, suggesting a learning trajectory from local syntax to global discourse structure. During post-training, semantic irreversibility increases with reasoning capability and aligns more closely with task performance than next-token prediction loss does. Together, these findings establish semantic irreversibility as a scale-resolved probe of LLM learning that link

---

### [100] Predict the Product, Not the Observation: Product-Level World Models for Coding Agents

**链接**: https://arxiv.org/abs/2612.04946
**作者**: Qingyao Li, Xinyi Dai, Di Yin, Xing Sun, Weiwen Liu, Weinan Zhang 等 (7 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an edit returns the same confirmation whether or not it fixes a bug, and local tests can disagree with official outcomes. We argue that world models for coding agents should forecast the state of the product these agents build: whether the code passes official tests and how the rendered program behaves. We propose PreVision, a training approach that internalizes product-level world modeling to guide action selection. By writing verified product forecasts into the agent's reasoning at key decision points during training, PreVision teaches the agent to anticipate outcomes and act on its own predictions. On ProWM-Bench, which evaluates agent and world-model ability on the same real repository tasks, PreVision improves 

---

### [101] A Neuro-Symbolic Framework for Knowledge Graph Construction from Text

**链接**: https://arxiv.org/abs/2612.04731
**作者**: Gandharva Naveen, Abdulsobur Oyewale, Ronit Banerjee, Aakash Thatte, Ananya Ananya, Ziwei Xu 等 (9 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models have recently shown to be able to generate fluent and consistent triples from text. However, the Knowledge Graph Construction task remains challenging with an underlying ontology and knowledge graph. In this paper, we present the Neural Extraction Framework (NEF), a hybrid neuro-symbolic pipeline for extracting grounded RDF triples from unstructured text. NEF decomposes the task into four stages: LLM-based triple extraction, deterministic entity linking through a surface-form index, embedding-based predicate retrieval over the ontology, and an ontology-aware disambiguation step that selects the final grounded triple from validated candidates. We evaluate NEF on the DBpedia-WebNLG task from the Text2KGBench benchmark, where it achieves a macro F1 of 0.628, outperforming the matched GPT-4o six-shot baseline as well as all the other systems considered in our comparison. By combining relevant few-shot retrieval, symbolic grounding, and bounded self-correction, our app

---

### [102] CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization

**链接**: https://arxiv.org/abs/2612.04850
**作者**: Hongyaoxing Gu, Keke Li, Zhuoyuan Wu, Hengrui Ma, Ruilin Hu, Jun Zhang 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training quantization (PTQ) compresses large language model weights to 4 bits, sharing one low-precision scale across a small block in MXFP4 and NVFP4: E8M0 for MXFP4, E4M3 plus an FP32 multiplier for NVFP4. That scale cannot be optimized continuously and rounded afterwards, because a new scale moves the boundary that decides the codes and new codes move the best scale. We present \textbf{CHALICE}, which optimizes the deployable configuration---codes, stored scales, and global multiplier---under one frozen quadratic objective on the layer output, for symmetric and asymmetric calibration alike. Existing PTQ algorithms generate candidates; one criterion accepts them. The global multiplier is solved in closed form per candidate, an incremental verifier scores candidates exactly at a cost quadratic in the move support rather than in the layer, and a coupled sweep over codes and scales returns an $\varepsilon$-locally optimal configuration on a declared neighborhood. Across ten model--

---

### [103] CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion

**链接**: https://arxiv.org/abs/2612.05037
**作者**: Houze Zhu, Yuan Zhang, Tao Huang
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive policy learning with trajectory-level program evolution. First, we design a shared, state-conditioned base controller trained on matched counterfactual trajectories to capture sample and phase preferences. Because combinatorial rollout costs force supervision to isolate mechanisms against fixed plans and miss joint cross-mechanism trade-offs, CoLE freezes this learned base and uses an offline LLM agent to evolve a coordinating conditional rule program. From execution feedback, the agent proposes

---

### [104] Compute Allocation Under Model-Provider Competition

**链接**: https://arxiv.org/abs/2612.04374
**作者**: Tori Qiu, Meena Jagadeesan, Benjamin Laufer, Hoda Heidari
**来源**: cs.GT cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Competition among LLM providers hinges not only on model accuracy, but also on latency of serving user requests, which worsens as user demand creates congestion. This creates a feedback loop between providers' compute allocation decisions, user demand, and the value of investing in inference capacity. We study this interaction through a stylized game in which two providers allocate fixed compute between training better models and reducing inference latency, while a population of users chooses between the providers based on the resulting accuracy and latency. In equilibrium, a lower-budget provider can attract users despite its compute disadvantage by exploiting congestion faced by its higher-budget competitor. This competitive pressure also reshapes how providers allocate compute. We show that relative to a symmetric baseline where providers have equal compute resources, the higher-budget provider allocates less to improving model accuracy when both providers remain viable. Finally, ho

---

### [105] A dataset of scheduled railway and ferry services from Japan's 1925 national timetable

**链接**: https://arxiv.org/abs/2612.05050
**作者**: Hiroki Ouchi, Shota Yamamoto
**来源**: cs.DL cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Historical railway datasets typically describe infrastructure. However, few datasets contain train services, with their travel times, frequencies, and connections. In this work, we present Japan1925-GTFS, a dataset of rail, tramway, and ferry services printed in Japan's national timetable of April 1925. It covers Japan, Korea, and Taiwan, with connecting services in China and the Russian Far East. The dataset consists of three linked layers: a transcription that keeps the information as printed, normalized records of the services, and a General Transit Feed Specification (GTFS) feed of about 10,000 scheduled trips. We built the dataset through human-AI collaboration: a human transcriber and large language model agents followed one written standard, and all transcribed pages received automated checks and human review. Every normalized record and GTFS stop time can be traced to its source page, and its fields show whether each value was printed, inherited, or estimated. The dataset can b

---

### [106] Trace-Aligned Diagnostics for Agentic AI Pipelines

**链接**: https://arxiv.org/abs/2612.05659
**作者**: Anastasios Koukas, Laura Maruster, Shaina Raza, Christos Emmanouilidis
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rather than post-hoc, high-level explanations. To assess this requirement, we study trace-aligned diagnostics for monitoring and debugging agentic AI pipelines. Using the TRAIL benchmark, we implement a lightweight span-level model that identifies and localizes failures, and compare its performance to LLM-based baselines. Our results show that trace-aligned methods outperform LLM-based approaches (0.48 vs. 0.39 category F1 and 0.61 vs. 0.55 localization accuracy on GAIA) without suffering from context-length issues, highlighting the importance of execution-grounded analysis for trustworthy AI systems.

---

### [107] BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents

**链接**: https://arxiv.org/abs/2612.04538
**作者**: Abdalla Mohamed, Ahmed Abdelmoneim, Shahir Daya, and Alexandre Boulenger
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and account-specific facts. Existing benchmarks score compliance over whole tasks, focus on adversarial requests, or rely on labels from LLM annotators. They do not directly measure whether an agent identifies when an individual banking action requires human review. We introduce a pipeline that translates regulatory and policy clauses into executable rules and use it to build BankGateBench, a benchmark of 558 synthetic scenarios organized into 83 perturbation sets. The benchmark includes 65 applicable rules drawn from U.S. regulations, card-network and investor requirements, and bank policies, plus 39 non-applicable EU and UK rules as distractors. We evaluate three language models using each bank's rulebook, countin

---

### [108] VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training

**链接**: https://arxiv.org/abs/2612.05507
**作者**: Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh, Manh Quan Tran, Hoang Hung Nguyen, Xuan Duy Ta 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM built from the pretrained Nemotron 3 Super 120B-A12B Base model. Rather than adapting an already aligned model, VAI-1.3 rebuilds an end-to-end adaptation and post-training pipeline: continual pretraining (CPT), two-stage supervised fine-tuning (SFT-8K and SFT-128K), multi-environment reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD) with GRPO-based alignment, drawing on a Vietnamese data ecosystem providing more than 80B Vietnamese token exposures across the training stages. CPT builds Vietnamese knowledge while limiting catastrophic forgetting; SFT develops instruction following, long-context, and tool-use skills; RLVR improves reasoning and task completion; and OPD transf

---

### [109] Post-training weight repair for simulation-based inference

**链接**: https://arxiv.org/abs/2611.41264
**作者**: Benedikt Maier, Michael Spannowsky
**来源**: hep-ex cs.LG hep-ph
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neural networks trained on simulated events can estimate likelihood ratios when likelihoods cannot be evaluated directly. This approach to simulation-based inference can require large, computationally expensive training samples. Even a small error that repeatedly favours one parameter value can shift the best fit when many events are combined. Inspired by recent advances in LLM-driven weight space programming, we introduce verified evolutionary functional repair (VEFR) to improve the accuracy of the fit using simulations already in hand. Gradients of the training loss guide the search for post-training changes to the network weights. To decide whether to keep a change, we fit the same mock datasets with the original and edited networks. Both see the same statistical fluctuations, so their errors can be compared directly. In a detector-level study of a CP-odd Higgs coupling with 18 trained networks, all models give more accurate coupling estimates after repair. After fixing the edits, w

---

### [110] EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning

**链接**: https://arxiv.org/abs/2612.05065
**作者**: Ruiyi Yang, Du Yin, Lihuan Li, Hao Xue, Flora D. Salim
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. Recovering requires deciding what to revise, what to retain, and how to continue within the remaining budget. We present EDGAR (Experience- and Graph-guided Agent Recovery), a framework for adaptive recovery with a frozen language model. Successful and failed training episodes guide a verifier in diagnosing the current trajectory and provide reusable approaches for continuation. An execution dependency graph supplies revision candidates and relevant history, while a persistent fact ledger preserves gathered knowledge across recovery attempts. A learned controller combines the diagnosis, remaining budget, and previous recovery outcomes to select guided continuation, rollback, restart, or reflective restart. Alternative recovery branches executed from a common training prefix provide both supervision for scope selection and reusable episode experience. Across six bench

---

### [111] DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR

**链接**: https://arxiv.org/abs/2612.04814
**作者**: Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan, Seyed Mohsen Moosavi Dezfooli, Moin Nabi, Irina Belousova
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-form generation is increasingly the dominant cost in high-throughput LLM serving and online reinforcement learning with verifiable rewards (RLVR). Speculative decoding increases token progress per target-model invocation by verifying multiple proposals in parallel, but at throughput-oriented batch sizes its effectiveness depends on keeping proposal and state overhead low as concurrency and context grow. Online RLVR adds a distinct challenge: as the target policy changes during training, a drafter calibrated once can become progressively stale. We introduce DStreamer, a lossless speculative decoding framework with a single-pass diffusion-based in-model adapter that reuses the target model's cached KV state and requires no separate draft KV cache. DStreamer warm-starts the adapter with consistency distillation, then optimizes proposal paths with an acceptance-aligned reinforcement-learning objective under autoregressive verification, directly targeting the prefix-sensitive criterion

---

### [112] AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks

**链接**: https://arxiv.org/abs/2612.04598
**作者**: Gardenia Liu, Yi-Hao Peng, Kamryn Ohly, Oliver Johansson, Hileamlak Yitayew, Jaden Zhang 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Realtime voice agents increasingly support appointment scheduling, grocery orders, and event planning. Reliable deployment requires accurate listening, grounded tool use, state tracking, knowledge base access, and recovery from user corrections. Existing benchmarks often score final database state or per-call tool accuracy, obscuring cascading errors. We introduce AudioAgentBench, a fixed-trace benchmark with six multi-turn tasks, 221 turns of prerecorded audio, golden tool calls, tool schemas, knowledge bases, and matched TTS and human-recorded variants. Fixed audio traces enable reproducible turn-level evaluation across tool use, state tracking, ambiguity handling, knowledge grounding, and instruction following. An LLM judge compares model outputs against golden tool calls, task state, and knowledge bases, using realignment and penalty absorption to avoid double-counting cascading errors. We evaluate seven realtime voice agent systems across 420 continuous session runs. The top model

---

### [113] Copanion: Towards a Trustworthy Autonomous Research Agent

**链接**: https://arxiv.org/abs/2612.04936
**作者**: Xiaohe Bo, Ruifeng Hu, Jianxun Lian, Haotian Li, Ji Zhu, Hao Liao 等 (7 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous research is attracting growing interest, with promising progress toward accelerating scientific discovery and AI research and development. However, current systems can stagnate in local exploration and produce hallucinated or insufficiently validated findings. Their expanding research trajectories also make it difficult for researchers to assess progress, scrutinize evidence, and intervene effectively. To address these challenges, we propose three core principles for Trustworthy Auto-Research: Self-Improvement, Auditability, and Human Agency. Guided by these principles, we introduce Copanion, an AI research agent that combines autonomous exploration with effective, intermittent human participation. Copanion integrates experience-driven method evolution, structured evidence contracts, and interactive Generative-UI Reports, alongside proactive and reactive human steering and budget-aware execution. Across open-ended scientific research, ML engineering, and LLM post-training ta

---

### [114] Paper2Frame: Framework-Conditioned Paper-to-Code Generation with Coding Agents

**链接**: https://arxiv.org/abs/2612.04688
**作者**: Sungmin Kang, Seok-Ju Hahn, Zhengzhong Tu, Kibaek Kim
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can turn the algorithm from a research paper into working code. Existing paper-to-code systems generate a separate standalone repository for each algorithm, while researchers collect and run algorithms inside a shared framework for consistent evaluation and maintenance. Implementing a paper inside such a framework requires reusing the base components that the framework shares across algorithms and placing each algorithm-specific behavior at the extension point where it belongs, without changing the core code of the framework. We propose Paper2Frame, which implements an algorithm on top of a framework by determining where each element of the algorithm belongs before writing code, using a map of extension points and reusable components that it builds from the framework source. To evaluate such implementations, we propose FrameJudge, which writes grading criteria from the paper and the framework separately and grades run success, algorithm accuracy, and framework faithfulness a

---

### [115] HypOC: Hypothetical Output Conditioned Prompting for Ranking-Based Classification

**链接**: https://arxiv.org/abs/2612.05954
**作者**: Beno\^it Ronval, Pierre Dupont, Siegfried Nijssen
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Selecting a limited number of instances from a large set of candidate texts is challenging. Approaches based on LLMs have weaknesses for such tasks: LLMs are not interpretable, an important requirement when the decisions impact humans; LLMs may display sycophancy, where the LLM is overly positive to seek human approval; and LLMs may be sensitive to prompt injection. In this paper, we introduce the HypOC method to evaluate and classify texts in this setting. The approach conditions an LLM on the possible outcomes, running them independently, before relying on external, simple classification models, enabling interpretability and limiting sycophancy. HypOC relies on ranking to produce the final selection, as rankings are often used in these tasks and help in providing interpretable decisions. As a primary test case, we use the evaluation of submissions to AI conferences. HypOC achieves strong performance on metrics for the paper selection task, outperforming standard LLM approaches and si

---

### [116] CROss Domain Platform Simulation (CROPS): Holistic Simulation of Human Populations Across Platforms

**链接**: https://arxiv.org/abs/2612.04410
**作者**: Anaant Raj, Ayush Raj, Lin-Chiun Wang, David M. Chan, Serina Chang, Taranveer Singh
**来源**: cs.SI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To model populations more holistically, we introduce CROPS, a cross-platform simulation dataset that links what 29 professional groups say, and how they say it, across four platforms: LinkedIn, Reddit, X, and Quora. CROPS contains 4.46M posts covering ~4,500 topics. Using CROPS, we examine how the same group's behavior differs across platforms through different behavioral lenses and platform dynamics. We further explore a benefit of cross-platform modeling: the opportunity to learn how behaviors transfer across platforms, so that, given a group's behavior on a source platform, a simulator can generate its behavior on an unobserved target platform. Using CROPS, we benchmark a series of LLM methods on this cross-platform task, showing that the strongest method generates posts 70% closer to the target platform's posts than the original source posts are.

---

### [117] The Agent Amendments: Repairing exams for trustworthy evaluation

**链接**: https://arxiv.org/abs/2612.04609
**作者**: Matthew Hull, Alex Greenhalgh, Jonathan Bodea, Aeree Cho, ShengYun Peng, Ali Payani 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and real-world coding and safety constraints within complex self-contained task completion pipelines. While existing benchmark audits typically target single pipeline components (e.g., only grader, or environment), we discover that pipeline flaws can span multiple components. We introduce the Agent Amendments, repairing hidden flaws uncovered on all components in the task pipeline that skew benchmark results and undermine trust, such as errors erasing context during compaction, causing agents to forget progress; and allowing agents to access the internet when a task disallows it. These repairs lift models' ALE benchmark scores, and significantly boosted some smaller models'. Qwen3.8-27B sees a dramatic 8.4 percentage 

---

### [118] Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons

**链接**: https://arxiv.org/abs/2611.39456
**作者**: Pengfei Wei, Sirui Chen, Kei Yiu Kong, Liang Xu, Benfeng Wang, Chao Huang
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [119] MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing

**链接**: https://arxiv.org/abs/2612.04811
**作者**: Zeqin Yu, Ye Tian, Jian Zhang, Jiangqun Ni, Lanyun Zhu, Alex Kot 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) enable prompt-driven image editing, introducing a new challenge for image forgery detection and localization (IFDL). Unlike traditional or mask-guided editing, MLLM-based editing may re-synthesize both tampered and non-tampered regions, weakening the correspondence between tampering regions and pixel-level forensic discrepancies. To study this emerging paradigm, we introduce MLLM-Edit, a large-scale benchmark comprising over 240k tampered images with image-level and pixel-level annotations. MLLM-Edit is constructed through a structured pipeline that combines diverse real-image collection, human-like prompt design, multi-source MLLM-based editing, and semi-automatic mask annotation. Specifically, we collect natural and text images from 30 sources, formulate prompts with target content, tampering type, and consistency constraints, generate forgeries using 18 representative open-source and closed-source MLLM-based editors, and obtain pixel-level ta

---

### [120] Act like Humans: Building Proactive Response Ability of Video Multimodal Large Language Models via Training-free Information Estimation

**链接**: https://arxiv.org/abs/2612.05289
**作者**: Bokai Lai, Yuqi Liu, Jiahao Zeng, Qiong Wu, Jun Peng, Chao Chang 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How to make multimodal large language models (MLLMs) act like humans in online video interaction remains a daunting challenge, primarily due to their lack of proactive response capability. In this paper, we propose a novel and plug-and-play approach for MLLMs, termed Cumulative Information based Active response (CIAct). Motivated by human behaviors, CIAct formulates it as a problem of cumulative information estimation, i.e., allowing the MLLM to respond to questions when it feels that sufficient relevant information has been accumulated. This definition not only allows CIAct to leverage existing lightweight vision-language models to help perceive query-related information, but also avoids the expensive MLLM-based video watching and dedicated SFT tuning. Moreover, CIAct is also equipped with a carefully designed memory replay scheme, helping it to cope with different online QA tasks efficiently, such as backward tracing, real-time perception, and forward active responding. To validate C

---

### [121] Spectral Parameterization Reveals a Dissociation Between Chronological Age Prediction and Clinical Discrimination in EEG Brain-Age Modeling

**链接**: https://arxiv.org/abs/2612.05334
**作者**: Jasmeet Singh Bindra, Siddharth Panwar
**来源**: eess.SP cs.LG q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) brain-age models fit chronological age regressions on reference cohorts and evaluate the residual brain-age gap (BAG) as a clinical marker. Whether lower chronological age error improves clinical discrimination remains unresolved, and patient cohorts frequently exhibit negative BAGs. We examined how separating aperiodic 1/f background activity (including spectral knee frequency) from periodic oscillatory peaks affects age prediction and case-control discrimination across 3,812 participants from TUAB (N=2,314), TDBRAIN V3.1 (N=1,299), and LEMON (N=199). On TUAB, four converged raw-waveform deep networks achieved the lowest normal-test mean absolute error (MAE, 7.92 to 8.83 yr) alongside near-chance clinical discrimination (negative-BAG ROC AUC, 0.461 to 0.563). Conversely, parameterized spectral models preserved within-cohort discrimination (combined random forest AUC 0.727; aperiodic knee Ridge five-fold cross-validation AUC 0.747; knee frequency alone with

---

### [122] MontageFlow: Montage-Consistent High Fidelity Bipolar EEG Generation

**链接**: https://arxiv.org/abs/2610.14507
**作者**: Sudarshan Regmi, Nabaraj Subedi, Arvind Pillai, Yu Yvonne Wu, Yuliang Chen, Michael V. Heinz 等 (9 人)
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [123] DarijaEEG: An EEG Corpus of Imagined and Articulated Speech in Moroccan Darija, with a Reproducible Decoding Benchmark

**链接**: https://arxiv.org/abs/2612.06184
**作者**: Sanae Belfrouh, Fatima Zahra Salmam, Rahhal Errattahi, Owais Mujtaba Khanday, Mohamed Baha Ben Ticha, Marc Ouellet 等 (7 人)
**来源**: cs.HC cs.CL cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective. Imagined-speech brain-computer interfaces are evaluated almost entirely on Indo-European languages and on corpora recorded in a single session. We release DarijaEEG, to our knowledge the first EEG corpus of imagined and articulated speech in Moroccan Darija, together with a reproducible decoding benchmark. Approach. One native speaker produced fifteen care-giving words, imagined and articulated, fifteen times each per condition in each of eight sessions on separate days: 1797 imagined and 1796 articulated trials of 64-channel EEG with synchronised audio, released in XDF and BIDS. The benchmark predefines leave-one-session-out and sub-block partitions, balanced accuracy reported with the detectability bound implied by sample size, and reference results for ten representations and two convolutional networks, with nested pipeline selection and temporal, spectral and electrode controls. Main results. Event timing was stable to 1.1 ms, and the visual evoked response to the writte

---

### [124] EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses

**链接**: https://arxiv.org/abs/2612.04747
**作者**: Yuhong Zhang, Ye Tian, Guanhua Chen, Anthony L. Hu, Tiantian Xie, Ci-Jun Gao 等 (10 人)
**来源**: cs.CV cs.AI cs.HC
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many everyday actions, such as inserting a key or threading a needle, succeed only if the wearer looks closely at one small target at the right moment. Existing egocentric datasets annotate actions, gaze, and intent, but none marks when and where such close looking is needed. We call these moments precise visual attention (PVA) events. EgoPVA contains 220 recordings (23.9 h): our own recordings of scripted tasks in four scenes (an office, an electrical engineering bench, a biochemistry wet lab, and a gym) and annotated recordings from Aria Everyday Activities (AEA). Each recording has synchronized egocentric video, inertial measurement unit (IMU), and gaze streams from Meta Project Aria AI glasses, and our recordings add simultaneous mobile electroencephalography (EEG). Each PVA event is annotated with its temporal boundaries and a tight bounding box around the target, whose center is the task-critical image coordinate. The benchmark has three tasks: (1) deciding, from the video clip o

---

### [125] TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.04835
**作者**: Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj and Saptarshi Sengupta
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models (TSFMs) report strong zero-shot forecasting performance, but where they store factual associations internally that drive a particular forecast, and whether the association can be corrected after a malicious attack are open questions. While these models are increasingly deployed in industrial settings such as power grids, traffic and finance, they remain vulnerable to careful backdoor injections inducing catastrophic operational hazards. To address this, we introduce TS-Edit, a novel model editing framework for adversarial defense in TSFMs. We extend model interpretability approaches built for language models such as causal tracing, ROME, sequential ROME and MEMIT on TimesFM 2.5, a decoder-only transformer model and evaluate the framework on popular time-series benchmarks. We use masked white-box attacks (FGSM, BIM and PGD) to corrupt a single segment of the context window; causal tracing then localizes the damage across various MLP layers and a closed-form

---

### [126] TRACE: Continual Learning for Pretrained ECG Foundation Models

**链接**: https://arxiv.org/abs/2612.05106
**作者**: Wenhao Zhao, Kanglei Zhou, Yuyang Miao, Liyuan Wang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electrocardiogram (ECG) foundation models have shown strong transferability, yet real clinical deployment requires continual learning (CL) of evolving diagnostic labels, patient populations, and acquisition conditions. In this work, we study replay-free multi-label CL for pretrained ECG foundation models, where new diagnoses arrive sequentially and historical ECG records cannot be stored. Our analysis shows that this setting differs from classical vision-oriented pretrained CL: task-level prompts are too coarse for highly similar ECG diagnoses, frozen analytic classifiers provide stable but incomplete boundaries, and representation drift disrupts fine-grained waveform discrimination. Motivated by these findings, we propose Task-invariant Representation Augmentation for Continual ECG Diagnosis (TRACE). TRACE enriches frozen foundation representations with clinical morphology and lead-resolved multiscale waveform priors while maintaining a shared feature space throughout the task stream.

---

### [127] Benchmarking Deep and Foundation Models for Agricultural Crop Price Forecasting and Market Interventions

**链接**: https://arxiv.org/abs/2612.05503
**作者**: Geetha Charan and Kodur Sai Vinay Sathvik and Manojkumar Patil and V. Priyanka and Rohit P Suresh and Samip Poudel and Piyush Kumar and P Gayathri and Mayank Ratan Bhardwaj and Y. Narahari
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Worldwide, prices of agricultural crops display varying levels of volatility. Especially crops like tomato and onion exhibit high levels of volatility. The prices often change sharply, making it difficult for farmers to decide when to sell and for governments to plan market interventions. We look at this global problem from an Indian perspective. We compare three groups of price-forecasting methods: conventional models, deep learning models, and time-series foundation models. The models are evaluated at five forecasting horizons, ranging from 7 to 120 days, using historical prices as their input. Overall, we find that zero-shot foundation models perform best, with Toto 2.0 showing particularly strong results. Two illustrative case studies (a) tomato prices in Kolar market in 2024 and (b) maize prices in Karnataka in 2025 clearly show how the forecasts may provide early warning of major price movements and provide valuable inputs for policy intelligence and market interventions. However

---

### [128] MINDI: The Missing Instance Dimension in Visual Foundation Models

**链接**: https://arxiv.org/abs/2612.06304
**作者**: Florent Chiaroni, Ola Ahmad
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders. We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone. Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining compe

---

### [129] The Price of Generality in Time Series Foundation Models: GRAIN for Yearly Forecasting

**链接**: https://arxiv.org/abs/2612.05032
**作者**: Xueying Long, Che-Yu Wu, Angus Dempster, Daniel F. Schmidt, Christoph Bergmeir
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are typically trained as generalists, optimised for average predictive performance across broad and heterogeneous tasks. Motivated by the classical James-Stein phenomenon, we develop a theory that explains why such models can remain suboptimal on specific domains despite strong aggregate performance. We interpret pretraining as empirical Bayes-risk minimisation under a corpus-induced task prior, and define the \emph{price of generality} as the excess risk incurred on a target domain when using a rule optimised for a broader population. While the argument applies broadly to foundation models, it has practical relevance mostly for cases with a limited amount of information in the prompt. Consequently, we study yearly forecasting as a concrete application of this theory. Yearly series are practically important but systematically underrepresented in existing pretraining corpora, and their short histories make predictions more sensitive to prior misspecification. Following

---

### [130] A Five-Era Taxonomy and Benchmark Framework for Lane Detection: From Classical Heuristics to Vision Foundation Models in Autonomous Driving

**链接**: https://arxiv.org/abs/2612.04395
**作者**: Nitin Vishnoi
**来源**: cs.CV cs.SE
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This survey paper traces the technological history of lane detection systems over the last quarter century, discussing paradigm shifts from classical computer vision methods to modern foundation models. The evolution is divided into five eras: Classical Vision-based (2000-2010), Feature + Geometry (2006-2014), CNN Segmentation (2015-2019), Anchor/Curve-based and Transformer Methods (2020-2022), and the Foundation Model generation (2023-present). Each phase is discussed based on methodological developments, pivotal contributions, performance attributes, and shortcomings. The survey synthesizes the original literature, showing how machine learning, deep learning, and scale-based pre-training have tackled robustness, generalization and real-time issues. We identify research gaps in edge cases, system integration, and suggest future directions towards cohesive perception models achieving optimal accuracy, efficiency, and interpretability.

---

### [131] Towards fNIRS foundation models: A curated corpus of 67 public datasets with channel positions in MNI space

**链接**: https://arxiv.org/abs/2610.40277
**作者**: Santiago Posso-Murillo
**来源**: cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [132] EpICL: Epistemic Tabular Foundation Models for Full Bayesian Inference

**链接**: https://arxiv.org/abs/2612.04473
**作者**: Sacha Braun, Michael I. Jordan, Francis Bach, David Holzm\"uller
**来源**: stat.ML cs.LG stat.ME
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) are currently redefining what is possible in tabular learning, by predicting test set labels from test inputs and the training set in one forward pass. They learn to approximate Bayesian inference, but output only the posterior mean of the conditional law $P_{Y\mid X}$, not the posterior over it. They thus give no credible interval for a functional of $P_{Y\mid X}$ such as $\mathbb E[Y|x]$, and cannot split their uncertainty into an epistemic part, which more data would remove, and an aleatoric part, which it would not. We introduce EpICL (Epistemic In-Context Learning), the first example of an epistemic TFM, which combines the advantages of TFMs for tabular regression and neural processes for modeling full posteriors. For more accurate posteriors, EpICL introduces a warped Student-t process head, which is optionally combined with a latent-variable model, and can be transferred to new TFMs without retraining through copula coupling. On BeyondArena, our 

---

### [133] Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies

**链接**: https://arxiv.org/abs/2612.04367
**作者**: Xujin Chris Liu, Connor Lane, Hassan Muhammad, Tanishq Abraham, Paul Scotti
**来源**: cs.LG eess.IV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Preparing fMRI for foundation model training usually involves computationally expensive data cleaning and alignment steps, including nonlinear deformation of brains to a shared anatomical template. We test a minimalist approach that preserves brains' native shape and greatly simplifies the preprocessing pipeline, placing more burden on the foundation model. Our pipeline prepares the median participant's data in less than 16 minutes on one CPU core, enabling us to train the first fMRI foundation model on most of OpenNeuro's eligible data: 22,373 recording hours from 837 studies and approximately 30,000 participants. We evaluate the resulting model on seven classification tasks from the Brainmarks benchmark suite. We hypothesized that native-space pretraining would trail template-space pretraining at matched data scale and that scaling to more data would close the gap. Surprisingly, the two perform roughly on par, and at a fixed training budget, more data gives modest gains. Our work is 

---

### [134] TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing

**链接**: https://arxiv.org/abs/2612.04906
**作者**: Baojun Guo, Yingtian Xu, Yi Liu, Liangsong Lu, Qing Zhu, Ziqi Zhang 等 (9 人)
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Egocentric (EGO) data play a critical role in training robot foundation models. High-quality egocentric data for embodied foundation models can be substantially more useful when paired with accurate hand pose and contact information; such information is currently acquired primarily using sensing gloves. However, sensing gloves alter the visual appearance of the hand, degrading the performance of hand trackers designed for bare hands and thereby reducing hand-tracking accuracy. We present TachinPose-VET, an egocentric 3D hand tracking framework that fuses stereo vision with wrist-local electromagnetic sensing (EMF) and full-hand tactile signals from TachinGlove_Pro-E gloves under optical motion capture (MoCap) supervision. We evaluate four modality configurations on a dataset of 161 synchronized MoCap-supervised sessions using a session-disjoint split. Compared with the EgoHand-based stereo visual baseline, the full model reduces Procrustes-aligned mean per-joint position error (PA-MPJP

---

### [135] Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction: A Proof of Concept in Histopathology

**链接**: https://arxiv.org/abs/2612.05651
**作者**: Linus Schilpp (1), Angelo Jovin Yamachui Sitcheu (1), Thomas Lautenschlager (1), Leonard Saur (1), Nils Friederich (1 and 2), Ralf Mikut (1) 等 (10 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-supervised foundation models for biomedical imaging are typically trained with non-sequential objectives that encourage invariance between augmented crops or predict missing content within a limited spatial resolution or range. This paradigm can be limiting for biomedical images, where diagnostically relevant structure often depends on relationships across widely different spatial extents and resolutions. We investigate sequential, action-conditioned prediction as an alternative self-supervised pretraining objective for biomedical imaging. As a proof of concept, we adapt seq-JEPA, originally developed for natural images, to 256x256 px histopathology images by extending its action space with zoom, and introduce seq-JEPA-dense, which predicts the next representation for every step in the sequence. Under the same per-crop augmentation distribution and with one run per method, seq-JEPA-dense improved tissue classification accuracy in the aggregated linear-probe evaluation from 88.3% t

---

### [136] Video Representation and Temporal Modeling for Shoplifting Detection in Retail Environments

**链接**: https://arxiv.org/abs/2612.05594
**作者**: Simone Ricci, Niccol\`o Biondi, Alberto Del Bimbo
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Shoplifting is a persistent retail-security problem that causes financial losses and increases the monitoring burden on store personnel. Automatic shoplifting detection remains challenging because the relevant evidence is brief, heterogeneous, and often confined to small hand-object interactions that are partially occluded in retail CCTV footage. This paper presents a system-level study of the representations and temporal models used for this task. We first compare a privacy-oriented, pose-only pipeline with a full-frame video pipeline that couples video foundation models with temporal anomaly scorers. We then investigate the effects of representation and temporal modeling by comparing two modern video foundation models and six scoring architectures. We validate our study on three heterogeneous shoplifting datasets and evaluate both frame-level discrimination and video-level behavior. We observe that full-frame video representations outperform the evaluated pose baseline on a specific 

---

### [137] CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation

**链接**: https://arxiv.org/abs/2612.04466
**作者**: William Sharpless, Apoorva Sharma, Edward Schmerling, Karen Leung, Asher James Hancock, Maximilian Igl 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A generalist policy must continuously navigate a diverse range of hazards under uncertainty and latency. Yet, state-of-the-art driving foundation models exhibit collision rates that are orders of magnitude higher than those of humans. Moreover, existing methods treat failure as the binary complement of success, obscuring differences in severity and frequency. We investigate whether a VLA forecasts its own safety failures from the latent state of its underlying VLM, enabling proactive failure prediction and mitigation. To investigate this, we introduce the Cross-Attention Safety Critic (CASC), which predicts (a) the distribution of downstream action-expert (AE) failures and (b) the safety values of candidate trajectories. We demonstrate the CASC achieves the strongest failure prediction compared to foundation-model baselines, probing methods, and the VLA's own VLM. Furthermore, using the CASC to rank AE actions for selection reduces failures by 15% with only one additional candidate dra

---

### [138] SCULPT: Selective Consensus Unlearning via Layer-Scaled Pooled Task-Vectors for Trustworthy Vision Transformers

**链接**: https://arxiv.org/abs/2612.04689
**作者**: Martinus Grady Naftali and Rajshree Rai and Duy Cao and Bogdan Iancu and Natalia D\'iaz-Rodr\'iguez
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models trained on web-scale corpora can internalize sensitive, proprietary, or potentially hazardous visual concepts. After deployment, suppressing such concepts through full retraining is often computationally prohibitive. Prior work negates fine-tuned task vectors in parameter space, a gradient-free editing step given fine-tuned checkpoints. Existing sign-consensus methods estimate task vectors from multiple models fine-tuned under different hyperparameters, keep only components with consistent signs across models, and unlearn by subtracting the aggregated vector from the original model. Although effective, this rule is overly restrictive: if any model disagrees in sign on a coordinate, that coordinate is discarded. To address this, we introduce SCULPT (Selective Consensus Unlearning via Layer-scaled Pooled Task-vectors), a post-hoc framework for domain-level visual concept unlearning that reuses checkpoint pools from fine-tuning sweeps. SCULPT first applies a per-c

---

### [139] Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit

**链接**: https://arxiv.org/abs/2612.04593
**作者**: Azanzi Jiomekong, S\"oren Auer
**来源**: cs.AI cs.DL
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This position paper argues that: "scholarly communication should transition from static PDFs to Scientific World Models (SWMs)." Recent advances in foundation models have significantly improved the ability of machine learning (ML) systems to process and generate scientific text, enabling new paradigms in artificial intelligence (AI) for science, literature understanding, and retrieval-augmented reasoning. In parallel, knowledge graphs (KGs) and ontologies reflect a growing demand for structured and machine-interpretable representations of scientific knowledge. However, current approaches still treat scientific literature primarily as static PDFs or embeddings, thereby failing to represent its underlying epistemic structure-namely, scientific claims, causal dependencies, uncertainty, and provenance. We argue that this limitation is fundamental: scientific knowledge is not a collection of independent documents, but a dynamically evolving system of interacting claims and evidence that sho

---

### [140] SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning

**链接**: https://arxiv.org/abs/2612.06289
**作者**: Aditya Dutt, Rong Xue, Benjamin J Kolligs, Junjie Ye, Yuliang Guo
**来源**: cs.RO cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robotic foundation models require post-training for contact-rich manipulation, ideally in one multi-task policy instead of per-task specialists. Yet simply pooling task data often collapses precision skills and leaves positive transfer unrealized. Analyzing how cross-task gradients interact during post-training reveals two properties. First, transfer flips sign across action-denoising noise levels: tasks that aid coarse motion at high noise can interfere with fine control at low noise. Second, transfer differs across vision, language, and action modules: tasks cooperating in one module can clash in another, while larger modules mask these local clashes in the whole-model gradient. Guided by these findings, we present SuGA (Surgical Gradient Alignment), an online post-training framework with zero inference overhead. On the forward pass, a constrained controller jointly schedules task probabilities and per-task noise distributions without degrading individual tasks. On the backward pass,

---

### [141] Fit2Mix: Zero-Shot Time Series Forecasting with 2k Parameters

**链接**: https://arxiv.org/abs/2612.04974
**作者**: Xiang Ao, Fanda Fan and Jianfeng Zhan
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Universal zero-shot time series forecasting requires a single shared model to handle heterogeneous sampling frequencies, lookback lengths, and horizons across domains. From a Bayesian decision view, experience-driven forecasting seeks future trajectories with maximum posterior support given observed history. Existing Time Series Foundation Models (TSFMs), however, entangle pattern and reliability matching with local dynamics extrapolation in one high-capacity backbone, incurring heavy parameter and computational overhead. We argue that local dynamics (periodicity, damped trends, and short-term residuals) vary continuously across series and are best extrapolated on the fly from the visible lookback window, whereas reliability-matching rules based on historical backtesting and sample support transfer cleanly across domains. Following this principle, we propose Fit2Mix, concentrating all cross-source pretraining into a hierarchical matching readout of only 2,430 (2.4K) shared parameters. 

---

### [142] CLIFO: A clinically guided foundation model for multi-level analysis of retinal optical coherence tomography

**链接**: https://arxiv.org/abs/2612.05558
**作者**: Jos\'e Morano, Botond Fazekas, Taha Emre, Georg Faustmann, Pengwei Wang, Stefan Sacu 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Optical coherence tomography (OCT) is fundamental for diagnosing retinal diseases. Manual analysis requires inspecting each B-scan of the OCT volume and integrating the findings. This process is highly laborious, limiting the full exploitation of OCT data in daily practice. While OCT foundation models (FMs) have shown great potential, they are limited either by their reliance on generic self-supervised learning (SSL), or their inability to process volumetric data. Here, we present CLIFO, a clinically guided FM for OCT. CLIFO is pretrained on a dataset with 350,000 volumes and 78,000 curated clinical reports using a two-stage process reflecting the hierarchical nature of OCT data and the clinical workflow. First, a B-scan encoder is trained by combining SSL and pseudo-label supervision. Then, a volume feature encoder learns to integrate B-scan features by predicting clinical reports. We evaluated CLIFO's representations at all levels of the OCT data hierarchy (local, B-scan, and volume)

---

### [143] RAPID: How to distill models in-domain (fast)

**链接**: https://arxiv.org/abs/2612.06138
**作者**: Felix B. Mueller, Jan F. Meier, Alexander Ecker, Timo L\"uddecke
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models provide strong general-purpose features, but their size and compute requirements make them impractical for many real-world deployments. At the same time, typical application domains often require only a fraction of the foundation model's capabilities. This mismatch makes in-domain distillation attractive: rather than preserving generality, a foundation model is compressed into a compact specialist for the target domain. Existing distillation methods, however, are compute-intensive and utilize large generic datasets, making distillation prohibitive for data- and compute-constrained practitioners. We present a simple recipe for fast distillation on small data that combines progressive resolution scaling, token dropping, and multi-layer feature distillation. Our approach outperforms state-of-the-art models on ImageNet distillation with 5x less compute. We show in-domain distillation of a ViT-S from scratch on 7k to 197k samples to work surprisingly well. It outper

---

### [144] The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization

**链接**: https://arxiv.org/abs/2612.05476
**作者**: Lining Hu, Ting Liu, Yuzhuo Fu
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tokenized time-series foundation models quantize continuous values into a finite vocabulary before sequence modeling. We develop a finite-sample theory of how large that vocabulary should be, separating input resolution (how finely history is read) from output resolution (how finely forecasts are stated). The central difficulty is that the vocabulary also partitions the training sample across discrete contexts: a worst-case analysis charges for every representable context, yet real series occupy only a small, nonuniform fraction. Our Wasserstein risk bound charges instead for occupancy -- how often each context actually occurs -- with rate-matching lower bounds, and balancing estimation against distortion yields, for fixed-range scalar grids, the vocabulary scaling law $B^* \asymp n^{1/(d+2)}$, where $d$ is the occupancy dimension of the context stream. A second theorem prices the output side: estimators that reserve a fixed prior mass on every output cell regardless of the data admit 

---

### [145] GMPP: Geometry-Aware Multi-Prototype Prompting for Training-Free Cross-Domain One-Shot Medical Image Segmentation

**链接**: https://arxiv.org/abs/2612.05237
**作者**: Chuang Jia, Jian Xue, Xiuyuan Zhu, Shun Mao, Zihao Huang, Meng Yang 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-domain one-shot medical image segmentation aims to delineate anatomical structures in unseen target domains using one annotated support example. Existing methods commonly require medical source-domain training, whereas training-free approaches must overcome the natural-to-medical gap of foundation models, which can impair support representations and prompt selection. We propose Geometry-Aware Multi-Prototype Prompting (GMPP), integrating frozen DINOv2 and Segment Anything Model (SAM). GMPP fuses intermediate DINOv2 layers for transferable structural features. Adaptive regional prototypes are constructed by clustering support foreground tokens in a graph-diffused space and averaging the original features within each cluster. The resulting query prior guides two independent SAM prompts: a top-1 point for localization and a support-area-guided box for extent estimation. The smallest-area multimask candidate is retained for each prompt, and inside--outside DINO contrast selects the f

---

### [146] FirePFN: Fast In-Context Representation Encoding For Scaling Tabular PFNs

**链接**: https://arxiv.org/abs/2612.05628
**作者**: Felix Koch, Sasa Mladenovic, Marius Lindauer, Benjamin Tischler, Marcel Wever
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) have largely superseded boosted trees on predictive tabular machine learning (ML) tasks. However, their improved predictive performance has come with slower inference times, limiting their scalability to larger datasets. Most proposed approaches to mitigate this issue fail to address its root cause, i.e., the underlying transformer-induced quadratic complexity in the number of rows. Meanwhile, those that tackle row-wise complexity suffer a significant performance drop. This paper introduces FirePFN, the first state-of-the-art open-source TFM that scales linearly in the size of training data. Pre-trained solely on synthetic data, FirePFN performs competitively with alternatives such as TabICLv2 or LightPFN, while yielding the lowest end-to-end inference times and scaling to datasets of up to 450M training rows. FirePFN lands on the Pareto-optimality front of major tabular benchmarks: TabArena, TALENT, BeyondArena, and RamanBench. Its scaling capabilities

---
