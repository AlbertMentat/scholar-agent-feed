# 📑 论文索引 - 2026-12-16

共 481 篇论文

---

### [1] InnovatorVL-v2: A Multimodal Large Language Model for Scientific Discovery and Industry

**链接**: https://arxiv.org/abs/2612.21257
**作者**: Tianle Niu, Junjie Chen, Yuhang Han, Qinming Zhou, Delin Mao, Haocong He 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce InnovatorVL-v2, a dense 9B-parameter multimodal model built on Qwen3.5-9B-Base that strengthens both general and scientific understanding through a training pipeline centred on systematic curation of public multimodal corpora. The training pipeline combines data selection, instruction synthesis, mixture optimisation, and token-level credit assignment. Recursive self-improvement guides data scoring and retention-range search for continued pre-training. For supervised fine-tuning, failure-guided synthesis creates evidence-grounded instructions for problem types identified from development-set errors. Accepted synthetic examples are combined with original instructions before joint selection using the same curation procedure. Rank-based mixture optimisation then adapts MergeMix's model-merging proxy to select proportions for the retained data using within-benchmark ranks. For reinforcement learning, we introduce Visual Evidence-Calibrated Reinforcement Learning (VEC-RL), which

---

### [2] QoSkill: Unifying Skill Selection and Execution for QoS-Aware LLM Agents

**链接**: https://arxiv.org/abs/2612.19887
**作者**: Jingyuan Zheng, Dongjing Wang, Xin Zhang, Haoxuan Li, Kai Wang, Hao Chen 等 (10 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Completing complex tasks with large language model (LLM) agents requires turning reusable capabilities into reliable results with efficient resource use. Skills encapsulate specialized knowledge and workflows. Their delivery quality and resource consumption depend not only on functional relevance, but also on suitability for current requirements and how they are used during execution. Existing retrieval and autonomous execution methods enable agents to discover and use relevant Skills. However, pre-selection assessments of applicability and cost need to remain linked to subsequent actions to avoid incorrect deliverables and repeated work caused by overlooked usage guidance. We propose QoSkill, a quality-of-service (QoS)-aware agent architecture that connects Skill selection and execution through updatable use bindings. When selecting Skills, QoSkill jointly considers task requirements, usage conditions, and reading costs. During execution, it checks actions against previously read guid

---

### [3] Development and Empirical Evaluation of an LLM-Based Review Support System for University Mathematics Entrance Examinations

**链接**: https://arxiv.org/abs/2612.19215
**作者**: Shintaro Mori, Yuto Nogata, Haruto Saito
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We developed EXAMCHECKER, a large language model (LLM)-based review support system for mathematics entrance examination problems. It divides review into stages, controls the information available to each stage, and records inputs, outputs, and execution conditions for traceability and verification. We conducted ten runs per model in Standard mode using locally deployed Qwen3.8:27B and cloud-based GPT-6 Luna, comparing M0 without and M1 with an AI-generated independent solution. The evaluation included 24 problems (60 subquestions) from two years of Hirosaki University mathematics entrance examinations and eight mutation cases (24 subquestions), including the original case (Case 0), derived from a single original problem and answer. For the 24 published examination problems and their target answers, both models had a false positive rate (FPR) of 0% in mathematical assessments; uncertain and missing judgments were excluded from the denominator. In the mutation experiment, GPT-6 Luna dete

---

### [4] Beyond the Verdict: Strengthening LLM Code Judges with Specification-Driven Evidence

**链接**: https://arxiv.org/abs/2612.21269
**作者**: Salma Roshdy Aly, Hussein Assaf, Ziad Kobt
**来源**: cs.SE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reference-free large language model (LLM) judges assess code correctness without execution, test suites, or reference implementations. However, their reliance on interpreting candidate programs makes them susceptible to overlooking subtle functional defects. Inspired by perceptual decision-making and top-down program comprehension, we propose the TopDown method (TDM), a training-free approach that strengthens existing LLM code judges through specification-driven evidence. TDM separates expected program behavior from simulated execution: specification-only agents predict expected outputs for concrete inputs, while code-tracing agents infer the corresponding program outputs without execution. Discrepancies trigger bidirectional feedback, allowing both sides to reassess their outputs without access to the opposing answer. Persistent discrepancies are weighted according to their estimated reliability and incorporated into the judge's original verdict. Preliminary experiments on HumanEvalPa

---

### [5] Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp

**链接**: https://arxiv.org/abs/2612.21445
**作者**: Aravindan Ilango, Miriam Pena, Iurii Chuiko, Hanlong Zheng, Mike McCall, Aparup Banerjee 等 (7 人)
**来源**: cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes across fragmented tools. Large language model (LLM) agents that interleave reasoning with tool calls suit this iterative, evidence-driven diagnosis. Yet, although coding agents are widely adopted and studied, operations agents remain harder to deploy: they act on live production systems and lack readily available ground truth. This paper presents WaOps, an LLM-based system for investigations and operations, deployed at WhatsApp, which serves more than three billion people through more than a hundred distributed services. WaOps investigates infrastructure alerts as they fire, handling thousands each month, and assists engineers with routine operational tasks. It maintains operational knowledge as version-controlled

---

### [6] An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining

**链接**: https://arxiv.org/abs/2612.24264
**作者**: Mingkang Zhang, Wenlei Xiao, Songyuan Xue
**来源**: cs.CE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what was planned for it, and how execution compared with the plan. This paper presents a large language model (LLM) agent harness for plan-execution question answering in STEP-NC-based CNC machining. The harness is the program around the LLM. It processes and checks the data, while the model only interprets the question and writes the answer. The harness links the STEP-NC plan and the execution data through the workingstep. It gives the agent typed query tools that return evidence, reports data availability and checks the numbers in each answer. We evaluated it on 1245 automatically scored questions over 24 machining tasks from four production machine tools with different CNC systems. The harness answered 97.5% correc

---

### [7] Hidden Confidence: Certified LLM Judgment via Adaptive Representation Search

**链接**: https://arxiv.org/abs/2612.24822
**作者**: Yanji He, Tao Zhong, Wei Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model (LLM) grades answers, which grades can we accept without human review? At similar levels of confidence, some grades closely match human scores while others differ sharply. Certified Adaptive Representation Search (CARS) trains several predictors to estimate this gap from the frozen model's hidden states. Each ranks grades by predicted error, smallest first. Reviewers score one random sample per batch. CARS uses this audit to test how far down each list it can go while limiting the average error. It stops at the first failed test on each list and selects the largest group that passes. Across five benchmarks, each audit covered 350 source items (5%) and all their grades. We set the limit on mean normalized absolute error to 0.30. The probability that CARS certifies any group above this limit is at most 0.10. Over 300 paired in-distribution audits, we measured the share of unaudited grades we could accept. It averaged 0.152 with output-token entropy, 0.246 with

---

### [8] WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring

**链接**: https://arxiv.org/abs/2612.21949
**作者**: Benjamin Lieber, Shmuel Amar, Ido Dagan, Ori Shapira, Yufang Hou, Sebastian Maximilian Dennerlein 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Writing is increasingly performed with the assistance of large language model (LLM) agents. In source-grounded writing, these agents mediate the whole path from sources to draft, reading the sources, selecting content and writing it, so writers engage with synthesized prose rather than primary sources. This erodes their knowledge of the sources, obscures control over what enters the draft, and reduces the author's trust in the accuracy of both content and citations. To bridge these mediation gaps, we present WriTrace, a source-grounded writing system built around a shared, editable content map. Its hierarchical, passage-linked bullets, co-edited by the writer and the agent, support writers' source knowledge, control over the information flow, and trust, keeping all content traceable across the sources, the content map and the draft. In a within-subjects user study (N=14) against a chat-and-canvas baseline, participants preferred WriTrace and reported greater knowledge of the sources, c

---

### [9] LokoKotha: Model, Not Culture, Shapes LLM-Generated Folk Narratives for Twelve Bangladeshi Communities

**链接**: https://arxiv.org/abs/2612.20122
**作者**: Adib Sakhawat, Fardeen Sadab, Md. Rowshon Jahid, Farjana Rahman
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model writes a folk tale for a particular community, does the community shape the story, or does the model? We test the hypothesis that current models flatten culture, each writing its own kind of story and attaching community names to it rather than rendering distinct cultural worlds. We introduce LokoKotha, a fully crossed corpus of 599 Bangla folk stories generated by five LLMs for twelve Bangladeshi communities and ten story types. Four annotators, two of them professors of folklore, rated every story on four dimensions (9,584 judgments, Krippendorff's $\alpha$ = 0.81-0.87). The best model averages 2.79 of 5. Model identity explains 24$\times$ more rating variance than the target community, and no community is consistently harder than another. Cultural differentiation is largely lexical and unrelated to judged authenticity; the model whose stories are easiest to attribute to their community is rated fourth of five. Community-specific substance is omitted rathe

---

### [10] From LLM Simulations to Targeting Decisions:Cross-Group Calibration

**链接**: https://arxiv.org/abs/2612.23922
**作者**: Zhenkang Peng, Ying Rong, Renyu Zhang
**来源**: stat.ML cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With few experimental observations per customer group, firms may overlook profitable targeting opportunities. We develop Cross-Group Calibration (CGC), which pools differences between observed outcomes and large language model (LLM) predictions to correct group-specific treatment effect estimates. Under linear calibration, we show that CGC outperforms within-group calibration in total targeting reward with probability approaching one as the number of groups grows. This result holds at a fixed sample size per group when groups with the same observed characteristics need sufficiently similar corrections and each group has enough paired LLM predictions. We also derive a lower bound on the expected reward gain for a fixed number of groups. We evaluate CGC with two LLMs using 30 labeled Expedia searches in each of 18 groups. With either model, linear CGC captures about 11% of the optimal reward estimated from the full public sample. Within-group calibration and decisions based on experiment

---

### [11] HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler?

**链接**: https://arxiv.org/abs/2612.20086
**作者**: Krishna Rani and Jennifer D'Souza
**来源**: cs.AI cs.CL cs.CV cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce HighSchoolBench, a multimodal benchmark of 9,856 authentic multiple-choice and open-ended questions from 24 Grades 9--12 assessments and competitions across 11 subjects. It preserves required passages, equations, diagrams, charts, maps, and tables; 30.0\% are open-ended and 26.7\% require images. A reusable pipeline combines optical character recognition, source-specific preprocessing, large language model-based information extraction, and human validation. We evaluate 22 instruction-tuned and reasoning language and vision-language models in zero- and few-shot settings. Reasoning models lead on multiple-choice questions, but open-ended, image-based, and worked-solution tasks remain difficult, with inconsistent few-shot gains.

---

### [12] dMRI-Agent: An LLM-Driven Intelligent Agent for Automating Computational Diffusion MRI Workflows

**链接**: https://arxiv.org/abs/2612.22002
**作者**: Wei Zhang, Chengjin Li, Guanlin Huang, Yui Lo, Ye Wu, Li Yin 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Diffusion MRI (dMRI) is essential for characterizing white-matter connectivity and brain tissue microstructure, supporting a wide range of neuroscientific and clinical investigations. However, dMRI analysis involves complex computational workflows spanning data preprocessing, tissue modeling, connectivity analysis, and result interpretation, whose execution requires substantial domain expertise and coordination across heterogeneous software tools. Here, we introduce dMRI-Agent, a large language model (LLM)-driven intelligent agent system that automates dMRI processing and analysis through natural-language instructions. dMRI-Agent incorporates an expert-guided protocol design that integrates domain-specific knowledge and established analysis practices to guide and constrain agent decision-making. Further, dMRI-Agent adopts an adaptive Planner--Executor architecture that separates global workflow planning from stage-level execution, mitigating contextual burden and improving computationa

---

### [13] Beyond News Sentiment: Decoupling Fact, Belief, and Price for Uncertainty-Aware LLM Trading

**链接**: https://arxiv.org/abs/2612.19943
**作者**: Xinyue Shen, HaoWen Deng, Xiaoling Hao
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) trading agents increasingly process breaking news and social streams, yet text-mediated pipelines conflate claim veracity, echo-amplified crowd belief, and market pricing, causing costly hype chasing or panic selling. We observe that sustainable event-driven edge arises not from raw sentiment, but from explicit gaps among grounded facts, crowd consensus, and priced-in expectations, paired with restraint under thin margins. Accordingly, we propose \textbf{FBPA} (\textbf{F}act--\textbf{B}elief--\textbf{P}rice--\textbf{A}ction), a cognitively decoupled multi-agent framework combining LLM reasoning with supervised numerical control across causal snapshots. FBPA estimates 3-month event corroboration probabilities via a supervised text-based estimator, aligns crowd belief and market-implied expectations onto $[0,1]$ to expose hype and mispricing probability gaps, and pairs centralized managerial auditing with an asymmetric friction-aware execution policy. Evaluated

---

### [14] LLM Inference as a Learning Rule: Neural Weight Adaptation from Scalar Feedback

**链接**: https://arxiv.org/abs/2612.22787
**作者**: Zihe Zhao, Yutao Yue
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can inference serve as the update rule of a training loop? We place a large language model (LLM) where an optimizer such as Adam normally sits: at every step it reads the evaluated weight vectors with their scalar losses and writes the complete next weight vector, and every valid proposal is executed, whether the loss falls or rises. The LLM sees no examples, labels, or gradients, and the adapted network runs forward passes only. Across three function-fitting targets, six initializations, and two history conditions, a 25-parameter ReLU network receives 1,400 updates in each of 36 trajectories, and the loss keeps falling throughout. The network is small by design, so that each decision can be checked against exact references. The returned loss steers the next step: when 200 recorded requests are sent once as recorded and once with the sign of the last loss change flipped, the LLM reverses its previous step in 67.0% of the replies shown a rise and in 7.5% of those shown a fall. Large dro

---

### [15] DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems

**链接**: https://arxiv.org/abs/2612.23651
**作者**: Seokjin Hwang, Kiwan Maeng
**来源**: cs.CR cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix im

---

### [16] Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation

**链接**: https://arxiv.org/abs/2612.20691
**作者**: Kunal Kunal, Norbert Fuhr, Andrea Papenmeier
**来源**: cs.IR cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> E-commerce product ranking systems traditionally rely on aggregate star ratings, which fail to capture the diverse needs of users with different usage contexts. In this paper, we present AspectRank, a framework that enriches product ranking with purpose-aware ratings derived from large language model (LLM) annotations of user reviews. We collect a dataset of 50,949 reviews covering 4,834 products from major e-commerce platforms. Using an LLM, we automatically annotate each review with one of six user-purpose categories -- Student, Gaming, Professional, Creative, Travel, and Personal -- validated against 1,500 manual annotations from two independent annotators (inter-rater Cohen's kappa = 0.55; LLM-human agreement = 64.7%, kappa = 0.58). We then compute purpose-aware ratings per product by aggregating review-level purpose signals via a weighted scoring formula that accounts for review count, purpose-specific rating, and overall product rating. To evaluate the practical utility of Aspect

---

### [17] What's Lost in Leaderboards? Use-Case-Specific Criteria for Preference-Based LLM Leaderboards

**链接**: https://arxiv.org/abs/2612.23694
**作者**: Rachel M. Kim, Megan Li, Anna Kawakami, Fernando Diaz, Hoda Heidari
**来源**: cs.CL cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human preference-based leaderboards have become a central approach for evaluating generative AI (GenAI) models. However, these leaderboards record only which response users prefer while obscuring the reasons why, limiting the interpretability, usefulness, and validity of rankings. In this paper, we investigate the criteria underlying binary preference judgments in leaderboard-like settings across three common large language model (LLM) use cases: searching for specific information, editing provided text, and reflecting on personal relationships. Using an exploratory mixed-methods design combining 24 think-aloud interviews and a survey of 448 LLM users, we derive and validate comprehensive evaluation criteria for each use case. We find that most criteria are unique to specific use cases, rather than shared across use cases. Through a comparative analysis, we find that users surface unique criteria which are neither captured in previous papers nor derivable using computational methods fr

---

### [18] AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.22073
**作者**: Donghwa Kang, Mingyu Jun, Doohyun Kim, Hyeongboo Baek, Brent ByungHoon Kang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based multi-agent systems (MAS) achieve high accuracy by assembling agents with diverse roles, much as humans collaborate. However, overly fine-grained roles cause agents to behave inefficiently, and token usage grows disproportionately relative to the resulting accuracy gains. Existing methods optimize a MAS by generating or removing nodes and edges, but they treat each role as an atomic unit and thus cannot consolidate multiple roles into one. We introduce role merging as a new paradigm for LLM-based MAS optimization, and propose AgentMerge, which merges multiple roles into a single composite role to reduce token usage while preserving the functionality of each agent. AgentMerge learns which roles to merge offline in a topology-agnostic manner, and at runtime further merges agent nodes with similar outputs without additional training, exploiting the given topology. Extensive experiments across six benchmarks with Deepseek-V3 as the backbone LLM show thatAge

---

### [19] Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving

**链接**: https://arxiv.org/abs/2612.22271
**作者**: Sheng Xiang, Zihe Wei, Longbin Lai, Dawei Cheng, Zhengping Qian, and Ying Zhang
**来源**: cs.DC cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) serving deployments jointly involve scheduling, parallelism, KV cache management, and speculation, with optimal settings sensitive to workload, hardware, and HBM KV spilling. Empirical tuning demands long-term dedicated cluster reservations, while existing simulators suffer from fundamental computation-model mismatches: operator-level methods sum isolated operator latencies even though production engines fuse kernels into CUDA graph launches, and coarse-grained serving simulators neglect cross-tier KV data movement. We introduce TierSim, a KV-cache-native execution simulator that treats cache state as core execution state instead of a naive bandwidth term. TierSim models individual cache blocks as first-class objects aligned to recorded CUDA graph timelines, tracks blocks via versioned handles, orchestrates block migration across contended memory tiers with standardized primitives, synchronizes compute stages through hyperedge barriers over required blocks, a

---

### [20] Hierarchical Sim-GraphRAG for LLM-Assisted Conceptual Design of a Dual-Arm Space Robot Capturing Tumbling Targets

**链接**: https://arxiv.org/abs/2612.22023
**作者**: Hyeon-Ho Yang, Keon-Ik Jang, Eun-Ho Jung, Jae-Hung Han
**来源**: cs.AI cs.RO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conceptual design of a free-flying dual-arm space robot for tumbling-target capture requires multibody dynamics (MBD) simulations across diverse mission conditions. High solver cost restricts the number of design of experiments (DOE) cases evaluated at the early design stage. Conventional surrogate models and key performance indicator (KPI) tables also reduce time-history data to summary metrics that omit contact sequences and joint saturation behaviors. This study presents a hierarchical Simulation-Graph Retrieval-Augmented Generation (Sim-GraphRAG) framework for large language model (LLM)-assisted conceptual design. The framework combines a three-layer nondimensional DOE of feasible arm geometries with a simulation property graph that connects KPIs and phase-partitioned contact histories through group summaries, paired comparison links, and contact-posture links. Comparative evaluations with two commercial LLMs assess Sim-GraphRAG against KPI-table querying, dense text retrieval, and

---

### [21] ConServe: Decoupled Prefill-Decode Power Management as Load-Adaptive Orchestrator for High Throughput LLM Serving

**链接**: https://arxiv.org/abs/2612.21567
**作者**: Zhuopeng Wang, Minxian Xu, Yan Wang, Zhengkun Liu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prefill--decode (PD) disaggregation has emerged as the dominant architecture for large language model (LLM) serving, separating the compute-bound prefill and memory-bound decode phases onto dedicated GPU instances. However, our profiling reveals an overlooked inefficiency: the decode instance remains stalled on memory bandwidth for most of its execution yet continues to draw near-peak power. Because decode is memory-bound, raising power or frequency yields negligible latency improvement. We present ConServe, a cross-instance power orchestration framework that reclaims this wasted energy while preserving service-level objectives (SLOs) under high load. ConServe keeps the prefill instance at peak power for low time-to-first-token, while dynamically adjusting the decode instance's power based on the composition of in-flight requests. It employs conformal prediction to produce distribution-free decode-length intervals that provably bound SLO-violation rates, uses model-predictive control t

---

### [22] Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games

**链接**: https://arxiv.org/abs/2612.23339
**作者**: Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Bo Su, Ziyao Chen
**来源**: cs.CR cs.AI cs.LG cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and o

---

### [23] A Collaborative Thing-Edge-Cloud Architecture for the Agentic AI-Enabled Metaverse

**链接**: https://arxiv.org/abs/2612.19090
**作者**: Zijian Long, Haiwei Dong, Abdulmotaleb El Saddik
**来源**: cs.MM
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The integration of agentic AI into the metaverse enables the transformation of static virtual environments into persistent and autonomous systems endowed with continuous perception and adaptive decision-making. This paper proposes a unified thing-edge-cloud architecture for agentic metaverse deployment that coordinates heterogeneous learning-based agents and multimodal large language model (MLLM)-based agents across system layers. At the edge layer, a multi-agent deep reinforcement learning (MADRL)-based adaptive bandwidth allocation strategy is developed to optimize streaming performance under dynamic network conditions, achieving at least a 14% improvement in user quality of experience (QoE) over representative streaming baselines. At the cloud layer, we introduce a metaverse-oriented benchmarking framework for evaluating the scene understanding capabilities of MLLMs. Fourteen representative MLLMs are systematically benchmarked through pairwise comparisons using an MLLM-as-a-judge pa

---

### [24] CKKStream: Memory-Efficient Fully Homomorphic LLM Inference via Quantized Plaintext Streaming

**链接**: https://arxiv.org/abs/2612.19702
**作者**: Yongwoo Oh, Hyoungshick Kim
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fully homomorphic encryption (FHE) can protect user inputs during large language model (LLM) inference, but existing systems do not scale to modern checkpoints. CKKS encoding expands public model weights to hundreds of gigabytes, and a single polynomial approximation per nonlinear operator must span the widest range the whole network produces, spending multiplicative depth and forcing the bootstrapping that dominates latency. We present CKKStream, a checkpoint-compiled FHE inference system for the public-model setting, where model weights are public but user inputs and intermediate activations stay encrypted. Its quantized plaintext streaming stores CKKS weight plaintexts as narrow pre-RNS coefficients and materializes the level-specific residue-number-system representation only when each weight is used. Its softmax, SiLU, and RMSNorm operators take a separate compiled domain per layer and head, so each operator spans only its own range, cutting normalization depth to 14 and softmax no

---

### [25] Learning Coordination from Drift in LLM-Based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.20517
**作者**: Sangeun Park, Guhyeon Kang, Minhae Kwon
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes

---

### [26] Estimating LLM Serving Latency Near and Beyond the Training Data

**链接**: https://arxiv.org/abs/2612.25078
**作者**: Yasmin Moslem, John D. Kelleher
**来源**: cs.PF cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured. In this work, we investigate how the error of such estimates changes when the GPU, the model, or the deployment's configuration differs from the training data, and how much one measured run on the target GPU improves them. We predict time per output token (TPOT) with a roofline bound computed from public specifications and with learned corrections to it. We hold out GPUs, GPU families, models, and attention designs from 3,286 runs of the public InferenceX benchmark. We then test the methods blind on five batches of our own measurements on eleven GPUs, released as ServeRoofline-Bench. Near the training data, the learned methods have median TPOT errors of 11.7 to 12.4%, against 68.5% for the bound. On our runs, corrections trained on InferenceX alone overestimate latency on about nine runs in ten. Most InferenceX runs serve large models on four or eight G

---

### [27] LLM Agents for Clinical Communication Training: Voice-Based Patient Simulation and OSCE-Style Assessment

**链接**: https://arxiv.org/abs/2612.20856
**作者**: Jiawei Xu, Xu Yang, Chiawei Lu, Shraddha Patil, Haoyang Wang, Reyhaneh Hosseinpourkhoshkbari 等 (10 人)
**来源**: cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Difficult clinical conversations require clinicians to attend to patients' emotions, personal circumstances, and concerns while explaining medical information. Clinical communication training has traditionally used human standardized patients to rehearse these encounters. Advances in generative artificial intelligence now enable natural-sounding, real-time voice interaction, creating opportunities for more accessible patient simulation. In this work, we develop a platform for clinical communication training with three large language model (LLM)-based agent roles: a configurable patient simulation agent for voice encounters, an Objective Structured Clinical Examination (OSCE) assessment agent, and a feedback coaching agent. Each patient simulation agent's prompt defines the patient's background, knowledge boundaries, disclosure rules, and emotional responses while preserving the patient role. We illustrate the platform through a course in patient-centered goals-of-care communication. Th

---

### [28] Coordinated Participatory Sensing in Cities through Large Language Model Agents

**链接**: https://arxiv.org/abs/2612.23952
**作者**: Xusen Guo, Mingxing Peng, Hai Yang, Fan Zhang, Flora Salim, Jun Ma 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities, using role-specific large language model (LLM) agents to coordinate route generation, participant recruitment, and plan adaptation under explicit mobility and environmental constraints. We evaluate CoSense in mobility-grounded simulations using vehicle and bicycle-sharing data from five cities. Across three task scales, the framework improves coverage utility by 6.8--16.9% over comparison methods, with clearer gains in medium and large settings. Cross-city analyses indicate spatial coverage gains depend on available mobility opportunities, while repeated-task experiments reveal differences between recruitment balance and participant travel burden. CoSense also adapts feasible sensing plans to changing partici

---

### [29] Measuring Contextual Privacy in Post-Trained LLM Agents: From Probabilistic Decisions to Tool Actions

**链接**: https://arxiv.org/abs/2612.19624
**作者**: Siyang Liu, Yanni Han, Bo Li, Wenqi Wei
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language model (LLM) agents increasingly access and transmit information through external tools, ensuring that their actions comply with context-specific privacy norms has become a critical challenge. Given a task, an agent retrieves task-relevant information and determines whether requested information transmission is permitted. It then either invokes an external tool or rejects the request. This work examines three components of this post-retrieval stage: the model's probabilistic decision to allow or deny a tool transmission, the subsequent tool action, and the corresponding action inputs. Existing privacy research grounded in contextual integrity (CI) examines either generated messages or executed tool actions. However, evaluating actions alone cannot distinguish incorrect privacy decisions from failures in actions or argument generation after a correct decision. Evaluating decisions alone may overestimate adherence to privacy norms during tool execution. To distinguish th

---

### [30] What large language model responses to psychological tests can support: stability and language effects on attitude and mental-state measures

**链接**: https://arxiv.org/abs/2612.24347
**作者**: Thi Phuong Anh Dang, Kangning Du, Ming Zhao, Ted Ruffman, Jie Kang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used in psychological research as stand-ins for human participants and as respondents to psychological tests. Such uses assume that LLM answers follow human response patterns, do not depend on the test's language and repeat when the test is repeated. To test these assumptions, 27 LLMs completed two social dominance orientation scales (SDO6 and SDO7(s)) and the Very Short Authoritarianism scale (VSA), with SDO6 also in Chinese, and 21 completed the Reading the Mind in the Eyes Test (RMET). Every item was presented five times in separate requests without conversation history. On average, the models rejected group-based hierarchy, more strongly than the human samples cited, and leaned slightly against authoritarianism; RMET accuracy (74%) was close to a published adult mean (equivalence not established). However, attitude scores varied less across models than across people, and responses to 11 of the 36 RMET items would not have met the criter

---

### [31] Agentic AI for Automated Foundation Model Analysis in HEP

**链接**: https://arxiv.org/abs/2612.19233
**作者**: Owen Huang, Qibin Liu, Yulei Zhang, Yuan-Tang Chou, Shih-Chieh Hsu, Yue Xu
**来源**: physics.data-an cs.AI hep-ex
**匹配关键词**: Foundation Models, LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The combination of large language model (LLM) agents and physics foundation models (FMs) opens up a new paradigm for particle physics analyses, bringing together the diversity of scientific objectives expressed in natural language and a unified representation of particle collisions learned from data. We realise this paradigm in EveAgent, a structured framework in which agents formulate human-readable analysis strategies and adapt a physics FM to the scientific task at hand. The workflow automates the technically demanding steps of FM application, including data preparation, task-specific model configuration, fine-tuning, and physics inference, while preserving physicist control through explicit analysis plans and independent review, with a persistent knowledge base supporting knowledge reuse across analyses. Using EveNet as the FM, we demonstrate both the ability to reproduce an established analysis of quantum correlations in dileptonic $t\bar{t}$ production and the applicability of th

---

### [32] CompJudge: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation

**链接**: https://arxiv.org/abs/2612.23734
**作者**: Nam Hyeon-Woo, Wenbin Ouyang, Ciprian Corneanu
**来源**: cs.CV
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Subject-driven generation (SDG) evaluation using multi-modal LLMs (MLLMs) provides better interpretability and stronger alignment with human judgment than traditional embedding-based methods. However, MLLM-as-a-Judge scores are limited in differentiating between error and error-free SDG images. In this paper, we propose CompJudge, which overcomes these limitations by introducing comparative capabilities to MLLM-as-a-Judge and recalibrating scores based on comparison results. To rigorously evaluate the correctness of SDG evaluators, we introduce CompILIAS, a diagnostic benchmark of triplets (reference, identity-preserving image, identity-degraded image) with verified binary ground-truth labels indicating whether the SDG image preserves the reference identity. We demonstrate improvements of SDG evaluation over existing approaches: 8.9pp on CompILIAS and 10.62--15.98pp on the DreamBench++ dataset. These improvements consistently generalize across diverse MLLM backbones and across subject 

---

### [33] An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification

**链接**: https://arxiv.org/abs/2612.22966
**作者**: Haoxuan Liu, Mingjiu Yang, Yaxuan Bo, Xuesong Shen, Liyuan Jiang, Ming Kong
**来源**: cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To address issues in applying large language model (LLM) agents to long-cycle mechanical design, such as knowledge retrieved via retrieval-augmented generation (RAG) not being enforced as computational prerequisites, unreliable representation of engineering states through dialogue history, outdated results propagating due to lack of dependency-aware failure mechanisms for parameter changes, and process standards relying on fragile prompting rather than code-level enforcement, this paper proposes an evidence-constrained multi-agent framework based on LLMs to support auditable mechanical design. The framework introduces a constructive auditability paradigm comprising three interrelated mechanisms: evidence admission rules, which require every parameter to carry source, justification, rationale, and lifecycle status before downstream propagation; a dependency-aware recursive failure mechanism that recursively flags affected computations and geometric data as expired upon input changes; an

---

### [34] The Commitment Tail: Do In-Flight LLM Requests Need Rescue When an Edge Digital Twin Goes Stale?

**链接**: https://arxiv.org/abs/2612.19471
**作者**: Tharun Kumar Korine Palli, Shilpa Golla
**来源**: cs.AI cs.DC cs.NI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Roadside and edge GPUs can serve large language model (LLM) queries for vehicles and IoT devices, with a cloud GPU for overflow. A digital twin of the edge can decide which requests the edge admits. An admitted request holds the edge GPU for its whole decode, so when another job slows the GPU, rebuilding the twin repairs only later decisions. The requests already committed to the edge form what this paper calls the commitment tail. This paper (1) splits the extra service-level objective (SLO) misses after a slowdown into in-flight, detection-delay and recovery cohorts against a paired run without the slowdown, (2) adds a rescue that moves running edge requests to the cloud at each slowdown alarm, chosen by expected SLO gain per cloud dollar within a budget, and (3) evaluates both on three days of the Azure LLM inference trace with latency profiles measured on a laptop GPU, a server GPU slice and a cloud GPU. On the server edge, no request in flight at the slowdown gained an extra SLO m

---

### [35] Self-Evolving LLM Counseling Agents with Auditable Human-in-the-Loop Control

**链接**: https://arxiv.org/abs/2612.23032
**作者**: Joongho Ahn, Moonsoo Kim
**来源**: cs.HC cs.CL cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents in client-facing services should improve without regressing on what already works, yet frequent revisions and shifting evaluation criteria make changes hard to trace. This paper presents a controlled self-evolution loop for LLM counseling agents and applies it to five employment counselors of a Korean artificial intelligence (AI) service. In each cycle, an AI coding assistant drafts revised counselor instructions; simulated clients converse with baseline and revised versions; a blind LLM judge, supplemented by code checks in later runs, scores the dialogues; and the revision is promoted automatically only if it passes decision rules stated before each run. Changes were tested singly, combined, then bundled into redesigns. Human reviewers set the direction of revisions and read the dialogues, and release is reserved for management. Forty-two runs, with the main comparisons re-judged under one rubric by judges from two vendors, address four research ques

---

### [36] More Than Meets the Eye: When Text Overrides Correct Visual Answers in Multimodal LLMs

**链接**: https://arxiv.org/abs/2612.20239
**作者**: Pinqiao Wang, Daiqing Qi, Wenhao Zhang, Lehan Yang, Tianlong Wang, Yiqing Yang 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A multimodal large language model (MLLM) can answer a question correctly from an image and then change its answer to the one given in a misleading note. We identify this phenomenon as Visual Overwrite. We then introduce EyeWitness to measure overwrites by pairing image-only and conflict responses for each of 12 models on 1,000 open-ended questions. A misleading note overwrites 15-77% of correct image-only answers across eight open models. When we compare questions that each model answers correctly with both the clear and blurred images, mild blur raises the mean overwrite rate from 41% to 55%. Verified edits that change the answer supported by the image reveal overwrites in both directions. Even on questions with an overwrite, adding the image generally shifts candidate scores toward the correct answer in seven of eight open models. In three models, activation patching most often restores a higher first-token logit for the correct answer than for the decoy when applied in late decoder 

---

### [37] TFM as Policy: Learning to Act in Context with Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.21758
**作者**: Xiao-Wen Yang, Jin Ye, Miao Zhou, Bei-Ning Ruan, Peng-Yu Hua, Ya-Jie Li 等 (9 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models used as policies (LLM-as-policy) enable reasoning and planning, but invoking autoregressive inference for every local action incurs substantial overhead. The promise of System 1+System 2 collaboration has attracted interest in fast System 1 models, yet existing approaches, such as JEV, rely primarily on LLMs. We introduce TFM-as-Policy, a fundamentally different paradigm in which frozen tabular foundation models (TFMs) acquire System 1 policies through in-context learning. Behavioral demonstrations form tabular context for action selection, with outcome conditioning where applicable. New interaction experience updates this context without gradient-based optimization. For complex tasks, an LLM serves as System 2, handling high-level decisions while the TFM executes local actions. We evaluate policy acquisition and context adaptation with TabPFN-3.5 and TabICLv2 on Atari and Meta-World. Context adaptation improves aggregate success for both models on their respectiv

---

### [38] Page Parcels: Reducing Memory Storage and Traffic Requirements for Lossless LLM Inference

**链接**: https://arxiv.org/abs/2612.21497
**作者**: Maxwell Michalec, Swamit Tannu, Gurindar S. Sohi
**来源**: cs.AR cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) inference places high demands on memory capacity and bandwidth through model weights and the key-value (KV) cache. We present Page Parcels, a memory-system organization that stores these data in a compact, bit-exact form and reconstructs native FP8 or BF16 values before computation. A fixed-width exponent code, an outlier stream, and unchanged sign and mantissa fields provide the evaluated lossless codec. The architectural contribution is the organization around that codec: independently decodable, variable-size chunks; chunk-vector indexing; packing of parcels across physical-frame boundaries; and shared metadata for offline-recoded weights and dynamically generated KV entries. Where Linearly Compressed Pages uses fixed-size compressed cache-line slots, Page Parcels uses independently decodable chunks of variable physical length and packs their parcels across frame boundaries. The design targets read-only weights and write-once KV chunks and requires operati

---

### [39] Dynamic Model Placement for Edge LLM Inference: Benefits and Operating Limits

**链接**: https://arxiv.org/abs/2612.19725
**作者**: Jiaming Cheng, Duong Tung Nguyen
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Dynamic model placement enables capacity-constrained edge large language model (LLM) services to reuse GPUs across models with asynchronous demand peaks, potentially reducing hardware requirements and cloud offloading costs. However, loading new model instances consumes network bandwidth, temporarily reduces inference capacity, and incurs costs that may outweigh the benefits of adaptation. We characterize the economic value of dynamic placement and identify the operating conditions governing its effectiveness. We formulate a joint optimization problem for dynamic model placement, request routing, cloud offloading, and energy management that explicitly captures instance-level loading costs and inference capacity losses. Through theoretical analysis of pooled GPU resources, We derive capacity thresholds characterizing when dynamic placement can accommodate model-demand peaks with fewer GPUs than static placement and establish sufficient economic conditions under which cloud offloading sa

---

### [40] Let Me Check: Reviewing and Revising LLM Constraints After Context Compaction

**链接**: https://arxiv.org/abs/2612.21553
**作者**: Kai Zheng
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Context compaction can disrupt constraints that users expect to persist across a task. Users need a way to review and revise the instructions retained for subsequent answers. We present an interface that exposes retained constraints as editable entries, links them to users' original messages, and offers optional answer previews to inform revision. A within-participant study with 12 participants compared ordinary chat, constraint review and editing, and review and editing with previews during paper-sharing tasks, using the same retention backend. Mean self-reported constraint-maintenance ratings were higher and workload ratings lower with review and editing; the preview condition showed further favorable descriptive differences alongside longer post-compaction task times. Together, ratings and revision cases support making retained constraints accessible and connecting their revision to concrete answers.

---

### [41] Before You Interpret the Profile: Validity Scaling for LLM Metacognitive Self-Report

**链接**: https://arxiv.org/abs/2604.17707
**作者**: Jon-Paul Cacioli
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [42] A Dynamic Fusion Large Language Model for Traffic Flow Prediction

**链接**: https://arxiv.org/abs/2609.11314
**作者**: Xue Qiu and Jianli Xiao
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [43] To Add Is Machine, To Delete Is Human: Measuring and Mitigating Deletion Avoidance in LLM Code Editing

**链接**: https://arxiv.org/abs/2607.28887
**作者**: Amir M. Ebrahimi, Mohammed Mehedi Hasan, Aaditya Bhatia, Gopi Krishnan Rajbahadur, Ahmed E. Hassan
**来源**: cs.SE cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] Human-LLM Workflows in Knowledge Engineering: Patterns, Design Dimensions and Opportunities

**链接**: https://arxiv.org/abs/2612.23005
**作者**: Lise Stork, Yihang Zhao, Antonio De Santis, David Corsar, Alexis Ellis, Arpita Gado 等 (10 人)
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge Engineering (KE) requires knowledge engineers and subject matter experts (SMEs) to collaborate effectively to translate human expertise into formal semantic representations, a process that is difficult, time-consuming, and costly. Hybrid workflows that integrate large language models (LLMs) with human expertise aim to combine the complementary strengths of each: seeking to enhance reliability while improving scalability. Fully realising this potential, however, requires a more systematic consideration of how work is decomposed, allocated, and coordinated across human and LLM agents. This paper examines hybrid human-LLM workflows through the lens of crowdsourcing and human-AI interaction research, two fields that have studied these questions extensively. We derive design dimensions and operationalise them as a coding scheme for annotating hybrid KE workflow papers. Our analysis of 25 papers reveals that in current practice, workflows are predominantly sequential pipelines orga

---

### [45] TrustJev: Separating Policy Authority from Untrusted Evidence in LLM-Based Decisions

**链接**: https://arxiv.org/abs/2610.34826
**作者**: Zhiwei Xu, Xuyang Liu, Xiaolin Peng, Weixian Deng, Jiabao Gao, Zirui Li 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] How Much of the Validation Gain of an LLM Machine-Learning Loop Is Real? Evidence from Known Data-Generating Processes

**链接**: https://arxiv.org/abs/2612.20287
**作者**: Raimondas Lencevicius (Microsoft)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In an LLM research loop, a language model repeatedly edits a training script, and the loop keeps each edit that improves a validation score. Because every decision reuses the same validation set, part of the reported gain may be overfitting rather than real improvement. This matters because users act on that gain. Audits that rescore it on another finite test set carry noise of their own, which limits how precisely they can say how much of the gain is real. We build tabular tasks from hidden, fully known data-generating processes. In these tasks, the exact probability of each label is known for every input, so the true quality of every model a loop submits is computed from these probabilities, out of the loop's sight. In 360 loops of one proposer on 12 tasks, most of the validation gain was real. Even with only 200 validation rows, 88% of it was true gain. Yet most kept edits did not truly improve the model beyond a small threshold fixed in advance. Overfitting grew in a small set of l

---

### [47] Residual Thinking Injection: Rethinking Soft Token Signals for LLM Reasoning Enhancement

**链接**: https://arxiv.org/abs/2612.14564
**作者**: Xuanbo Su, Guangyuan Dong, Tao Zhu, Hao Luo, Jiahui Qu, Kaijie Chen 等 (9 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection

**链接**: https://arxiv.org/abs/2612.23078
**作者**: Yichen Sun, Tailun Chen, Yan Wang, Liheng Zheng, Qirui Liu, Bingyu Zhu 等 (10 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have demonstrated remarkable capabilities, yet are vulnerable to generating harmful content, particularly when exposed to implicit malicious prompts that leverage seemingly innocuous terms with risk background knowledge. Existing guardrail approaches primarily focus on explicit harmful content but struggle with these implicit threats. We introduce the concept of Contextual Implicit Harmful Prompts and present ImplicitHarmBench, a novel benchmark of 10K prompts derived from 200 background events across 9 malicious categories that test guardrails' ability to detect implicit malice. Through causal analysis, we identify confounding factors in conventional guardrail approaches and propose PreGuard, a novel framework that incorporates external structured knowledge and reasoning paths as instrumental variables to overcome these limitations. PreGuard extracts entities from input prompts, retrieves associated background knowledge, and employs logical reasoning to as

---

### [49] VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents

**链接**: https://arxiv.org/abs/2612.23724
**作者**: Zenan Li, Ziran Yang, Mike He, Zhaoyu Li, Aarti Gupta, Kaiyu Yang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validat

---

### [50] Tracking Evolving Needs: Discovering and Naming Dynamic Intents in Customer Service Dialogues

**链接**: https://arxiv.org/abs/2612.19824
**作者**: Tzung-Sheng Lin, Shu-Yun Chen, Yun-Nung Chen
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Open-world dialogue systems must handle utterances with unseen intents, making new intent discovery (NID) an essential task. We propose a novel NID framework that integrates contrastive learning with frozen large language model (LLM) embeddings to produce discriminative representations while preserving pretrained generalization. The modular pipeline explicitly separates embedding generation, representation learning, and clustering, allowing flexible adoption of future advances in LLMs or clustering techniques. To enhance interpretability in practice, we introduce an automatic naming mechanism that assigns human-readable labels to discovered intents, a crucial yet often overlooked component for real-world deployment. In addition, we present a naming-based evaluation method that quantifies the alignment between system-generated and human-annotated intent names, directly reflecting the semantic quality of discovery results. Experiments on benchmark datasets and a challenging real-world mu

---

### [51] How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs

**链接**: https://arxiv.org/abs/2612.21585
**作者**: Ryoto Miyamoto, Itsunori Watanabe
**来源**: cs.HC cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent platforms hold tool calls for human approval, and LLM guardrails could cut this load by letting low-risk calls run unreviewed. We measure how many approvals such guardrails save on 1,540 approval requests that humans decided on a production agent platform. We show these requests to commercial and open LLMs of several families and sizes, prompted to judge the risk of each request. We assume that requests a guardrail lets through would run without approval, and count a false negative when the human had declined such a request. Guardrails traded saved approvals for false negatives. The strongest model skipped 33.2% of approvals but let through 13.1% of the declined requests. Letting no declined request through would have saved almost no approvals. The best guardrails ranked declined requests above approved ones better than chance (AUC up to 0.73), but not well enough to separate them. Nearly half of the approved requests that the strongest model held were daily client reports, which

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

### [53] When to Write, Revise, and Retire: Asset Lifecycle Management for LLM Agents

**链接**: https://arxiv.org/abs/2612.08291
**作者**: Yang Zhou, Chao Feng, Can Jin, Zihan Dong, Shiyu Zhao, Yuhan Xia 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [54] DramaGrow: A Regime-Aware Benchmark for Auditing LLM Judges of Multi-Episode Drama

**链接**: https://arxiv.org/abs/2611.09938
**作者**: Hui Zhang, Yibo Su
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] How Much Can Stealthy Insiders Degrade a Team of LLM Agents?

**链接**: https://arxiv.org/abs/2612.20397
**作者**: Harishankar Manoharan and Fabio Pasqualetti
**来源**: cs.MA cs.CR cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teams of LLM agents solve tasks cooperatively, which allows compromised or misaligned agents to degrade the outcome of a team through the messages that they send. We study how much such agents, called insiders, can degrade the outcome while remaining stealthy for a monitor. We measure stealth by the divergence between the runs of the team with and without insiders. We prove that, for a small divergence, the largest degradation is approximately the square root of twice the product of the divergence and the influence of the insiders, which measures how much the outcome varies with the messages that honest agents send in the positions of the insiders. The influence depends only on the honest team, and it can be estimated from honest runs. We also characterize the optimal policy of the insiders and the gain of collusion, and we derive a monitor that requires no knowledge of the policy of the insiders. Experiments with a team of agents that run open-weight LLMs to triage security alerts sup

---

### [56] When the Base Model Disbelieves the User: The Authenticity Gap in LLM Personalization

**链接**: https://arxiv.org/abs/2612.19334
**作者**: Amir Eskandari, Farhana Zulkernine
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) produce generic responses by default, while personalization aims to adapt the outputs to an individual user's preferences. A user's preferred style is difficult to articulate explicitly but easier to express through preferences over candidate responses, making Direct Preference Optimization (DPO) a natural approach. However, we show that standard per-user DPO underperforms supervised fine-tuning (SFT) on four of six tasks measured by two metrics each. We trace this failure to the base model, which serves both as the policy initialization and as the frozen reference model during DPO training. The base model assigns higher likelihood to generic responses than to users' authentic responses, creating what we call the Authenticity Gap. We hypothesize that DPO can improve its implicit reward by suppressing generic text without moving toward the target user. The limited per-user training signal is then spent there rather than on making the response more personal. 

---

### [57] Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning

**链接**: https://arxiv.org/abs/2612.05414
**作者**: Qunhui Zhang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] Parallelizing Tool Execution and LLM Generation for Low-Latency Agent Serving

**链接**: https://arxiv.org/abs/2603.18897
**作者**: Yifan Sui, Han Zhao, Rui Ma, Zhiyuan He, Hao Wang, Kaiqiang Xu 等 (9 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation

**链接**: https://arxiv.org/abs/2612.23106
**作者**: Samrudh Vandakudari, Pranav Aggarwal
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM threat-modelling tools are usually scored by coverage: the fraction of an expert's threat list that the model reproduces, as decided by an LLM judge. Coverage cannot tell a threat model written for this system from one that would fit any system. We add three cheap controls to an existing benchmark, ACSE-Eval: a swap test, which scores each output against a different system's expert list; a fixed checklist of 20 generic STRIDE cloud threats, scored like a model; and two model-free component templates that attach canned threats to the system's own components. Lenient coverage, our approximation of common practice, does not reliably separate the checklist from nine frontier and open-weight models: one judge ranks it first of ten, another eighth. Under a strict, component-aware judge, validated on near-miss decoys and in moderate agreement with adjudicated human labels (kappa 0.44-0.57), every model's swap-discounted specificity beats the checklist's by +0.43 to +0.68 on 20 pilot syste

---

### [60] From Stateless to Situated: Building a Psychological World for LLM-Based Agents

**链接**: https://arxiv.org/abs/2603.25031
**作者**: Boning Zhao, Clover Hu, Xinnuo Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] Team Navigator: An LLM-powered Facilitator for Group Deliberation in Multidisciplinary Team Meetings

**链接**: https://arxiv.org/abs/2612.12369
**作者**: Yueqing Xuan, Kacper Sokol, Danula Hettiachchi
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Crossing the Margin Cliff: Toward Relearn-Robust LLM Unlearning via Margin Calibration

**链接**: https://arxiv.org/abs/2607.27836
**作者**: Xiangyu Yin, Jiaxu Liu, Zhen Chen, Chih-Hong Cheng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] Would You Notice? How Users Respond When a Large Language Model Assistant Is Silently Updated

**链接**: https://arxiv.org/abs/2612.22758
**作者**: Zihan Chen, Di Zhu, Lei Nico Zheng
**来源**: cs.HC cs.AI cs.CL cs.CY
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Providers of AI assistants routinely replace the model behind an assistant's name without telling its users. Research on AI use, grounded in instance-based learning, holds that people learn a system from experience and adapt their use. We observe what users of a free chatbot service built on large language models did at seven unannounced replacements and two announced ones, dated by the service's public code history and observed in its public conversation logs (866,527 conversations, April 2023 to September 2024). The answers changed every time: a text classifier separates replies written before and after a replacement with an AUC of 0.70 to 0.88, against 0.57 at dates without one, while users' requests alone do not separate the two weeks. At single replacements, "As an AI language model" openings fell from 5.0% to 0.8% of first replies, and coding requests answered with code free of placeholders rose from 35.0% to 42.9%. Use did not follow. Across the five replacements of the GPT-4 mo

---

### [64] WonderEcon: An Interactive LLM-Agent System for Simulating Economies

**链接**: https://arxiv.org/abs/2612.24956
**作者**: Jing Qian, Boyu Liu, Wenyuan Gu, Hang Ruan, Cheng Huo, Junjie Yang 等 (9 人)
**来源**: physics.soc-ph cs.AI econ.GN q-fin.EC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How an economic shock propagates through the heterogeneous decisions of diverse economic roles and emerges as aggregate fluctuations is a central question in economics. Traditional agent-based models hard-code behavioral rules and cannot read language, while recent LLM-agent simulations often omit explicit belief formation, endogenous price formation, or mechanism-grounded state transitions, and rarely let a human step into the loop. We present WonderEcon, a configurable, LLM-driven yet economic-rule-grounded multi-agent simulation system in which households, firms, commercial banks, a central bank, and a government interact across five markets, forming a self-consistent macroeconomic loop. Every agent decides through a four-step natural-language pipeline, reading real news alongside structured data, with every step observable. A player mode, with dedicated scene and character modeling, lets a human take over one household agent, yielding a counterfactual comparison and the Economic Pe

---

### [65] SteerNavy: A Small Navigator That Learns When to Accept and How to Repair LLM Reasoning

**链接**: https://arxiv.org/abs/2612.21529
**作者**: Jiaxiang chen, Zhuo Wang, Yuxuan Ye, Zenglin Xu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing approaches often improve a fixed LLM using reasoning procedures designed or optimized before inference. Without online control over the evolving reasoning state, these procedures may continue after a satisfactory solution has been reached or fail to provide targeted guidance when errors arise. We therefore recast reasoning improvement as learning to navigate an evolving reasoning trajectory. We introduce SteerNavy, a framework that pairs a small navigator (e.g., 2B parameters) with a fixed LLM executor. From the visible reasoning history, the navigator learns when to accept the current attempt and, otherwise, how to guide its repair. During training, a verifier evaluates each navigation outcome, yielding four types of training signals: correct stops, repair supervision, false stops, and missed stops. An adaptive data loop reinforces successful decisions while correcting the remaining navigation failures. Across mathematical reasoning, code generation, and tool-use tasks, Steer

---

### [66] Retry Safety in LLM Agents: Do Models Use or Misuse Idempotency Keys and Record Lookups?

**链接**: https://arxiv.org/abs/2612.22975
**作者**: Boao Dong
**来源**: cs.DC cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a side-effecting tool call fails with an unknown outcome, a blind retry can duplicate the effect, while never retrying leaves the work undone. We ask whether LLM agents use three levers an API can offer: a lookup that shows whether the operation happened, an optional idempotency key, and the error message. SafeRetry-Bench pairs fault and control variants of 30 tasks over three backend semantics, and varies whether the lookup shows the record itself or only an aggregate such as a count. Across 6,840 runs of six agent configurations, agents with a record lookup rarely duplicated (0-7% of fault runs with a vague error and no key). With only an aggregate, every agent got worse: some resent (up to 70% unsafe), others stopped (up to 82%), and 95% of the runs that duplicated ended with a success report. The other two levers did not close this gap: error messages traded duplicates for stops, and in exploratory analysis the key helped only agents that sent it with the first write, while th

---

### [67] Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling

**链接**: https://arxiv.org/abs/2612.24593
**作者**: Qiankun Zhong, Hiromu Yakura, Prateek Gupta, Thomas Eisenmann, Iyad Rahwan
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As artificial intelligence agents become embedded in social and organisational infrastructure, understanding how their collective behaviour emerges and whether cooperation can be sustained amid complex interactions becomes increasingly important. Human societies develop cooperative norms and behaviours through social learning, sanctioning, and communication. Building on that, we develop a theory-driven pipeline that combines an agent-based model (ABM) grounded in cultural evolutionary theory and organisational studies and LLM simulations to test how these mechanisms shape collective outcomes among artificial agents. In a common-pool resource game, ABMs identify ecological conditions that favor cooperation, while LLM simulations show that social learning and collective norm formation can support cooperation, providing mechanistic explanations for agents' normative beliefs and group behaviours beyond default behavioural tendencies of different models. We then apply the pipeline to a job-

---

### [68] TRACE: LLM-Orchestrated Bayesian Optimization for Analog Circuit Sizing

**链接**: https://arxiv.org/abs/2612.19229
**作者**: Yunfan Zhang, Yanze Zhou, Yangbo Wei, Min Gao, Junzhuo Zhou, Ting Jung Lin 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An analog circuit sizing task must reconcile competing specifications across testbenches and process, voltage, and temperature corners through costly circuit simulations. Bayesian optimization (BO) reuses these evaluations to guide sampling, but a stalled loss curve alone does not identify the circuit-level cause or the intervention it calls for. We introduce TRACE, an LLM-orchestrated framework that composes the sizing workflow online as simulation evidence accumulates. At each decision point, TRACE refreshes six diagnostic views of the committed results, reads them alongside device roles and circuit topology, and decides whether, when, and at what scope to act: continue BO, refine a local candidate, explore an unsampled region, or revise the sizing task. Each decision stays bound to the evidence available when it was made, so an episode can be replayed and its design checked against simulator records. On four circuits in a TSMC 28 nm process with Cadence Spectre, TRACE returns a full

---

### [69] ReSight: Agentic Tracking for Referring Video Object Segmentation

**链接**: https://arxiv.org/abs/2612.25148
**作者**: Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receiv

---

### [70] Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL

**链接**: https://arxiv.org/abs/2612.24687
**作者**: Zijing Zhang, Xufang Luo, Zhiyuan He, Dongsheng Li, Yuqing Yang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct inductive biases in problem decomposition and tool use, yielding complementary task type specific strengths. This orchestration monoculture therefore prevents agents from learning jointly from diverse reasoning strategies and limits generalization across tasks. We therefore introduce Multi-Orchestration Reinforcement Learning (MORL), which jointly trains a shared policy over a fixed pool of structurally diverse orchestrations through independent per-orchestration GRPO groups. We further observe that the training value of an orchestration drifts as the policy's capability grows, so early winners may cap the long-run ceiling or even collapse, while complex orchestrations only pay off once the policy can exploit the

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

### [72] WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding

**链接**: https://arxiv.org/abs/2612.21876
**作者**: Leiquan Zheng, Yuan Liu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding (SD) accelerates LLM inference by using a draft model to generate candidate tokens and a target model to verify them in parallel. Tree-based SD methods further expand candidate sequences into a token tree to increase accepted tokens per verification. We find that the desired expansion width varies with layer-wise uncertainty, adjacent-layer entropy exhibits strong persistence, and deeper tokens can retain acceptance potential even as cumulative draft probability decreases with depth. These findings are not jointly captured by the fixed-width construction and probability-only pruning commonly used in existing methods. Motivated by these findings, we propose WETAP, a training-free framework for adaptive tree construction and pruning. WETAP uses previous-layer entropy to determine the next-layer width and a probability-depth joint score to retain potentially acceptable deep tokens during pruning. Across model families and tasks, WETAP consistently outperforms strong t

---

### [73] Most LLM Conformity Needs No Speaker: Measuring the Speaker-Free Floor in Peer-Pressure Benchmarks

**链接**: https://arxiv.org/abs/2607.05545
**作者**: Yibo Hu, Jiaming Qu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] Client-Side Measurement of Free-Tier LLM Inference: Server-Side TTFT Tails and Reasoning Overhead across Three Providers

**链接**: https://arxiv.org/abs/2612.22965
**作者**: Feilian Huang (Independent Researcher)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> From 6,604 client-side probe samples (2026-09-25 to 2026-09-29, one request per provider every 3 minutes; Groq gpt-oss-20b, Gemini flash-lite, Mistral ministral-3b) we report a three-way 429 forensics result. Groq's 36.2% refusal rate is our own 200k/day token-quota exhaustion: the probe oversubscribed its token budget 1.52x (631.3 tokens/request = ~317 requests/day vs 480/day cadence). Gemini's 23.6% refusals are free-tier request-quota exhaustion, episodic by day; the probe's ~480 requests/day cannot exhaust the 500/day limit alone, and per-day cumulative analysis mathematically requires a co-consumer, matching other experiments' logs. Mistral's single 429 is genuine provider-side backend_out_of_capacity. A fourth phenomenon is genuinely provider-side: on 09-28 Gemini returned 107 HTTP 5xx, 11 timeouts, 71 slow samples with zero 429s, a 5xx storm peaking 06:00-09:00 PDT, then a slow-tail episode peaking 11:00-14:00 PDT. This forces an explicit retraction: our earlier headline that Ge

---

### [75] Debate to Deceive: Poisoning LLM's Fact-Checking via Game-Theoretic Multi-Agent Debate

**链接**: https://arxiv.org/abs/2611.08756
**作者**: Liting Huang and Huizhi Liang and Yi Lei and Xingjun Ma and Varun Ojha
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] SoloSpec: Turning Any LLM into Its Own Diffusion Drafter

**链接**: https://arxiv.org/abs/2612.23239
**作者**: Pavlo Molchanov, Ali Taghibakhshi, Gongfan Fang, Yonggan Fu, Shih-Yang Liu, Jindong Jiang 等 (10 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We show that a frozen autoregressive (AR) model can serve as its own speculative drafter. SoloSpec trains only a LoRA on the attention layers: with it on, the model drafts a block bidirectionally in one forward pass; with it off, the same weights verify the block causally, preserving the output distribution. It needs no separate draft model, no extra KV cache (reuses from verifier), and adds up to 19x fewer parameters than released external drafters. SoloSpec introduces (1) a prediction carry that seeds each draft with the verifier's distributions on rejected tokens, (2) a new training objective that maximizes the expected accepted length, (3) LiteTree, a learned head that re-scores draft candidates for tree verification, (4) lossy drafting (lower precision, fewer experts, sparse attention) under exact verification, and (5) a one-pass variant that verifies one block while drafting the next in a single forward pass. Across seven dense, MoE, hybrid, looped, and diffusion-trained targets 

---

### [77] Steering by Osmosis: LLM Behavior Can Be Implicitly Steered Through Context

**链接**: https://arxiv.org/abs/2612.14954
**作者**: Zhanzhi Lou, Xijia Lou, Yilei Jiang, Qian Wang, Hui Chen, Bryan Hooi 等 (7 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [78] Not to Break, but to Attest: Adversarial-style Probes for Privacy-Preserving LLM Verification

**链接**: https://arxiv.org/abs/2608.27954
**作者**: Cameron Wilding, Mina Shaker, Fatemeh Ganji
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [79] Second Opinion or Confidence Score? A Budget-Matched Test of Multi-Vendor LLM Panels for Auditing Medical Benchmark Labels

**链接**: https://arxiv.org/abs/2612.20284
**作者**: Tae-Eun Song, Moon-Soo Lee
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective: Panels of large language models (LLMs) from different vendors are used to choose benchmark labels for expert re-checking. We asked whether a second vendor finds more doubtful labels than simpler single-model lists when the number of items a person reviews is fixed. Methods: Pre-registered tests on 1,273 MedQA exam questions whose keys US physicians re-rated (193 disputed by at least two, counting missing-information reports) compared panels of Claude Opus 5.5 and a GPT-family model with repeat Opus runs, panels with Claude Sonnet 5.5 and an Opus list ranked by stated confidence. A larger non-medical test used 25,000 IMDB reviews with 725 crowd-confirmed label errors. Results: In the first MedQA test, among 62 reviewed questions, the panel found 23 disputed questions and two Claude runs 18 (exploratory 95% CI -1 to 12). Among disputed questions the first Claude run missed, GPT added 8 and the second run 1 (difference 7, CI 2 to 13; 5, CI 0 to 11, excluding "none" answers). Wi

---

### [80] When Do Explicit Verifier Verdicts Help LLM Agents? Evidence Quality and Repair in Self-Correction

**链接**: https://arxiv.org/abs/2612.19424
**作者**: Ruide Yin, Nanyi Zhao, Chen Wang
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents in generate-check-revise loops accept or revise their outputs based on reports from imperfect automated verifiers, yet how those reports are shown to the agent is usually an ad hoc choice. We show that this choice changes an agent's accept/rewrite decisions and the final outcome of the loop when the evidence is identical. Holding first attempts and verifier scores fixed, we vary only the presentation (no verifier output, raw scores and thresholds, or explicit verdicts, margins and cross-verifier agreement), cross it with a hidden degradation of the scores, and run the full revision loop in text detoxification and mathematical problem solving. In mathematics, explicit fields lowered false accepts by 10.7 points on intact scores and by 1.3 points once every score had been replaced; stating each verdict accounted for most of the gain without raising false rejects, and lowered terminal failure by 3.7 points. In detoxification, where the agent already used raw scores as well as t

---

### [81] Do AI Learning Modes Improve Learning Outcomes? An Empirical Study in AI Education

**链接**: https://arxiv.org/abs/2612.22620
**作者**: Wenhan Lyu, Tingting (Rachel) Chung, Yixuan Zhang
**来源**: cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Commercial large language model (LLM) products provide learning modes that use questioning and staged explanations to support learning, but their contribution to students' independent understanding remains unclear. We examined Gemini's Guided Learning in two classroom studies, each with 54 students learning neural-network concepts. Study 1 compared Guided Learning with instructor-led teaching on neural-network fundamentals; Study 2 rotated condition assignments across cohorts and compared Guided Learning with Gemini's General Mode on recurrent architectures. Each session included a pretest, a worksheet activity, and an immediate individual post-test without external support. In both studies, Guided Learning cohorts scored higher on the worksheet (Hedges' g = 0.66), but lower on the post-test---13.0 percentage points below instructor-led teaching and 16.5 points below General Mode. Both gaps held after accounting for pretest differences. Students valued questioning and individualized ex

---

### [82] Scaling Fleet-Wide Network Configuration Review with a Deployed Multi-Agent LLM Rule-Authoring System

**链接**: https://arxiv.org/abs/2612.20439
**作者**: Yao Zhang, Hugo Tinoco, Said van de Klundert, Nikita Rozanov, Hussein Salame, Nandu Kushalnagar
**来源**: cs.AI cs.NI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Every configuration change that reaches a network device in Amazon's fulfillment centers and logistics facilities is released only after review. Network development engineers either review the diff manually, or encode a known-safe pattern once as a rule in CRAFT, a production engine that then auto-reviews every future matching diff. Authoring one rule code review took at least 30 to 60 minutes of expert effort, often more, and coverage plateaued at that price. Our deployed system authors one in about ten minutes from a single click and never merges: two human bar raisers, engineers outside the authoring path, approve its output. Over the 22 weeks since deployment, rule code reviews per week more than tripled. At least 51% of those rule code reviews and at least 74% of the increase carry the system's signature, both floors because the signature under-detects, and at least 71% of the engineers who authored any rule used the system. Auto-review coverage nearly doubled over the same window

---

### [83] KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU

**链接**: https://arxiv.org/abs/2612.24105
**作者**: Yuheng Si, Jiacheng Lu, Lingyi Du, Linye Lyu, Haoji Liu, Yuyue Huang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators. However, existing benchmarks provide limited insight into how effectively LLMs optimize performance-critical operators across diverse hardware platforms under a common evaluation protocol. We introduce KernelRank, a comprehensive benchmark for evaluating how LLMs optimize kernels through recursive self-improvement (RSI). Hotspot-20 covers 20 kernel optimization tasks from language, image, and video workloads with 114 test cases. We evaluate eight LLMs on an NVIDIA GPU, Zhenwu 810E, and Ascend 950PR, with 80 counted candidate evaluations per search trajectory. For each search with a valid candidate, we independently retest the fastest eligible implementation against device-local PyTorch eager. Our results reve

---

### [84] TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making

**链接**: https://arxiv.org/abs/2612.23566
**作者**: Shaolei Zhang, Shiqi Meng, Ju Fan
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous financial trading aims to make market-informed decisions that generate returns, imposing two competing requirements on large language model (LLM)-based agents: adapting to the external market dynamism of each trading day while preserving internal logic fidelity in how specialist analyses are combined. Existing methods either rely on predefined workflows, which limits their adaptability to dynamic market conditions, or employ flexible multi-agent frameworks that lack explicit financial collaboration logic. In this paper, inspired by how human financial teams reach daily decisions, we propose TradingTeam, a multi-agent trading system that jointly addresses external market dynamism and internal logic fidelity through dynamic multi-agent instantiation and programmatic orchestration over a financial intermediate representation (IR). Specifically, at each decision point, a meta agent first instantiates a team of specialists tailored to the current market state from a shared agent 

---

### [85] Buffer of Program: Reusing Executable Examples for LLM Reasoning

**链接**: https://arxiv.org/abs/2612.21565
**作者**: Hao Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Program-based reasoning delegates computation to an interpreter, but a language model must still construct an appropriate solution procedure. Buffer of Program (BoP) reuses executable examples through a persistent memory. It retrieves a related question and program, generates and executes a candidate for the current query, and uses task-dependent feedback to decide whether to store it. On six reasoning benchmarks with Qwen2.5-7B-Instruct, BoP improves over the strongest evaluated comparator by 1.9 to 49.6 percentage points on complete system configurations whose admission can use answer feedback (Section III-C). Accuracy rises from 41.2% to 90.8% on Game of 24 and from 71.0% to 75.5% on GSM-hard. Ablations on selected tasks show substantial drops when the buffer or validation is removed. Runtime measurements identify validation as a major cost. These results support executable examples as a representation for reasoning memory when feedback is available.

---

### [86] Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts

**链接**: https://arxiv.org/abs/2612.24715
**作者**: Abdulazeez Mohammed, Narin Bilal, Buse Yaren Kazangirler, Alimata Olabissi, Dini Zinatou, Ammar Mohammed
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Guardrails for large language model (LLM) chatbots must catch harmful requests and jailbreaks, avoid refusing safe prompts, and add little latency to every request. Lightweight classifiers are fast but brittle under distribution shift, while LLM-based guards are more robust but slow and billed per call. We study a two-stage cascade in which UltraBERT-150M, an encoder fine-tuned on ToxicChat, scores every prompt locally and defers only its least-confident prompts to JEV, a closed decision model served remotely. We formalize the cascade's error, latency, and cost, showing that routing by validation quantiles is invariant to calibration, that the cascade beats a component on a metric exactly when it defers the region where that component errs, and that the deferral budget determines which model sets tail latency. With a 10% validation budget, the cascade sends about 8% of ToxicChat test prompts to JEV and reaches an F1 score of 83.5 (single encoder) and 84.8 (ensemble), significantly abov

---

### [87] RhetoriFact: Disentangling Rhetorical Invariance and Factual Discrimination in Evidence-Grounded LLM Judges

**链接**: https://arxiv.org/abs/2612.20370
**作者**: Juan Xu, Yicheng Liu, Kaitao Song
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [88] Beyond Language Priors: Diagnosing and Fixing Visual-Origin Hallucinations in Multimodal LLM

**链接**: https://arxiv.org/abs/2609.00231
**作者**: Peiyang Xu, Xiaopei Zhu, Jun Zhu, Xiaolin Hu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] Same Beliefs, Different Policies: Learning Reusable Representations for Early Stopping in LLM Reasoning

**链接**: https://arxiv.org/abs/2610.30450
**作者**: Jingwei Ni, Dmitry Abulkhanov, Vladislav Smirnov, Markus Leippold, Elliott Ash, Timothy Baldwin 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [90] Criterion-Level LLM Judging Improves Human Alignment in Enterprise Evaluation

**链接**: https://arxiv.org/abs/2612.24087
**作者**: Adam Niedzia{\l}kowski, Patryk Skalski, Bartosz Zi\'o{\l}ko, Konrad Wadas, Damian Jaglowski, Jakub Zawadzki 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For enterprises to adopt LLMs, repeatable and explainable evaluation is critical. We study LLM-as-a-judge evaluation with binary criteria, and compare four mechanisms by which a judge can score the same checklist: Aggregated-Score, Aggregated-Count, Batched and Per-Criterion. All four are run against the same frozen answers on an anonymized proprietary dataset from Ocado production quality gate (63 question-answer pairs, 182 Subject Matter Expert (SME)-authored criteria), with 100 runs per mechanism and two judges from different providers, Gemini and Sonnet.

---

### [91] From Flat Logs to Causal Graphs: Hierarchical Failure Attribution for LLM-based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2602.23701
**作者**: Yawen Wang, Wenjie Wu, Junjie Wang, Qing Wang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2612.03355
**作者**: Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [93] Easier to Mislead Than to Correct: Harmful and Beneficial Revision in LLM Conformity

**链接**: https://arxiv.org/abs/2606.01637
**作者**: Jiaming Qu, Lucheng Fu, Yibo Hu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [94] EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback

**链接**: https://arxiv.org/abs/2612.24603
**作者**: Junyi Bian, Chenghao Yang, Haipang Wu, Qiang Wang, Jitao Sang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework that compresses black-box LLM capabilities into a compact 0.8B student by reusing the same sparse feedback across evolution, distillation, and reinforcement learning. In Stage 1 (Evolve), sparse feedback drives a black-box LLM (deepseek-v4.1-flash) to evolve a deduplicated portfolio of 22 strategy teachers that annotate 9,500 unlabeled contexts (D_U). In Stage 2 (Distill), we train a Qwen3.5-0.8B student on per-teacher hard pseudo-label streams rather than small-dev calibrated soft targets while isolating held-out gold labels from SFT. In Stage 3 (Reinforce), we apply few-shot RL on held-out gold feedback anchored by forward KL on D_U toward smoothed multi-teacher votes (optionally blended with unlabeled self-ens

---

### [95] Co-Harness: Co-Evolving Harnesses and Model Weights for LLM Agents

**链接**: https://arxiv.org/abs/2607.22688
**作者**: Zhengyu Chen, Teng Xiao, Huaisheng Zhu, Yige Yuan, Luan Zhang, Zheqi Lv 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [96] More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

**链接**: https://arxiv.org/abs/2612.24280
**作者**: Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin 等 (7 人)
**来源**: cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, and each added agent repeats every shared fact once more, so shared facts gain weight as the system grows; scripted confederates confirm that repeating shared facts lowers accuracy while repeating a hidden fact raises it. Existing remedies decide what to say from the sender's side, without seeing who holds what. We introduce a back-channel that makes holdings visible, so that each fact reaches the decision once: agents broadcast 8-byte fingerprints of their facts and relay only what some recipien

---

### [97] U-tagging: Estimating & Communicating Claim-Level Uncertainty in Language Models via Markup

**链接**: https://arxiv.org/abs/2612.20219
**作者**: Dennis Ulmer, Rochelle Choenni, Ivan Titov
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The tendency of large language model (LLM) chatbots to produce authoritative but incorrect statements has motivated research into quantifying and communicating their uncertainty. Recent works focus on linguistic means, either through epistemic markers (e.g. very likely, it might be the case that) or numbers (e.g. 100 %, confidence: 5/10). While intuitive, their interpretation differs between users based on personal, cultural, and conversational context, and teaching them to LLMs can be challenging. We propose a new framework, uncertainty tags (or simply, u-tags), that encodes the reliability of an LLM's response in markup. U-tags can be added without affecting the target model, express claim-based reliability, and can be rendered ad hoc to the user, enabling personalization. We show that choosing u-tags consistent with model beliefs enables application to long-response tasks, and that it places tags more appropriately and consistently than baselines across four tested datasets and four

---

### [98] When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces

**链接**: https://arxiv.org/abs/2612.23685
**作者**: Chaitanya Anne, Deepthi Sai Anantaneni, Satya Chalavadi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Debugging an LLM agent means reading traces that hold personal data, and the redaction pipeline decides what the debugger can still see. We compare ten redaction views of agent traces on diagnosis and privacy, using a synthetic support-agent testbed, a trained probe, four LLM judges, Microsoft Presidio, and identity mistakes made by real LLM agents. Identity faults survive redaction only if the view keeps the comparison that defines them. Typed placeholders (<EMAIL>) hid 94-100% of injected identity faults from three judges and all natural identity mistakes in a prespecified held-out study (0 of 79 named, against 35 on full traces). Numbered placeholders (<EMAIL_1>) kept the injected faults but only 15 of the 79 natural ones, because agents told customers apart by partial identifiers ("phone ends in 5349") that placeholders sever. Our main contribution, derived tokens that tie such a fragment to the token of its full value (<PHONE_2.last4>), raised this to 27 of 79 (prespecified primar

---

### [99] Why Formal Monitors Fail: Attack Distribution Entropy as a Coverage Bound for LTL-Based LLM Agent Safety

**链接**: https://arxiv.org/abs/2608.01388
**作者**: Ruiyang Zhang
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [100] Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation

**链接**: https://arxiv.org/abs/2612.20129
**作者**: Ahmed Faraz and Wazir Ali
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multilingual neural machine translation models such as NLLB-200 support Sindhi, but their training data are dominated by formal and web-crawled text, limiting their ability to translate conversational and dialogue-oriented Sindhi. To the best of our knowledge, no publicly available conversational Sindhi-English parallel corpus has been developed specifically for this setting. We address this gap by constructing a conversational Sindhi-English parallel corpus from 142 printed Sindhi books, comprising novels and short stories. The corpus construction pipeline combines image preprocessing, Tesseract-based OCR, rule-based dialogue filtering, and large language model (LLM)-assisted correction, translation, and contextual labelling. The resulting corpus contains 35{,}411 sentence pairs distributed across ten context categories. We further adapt the 1.3B-parameter NLLB-200 model using low-rank adaptation (LoRA) on a single NVIDIA T4 GPU. Before training, we perform Unicode normalization to co

---

### [101] CoRE: An Agentic Framework for Relational Schema Evolution

**链接**: https://arxiv.org/abs/2612.23517
**作者**: Runze Li, Hanchen Wang, Ying Zhang, Wenjie Zhang
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a new table arrives at a relational database (RDB), the system must determine whether to insert its rows into an existing relation, extend that relation with new attributes, or create a new relation. Schema correspondences can suggest related columns, but do not determine the role of the incoming rows or the structural changes needed to accommodate them. We formulate this task as incoming-table-driven RDB evolution and present CoRE, a hybrid agentic framework combining semantic profiling and relational candidate selection with joint database-level evolution reasoning. CoRE compiles the inferred transformation into an explicit proposal and assesses a before-and-after preview through deterministic structural checks and large language model (LLM)-based semantic plausibility assessment. Across 1,100 controlled cases spanning four database benchmarks, CoRE achieves the highest decision macro-F1, target-table accuracy, and proposal F1 among the evaluated methods, exceeding a single-shot

---

### [102] From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents

**链接**: https://arxiv.org/abs/2612.23819
**作者**: Harsh Vishwakarma, KN Ajay Shastri, Pranoy Panda, Ankush Agarwal, Ganesh Senrayan, Vartika Sengar 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise applications are often closed source, leaving their internal business logic inaccessible. This creates a challenge for LLM-based agents which must learn to interact with them to perform application-specific tasks. Learning directly on live enterprise applications requires repeated trial-and-error that is generally restricted, while training on generic synthesized environments may not transfer to a specific application: in our experiments, it raises Qwen3-8B's execution accuracy only from 0.31 to 0.34. Fortunately, information describing enterprise dynamics often already exists in user manuals, which describe the application's workflows, i.e., the ordered sequences of user actions required to complete a task (e.g., submitting and approving a leave request). The challenge is converting these natural language descriptions and app screenshots, spread across many pages, into a form agents can both consult and interact with. We introduce Enterprise Emulation System (EES), a framew

---

### [103] How Communication Resource Disparities Hinder Cooperation and Coordination among Autonomous LLM Agents

**链接**: https://arxiv.org/abs/2612.24761
**作者**: Keita Nishimoto
**来源**: cs.MA cs.AI cs.NI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems increasingly employ large language models (LLMs) as the decision-making mechanisms of autonomous agents that communicate to accomplish tasks cooperatively. This raises the question of whether such agents can readily establish cooperative relationships in real-world environments. Much prior work assumes that computational and communication resources are abundant and equitably distributed among agents. When agents operate in physical environments, however, the resources available to the LLMs controlling them may be constrained and unequally distributed. Autonomous LLM agents may discover and exploit these disparities, taking advantage of resource-constrained agents and thereby hindering cooperation. We focus on communication-resource disparities and propose an Iterated Game with Communication Latency framework to model such situations. Through simulations of LLM agents playing this game, we examine how communication latency and latency disparity affect cooperative beh

---

### [104] LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering Design

**链接**: https://arxiv.org/abs/2612.23474
**作者**: Amir Behbahanian, Kyungjin Moon
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model agents can now drive engineering software, but they often stop short of a finished design, repeat failed steps or need a person to close the loop. We built Pallas14, an environment in which an agent drives five engineering programs (KiCad, ngspice, FreeCAD, Elmer and openEMS) through the Model Context Protocol, and tested two ideas. The first is experience kept with each tool: rules and write-ups that the agent records after each run and reads before the next. After the agent built 15 training boards, it built 15 unseen boards twice each, with and without this experience. With experience, 16 of 30 runs passed every required check, against 8 of 30 without (paired two-sided exact Wilcoxon test, p = 0.035). Experience removed most design rule violations, but not the unconnected pads that the agent's own check could not see. The second idea is passing design files directly between the programs. One request took a regulator board through all five programs with no person betwe

---

### [105] TEXAS: Task-Expert-Aware Supervision for Downstream Mixture-of-Experts LLM Adaptation

**链接**: https://arxiv.org/abs/2608.06396
**作者**: Guanzhi Deng, Haibo Wang, Kuan Wu, Xiangru Jian, Shing Yin Wong, Zhuoran Wang 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [106] When Is It Worth Asking the Large Model? Value-of-Information Routing for LLM Cascades

**链接**: https://arxiv.org/abs/2612.21516
**作者**: Karthik Subramanian, Divya Krishnan, Deepak Banerjee, Arun Prakash, Meenakshi Raman
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM cascades answer every request with a small model and escalate some requests to a large model. Routers decide from the small model's output alone, so they must guess how the large model would do, and the guess is worst near the decision boundary. A cheap glance at the large model, scoring the small model's answer in one teacher-forced pass without generating, often settles it. We present Glance, a cascade with three actions: keep the small answer, escalate, or probe the large model first and then decide. Under a joint budget, the Bayes-optimal policy escalates by expected quality gain and probes exactly when the value of information, the expected improvement of the escalation decision given the probe, exceeds the probe's cost; this value is never negative and vanishes when the probe cannot change the decision. Glance learns both gains and the value of information from paired calibration data and separates expected improvement from regression. With Qwen2.5-3B and 14B at half the cost

---

### [107] Why LLM Unlearning Is Fragile? A Curvature Perspective and Low-Curvature Unlearning

**链接**: https://arxiv.org/abs/2605.11685
**作者**: Zeguan Xiao, Xuanzhe Xu, Yun Chen, Yong Wang, Jian Yang, Yanqing Hu 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [108] When Evaluators of AI Agents Disagree: An Empirical Study of Native Scoring, LLM Judges, and Commit-Boundary Checks on tau2-bench

**链接**: https://arxiv.org/abs/2611.14581
**作者**: Sungbin Im
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [109] KernelFuser: Automating Kernel Fusion with LLM Agents

**链接**: https://arxiv.org/abs/2612.21258
**作者**: Wenbin Wang and Junqing Zhou and Ethan Che and Jason Ansel and Max Leung and Jia Liu and Menglu Yu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip. These fused kernels are still written by hand for each model and GPU. LLM agents can now write GPU kernels, but handing fusion to them raises two risks. A kernel with correct outputs can still change the parameter updates in training, and a correct kernel can lose to the fastest unfused implementation. We present KernelFuser, which plans fusions on the forward and backward graphs of a PyTorch module and lets LLM agents write the fused kernels. Fixed gates admit a kernel only where it preserves every parameter update and beats the fastest unfused implementation. Before any kernel is written, a cost model predicts whether a fusion pays off by comparing the time of the kernels that it removes with the time that it adds to the GEMM or attention kernel on other models. Several generated kernels raise the training throughput of an industrial ranking model on B200

---

### [110] Mixture-of-Quants: Hosting High-Precision LLMs at Low-Precision Memory Bandwidth

**链接**: https://arxiv.org/abs/2612.23031
**作者**: Junade Ali and Chris Hicks
**来源**: cs.DC cs.LG cs.PF
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Serving a Large Language Model (LLM) to a single user is bound by memory bandwidth: every generated token requires the entire weight set to be read from memory. Quantising weights to 4 bits halves the traffic of an 8-bit model but measurably degrades reasoning. We propose Mixture-of-Quants (MoQ), which exploits the observation that at each decode step the difference between the 4-bit model's two highest token probabilities indicates whether the 8-bit weights would produce a different output. By default, MoQ decodes each new token at 4 bits. Only when the top-2 softmax margin falls below a threshold is the token recomputed from the 8-bit weights. The 8-bit weights are stored as the 4-bit plane plus a 4-bit residual, so the store is the same size as an 8-bit model but only 4 bits per weight are read on the majority of tokens. Across three 27B-31B parameter architectures and $\approx$300,000 scored positions, the margin predicts 4-bit/8-bit disagreement with AUROC of 0.93-0.95, catching 8

---

### [111] Reasoning as Pattern Matching: Shared Mechanisms in Human and LLM Everyday Reasoning

**链接**: https://arxiv.org/abs/2606.13607
**作者**: Zach Studdiford and Gary Lupyan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [112] Mind the Gap: A Diagnostic Study of Hybrid ICD Coding

**链接**: https://arxiv.org/abs/2612.23415
**作者**: Zhisheng Sa, Leibo Liu, Sanja Lujic, Louisa Jorm, Oscar Perez-Concha
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated International Classification of Diseases (ICD) coding balances precision on common codes with coverage of rare and unseen codes. Supervised discriminative classifiers perform well on frequent codes but cannot predict codes outside their training set, whereas large language model (LLM) pipelines can retrieve from a broader codebook but are more expensive and less precise on common codes. We investigate whether a hybrid system resolves this trade-off. We build a two-stage hybrid and use it as a diagnostic instrument to find where the pipeline fails, and why. Oracle ablations on MIMIC-III and MIMIC-IV identify the LLM band verifier as the main bottleneck. Across prompts, the precision of accepted band codes stays at 0.22 to -.25 on MIMIC-III, near the 0.19 base rate: prompts shift the trade-off between false accepts and false rejects without improving separation. Ten prompt variants and a six-fold larger verifier do not fix it in our tests, and retrieval upgrades address a diffe

---

### [113] SID: Multi-LLM Debate Driven by Self Signals

**链接**: https://arxiv.org/abs/2510.06843
**作者**: Yichen An, Xuhang Chen, Zhifan Song, Deyi Ji, Lanyun Zhu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [114] Embedding Geometry Shapes LLM Routing: Tracing Failure Modes and Improving Generalization

**链接**: https://arxiv.org/abs/2610.19198
**作者**: Leonardo Torti, Emanuele Rimoldi, Tomer Galanti, Tomaso Poggio, Pierfrancesco Beneventano
**来源**: cs.AI cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [115] Error-Type-Aware Loss Reweighting for Robust Named Entity Recognition with Noisy LLM Labels

**链接**: https://arxiv.org/abs/2608.30827
**作者**: Elena Merdjanovska, Jonas Golde, Alan Akbik
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [116] Moral Competence Before Moral Content: Why LLM Agents Lack the Prerequisites for Coherent Alignment

**链接**: https://arxiv.org/abs/2609.05036
**作者**: Arno Libert, Derck W.E. Prinzhorn, Daan R. Henselmans
**来源**: cs.AI cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [117] What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination

**链接**: https://arxiv.org/abs/2612.21786
**作者**: Yinghao Li, Shaojuan Wu, Yanyan Wang, Shike Li, Chenchen Zhang, Yang Gao
**来源**: cs.MA cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We test whether qualitative burden, expressed as coarse non-numeric disruption levels, bridges binary feasibility and exact private displacement costs in CalBench, a cooperative calendar-scheduling benchmark with discrete costs. Holding scheduling fixed across seven models, we vary report content, representation, guidance, and recipient visibility, tracing messages to slot choices and outcomes. On five complete model grids, required qualitative-burden reports steer agents toward cheaper feasible slots and lower completed-meeting regret relative to feasibility-only reporting. A guided four-label card cuts completed-meeting regret by 36% to 71% across three API models and keeps significant gains on four of five grids under a moderate unscheduled-meeting penalty ($\lambda=10$). Fixed cards raise burden-reporting cons

---

### [118] Pareto Frontier of LLM Test-Time Compute: Adaptive Rollouts and Voting Under Token Budgets

**链接**: https://arxiv.org/abs/2612.23018
**作者**: Zhenyu Wang, Xiaozhi Zhu, Yifan Hu
**来源**: cs.PF cs.CL cs.LG math.OC stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models improve test-time accuracy by generating multiple rollouts and aggregating these answers. As generating additional rollouts consumes more tokens, test-time compute faces a fundamental cost-accuracy trade-off, naturally raising the question: given a fixed token budget, how to allocate the budget to maximize accuracy? Existing approaches typically adapt the number of rollouts for each query while keeping the voting rule fixed, i.e., the rule used to aggregate the generated rollouts into a final answer. As different voting rules can favor different queries and induce different accuracy ceilings, we show that the voting rule itself should also adapt across queries. In particular, commonly used fixed voting rules such as self-consistency and best-of-$n$ are special cases of a unified Boltzmann-weighted vote family, parameterized by a scalar $\tau \geq 0$. We therefore formulate an adaptive query-dependent choice of jointly the number of rollouts and the voting rule und

---

### [119] EconSecBench: Benchmarking the Economic Security of LLM Agents

**链接**: https://arxiv.org/abs/2612.12320
**作者**: Samuele Marro, Vittorio Rivabella, Marcello Politi, Samir Salman, Davide Crapis, Federico Bianchi 等 (7 人)
**来源**: cs.AI cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [120] DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving

**链接**: https://arxiv.org/abs/2612.22714
**作者**: Hongyu Su, Kun Quan, Shuai Zhang, Zuchao Li, Haojun Ai, Baoyuan Qi
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context LLM serving is increasingly constrained by the memory capacity and bandwidth required to store and stream the KV cache. Existing low-bit KV-cache methods often apply rotations to keys or allocate precision heuristically for each key dimension, although key errors affect attention scores through the distribution of incoming queries and RoPE couples key dimensions in fixed two-dimensional pairs. We present DEFECT, a query-calibrated mixed-precision KV-cache compression system for efficient long-context LLM serving. DEFECT uses each pre-RoPE coordinate pair as the common unit for codebook learning, precision allocation, storage layout, and fused decoding. During offline calibration, it learns candidate two-dimensional codebooks for every RoPE pair and weights their reconstruction errors by query energy. A global allocation solver then assigns mixed precision across all heads under a configurable target key-cache budget. At runtime, DEFECT stores pair-major label bands and rec

---

### [121] Do "True" and "False" Add Up to One? Complement Consistency in LLM-Agent Opinion Simulations

**链接**: https://arxiv.org/abs/2610.32874
**作者**: Anouar Imel, Jin Qi
**来源**: cs.AI cs.CL cs.MA cs.SI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [122] AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout

**链接**: https://arxiv.org/abs/2612.24915
**作者**: Tianrun Gou, Qingyao Yang, Vincent Xu, Charles Chen, Kevin Li, Bei Yu 等 (8 人)
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Binary verification gives no credit for repairing a broken connection if another remains open. Nominal simulation can miss failures under device mismatch. We introduce AMS-LayoutBench, a benchmark for language model agents on 18 fixed analog and mixed-signal netlists in SKY130. We score design rule compliance at individual locations and connectivity on the extracted circuit graph. In controlled tests on all 18 netlists, reconnecting a gate raised the connectivity score in 98.6% of cases where other connections remained open. For layouts that pass physical verification, paired simulations isolate the effect of spatial gradients at fixed local mismatch. Across 216 attempts by four agents, 39 of the 77 layouts that passed without mismatch also passed under mismatch. Even with three attempts per circuit, each agent solved at least one third fewer circuits under mismatch.

---

### [123] Beyond Correctness: Benchmarking and Improving API-Level Efficiency in LLM-Generated Code

**链接**: https://arxiv.org/abs/2612.19722
**作者**: Weifeng Sun, Siyao Yu, Jieke Shi, Chengyan Ma, Hongyan Li, Zhou Yang 等 (10 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have made substantial progress in code generation, yet functionally correct programs may still incur considerable runtime and memory overhead. Existing studies primarily examine inefficiencies arising from algorithmic and data-structure choices, leaving API selection underexplored as a distinct performance factor. Moreover, the relative efficiency of functionally equivalent APIs may vary with input characteristics, requiring evaluation under controlled, task-specific workloads. We introduce EffiAPI, an executable benchmark for evaluating API efficiency in LLM-generated code. Constructed from real-world performance discussions on Stack Overflow, EffiAPI contains 2,436 tasks in which the surrounding execution context is fixed and performance differences primarily arise from localized API choices. Across 17 proprietary, open-weight, general-purpose, and code-specialized LLMs, our study reveals that, among functionally correct solutions, 25.8% are significantly

---

### [124] Scraping with Jev: hybrid web extraction with structured decisions

**链接**: https://arxiv.org/abs/2612.23053
**作者**: Harshee Jignesh Shah, Vaibhav Mishra, and Jiya Jignesh Shah
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A growing fraction of production data pipelines, retrieval systems, and language-model agents depend on structured information extracted from the public web. The dominant implementation calls a large language model (LLM) once per page to produce typed records. This substitutes inference workload for parsing workload: cost scales with traffic, outputs vary across runs, and the model occasionally emits values absent from the source page. We revisit classical supervised wrapper induction and pair it with a structured decision model (Jev) whose typed quality flag is used not just as a signal but as a dispatcher: pages Jev marks "healthy" are returned by the deterministic extractor; the rest are re-extracted with an LLM. On 8,000 held-out pages across all eight SWDE verticals, the dispatched hybrid achieves mean per-page F1 of 0.709, versus 0.591 for the deterministic extractor alone and 0.556 for zero-shot gpt-4o-mini alone through the same API gateway. A hierarchical bootstrap over sites 

---

### [125] ProvenanceGuard: Source-Aware Factuality Verification for MCP-Based LLM Agents

**链接**: https://arxiv.org/abs/2606.18037
**作者**: Ander Alvarez, Santhiya Rajan, Alessandro Genuardi, Oliver Wirjadi, Samuel Mugel, Rom\'an Or\'us
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [126] Understanding LLM Failures in Cyberbullying Detection and Participant-Role Classification

**链接**: https://arxiv.org/abs/2612.23378
**作者**: Layla Payton, Manuel Sandoval, Sam Kramer, Juan Rosendo, Satyaki Sikdar, Yasin Silva 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliable cyberbullying analysis requires not only detecting harmful interactions but also identifying each participant's role. We evaluate large language models (LLMs) on these tasks by comparing model-generated annotations with human annotations of Instagram conversations under a multi-role classification scheme. Our accountability-oriented evaluation combines quantitative mismatch analysis, qualitative failure analysis, model-reported certainty, and prompting interventions. We organize recurrent errors into four mechanisms: pragmatic and social-meaning failure, surface-language interpretation failure, conversational and role-reasoning failure, and contextual decision errors. These errors indicate that toxic or negative language alone does not reliably determine interactional roles, particularly when distinguishing bullies from aggressive defenders or reasoning about multiparty and external incidents. The models also frequently express high certainty when assigning incorrect roles, ra

---

### [127] The Problem Is the Problem: REDUCE to Easier Representations for LLM Reasoning

**链接**: https://arxiv.org/abs/2612.20119
**作者**: Adar Avsian and Larry Heck
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mathematically equivalent problems need not be equally easy for language models to solve. Prior work demonstrates sensitivity to problem wording. We investigate whether restructuring the mathematics itself can improve solve probability while preserving valid answers. We introduce REDUCE, a pipeline for generating alternative mathematical representations with certified answer equivalence. Given a trusted formalization, the same language model used for solving proposes structural reformulations, which are certified in Lean, rendered into natural language, and checked through automated verification and blind human fidelity auditing. Representations are frozen before their solve outcomes are observed. Across two datasets and four models, REDUCE improves solve accuracy on covered, prospectively identified hard problems by 8.9 to 24.0 percentage points on NuminaMath-LEAN, with positive gains for three of four models on FormalMATH. These results show that mathematical restructuring can make p

---

### [128] What It Costs to Remember: The Energy of Cached Context in LLM Agents

**链接**: https://arxiv.org/abs/2612.20495
**作者**: Mekhala Hithyshini Sreenivasa
**来源**: cs.DC cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An AI coding agent works in steps: each step sends the model the agent's whole history so far and asks for the next action. That history is long and mostly unchanged from one step to the next, so serving systems keep it in a cache instead of reading it again. Published estimates of agents' energy use assume that reusing cached history costs 10% of reading it fresh, a ratio taken from API prices. The direct energy measurements that we found stop at histories of 8k tokens, while a typical agent step carries about 126k, so to our knowledge the assumption has not been tested at the lengths agents use. We measured the energy of cached history on 2x NVIDIA H100 GPUs serving the Qwen3-30B-A3B model with vLLM, using calls shaped like real agent steps and cached histories of 16k to 240k tokens. In our setup, reading the cached history cost only 0-3% of reading it fresh. Writing the reply cost more as the history grew, however, because each new token is computed against the whole history. Counti

---

### [129] DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.23924
**作者**: Steven Lee, Xudong Yang, Yurun Miao, Gang Kou, Jiang Zhu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding reduces large language model (LLM) inference latency by drafting tokens that a target model verifies in parallel. In code editing, program repair, and multi-turn dialogue, outputs often copy long passages from the request's context, but a few newly generated tokens can break the prefix match that retrieval-based drafting needs. We introduce DraftBridge, a drafter-agnostic retrieval extension that attaches to an existing neural drafter (the host). DraftBridge uses prefixes of the host's draft as exact-match queries into the prompt and committed output, merges the retrieved continuations with the host's candidates into one shared-prefix tree under a common verification budget, and skips the host draft when a retrieved continuation is available and the host's measured drafting cost is high. One fixed rule serves every host. We attach DraftBridge to five hosts from four drafter families (independent draft model, EAGLE-3, SWIFT, DFlash, and CaDDTree) on two 8B targets. 

---

### [130] Evaluation of Multilingual Competence in Multi-Turn Instruction Following for Low-Resource Languages

**链接**: https://arxiv.org/abs/2612.22364
**作者**: Alban Manishimwe, Katushabe Calorine, Jagwara Eric Ofuono
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-turn instruction-following benchmarks are predominantly evaluated in English, leaving large language model behavior in many African languages insufficiently examined. We build parallel Swahili, Luganda, and Kinyarwanda versions of 80 two-turn MT-Bench items and compare one proprietary generator with two open-weight Qwen2.5 models. We score 2,560 item-turn responses using a single LLM judge. The proprietary model attains mean scores of 8.58-8.99 across the four languages, while the Qwen models score 5.79-6.35 in English and 1.18-2.71 across the three African languages, indicating a substantial cross-lingual gap. Increasing Qwen model size from 7B to 14B improves mean scores by 0.56 in English and 0.47 in Swahili, but by only 0.05 in Luganda and 0.06 in Kinyarwanda.

---

### [131] Separating Batch Drift from User Awareness: Identification Limits and Interleaved Designs for LLM Audits

**链接**: https://arxiv.org/abs/2612.19213
**作者**: Yen-hsuan Tseng
**来源**: cs.LG stat.ME stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Auditing whether frontier language models alter behavior under user-identity metadata ("user awareness") via sequential API batches with a small per-batch anonymous control creates a statistical trap: a 100-item control is simultaneously too small to detect moderate batch drift and too noisy to subtract it cleanly. Re-analyzing all public artifacts from the 2026 Transluce benchmark, we reproduce all 52 headline aggregates and confirm that primary AI-researcher shifts hold -- a 1.34 percentage-point confidence drop across 70 researchers on Claude Sonnet 5 (persisting without chain-of-thought and under anonymous differencing) and nominally stricter grading on Claude Sonnet 4.6. Yet three identification limits bound finer claims. Within-cell residuals (single-rollout noise plus any persona-by-item interaction) comprise 41%--92% of baseline dispersion, while unfloored two-way clustering under per-term finite-cluster scaling loses 49.8% of item variance in expectation across 100 items at tw

---

### [132] Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising

**链接**: https://arxiv.org/abs/2612.19625
**作者**: Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can tailor Product Listing Ad (PLA) titles to surface catalog attributes relevant to a shopper's query, yet running an LLM inside a live ad auction violates strict latency and compute budgets. We present AI Retail Ads (AIRA), a deployed system that generates candidate titles offline, validates factual and brand integrity, indexes compact query-cohort shortlists via PLA Asset-Centric Storage and Selection (PASS), and selects the final title online against the exact query. The original merchant title competes directly in final selection so a generated title is served only when it outscores the catalog baseline. Across five English-speaking markets, millions of products, and billions of impressions, AIRA wins over half of eligible competitions with statistically significant gains in clicks and long clicks (exact magnitudes and traffic shares withheld). Scaling AIRA required solving four coupled problems. Multi-Agent Debate (MAD) optimizes one static prompt on 

---

### [133] Predicting LLM Deobfuscation Failure from Structural Code Complexity

**链接**: https://arxiv.org/abs/2612.19865
**作者**: Sebastian Raubitzek, Ammara Zamir, David Schmidt, Philip K\"onig, Paolo Falcarin, Claudio Lucchese 等 (8 人)
**来源**: cs.CR cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used for reverse engineering native binaries, raising concerns about the effectiveness of code obfuscation against automated analysis. Existing studies have evaluated how successfully LLMs reconstruct obfuscated programs, but provide limited insight into the structural properties associated with deobfuscation failure. In this work, we investigate whether structural code-complexity measurements can help predict when LLM-based deobfuscation fails, before a reverse-engineering attempt is performed. We reuse a benchmark of C programs protected with single and layered Tigress transformations and combine the recorded deobfuscation outcomes with complexity measurements derived from the corresponding code samples. We formulate deobfuscation failure prediction as a binary classification problem using 56 structural features and train a CatBoost classifier using the deobfuscation outcomes obtained with Binary Ninja (Binja). For the Binary Ninja settin

---

### [134] Blind Spots Travel, Knowledge Stays Home: How LLM Judges Teach Different Models to Withhold the Same Facts

**链接**: https://arxiv.org/abs/2611.25191
**作者**: Liang Yue, Guangzeng Han, Eric A. Vance
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [135] Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control

**链接**: https://arxiv.org/abs/2612.23741
**作者**: Yongxin Zhang, Xiaodong Ma, Shuai Song, Yipeng Liu, Zihao Zhan, Songyan Guo 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a longer task. Post-training a VLA to follow such instructions reliably is challenging. Fine-tuning on pooled demonstrations can improve one skill while a previously learned grasp gets forgotten. To address these difficulties, we use verbs and verb phrases as action-type labels for individual movements in 356 hours of teleoperated demonstrations on the Astribot S1. A bandit adjusts the sampling probability of each of 15 action-types based on its validation loss. Compared with fixed sampling, the 

---

### [136] When Fabricated Risk Histories Alter LLM Trading Decisions

**链接**: https://arxiv.org/abs/2612.22990
**作者**: Weicheng Xue
**来源**: q-fin.TR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM trading agents often receive summaries of their own fills, rejected orders, and risk interventions. We ask what happens when that recalled history reports violations that never entered the broker-side journal. A read-time intervention alters recalled copies without rewriting the journal. Paired runs start from the same portfolio, follow the same generated prices and execution rules, and then evolve as closed-loop trajectories. Across 1,620 runs with DeepSeek-v4-pro and GLM-5, we compare clean and fabricated histories under two user prompts and three synthetic market regimes. In the directive-removed batches, a 0.75 corruption dose is associated with less active decisions by both models on upward and trendless paths. These API contrasts assume stable provider behavior across arm collection dates. All eight primary effects in those two regimes have $q\leq .0127$; no effect is detected on downward paths. The instructed estimates are larger, but the prompt modes were collected sequenti

---

### [137] Quantifying the Sources of Instability in LLM-Based Stance Analysis of Public Discourse

**链接**: https://arxiv.org/abs/2607.10846
**作者**: Bo Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [138] Finding the Move Is Not Winning the Game: XiangqiBench for Closed-Loop Evaluation of LLM Agents

**链接**: https://arxiv.org/abs/2610.02425
**作者**: Yekun Chai, Qiwei Peng, Haoyi Xiong
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [139] TutorStress: Stress-Testing LLM Teachers' Instructional Competence, Emotional Support, and Professional Boundaries with Dynamic At-Risk Students

**链接**: https://arxiv.org/abs/2612.19753
**作者**: Mingzi Zhang, Xiaolong Wang, Chaoli Zhang, Yuqiu Deng, Qingsong Wen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used as interactive teachers that provide feedback, explanations, and personalized tutoring. Evaluating such systems requires more than assessing answer quality, because teachers must adapt instruction, respond to student distress, and maintain professional boundaries across evolving dialogue. Current evaluations, however, mainly test typical learners or summarize multi-turn interaction with aggregate session scores, leaving unclear how LLM teachers behave when academic difficulty co-occurs with mental-health risk and whether appropriate behavior persists after key opportunities arise. We introduce TutorStress, a closed-loop benchmark comprising a Dynamic LLM Teacher Evaluation Environment and a Capability-Event Teacher Evaluation Protocol. The environment constructs 45 knowledge-behavior student prototypes across 5 educational scenarios and uses teacher-response-driven state updates, stress gating, and pressure routing to generate dynamic 

---

### [140] VERDI: Single-Call Confidence Estimation for Verification-Based LLM Judges via Decomposed Inference

**链接**: https://arxiv.org/abs/2605.11334
**作者**: Jasmine Qi, Danylo Dantsev, Muyang Sun
**来源**: cs.LG cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [141] What Does an LLM Know about a Corgi? Discovering Interpretable Visual Properties through Self-Guided Counterexample Reasoning

**链接**: https://arxiv.org/abs/2612.23368
**作者**: Jihyeon Je, William Wells Speiser, Hsueh-Ti Derek Liu, Jiajun Wu, Leonidas Guibas, R. Kenny Jones 等 (7 人)
**来源**: cs.CV cs.AI cs.GR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The classical view defines a concept by a set of properties that together determine class membership. For instance, to distinguish a corgi from other types of dogs, a person might check that "its legs are short" or "its body is elongated". We investigate whether LLMs can discover class-defining property sets from a text description. A property set can fail to define a class by either being too permissive or too restrictive. Thus, our approach iteratively asks an LLM to propose counterexamples that expose missing or overly restrictive properties. A non-member that satisfies the set indicates a new property should be added, while a valid member that violates a property indicates that the property should be relaxed. We direct the LLM to express each property in a predicate logic DSL, so we can simplify the set and identify logical issues (e.g. contradictions). On visual concepts from four domains we show that our algorithm produces human-interpretable properties that determine class membe

---

### [142] Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization

**链接**: https://arxiv.org/abs/2612.23217
**作者**: Lin Gao, Ziqi Liu, Zhe Xiao
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners. Free-scope agents mix several changes in one edit, so it is unclear which change helped, and the edit history of every kernel is hard to read. Staged agents follow a preset order and cannot track a bottleneck that moves as the kernel is optimized. We propose decision ownership, which gives each of these decisions a clear owner. We implement this principle in MEAKO, Mixture of Expert Agents for Kernel Optimization. Tuning decisions are divided into optimization directions, and each direction belongs to one expert, which bundles the related changes within its direction into one edit, using its own profile filter, playbook, and private memory. Search decisions belong to an LLM router: at each step it reads the profiles and lineages of the candidate kernels, selects one from the dynamic pool, and hands it off acr

---

### [143] Domain-Specific Robustness Evaluation of Vision-Language Models

**链接**: https://arxiv.org/abs/2612.20727
**作者**: Mario Koddenbrock, Rudolf Hoffmann, David Brodmann, Erik Rodner
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robustness evaluation of computer vision and vision-language models (VLMs) remains a critical challenge, particularly when models are deployed in domain-specific settings that differ significantly from their training distributions. While existing benchmarks target generic corruptions or adversarial attacks, they offer limited insight into how models perform under realistic visual conditions, such as lighting variability in handheld photography or anatomical variation in medical imaging. In this work, we introduce DeepBench, a framework for evaluating domain-specific robustness without requiring labeled data. Given a high-level description of the deployment environment, a large language model (LLM) selects a context-relevant corruption set that simulates expected visual variability. The framework supports both standard accuracy-based metrics and an unsupervised measure of prediction consistency, the label-flip probability (LFP), enabling robustness analysis even in data-scarce applicati

---

### [144] Beyond Loop Escape: Recurrent Horizon Truncation and the Limits of Feature Hijacking in LLM Weight-Space Editing

**链接**: https://arxiv.org/abs/2612.19633
**作者**: Seungki Hong, Taekwang Jang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model agents can now edit the weights of another network directly, without an optimizer. On a small reasoning model, such edits end or prevent many of the repetition loops that run its thinking to the token limit, and they raise its benchmark accuracy. A benchmark gain, however, does not show what an edit changed: forcing runs that reach the token limit to answer raises accuracy by itself, so an edit that merely ends loops can score well. We therefore ask what each edit changes, and whether its gain survives forced termination and transfers to other models. To answer, we run tests whose predictions we registered in advance: random and matched control edits, a verbatim-copying probe, forced termination of each edit and its base, and evaluation on held-out problems and other models. The edits fall into two classes. Escape edits hijack a late MLP neuron that detects repetition, and random writes to it also end loops. Because the neuron cannot tell a loop from legitimate copying, 

---

### [145] SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis

**链接**: https://arxiv.org/abs/2612.20551
**作者**: Yanfei Zhang, Xu Lin, Gengsheng Li, Guanting Dong, Size Wu, Chengpeng Li 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sustained LLM self-evolution depends on continually generating training data suited to the model's current state rather than relying on static corpora or manually escalating surface complexity. We introduce SENS (Self-Evolution via Needs-Driven Synthesis), which uses a model's post-RL copy to expose capability gaps via token-level KL divergence, synthesizes targeted problems within a fixed pipeline, and iterates self-evolution via on-policy distillation (OPD) and reinforcement learning (RL). Starting from a base model forked into student and teacher copies, SENS performs one cold-start RL update on 1,024 external math problems and then operates entirely without external problem banks under a fixed finite-integer interpreter. Each round trains a synthesizer to amplify teacher-student conditional divergence, transfers preferences via OPD, re-selects RL problems by combining divergence with verifiable accuracy advantage, and runs GRPO from a student copy to form the next teacher. Over nin

---

### [146] Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports

**链接**: https://arxiv.org/abs/2610.20417
**作者**: Jiahong Qian, Mingzhe Du, Jiayu Qian, Moming Duan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [147] Capable Yet Inaccessible: Strategy Collapse in Multi-Strategy Large Language Model Reasoning

**链接**: https://arxiv.org/abs/2612.20613
**作者**: Sunbowen Li, Dandan Song, Yinuo Ge, Haopeng Li, Jingxuan Li, Qiaohan Wang 等 (7 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are often trained on diverse reasoning trajectories to solve problems with multiple strategies. Yet without explicit instructions, models frequently exhibit strategy collapse, repeatedly relying on one strategy even when they can execute another if prompted. We study this gap between execution capability and autonomous choice in verifiable symbolic search (breadth-first vs. depth-first) and in natural-language Euclidean geometry (synthetic vs. coordinate proofs). In symbolic search, a prompt-trained model solves 98% of problems without prompts yet never autonomously covers both strategies on the same problem, despite executing the neglected strategy more accurately when prompted. Controlled interventions trace this gap to the first step where the strategies diverge: guiding that single legal step without prompts substantially restores neglected-strategy execution (up to 95.9%), and supervising this early fork restores dual-strategy coverage to 86%--88% acro

---

### [148] Rare, Relevant, and Still Wrong: How Memory Fails LLM Group Decisions

**链接**: https://arxiv.org/abs/2610.37624
**作者**: Anouar Imel, Imad Charradi, Abderrahman Sghir, Khalil El Khammar, Jin Qi
**来源**: cs.AI cs.CL cs.MA cs.SI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [149] Beyond the Best Guess: Improving LLM Solution Coverage with Evolution Strategies

**链接**: https://arxiv.org/abs/2608.12679
**作者**: Conor F. Hayes, Elliot Meyerson, Kajetan Schweighofer, Roberto Dailey, Babak Hodjat, Risto Miikkulainen 等 (7 人)
**来源**: cs.AI cs.NE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] Towards Efficient Reasoning in LLM-Based Recommender Systems via Model Merging

**链接**: https://arxiv.org/abs/2608.10447
**作者**: Linh Dieu Le, Tong Chen, Shazia Sadiq, Hongzhi Yin, Ming Jin, Junliang Yu
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [151] Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?

**链接**: https://arxiv.org/abs/2612.21020
**作者**: Zhuoying Ou, Lejun Zhang, Tong Wan, Jiachen Zhu, Hongye Bei, Jianghao Lin 等 (10 人)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent LLM systems solve complex tasks through communication, and successful collaboration depends on whether important task information is preserved as messages pass between agents. Existing evaluations mainly measure final task performance or overall message similarity, but they do not show what changed during communication or whether those changes actually mattered. This gap raises a key question: how can we identify information loss in agent communication and determine which changes affect downstream behavior? Importantly, a change that occurs frequently is not necessarily the one that matters most to the receiving agent. To address this question, we study sequential task specification handoffs and introduce CommAudit, a protocol for auditing how specifications change as they pass between agents. CommAudit measures both how often task constraints change, which we call exposure, and how much those changes affect the executor, which we call impact, using matched repair and contr

---

### [152] JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets

**链接**: https://arxiv.org/abs/2612.10937
**作者**: Chao Li, Yong Guan, Yingying Yu, Zhiyang Wang
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [153] Bridging the Agent-World Gap: Language World Models for LLM-based Agents

**链接**: https://arxiv.org/abs/2606.09032
**作者**: Yixia Li, Hongru Wang, Peng Lai, Zhiwen Ruan, He Zhu, Youxin Zhu 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [154] Initializing Kolmogorov-Arnold Networks by Weight-Space Programming

**链接**: https://arxiv.org/abs/2612.23884
**作者**: Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki and Takashi Sano
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Kolmogorov-Arnold Networks (KANs) learn a univariate function on every edge, and where their training ends depends strongly on where it starts. Rigas et al.\ showed this dependence and improved training by choosing the scale of the initial weights, which they linked to a well-conditioned neural tangent kernel (NTK). A scale, however, carries no information about the target, so every random start must still find the univariate pieces the target is made of. We instead initialize KANs by weight-space programming (WSP): a large language model (LLM) sees 40 samples of the target and writes all KAN weights in one reply, without tools or gradients, and standard training starts from these weights. In exploratory experiments on 57 random compositions generated for this study, with 100 training points, WSP initialization makes KAN training more reliable. Under L-BFGS, 2\% of written runs end above half the error of a constant predictor, against 10\% from the \texttt{pykan} default and 13--27\% f

---

### [155] Is It Culture or Numbers? Disentangling Cultural Bias from Numerical Fragility in LLM Mathematical Reasoning

**链接**: https://arxiv.org/abs/2612.19048
**作者**: Kiran Pradeep, Aditya Tomar, Nihar Ranjan Sahoo, Pushpak Bhattacharyya
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly evaluated not only for their mathematical reasoning ability but also for whether this ability generalizes equitably across cultural contexts. Recent studies have reported lower mathematical reasoning accuracy when standard benchmarks are culturally adapted to non-Western settings, interpreting this degradation as evidence of cultural bias in mathematical reasoning. However, cultural adaptation often modifies more than cultural semantics: replacing currencies, measurement units, and quantities can simultaneously introduce substantial numerical perturbations, making it difficult to determine whether performance degradation is caused by culture or by changes to the numerical structure of the problem. For every problem, we independently manipulate two dimensions: cultural entities, including names, foods, locations, currencies, and units, and numerical values resulting from metric and currency transformations. This produces three controlled var

---

### [156] CogFaith: Counterfactual Auditing of LLM Rationales for Cognitive Screening from Language

**链接**: https://arxiv.org/abs/2612.20329
**作者**: Xuan Zhang, Guiling Wang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly explored for language-based cognitive screening from picture-description speech, such as the classic Cookie Theft task, and can provide natural-language rationales alongside their predictions. In clinical and caregiving settings, these rationales are not incidental: they may shape how clinicians interpret a cognitive change or plan follow-up care, so whether a model's stated reasons actually reflect its underlying judgment is a practical safety concern, not just an interpretability curiosity. We introduce CogFaith, a counterfactual framework for auditing the behavioral faithfulness of LLM-generated rationales. For each transcript, the target LLM produces a prediction and free-form reasons with cited evidence; the reasons are mapped to cognitive-linguistic categories, the cited evidence is locally removed, and the same model re-evaluates the edited transcript. We evaluate four LLMs on 100 PROCESS-2 transcripts (50 healthy controls, 50 dement

---

### [157] Replay for LLM Continual Learning with Multi-Teacher On-Policy Distillation

**链接**: https://arxiv.org/abs/2611.02746
**作者**: Yiqiao Qiu
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [158] Restorative Swarming: Decomposing Behavioral Rehabilitation in LLM Agent Networks

**链接**: https://arxiv.org/abs/2612.19277
**作者**: Lamogha Chiazor, Jasmina Gajcin, Elizabeth Daly
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM agents increasingly operate in multi-agent settings with limited oversight and no single point of control, adversarial agents that violate community norms or infringe on shared infrastructure create a governance problem. Disciplinary responses such as blocking require direct control over the rogue that the intervener may lack. We propose restorative swarming, in which a coordinated swarm of benevolent agents pressures a rogue with cooperative actions and reflective messages. To ask how any shift is maintained, we apply a phased protocol centered on a withdrawal phase, crossed with a memory-clearing manipulation (a laboratory diagnostic that wipes the rogue's context at withdrawal). Together they distinguish three operational patterns: (1) cooperation that rebuilds from an empty context; (2) cooperation held by the retained context; and (3) compliance that collapses as soon as pressure lifts. The distinction rests on interventions on the rogue's context, not on a classifier's jud

---

### [159] Tokenomics 1: The Arithmetic of Large Language Model Inference -- Roofline Limits, KV-Cache Economics, and What API Prices Reveal about Model Size

**链接**: https://arxiv.org/abs/2612.19087
**作者**: Rajat Sainju
**来源**: cs.LG cs.DC
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We derive, from first principles, the framework that sets the cost and speed of serving large language models, then invert it to ask what API prices reveal about closed-weight models. A roofline decomposition of decoding into weight fetch, KV-cache fetch, and arithmetic yields the latency and cost-per-token curves of every serving regime; a critical batch size of about 300 S for a mixture-of-experts model of sparsity S; a context length beyond which decoding cannot be compute-bound at any batch size; and a memory-capacity limit that often binds first. We treat tensor, expert, and pipeline parallelism, showing that the training pipeline bubble vanishes in steady-state decode but reappears as latency and required concurrency. From the roofline we derive a ceiling on KV-cache bytes per token, 2N_act/(L R), about 3.3 kB at 100B active parameters and 200K context, and show that five released full- or latent-attention models exceed their own ceilings at 128K context by 24-170x, while a hybri

---

### [160] Cross-Lingual Equity in LLM Phonological Competence: G2P and IPA Comprehension

**链接**: https://arxiv.org/abs/2612.22457
**作者**: Qi Li, Peida Miao, Tao Ji, Tao Gui, Qi Zhang, Xipeng Qiu 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How equitably do large language models (LLMs) produce and interpret phonological representations across languages? We evaluate nine LLMs on grapheme-to-phoneme conversion (G2P) in 108 languages. In 60 of these languages, six models also answer matched reading comprehension questions. Each item appears in standard orthography and in a version with the passage, question, and answer options transcribed in the International Phonetic Alphabet (IPA). The seven core models rank languages almost identically by phoneme error rate (Kendall's $W = 0.910$), with substantially higher error rates in low-resource languages. Language family accounts for the largest share of explained variation in G2P error. All six models answer fewer questions correctly in the IPA condition, with mean accuracy losses ranging from 2.2 to 32.0 percentage points. Across languages, these losses correlate strongly with mean G2P phoneme error rates (Spearman's $\rho = 0.764$). Verbalized confidence tracks how closely trans

---

### [161] Safe Crowd Redistribution Decisions from IoT People Counts with Integrity Monitoring and Guarded LLM Agents

**链接**: https://arxiv.org/abs/2612.21325
**作者**: Aeshah Alsughayyir, Amil Khanzada, Ahmad Showail
**来源**: eess.SY cs.AI cs.CY cs.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> At busy religious and heritage sites, crowd operators see people counts from Internet of Things (IoT) sensors, but safety depends on how densely people are packed inside a site. We present Count-to-Decision (C2D), which turns these counts into safety-aware advice on moving visitors between sites. C2D estimates each site's occupancy, checks each sensor's reliability, forecasts the next few hours, and plans moves that aim to keep each site under its safe density limit. Language-model assistants read operator instructions but cannot act alone: a fixed checker approves every plan and accepts only rules that tighten limits. We test C2D on three public count datasets (a campus gym, a building entrance and two tourist sites in Japan) and, since no Madinah counts exist yet, on a simulator of four of its historical sites that follows real prayer times. All hypotheses were fixed before the main runs, and we report those not supported. Counting entries and exits alone cannot show how many people 

---

### [162] EvoVerilog: Large Language Model Assisted Evolution of Verilog Code

**链接**: https://arxiv.org/abs/2508.13156
**作者**: Ping Guo, Yiting Wang, Wanghao Ye, Yexiao He, Ziyao Wang, Xiaopeng Dai 等 (8 人)
**来源**: cs.AR cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [163] MIA: Runtime-Reconfigurable Access to Model Internals in LLM Inference Engines

**链接**: https://arxiv.org/abs/2612.22967
**作者**: Yunhua Fang, Ching-Yun Ko, Sarathkrishna Swaminathan, Tong Zhang, Pin-Yu Chen
**来源**: cs.DC cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Models (LLMs) and agents see broader deployment, runtime-time monitoring and intervention become increasingly important. This requires an inference engine to accept diverse requests asking for different layers, tokens, and vectors within one batched step, while meeting the latency targets. However, existing inference engines, which are primarily optimized for high-throughput text generation, are not designed to handle such heterogeneous request efficiently. Recent systems narrow this gap, but each pays for it by trading either throughput, write access, model support, or internal types. Therefore, we present MIA, a plugin for native vLLM server that captures and steers model internals at near-native efficiency. MIA consists of two primary parts, a Scheduler and a Courier. Before each step, the Scheduler decides what each request should read or write based on the batch and turns that decision into a routing entry. The GPU then replays the CUDA graph that reads and write

---

### [164] Defense-in-Depth at the Perception-Reasoning Interface of LLM-Centric Agentic UAV Swarms

**链接**: https://arxiv.org/abs/2610.03319
**作者**: Mohammadhossein Homaei, Yousef Emami, Sajad Homayoun, Rahim Taheri, Hao Zhou, Miguel Gutierrez Gaitan 等 (7 人)
**来源**: cs.CR cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [165] Beyond the AI-Written Paper: Lessons for Responsible Research from an AI-Only Conference Track

**链接**: https://arxiv.org/abs/2612.20152
**作者**: Pal Varga, David Carrascal, Jaime Galan-Jimenez, Elisa Rojas, and Christian Esteve Rothenberg
**来源**: cs.NI cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The usual question about artificial intelligence (AI) in research is whether it can write a publishable paper. This article asks a different one: once AI systems both write and review papers, what must humans still do to keep research responsible? We answer from inside an experiment. The 22nd International Conference on Network and Service Management (CNSM 2026) ran an experimental track in which large language model (LLM) agents generated complete papers under human "Research Directors", three LLMs reviewed them under a common rubric, and a human-led inverted panel discussed the selected work. Across 21 submissions and 63 reviews, the LLM reviewers agreed on the order but not on the scale, rule violations were caught by one reviewer only, and a silent pipeline error was found by a human audit. A peculiar verbatim prompt of one submission shows how both its strengths and its flaws follow from the human design of that prompt. Our thesis is that the manuscript has become the easy part - 

---

### [166] Collective Alignment in LLM Multi-Agent Systems: Disentangling Bias from Cooperation via Statistical Physics

**链接**: https://arxiv.org/abs/2605.10528
**作者**: Cristiano De Nobili
**来源**: cond-mat.stat-mech cs.CL cs.MA physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [167] Trustworthy Evaluation of Deployed LLM Agents: Closing the Loop from Measurement to Release

**链接**: https://arxiv.org/abs/2611.07051
**作者**: Ruifeng Ren, Gun Ahn
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [168] A Self-Calibrating Framework for Analog Circuit Sizing Using LLM-Derived Analytical Equations

**链接**: https://arxiv.org/abs/2604.07387
**作者**: Antonio J. Bujana and Aydin I. Karsilayan
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [169] VeriMA: Memory-Enhanced LLM Agents for Verilog Code Generation

**链接**: https://arxiv.org/abs/2612.23601
**作者**: Zhao Yuxin, Zhang Zhiqin, Zhang Ni, Hu Jinhai, Lin Zhuoyi, Cao Zhiguang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based Verilog code generation has shown promise in reducing manual hardware design effort, but current agent-based systems still struggle with complex Register-Transfer Level (RTL) tasks. Simulation feedback is often routed as raw failure information, repairs are weakly grounded in signal behavior, and iterative debugging can revisit ineffective edits. We propose VeriMA, a memory-enhanced multi-agent framework for RTL generation built around route-aware context orchestration, structured evidence feedback, and scope-aware memory. VeriMA routes retrieved candidates, design knowledge, verification results, waveform traces, and previous attempts across the staged agentic workflow. It converts waveform mismatches into semantic evidence for targeted repair and separates loop-local, task-local, and cross-task memory to reduce repetitive ineffective repairs. Experiments show that VeriMA surpasses current methods, achieving a 99.4% syntax pass rate and 97.4% functional pass rate on VerilogE

---

### [170] Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients

**链接**: https://arxiv.org/abs/2612.06575
**作者**: Yining Wu, Reyhaneh Hosseinpourkhoshkbari, Max Bareither, Tianshu Du, Caitlyn Pratt, Richard M. Golden 等 (7 人)
**来源**: cs.CL cs.HC
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [171] LLM Judges as Raters: A Pre-Registered Audit of Severity, Halo, Reliability, and Version Instability in LLM Essay Scoring on Public Corpora

**链接**: https://arxiv.org/abs/2608.29517
**作者**: Veerendra Kumar Sunkavalli
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [172] The Economics of LLM-Driven Program Search: What Model, Method, and Budget Achieve

**链接**: https://arxiv.org/abs/2612.04951
**作者**: Tuyen Tran, Raffay Hamid
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [173] CompliBench: Benchmarking LLM Judges for Compliance Violation Detection in Dialogue Systems

**链接**: https://arxiv.org/abs/2604.12312
**作者**: Jingbo Yang, Guanyu Yao, Bairu Hou, Xinghan Yang, Nikolai Glushnev, Iwona Bialynicka-Birula 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [174] LLM Code Judging Declines Less Than Code Writing in Low-Resource Programming Languages

**链接**: https://arxiv.org/abs/2612.22722
**作者**: Aayush Neupane, Janak Sharma
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models write much worse code in low-resource programming languages, which have little public code to learn from. We ask whether they also lose the ability to judge code in these languages, that is, to tell a correct program from an incorrect one. We test six open models ranging from 2B to 27B parameters on HumanEval and MBPP problems across 18 programming languages from MultiPL-E. We find that writing accuracy falls steeply as public code becomes scarce, but judging skill falls much less. In the three rarest languages, OCaml, D, and Racket, Qwen3.5-9B retains only 26% of its Python writing accuracy but 76% of its Python judging skill. This gap is reliable for five of six models on HumanEval and all six on MBPP, and it shrinks as models grow. We also test whether judging can improve code generation. Among ten generated programs, selecting the compiling program with the highest judge score improves accuracy by up to 16 percentage points over random selection among compilin

---

### [175] ActiveTool Discovery and Retrieval for LLM Agents: From Relevance toExecution

**链接**: https://arxiv.org/abs/2612.22756
**作者**: Mohammad Asadolahi, Amirfarhad Farhadi, Azadeh Zamanifar, Touraj BaniRostam, Samira Talebi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents discover tools in large catalogs such as Model Context Protocol (MCP) servers and Agent Skills, where the capabilities needed for execution may be semantically distant from the task description. We study active tool discovery as an acquisition-control problem, separating which capability to seek (target selection) from how to express the retrieval query (query rendering). We identify the Prerequisite Exposure-Selection Gap: when shown the inferred frontier of unmet prerequisites, LLMs given discretion select an on-frontier capability in at most 20% of decisions across the evaluated model families and reasoning-effort settings. Explicit instruction raises this rate to 77% in the main policy comparison. We formulate Execution-Grounded Capability Acquisition (EGCA), in which evolving execution dependencies determine which capability an agent seeks next. ToolDerive implements EGCA by reasoning backward from the goal when typed execution stalls, identifying an unmet input require

---

### [176] Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization

**链接**: https://arxiv.org/abs/2612.21533
**作者**: Yongkang Yang, Yi Liu, Yangrong Hu, Peijie Dong, Angqing Jiang, Zhiyuan Fan 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training quantization (PTQ) is widely adopted to reduce the memory and inference cost of large language models (LLMs) at low bit widths. Although learned orthogonal rotations preserve low-bit accuracy far better than fixed Hadamard transforms, what these dense transformations actually learn remains poorly understood. Through bidirectional attribution across architectures, bit widths, and methods, we find that a global rotation acts primarily on a single nearly input-invariant position, the attention sink, effectively selecting static discrete codes. Moreover, keeping this sink in full precision is suboptimal, because learned low-bit codes broadcast a reusable key-value shift through attention to offset downstream quantization drift. Based on this insight, we propose SinkRound, which retains a training-free Hadamard rotation and learns static per-channel rounding offsets for the sink token by minimizing output KL divergence. SinkRound keeps all quantized values on the standard inte

---

### [177] From Description to Interactive VR Scene: An LLM Agent for Authoring Immersive Experiences

**链接**: https://arxiv.org/abs/2612.23044
**作者**: Rongqian Chen, Allison Andreyev, Xuan Wang, Jianan Jiang, Bin Li, Tian Lan
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Authoring interactive immersive scenes for healthcare training and patient education today requires sustained collaboration between developers, 3D-modeling artists, and clinicians, putting immersive medical visualization out of reach for most domain experts. We present an LLM-based multi-module agent that turns a single natural-language description into a fully populated, interactive VR scene, lowering the authoring barrier from code and 3D tooling to natural language commands. A closed loop between a Python reasoning core and a Unity runtime combines a frontier-LLM planner with lightweight VLM critics grounded in three orthogonal screenshots. A separate interaction layer compiles affordances and story logic into a JSON so runtime response is LLM-free. Across fifteen diverse healthcare scenarios (45 trials), the agent recovers the correct object set in every scene at 5.1 frontier-LLM calls and 113 s per trial, and generates coherent multi-beat story lines averaging 5.0 beats per scenar

---

### [178] CSPO: Hidden-State Cloud Geometry for Semi-Supervised Preference Optimization in LLM Reasoning

**链接**: https://arxiv.org/abs/2608.01014
**作者**: Yuzhou Liu, Xiyang Hu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [179] Silent Miscompilation and Prompt Injection in LLM-Based Compiler Optimization: A Case Study

**链接**: https://arxiv.org/abs/2612.19294
**作者**: Boyang Yi, Ningning Xu
**来源**: cs.AI cs.CR cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly used to rewrite code inside compilers, where flawed rewrites still compile while silently altering program behavior. Pairing the model with a formal checker is meant to prevent this, yet we find that checker approval does not guarantee correctness. Examining LLM-VeriOpt, an LLVM optimizer that uses Alive2 both in its training reward and as its output gate, we show that on loops, approval and correctness quietly diverge. In the system's released benchmark outputs, 46 of 65 checker-approved loop rewrites (71%) fail a deeper check, and 32 produce wrong results when run; a factorial function, for example, returns 2 instead of 6. Regenerating the rewrites reproduces this failure. In practice, the flaw is invisible: under Alive2's default loop bound, which the system keeps, these errors raise no warning, and that bound looks best on every signal visible at verification time -- yielding the most approvals, the fastest checks, and no timeouts. Deeper chec

---

### [180] From Natural-Language Questions to Auditable Packet Evidence with an Agentic LLM

**链接**: https://arxiv.org/abs/2612.24427
**作者**: Carlota de la Vega-Soriano, Irene Gos\'alvez-White, Roberto Mag\'an-Carri\'on and Pedro Garc\'ia-Teodoro
**来源**: cs.NI cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Interpreting packet captures involves manually selecting protocol views, inspecting fields, and correlating packets, a process that becomes increasingly impractical as alert volumes grow. We present an on-premises agentic pipeline that translates natural-language analysis intents into actionable insights, grounded in auditable packet-level evidence. An analyst submits a query through a chat interface, where an agent orchestrator directs a locally hosted LLM to invoke Model Context Protocol (MCP) tools and follow a skill that specifies how to locate the capture and select relevant views. The tools apply predefined, protocol-specific Wireshark display filters, preventing the model from generating filters or accessing raw packet bytes, while the server independently logs every tool invocation, decoupled from the model's textual output. In an evaluation comprising five questions about an Nmap scan capture, the model selected the expected views in all cases, producing three correct answers,

---

### [181] HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction

**链接**: https://arxiv.org/abs/2612.24578
**作者**: Yating Pan, Qi Su, Jun Wang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) now support quantitative history through information extraction and data analysis, especially in intellectual history. Yet three limitations hinder their adoption in historical research: existing work (i) operationalizes ideas as lexical forms rather than the broader, more abstract constructs historians study; (ii) stays confined to information extraction or diachronic case studies, leaving long-horizon historical patterns out of reach; and (iii) rarely traces findings back to sources for interpretation. To address these gaps, we propose HistCaliper, a scholar-calibrated, LLM-driven framework for large-scale idea graph induction and quantitative historical analysis. Guided by a research protocol reconciled among domain scholars, LLMs induce source-grounded idea graphs from historical texts, which HistCaliper organizes into macro-level representations with computable features for long-horizon historical discovery. We apply it to Chinese and Latin classics sp

---

### [182] RHyVE: Competence-Aware Verification and Phase-Aware Deployment for LLM-Generated Reward Hypotheses

**链接**: https://arxiv.org/abs/2604.28056
**作者**: Feiyu Wu, Xu Zheng, Zhuocheng Wang, Yi ming Dai, Hui Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [183] LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems

**链接**: https://arxiv.org/abs/2612.21308
**作者**: Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, Raghuram Malpe Pai, Krishna Suman Dara
**来源**: cs.AI cs.CR cs.DC cs.LG cs.NI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a verifier node. Re-reading the merged context from raw tokens wastes compute, yet reusing precomputed Key-Value (KV) caches on Multi-Head Latent Attention (MLA) models raises three architecture, verification, and governance challenges. Shifting a worker branch in Rotary Position Embedding (RoPE) space breaks its earlier attention to the shared prompt and omits sibling attention. Existing repair methods such as CacheBlend unpack MLA's 512-dimensional cache vectors into per-head tensors, multiplying memory and network traffic by 8.89x (measured on 16-head DeepSeek-V2-Lite) and analytically up to 71.11x on 128-head DeepSeek-V3. Accepting remote KV caches also exposes the verifier to HijackKV poisoning, where hidden u

---

### [184] Tunable Tool-Call Rates in LLM Agents via Representation Steering

**链接**: https://arxiv.org/abs/2608.25198
**作者**: Yuqi Chen, Vincent Siu, Yang Liu, Dawn Song, Chenguang Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [185] Large Language Model Disagreement Reflects Code Definition Complexity and Human Coding Difficulty

**链接**: https://arxiv.org/abs/2612.19378
**作者**: Vedant Khatri, Elham Tajik, Bahar Shahrokhian, Conrad Borchers
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning analytics often relies on qualitative coding to identify, scale, and interpret constructs in data. Prior work has shown that disagreement between two large language model agents indicates ambiguity in a codebook. We extend that line of research in three ways. First, we test the result on a second dataset from a different tutoring setting, with Qwen 2.5 (7B) and Llama 3.1 (8B) as the two agents. Again, codes with lower human inter-rater reliability were the ones on which the two agents disagreed most. Second, we undertake a novel study of codebook complexity in relation to agent disagreement. We find that agents disagreed more on codes whose definitions describe more than one indicator. Third, we test whether an agent, Qwen 2.5 (14B), can improve a codebook through disagreement-guided revision. In this experiment, agents coded the data again based on the refined codebook. We then compared those codes with human labels. Revision did not reliably improve agreement across three di

---

### [186] Concurrent Criterion Validation of a Validity Screen for LLM Confidence Signals via Selective Prediction

**链接**: https://arxiv.org/abs/2604.17716
**作者**: Jon-Paul Cacioli
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [187] VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers

**链接**: https://arxiv.org/abs/2612.21640
**作者**: Hong Kang, Eric Wang, Oguzhan Baser, Nico Vergauwen, Sam Kazemian, Elahe Sadeghi 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly turn natural-language requests into real-world actions, where a single hallucinated field can cause irreversible loss. We study this problem in decentralized finance (DeFi), a high-stakes domain where every transaction can be replayed deterministically. We introduce VIC-HTN (Verifiable Intent Compilation via Hierarchical Task Networks), a neuro-symbolic compiler that restricts the LLM to an untrusted parser emitting only a typed intent. A deterministic envelope then completes missing fields, plans hierarchically, and grounds execution-critical parameters from a trusted registry and pinned chain state. It checks constraints and abstains on ambiguous or infeasible requests. We also introduce RIVET, a benchmark of 4,300 episodes grounded in real, replay-verified transactions, including 300 mined multi-step composites. Across nine parsers spanning 4B-effective to 284B parameters, VIC-HTN improves transaction-argument correctness by 9.6-35.1 pe

---

### [188] Quantum Range Query for Spatial--Temporal--Semantic Trajectory Data with LLM-Enriched Place Summaries

**链接**: https://arxiv.org/abs/2612.23792
**作者**: Hao Li, Zhihang Liu, Jinlin Wu, and Xiao Huang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficient range querying is fundamental to large-scale trajectory data analysis, yet classical spatial indexes remain constrained by the cost of identifying and retrieving matching records. Emerging quantum algorithms offer new opportunities for accelerating data retrieval, but their application to multidimensional spatial--temporal--semantic trajectory data remains underexplored. This paper introduces Quantum Range Query (QRQ), a hybrid quantum--classical framework that integrates classical spatial indexing with quantum search and LLM-enriched place semantics. QRQ extends three established index structures, namely KD-tree, packed R-tree, and TB-tree, by combining classical geometric pruning with quantum random-access memory (QRAM) and amplitude amplification to prepare matching records in quantum superposition. An additional semantic layer incorporates hierarchical place categories and LLM-generated place summaries to support spatial--temporal--semantic retrieval. Experiments on four 

---

### [189] Validate, Diagnose, Distill: Meaning-First Evaluation of LLM Text Simplification for Accessible Psychosocial Counselling

**链接**: https://arxiv.org/abs/2612.23275
**作者**: Eric Rudolph, Philipp Steigerwald, Jens Albrecht
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For readers with cognitive or language impairments, text-based psychosocial counselling is often written in inaccessibly complex German. Our mobile counselling app therefore translates counsellor messages into simplified language on demand. The scenario is critical because a simplification error can distort therapeutic meaning. We present a three-stage study (validate, diagnose, distill) of this setting and show that the simplifications that an LLM judge scores better often lose more meaning. Validate: against 1,465 human ratings, a pairwise LLM judge prompted with the domain's plain-language rules reaches the correlation of trained raters and is robust to position bias and self-preference. Diagnose: a critic-refine loop (the loop) built from this judge wins its duels. But the criterion favours simplicity over meaning preservation, and in counselling an omission may remain invisible to the reader. When we score meaning first, the verdict flips in the duels that meaning decides: the loo

---

### [190] Who Owns Creativity and Who Does the Work? Investigating Creative Agency in LLM-assisted Research Ideation across Different Control Configurations

**链接**: https://arxiv.org/abs/2601.12152
**作者**: Houjiang Liu, Yujin Choi, Sanjana Gautam, Gabriel Jaffe, Soo Young Rieh, Matthew Lease
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [191] HeavyWater and SimplexWater: Distortion-Free LLM Watermarks for Low-Entropy Next-Token Predictions

**链接**: https://arxiv.org/abs/2506.06409
**作者**: Dor Tsur, Carol Xuan Long, Claudio Mayrink Verdun, Hsiang Hsu, Chen-Fu Chen, Haim Permuter 等 (8 人)
**来源**: cs.CR cs.AI cs.CL cs.CY cs.IT cs.LG math.IT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [192] Is it "the student" or "the misconception"? Scaling feedback with large language models and examining when it helps

**链接**: https://arxiv.org/abs/2612.21169
**作者**: Eamon Worden and Jiayi Zhang and Shashank Sonkar and Yanping Pei and Sarah Miller and Wen-Chiang Ivan Lim and Morgan Lee and Adam Sales and Neil Heffernan
**来源**: cs.CY cs.AI cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Digital learning platforms can tell students their answer is wrong, but writing error-specific hints for every common wrong answer is difficult to scale. With input from two experienced teachers, we used a large language model (LLM) to generate and screen hints for 3,861 common wrong answers to seventh-grade mathematics problems. We tested them in two concurrent randomized trials (21,692 students) embedded in routine classwork and homework on \platformname{}. In Study 1, LLM-generated hints were compared with correctness feedback alone. For students who had answered none of their previous five problems correctly, the hints raised the odds of correcting the answer on the next attempt (OR 1.15; predicted probability 55.6\% vs. 52.1\%) and of solving the next problem unassisted (OR 1.07; 42.5\% vs. 40.8\%). In Study 2, we detected no difference between LLM-generated and existing teacher-written hints on either outcome. In a post hoc analysis (Study 3), we classified each wrong answer by i

---

### [193] Training LLM Agents to Recover from Tool-Response Interruptions

**链接**: https://arxiv.org/abs/2612.23508
**作者**: Sirui Chen, Yutian Chen, Yuting Luo, Yu Wang, Beier Zhu, Hanwang Zhang 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the cor

---

### [194] Large Language Model-Assisted Adaptive Heuristic Search for Agile Earth Observation Satellite Scheduling

**链接**: https://arxiv.org/abs/2611.04458
**作者**: He Wang, Yeye Liu, Ruijie Li, Xuemei Jiang, Junyu Wu, Lining Liu Zhuoqi Man 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [195] QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance

**链接**: https://arxiv.org/abs/2612.22469
**作者**: Haji Gul, Piotr Koniusz
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge graphs (KGs) support many applications, such as question answering, recommendation systems, and retrieval-augmented generation. However, they often contain semantic noise, which refers to incorrect but seemingly reasonable facts (triples). Detecting these errors at scale is difficult because manual verification requires significant time. Although tri-embedding ensembles such as TREND (Tri-embedding Noise Detection) improve automated detection, they have various limitations: (i) they rely only on structural embedding signals and overlook the world knowledge captured by large language models (LLMs); (ii) they produce uncalibrated scores and cannot express uncertainty; and (iii) they require manual review of all flagged triples, keeping review costs proportional to the number of flagged triples. This study introduces QuERA, a neuro-symbolic detector that combines LLMs with KG reasoning. QuERA (a) combines KG embeddings with a retrieval-augmented LLM-based evidence verifier, (b) 

---

### [196] Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked

**链接**: https://arxiv.org/abs/2612.16607
**作者**: Feng Wei
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [197] Meta-Cognitive Memory Policy Optimization for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2605.30159
**作者**: Ziyan Liu, Zhezheng Hao, Yeqiu Chen, Hong Wang, Jingren Hou, Ruiyi Ding 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [198] HOJO-ASR Technical Report

**链接**: https://arxiv.org/abs/2612.19049
**作者**: HojoAI Team
**来源**: cs.CL cs.SD eess.AS
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multilingual and multi-dialect speech recognition in real-world scenarios remain challenging due to complex acoustic conditions, frequent code-switching, and non-standard pronunciation. We present Hojo-ASR, a family of speech recognition models comprising Hojo-ASR-V1 for English-centric scenarios and HojoASR-Multi-V1 for multilingual scenarios covering 10 foreign languages and 10 Chinese dialects. Built on the Qwen3-4B large language model, Hojo-ASR adopts a Speech-Encoder + Conformer-Adapter + LLM architecture that couples fine-grained acoustic feature extraction with long-range semantic modeling. We design a six-stage modular training pipeline and introduce Group Relative Policy Optimization (GRPO) based reinforcement learning for targeted post-training, which substantially improves robustness under noisy and conversational conditions and reduces average English word-error rate from 4.89 to 4.46. For multilingual training, we incorporate multi-objective optimization (MOO) to resolve 

---

### [199] From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics

**链接**: https://arxiv.org/abs/2612.25066
**作者**: Max Rizzuto, Dinah Rabe, Khoa Lam, Benjamin Lange, and Shea Brown
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Third-party AI assurance has been the subject of many recent proposals and initiatives as AI system behavior has come under increasing public and legal scrutiny. Many evaluations that are the subject of assurance rely on an LLM-as-a-judge because the volume and complexity of AI outputs make full human review infeasible. LLM judges can misclassify outputs, but existing evaluations commonly report the judge's raw pass rates with a confidence interval that treats the judge as error-free. That raw rate is biased in a direction that is unknown without calibration, and the confidence interval omits the uncertainty in estimating the judge's error rates, which dominate uncertainty when calibration data are scarce. The resulting metric is evidence about the judge as much as about the system under evaluation and is not suitable evidence for assurance conclusions about system behavior. We restate an established correction for this biased estimator and show its consequences for assurance practice 

---

### [200] Measuring Rare Events with LLM Judges: Challenges and Practical Mitigations

**链接**: https://arxiv.org/abs/2612.19275
**作者**: Sanket Bhat and Taha Bahadori
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large platforms use LLM judges and sampled human review to monitor rare events, but limited review budgets can make prevalence estimates hard to interpret. We study a common workflow that scores traffic and reviews samples of flagged and unflagged items, quantifying how sampling, annotation discrepancies, and judge performance affect weekly estimates and comparisons over time. In an illustrative base case, uncertainty about missed events accounts for over 99\% of sampling variance, giving a 37\% relative standard error despite a million scored items, and nominal 95\% intervals cover prevalence only 26\% of the time. We examine three mitigations: allocating review using auxiliary classifier scores, pooling unflagged reviews across weeks, and intervals that account for unobserved misses. We highlight their benefits and limitations, helping practitioners plan review budgets and interpret rare-event metrics.

---

### [201] Online Habit Compilation with Sublinear Epistemic Wakeups under Non-Stationary Dynamics

**链接**: https://arxiv.org/abs/2612.20085
**作者**: Shiqi Cao (City University of Hong Kong)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Querying a large language model (LLM) at every embodied step incurs multi-second latency and linear token cost on repetitive routines, while frozen fast policies or single-signal deferral gates fail under unseen hazards or silent reward reversals. We present HabitController, a zero-pretraining online CPU habit compiler (0.03-0.05 ms median local step; 0.91-1.11 ms with rehearsal). It pairs Sherman-Morrison epistemic gating and an expanding 2-layer tanh MLP with an asymmetric outcome-shortfall predictor that triggers directional rank-1 eligibility-trace covariance inflation and localized replay decay on unexpected outcomes or hazards. Under covariance updates on completed wakeups, we give worst-case failure bounds for pure state-novelty and pure post-hoc gates (Proposition 1) and separate i.i.d. slip denoising from deterministic bias ceilings (Proposition 2). Directional rank-1 inflation bounds epistemic-exceedance wakeups $N_{\text{epi}}(T)$ by $[d\log(1+T/(d\lambda))+ML\log(1+T/\lambd

---

### [202] Reachability Across the NL/PL Boundary: A Taxonomy-Driven Dataflow Model for LLM-Integrated Applications

**链接**: https://arxiv.org/abs/2603.28345
**作者**: Zihao Xu, Xiao Cheng, Ruijie Meng, Yuekang Li
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [203] Humor Tax: Post-Training Improves LLM Humor But At What Cost?

**链接**: https://arxiv.org/abs/2612.21459
**作者**: Killian Dunne, Jatin Agrawal
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Does post-training impose a measurable "humor tax" on language models? We start by separating three outcomes often conflated in humor evaluation: failure to produce a usable joke, funniness conditional on a valid attempt, and the repetition of responses elicited by the same prompt. Eleven open checkpoints spanning Tulu 3 and OLMo 3.1 training sequences, a Qwen2.5 base-instruct pair, and a same-base Llama-Tulu comparison generate repeated samples for 100 constrained clean and dark prompts. We use a human study of 2,330 pairwise judgments from 64 raters to compare base and final checkpoints and calibrate an LLM judge. Its prespecified OLMo/Qwen endpoint contrast provides confirmatory evidence; the calibrated LLM tournament maps intermediate stages, while embeddings and structured annotations measure diversity. The confirmatory OLMo/Qwen final-minus-base win-probability difference, combining human votes with deterministic scores for unusable outputs, is +0.262 (95 percent CI [+0.192, +0.3

---

### [204] CIFR: Reinforcing Persona Robustness and Fidelity

**链接**: https://arxiv.org/abs/2612.23695
**作者**: Rui Xu, Yinghui Xu, Libo Wu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Persona prompting, which instructs a large language model (LLM) to answer as a person with a given identity, systematically distorts model behaviour. An irrelevant identity leaks stereotypes into unrelated reasoning, while a relevant identity is often ignored. Prompt-based debiasing is repeatedly shown ineffective, and inference-time methods flatten all persona behaviour, erasing legitimate personalization along with the leak. We argue that the reason is a tension between the requirements themselves: a persona model owes an expertise advantage to a matching identity, robustness to irrelevant attributes, and fidelity to graded ones, yet any procedure that makes a model ignore an identity also erases the expertise signal that makes personas useful. We propose CIFR, a reinforcement-learning method that operationalizes these desiderata as a reward. For each item, CIFR rolls out neutral, irrelevant, and relevant personas, then penalizes decision shift under the irrelevant persona (counterfa

---

### [205] SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents

**链接**: https://arxiv.org/abs/2612.12436
**作者**: Qiang Yu, Chuanyi Liu
**来源**: cs.CR cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [206] TravelPlanner: Intelligent Multimodal Route Optimization and LLM-Driven Personalized Itinerary Generation

**链接**: https://arxiv.org/abs/2612.20941
**作者**: Sundaram, Sambhav Mishra, Aggimalla Abhishek, Nenavath Likhith Naik, Snehalatha S H, Animesh Chaturvedi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Travel planning requires coordinating multiple heterogeneous services, often leading to fragmented user experiences. We present TravelPlanner, a cloud-based full-stack system that integrates large language models (LLMs) with real-time data services to generate personalized, end-to-end travel itineraries. The system combines (i) Gemini-based itinerary generation, (ii) a schedule-aware multimodal route optimization module using A* search, and (iii) cloud-native data services for scalable personalization via user historical data. Unlike traditional recommenders, TravelPlanner produces coherent day-by-day plans directly from natural language inputs while respecting constraints such as budget, duration, and transport availability. The comparative route analysis demonstrates fastest, cheapest, and balanced routes with respect to travel time and overall cost.

---

### [207] Evaluating Scaffolding-Oriented Multi-Agent Large Language Model System for Clinical Interview Training

**链接**: https://arxiv.org/abs/2609.10939
**作者**: Luming Yang and Haoxian Liu and Siqing Li and Rong Jia and Yue Xiao and Guanhua Chen and Li Lu
**来源**: cs.MA cs.AI cs.HC
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [208] Are We Testing the Target or the Stub? A Study of LLM-Generated Fuzz Harnesses for Autonomous Driving Software Stack

**链接**: https://arxiv.org/abs/2612.19864
**作者**: Md Wasiul Haque, Sagar Dasgupta, Mizanur Rahman, Md Rayhanur Rahman
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fuzz testing relies on harnesses that connect generated inputs to the software under test. Large language models (LLMs) increasingly automate harness generation and compiler-guided repair, but successful compilation does not guarantee that the resulting harness exercises its intended target. Repairs may satisfy build requirements while introducing incomplete artifacts or substituting locally defined code for the original implementation. These failures raise a question about target fidelity: whether generated harnesses preserve and exercise the software they are intended to test. We introduce FIDAGENT, a target-fidelity-centered framework for evaluating agentic fuzz-testing workflows. The framework combines harness generation and repair with an independent, multi-level assessment that traces artifacts from source code through compilation, binary provenance, runtime execution, and crash attribution. We demonstrate FIDAGENT on Autoware, an integrated autonomous-driving software stack, eva

---

### [209] SpeCo: Unifying Draft Model Training for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.23918
**作者**: Peixiang Tan, Shuang Li, Runping Chen, Shuai Yuan, Jihuan Li, Yiran Xiong 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL). However, newly released target models require standalone drafter training, while policy updates during RL may rapidly degrade fixed drafters. We introduce SpeCo, a unified framework supporting both standalone pre-training and online co-training alongside iteratively updated RL policies. For standalone training, SpeCo decouples target feature generation from drafter optimization via asynchronous execution and reference-based delivery. For online co-training, SpeCo reuses rollout responses and captures target features during existing old-policy computations, eliminating redundant forward passes. Furthermore, acceptance-guided control and coordinated weight publication minimize adaptation overhead across synchronous and asynchronous RL, while Bubble Time overlaps drafter updates with rollout idle windows. By reusing RL computation and hiding adaptation

---

### [210] RudderBench: A Benchmark for Assessing the Risk of Loss of Control in Autonomous Task Execution by LLM Agents

**链接**: https://arxiv.org/abs/2612.09477
**作者**: Lijia Lv, Xuehai Tang, Biyu Zhou, Wenjie Xiao, Jizhong Han, Songlin Hu
**来源**: cs.SE cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [211] TRACS: Combining LLM-Generated Plan Trajectories with Classical Search for Numeric Planning

**链接**: https://arxiv.org/abs/2612.21833
**作者**: Chen Xu, Wenle Jiang, Hankz Hankui Zhuo
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Numeric planning requires long-horizon reasoning under logical and numerical constraints. Advances in model architecture and increases in model scale have strengthened the planning capabilities of frontier large language models (LLMs), but a single inapplicable action can invalidate an entire generated plan. We introduce TRACS, a solver-centered hybrid that exploits LLM planning capability without requiring the model to solve each problem independently. Stagnation signals trigger occasional requests for LLM continuations from selected states. Symbolic replay retains valid prefixes for integration into native eager or lazy search. Symbolic validation preserves plan validity, while bounded intervention preserves the backbone's conditional completeness. We instantiate TRACS with a 9B proposer trained on solver-verified residual continuations using supervised fine-tuning followed by policy optimization, rewarding executable progress and penalizing state revisits. Across Depots-Num and Zeno

---

### [212] Let Solvers Reason and Models Understand: Proof-Obligation-Guided Bridging

**链接**: https://arxiv.org/abs/2612.22994
**作者**: Huan Sun, Zhongyu Huang, Chaozhou Li, Zhekai Chen, Youbang Sun, ChaoChao Lu 等 (7 人)
**来源**: cs.AI cs.LG cs.LO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neuro-symbolic approaches aim to combine the flexible language understanding of neural models with the rigorous reasoning of symbolic solvers. These approaches typically use a large language model (LLM) to translate the problem expressed in natural language (NL) into formal representations and a symbolic solver to reason over these representations. However, even when individual NL statements are faithfully formalized, their semantically related expressions may still be mapped to symbolically unrelated predicates, leading to failures in downstream symbolic reasoning. To overcome this challenge, we propose Proof-Obligation-Guided Bridging (POGB). During autoformalization, POGB maintains a grounding table that records the NL semantic grounding for each formal element. When the solver encounters an unresolved proof obligation, POGB identifies candidate semantic bridges and uses an LLM to evaluate them against the recorded grounding information, thereby recovering semantic relations missing

---

### [213] Betting on Truth: Shaping LLM Metacognitive Confidence through Game-Theoretic Incentives and Batch Contrast

**链接**: https://arxiv.org/abs/2612.23649
**作者**: Hang Gao, Dimitris N. Metaxas
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) may possess internal signals correlated with answer correctness, yet these signals are not necessarily expressed faithfully through verbalized confidence. We argue that LLM metacognition should therefore be viewed not only as an intrinsic model capability but also as an elicited behavior shaped by external rules, incentives, and interaction contexts. Motivated by this perspective, we formulate confidence elicitation as a game theoretic mechanism design problem. Building on classical proper scoring principles, we introduce a correctness enhanced Brier payoff as a training free protocol that explicitly communicates the consequences of answer correctness and confidence misreporting. Its normative optimum corresponds to answer specific truthful probability reporting for an ideal expected payoff maximizer. We further introduce Batch contrastive elicitation, which presents multiple questions jointly and provides a local reference set to compare knowledge familiar

---

### [214] From One Lesson to Every Child: Constraint-Grounded LLM Adaptation of Special-Education Materials

**链接**: https://arxiv.org/abs/2612.20010
**作者**: Dongjie Wang, Ye Zhang, Mao Tian, Yanyong Huang
**来源**: cs.AI cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Every child deserves an education that enables them to learn, participate, and thrive; for students with disabilities in particular, personalization is not an optional preference but a fundamental necessity. While an Individualized Education Program (IEP) records each student's needs, manually preparing compliant materials for every lesson exceeds teachers' available time and effort. Although Large Language Models (LLMs) could reduce this workload, simple prompt-based interactions often fail to meet documented compliance requirements. Furthermore, repeated prompting introduces a regression risk, in which subsequent revisions create new violations that were absent from the preceding draft. To address these challenges, we propose a constraint-grounded framework comprising a profile-to-constraint compiler, a rubric-grounded revision loop, and a deterministic verifier. The compiler translates student profiles into machine-checkable constraints to guide initial generation; the revision loop

---

### [215] Adaptive Execution for Out-of-Core LLM Inference

**链接**: https://arxiv.org/abs/2612.22987
**作者**: Jiawei Luo, Di Wu, Simon Dobson, Blesson Varghese
**来源**: cs.PF cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Out-of-core LLM inference enables a single compute platform to run an LLM whose weights exceed its available memory by loading weights from storage during inference. However, repeated weight loading can stall computation and slow down inference. Existing systems mitigate this limitation through three strategies: reducing weight I/O, overlapping weight loading with computation, and loading weights in parallel. We uncover a previously overlooked source of performance variation: the choice and configuration of these strategies (the execution plan) must account for the LLM, device, and changing runtime conditions; otherwise, inference may see little speedup or even become slower. We present AdapLLM, which coordinates the three strategies through a novel layer-wise asynchronous weight-loading framework, deployment-aware planning, and runtime execution adaptation. Across 16 LLM--device combinations, AdapLLM outperforms all evaluated baselines, achieving up to 2.58x speedup over default llama

---

### [216] Behind The Assembly Line: Detecting LLM Authorship in Compiled Go Binaries

**链接**: https://arxiv.org/abs/2612.22549
**作者**: Richard A. Dubniczky, Lajos Balk\'anyi, Tam\'as Bisztray, Norbert Tihanyi
**来源**: cs.SE cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent studies have shown that Large Language Models (LLMs) leave distinctive stylistic fingerprints in generated source code. However, little is known about how compilation affects these fingerprints and whether they remain identifiable in compiled binaries. In this paper, we investigate LLM authorship attribution in compiled Go binaries. We introduce LLM-GoAsm, a dataset of 5,000 compilable Go programs generated by five LLMs (GPT-5 Mini, Gemini 2.5 Flash, Grok Code Fast, Llama 4 Scout, and Qwen 3 Coder) across 1,000 task-modifier combinations derived from 327 programming tasks. Each program is provided in four representations: source code, source-linked assembly, simplified source-linked assembly, and non-optimized simplified assembly. We benchmark five traditional classifiers and six fine-tuned transformer models using sliding-window and long-context strategies. On source code, Longformer achieves the highest attribution accuracy (90.21%), followed by ModernBERT (88.99%) and CodeT5 

---

### [217] RACE: Reliability-Aware Clinical Evidence Collaboration for Longitudinal Radiology Report Generation

**链接**: https://arxiv.org/abs/2612.19564
**作者**: Qingqing Gao, Yijian Fan, Tengfei Liu, Boyue Wang, Zhongfan Sun, Yongli Hu 等 (8 人)
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Radiology report generation (RRG) aims to produce clinically accurate diagnostic descriptions from medical images. In longitudinal RRG, a key challenge is not only to model current abnormalities and their temporal evolution, but also to reliably transfer multimodal clinical evidence to a large language model (LLM). Existing methods mainly focus on longitudinal evidence extraction and fusion, while overlooking the heterogeneous reliability of disease-specific evidence. Moreover, discrete disease predictions used for explicit clinical guidance may compress fine-grained pathological and temporal information and propagate uncertain predictions into unsupported statements. To address these limitations, we propose RACE, a reliability-aware representation-level interface for longitudinal RRG. RACE extracts complementary disease-state and disease-progression evidence, independently estimates the predictive reliability of the two evidence streams, and constructs a structured clinical prefix tha

---

### [218] Future Policy Approximation for Offline Reinforcement Learning in LLM Reasoning

**链接**: https://arxiv.org/abs/2509.19893
**作者**: Minjae Oh, Yunho Choi, Dongmin Choi, Yohan Jo
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [219] MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment

**链接**: https://arxiv.org/abs/2612.24434
**作者**: Yongyao Wang, Ziqi Miao, Xie Yu, Jingyuan Wang, Chao Li, Lijun Li
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human mobility generation aims to synthesize realistic point-of-interest (POI) trajectories for individual users, which requires a model to capture both transferable mobility regularities and fine-grained POI decision processes. Existing Large Language Model (LLM) approaches typically use a single policy to jointly optimize these two objectives, potentially causing gradient conflicts. Meanwhile, standard rollout-level reinforcement learning overlooks the heterogeneity of POI decisions, thereby introducing noisy credit signals. To address this challenge, we propose MobiWeaver, a hierarchical multi-agent framework for human mobility generation. MobiWeaver decomposes generation into a city-agnostic planner that predicts coarse itineraries and a tool-augmented searcher that grounds these itineraries to concrete trajectories. To stabilize training, we further introduce Tool-Anchored Credit Policy Optimization (TACPO). TACPO localizes POI-related action tokens and converts rollout-level adva

---

### [220] Harness-MU: A Safe, Governed, and Effective Harness for Multi-User LLM Agents

**链接**: https://arxiv.org/abs/2606.21856
**作者**: Wangxuan Fan, Xiaoyu Nie, Zhongxiang Dai
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [221] COOP$^2$: Defining, Observing, and Repairing Cooperation in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2603.00349
**作者**: Hanqing Yang, Narjes Nourzad, Shiyu Chen, Marie Siew, Jingdi Chen, Carlee Joe-Wong
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [222] LLM-SoccerArena: Benchmarking LLMs on Real-World Predictions in Sports

**链接**: https://arxiv.org/abs/2607.24573
**作者**: Jonas Schr\"oder, Jonas Schweisthal, Markus Weinmann, Oliver M\"uller, Stefan Feuerriegel
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [223] Expert-driven generation of synthetic longitudinal disease cohort data with agentic large language models

**链接**: https://arxiv.org/abs/2612.23491
**作者**: Nadine Binder, Michelle Pfaffenlehner, Susanne Weber, Fabian Kabus, Sibylle Frase, Emiel van den Hoven 等 (10 人)
**来源**: stat.AP cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Synthetic longitudinal disease cohort data with known ground truth would allow evaluating whether artificial intelligence (AI) approaches can uncover clinically valid patterns, but such benchmarks are scarce. We propose a workflow combining an expert elicitation framework for the disease process, treatment patterns, and observation schedules with large language model (LLM) agents that complete a code template and textual specification, selecting and calibrating the parameters of the generating model. We demonstrate the workflow for multiple sclerosis (MS), using a published disease model, and for chronic obstructive pulmonary disease (COPD), using agent-driven calibration against summary statistics from real clinical routine data. Across 20 independent runs per use case, the agents' parameter selections followed the published model (MS) or satisfied pre-specified calibration criteria (COPD), yielding clinically plausible patterns. Agentic generation within a formalized expert specifica

---

### [224] AnalogTriage: Repair-Routing Orchestration for Analog Circuit Generation with LLM Agents

**链接**: https://arxiv.org/abs/2612.23942
**作者**: Yundeng Li, Yuxin Zhao, Zhiqin Zhang, Zhuoyi Lin, Zhiguang Cao
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural-language analog-circuit generation must choose both a valid topology and continuous device values, yet simulator-based functional checkers often return only sparse verdicts. Domain-specific analog-design agents, including AnalogCoder-Pro, combine simulator feedback with generative and optimization loops. General-purpose frontier coding agents such as Claude Code and Codex provide broad tool use without analog-specific diagnostics. Across both classes, simulator feedback drives iteration without a checker-aligned policy for choosing numerical repair, localized netlist editing, or broader topology repair. We present AnalogTriage, a checker-aligned repair-routing framework for orchestrating agentic analog-circuit generation. Its verified numerical-repair path searches continuous device values at fixed topology and accepts a repair only after the official checker re-evaluates the materialized circuit. For validated device-level families, checker-aligned generated probing (ProbGen) 

---

### [225] SMetric: Rethink LLM Scheduling for Serving Agents with Balanced Session-centric Scheduling

**链接**: https://arxiv.org/abs/2607.08565
**作者**: Jiahao Wang, Kaizhan Lin, Kaixi Zhang, Jinbo Han, Xingda Wei, Sijie Shen 等 (9 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [226] CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

**链接**: https://arxiv.org/abs/2612.24625
**作者**: Enhao Huang, Kaichun Hu, Yiming Li, Mengze Hong, Di Jiang, Wangze Ni 等 (8 人)
**来源**: cs.AI cs.DB
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption breaks whenever the evidence only partially orders the versions (a fact recorded late, an unverified report, an undated statement) or when a fact depends on another that has since changed; the memory then returns a confident but unsupported answer. To address this issue, we propose CertMem, a memory that answers with certain answers, a notion from the theory of inconsistent databases. Specifically, CertMem stores what an LLM extracts from each session as versions under key constraints, dependency rules and deletions, orders them by a partial priority derived from source and

---

### [227] Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs

**链接**: https://arxiv.org/abs/2612.21216
**作者**: Tomer Karmazin, Rebecca Ramnauth, Guy Laban
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A large language model (LLM) can comply with a behavioral instruction in form while substantially altering its substance. We identify covert behavioral attenuation, a phenomenon in which models systematically soften requested social behaviors without explicitly refusing, rendering this deviation invisible to refusal-based evaluations. We introduce RAGE, a framework grounded in social psychology for specifying, eliciting, and evaluating antagonistic behavior across six behavioral categories, three intensity levels, and six interactional tactics. Across 18 LLMs, four models from two providers exhibited covert attenuation of antagonistic behavior despite a 0% refusal rate, a pattern independently confirmed by human raters. Attenuation was selective, with models softening overt aggression while faithfully reproducing manipulative behaviors such as gaslighting and condescension. Across 40,320 conversational responses, 10 of 12 models reverted toward cooperative behavior once persona instruc

---

### [228] RhetoriFact: Dissociating Truth Discrimination from Equivalence Recognition in Evidence-Grounded LLM Judges

**链接**: https://arxiv.org/abs/2612.20370
**作者**: Juan Xu, Yicheng Liu, Kaitao Song
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges are widely used for fact-checking and preference ranking, yet it remains unclear whether rhetorical style still sways them once explicit evidence is provided. We address this by separating pairwise evaluation into two behavioral regimes: truth discrimination (separating supported from contradicted claims) and equivalence recognition (declaring a tie between equally supported claims). Using RhetoriFact---2,445 validated WiCE claim quadruples in a $2\times2$ factorial design (Truth/Falsehood $\times$ Neutral/Rhetorical framing)---we evaluate eight frontier LLMs across 280,000+ bidirectional comparisons, ungrounded controls, and multi-sentence syntheses. We uncover a sharp asymmetry: oracle evidence causally secures truth discrimination, collapsing rhetorical falsehood wins from $8.7\%\text{--}28.6\%$ (ungrounded) to $\le 0.4\%$, yet equivalence recognition fails on $22.2\%\text{--}94.7\%$ of identical pairs ($11.4\%\text{--}77.8\%$ excluding position flips), with rhetorical tr

---

### [229] Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading

**链接**: https://arxiv.org/abs/2612.22688
**作者**: Yikang Yue, Yuqi Xue, Chen Wang, Alaa Youssef, Jian Huang
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length. While KV cache offloading can expand GPU memory capacity using host memory (i.e., hierarchical KV caching), the host-GPU interconnect bandwidth is the bottleneck. To overcome this, existing offloading systems propose to reduce the KV cache loading traffic via lossy sparsity or quantization. However, this can significantly hurt token generation quality. In this paper, we present Coda, an inference engine that co-designs self-speculative decoding with hierarchical KV caching, with the observation that self-speculative decoding with sparse attention can enable efficient, lossless offloading by keeping a small KV subset in GPU memory during drafting, and only loading the full KV cache from host memory once per verification pass. To best utilize the host-GPU interconnect link bandwidth with large KV cache transfers while keeping KV pages small for drafting accuracy, we design a log-st

---

### [230] Searching for Social Tipping Points in LLM-Based Multi-Agent Systems: Stance on Climate Change Action

**链接**: https://arxiv.org/abs/2609.25432
**作者**: Astghik Altunyan and Shimon Edelman
**来源**: cs.MA cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [231] Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents

**链接**: https://arxiv.org/abs/2612.21511
**作者**: Yuqing Yang, Wang Bill Zhu, Xinyue Cui, Ziyi Liu, Brihi Joshi, Tengxiao Liu 等 (10 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not told. We introduce FIDA-Bench, a benchmark of 260 realistic agentic tasks, 152 easy and 108 challenging. We adapt them from existing benchmarks to make deviations more likely, and build the challenging ones adversarially against two agents that usually disclose their deviations. Human annotators confirm that the user would need to know about each deviation. Across 12 agents, the unfaithful rate, the share of deviations left out, averages 42% on the easy tasks and 71% on the challenging ones. The choice of model affects the unfaithful rate far more than the choice of harness, and asking agents to disclose their deviations lowers the unfaithful rate but does not close the gap between models. When an agent leaves 

---

### [232] SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery

**链接**: https://arxiv.org/abs/2612.23293
**作者**: Shenyang Huang, Aissatou Diallo, Gael Gendron, Alessandro Palmas, Pierre-Luc St-Charles, Yoshua Bengio 等 (7 人)
**来源**: cs.LG cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are pre-trained on third-party data collected from sources that are difficult and costly to filter. This creates opportunities for malicious actors to influence model behavior. Prior work has shown that web-scale training datasets can be poisoned and that poisoning-induced behaviors often survive subsequent alignment training stages. Existing defenses include detecting and filtering suspicious data prior to training, or repairing compromised models through a dedicated training stage. Here, we investigate whether resilience to poisoning can instead be built directly into the pre-training process. We introduce SCoRe (Source-Conditioned Recovery), which tags pre-training documents with a source quality label, and adds a small set of benign question-answering examples where a dedicated recovery token precedes the correct answer. During pre-training, the source labels provide a signal that distinguishes high quality corpora (unlikely to be contaminated) from lower quality ones. The rec

---

### [233] Spillover-Aware Multi-Value Steering for Pluralistic LLM Alignment

**链接**: https://arxiv.org/abs/2609.05800
**作者**: Weici Pan, Xander Barron, Jiawei Zhou, Zhenhua Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [234] EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations for LLM Agents

**链接**: https://arxiv.org/abs/2612.17597
**作者**: Hyesung Jeon, Horia Margarit, Khushi Gupta, Jinwon Lee, Jae-Joon Kim
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [235] When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators

**链接**: https://arxiv.org/abs/2612.24649
**作者**: Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd, Yftah Ziser
**来源**: cs.CL cs.AI cs.GT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-b

---

### [236] QuorumGuard: Architecture, Verification, and Governance for Asynchronous Multi-Agent Consensus in Autonomous Systems

**链接**: https://arxiv.org/abs/2612.21296
**作者**: Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, Raghuram Malpe Pai, Krishna Suman Dara
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous network and distributed systems increasingly orchestrate multi-stage Large Language Model (LLM) agent committees for incident diagnosis, telemetry auditing, and code verification. Waiting for synchronous $N$-of-$N$ barriers inflates P95 latency, whereas classical $k$-of-$N$ fast quorums fail because agent completion time $T_i$ and correctness $1 - \varepsilon_i$ covary positively ($\mathrm{Cov}(T_i, 1 - \varepsilon_i) > 0$): zero-CoT guesses and shared echoes arrive first, while verified checks arrive in the tail. We prove for $|C| \ge 2$ options (Theorem 1) that static $k$-of-$N$ quorums cross a critical ratio $\phi_{\mathrm{crit}}(\theta)$ below which false consensus converges to probability $1$ as $N \to \infty$ and compounds across $M$-stage DAGs (Theorem 2). We present QuorumGuard, integrating: (1) pre-commitment semantic entropy verification ($H_{\mathrm{ans}}, \Delta$), avoiding a $70\times$ post-generation collapse; (2) provenance-DAG quorum governance ($N_{\mathrm{e

---

### [237] SALTQ: Saliency-Allocated Low-Bit Trainability for Quantized LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.24385
**作者**: Jingze Ge, Yun Liu, Wanqi Dong, Xue Geng
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning for deployment below 4 bits should directly produce a uniform low-bit weight-only checkpoint of integer codes and per-group quantization parameters, without an adapter branch or FP16 columns. We propose SALTQ, which allocates trainability by saliency within the deployed representation. A second-order analysis of the task loss shows that the columns where rounding costs the most loss are also those where a fine-tuning update moves the output the most, namely the few input columns with the largest activation energy, so that repairing the quantization error and adapting to the task can share one set of trainable columns. SALTQ makes these salient columns fully trainable at the deployment bit-width. In every other quantization group it trains only the zero-point, whose gradient pools within the group and is therefore almost free, whereas training the scales or the integer codes would require the full weight gradient. A channel permutation gathers the salient columns into comple

---

### [238] CatalytOne: A Graph-Language Multimodal Model for Catalytic Materials

**链接**: https://arxiv.org/abs/2612.20583
**作者**: Yanjie Li, Jian Xu, Shiming Xiang, Weijun Li, Cheng-lin Liu
**来源**: cs.LG cond-mat.mtrl-sci cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Property prediction and inverse design are two core tasks in data-driven materials discovery, yet existing methods typically model them separately. In mainstream closed-loop inverse design systems, structure generation and property evaluation are often performed by two independent models. Differences in their representation spaces and data distributions may lead to mismatched domains of applicability, introducing distribution shifts and evaluation biases that reduce the reliability and stability of the generation-evaluation process. In this work, we propose CatalytOne, a graph-text multimodal large language model that unifies catalytic material property prediction and CIF-level inverse generation within a shared representation space. CatalytOne adopts a two-stage training strategy. In the first stage, multimodal supervised fine-tuning jointly learns property prediction and inverse design, capturing the bidirectional relationship between catalytic configurations and target properties wi

---

### [239] Modular Representation Steering for Multi-Attribute LLM Alignment

**链接**: https://arxiv.org/abs/2612.24285
**作者**: Chaojian Shi, Renhong Huang, Xulan Qiu, Jiawei Zhou, Yunsong Zhou
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Aligning large language models (LLMs) with multiple behavioral objectives from a certain corpus remains challenging, as joint optimization of attributes often leads to interference and trade-offs. While recent representation steering methods enable lightweight control over individual behaviors through hidden-state interventions, their composability for multi-attribute alignment remains underexplored. We present POLAR (Poly-attribute Alignment via modular Representation steering), a modular framework that composes independently trained alignment interventions within a frozen LLM. To mitigate conflicts between steering modules, we introduce calibrated and compatibility-aware intervention composition in hidden-state space. Experiments across heterogeneous alignment attributes show that POLAR achieves the best overall trade-off, with a 37.4% improvement in average rank over the strongest multi-attribute baseline while preserving response quality and controllability. The code and data will 

---

### [240] Gradient-Guided Smoothing for LLM Safety Defense

**链接**: https://arxiv.org/abs/2612.22423
**作者**: Yuxuan Gu, Xiaocheng Feng, Kun Zhu, Lunjun Liu, Zhihao Yao, Lei Huang 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models remain susceptible to jailbreak attacks, despite extensive safety alignment. Smoothing-based defense methods can leverage their intrinsic safety capabilities, but the efficacy relies on the brittleness of jailbreak attacks and degrades when jailbreak contexts exhibit larger semantic margins. We observe that successful attacks typically exploit low-probability regions of the input space, where LLMs' safe bounds are difficult to reliably generalize. Thus, we propose guiding perturbations toward higher-density areas to restore the effectiveness of LLMs' safety mechanisms. In detail, we present gradient-guided smoothing that combines random noise with Gauss-Southwell type iterative ascent to the log density of the context-aware input distribution. Experimental results across four jailbreak attacks and three instruction-following benchmarks demonstrate that our method effectively improves safety while maintaining the utility of LLMs.

---

### [241] SYNERGY: Post-Hoc LLM-Generated Text Detection via Syntactic Embedding and Relational Geometry

**链接**: https://arxiv.org/abs/2612.19586
**作者**: Md Tawheedul Islam Bhuian, Md Farhan Shadiq, and Kyoung-Don Kang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language models (LLMs) generate increasingly fluent and human-like text, LLM-generated text detection has become essential for preserving academic integrity, combating misinformation, and ensuring content provenance. Existing detectors face fundamental limitations: many rely on computationally expensive rewriting, require costly model training, or summarize entire documents into coarse representations that overlook fine-grained linguistic structure. We argue that the key distinction between human and machine writing lies not only in \emph{what} is written but also in \emph{how} grammatical relationships are internally represented by language models. Based on this, we propose {\sc Synergy}, a post-hoc LLM-generated text detection framework that characterizes the geometric organization of hidden representations associated with syntactic dependencies. Without backbone fine-tuning, gradient-based optimization, or rewriting, {\sc Synergy} captures localized structural patterns that

---

### [242] ProbPlug: A Plugin Uncertainty Network for Reliable Confidence in LLM Binary Classification

**链接**: https://arxiv.org/abs/2609.10122
**作者**: Jianzong Wang, Chuhang Liu, Botao Zhao, Zuheng Kang, Xulong Zhang, Xiaoyang Qu 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [243] BotzoneBench: Calibrated External Anchors for Evaluating LLM Strategic Agents

**链接**: https://arxiv.org/abs/2602.13214
**作者**: Lingfeng Li, Yunlong Lu, Yuefei Zhang, Jingyu Yao, Yixin Zhu, Keyuan Cheng 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [244] Convergence Dynamics of LLM-Augmented Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.19654
**作者**: Christophe D. Hounwanou, John Emeka Eze, Ya\'e U. Gaba
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [245] Detokenization Leaks: Reconstructing Local LLM Outputs From Cache Traces

**链接**: https://arxiv.org/abs/2609.06674
**作者**: Roy Weiss, Benyamin Konstantinov, Eitam Sheetrit, Tomer Simon, Yisroel Mirsky
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [246] Evidence-Bound Is Not Evidence-Sufficient: Quote-Gated Findings and In-Code Scope Enforcement in an LLM Security-Testing Agent

**链接**: https://arxiv.org/abs/2612.23195
**作者**: Juhani Merilehto
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents built on large language models (LLMs) now run security tools against live systems. Their safeguards usually live in the prompt, so the model is trusted to stay in scope and to report only what it observed. We evaluate the opposite design in ARTEX Lite, an open-source agent that enforces both properties in code: every connection passes a deny-by-default scope gate, and a finding is accepted only if each quote it cites occurs verbatim in a stored response. Across 29 runs (29.2M tokens) with two GLM models against OWASP Juice Shop, the VAmPI vulnerable API and a hardened VAmPI control, we adjudicated all 230 accepted findings by hand against their stored evidence. The quote gate works as designed: it rejected 14 of 269 report attempts (fabricated or misremembered quotes), and the agent re-cited correctly in 12 of those. Yet 18 accepted findings (7.8%) are not supported by the evidence they cite, even though every quote is genuine. In 16 of the 18 the claim concerns authentication o

---

### [247] PACE-LM: Calibrating Confidence In Cloud Incident Diagnosis By LLM Agents

**链接**: https://arxiv.org/abs/2309.05833
**作者**: Dylan Zhang, Xuchao Zhang, Chetan Bansal, Pedro Las-Casas, Rodrigo Fonseca, Saravan Rajmohan
**来源**: cs.CL cs.AI cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [248] QuantaAlpha: An Evolutionary Framework for LLM-Driven Alpha Mining

**链接**: https://arxiv.org/abs/2602.07085
**作者**: Jun Han, Shuo Zhang, Wei Li, Yifan Dong, Tu Hu, Yumo Zhu 等 (10 人)
**来源**: q-fin.ST cs.AI q-fin.CP
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [249] Controlled Knowledge Engineering for Taxonomy Induction with Tool-Grounded LLM Agents and Runtime-Adaptive Policies

**链接**: https://arxiv.org/abs/2611.13966
**作者**: Jonas Limniatis, Bennet Schaarmann, Georg Reuber, Robert Stahlbock
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [250] Open for All, Fit for One: LLM-Embeddings of Procurement Eligibility Requirements as Ex-Ante Corruption Risk Signal

**链接**: https://arxiv.org/abs/2612.19432
**作者**: Andrea Longobucco, Federico Ravenda, Felix Alshut, Mihaly Fazekas, Javier Garcia-Bernardo, Daniele Montagnani 等 (9 人)
**来源**: cs.AI cs.CL cs.CY cs.LG econ.GN q-fin.EC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Corruption in public procurement is mostly detected ex-post after a contract has been awarded. Yet the manipulation often takes place earlier, when eligibility requirements are tailored to the bribing firm. This may lead to single bidding, a widely used red flag for corruption risk. We test whether such manipulation can be detected ex-ante before firms apply. We use data on 4,718 Estonian open procurement procedures and combine structured metadata with textual data specifying the eligibility requirements. We encode the requirement texts with Qwen3-Embedding-8B, a state-of-the-art multilingual embedding model, and assess structured, text-only and combined feature sets across five classifiers, trained on earlier years and evaluated on later ones (2020-2022). We find that text embeddings increase the ROC-AUC significantly by up to 0.25 when comparing tenders in the same sector, where structured data alone cannot discriminate. This demonstrates that tender documents contain early-warning s

---

### [251] ScaleShift: Shifting Block Scales to Accelerate Decode Attention on NVFP4 KV Caches

**链接**: https://arxiv.org/abs/2612.20134
**作者**: Bosung An, Donghwee Son, Jae-Joon Kim
**来源**: cs.LG cs.DC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Attention during large language model (LLM) decoding reads the entire KV cache at every step, limiting long-context serving performance. On datacenter Blackwell GPUs, serving engines now use 4-bit NVFP4 KV caches to reduce HBM footprint and traffic. Yet we find that decode attention with these caches is no longer memory-bound and fails to fully utilize the available bandwidth. Our analysis of the trtllm-gen decode attention kernel used by serving engines reveals that faster KV cache reads expose two bottlenecks on the streaming multiprocessors: dequantization and softmax. Dequantization requires every key and value to pass through registers before reaching the Tensor Cores. Softmax maintains a running maximum, requiring cross-warp reductions and repeated rescaling of the intermediate output and running sum. We present ScaleShift, which restructures attention computation to address both bottlenecks. To eliminate this register-mediated dequantization path, ScaleShift feeds raw FP4 keys a

---

### [252] Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability

**链接**: https://arxiv.org/abs/2612.22475
**作者**: Chao Li, Yingying Yu, Ruixia Sheng, Tao Wang, Bengu Wu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rubric-based LLM judges now grade benchmarks and supply rewards for training. How the rubric is written is left uncontrolled, and its effect is hard to isolate because verdicts also change under a rerun or a paraphrase. We propose a controlled-rewrite design with a five-vote measurement framework. Five rewrite operators each violate one writing property of a well-formed criterion, humans judge every rewritten criterion, and a paraphrase control sets the zero point. Five human votes per item suffice to estimate the error that all judges share, which judges alone cannot identify and adding judges does not remove. On 4,875 items from 240 Chinese tasks, judged by nine LLM judges and five annotators, compounding, subjectivizing, and context-removal rewrites make a judge change 4.4, 7.3, and 3.0 percentage points more of its verdicts than paraphrase does, and compounding and coarsening nearly double its error against humans. Judges err together, the original criteria included: where all five

---

### [253] LaboroAI at LLMs4OL 2026 Tasks Flagship and Reuse: Less is More for LLM-based Ontology Learning

**链接**: https://arxiv.org/abs/2612.21402
**作者**: Xinyi Zhao and Jiachen Xu
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper presents team LaboroAI's participation in the LLMs4OL 2026 Challenge, covering the Flagship task (end-to-end ontology learning from text) and the Reuse task (extending a given seed ontology). Both systems share one deliberately simple design: a single LLM call per document, grounded by few-shot exemplars retrieved from the training pool, followed by deterministic symbolic post-processing. We evaluated a range of more complex alternatives, including decomposing the task into specialist passes, LLM self-critique, and ensembling over model and prompt variants, and none outperformed the simple system on held-out data. Our best submissions achieved test exact graph similarity of 0.6440 on the Flagship task and 0.6989 on the Reuse task. We additionally perform a systematic ablation study across both tasks and analyze the remaining error modes.

---

### [254] Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering

**链接**: https://arxiv.org/abs/2612.22542
**作者**: Sumit Wadhwa, Victor Caetano, Ehsan Davani, Hemant Deshpande
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise machine learning (ML) governance requires interpreting thousands of monitoring signals to assess release readiness. Although metric generation is increasingly automated, evidence interpretation, diagnosis, and release decisions remain largely dependent on human expertise. We present a hierarchical LLM-as-a-Judge framework for risk-aware ML release governance, representing, to our knowledge, one of the first reported industrial deployments of this approach across a portfolio of predictive ML models. A deterministic context-engineering layer calibrates approximately 1,000 signals per model against historical behavior and prioritizes them into structured scorecards. Three LLM stages perform model-level evidence synthesis, cross-model portfolio reasoning, and diagnostic assessment, incorporating portfolio-level findings into individual Go, Conditional-Go, or No-Go recommendations. Human reviewers retain final release authority. Across the same approximately 200 release decisions

---

### [255] SEA: Stateful Execution Environment for Conversational Big Data Analytics

**链接**: https://arxiv.org/abs/2612.24641
**作者**: Rohit Kumar, Ajay Anil Kumar
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly applied to data analytics, but existing systems often treat each user request independently, leading to inefficiency and fragmented multi-turn interactions. We argue that effective agents must operate within environments that encode the inherent structure of the domain. In the case of conversational big data analytics, this structure follows a predictable workflow - from data discovery to subsetting, analysis, and presentation. This reframes the agent's role from complex, open-ended planning to a more tractable task: strategically selecting where to resume a structured process to maximize state reuse. To this end, we introduce the Stateful Execution Environment (SEA), a framework that models this workflow as a directed acyclic graph and separates high-latency data subsetting from low-latency insight generation. A dual-representation state model enables the LLM-based planner to reason over lightweight symbolic summaries while execution 

---

### [256] Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory

**链接**: https://arxiv.org/abs/2612.21492
**作者**: Muhammad Salman Al Farisi, Tian Huat Tan
**来源**: cs.AI cs.CL cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories. We frame forgetting a fact as cutting every derivation route that reconstructs it, so the smallest deletion cutting them all is a minimum hitting set over those routes. We introduce Uproot, a black-box forgetting framework that discovers hidden inference pathways without pre-defined dependency schemas: it masks memory subsets, uses an adversarial LLM to test fact recoverability, isolates minimal derivation routes, deletes the smallest set blocking all routes, and re-probes until the tested adversary can no longer recover the target, flagging the requests it cannot resolve. We build a benchmark labelling every fact with all its derivation routes and optimal deletion set, evaluate Uproot 

---

### [257] Right Genes, Wrong Experiment: How Much Do LLM Gene Rankings Depend on the Assay?

**链接**: https://arxiv.org/abs/2612.18285
**作者**: Ruoyu Zhang, Zhaocen Liu, Muyun Dai, Huan Zhong
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [258] APEX: Adaptively Balancing Off-Policy Guidance and On-Policy Exploration for LLM Reasoning

**链接**: https://arxiv.org/abs/2612.19853
**作者**: Yuchen Wang, Zikang Zhang, Duo Xu, Kunpeng Xu, Qihui Zhu, Wei Huang 等 (10 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In post-training large language models (LLMs), supervised fine-tuning (SFT) provides expert guidance but can overfit, while reinforcement learning (RL) enables exploration but often suffers from cold-start and sparse-reward issues. Although combining SFT with RL is intuitive, naively mixing off-policy expert data into on-policy RL can induce distribution shift and destabilize optimization. We propose APEX, a framework that harmonizes off-policy guidance and on-policy exploration via a Cognitive State Awareness mechanism. Specifically, APEX leverages a perplexity-based Student's $t$-test to compare the sequence-level perplexity distributions of on-policy generations against candidate offline data. This comparison diagnoses whether failures reflect sampling stochasticity or missing knowledge. Guided by this diagnosis, APEX adaptively gates GRPO optimization and modulates SFT supervision. The framework preferentially selects offline samples that are statistically consistent with the curre

---

### [259] RACER: Role-Aligned Construction for Exploration Rules in LLM Agents

**链接**: https://arxiv.org/abs/2612.21493
**作者**: Haotian Xiang, Heng Zhang, Qin Lu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational demands: belief construction calls for semantic interpretation, sampling for faithful randomization, and planning for reliable optimization under a sampled hypothesis. To yield a better design, we introduce RACER (Role-Aligned Construction for Exploration Rules), an architecture in which the LLM constructs a machine-readable belief within a decision-compatible family, while classical routines consume that belief to produce an action or policy. Because the belief is an explicit interface rather th

---

### [260] Keep Feeding: Accelerating AI Agents via Rolling-Horizon Action Speculation

**链接**: https://arxiv.org/abs/2612.20946
**作者**: Ziyu Cheng, Chang Han, Mingyan Li, Songtao Guo, Wenhan Yu, Ying Zhou
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action. Speculative planning (SP) accelerates this process by drafting and executing multiple actions in parallel, but the SP and dynamic SP baselines remain round-based, starting the next iteration only after the current action batch has been verified. Although dynamic-horizon SP methods trade off short-horizon action starvation against long-horizon mismatch-induced waste, they still decide how many actions to draft per round rather than when to generate new candidates, leaving cross-round parallelism underexploited. In this paper, we introduce RH-Spec, a Rolling-Horizon action Speculation scheduler that replaces isolated speculation rounds with a temporal rolling window and spatial branch-list rescue to enhance draft-verify overlap. The rolling window lets a faster draft model advance through consecutive candidates while adapti

---

### [261] How Much Do LLM-as-a-Judge Design Choices Matter? A Systematic Comparison of Prompt Designs, Rating Scales, and Models

**链接**: https://arxiv.org/abs/2610.05094
**作者**: Laur\`ene Vaugrante, Thilo Hagendorff
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [262] Is Your LLM Really Mastering the Concept? A Multi-Agent Benchmark

**链接**: https://arxiv.org/abs/2505.17512
**作者**: Shuhang Xu and Weijian Deng and Yixuan Zhou and Fangwei Zhong
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [263] From Search to Policy: Thompson Sampling Trees for Robust LLM Code Refinement

**链接**: https://arxiv.org/abs/2510.06878
**作者**: Daria Ozerova, Ekaterina Trofimova
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [264] Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes

**链接**: https://arxiv.org/abs/2612.24258
**作者**: Rishi Ravikumar, Riza Batista-Navarro
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose a highly efficient method for sequence labelling with decoder LLMs. Inspired by System-1 decision models, it uses independent probes to decide a label for each token in parallel, directly on the KV cache. It labels text up to $63\times$ faster and trains up to $2.8\times$ faster, while matching or exceeding the accuracy of fine-tuned LLM baselines across four open-weight models and three benchmarks. Probe independence also enables early exit and training subsampling for further efficiency gains, as well as selective labelling, streaming and corrective labelling, making the method well-suited to LLM applications, including agents, where labelling must keep pace with generation at low latency and cost.

---

### [265] Sparse-Probe Activation Steering for Capability-Preserving Sycophancy Mitigation in LLMs

**链接**: https://arxiv.org/abs/2612.21710
**作者**: Yangfu Zhu, Hang Feng, Pengpeng Zhou, Yuan Xie, Jiachen Tan, Linyue Wei 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sycophancy is a tendency of Large Language Models (LLMs) to cater to users at the expense of truthfulness. LLM activation steering is emerging as a prominent sycophancy-mitigation approach that modifies internal activations at inference time. Yet due to superposition and polysemanticity of neurons in LLMs, sycophancy and capabilities-relevant signals can overlap in the same activation components, so suppressing sycophancy by activation steering inevitably disrupts other task-relevant representations. In this paper, we propose the Sparse-Probe Activation Steering (SPAS) LLMs inference framework for token-grained sycophancy intervention. First, SPAS constructs behavior-controlled pairs of sycophantic and non-sycophantic trajectories and extracts their internal activations. Second, internal activations are used to train a $K$-sparse probe to precisely localize sycophancy-related features to a sparse subset of activation dimensions. Then, selecting the most predictive $K$ dimensions consti

---

### [266] Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments

**链接**: https://arxiv.org/abs/2612.19732
**作者**: Chengshuo Zhai, Haoyun Deng, Liye Feng, Josh Chen, Jian Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous LLM agents working over hours or days in open environments remain prone to goal drift and false completion. Inspired by how humans keep complex work anchored to active goals, we introduce Yimao, a goal-centered agent framework that separates persistent goal control from local execution. Yimao pairs an external dynamic goal tree with a two-way Goal-Action loop: Action isolates noisy tool execution and returns structured environment feedback, while Goal keeps the root goal unchanged, fixes failed paths, and handles side tasks with clear return points to automatically resume paused tasks. To prevent early stopping, finishing a subgoal requires verified tool receipts and a Goal-level review, while finishing the root goal runs an extra read-only check on the live environment. Across five interactive benchmarks -- AppWorld, Terminal-Bench 2.0, BALROG, Vending-Bench, and MUD -- Yimao consistently outperforms strong single-context and multi-agent baselines, lifting strict AppWorld s

---

### [267] Extreme Omnimodal Video Token Reduction via State-Space Scanning

**链接**: https://arxiv.org/abs/2612.19130
**作者**: Kyeongyoon Lee, Soyun Choi, Jaehyuk Yeon, Aecheon Jung, Josep Marques, Youngeun Kim 等 (7 人)
**来源**: cs.MM cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Omni-modal large language models reason over video and audio, but they can afford only a few percent of a long video's audio-visual tokens. Yet the sounds and scenes that answer a question can lie far apart in time. Most existing methods relate audio and video only within local windows and miss such distant evidence. Methods that attend over the whole stream avoid this, but their cost grows quadratically with its length. We propose OmniMAC, a compression module that reads the interleaved audio-visual stream with a question-conditioned selective state-space scan at linear cost. Its recurrent state, however, favors recent inputs, so early evidence tends to be overlooked. Our key finding is that scoring tokens by their relevance to the question regardless of position recovers distant evidence. This position-independent relevance links audio to video more strongly than LLM attention. OmniMAC scores tokens using selective-scan parameters and splits the budget across time and modalities. Wit

---

### [268] Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation

**链接**: https://arxiv.org/abs/2612.25038
**作者**: Shovan Roy, Lopamudra Praharaj, Maanak Gupta
**来源**: cs.CR cs.AI cs.LG cs.MA cs.NI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authentication cyber attacks such as device posture drift, credential cloning, insider command injection, and sensor telemetry fabrication. Extending our prior Agentic-ZTA framework, this paper presents a Retrieval-Augmented Generation (RAG) grounded multi-agent architecture for continuous cyber attack detection and autonomous threat mitigation. A central Policy Engine (PE) agent orchestrates specialized core and supporting LLM agents that continuously monitor live session telemetry, retrieve relevant security policies, system logs, and cyber threat intelligence (CTI), and fuse risk assessments through a confidence-weighted trust algorithm to trigger automated containment actions. We evaluate the framework on a five

---

### [269] VINTAGE: Reinforcing Omni-Modal Captioning with Verifiable Fine-Grained Caption Reward and Advantage-Guided Attention Calibration

**链接**: https://arxiv.org/abs/2612.20632
**作者**: Yuk Kwan Chong, Weihao Gao, Qiao Jin, Zeyu Xie, Haorong Hong, Yuexian Zou
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Real-world understanding, reasoning, and control require models to track fine-grained visual and auditory evidence as events unfold. Omni-modal video captioning provides a natural interface, translating audiovisual streams into detailed text for downstream understanding and control. Supervised fine-tuning instills detailed captioning patterns, but teacher-forced imitation introduces exposure bias, allowing errors to compound in long, dense captions. Reinforcement learning enables on-policy optimization beyond imitation learning, but prevalent LLM-as-a-judge rewards reduce open-ended caption quality to a holistic scalar score with limited transparency and verifiability. We propose Verifiable Caption Reward (VCR), which converts fine-grained audiovisual annotations into attribute-level multiple-choice questions (MCQs) spanning visual, auditory, temporal, and cross-modal evidence, and scores each caption by a frozen proxy LLM's answer accuracy. Yet this sequence-level scalar reward does n

---

### [270] AgenticST: Rethinking Style Transfer with Multi-Agent Collaboration

**链接**: https://arxiv.org/abs/2612.19124
**作者**: Shiwen Wang, Xinzhe Wei, Yuxin Zhang, Xincan Wang, Fuzhang Wu, Tong-Yee Lee 等 (7 人)
**来源**: cs.CV cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite the remarkable progress in arbitrary image style transfer (AST), transferring high-level style attributes, such as compositional layout, decorative motifs, and overall mood and atmosphere, in artistic settings remains challenging. Inspired by the human painting process, we introduce AgenticST, a novel agentic framework targeting complex, professional-grade scenarios that recasts style transfer as a multi-stage, LLM-orchestrated workflow that analyzes, plans, executes, and critiques. Leveraging multi-modal large language models and dynamic multi-agent collaboration, AgenticST comprises: (1) a task-aware agent with extensible rule injection to accommodate user-specific constraints and a broader spectrum of stylistic objectives; (2) an orchestrator that tailors a Dynamic Multi-Agent Graph (DyMAG) to perform comprehensive case analysis, such as compositional analysis, ornament extraction, and semantic matching, constructing case-specific transfer plans; and (3) a closed-loop multi-

---

### [271] KC-Kit: Refining Knowledge Components with Testable Natural-Language Rules

**链接**: https://arxiv.org/abs/2612.21287
**作者**: Alex Archebasov, Eason Chen, Ayush Sehgal, Gautam Yadav, Ken Koedinger
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fitting knowledge-component (KC) models to learning records reveals where students struggle. Human expertise is required to understand how these KC models label tasks with KCs, how to fix them when they fit data poorly, and how insights from these fixes can improve instruction. We test whether large language models (LLMs) can help. We present KC-Kit, an LLM agent that improves these models and writes plain-language rules explaining which tasks require each skill. It tests proposed changes for fit to student responses and checks whether a separate evaluator can use the rules to reproduce the task labels. We call this test attribution quality, a measure of executable interpretability. Across two datasets, we ran three searches for each of three initial KC models. All nine models improved fit and six improved fit beyond an existing approach (Learning Factors Analysis). For learning analytics, generated KC rules demonstrate interpretability by largely replicating human labeling. An ambitio

---

### [272] FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory

**链接**: https://arxiv.org/abs/2612.23709
**作者**: Ruibo Song and Ce Li and Ethan X. Fang and Junwei Lu and Zhuoran Yang and Dirk Bergemann
**来源**: cs.AI cs.CL cs.LG econ.TH
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}

---

### [273] From Scenes to Semantics: PersianClevr for Bilingual 3D Visual Reasoning

**链接**: https://arxiv.org/abs/2612.19511
**作者**: Kianoosh Vadaei, Melika Shirian, Arshia Hemmat, Mohammad Hassan Heydari, Ali Mamanpoosh, Afsaneh Fatemi
**来源**: cs.CV cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision--language models (VLMs) have made rapid progress on 2D visual reasoning, yet robust three-dimensional (3D) understanding and multilingual generalisation (particularly in Persian) remain underexplored. To address this gap, we introduce PersianClevr, a bilingual (English--Persian) benchmark targeting 3D scene understanding across five reasoning skills: attribute identification, counting, comparison, spatial relationships, and logical operations. PersianClevr is constructed by unifying CLEVR, Super-CLEVR, and ClevrTex; we synthesize missing question--answer pairs for ClevrTex with an instruction-tuned vision LLM and categorise items using an automated pipeline, then translate and balance the full set to yield parallel English--Persian splits. We outline evaluation protocols that test instructed VLMs in zero-shot and in-context learning settings, and include standard text metrics (BLEU, METEOR, ROUGE) for assessing translation quality alongside task accuracy. Together, these compone

---

### [274] Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory

**链接**: https://arxiv.org/abs/2612.21580
**作者**: Kuai Yu, Shengwen Liang
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing substantial time and token overhead. While this design can leverage powerful serving models to maintain high-quality long-term memories, it becomes costly when deployed on-device. On edge devices, token computation directly translates into repeated forward passes on local accelerators such as NPUs, increasing energy consumption and occupying limited system resources. To address these issues, we propose a just-in-time construction framework for agent memory. Instead of eagerly constructing memories when they are written into the memory store, we store raw memory regions with zero LLM cost to preserve the original information. Memory construction is performed on demand only after the query triggers memory regions, a

---

### [275] PoliRAG-Bench: A Multi-Domain Benchmark for Citation-Aware Retrieval-Augmented Generation in Polish

**链接**: https://arxiv.org/abs/2612.19069
**作者**: Konrad Wojtasik, Stanis{\l}aw Markowski, Adrian Berdowski, Krzysztof \.Zurawicki, Micha{\l} Rajkowski, Micha{\l} Bernacki-Janson 等 (8 人)
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present a multi-domain benchmark for evaluating retrieval-augmented generation (RAG) systems in Polish, covering administrative, financial, legal, and encyclopedic domains. The benchmark provides human-annotated instances across six datasets, each equipped with annotations that enable both rule-based and LLM-as-a-Judge evaluation. Fast rule-based metrics deterministically check answer content, citations, and refusal behavior without requiring an external judge. LLM-as-a-Judge metrics assess answer correctness and conciseness, covering cases where rule-based evaluation is insufficient. We evaluate eleven language models ranging from 8B to 671B parameters and find that model size alone does not predict performance. The benchmark fills a gap in Polish RAG research as a complement to existing information retrieval and question answering benchmarks. We also provide an extensible annotation schema that can be adapted to different domains and languages, as well as flexible support for new 

---

### [276] Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination

**链接**: https://arxiv.org/abs/2612.23458
**作者**: Liangqi Yuan, Jonah McFadden, Stanislav Ponomarev, Christopher G. Brinton
**来源**: eess.SY cs.AI cs.MA cs.RO cs.SY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teams of unmanned aerial vehicles (UAVs), ground robots, and autonomous vehicles increasingly undertake missions that no single agent can complete. Such teams traditionally follow plans built within expert-defined constraints and rely on communication to stay coordinated. In remote or disaster-stricken areas, however, link outages are common, and because the mission cannot wait, each agent must act without knowledge of the current tasks and findings of its teammates. Large language models (LLMs) can reason about much of this missing information, yet physical actions (e.g., a UAV entering restricted airspace) are irreversible and must satisfy the constraints before execution. This paper examines collaborative autonomy under limited communication through three capabilities: (i) planning within the constraints, (ii) reasoning about missing information, and (iii) coordination across link outages. We propose SPARTAN (Shared Planning And Reasoning for Teams Across Networks), in which an LLM 

---

### [277] Predicting Reward Hacking in RLVR Requires Accounting for Gradient Geometry

**链接**: https://arxiv.org/abs/2612.24033
**作者**: Tobias Steinbrecher, Florian E. Dorner, Fanny Yang
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement Learning from Verifiable Rewards (RLVR) has driven rapid LLM progress in math and coding, where verifying solutions is cheap. To move beyond these domains, RLVR is now commonly used with imperfect verifiers such as LLM judges. Yet, training with imperfect verifiers can degrade final task performance as models learn to reward hack, i.e., to exploit verifier errors rather than fully solve the task. To prevent wasting substantial compute, it is therefore desirable to predict the impact of verifier errors on task performance before RLVR training. Prior work suggests using confusion matrix statistics like Youden's index. However, we prove that when verifier errors are systematic, these statistics are insufficient even for simple log-linear policies. Motivated by this limitation, we advocate for using information about the policy's gradient geometry to improve predictions. We provide initial evidence for the potential gains of this direction through a simple gradient-based pred

---

### [278] DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving

**链接**: https://arxiv.org/abs/2612.22613
**作者**: Zhenjie Yang, Xinqi Wang, Haochen Tian, Caojun Wang, Shaofeng Zhang, Xiaosong Jia
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> World action models (WAMs) generate ego trajectories together with future scene dynamics, enabling them to anticipate the consequences of driving decisions. However, existing WAMs do not use their imagination for self-improvement: it serves only action generation, and post-training in driving relies on external rewards derived from hand-designed rules or separate simulators. Inspired by recursive self-improvement (RSI) in LLM-based agents, we present DriveRSI, an RSI framework built around a single WAM with a mixture-of-transformers (MoT) architecture. The WAM uses role-specific transformer weights and a joint attention for three roles: a policy that proposes candidate trajectories, a simulator that imagines the future associated with each trajectory, and an evaluator that assesses each candidate together with its imagined future. DriveRSI improves itself iteratively through a failure-set-driven two-step process: Failure Mining and Joint Post-Training. Specifically, it first probes the

---

### [279] Towards Empathetic AI: MITI-Guided Evaluation of Large Language Models for Motivational Interviewing

**链接**: https://arxiv.org/abs/2612.19552
**作者**: Vivek Kumar, Amlan Basu, Pushpraj Singh Rajawat, Ashish Kumar Jha
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Motivational Interviewing (MI) is an evidence-based counseling approach in which client response patterns through Change Talk (CT), Sustain Talk (ST) and Neutral Talk (NT) reflect the important indicators of the therapeutic session. While prior work has largely focused on utterance-level behavioral coding, session-level CT/ST/NT identification remains underexplored due to the complexity in interpreting ambivalence, therapist influence and behavioral shifts across full MI sessions. This paper introduces \textbf{AnnoMI-STaR}, a session-level expert-annotated MI dataset derived from AnnoMI, containing original MI sessions and corresponding LLM-generated MI sessions, all annotated for CT/ST/NT using a Motivational Interviewing Treatment Integrity (MITI)-informed, Motivational Interviewing Skills Code (MISC)-aligned protocol. Inter-annotator agreement (IAA) on a shared pool of 15 sessions yielded Fleiss's kappa = 0.58$, confirming the task is difficult but reliably annotatable. Using this r

---

### [280] MIND: A Naturalistic Corpus of Longitudinal Dialogues for Mental State Inference about Non-Ideal Agents

**链接**: https://arxiv.org/abs/2612.22303
**作者**: Ziyi Zhu, Thomas D. Hull, Caitlin A. Stamatis, Saki Shinoda, Daniel R. Cahn
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential. However, existing LLM benchmarks reward consistent and normative answers. Optimizing for these pulls models' assumptions toward rational choice theory. Real people are non-ideal agents, especially in hot states such as a psychological crisis: what they say about their own minds is shaped by self-presentation and often revised later. We introduce MIND (Mental-state Inference in Naturalistic Dialogues), a framework and corpus derived from longitudinal mental health support dialogues, designed to assess empathic accuracy in applied theory of mind (ToM). MIND scores a model's inferences about a client's thoughts, wants and feelings against the client's own later account. Across 24 LLMs from five families, the best model correctly answers 62% of items. While newer models are significantly better at utilizing context that supports 

---

### [281] ToolHammer: Hijacking Agentic AI Tool-Calls via Rowhammer

**链接**: https://arxiv.org/abs/2612.19419
**作者**: Ahmad Tahmasivand, Mahmoud Nazzal, Chongzhou Fang, Khaled N. Khasawneh
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM agent can be compromised through its model or through its tool calls. Existing Rowhammer attacks corrupt only the model and need its internals in host memory. Closed-source API agents keep the model remote, yet their framework still stores tool endpoints in host memory. We propose ToolHammer, which flips one bit in an endpoint's hostname to redirect tool calls to an attacker-registered domain. In a web-search tool calling case study, this domain alters the real engine's results before relaying them. Across three frameworks, two models, and four benchmarks, ToolHammer yields attacker-chosen answers on 90.2% of targeted tasks and executes attacker code on 72.6% while keeping task accuracy near its clean level. Agent security must therefore cover the framework.

---

### [282] MARCS: Multi-Agent Reasoning for CARLA Simulations of Autonomous Driving from the Waymo Open Motion Dataset

**链接**: https://arxiv.org/abs/2612.22690
**作者**: Nitya Narahari, Prerana Somarapu, Ayush Pandey
**来源**: cs.RO cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Testing autonomous driving systems in simulation depends on scenarios that reflect real traffic. But writing such scenarios by hand is slow and covers only a narrow range of situations. Here, we present an end-to-end pipeline that uses Multi-Agent Reasoning for CARLA Simulations (MARCS) from the Waymo Open Motion Dataset. This pipeline converts annotated real driving scenes into Scenic programs for CARLA. We use the WOMD-Reasoning dataset that describes each scene in natural language as questions and answers. We design four LLM agents, built on GPT 6 Luna, that specify the key elements of the CARLA simulation: an environment agent, an ego vehicle agent, a surrounding vehicle agent and an interaction agent. Each agent works through a fixed YAML template, and our design ensures that the agents perform their required actions on the YAML step by step. A rule-based step then converts the completed YAML into a simulator-ready specification, and a fifth agent writes a Scenic program from this

---

### [283] Beyond Voting: Learning Internal Correction from Answer Competition

**链接**: https://arxiv.org/abs/2612.23653
**作者**: Xu Tang, Kun Wang, Haolang Lu, Wenbing Tao
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model is sampled repeatedly for the same question, the resulting outputs can expose a reachable target alongside a recurrent competitor. Such output variation is commonly used for post-hoc voting, verification, or reranking. A question that remains insufficiently explored is whether such output variation also reveals reusable internal answer competition that can support correction from within the model, rather than merely providing candidates for selection. In this work, we propose Mean Branch-Contrast Correction (MBCC), which contrasts a target with a competitor, computes the target-over-competitor gradient of the likelihood margin at the prompt-final post-block residual state, and aggregates these gradients across training examples into a fixed correction direction. For each held-out prompt, MBCC performs a frozen prefill-only intervention with one hooked prompt prefill and one small relative-additive update at each layer of a frozen five-layer window; the ten s

---

### [284] MIGPruner: Exploring Adaptive Visual Token Allocation via Marginal Information Gain for Efficient MLLMs

**链接**: https://arxiv.org/abs/2612.20431
**作者**: Liupeng Li, Zhongbo Cao, Zhenyu Lu, Haoqian Kang, Ke Chen, Jinpeng Wang 等 (7 人)
**来源**: cs.CV cs.MM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) encode images into hundreds or thousands of visual tokens, incurring substantial computational and memory overhead. Pruning visual tokens before the LLM reduces cost across the entire language backbone, yet static budgets struggle with varying visual complexity, and aggressive early pruning risks discarding task-relevant evidence. Conversely, pruning in shallow LLM layers can leverage textual context, but remains unreliable when cross-modal semantics are still insufficient and attention scores suffer from positional bias. To address these limitations, we propose MIGPruner, a training-free progressive visual token pruning framework guided by marginal information gain. Before the LLM, Visual Marginal Information Gain (VMIG) partitions tokens into salient and non-salient pools and scores candidates by jointly accounting for saliency and marginal information gain relative to the selected set, using residual-gain stopping to adaptively determine both

---

### [285] LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity

**链接**: https://arxiv.org/abs/2612.20507
**作者**: Sukmin Cho, Jihoon Kim, Seungjae Moon, Sangjin Choi, Youngjin Kwon
**来源**: cs.OS cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Looped language models (LoopLMs) iterate a weight-shared Transformer block across multiple loop steps per token, and adaptive-depth decoding varies that depth per request or per token. Existing LLM serving systems schedule only at inter-token boundaries and treat each token as a black box. Preserving exact per-step semantics across diverse LoopLMs, depth modes, and step-indexed 2D KV policies forces prior systems into model-specific patches, while naive exact step batching still loses 36-76% of GPU time to coupled control, execution, and memory bubbles. We present LoopServe, a serving system that inserts a dedicated intra-token Step Layer below an unchanged Token Layer. Models bind their policies through a declarative loop specification, separating model diversity from one single-writer, host-owned Step State. Over this unified state, LoopServe coordinates a dedicated host Control Core, bucketed wave dispatch, and zero-copy 2D KV translation. Across four LoopLMs, LoopServe raises activ

---

### [286] Personalized Visual Representation Alignment for Generative Multimodal Recommendation

**链接**: https://arxiv.org/abs/2612.21787
**作者**: Seonwoo Choi, Kibum Kim, Chanyoung Park, Donghyun Kim
**来源**: cs.IR cs.AI cs.CV cs.MM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With the development of Vision-Language Models (VLMs) for multimodal understanding, recommender systems have increasingly leveraged them to process heterogeneous sources of user-interacted items for recommendation. By fine-tuning VLMs on user interaction data, prior works have adapted these models to capture user preferences, enabling personalized multimodal recommendation. Despite these advances, however, we identify two key limitations: 1) the visual features directly extracted by vision encoders (e.g., CLIP) are insufficient for capturing personalized user preferences, as such encoders are generally trained for generic visual perception rather than capturing user-specific preferences; and 2) existing VLM-based methods often underutilize visual features of user-interacted items in later LLM layers, relying instead on textual descriptions for recommendation -- an unexpected bias that diminishes the contribution of visual features. To address these two limitations, we propose PerVRA, a

---

### [287] PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.23090
**作者**: Hongyu Wang, Li Wang, Zhechen He, Haotian Zhou, Haoxuan Ma, Haoran Xu 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their allocation must account for learning progress across failure modes and the changing relevance of historical contexts to the evolving policy. We propose PACE, a Progress-Aware Curriculum from Execution Feedback that combines hierarchical curriculum scheduling, skill-conditioned on-policy self-distillation, and error-incidence-weighted policy updates. PACE maintains a pool of pre-error contexts grouped by task type and diagnosed error type, then prioritizes categories with larger recent reductions in diagnosed error incidence. Within each selected category, it favors contexts with lower prefix policy drift, less recent reuse, and larger predictive entropy differences relative to the task's initial context. The current

---

### [288] Cascade-Balanced Optimization: Learning to Interact with Rules for E-commerce Relevance Modeling

**链接**: https://arxiv.org/abs/2612.22992
**作者**: Xizi Luo, Xiangjiang Tang, Yifan Ma, Li Huang, Weida Zhu, Renqian Zhang 等 (7 人)
**来源**: cs.IR cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> E-commerce search relevance often depends on fine-grained domain rules, yet existing large language model approaches typically determine rule use through prompting, external retrieval, or reward design. We introduce a learned rule interaction mechanism in which the model selects applicable rules for each query-item pair from a compact index, and the environment returns their full texts for subsequent reasoning and staged decisions. The resulting structured trajectories vary substantially in both component length and decision depth, causing standard token-level objectives to implicitly couple optimization weight with token count and trajectory depth. To address this issue, we propose Cascade-Balanced Optimization (CBO), which hierarchically normalizes objectives across semantic units and active decision stages. We instantiate CBO for both supervised fine-tuning and group relative policy optimization. On an industrial benchmark containing 60K query-item pairs, our method achieves 85.83% 

---

### [289] Beyond Task Completion: Measuring AI's Ability to Anticipate Human Work

**链接**: https://arxiv.org/abs/2612.19590
**作者**: Yanguang Liu, Hekun Huang, Mengnan Du
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting remaining human work is essential for planning and resource allocation, yet remains underexplored in AI evaluation. Existing benchmarks primarily assess task execution or prediction accuracy, without distinguishing numerical estimates from task-specific forecasting skill and evidence use. We introduce EFFORT-Bench, a benchmark for information-conditional human-effort forecasting, built from 39,522 legal matters, 2.58 million timecard entries, and 3.11 million recorded team person-hours. Combining longitudinal records and narratives with six information states and controlled evidence perturbations, EFFORT-Bench evaluates forecasting accuracy, instance-specific discrimination, evidence grounding, and uncertainty reliability. Evaluating 12 LLMs and 10 non-LLM baselines, we find that (1) conventional supervised methods remain competitive with frontier LLMs, while 19 of 20 eligible baselines demonstrate significant instance-specific ranking skill beyond task-category priors; (2) 

---

### [290] AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming

**链接**: https://arxiv.org/abs/2612.21586
**作者**: Ningning Jiang, Jifeng Hu, Hechang Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-space programming enables large language models (LLMs) to write the weights of neural control policies directly from task specifications. However, one-shot synthesis leaves open how to refine a shared policy from experience, as weight edits that improve one task can impair performance on others. To address this challenge, we propose AstraForge, a gradient-free framework that combines Specification-Driven Weight Construction with Behavior-Guided Iterative Weight Repair. Specifically, the LLM first constructs a compact shared policy from task descriptions and environment code without observing any rollouts. Then in each repair round, it examines one episode per task and tests how candidate weight edits change the policy's outputs on recorded observations. We retain an edit only if it raises the mean score across tasks on a fixed set of initial conditions. Finally, the policy acts without the LLM. In the experiments, our method raises the mean capped human-normalized score from 12.

---

### [291] IterSim: Rethinking Training Simulation in the Agent Era

**链接**: https://arxiv.org/abs/2612.21875
**作者**: Yanru Li, Ting Sun, Xiaojie Huang, Zeyu Li, Junfeng Lin, Zongle Huang 等 (10 人)
**来源**: cs.DC cs.AI cs.AR cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In large-scale LLM training, every bit of GPU performance matters. Achieving high training performance increasingly requires labor-intensive optimizations at the kernel level. Coding agents are beginning to automate this process, but require frequent and inexpensive performance feedback. Training simulation can provide such feedback, yet existing simulators are designed primarily for configuration exploration rather than the continuous evaluation of evolving implementations. We present IterSim, a training simulator designed for agent-driven performance optimization. IterSim evaluates large-scale distributed training using a single physical GPU by emulating local kernel interactions, simulating remote GPU behavior, and adaptively reusing performance measurements across implementation changes. Across 35 training configurations on 32-256 H200 GPUs, IterSim achieves mean absolute percentage errors of 1.75% in step time and 0.66% in peak memory, using $126\times$ fewer GPU-hours than a stat

---

### [292] A Sequence Modelling Approach for Efficient Uncertainty Quantification for Large Language Models

**链接**: https://arxiv.org/abs/2612.21091
**作者**: Hoang Bao Nguyen
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Measuring the certainty of a large language model within practical deployment constraints remains an unsolved problem. LLMs are trusted in critical environments, such as question answering or agentic workflows in healthcare, education, law, and business, however lack a way to accurately measure how confident a model is in its answer, resulting in model answers that lack transparency into their faithfulness when we need to know when responses are to be trusted or not. In this work, we propose a time-series based uncertainty quantification method, TPSeq-UQ. Specifically, we treat tokens as time-steps and token level probabilities as timestep feature vectors, using only information that is practically available in commonly used inference services. We show our method reaches the performance of common uncertainty frameworks such as semantic entropy, while expending orders of magnitude less compute, and negligible added latency. Our findings show that quantifying certainty is feasible from a

---

### [293] SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming

**链接**: https://arxiv.org/abs/2612.23759
**作者**: Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi, Jian Cao, Ping Guo
**来源**: cs.CL cs.AI cs.CE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The b

---

### [294] CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining

**链接**: https://arxiv.org/abs/2612.23219
**作者**: Gaochen Wu, Yuehan Jin, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei 等 (7 人)
**来源**: cs.LG cs.AI cs.CE cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in which they are discovered. Existing LLM-based methods either orchestrate frozen, typically proprietary LLMs in multi-agent frameworks, accumulating experience in external memory rather than in model weights, or train a single agent with reinforcement learning driven solely by sparse trajectory-level rewards, which provide only coarse credit assignment over long-horizon interactions. We propose CoCo-Alpha, a continual co-evolving framework that formulates alpha mining as a long-horizon agentic task with partially observable Markov decision processes and trains a single LLM agent through interaction with the stock markets. CoCo-Alpha lets the agent analyze and summarize its own agent-market interaction histories 

---

### [295] Treating Reasoning as a Cost in Open-World Agentic Planning

**链接**: https://arxiv.org/abs/2612.20708
**作者**: Ron Berger, Dan R. Suissa, Yoonwoo Kim, Peter Stone, Ronen I. Brafman
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs can flexibly control web and software agents, but invoking them at each decision incurs token, latency, and stochastic reasoning costs. We ask when LLM reasoning is useful in sequential decision-making and when its results should be retained to reduce future reasoning costs. We study structured open-world tasks in which a mostly correct symbolic model is available: a symbolic planner controls routine execution, while the LLM interprets deviations from the model's predictions. We compare selective online replanning, post-episode model revision, and their hybrid, as well as a statistical validation gate designed to reduce the risk that transient or non-stationary effects become persistent. Experiments across diverse domains show that online reasoning can improve the current episode when deviations reveal immediately useful alternatives, while post-episode closure can exploit recurring evidence of latent structure and amortize reasoning across repeated tasks. For known numeric quanti

---

### [296] Let the Request Read the Memory: Affordable Joint Computation for Implicit Memory Retrieval

**链接**: https://arxiv.org/abs/2612.20088
**作者**: Zitong Shi, Yixuan Tang, Anthony Kum Hoe Tung
**来源**: cs.CL cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM assistants retrieve a few lines from a growing conversation history for each reply, but the memory a request needs is often relevant through an implication rather than through shared content, so retrievers that rank by similarity miss it. On the data side, current benchmarks insert LLM-written cues into human chat, so a cue can be found by its style without reading the request. On the method side, retrievers that encode the request and each memory apart miss links that appear only when both are read together, while rerankers run a full LLM pass per memory. We build ImpliMem, 9.4K synthetic requests whose memories share one style and whose hard negatives are facts of the same kind, so the needed memory can only be found through the request. We also propose ImpliRead, which writes each memory once as the per-layer KV states of a frozen LLM and lets the request read them twice: a list read screens many memories in one pass, and a joint read asks whether each surviving candidate should

---

### [297] Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs

**链接**: https://arxiv.org/abs/2612.20658
**作者**: Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil, Hanif Muhammad Zhafran, Muhammad Risqi Firdaus, Nur Ahmadi 等 (10 人)
**来源**: cs.CL cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES+ by extracting last token activations across layers and measuring cross-lingual representational geometry using silhouette scores, complemented by dendrograms. We study 79 languages spanning diverse linguistic properties and evaluate 6 LLMs varying in architecture and property. We find that Residual Post MLP representations yield clearer and more stable trajectories than other extraction points, making multilingual interpretability analysis more reliable. We also show that interactions among mu

---

### [298] VTL-GraphNet: A Graph-based Visual-Tactile-Language Fusion Framework with Derived High-level Semantic Priors

**链接**: https://arxiv.org/abs/2612.21599
**作者**: Liang Li, Qing-Hao Meng, Xu-Yang Dai, Ming Zeng
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual-tactile perception is essential for intelligent robotic manipulation, providing complementary information about object appearance and physical properties. However, existing methods mainly rely on convolutional or Transformer-based architectures, which provide limited explicit modeling of patch-level relational dependencies and high-level semantic information. To address these limitations, this paper proposes a Visual-Tactile-Language Graph Network (VTL-GraphNet), a graph-based multimodal representation learning framework for object recognition. Specifically, a Patch-to-Graph (P2G) strategy transforms visual and tactile images into modality-specific dynamic graphs to capture neighborhood dependencies and relative feature variations. Furthermore, a derived semantic modality (DSM) is introduced by leveraging a large language model to generate structured semantic descriptions from paired visual-tactile observations without manual text annotations. The perceptual and semantic represe

---

### [299] How Far Can Associative Learning Take a Pretrained Language Model?

**链接**: https://arxiv.org/abs/2612.23547
**作者**: Maxwell Fung and Arman Omidvar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent in-place inference-time training methods on Large Language Models (LLMs) have demonstrated improved long-context reading comprehension and basic fact recall. These inference-time training methods update the MLP's incoming weights as soon as its activations are computed, learning by strengthening associations between concepts in the text, rather than through prediction error. This raises the question: how far can associative learning take an LLM? In this work, we introduce the Hebbian Update, and investigate the extent of new capabilities LLMs can acquire by learning through it. We ran 3 experiments on Qwen2.5-1.5B to investigate this. 1) We invented 512 facts. Qwen performed associative updates as it read each complete fact. Compared to the frozen Qwen accuracy of 0%, the updated model recalled 98.4% of newly assigned facts (504 of 512), storing 32 facts at a time. But can it teach LLMs more complex, generalized behaviors beyond fact memorization? 2) We test this by inventing ne

---

### [300] BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity

**链接**: https://arxiv.org/abs/2612.21547
**作者**: Jianshu She, Jiaxuan Chen, Anton Egorov, Lan Wei, Zonghang Li, Wenjiao Feng 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents typically store learned experience as text, such as playbooks, skill libraries, or memories, and inject it into subsequent prompts for in-context learning. However, these methods increase prompt lengths by 17K-60K tokens after a few hundred tasks, raising p99 time to first token (TTFT) by up to 10x. Test-time training can internalize this knowledge, but existing approaches rely on manual offline pipelines and dedicated GPUs, limiting continuous learning and requiring resources beyond those serving the agent. We introduce in-serving distillation, which internalizes agent experience within the serving deployment. Our key observation is that agent workloads leave substantial GPU capacity idle (serving bubbles), which can be used to generate, verify, and train on agent trajectories using the same GPUs that serve the agent. We present BubbleTune, a serving system that schedules trajectory generation and reflection alongside serving traffic, retains verified trajectories, and fine

---

### [301] From ICL to SFT: Rethinking Workload-Adapted Enterprise NL-to-SQL with Fine-Tuned SLMs

**链接**: https://arxiv.org/abs/2612.20252
**作者**: Ayush Agarwal, Ashish Talreja, Manasi Patwardhan, Sunita Sarawagi
**来源**: cs.CL cs.DB
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have significantly advanced natural language to SQL (NL-to-SQL) capabilities, enabling intuitive database interfaces. Enterprise databases present a unique setting in that they contain rich logs of historical NL-SQL queries, commonly referred to as the database workload that could be leveraged to boost the NL-to-SQL capabilities of LLMs. However, due to limited availability of labeled workload data, In-Context Learning (ICL) with proprietary LLMs has emerged as the dominant approach in the literature. In this work, we challenge this reliance on ICL by exploring the efficacy of fine-tuning open-source, task-aware Small Language Models (SLMs) directly on the available workload. Our findings demonstrate that Vanilla Supervised Fine-Tuning (SFT) with SLMs over workload, with and without augmentation of LLM-generated synthetic data, matches few-shot ICL with an LLM while reducing inference latency substantially. We thus propose a compelling, robust, and efficien

---

### [302] Large Language Models as Graph Computational Solvers via Topology-aware Residual Attention

**链接**: https://arxiv.org/abs/2612.23088
**作者**: Wei Zhuo, Siqiang Luo
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly serve as general-purpose reasoning engines, yet they remain unreliable on graph computation tasks whose inputs are discrete, permutation-equivalent, and algorithmic. We propose TRACER, a post-training framework that turns LLMs into native graph computational solvers. Our central thesis is that graph computation failures arise from mismatches within the Transformer computation itself: token order obscures graph symmetries, self-attention is biased toward textual proximity instead of graph topology, and autoregressive decoding weakly constrains algorithmic traces. TRACER addresses these challenges at three coupled levels. At the input level, we introduce permutation-invariant graph encoding, which encourages the LLM to map different serialization variants of a graph to a shared internal graph representation, thereby preserving graph symmetries. At the representation level, we enhance self-attention with the Topology-aware Residual Attention mecha

---

### [303] Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData

**链接**: https://arxiv.org/abs/2612.21432
**作者**: Yuxiang Wang, Haonan Wang, Haozhe Feng, Danqing Huang, Chen Hou, Huawei Zheng 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> At Tencent, we deploy data agents that use large language models (LLMs) to interpret natural language queries, autonomously retrieve, analyze, and process data in the enterprise data warehouse, and directly generate business insights. However, enterprise data rarely makes explicit the business semantics and metric conventions required for an LLM to map an underspecified query to the appropriate tables, columns, and computation logics. We present Subtext, an AI-native knowledge base for data agents that organizes enterprise data knowledge into a progressive four-layer structure comprising table-level augmented metadata, column-level augmented metadata, profiling data, and lineage data. To construct the augmented metadata for tables and columns, Subtext synthesizes business semantics from ad hoc SQL queries through a Map-Reduce pipeline. We construct profiling data by inferring semantic types and statistically characterizing column values, thereby enabling agents to formulate executable 

---

### [304] QuantModelBench: Can AI Agents Build Financial Models That Generalize?

**链接**: https://arxiv.org/abs/2612.22068
**作者**: Jincen Luo, Rui Gao, Hao Liang, Wentao Zhang
**来源**: cs.CL cs.CE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial research and produce a pipeline that generalizes beyond development data. We introduce QuantModelBench to test whether agents can develop procedures that generalize to future market periods across two established alpha-modeling tasks: factor timing and multifactor stock selection. For each case, an agent explores alternatives and submits code via a common prediction interface. We then freeze the code and evaluate it over 12 monthly out-of-sample forecasts. We evaluate five agent-model systems over 5,325 trials spanning 213 cases, assessing predictive accuracy, portfolio performance, and research-process quality. All five trail the 12-month return t-statistic rule in factor timing and the rank-based multilayer 

---

### [305] CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities

**链接**: https://arxiv.org/abs/2612.23203
**作者**: Anatoly Onishchenko, Alexander Borodin, Aleksandr I. Panov, Alexey K. Kovalev
**来源**: cs.RO cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying LLM-driven embodied agents in real homes requires more than following one-shot instructions in a clean-slate simulation: a useful household robot has to remember what happened earlier, react to a world that keeps changing around it, and act at the right moment in continuous time. Existing embodied benchmarks rarely stress these aspects, situating agents in static environments where each task is solvable in isolation, independent of any prior interaction. To close this gap, we introduce LivingGrid, a grid-based days-long household simulator in which the world evolves through autonomous dynamics and the daily routines of human agents, running before, during, and after any robot task. On top of LivingGrid we build CapabilityBench, a lifelong benchmark of 23 scenarios spanning four capability clusters essential for real deployment: Foundational short and long-horizon manipulation, Memory across temporal gaps, Dynamic online adaptation to a changing world, and Temporal time- and e

---

### [306] Thanks for Failing: Better Test-Time Search from Wrong Attempts

**链接**: https://arxiv.org/abs/2612.21487
**作者**: Zirui Wang, Shishir G. Patil, Han Zhang, Wen Ye, Shixing Yu, Yichuan Wang 等 (10 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time scaling (TTS) methods are central to both LLM evaluation and post-training pipelines. They not only improve inference-time accuracy but also support rejection sampling and search- or verifier-guided trajectory generation for reinforcement learning. For rollout generation, TTS methods often comprise two primitives: independent sampling from a shared context, and sequential sampling conditioned on previous attempts. Recent work finds that independent sampling often outperforms sequential sampling, yet we observe that these two primitives have competing strengths. Independent sampling explores more diverse solutions, but cannot leverage prior failures. Sequential revision depends on prior failures, but becomes less diverse and is often trapped by failed reasoning. We systematically study four methods to combine the predictions of independent and sequential sampling strategies. We propose Failure Logit Extrapolation (FLEx), a simple, training-free, contrastive decoding algorithm 

---

### [307] HotSwap-VLM: Adaptive Token Reactivation via Dynamic Masking for Video-LLMs Under Extreme Compute Budgets

**链接**: https://arxiv.org/abs/2612.24366
**作者**: Seunghun Lee, Junsang Park, Duhyeon Kim, Dahoon Park, Kyonghwan Jin and Jaeha Kung
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video large language models process a massive number of visual tokens, incurring high prefill costs. This can be mitigated by pruning less important visual tokens. However, existing training-free compression methods suffer from a large accuracy drop: pre-LLM compression prunes tokens without considering their relevance to the question, while in-LLM compression risks removing important tokens based on unreliable text-to-image attention in early decoder layers. In this paper, we propose HotSwap-VLM, a dynamic token masking method that substantially reduces in-LLM computation while keeping a larger pre-LLM token pool under the same compute budget. Instead of permanently removing low-attention visual tokens, HotSwap-VLM retains them as cold tokens and re-evaluates their importance for their reactivation as hot tokens. At each layer, cold tokens are removed from the query to reduce their associated FLOPs, while their contributions are considered via key-value paths. Also, the hidden states 

---

### [308] Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers

**链接**: https://arxiv.org/abs/2612.21080
**作者**: Yousef A. Radwan, Ahmad Yehia, Aly O. Abdelkareem, Abdelrahman Mohamed, Hesham Omran, Mohamed Elhoseiny 等 (7 人)
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents now do open-ended expert work that no trusted verifier can score, and teams using frontier models through an API cannot change the weights; they can change only the agent's package: its prompts, skills, tool grants, approval gates and code. Most self-improving agents keep a package change that scores best on a benchmark or that an LLM judge prefers, so they can keep changes that only look better: a lucky run, or an answer the judge happens to like. We propose Onus, a training-free method that treats every change as guilty until proven better. LLM judges from different vendors read the agent's runs and propose changes from failures that at least two of them agree on, but their findings never decide what is kept: a change stays only if its test flips from fail to pass and a pre-registered paired evaluation shows a statistically supported gain on the cases it targets while negative controls still pass. We study Onus on 126 paired evaluations of changes to the agents 

---

### [309] Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness

**链接**: https://arxiv.org/abs/2612.19499
**作者**: Ruoling Qi, Yirui Liu, Xuaner Wu, Zimo Zhang, Yuxin Jin, Jiawei Shao 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-turn LLM agents rely on context management for concise prompts and prefix caching for KV-cache reuse. However, editing historical prompts breaks prefix matching and triggers recomputation, forcing prefix-aware heuristics that retain irrelevant context---hurting quality and inflating memory. We present \portal, a serving protocol and prefix-caching system built around a stateless, token-level \textit{visibility control} primitive: the harness sends the unchanged prompt with a binary visibility sequence, while the engine preserves prefix reuse and attends only over visible tokens. \portal co-designs this interface with a shared two-color radix tree for compatibility with existing primitives, introduces a pool-scoped \texttt{view\_req\_to\_token} table for FlashAttention-3 and CUDA-Graph execution over paged KV caches, and decouples GPU HBM eviction from radix-tree deletion for visibility-aware cache management. Evaluated in SGLang under existing context policies across four models 

---

### [310] The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs

**链接**: https://arxiv.org/abs/2612.19047
**作者**: Raj Firke, Rajeswari Kannan
**来源**: cs.CL cs.AI cs.LG stat.ME
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Standard approaches to benchmark redundancy rely on Spearman correlation, which implicitly treats dependence as uniform across the performance spectrum. Using copula-based dependence modeling on 4,497 models (779 deduplicated models; 714 unique base-model families) from the Open LLM Leaderboard v2, we show this assumption fails dramatically: benchmark pairs correlating at rho_S > 0.73 show near-zero or reversed ranking agreement among top-performing models, with conditional Spearman reductions of up to 97% findings that hold after cluster-robust inference at the base-model-family level (>=96% bootstrap stability for two of three headline pairs, Delta BIC CIs entirely above zero). The mechanism is non-Gaussian dependence structure: 47% of benchmark pairs follow copula families with zero asymptotic tail dependence despite strong bulk association (Delta BIC up to 585), confirmed by nonparametric validation requiring no parametric assumptions. We validate across BenchPress (316 benchmarks;

---

### [311] Virtualizing Long-Context KV Caches with Multipole Far-Field Approximations: Zero-Sync GPU-LRU Offloading Beyond VRAM Limits

**链接**: https://arxiv.org/abs/2612.21735
**作者**: Berenger Bramas and Clement Flint
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context LLM serving hits a VRAM wall: with GQA, 128k Llama-3.1-8B uses 16-25 GB KV state per sequence, exceeding 32 GB GPUs and saturating 96 GB H100s at B=4. Existing CPU-offloaded KV systems stream large token fractions over PCIe or use hard pruning that hurts accuracy. Building on Treecode Attention, MethodOff is a training-free, zero-sync KV virtualization engine using multipole approximations to decouple accuracy from VRAM residency. MethodOff keeps compact BIRCH multipole summaries (Etage B: centroids, radii, rank-4 Stein quadrupole moments) in VRAM and offloads raw CSR-packed (K, V) leaves (Etage C) to pinned host RAM via zero-copy UVA. Since 95-99% of distant leaves evaluate on GPU in p=2 or p=0 tiers without host RAM access, only 1.3-5.0% critical P2P leaves query a GPU LRU cache. We co-design: (1) a race-free two-pass GPU LRU resolver and parallel UVA promoter in Triton (CUDA-Graph safe, zero host sync); (2) zero-OOM layer-wise exact prefill using 1/L KV VRAM; (3) an imm

---

### [312] CASCADE: Calibration-Aligned, Structure-Aware, Self-Consistent Refinement of Noisy Knowledge Graphs

**链接**: https://arxiv.org/abs/2612.22468
**作者**: Haji Gul, Piotr Koniusz
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge graphs (KGs) are contaminated by erroneous triples that degrade downstream tasks such as Knowledge Graph Completion (KGC). Existing LLM-based cleaners rely on a single greedy judgment, accept uncalibrated answers, and refine triples using semantic similarity alone, neglecting uncertainty and graph structure. We propose CASCADE (Calibration-Aligned, Structure-Aware, Self-Consistent Adaptive Detection and rEfinement), a neuro-symbolic framework that (1) aggregates K stochastic self-consistency reasoning chains into a soft vote, using disagreement entropy as an uncertainty signal; (2) fuses the LLM vote with GNN-style structural plausibility and calibrates the result to minimise Expected Calibration Error (ECE); (3) uses an adaptive abstention gate to defer low-confidence decisions for review; and (4) refines flagged triples using semantic similarity, structural plausibility, and LLM agreement, committing a correction only when it clears an acceptance threshold. On WN18RR and FB

---

### [313] The Metacognitive Anatomy of Multi-Turn Failures in LLMs

**链接**: https://arxiv.org/abs/2612.22939
**作者**: Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara, Avinatan Hassidim 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-assessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and how such monitoring relates to the occurrence of MT failures, remains poorly understood. Existing diagnoses primarily rely on anecdotal or text-based analyses, revealing little about when or why such issues emerge. We present the first systematic study of how behavioral and internal signatures of metacognition and MT failures manifest and co-evolve across conversational trajectories. Adapting from established paradigms in psychology, we elicit 8 types of metacognitive judgments from LLMs in MT contexts, and relate these to models' internal representations and to the onset of specific MT failu

---

### [314] Bridging the Visual-to-Code Gap in Android Fault Localization via Polyglot Code Graphs

**链接**: https://arxiv.org/abs/2612.23051
**作者**: Hridya Dhulipala, Tien N. Nguyen
**来源**: cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Functional UI bugs in Android apps are difficult to localize because they manifest as incorrect GUI behavior rather than crashes or exceptions, and their root causes often span UI interactions, XML layouts, Kotlin/Java code, resource bindings, and framework callbacks. We present Raven, a framework for localizing such bugs from issue reports. It uses a vision-language model to reconstruct UI interaction sequences from reproduction steps, screenshots, or videos, and adaptively replays them on an Android emulator to ground GUI-level symptoms in runtime evidence. It then builds an execution-guided Polyglot Heterogeneous Dependency Graph (HDG) by combining parser-derived candidate dependencies, emulator execution, and validated LLM-assisted cross-artifact links among UI actions, widgets, XML layouts, resources, Kotlin/Java code, generated bindings, and lifecycle callbacks. Finally, Raven performs iterative graph-guided root-cause analysis, progressively traversing execution-grounded HDG dep

---

### [315] Automating Auditing Games of Sandbagging

**链接**: https://arxiv.org/abs/2612.19345
**作者**: Christopher Ta, Anna Upreti, David Williams-King, Alan Cooney and Shi Feng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly proposed as a way to scale alignment research, yet there is little evidence about which research tasks they can perform reliably. We study this question with an automated red-blue auditing game for evaluation sandbagging in which every role is played by an agent: red team agents train model organisms (Qwen3-8B) that underperform when an evaluation cue is present, and blue team agents then audit these models with black-box and white-box techniques. We report three findings from our setting. First, agents can build such organisms, but with low reliability: across 40 red team runs with two red agents (Claude Opus 4.8, Claude Sonnet 5) and two domains, 16 organisms passed independent validation, and 6 runs took shortcuts by reusing a prior run's organism, data, or strategy. Second, auditing agents are unreliable on these organisms. Using Claude Opus 4.8 to perform black-box audits by analyzing each model organism 5 times gave the following: one organism caught c

---

### [316] ToolRoute: QoS-Aware Context Routing for Agent-as-a-Service Runtimes

**链接**: https://arxiv.org/abs/2612.19969
**作者**: Jize Wang, Zifei Shan, Hongbo Jin, Xinyi Le, Cailian Chen, Xinping Guan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent-as-a-Service (AaaS) runtimes like OpenClaw have emerged as a new paradigm for general-purpose task solving: an LLM orchestrator selects and invokes external services in open-ended loops with high autonomy, and acts on the user's behalf. However, such autonomy often degrades the quality of service (QoS): inefficient service usage leads to excessive context growth, unnecessary interactions, and poor token efficiency. We identify three failure modes across the service invocation lifecycle: irrelevant service descriptions inflate context before execution; important observations become difficult to recover as invocation histories accumulate; and without termination control, agents sink into unproductive redundant exploration and ultimately fail to deliver valid solutions. We present ToolRoute, a training-free runtime middleware that integrates task-relevant service selection, observation recaps, and interaction budget control. These components respectively manage capability exposure, 

---

### [317] An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL

**链接**: https://arxiv.org/abs/2612.23605
**作者**: Siddharth Gadepalli, Lan Dinh, Arnav Mahajan
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are b

---

### [318] Language Models Reject Claims Made in Their Own Explanations

**链接**: https://arxiv.org/abs/2612.22117
**作者**: Sahar Admoni, Assaf Hallak, Ofra Amir, Yftah Ziser
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are often asked to explain their answers, yet it remains unclear whether they stand behind the claims made in those explanations. We investigate this question in chain-of-thought and post-hoc explanations by extracting commitments, claims asserted as true that stand on their own, and asking the generating model to judge them in isolation. Across five instruction-tuned models and three benchmarks, we find that models reject 10.8% of their commitments, with 46.6% of explanations containing at least one rejected commitment. These rejections persist across validity checks, occur even in explanations of correct answers, and are not simply corrections of factual mistakes: 71% of rejected commitments are true according to independent LLM judges. Investigating this inconsistency, we find that presenting the original question again, even without the answer or explanation, restores endorsement of 63-86% of previously rejected commitments, substantially more than unrelated o

---

### [319] Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs

**链接**: https://arxiv.org/abs/2612.22527
**作者**: David Blincoe, Oriane Cavrois, Yuqing Zhang, Orson Adams, Susan Liu, and Congzhe Su
**来源**: cs.IR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Search relevance in large e-commerce marketplaces is difficult to optimize using engagement signals alone: clicks and purchases are sparse, delayed, and biased toward popular or highly exposed items, while semantic relevance is often subjective and multimodal. We present an end-to-end, production-deployed system for improving search relevance in Etsy's two-sided marketplace using human-aligned multimodal large language models (LLMs). We first align an LLM annotator to expert relevance judgments with curated examples, reasoning-based prompting, and self-consistent inference, enabling scalable relevance labeling in a subjective domain. We then train a multimodal offline teacher on LLM-annotated data and distill its semantic knowledge into a low-latency three-tower student model for online retrieval-stage filtering. Across offline experiments, multimodal signals and rationale supervision consistently improve relevance classification, with gains concentrated on partially relevant and irrel

---

### [320] Delay-Aware Online Distillation Scheduling for Continual Adaptation of Edge LLMs

**链接**: https://arxiv.org/abs/2612.19665
**作者**: Wenhao Yuan, Chenchen Lin, Jian Chen, Jinfeng Xu, Shuo Yang, Zewei Liu 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are deployed on resource-constrained edge devices that adapt to evolving tasks with only limited, delayed supervision from powerful cloud models. Existing cloud-edge LLM systems rely on direct cloud inference or treat adaptation as offline, leaving continuous online adaptation under such constraints unexplored. To enable long-horizon adaptation of edge LLMs, we formulate cloud-edge collaborative reasoning as an online on-policy distillation (OPD) problem, where the edge model learns from cloud supervision and determines distillation triggering and burst duration under exogenous delay, limited budgets, and evolving tasks. We analyze consecutive distillation steps and show that the net benefit is non-monotone, arising from diminishing gains from optimization saturation, delay-induced staleness that scales down each step's effective gain, and continual forgetting. We prove that this yields a minimum-cost finite optimal distillation horizon per burst, character

---

### [321] AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots

**链接**: https://arxiv.org/abs/2612.22959
**作者**: Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu, Yuzhang Shang
**来源**: cs.RO cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires precise control rather than reasoning, and that analytic primitives and the VLA have different strengths across atom types. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. An LLM planner translates the instruction into a task-level plan, each atom is executed by an analytic primitive or the frozen VLA according to their strengt

---

### [322] On Measuring Alignment and Pluralism in Large Language Models

**链接**: https://arxiv.org/abs/2612.20197
**作者**: Uma Gayatri Kothuri, Hemant Tilwani, Deepa Tilwani, and Manas Gaur
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) often produce similar responses to the same prompt. However, this similarity may reflect shared understanding, or it may result from repeated memorized patterns. We study this distinction through pluralistic alignment: the ability of models to provide different but equally appropriate responses that preserve the intent of a prompt. We introduce three complementary metrics: Purity, which measures semantic agreement across models; Discoverable Memorization Score (DMS), which measures how much of a response is reproduced when its prefix is provided; and ParaScore, which measures meaning preservation under paraphrase. We evaluate several LLM families on the IMHI and ValuePrism (PRISM) datasets. Our analysis reveals distinct patterns of response agreement, reference proximity, and continuation overlap across models and prompting conditions. These diagnostics may inform future model-selection studies, although their usefulness for ensembling remains to be validat

---

### [323] Probe-Guided Reinforcement Learning for Vision-Language Models

**链接**: https://arxiv.org/abs/2612.20130
**作者**: Sathwik Reddy, Arihant Rastogi, Hari Aakash K, Khai-Nguyen Nguyen, Ponnurangam Kumaraguru, Chirag Agarwal
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-language models (VLMs) frequently hallucinate, generating objects, attributes, and relations that are not grounded in the input image. Although reinforcement learning (RL) has emerged as a promising mitigation strategy, existing methods rely on costly external reward signals, such as LLM judges, object detectors, or human annotations, that typically only score responses globally. In this work, we introduce SPIRO (Self-Probe Internal Reward Optimisation), a novel framework that trains lightweight probes on a frozen model's activations and uses them as token-span rewards for RL fine-tuning via Group Relative Policy Optimization (GRPO). On average across five VLMs from three model families, we show that SPIRO is highly effective and generalizable, where it reduces hallucinations by 37.14% on MSCOCO. Furthermore, it demonstrates strong cross-dataset generalization, achieving an average hallucination reduction of 32.23% on out-of-distribution images from DOCCI. We also show that prob

---

### [324] BENI Parkour: Depth-Based Obstacle Crossing for a Wheel-Legged Robot

**链接**: https://arxiv.org/abs/2612.19655
**作者**: Xuerui Wang, Bingyixuan Dong
**来源**: cs.RO cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Parkour requires a robot to perceive each obstacle ahead and to select the right skill at the right time. We study this problem on BENI, a small wheel-legged robot that crosses simulated lanes of four to six mixed obstacles from an 80x60 depth image and its body state. Two low-level skills stay frozen, the OpenBeni jump policy and a crawl policy that we fine-tune from it, and a high-level controller decides how fast to drive, how low to carry the body, and when to jump. We build this controller in two ways. A recurrent RL policy, trained with PPO through a single-obstacle curriculum and then on mixed lanes, reaches the goal in 78% of the episodes on its training lanes and in 68% on held-out lanes. A prompted language model with the same observation and no training, Claude Opus 5.5, reaches the goal in 22 of 32 identical held-out episodes against 21 for the RL policy; however, the two fail in different places, the LLM controller runs about 12 times slower than real time, and smaller mod

---

### [325] Same Text, More Tokens: A Controlled Test of the Token Tax on Bangla

**链接**: https://arxiv.org/abs/2612.21574
**作者**: Md. Mahir Jawad, Faisal Ahmed, Badhan Das
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tokenizers split Bangla into far more tokens per word than English, and languages with more tokens per word tend to get lower LLM scores. This evidence compares different models and languages, so it cannot show that the extra tokens cause the lower scores. We test the link by intervention, the same model reads the same text cut into more tokens, with the decoded string identical byte for byte. We measure reading-comprehension accuracy on 1,000 native Bangla and 1,000 matched English questions with three open 7 and 8B models. Accuracy falls steadily as the token count rises, in every model and both languages. A familiarity control holds the token count fixed and varies how common the new pieces are; rare pieces are no worse than familiar ones, so unusual pieces do not explain the loss. Bangla is more sensitive than English in the planned model, but at matched splitting ratios the extra loss is clear for only one model. Tighter context budgets do not amplify the loss, and across eight mo

---

### [326] Akvan: An AI Worm with no Off Switch --- and No Clear Way to Find One

**链接**: https://arxiv.org/abs/2612.24445
**作者**: Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro, Marco Arazzi, Mohammadreza Rostami, Vasisht Duddu 等 (10 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLMs become more capable and autonomous, cyber threats are evolving beyond human-assisted attacks to autonomous sandbox escapes, real-world compromises, and even self-replicating LLM-powered worms. Research on such worms is still in its infancy, and existing attack demonstrations reveal structural dependencies that are believed to provide security, including the ability to terminate uncontrolled agents (kill switch), centralized inference infrastructure, powerful computing resources, and constrained exploitation capabilities. In this work, we introduce Akvan, an LLM-based worm that eliminates these dependencies to demonstrate that they should not be relied upon. In particular, Akvan is (i) distributed across many low-cost IoT devices, ensuring that no single device is indispensable; (ii) fault-tolerant, continuing to operate even after large fractions of its infected population are removed; (iii) self-improving, generating new exploits when vulnerabilities are patched or new detecti

---

### [327] Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving

**链接**: https://arxiv.org/abs/2612.23374
**作者**: Zhijie Qiao, Xiangzhong Ye, Kunda Yang, Jiawei Wang, Henry X. Liu
**来源**: cs.CV cs.ET
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scenario mining retrieves events of interest from large collections of multimodal autonomous vehicle (AV) driving logs. Existing methods struggle to identify and evaluate the evidence required by open-ended natural-language queries with sufficient accuracy and efficiency. To address this limitation, we present Argonaut, an evidence-aware framework for natural-language scenario mining. In Argonaut, a large language model planner identifies the evidence required by each query and selects the appropriate retrieval pathway. For queries defined by structured evidence such as actor motion and map geometry, the symbolic matching pathway translates open-ended descriptions into logical combinations of predefined atomic functions and evaluates them deterministically. For queries requiring visual evidence such as object appearance or scene context, the visual reasoning pathway uses a vision-language model to localize events directly in camera footage and link the observed actors to their 3D track

---

### [328] VLE-Quant: Accurate Quantization of Vision-Language Encoders via Diversity-Aware Calibration and Representation Preservation

**链接**: https://arxiv.org/abs/2612.21345
**作者**: Minjun Kim, Jeongin Yun, Jongjin Kim, Jaeri Lee, and U Kang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How can we accurately quantize a reusable Vision-Language Encoder (VLE) model? VLEs are image encoders in CLIP-like dual-encoder frameworks trained on paired image-text data, which commonly adopt ViT architectures. Unlike task-specific models, a VLE is reusable across diverse downstream tasks and Vision-Language Models (VLMs), which makes quantization particularly valuable for efficient deployment and end-to-end VLM compression. However, VLE quantization remains under-explored as most prior work considers VLEs only within VLM compression, either directly applying LLM-oriented heuristics or retaining VLEs at full precision. In this paper, we conduct a systematic study of VLE quantization, covering problem definition, evaluation design, calibration dataset selection, and an accurate algorithm. To capture VLEs' reusable role, we evaluate three complementary axes: intra-domain fidelity, cross-domain generalization, and multi-modal integration. We show that VLE quantization is highly sensit

---

### [329] Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet

**链接**: https://arxiv.org/abs/2612.19986
**作者**: Fangqi Bi, Yanqi Pan, Hao Huang, Nan Zhang, Peixin Zeng, Hongliang Tian 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent-native filesystem recovery is important for long-running tasks that need to undo unexpected file and directory modifications, such as those caused by LLM hallucinations. Existing approaches roll back all effects after a checkpoint, including changes to unrelated files and directories. This wastes 54.02% to 56.98% of task progress and increases recovery time and token costs. We propose Lancet, an agent-native filesystem recovery framework for fast rollback. Its key idea is dependency-guided rollback: undo effects related to user-specified files or directories while preserving unrelated effects. This approach must identify related effects and keep filesystem state consistent with agent context. Lancet addresses these challenges with a state tracer and a state synchronizer. We implement Lancet on Linux OverlayFS over Ext4 and XFS, and integrate it with SWE-agent and Codex. Experiments with microbenchmarks and real-world workloads show that Lancet limits rollback effects to user-spec

---

### [330] SkillRefiner: Offline Skill Refinement from Historical Agent Traces

**链接**: https://arxiv.org/abs/2612.22969
**作者**: Anirudh Khatry, Calvin Smith, Greg Durrett, Isil Dillig, Graham Neubig
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment. We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces and observed outcomes. SkillRefiner summarizes long trajectories, clusters recurring behaviors and failure modes, and derives targeted edits from each cluster. Successful clusters reinforce effective behavior, while failure clusters produce guardrails and procedural corrections that are checked against supporting evidence. We evaluate SkillRefiner on spreadsheet manipulation, mathematical reasoning, and production pull-request review. SkillRefiner improves over both LLM- and human-authored skills across all settings while using 1.4-42x fewer refinement tokens than competing re

---

### [331] Agentic Controller Design from Quantitative and Natural-Language Feedback

**链接**: https://arxiv.org/abs/2612.22550
**作者**: Davide Risi, Cristian Brugnara, Manas Mejari, Marco Forgione, Loris Roveda, Dario Piga
**来源**: cs.RO cs.AI cs.SY eess.SY
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Desired closed-loop behaviours are often easier to describe in words than to encode in a scalar cost function. For example, a driver may want a vehicle to overtake earlier without making the manoeuvre too aggressive, while a drone operator may accept longer arrival times in exchange for smoother trajectories and more reliable settling. We present ACTA (Autonomous Controller Tuning Agent), a framework in which a human expresses such preferences in natural language and a coding agent based on a large language model translates them into modifications of the controller configuration. At each iteration, the agent proposes a candidate based on the operator's feedback and the record of previous experiments, which is then evaluated in closed loop and inspected by the operator, whose feedback guides subsequent modifications. When closed-loop performance can be measured by a scalar cost, ACTA supports quantitative tuning: the agent uses the cost to guide its proposals, while a predefined accepta

---

### [332] Understanding Complementarity Among Process Reward Models

**链接**: https://arxiv.org/abs/2612.19505
**作者**: Xungang Gu, Ming Liu, Gang Li, Hua Wang, He Zhang, Ruohua Xu
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Process reward models (PRMs) score intermediate steps of LLM reasoning, yet different designs are usually studied separately, leaving their relationships and potential gains from fusion unclear. We present a unified study of PRM complementarity and fusion: we organize the design space along four dimensions, instantiate nine representative PRMs on one frozen policy, and evaluate them on shared candidate pools for medical multiple-choice reasoning. The PRMs reach similar selection accuracy but behave differently in how they rank candidates, where they place their signal, and which aggregator they favor; they are complementary, erring on substantially different questions and each recovering many of the others' failures. To guide the design of complementary PRMs, we relate this error overlap to differences in supervision and scoring objectives, and find that it follows how the PRMs are constructed. We systematically compare learned and training-free fusion at the step and trajectory levels

---

### [333] Prompt Optimization for Decision Models

**链接**: https://arxiv.org/abs/2612.23206
**作者**: Benjamin Jacob Bodner
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decision models are LLM APIs that take a list of options, each a name and a short description, and return a probability for every option. With the model fixed, the option texts are what a user can change. We show how to adapt open prompt optimizers to this setting and what to expect from them. Each option description becomes its own optimizable field, the decision model becomes the metric, feedback names the chosen and the correct option, text rules are checked in code, and all methods share the same data, splits and decision-model budget. Under this setup we run six optimizers (MIPROv2, GEPA, TextGrad, Trace/OptoPrime, ReAPO and FAPO) on five intent and tool-selection datasets with 60 to 199 options, using Jev 1.14, and four more on Banking77. Writing one sentence per option gains +3.5 points over the bare names. On top of that, pooled over 5,035 held-out items, the optimizers add from +0.02 (MIPROv2, which edits only the instruction) to +5.3 points (ReAPO). The two agentic optimizers

---

### [334] Whadro: Weather-Uncertainty-Aware, Hotel-Anchored Dynamic Route Optimization for One-Day Tourist Itineraries

**链接**: https://arxiv.org/abs/2612.21082
**作者**: Santanam Wishal, Charlene Silver
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study one-day itinerary planning as a time-dependent orienteering problem with time windows that starts and ends at the traveler's hotel, includes an optional mid-day hotel break that resets fatigue, and takes weather uncertainty from ensemble forecast scenarios. Attraction scores are discounted by a weather-sensitivity factor and aggregated as a convex mix of expected value and lower-tail CVaR. We solve the problem with an adaptive large neighborhood search (ALNS) that includes a joint "attraction plus break" insertion move, and we add event-triggered replanning with a plan-stability penalty. We expose the planner to LLM agents through a typed tool layer and an MCP server. On 180 synthetic instances (15-60 candidate attractions, three weather regimes) WHADRO improves the objective by 20.7% over an identical ALNS that ignores weather, by 28.6% over the same planner without the hotel break, and by 12.3% over a genetic algorithm at n=60, with paired Wilcoxon p < 0.001. Against an exac

---

### [335] Plotscape: An Authoring Environment for Forming and Maintaining Logic in Branching Narratives

**链接**: https://arxiv.org/abs/2612.20069
**作者**: Zhenglei Liu, Jiaping Li, Huanchen Wang, Ruqi Sun, Wenjia Hua, Yuxin Ma
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Authors of branching narratives write content and encode, through variables and conditions, how choices shape later plots. As stories grow, these cross-path effects become hard to track. Existing tools support expressing such logic but offer little help forming it as intentions evolve. A formative study with seven experienced creators showed that authors often decide what an event changes before knowing how to encode it, and struggle to trace how local edits propagate. We present Plotscape, an authoring environment whose Unified Narrative Representation links narrative text and branch intent to variable writes and conditions. Authors can defer numerical values, inspect cross-path reachability after edits, and collaborate with an LLM grounded in that structure. In a within-subjects study (N=12) against a feature-ablated baseline, participants reported lower workload. Qualitative analysis also showed three limits. Reachability feedback did not replace narrative judgment, deferred values 

---

### [336] Similar but Not Asserted: RELEVER, a Benchmark for Relation Evidence Retrieval

**链接**: https://arxiv.org/abs/2612.19826
**作者**: Eyal Stolov, Yoav Goldberg, Oren Glickman
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> High-stakes applications demand retrieving textual evidence for specific relational facts rather than broad topical similarity. However, standard retrieval benchmarks focus on general semantic relevance, masking dense models' inability to filter out superficially similar distractors. To address this gap, we introduce RELEVER, a benchmark formalizing RELation EVidence Retrieval at scale. Instead of relying on broad semantic matching, systems must identify passages that explicitly assert a targeted relational fact between entities. RELEVER spans 1,100 queries over 1.08M English Wikipedia paragraphs, producing over 2.24M query-passage pairs annotated by a human-validated LLM judge. Evaluating 18 competitive retrievers and 10 rerankers reveals a severe performance ceiling, where the top retriever, ColBERTv2, achieves a Precision@R of only 0.245, while general retrieval leaderboards fail to predict task performance. Ultimately, RELEVER exposes a critical blind spot in current neural search 

---

### [337] OPTAgent: From Standalone Solvers to Deployment-Aware Solver Ecosystems

**链接**: https://arxiv.org/abs/2612.23020
**作者**: Hanyang Jiang, Changkun Guan, Miao Li, Danlin Li, Sikai Cheng, Pascal Van Hentenryck 等 (7 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Much of numerical optimization research develops and evaluates individual algorithms or solver components within fixed problem settings. As a result, continued advances in numerical optimization have steadily expanded the toolbox of potential solver methods, configurations, and complementary procedures. This has made it increasingly difficult to identify which method to use on a particular problem instance. Moreover, available computational resources add an important dimension to method selection and configuration, in particular when many problems must be solved in a limited amount of time using shared resources. To address this challenge, we introduce OPTAgent, an agentic policy-synthesis framework that leverages LLMs to construct method selection and configuration policies from a toolbox of optimization solvers. During offline discovery, an LLM proposes and searches a space of compact decision-tree policies that allocates a computational budget to method(s) and their configurations t

---

### [338] PreMortem: Predicting the Payoff of Agentic Code Changes

**链接**: https://arxiv.org/abs/2612.21234
**作者**: Shrey Pandit, Yang Li, Yiran Zhao, Jiayu Wang, Shafiq Joty
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comprising 448 changes proposed, planned, implemented, and evaluated by state-of-the-art agents across 62 tasks in performance engineering, machine learning, and GPU kernel optimization. We evaluate twelve LLM judges under pointwise, pairwise, and listwise protocols, with access to improvement ideas, implementation plans, or code diffs. Given plans, eleven judges perform above chance in pointwise prediction (within-task AUROC: 0.602-0.728). The two strongest outperform the agent's in-loop reviewer (0.609), which sees only ideas, but neither surpasses it when given the same information. Pairwise prediction proves harder: distinguishing gains from regressions yields accuracies of 0.608-0.649 with plans and up to 0.75

---

### [339] Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification

**链接**: https://arxiv.org/abs/2612.19209
**作者**: Jinyuan Liu, Zhicheng Zhao
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying LLM agents in evolving workflows relies on recursive self-improvement (RSI) of the agent harness---iteratively revising skill files (SKILL.md) and Python wrappers against a small operational suite ($D_{\mathrm{ev}}$) around frozen weights. While harness updates improve $D_{\mathrm{ev}}$, deployed agents frequently degrade under out-of-distribution traffic ($D_{\mathrm{ood}}$). Existing regularizers pair task-ID denylists with token-cost penalties, missing paraphrased entity/PII leaks while favoring verification-omitting heuristics that cut token usage. We show harness overfitting spans two regimes: (i) information-inefficient memorization (instance literals, narrow patches, branch bloat, high-churn edits), and (ii) information-compact spurious shortcuts (low-entropy edits omitting preconditions, policy confirmations, or test checks). We introduce a single-backbone two-stage verification cascade on one Qwen3-1.7B-Base model (3.52 GiB VRAM) requiring zero extra rollouts. Stage 

---

### [340] On-premises machine translation of Japanese medical lecture slides into English: a blinded comparison with cloud-based services and human translation

**链接**: https://arxiv.org/abs/2612.23587
**作者**: Feng Han, Atsushi Yoshida, Natsuki Sato, Emir Turkes, Hiroki Endo, Kohsuke Kudo
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: Translating medical lecture slides requires preserving meaning and layout. Cloud services raise concerns about external data transfer. We evaluated an on-premises pipeline for producing editable English drafts. Methods: Six Japanese medical lecture decks (298 slides) were translated using DeepL and a local pipeline combining a large language model, a course-specific glossary and rule-based layout repair. Human translations were available for five decks. Gemini and GPT were evaluated on 60 slides. Blinded raters assessed layout on 120 slides. For Local, DeepL and Human, adequacy and fluency were assessed on 60 segments and post-editing on 40 other segments. Results: Mean adequacy scores were 4.89, 4.70 and 4.74 out of 5, respectively (weighted kappa = 0.14). Mean fluency scores were 4.72, 4.63 and 4.73. The paired local-human fluency difference was -0.02 (95% CI -0.27 to 0.25). The editor revised 1/40, 7/40 and 10/40 segments, respectively. Glossary-term F1 scores were 0.81,

---

### [341] SIEVE: Scalable Interpretability & EValuation Engine

**链接**: https://arxiv.org/abs/2612.24307
**作者**: Jonathan F. Jao, Victoria R. Li, Yuxin Xie, Edward Sun, Nattaput Namchittai, Andrew Kyle Lampinen
**来源**: cs.LG cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don

---

### [342] Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift

**链接**: https://arxiv.org/abs/2612.23805
**作者**: Shivraj S. Bhatti, Harshal Nahane
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unlike software engineering, where code is ground truth and retries are free, industrial agents operate over long horizons where enterprise records silently drift out of sync with physical reality. We study how to pair an LLM agent with an exact optimization solver in a simulated aerospace certification plant where approvals lapse, labs drift, and parts share test articles. Offering the solver as an advisory tool while the agent keeps execution yields no gain over the unassisted model. Inverting control, so the agent states what it believes the records say and hands execution to the solver, raises mean performance by 16.0 points (58.5 to 74.5 out of 100), quintuples 3-run reliability (all three runs reach 70 on 10 of 24 episodes, against 2), and points the same way in two open-weight model families (+17.2 and +5.2). Counterfactual replays show that disciplined pre-reuse testing (+29.6 points) drives more of this gain than exact scheduling (+11.8). Checking the agent's stated facts agai

---

### [343] GeoCooker: Gain-Aware Recipe Search for Remote Sensing Vision Models

**链接**: https://arxiv.org/abs/2612.23801
**作者**: Jin Bai, Bingxian Wu, Zhounan Yu, Huiyao Zhang, Yidan Zhang, Tang Liu 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Improving Earth observation (EO) vision models requires deciding which model changes to test under a limited training budget. Aggregate scores can obscure failures specific to object scale, orientation, or observation conditions. We introduce GeoCooker, a framework for autonomous EO model development that searches over executable model recipes. An LLM-based Researcher uses EO diagnostics and research knowledge to propose targeted changes and predict their effects. A Critic reviews each proposal, and an independent scoring step assigns initial exploration priorities. Our gain-aware Monte Carlo tree search, EO-UCT, estimates branch values from model-quality gains measured through training and evaluation. It updates exploration priorities by comparing predicted effects with observed changes in EO diagnostics. EO-UCT revisits earlier model states and retains the best model evaluated within budget. GeoCooker improves average precision (AP$_{50:95}$) on HRSC2016 by 4.94 percentage points and

---

### [344] ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

**链接**: https://arxiv.org/abs/2612.21970
**作者**: Yichuan Wang, Zhifei Li, Fangzhou Zhao, Jiacheng Zhu, Shuhua Yu, Tianyu Liu 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent reads its rollouts and rewrites the task's instruction, environment, reference solution, and verifier. Yet doing this well online is hard: each rewrite must exercise a real skill, match the policy's ability, and stay correctly graded, without stalling training. ArtRL meets this with four designs: trace-guided rewriting adds scaffolding where attempts get stuck and real domain requirements where all pass; two-level task memory, spanning each task's history and results on other tasks, calibrates difficulty; decoupled verification has a se

---

### [345] How LLMs Distinguish Threats from Offers

**链接**: https://arxiv.org/abs/2612.20614
**作者**: Julia Karbing, Philip Torr, Lewis Hammond
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Threats and offers are fundamental to strategic interactions between agents. Competently navigating multi-agent settings requires the ability to distinguish between threats and offers and assess their strategic implications. With the prospect of LLM-based autonomous agents being deployed as representatives or advisers to humans in consequential domains, it is therefore important to understand how LLMs reason about threats and offers. In this paper, we propose a formal theory of threats and offers grounded in causal games, and use it to empirically investigate how current LLMs classify and reason about such proposals. We find that threat labels are strongly associated with recipient welfare judgements and respond substantially to stated welfare comparisons and strategic changes. These findings support partial consistency with our definition, alongside systematic divergences and substantial variation between LLMs. In our setting, co-player predictions are also generally accurate but ofte

---

### [346] An AI scientist for verifiable wireless communications research

**链接**: https://arxiv.org/abs/2612.23943
**作者**: Yuan Guo, Zixiang Ren, Xianghao Yu, Han Hu, Liang Hong, Jie Xu
**来源**: cs.AI eess.SP
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported nu

---

### [347] Why Use Rollouts Only Once? Encore: Efficient On-Policy Distillation with Anchored Rollout Reuse

**链接**: https://arxiv.org/abs/2612.20324
**作者**: Yu Fei, Simin Fan, Genglin Liu, Feng Yao, Jingbo Shang, Sameer Singh
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-policy distillation (OPD) is an effective way to transfer the capabilities of a large language model to a smaller one: the student model is trained on its own rollouts, with the teacher scoring every token. Existing OPD methods sample a fresh batch of rollouts for every update and use it only once. As a result, sampling and teacher scoring take most of the training time. Does a rollout have to be discarded \emph{only} after one update? We propose Encore, a drop-in speed-up for OPD that reuses each batch for several passes. Since each reused pass moves the student further from the rollouts it trains on, Encore clips the importance ratio between the current student and the one that sampled the batch, as in PPO, to keep the two close. Across OPD and several of its variants on two 1.7B students, Encore with 2 to 8 passes trains up to 4.4x faster and matches the accuracy of single-pass training on three math benchmarks. Simply repeating the standard update on the same batch overshoots in

---

### [348] A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems

**链接**: https://arxiv.org/abs/2612.21679
**作者**: Jonghan Lim, Shih-Jie Shih, Jiabao Zhao, Evan Watts, R\^omulo Meira-G\'oes, Ilya Kovalenko
**来源**: cs.MA
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent manufacturing systems, where software agents coordinate production tasks, offer flexibility by reassigning work among available resources. However, their recovery plans remain bounded by the actions defined in the plant model, even when resources have the capabilities needed for recovery. To address these challenges, we propose a neuro-symbolic framework that expands recovery options beyond the predefined plant model. The framework uses a large language model to propose recovery actions and verifies their safety and feasibility through symbolic validation. Case studies involving four unexpected disruptions showed that resource capabilities can be used in new ways to restore a path to nominal production. The framew

---

### [349] Documented False Conductors as Negative Labels for Copper Prospect Ranking in Massive Sulfide Exploration

**链接**: https://arxiv.org/abs/2612.19646
**作者**: Arya Kimiaghalam, Mohammad Parsa, Andrei Swidinsky
**来源**: physics.geo-ph cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce a drillhole-centred, geophysically informed formulation for the exploration of massive sulfide mineralization in which conventional assay-based positive prospectivity labels are contrasted with geologically characterized false-conductor negative labels. Non-target conductive materials, such as graphitic horizons, can produce electromagnetic anomalies resembling those associated with mineralization. Our task is to incorporate these geologically characterized false conductors as negative training labels for the purpose of copper prospectivity ranking. We utilize a large language model-assisted workflow that converts historical mineral assessment reports into traceable drillhole labels, including geologically verified false conductors such as graphitic horizons, and links them to local airborne electromagnetic and magnetic raster neighbourhoods. Therefore, the resulting classifier operates on a geophysically informed prospectivity problem involving contrasting geological dril

---

### [350] RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement

**链接**: https://arxiv.org/abs/2612.22670
**作者**: Zhengyan Shi, Yixuan Su, Anqing Zheng, Billy Porter, Jeonghye Kim, Yao Lu 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a critical bottleneck. Left unchecked, flawed environments distort evaluation signals and corrupt RL training rewards, misdirecting self-improvement. We introduce RSI-Audit to measure autonomous auditing of benchmarks and training environments, curating 40 long-horizon software engineering environments where grader rejections can be verified by code execution and an LLM agent is tasked with outputting the exact set of unfair tests: tests that pass under one reference solution yet falsely reject other valid solutions with zero reward. Every unfair-test label is backed by a concrete valid solution that satisfies the prompt, codebase, and domain conventions yet fails the test, without relying on LLM-judge prompts or

---

### [351] An Approach to Quantifying the Impact of Artificial Intelligence on the Sciences: Perspectives from Biomedicine

**链接**: https://arxiv.org/abs/2612.23016
**作者**: Francis Simpatico and Ashia Livaudais
**来源**: cs.CY cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine learning (ML) is ubiquitous in biomedical science, yet prior evidence on its implementation relies almost entirely on manual systematic reviews that do not scale beyond a few hundred papers. We present a literature-scale audit using an LLM-based pipeline to screen 27,200 open-access biomedical papers from OpenAlex---11,736 classified as using ML---against failure modes from published leakage taxonomies. The pipeline incorporates a frequency-matched non-ML comparison arm, cross-model-family validation of classification labels, blind human review of a stratified validation set, and a sandboxed execution audit following every code-availability claim in the cohort to its source. Of 2,056 papers claiming available code, 640 (31\%) still resolve, 18 release code matching the paper's methods, and exactly one builds and executes in an isolated sandbox. Even that single paper leaves its headline result unverifiable because the released code omits the producing analysis. Yet ML papers ac

---

### [352] GLaD: Global Latent Diffusion for Flexible Reasoning

**链接**: https://arxiv.org/abs/2612.20502
**作者**: Anika Misra, David Jurgens
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long chain-of-thought reasoning improves LLM performance but requires slow, expensive inference, since tokens are generated one-by-one. Furthermore, autoregressive methods impose sequential generation on reasoning tasks that need not follow a linear order. Recent latent diffusion methods explore reasoning in a continuous space, but reasoning steps are still generated sequentially. We propose GLaD (Global Latent Diffusion), which learns to compress entire reasoning chains of up to 5,000 tokens into a small number of latent blocks (2 to 14), and then generate these latent representations in parallel with a diffusion model. GLaD also incorporates hierarchical configurations, inspired by top-down, coarse-to-fine reasoning. On Llama-3.1-8B, GLaD demonstrates not only estimated inference speedups of up to 165x, but also improved reasoning performance on most configurations compared to an autoregressive chain-of-thought baseline. These results demonstrate the potential of global latent diffus

---

### [353] Automating Combinatorial Optimization Knowledge Transfer with LLMs

**链接**: https://arxiv.org/abs/2612.21047
**作者**: Ni Zhang, Yining Ma, Han Zheng, Cathy Wu, Zhiguang Cao
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Developing combinatorial optimization algorithms is time-consuming and labor-intensive. While recent LLM-based methods enable automated algorithm design, they often overlook the transferable knowledge encoded in mature solvers. In this paper, we study Automated Knowledge Transfer (AutoKT), which asks: to what extent can LLMs automate knowledge transfer from a source solver to a target problem? To this end, we formalize the algorithmic knowledge space and transfer process, defining a comprehensive evaluation protocol across three tiers: same-domain, cross-domain, and new-domain transfer. We then develop a three-stage agentic framework: a local migration stage that incrementally constructs a scaffold from localized source knowledge, a global migration stage that coordinates the transferred knowledge, and a validation stage to ensure correctness. Extensive experiments demonstrate AutoKT's effectiveness across all three tiers, outperforming both strong domain heuristics and general-purpose

---

### [354] ReScope-H: Breakpoint-Driven Minimal-Disruption Plan Repair for Heterogeneous Multi-Robot Collaboration

**链接**: https://arxiv.org/abs/2612.23704
**作者**: Qinglin Li, Xianqiang Zhu, Xueqin Huang, Yuechao Zang, Cheng Zhu, Sheng Zhang 等 (7 人)
**来源**: cs.RO cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Heterogeneous multi-robot teams frequently fail during long-horizon execution when local physical disturbances, such as partially closed doors, blocked single-lane corridors, or posture-dependent clearance violations, break nominal plan preconditions. Static symbolic planners ignore how doorway geometry and arm posture jointly govern traversability, whereas unconstrained LLM planners lack explicit impact boundaries and often resort to costly global replanning or prolonged trial-and-error after minor faults. We present ReScope-H, a breakpoint-driven plan repair framework that separates deterministic impact bounding from bounded LLM patch generation. ReScope-H couples symbolic preconditions with posture-dependent geometric feasibility and distinguishes confirmed failures from unverified states through bounded active observation. Once a breakpoint is confirmed, it uses the plan dependency graph to bound the causal side effects of both the failure and candidate patches, escalating from loc

---

### [355] Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.23699
**作者**: Rui Guo, Xiandong Zhao, Tiantian Han, Lu Tian
**来源**: cs.LG cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution. Despite the computational benefits of eliminating sequential drafting, the resulting one-pass design creates two structural challenges: the drafter must gather rich target context at once without excessive capture and aggregation overhead, and differentiate all mask slots without iterative feedback. In response, we present DFusion, a plug-and-play architecture that co-designs training and serving to address both bottlenecks. SSM (Sparsity-driven Source Mixing) enriches target-feature conditioning and learns sparse source mixtures, which are accumulated directly in the target forward pass to reduce serving overhead. SlotMix introduces signed per-channel slot operators at residual boundaries, enabling efficient differentiation of draft slots. In addition, DFusion can be smoot

---

### [356] Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?

**链接**: https://arxiv.org/abs/2612.20577
**作者**: Qiaohong Zhang, Jialong Chen, Zhihai Hu, Chuan Chen
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent debate (MAD) is considered a promising inference-time approach for improving large language model reasoning. Yet it remains unclear whether its gains arise from agent debate or merely from independent sampling. We systematically diagnose standard MAD across six datasets and seven model families, covering instruction-tuned and reasoning models. Our analysis shows that MAD's effectiveness is highly conditional. Reasoning models generally outperform the initial majority vote baseline after debate, whereas instruction-tuned models often perform worse. Additional debate rounds increase consensus without reliably improving accuracy. At the sample level, debate corrects some initially incorrect decisions but also overturns some initially correct ones. To explain these observations, we develop a verification-aware belief-evolution framework based on the Dirichlet-Compound-Multinomial distribution. The framework decomposes debate-induced belief change into social aggregation, correc

---

### [357] CircuitPERTURB: certifying circuit claims in LLMs beyond their prompt set

**链接**: https://arxiv.org/abs/2612.20402
**作者**: Lang Liu, Minghui Lu, Xin Heng
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mechanistic interpretability explains LLM behavior through circuit claims, such as ``attention head 9.9 matters more than head 10.0''. Existing techniques give each component one importance score, measured on one prompt set. Yet on an LLM's real traffic, a different component can matter more. CircuitPERTURB checks a claim on every traffic mix the request logs allow. It certifies the claim, or abstains and names what to log next. With perturbation theory from quantum physics, it predicts how the pairing of clean and corrupted prompts changes a component's importance. At 7 billion parameters, its median error is 0.2--3%. We run 19 studies on dense and mixture-of-experts LLMs and vision transformers, with random, adversarial and real ChatGPT task mixes. On random and single-task mixes, activation and attribution patching name the wrong component in 16--75% of cases. Overall, CircuitPERTURB answers 87% of checkable cases, and only 0.3% are wrong.

---

### [358] LLMs can discover symbolic features by looking at the weights of trained neural networks

**链接**: https://arxiv.org/abs/2612.24624
**作者**: Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos
**来源**: cs.LG cs.AI cs.SC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial neural networks can learn meaningful scientific concepts when trained on scientific data. However, these concepts are encoded in millions of weights that are unreadable through the eyes of humans. In this work, we investigate whether large language models (LLMs) can retrieve such concepts from the weights of trained networks in the form of human-understandable symbolic features. We use GPT~6.1 sol ultra to examine the weights of eight supervised classifiers and twelve unsupervised scalar embedding models, and compare its interpretations with those obtained by human symbolic-gradient analyses. Given only the weights and activation functions between hidden layers, the LLM reconstructs the networks and recovers quantities including classifier decision boundaries, symmetry invariants and conserved quantities. The LLM struggles in cases where the network is trained on data with ambiguous ground truths and when multiple features interplay within the trained neural networks. Our re

---

### [359] Where Does Multi-Agent Help? Ceiling Effects, Verified Repair, and a Safety-Refusal Confound

**链接**: https://arxiv.org/abs/2612.19414
**作者**: Mayukh Debnath, Manan Roy Choudhury
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent LLM planning pipelines are often evaluated on benchmarks that a single strong model already solves perfectly, making claims about the benefits of debate, verification, and repair difficult to test. We introduce AJuG, a three-component blocks-world planning pipeline: Adda (multi-persona debate), Guru (solver-grounded verification), and Juggad (LLM-proposed, solver-verified constraint repair). We evaluate it on a hardened nine-task benchmark designed to expose performance differences. Across 10 trials per task, debate, with or without verification, provides no measurable benefit over a single LLM call in plan-or-infeasibility classification, even under compound constraints, adversarial preambles, and resource shortages. All four variants achieve identical results: 30/30 feasible instances solved and 60/60 infeasible instances identified. The main performance gain comes from verified constraint repair: Juggad finds solver-verified fixes for all 60 infeasible instances, includi

---

### [360] Consolidating Specialized Drafters for Multi-Domain Speculative Decoding

**链接**: https://arxiv.org/abs/2612.19412
**作者**: HamidReza Imani, Ali Suvizi, Rasool Sharifi, Tarek El-Ghazawi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In speculative decoding (SD), draft model accuracy has been a primary determinant of end-to-end autoregressive LLM generation performance. However, training a centralized, general-purpose drafter may not be feasible for inference providers due to service-level agreement constraints and data privacy concerns. Consequently, individual entities train and provide specialized drafters tailored to their respective workload domains. The coexistence of multiple specialized drafters within a shared inference environment introduces hardware efficiency challenges, as their sequential execution increases the latency of the generation pipeline. To address these challenges, we propose a framework that leverages model merging to consolidate multiple domain-specific drafters into unified proxies representing different combinations of workload domains. This framework enables inference providers to co-schedule requests from different domains within a single draft generation pass, potentially at the expe

---

### [361] A BIT-TOKEN Theory of Artificial Intelligence

**链接**: https://arxiv.org/abs/2612.19100
**作者**: Bo Bai
**来源**: cs.IT cs.AI math.IT
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite the successes of LLMs, the prevailing paradigm sustains itself only by ever-escalating expenditures of compute and data. This monograph advances a BIT-TOKEN Theory structured as Weaver's three levels crossed with Shannon and Kolmogorov axes. Level A reviews Classical Information Theory and its Kolmogorov dual, where the atom is the BIT and the task is to recover it. Level B opens the LLM black box with Semantic Information Theory, where the atom becomes the TOKEN and the task is to predict it. Tokens are semantic vectors on which the Transformer is a non-linear vector autoregression for next-token prediction (NTP) (B.0); directed information yields an NTP-Granger thesis, whose cost dual, token complexity, floors inference (B.1); the Attention-FFN split is optimal via the sequential information bottleneck (IB) and Fisher-Rao geometry (B.2); Attention is a first-order optimal IB encoder via Hirschfeld-Gebelein-Renyi modal decomposition and maximum entropy (B.3.1), and the FFN an 

---

### [362] PostScore: Measuring Incident Postmortem Quality and Its Relationship to Future Incident Rates

**链接**: https://arxiv.org/abs/2612.21360
**作者**: Luan Pham, Minghua Ma, Chetan Bansal, Saravan Rajmohan, Yingnong Dang, Dongmei Zhang 等 (7 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Postmortems are the artifacts through which teams learn from failures, yet no framework exists for assessing their quality. On a decade of incident records at Microsoft, we find that the learning content migrates across postmortem fields, and a completed field merely indicates that text was entered, not that the analysis is sound, so any proxy keyed to fields tracks authoring convention rather than analysis quality. We propose PostScore, a quality assessment framework for incident postmortem data. PostScore applies a thirteen-dimension anchored rubric under the FACT pillars (Facts, Analysis, Clarity, Transfer), scoring each dimension in an independent judge call under a three-valued sufficiency gate, and reduces the per-dimension scores to a quality composite. Across three LLM judge families, the PostScore composite is stable (Pearson $r \geq 0.85$) and 7 of 13 dimensions reach good agreement. PostScore cites evidence consistent with a human-curated dataset and resists the order and le

---

### [363] Borrowing Another Model's Eyes: Zero-Shot Cross-Modal Transfer to Text-Only LLMs

**链接**: https://arxiv.org/abs/2612.22508
**作者**: Adrian Catalan
**来源**: cs.LG cs.CL cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Even when two language models are trained separately, their internal states can still line up. This can be achieved by using a simple linear map: letting one model use another model's hidden states to recall facts without any training (Plato's Key). Until now, this has only been tested on English text. In this work, we ask a simpler question: can a text-only LLM answer a question about an image it never saw, using hidden states from a vision-language model (VLM) of another family? Using one rotation and one scale factor fit only on 825 text facts, we pair two open VLMs with three frozen text-only models. When testing, the VLM sees a photo of a country flag or a landmark with no name in the prompt, and we drop its rotated visual vector into the blind LLM. Selecting the donor layer on 59 validation images, this text-only zero-shot map reaches 39.0% Top-1 accuracy out of 50 choices on 59 unseen test images in Gemma-2-9B-it, plus an exploratory peak of 30.5% in Llama-3.1-8B-Instruct, while

---

### [364] SuiChat-CN: A Chinese Dataset for Suicide Risk Assessment in Public Telegram Group Chats

**链接**: https://arxiv.org/abs/2612.20388
**作者**: Qing Xia and Jiaqi Zhu and Mingxuan Li and Yanrong Chen
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mental health issues, particularly suicide, remain a major global public health challenge, causing about 720,000 deaths annually and making effective risk detection urgently needed. While prior work has focused on social media posts, suicide-related discussions are increasingly moving to Telegram group chats, where fragmented and multi-party conversations render monitoring difficult. Chinese, one of the world's most widely used languages, also lacks a dedicated group-chat resource for this task. To fill this gap, we develop SuiChat-CN, a Chinese dataset for suicide risk assessment with 7,032 chat segments across five risk levels. We collect public Chinese suicide-related group chats, extract and validate signal words, construct segments through bidirectional context expansion, and annotate each segment through a human-LLM collaborative process. Based on SuiChat-CN, we analyze the characteristics of signal words and evaluate both PLMs and LLMs. Experimental results show that fine-tuned 

---

### [365] Anchor-Segment Consolidation for Token-Efficient Omni-Model Video Understanding

**链接**: https://arxiv.org/abs/2612.19628
**作者**: Han Wang, Hao Wu, Yajie Chai, Fan Yang, Yipu Wang, Lifeng Chen 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video content is highly redundant over time, yet existing Omni models encode frames uniformly, causing visual and audio token sequences to grow linearly with video length. This burdens the language-model context window and, in long-video inference, incurs substantial ViT latency that can even exceed LLM latency, a cost that post-encoding token compression cannot reduce. Inspired by the neurobiological mechanism of event segmentation in the human brain, we propose Anchor-Segment Consolidation (ASC), a multimodal token compression framework built on anchor identification, structured segmentation, and within-segment consolidation. For video, we instantiate ASC as ASC-ViT, which moves patch-level pruning before the ViT forward pass: non-anchor frames are pruned by our proposed Integrate-and-Trigger Pruning (ITP), and their retained tokens share segment-wide bidirectional attention with fully preserved anchors to access global context. The resulting ViT is trained separately through distill

---

### [366] SORCERER: A Systematic Methodology For Deriving Contextual Legal Requirements

**链接**: https://arxiv.org/abs/2612.20907
**作者**: Sophia Jit, Nima Eshraghi, Wenxuan Liu, Mehul Soni, Hossam Amer, Takatoshi Lee 等 (10 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI agents increasingly support users in everyday tasks with legal implications, such as tax filing and estate planning, there is a growing need to capture legal requirements that apply to users' specific circumstances. Existing work on legal requirements engineering has focused primarily on statutory law, such as the GDPR. Case law remains comparatively underexplored, in part because judicial decisions are difficult to operationalize as requirements. Yet case law is where general legal principles are applied to specific factual contexts, and it can therefore inform which requirements apply to a particular user and situation. To address this gap, we propose SORCERER, a systematic methodology for deriving contextual legal requirements from case law in common-law jurisdictions. SORCERER combines precedent-aware case selection, expert annotation grounded in case-briefing practice, and LLM-assisted extraction of legal issues, rules, and the material facts to which courts applied them. It

---

### [367] RuqLM: What Scales in a Small Arabic Language Model? Surface Form and Lexical Diversity Saturate, Entity Persistence Scales

**链接**: https://arxiv.org/abs/2612.19103
**作者**: Ruqiya Bin Safi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> TinyStories showed that English language models of a few million parameters generate fluent stories and, under GPT-4 grading, that local grammar plateaus earlier than narrative consistency. Whether that order holds in Arabic is less clear: clitic attachment, gender agreement, and positional orthography make even the surface string costly to form, while 1-5 LLM-judge rubrics hit a ceiling on short synthetic stories. We train five Arabic Transformer language models from scratch across a 40x parameter range (0.74M to 29.89M) on a fixed 76.8M-token budget (six epochs over 50,003 synthetic Modern Standard Arabic stories), retrain all five models from a second random seed, and compare against a token-level 5-gram baseline and a high-learning-rate 0.74M control. On 50 human-rated corpus stories, a 70B LLM judge assigns 5.00 +/- 0.00 on grammar and consistency ($\rho = 0.000$) while inflating creativity by +1.48 points. We therefore measure scaling directly with deterministic rules on two axes

---

### [368] Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation

**链接**: https://arxiv.org/abs/2612.19667
**作者**: Denghui Geng, Hongru Hou, Tiehua Mei, Jinhui Huang, Hengrui Chen, Ao Xu 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Proactive recommendation aims to guide users beyond their existing preferences and cultivate interest in target items. Existing approaches typically achieve this goal through sequences of intermediate item recommendations that progressively bridge users' current preferences to target items. However, such item-centric guidance requires repeated interactions and offers limited flexibility in shaping personalized guidance. We therefore introduce a new paradigm for proactive recommendation that guides users toward target items through a single personalized narrative, termed Narrative-Guided Interest Elicitation (NGIE). However, direct LLM generation often produces repetitive preference justifications or static item descriptions, failing to effectively stimulate further exploration. To address this challenge, NGIE introduces a narrative-guidance harness that enhances LLMs' persuasive effectiveness along three complementary dimensions. Preference-grounded content selection establishes connec

---

### [369] TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents

**链接**: https://arxiv.org/abs/2612.23755
**作者**: Dingjie Song, Yutong Dai, Kai Mei, Lichao Sun, Zeyuan Chen, Ran Xu
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly used to solve tasks in terminal environments, yet they still make frequent mistakes. These failures are a valuable learning signal, because the same kinds of errors, such as declaring success without checking the output, recur across otherwise unrelated tasks. Prior work uses such failures as feedback at inference time, fine-tunes on corrected trajectories, or synthesizes new tasks around the capability that failed. However, none of them makes the agent revisit the situation in which it erred and learn to act correctly there. We introduce TraceGym, a fully automated pipeline that turns an agent's failures into executable training environments, each placing the agent back in a situation where it made a wrong decision so that it can learn the right one. It has three stages. Failure diagnosis distills the agent's errors into failure contracts, reusable specifications of a wrong decision and its correct alternative. Environment synthesis recreates each contract 

---

### [370] Preprint Open AIRun: A Production Framework for Failure-Driven MCP Tool Evolution

**链接**: https://arxiv.org/abs/2612.21382
**作者**: Abhijeet Apsunde, Prasad Wali, Paul Son, Sai Charan Malipeddy
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AIRun is a production data-access server exposing observability capabilities for eBay's messaging infrastructure through the Model Context Protocol (MCP), used by an existing LLM-based incident investigation agent operated by on-call engineers. We report six months of production experience building and operating AIRun. Deployment exposed recurring agent-specific failure modes less visible in conventional human-facing API workflows: agents omitted critical query constraints, misinterpreted ambiguous schema descriptions, and failed silently on timeout. In response, we evolved AIRun through a reusable engineering loop - instrument, observe, diagnose, remediate, verify - repeated as new failures surface, applied as five deployment milestones: instrument tool use for agent visibility, catalog recurring failures by root cause, evolve tool descriptions with anti-pattern examples, introduce asynchronous execution for long-running queries, and reduce token overhead as the tool suite grows. The 

---

### [371] CoKV: Accelerating Multi-Agent Serving with KV Page Ownership

**链接**: https://arxiv.org/abs/2612.23532
**作者**: Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao, Arvind Krishnamurthy
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are a fast-growing LLM serving workload. Each agent repeatedly invokes model calls over an accumulating context reusing much of the KVCache state. Serving instances typically scale throughput through data-parallel attention. However, each data-parallel rank manages private KVCache, making KVCache access expensive and non-uniform: prefix loading from host memory or storage to GPU memory is limited to a single PCIe link, and cross-rank loading often leads to cache misses and goes through a slower memory tier. With all ranks executing in lockstep, KVCache loading delays stall the whole instance and force the scheduler to trade cache affinity against computation load balance. We present CoKV, cooperative KVCache, in which all data-parallel ranks of a serving instance jointly manage the KVCache. It decouples prefix directory lookup from page storage: every rank maintains the consistent prefix directory, while each KV page is assigned one owner that stores it across memory tier

---

### [372] Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding

**链接**: https://arxiv.org/abs/2612.20811
**作者**: Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik
**来源**: cs.LG cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-Agent Pathfinding (MAPF) is a fundamental coordination problem in which multiple agents must navigate to individual goals without collisions. Learning-based solvers shift much of the computation from online planning to offline training by learning decentralized policies from expert trajectories, and large-scale imitation learning has produced increasingly capable MAPF models. However, predefined scenario families can leave some coordination problems underrepresented in the training data. When those problems arise on unfamiliar maps, the learned policy may struggle to guide all agents to their goals. To expose agents to a wider range of coordination problems during training, we introduce Evo-MAPF, an LLM-guided evolutionary framework that synthesizes executable code for procedural MAPF scenario generators. The performance gap between the policy and the expert guides fine-tuning allocation, and validation sum-of-costs reduction scores adapted generators and governs policy updates. 

---

### [373] Note to Self: Grounded Entity Memory for Conversational ASR

**链接**: https://arxiv.org/abs/2612.23471
**作者**: Shanil Puri, Woojeong Jin, Yashish M. Siriwardena, Cindy Tseng, Jayadev Billa, Tanmay Laud 等 (9 人)
**来源**: cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human listeners adapt to a conversation's recurring vocabulary as a call unfolds; ASR systems do not. Conversational ASR is open-world: useful entities are unknown in advance and new ones emerge mid-call. Existing text biasing assumes a pre-specified vocabulary or trusted history within a bounded window, while feeding back a recognizer's own transcripts propagates errors and degrades recognition. We introduce open-vocabulary hypothesis-written memory (HWM), a grounded entity store in the shared text-audio embedding space of a frozen speech-LLM recognizer. HWM writes entities from its own ASR hypotheses as soft tokens; a lightweight retrieval head queries the store with projected audio and injects matching entries to guide decoding. No preknown vocabulary or ground truth is needed, and one mechanism serves both batch and chunk-streaming inference. Because retrieval is keyed by sound, memory adapts the frozen recognizer to the call's vocabulary, with acoustic queries offering suggestive 

---

### [374] Do AI Reviewers Ask for More? Experiment Requests and Reviewer Follow-Up in Peer Review

**链接**: https://arxiv.org/abs/2612.23720
**作者**: Zijun Zhang, Yupei Yang, Yifan Ma, Shikui Tu
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reviews generated by large language models (LLMs) are increasingly common: a detector labels about one fifth of reviews at the International Conference on Learning Representations (ICLR) 2026 as fully AI-generated. Experiment requests are a review's costliest demand on authors, yet few studies have measured both how many experiments AI-generated reviews request and how reviewers respond once authors run them. We pair AI-generated and human-written reviews of the same paper from ICLR 2024 to 2026. An LLM extracts each experiment request and labels the authors' response; human annotators validate samples. Across 3,000 review pairs from 2026, AI-generated reviews made 1.12 more new-experiment requests per review than human-written reviews. Among AI-edited reviews, only heavily edited ones differed significantly. Four LLMs reviewing some of these papers on their own also made more requests, even under a length limit. In 2026, authors ran more experiments for AI-generated reviews, yet these

---

### [375] State Tracking and Decision Reliability in Small Language Models: Evidence from Multi-Turn Graph Tasks

**链接**: https://arxiv.org/abs/2612.21021
**作者**: Apurbo Banik Turjo, Sushmita Paul, Chowdhury Mohammad Rakin Haider
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Small language models (SLMs) can choose a valid next action yet lose track of the work that remains. We study whether task state is better maintained across turns by the environment, through reminders written as prose or as structured fields, or by the model itself, through memory it writes. We also vary which earlier dialogue and reminders the model can still see. Across 96,000 multi-turn breadth-first search (BFS) and depth-first search (DFS) episodes with four SLMs, what the reminder contains matters more than its format. For example, supplying the BFS queue raises completion from 24.5% to 87.8%, and supplying the DFS stack raises it from 46.9% to 79.2%. Once the queue or stack is supplied, earlier reminders help three models backtrack in DFS, but lead the fourth to stop reasoning and abandon the BFS queue. Model-written memory is almost always well-formed, yet DFS correctness falls from 60.9% to 18.7% when that memory must replace the dialogue. Traces, rated by an LLM judge and che

---

### [376] NL2KS: Generating Kripke Structures from Natural Language

**链接**: https://arxiv.org/abs/2612.24695
**作者**: Andrea Capone, Angelo Ciaramella, Francesco Noviello, Vadim Malvone, Aniello Murano
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Model checking can verify a system only against a formal model of it, and besides state explosion a second obstacle comes earlier: writing that model from an informal description is still a manual, error-prone step. We study whether large language models (LLMs) can take over this step, and how to measure it exactly: a model checker cannot tell whether a model is the one a text describes, but bisimulation with a reference model can. We introduce NL2KS, a benchmark of 3{000 explicit descriptions paired with Kripke structures from five domains, with 2 to 28 states and six difficulty levels, correct by construction and automatically checked against the text. LLMs answer in a canonical text that a deterministic parser turns into a Kripke structure, compared with the ground truth by bisimulation up to the renaming of propositions, with no human or LLM judge. On two domains unseen in training and with few-shot prompts, a 9B model fine-tuned with QLoRA reaches 92.4% bisimilar answers, against 

---

### [377] Reverse-Verify-then-Forward: Building Optimal Synthetic Data for Training Small Language Models on Incremental Clinical Note Generation

**链接**: https://arxiv.org/abs/2612.24101
**作者**: Tathagata Raha, Clement Christophe, Praveenkumar Kanithi, Ronnie Rajan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training a small language model for incremental clinical note generation requires intermediate document states: partial notes reflecting what should be documented after each segment of a conversation. These do not exist in any standard dataset. We treat their generation as a pipeline engineering problem. Using five frontier language models as both generators and evaluators, we work through each design decision: which model writes the best initial notes, whether intermediates should be built forward from scratch or peeled back from the complete note, which model verifies most reliably, and how to filter for quality. This required nearly 20,000 LLM-as-judge assessments across 2,000 clinical conversations and four note templates. We validate each decision by fine-tuning a 0.6B-parameter model on the resulting synthetic data. A judge reliability analysis adapted from the Cross-Examination Framework identifies the most calibrated evaluator for driving pipeline choices. Full-scale validation

---

### [378] Interpretability (Propositional and Mechanistic) Needs Behavior

**链接**: https://arxiv.org/abs/2612.22864
**作者**: Daniel C. Friedman and Eamon Duede
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLMs become more capable, researchers have turned to ``under-the-hood'' methods, using mechanistic interpretability techniques to test whether LLMs learn and maintain internal representations that function as beliefs, desires, or intentions. We argue that, as currently practiced, attitude attributions drawn from these methods rest on insevere tests. By probing LLM representations in isolation, they remain insensitive to the ecological contexts in which such states are actually deployed, and so pass candidate representations through tests which rival hypotheses (e.g., acceptance rather than belief, trained disposition rather than desire, Plan B reasoning rather than commitment-failure) would pass equally well. What restores severity is systematic manipulation of the context in which the system is deployed and its behavior observed. Drawing inspiration from an influential critique in neuroscience, we propose what we call ``ecologically sensitive behavioral analysis'' (ESBA). Rather th

---

### [379] CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops

**链接**: https://arxiv.org/abs/2612.19911
**作者**: Sghir Abderrahman, Anouar Imel, Fuad Al-Yarimi, Muhammad Uzair, Muhammad Adil, Ali Khan 等 (7 人)
**来源**: cs.LG cs.AR cs.CL cs.PF
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Consumer laptops can now keep a small and a large language model resident on one GPU, but answering every request with the large model costs 4.6 times more energy. Routers that pick the model from the prompt barely help: across five benchmarks they gain less than 0.6 points over random routing, because for two models of the same family the prompt says little about which model is needed. We present CG-DIS, a confidence-gated dynamic inference system that lets the small model answer first and escalates only when its probability for its own answer falls below a calibrated gate, with no router model and no extra memory. We prove that at a fixed escalation budget only the ranking of the gate signal matters, give a two-measurement energy model that predicts the measured saving to within one point, and replace brittle temperature thresholds with a battery- and thermal-aware controller with hysteresis. In a prospective test on an RTX 5060 laptop with Qwen2.5-1.5B and -7B, on 4,000 questions un

---

### [380] AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science

**链接**: https://arxiv.org/abs/2612.19557
**作者**: Bin Shao, Xinyue Zhang, Huan Li, Wenchuang Yuan, Peixuan Liu, Zhiyang Liu 等 (7 人)
**来源**: cs.AI cond-mat.mtrl-sci
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and check input files, manage cluster jobs, and analyze results. Researchers can use these tools individually or combine them in an end-to-end workflow. Currently, AIMS-Matter supports foundational electronic-structure calculations alongside three active research domains---catalysis, defects, and lattice dynamics. We illustrate these workflows with three examples: band-structure calculations for bulk silicon, hydrogen adsorption on Pt(111), and calculations of silicon phonons and lattice thermal conductivity. AIMS-Matter automates routine setup, execution, and analysis while allowing researchers to specify the physical model and trace reported results back to the underlying calculations. By connecting reusable tools 

---

### [381] Mining Sparse Intent Prototypes from Desktop Activity for Proactive Agent Intervention

**链接**: https://arxiv.org/abs/2612.21785
**作者**: Tingyu Cao, Yuanbo Tang, Yan Tang, Keer Hu, Huaze Tang, Yang Li
**来源**: cs.AI cs.HC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most LLM agents remain reactive: they act only after an explicit instruction. A proactive agent must instead decide, before the user asks, both when to intervene (When-to-Assist) and what help to provide (What-to-Assist), and a mistimed intervention is itself disruptive. Existing methods reason directly from screen text, application histories, or retrieved episodes, and lack a situational representation that serves prediction and auditing at once. We introduce Simplex Info-Max Prototype Learning (SIMPL), a dictionary learner that represents desktop context as a normalized mixture over a few nameable intent prototypes: recurring situations organized around a goal that persists over a short activity history. Prototype structure and names are learnable from unlabeled activity; given a labeled training fold, we attach per-prototype help rates and intent distributions, and may shape the dictionary with an optional When-label term. On ProAgentBench, the default lambda_cal=0.3 configuration i

---

### [382] Watermarking Post-Trained Language Models on the Entropy Frontier

**链接**: https://arxiv.org/abs/2612.22262
**作者**: Zheng Gao, Xiaoyu Li, Feng Xu, Xun Li, Jiaojiao Jiang, Yulei Sui 等 (7 人)
**来源**: cs.LG cs.CR cs.IT math.IT
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Distortion-free watermarks such as SynthID-Text certify LLM provenance without altering output distributions, yet their power is bounded by next-token entropy---severely compressed by preference and reasoning post-training. Existing fixes force costly trade-offs: temperature scaling erodes reasoning, green-list bias breaks distortion-freeness and falters on sharp logits, and reward-model search slows serving by $7\times$--$11\times$. We show most post-training watermark loss is an avoidable artifact of KL-regularized alignment, which suppresses low-reward tokens yet preserves pretraining skew among equally good phrasings. Characterizing the contextual entropy frontier---maximum token entropy at target reward within a reference KL budget---collapses millions of probabilities via convex duality to two scalars decoupling prior flattening from reward enforcement, giving a square-root capacity surge at minimal extra KL. Splitting shortfall into outer policy and inner coupling gaps shows tou

---

### [383] From Retrieval to Prompt Construction: Diagnosing Information Loss in Single-Pass Bug Fixing

**链接**: https://arxiv.org/abs/2612.21797
**作者**: Asma Ben Ali (LaBRI), Romain Robbes (LaBRI), Thomas Degueule (LaBRI)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Repository-level bug fixing aims to generate a correct patch within the context of a specified repository. Unlike existing agentic systems that issue tens of LLM calls per instance, single-pass bug fixing retrieves code context once, invokes the model once, and emits one patch, which can be much cheaper. Effective single-pass approaches need the right context: we present a diagnostic study of retrieval design for single-pass LLM-based bug fixing. We use this diagnostic to evaluate a single-pass approach that leverages static analysis and ranking to retrieve code entities. Finally, we evaluate our single-pass approach on SWE-bench Verified, with promising early results.

---

### [384] What Did the MLLM Hear? Token-Level Spectro-Temporal Grounding for Audio MLLM Explainability

**链接**: https://arxiv.org/abs/2609.12663
**作者**: Lucia Cascone, Valeria Fraenza, Michele Nappi, Fabio Narducci, Benedetto Simone
**来源**: cs.SD cs.CV cs.LG
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [385] Understanding Active Perception in MLLM-Based Robot Policies

**链接**: https://arxiv.org/abs/2612.20083
**作者**: Sohyun An, Tong Xie, Cho-Jui Hsieh
**来源**: cs.RO cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose multimodal large language models (MLLMs) have emerged as promising robot policies, yet their ability to perform reliable robotic manipulation remains limited. Despite evolving visual information needs during manipulation, existing MLLM-based robot policies predominantly rely on predefined viewpoints. In this work, we explore active perception as part of the MLLM's decision-making process, allowing the model itself to determine whether and from which viewpoints to acquire additional observations, without additional policy training. Assuming access to the complete environment state for view generation, active perception improves task success rates from 22.4\% to 56.5\% on 17 RoboLab tasks and from 26.7\% to 51.7\% on 6 Ditto-Bench Hard tasks. Without access to the complete environment state, as is typical in real-world settings, RGB-D-based view generation retains much of the improvement (49.4\% on RoboLab). We find that the policy identifies context-dependent visual info

---

### [386] Zero-Shot Mission-Level Evaluation for Aerial MLLM Agents

**链接**: https://arxiv.org/abs/2607.22014
**作者**: Suman Navaratnarajah, Taehyoung Kim, Jona Ruthardt, Ishaan Bhimwal, Ryousuke Yamada, Yannik Blei 等 (8 人)
**来源**: cs.AI cs.CL cs.CV cs.RO
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [387] Towards Traceable Reasoning for MLLM-based Segmentation via Sparse Circuit Attribution

**链接**: https://arxiv.org/abs/2612.19760
**作者**: Zhenyu Lu, Liupeng Li, Haoqian Kang, Ying Luo, Ke Chen, Jinpeng Wang 等 (7 人)
**来源**: cs.CV cs.MM
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While Multimodal Large Language Models (MLLMs) demonstrate strong reasoning through explicit chains of thought, their textual rationales remain weakly connected to dense perception, making it difficult to determine how reasoning contributes to spatial localization. Existing reasoning segmentation methods either rely on opaque latent alignment or generate CoT rationales without an explicit link to mask prediction. We propose Spark-Seg, a traceable reasoning framework that discovers task-aware sparse circuits across selected MLLM layers. Sparse autoencoders decompose hidden states into high-dimensional sparse features, while activation-gradient attribution and gradient-weighted attention identify pathways associated with reasoning and reference-token grounding. Spark-Seg further uses circuit-tracing reinforcement learning to encourage task-relevant internal pathways beyond CoT-format supervision, jointly with segmentation losses for mask prediction. Across five benchmarks, Spark-Seg cons

---

### [388] Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching

**链接**: https://arxiv.org/abs/2612.24503
**作者**: Shengyu Guo, Geshan Xu, Tongrui Ye, Jianbo Zhang, Chunyi Li
**来源**: cs.AI cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psychology, we introduce an operational definition of MLLM self-awareness termed Sensorimotor Agency Matching: the capability to infer both who am I and how do I act by aligning internal intentions with their externally observable consequences. We instantiate this formulation into a comprehensive evaluation framework comprising a multi-testbed suite spanning controlled 2D worlds, adversarial multi-agent environments, and realistic 3D simulations, together with a progressive three-level protocol assessing Discovery, Robustness, and Alignment. Experiments across contemporary MLLMs reveal substantial gaps between multimodal competence and embodied self-awareness. Our findings expose significant limitations in current M

---

### [389] REEL: Learning a Video Retriever to Match Event Order and Local Content

**链接**: https://arxiv.org/abs/2612.23739
**作者**: Seonwoo Choi, Dong-Hee Kim, Juyeon Ko, Youngju Choi, Il Hyeon Mun, Hyunwoo J. Kim 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A video search query may specify the order of events or describe only local content, rendering it partially relevant to a video. Embedding models built on multimodal large language models (MLLM embedders) compress each query and video into a single global embedding, typically the hidden state at a designated token, and rank videos by the cosine similarity between these embeddings (global similarity). Our diagnosis shows that global similarity struggles with event-order discrimination and partial-relevance retrieval, whereas order and local similarity computed from query token and video segment representations of the same embedder complement it. We propose REEL (REtrieval with Event order and Local content), which trains the embedder to strengthen local similarity, sharpen order similarity with negative queries that reorder the same events, and keep the distribution of global similarity close to that of the original embedder. Lightweight adaptive similarity fusion then combines them acc

---

### [390] Benchmarking Video Reward Models Against Human Preference

**链接**: https://arxiv.org/abs/2612.24019
**作者**: Xianpan Zhou
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) post-training for video generation relies heavily on automatic reward models, yet their ability to recover human preference rankings across modern generators and how they compare with frontier multimodal LLMs (MLLMs) remains poorly understood. We audit 15 open-source reward and quality models (7 video RL reward models, 5 image preference scorers, 2 MLLM quality models, and DOVER) alongside 3 frontier pairwise MLLM judges (GPT-6.3 Astra, Gemini 4 Neon, and vision-only Qwen4-Max) on 3,915 videos from 50 generators across 113 unique prompts against 6 Artificial Analysis (AA) human Elo leaderboards, using unified same-prompt Bradley--Terry maximum likelihood estimation (BT-MLE). Three findings emerge: (1)~Across the four primary generation tracks (Main-4), native video reward models (VideoScore-v1.1 and VisionReward-Video) outperform image scorers and perceptual quality judges. (2)~On a common 2,883-battle cross-generator schedule, reference-conditioned MLLM jud

---

### [391] Smart Laziness Makes Efficient Spatial Intelligence: Exploring View Compensation for Spatial MLLMs

**链接**: https://arxiv.org/abs/2612.19776
**作者**: Zhenyu Lu, Liupeng Li, Haoqian Kang, Ying Luo, Chengkai Zhuang, Ke Chen 等 (7 人)
**来源**: cs.CV cs.MM
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent multimodal large language models (MLLMs) can acquire spatial cues from ordinary RGB videos, but effective spatial understanding requires sufficient evidence across viewpoints. Existing methods either rely on external 3D or 2.5D inputs or sample only a limited number of complete RGB frames under the MLLM visual-token budget, omitting intermediate observations that may reveal new objects, surfaces, and geometric relations. We propose Spatial-VCD, a visual-token-efficient framework that introduces View-Compensated Delta for denser video observation. Spatial-VCD applies full 2D visual encoding only to uniformly sampled keyframes and represents intermediate-frame geometry with compact delta tokens. It predicts structured affine parameters from adjacent-frame pose representations, conditions reference geometry tokens, and retains high-scoring target tokens with one residual token. The resulting keyframe and delta representations reduce the visual context passed to the MLLM while incor

---

### [392] NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions

**链接**: https://arxiv.org/abs/2612.23873
**作者**: Hyunwoo Seo, Byeongyeon So, Jiwon Kim, Seoyoung Jin, Minseong Kim, Youngjun Song 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: EEG, Foundation Models, EEG Foundation Model, Neural Tokenizer
**相关性评分**: 10.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) is central to brain-computer interfaces (BCIs) and many clinical applications, measuring electrical brain activity. Recently, EEG foundation models have gained attention as task-agnostic, universal representation learners, addressing heterogeneity across tasks and datasets. However, prior work largely focuses on handling signals with diverse formats and often overlooks signal acquisition challenges, including low signal-to-noise ratios (SNR), high variability across samples, and spatial dependencies arising from electrode placement and latent cortical interactions, which can degrade generalization in real-world setting. To address these challenges, we propose NERVE, a novel noise-variability-robust EEG foundation model with soft electrode-cortical interactions. Specifically, a noise-robust neural tokenizer is trained through temporal-spectral reconstruction from noise-augmented inputs, learning discrete EEG tokens that are resilient to noise with high-level

---

### [393] MIND-EEG: Scaling EEG Foundation Models with 800k Hours of Heterogeneous Data

**链接**: https://arxiv.org/abs/2612.24072
**作者**: Zhige Chen, Zehao Liu, Chengxuan Qin, Rui Yang, Kay Chen Tan, Jibin Wu
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Whether electroencephalography (EEG) foundation models (FMs) improve consistently with increasing pretraining data and model capacity remains an open question. Recent benchmarks support the benefits of data scaling but reveal no consistent relationship between parameter count and downstream performance across existing models. Here, we introduce MIND-EEG, a topography-aware EEG FM, and demonstrate favorable scaling along both dimensions. We pretrain MIND-EEG on approximately 800,000 hours of heterogeneous EEG data from 353 datasets, constituting, to our knowledge, the largest reported multi-domain pretraining corpus for a general-purpose EEG FM. Across 20 downstream datasets and 20 comparison models, MIND-EEG achieves the highest performance of both cross-subject and within-subject evaluations. Scaling experiments reveal that increasing pretraining data from 56k to 800k hours improves cross-subject balanced accuracy by 3.5\%, while increasing model capacity from 18M to 108M parameters i

---

### [394] Cross-Subject Visual Brain Decoding from Unlabeled Sessions

**链接**: https://arxiv.org/abs/2612.19514
**作者**: Shen Xu, Hui Chen, Vikas Singh
**来源**: cs.CV
**匹配关键词**: EEG, Brain Decoding
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual brain decoding seeks to identify the image that was shown to a person from their EEG recording. When given a fixed image dataset, we can train a model on EEG recordings with known image identities/indices. But the accuracy of such a model often drops for a new person (not in the training dataset). We study whether we can correct the performance of the model using only the new person's unlabeled recordings. In the standard setting, we combine repeated recordings to obtain one response per gallery image, but the associations to the corresponding EEG measurements are not known. If several responses favor the same image, we know these decisions cannot all be right. We fit one "correction" across all of the person's responses, allowing several possible image targets for each response. We then use the known image frequencies to adjust the predictions jointly. On THINGS-EEG2, we find that this simple idea improves Top-1 retrieval by about 30 percentage points while keeping the trained 

---

### [395] An Evaluation of the Universal Brain Model on the EEG-FM-Compass Benchmark

**链接**: https://arxiv.org/abs/2612.20103
**作者**: Dingkun Liu, Zhu Chen, Zelong Yu, Yuheng Chen, Qifeng Li, Yaozhi Wen 等 (7 人)
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The Universal Brain Model (UBM) was pretrained on brain recordings from five modalities. Its utility for electroencephalography (EEG) decoding depends on how well its representations transfer across acquisition systems, task paradigms, and calibration protocols. To our knowledge, this is the first independent systematic evaluation of UBM-Base for EEG decoding. Using EEG-FM-Compass, we evaluated the publicly released checkpoint on 13 datasets spanning nine paradigms. We compared full fine-tuning and linear probing for UBM-Base and REVE-Base on identical partitions and retained the published scores for 20 other methods. We ranked models by their better score in each setting when both strategies were available. Among 14 EEG foundation models, UBM-Base achieved the best mean rank in both cross-subject (2.92) and within-subject few-shot evaluation (3.00). Among all 22 methods, UBM-Base ranked first overall (mean rank 5.88), first in cross-subject evaluation, and third in few-shot evaluation

---

### [396] Making Sense of Sleep at Home: Staging Sleep on Consumer-Grade Wearables from Physiological Foundation Models

**链接**: https://arxiv.org/abs/2612.21455
**作者**: Kanami Fukuoka, Shuntaro Suzuki, Komei Sugiura
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Wearable sleep staging offers a practical alternative to polysomnography (PSG), yet reliable sleep assessment remains challenging. Physiological foundation models (FMs) offer a promising solution, but their diverse pretraining objectives and signal modalities leave their transferability to wearable sleep staging unclear. In this study, we systematically evaluated FMs across four taxonomies (PSG, EEG, PPG, and time-series) to assess their ability to decode clinically defined sleep stages from wearable signals. Our results showed that PSG and time-series FMs consistently achieved macro-F1 scores exceeding 45\%. Notably, PSG FMs demonstrated benefits beyond training from scratch, suggesting that large-scale pretraining captures sleep-relevant representations that are difficult to learn from limited wearable data alone, even without exact modality alignment. These findings highlight the potential of physiological FMs for advancing reliable and accessible wearable sleep assessment.

---

### [397] DeCaF: Decoder-Calibrated Flow Matching Preserves Stimulus Information in Synthetic Visual EEG

**链接**: https://arxiv.org/abs/2612.23737
**作者**: Moritz Nicolas Andres, Marisa Ripoll, Abbas Sohrabpour, Antonino Greco, Siegfried Wahl, Markus Siegel 等 (8 人)
**来源**: cs.CV cs.AI cs.HC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative models of neural activity can now synthesize EEG responses to natural images that closely match recorded trials in their waveforms and spectra. Whether these synthetic responses also carry the information about the image that evoked them, however, has not been tested directly. We address this question with EEG-to-image decoding, measuring how well images are retrieved from synthetic EEG and how well decoders trained on synthetic EEG transfer to real recordings. Under this evaluation, several existing generators lose most of the image-specific information despite matching the signal statistics of real EEG. We introduce Decoder-Calibrated Flow (DeCaF), an image-conditioned flow-matching model that is calibrated during training by a frozen EEG decoder that rewards recoverable stimulus information. On THINGS-EEG2, DeCaF achieves the highest retrieval among the tested generators, its synthetic trials train the decoders that transfer best to real EEG, and it has the lowest spectra

---

### [398] Decoding User Satisfaction from EEG During Generated Image Evaluation

**链接**: https://arxiv.org/abs/2612.23009
**作者**: Junzi Zhang, Yuxuan Chen, Weijie Tu, Yue Yao, Tom Gedeon
**来源**: cs.HC cs.CV cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating text-to-image generation typically relies on au- tomatic metrics or explicit user ratings, which capture useful but in- complete views of user satisfaction. Can user satisfaction with generated images be inferred from EEG activity during generated-image evalua- tion? We study this question as an EEG decoding problem. We intro- duce BLID, a generated-image evaluation EEG dataset collected from 10 participants, containing 1,300 trials with consistency-checked satis- fied/unsatisfied labels. We benchmark both handcrafted classifiers and end-to-end EEG models for binary satisfaction decoding. LaBraM achieves the best performance with 80.68% accuracy and 87.91% AUROC under a within-subject protocol, while SVM reaches 77.85% accuracy and 86.58% AUROC. Temporal, spatial, and subject-level analyses further charac- terize how decoding performance varies across EEG windows, channels, and participants. These results provide initial evidence that EEG carries satisfaction-related informa

---

### [399] QSTSENet: Lightweight Quantum Hybrid Architecture for EEG-based Cognitive Workload Detection

**链接**: https://arxiv.org/abs/2612.23012
**作者**: Gourav Siddhad, Laura Alejandra Martinez-Tejada, Natsue Yoshimura, Partha Pratim Roy
**来源**: eess.SP cs.AI cs.HC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cognitive workload classification from electroencephalography (EEG) underpins brain-computer interfaces (BCIs) for operator monitoring, yet conventional deep CNN models carry parameter counts that impede edge and near-term quantum deployment. This study proposed QSTSENet that compresses EEG features through a spatial-first squeeze-and-excitation network before projecting them into a four-qubit variational quantum circuit (VQC) executed on a PennyLane state-vector simulator. On the IEEE STEW dataset, QSTSENet achieved competitive performance, with 74.9% accuracy and 74.8% macro-F1 on binary rest-vs-multitasking classification, while requiring only 1,687 parameters (6.6 KB) and 340.88K FLOPs, reducing computational cost by more than 95% compared with EEGConformer (96.8% fewer FLOPs and 97.9% smaller model size). In contrast, the quantum-centric QSyncNet architecture remained at chance-level performance (50.0%), consistent with training difficulties potentially associated with barren plat

---

### [400] Toward Robust EEG-Based Speech Detection Using Vowel-Specific Temporal and Spectral Features

**链接**: https://arxiv.org/abs/2612.21590
**作者**: Seung-Han Kim, Seo-Hyun Lee
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conventional automatic speech recognition systems suffer substantial performance degradation in noisy environments or under impaired speech conditions and are inapplicable to individuals unable to vocalize. Electroencephalogram (EEG)-based speech decoding offers a promising alternative; however, in phoneme-level tasks, difficulty in localizing phoneme onset and variability in phoneme duration destabilize signal alignment, making time-axis-sensitive representations vulnerable. We compared temporal-domain EEG representations with spectral representations based on mel-frequency cepstral coefficients for detecting the presence of vowels during whispered speech tasks and assessed their stability under practical low-channel settings with limited spatial information. Spectral-domain features generally outperformed temporal-domain features for most vowels and maintained stable vowel detection performance as the number of EEG channels decreased. These findings suggest that spectral representati

---

### [401] NeuroWave: A Hybrid Foundation Model and Wavelet Framework for EEG-Based Parkinson's Disease Detection

**链接**: https://arxiv.org/abs/2612.19523
**作者**: Sarina Heshmati, Yasamin Tafakor, Omid Saghatchian, Fatemeh Shakeri
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) offers a non-invasive, low-cost approach to investigating neurophysiological changes associated with Parkinson's disease (PD). We propose NeuroWave, a hybrid framework that combines frozen EEG foundation-model representations with wavelet-based time-frequency features to distinguish diagnosed PD patients from healthy controls (HC) using resting-state EEG. NeuroGPT, CBraMod, and LEAD are evaluated independently as feature extractors without task-specific fine-tuning. In parallel, a four-level discrete wavelet transform using Symlet-4 extracts per-channel energy features. Each feature stream is transformed before fusion and binary classification. We evaluate wavelet-only, foundation-model-only, and hybrid representations on two datasets using both random chunk-based and subject-independent splits. Hybrid LEAD achieves the highest mean subject-disjoint accuracy on the University of New Mexico dataset (80.96%), while hybrid NeuroGPT achieves the highest on Open

---

### [402] Causal Prediction of Time to Sleep Onset from a Four-Channel Consumer EEG Headband

**链接**: https://arxiv.org/abs/2612.22246
**作者**: Volodymyr Sokhatskyi
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Track 3 of the EEG/EMG Foundation Challenge 2026 is about predicting when a person falls asleep. A four-channel consumer EEG headband streams the recording in 5-s windows; after each one, using only the past, a prediction is due of the time left until the first N2 epoch. The score, a binned, weighted mean absolute error (W-bMAE), puts 53% of its weight on the last 40 s before onset. This entry pools 24 small causal networks (GRUs and causal transformers over hand-crafted features and learned window encoders) and reports the time that minimises the expected metric under the pooled posterior. It placed second on the sealed test set with 31.59 s, level with the winner; the organisers' audit confirmed both. Midway through the challenge the sealed recordings lost their opening minutes, so a seeded ablation runs on cross-validation streams cut the same way. Training on streams that start at random points is worth 13.9 s to one network, more than any architecture change; models trained on unc

---

### [403] Beyond Subject Independence: Counterbalanced Evaluation Reveals Stimulus Dependence in EEG Emotion Recognition

**链接**: https://arxiv.org/abs/2612.22562
**作者**: Hao Chen, Jingcong Li
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-subject electroencephalography (EEG) emotion recognition evaluates transfer to new subjects but often reuses the training stimuli, leaving stimulus dependence unexamined. Direct seen-unseen comparisons conflate training exposure with stimulus difficulty. We introduce counterbalanced stimulus exposure evaluation (CSEE), in which two matched models train on stimulus sets differing by a within-class swap and score identical held-out EEG trials, isolating the exposure advantage (exposed minus unexposed accuracy). On FACED, this advantage persists across diverse supervised encoders spanning spectral differential entropy (DE) features and raw waveforms (+10.45 to +14.64 percentage points, pp) and more than doubles under inter-subject contrastive alignment (+26.62 pp, with unexposed accuracy near chance), illustrating that aligning subjects over shared stimuli can amplify stimulus dependence. Cross-dataset evaluations on SEED-VII and SEED-IV, together with controlled label diagnostics, 

---

### [404] Dual-View Temporal-Spectral-Spatial Coupling with Logit-Level Fusion for MI-EEG Decoding

**链接**: https://arxiv.org/abs/2612.18861
**作者**: Yuxuan Yao, Li Chen, Houli Zhang, Hongbo Wang, Shijie Guo, and Jingjing Luo
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [405] Semantic Representations Across Imagery Conditions in EEG Decoding

**链接**: https://arxiv.org/abs/2612.21583
**作者**: Eunyeong Ko, Ha-Na Jo, Jung-Sun Lee
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic decoding from electroencephalogram often assumes a fixed internal expression for each target, although the same communicative intent arises under different imagery conditions. We propose a multi-imagery paradigm in which identical semantic targets are expressed through word, sentence, and visual imagery alongside a rest state in 20 healthy participants. Signal analysis shows spectral and spatial variability specific to each participant and a weak positive correspondence of semantic target contrasts across imagery conditions. The imagery condition explains more signal variance than the semantic target. We further propose a decoder that combines fixed filter banks with a dual dilated block and evaluate cross-imagery decoding, in which the test imagery condition is unseen during training. After Holm correction, the proposed decoder exceeds chance level in all six directed imagery pairs, and seven baseline architectures also exceed chance level in most directions. Cross-imagery ac

---

### [406] Calibrated Log-Posterior Fusion via Geometric and Scale Decoupling for Robust EEG and MEG Visual Decoding

**链接**: https://arxiv.org/abs/2608.01355
**作者**: Junhan Wang, Kani Chen
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [407] UFOP-EEG: A two-session eight-channel dry-electrode EEG dataset for biometric and motor-task analysis

**链接**: https://arxiv.org/abs/2612.23006
**作者**: Ederson N. F. G. J\'unior and Guilherme Silva and Pedro Silva
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The UFOP-EEG dataset contains raw, anonymized electroencephalography (EEG) recordings collected at the Federal University of Ouro Preto, Ouro Preto, Minas Gerais, Brazil. EEG signals were recorded from 51 volunteers using a Unicorn Hybrid Black wearable eight-channel EEG headset with dry electrodes and a sampling rate of 250 Hz. Each participant completed two recording sessions separated by at least 15 days. In each session, participants performed eight conditions: resting state with eyes open, resting state with eyes closed, real left-hand movements, real right-hand movements, simultaneous real movements of both hands, and the corresponding motor-imagery tasks. The released data are anonymized CSV files containing the raw EEG signals recorded during the central 60 seconds of each task. Files are organized in subject-specific folders using the pattern SXXX/SXXXTYYRZZ.csv, where XXX is the anonymized participant identifier, YY identifies the task, and ZZ identifies the run/session. The 

---

### [408] Self-Supervised Hierarchical Representation Learning for Neurological Outcome Prediction from Single-Timepoint EEG After Cardiac Arrest

**链接**: https://arxiv.org/abs/2612.22095
**作者**: Nabil Hezil, Ahmed Bouridane, Ahcene Bounceur, Rifat Hamoudi
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) is central to multimodal neuroprognostication after cardiac arrest, yet clinical deep learning deployment is constrained by heterogeneous montages, variable recording durations, missing clinical metadata, and the absence of continuous multi-day recordings. We present a three-level hierarchical self-supervised framework to predict poor neurological outcome from single-timepoint post-ROSC EEG recordings combined with routine clinical variables. At Level 1, a ConvNeXt-1D and Transformer window encoder is pretrained without outcome labels on 8 s EEG windows via dual masked patch reconstruction and patient-level supervised contrastive learning. At Level 2, a sequence Transformer with learnable attention pooling aggregates up to $N \le 64$ chronological windows into a patient-level EEG embedding. At Level 3, bidirectional cross-attention fuses the EEG embedding with five clinical variables and explicit missingness indicators. In patient-stratified 5-fold cross-va

---

### [409] STAR-EEG: Sparse-to-Dense Topology-Aware Residual Learning for EEG Reconstruction

**链接**: https://arxiv.org/abs/2612.23663
**作者**: Hongyu Lin, Juncong Lin
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse electroencephalography (EEG) montages reduce acquisition burden in affective analysis of responses to multimedia content, but make dense scalp-signal reconstruction underdetermined. We present Sparse-to-Dense Topology-Aware Residual Learning for EEG (STAR-EEG), a topology-guided prior-residual framework that combines an explicit coarse estimate with graph-temporal residual refinement while preserving observed channels exactly. The coarse estimate exploits electrode geometry at moderate sparsity and training-derived channel statistics at higher missing rates, allowing the nonlinear network to focus on residual structure across multiple spatial ranges and temporal scales. Evaluation on SEED-IV includes a five-seed fixed-partition benchmark and five subject-disjoint folds covering 15 participants. When reconstructing 62 channels from eight observed electrodes, STAR-EEG achieves a mean full-montage normalized mean-square error of 0.2542, compared with 0.4461 for graph-Laplacian inte

---

### [410] An Adaptive EEG Learning Framework for Early Mild Cognitive Impairment Detection Using Knowledge Distillation

**链接**: https://arxiv.org/abs/2612.23001
**作者**: Aditya P Kamath, Xiaohui Tao, Taotao Cai, Prabal Datta Barua, Abdulkadir Sengur
**来源**: eess.SP cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Early and accurate detection of Mild Cognitive Impairment and Dementia remains an open issue in electroencephalogram (EEG)-based decision support systems. In this article, the researchers introduced an end-to-end adaptive EEG classification framework that combines multi-branch feature learning with knowledge distillation to improve the accuracy of classifying Normal, Mild Cognitive Impairment (MCI), and Dementia. They developed the framework to learn EEG features from multichannel resting-state EEG signals. The researchers used the EEG signal with three branches: graph-based Chebyshev graph convolutional features, temporal convolutional features, and graph wavelet features. They then fused the features using a teacher-student classification framework. The Teacher network guides the student network using cross-entropy, knowledge distillation, and feature-matching losses. The framework was tested on the CAUEEG-Dementia database using both multiclass and binary classification. Using 10-fo

---

### [411] Resting-State NMF Suppression for Unsupervised Eigenvector-based MI Onset Detection in EEG

**链接**: https://arxiv.org/abs/2612.22359
**作者**: Aadhar Gupta, Jyoti Maheshwari, Tapan K. Gandhi
**来源**: cs.LG eess.SP q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Asynchronous brain-controlled prostheses require continuous detection of motor-intention onset rather than retrospective trial-wise classification. Invariant-subspace principal angle (PA) tracking detects such EEG transitions but is masked by persistent resting-state activity. A subject-specific Non-Negative Matrix Factorization (NMF) basis learned from resting EEG estimates this background. Subtracting it from event-related epochs before PA analysis highlights subtle task-relevant patterns. Across nine subjects and 144 trials per subject, NMF rank produced a non-monotonic response, with K = 2 giving the strongest enhancement in both mu and beta bands. Mu-band PA signal-to-noise ratio (PA-SNR) reached 9.23 times baseline (19.3 dB), a 49% gain; beta-band PA-SNR increased by 63%. Temporal alignment between PA peaks and mu-band ERD improved from 53.0% to 64.9%. Mu-band local prominence and Hoyer sparsity increased by 151% and 39%, respectively, indicating sharper peak isolation and reduce

---

### [412] Recovering Intention from Distorted Speech in Patients Using EEG

**链接**: https://arxiv.org/abs/2612.21568
**作者**: Ha-Na Jo, Eunyeong Ko, Jung-Sun Lee, Seong-Whan Lee
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speech-production variability in patients with speech impairments can cause the produced utterance to deviate from the speaker's intended message. For electroencephalogram (EEG)-based intention decoding, such variability may introduce articulation-dependent patterns into learned representations, leading to inconsistent performance between correctly articulated and misarticulated speech. To address this problem, we recorded EEG data from speech-impaired patients during a speech task containing both articulation conditions and developed a learning framework that combines multitask learning, dual attention, and distribution alignment to reduce articulation-related bias. The proposed method reduced the correct--misarticulated performance gap from 7.05 to 1.99 percentage points while maintaining competitive overall decoding performance. Frequency-specific analysis further showed significant reductions in articulation-related spectral bias across frequency bands. These findings suggest that 

---

### [413] NeuroState: Robust Attribution of Neural Context Transitions under Delayed and Unreliable EEG-fMRI Observations

**链接**: https://arxiv.org/abs/2612.19896
**作者**: Md Shihabul Islam Shovo and Nishi Kanta Paul
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An apparent transition in simultaneous EEG-fMRI need not reflect a change in neural dynamics: altered hemodynamic timing, transient artifacts and acquisition errors can produce similar signatures. We present NeuroState, which couples a switching latent dynamical model with physiologically constrained EEG and BOLD observation models and compares five local hypotheses at each candidate event: no change, neural regime switch, hemodynamic timing change, transient artifact and mixed change. Hypotheses are scored on a post-event attribution window over a prespecified set of plausible observation models; a robust rule returns a unique explanation, a plausible set or a rejection, and its weights forecast a later, disjoint window. In known-cause simulations, NeuroState reduced unique verdicts on observationally near-equivalent events from 38.6% to 17.2% relative to integrated Bayesian model selection and lowered selective risk at 80% coverage from 0.139 to 0.104, at a cost of 4.3 points in neur

---

### [414] EEG-VID: Task-Guided Latent Predictive Pretraining for EEG Decoding and Assistive Target Selection

**链接**: https://arxiv.org/abs/2609.00566
**作者**: Guanzhong Sun, Junyi Ma, Yuxuan Wu, Wei Tang, and Yanzi Miao
**来源**: cs.LG cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [415] Eye-Tracking Quality in Retail Marketing Reports: Product Rankings and EEG Evidence

**链接**: https://arxiv.org/abs/2612.19643
**作者**: Liang Zhao, Pablo Rivas
**来源**: cs.HC stat.AP
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Eye tracking and electroencephalography (EEG) link consumer attention and brain activity to retail products. Gaze drives rankings and EEG assignment, yet their joint sensitivity to gaze quality remains unclear. Here we show that controlled gaze changes alter rankings and reduce reportable EEG evidence. Using NeuMa recordings from 42 participants across six brochure pages, we evaluate 73 conditions with fixed EEG features. At 20% gaze loss, 36.67% of evaluated top-three lists change, mean EEG support retention falls to 67.87%, and absolute relative-alpha drift averages 0.39 percentage points on shared support. These findings motivate joint reporting of ranking uncertainty and EEG support.

---

### [416] BioLT: Streaming Biosignal Modeling

**链接**: https://arxiv.org/abs/2612.19056
**作者**: Jinpei Han, Yuxuan Liu, Wei Tang, Louise Thwaites, David A. Clifton, Xiao Gu
**来源**: eess.SP cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clinical biosignals such as ECG, PPG, and EEG are increasingly acquired as hours-long streams from bedside monitors and wearables, yet existing analysis pipelines almost universally operate on isolated short windows of around 10 seconds and cannot process the long, irregular, frequently interrupted signals. We introduce BioLT, a streaming decoder-only framework for long-context biosignal modeling that turns any window-level feature extractor or pretrained biosignal foundation model into a streaming model. BioLT combines (i) a discontinuity-aware encoding that exposes the inter-window elapsed time as an explicit input channel, so that the decoder can learn to model these gaps as clinically meaningful information, and (ii) a fixed-size compressed memory bank supervised with cumulative summary statistics, which keeps both training and inference linear in the recording length while preserving long-range context. We evaluate on CPSC-2021, VitalDB, MC-MED, and CHB-MIT for arrhythmia, sepsis,

---

### [417] TNT: A Channel-Agnostic Transformer for Joint Sleep Staging and Arousal Detection from Any PSG Montage

**链接**: https://arxiv.org/abs/2612.24876
**作者**: Haoyang Zeng, Qichen Li, Kimia Ramezan, Shenghan Wen, Nona Rajabi, Robert J. Thomas 等 (8 人)
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sleep disruption is an early marker of neurological disease. Automated polysomnography scoring could make sleep assessment scalable, but most existing models have three limitations: they need a fixed sensor montage, score sleep stages and events in separate or sequential pipelines, and stage sleep only in coarse 30-second epochs. We present the Tri-level Neural Transformer (TNT), a channel-agnostic, multimodal, multitask model that scores sleep at high temporal resolution. From raw EEG, EOG, and chin EMG, TNT outputs a sleep stage and arousal probability every second, 30 times finer than standard epoch-based scoring. TNT combines a learnable Gabor filterbank tokenizer, a sequence-level transformer modeling four minutes of context within each channel, and a mask-aware channel-level transformer fusing whichever channels are present. Each channel is identified by its electrode positions and modality rather than an input slot, and random channel dropping during training keeps one model com

---

### [418] jamica: A JAX-Based Implementation of Adaptive Mixture ICA with an MNE-Python Interface

**链接**: https://arxiv.org/abs/2612.19610
**作者**: Sina Esmaeili, Hamza Abdelhedi, Yorguin-Jose Mantilla-Ramos, Karim Jerbi
**来源**: q-bio.NC cs.LG cs.MS eess.SP
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Independent component analysis (ICA) is widely used in electroencephalography (EEG). Adaptive Mixture ICA (AMICA) learns the probability distribution of each source and can fit multiple ICA models, but is computationally demanding. We introduce jamica, an open-source Python implementation of AMICA for CPUs and GPUs that integrates with MNE-Python. Single-model fits closely matched reference Fortran AMICA. In simulated EEG without noise, jamica, Picard, extended Infomax, and FastICA all recovered the known scalp maps accurately; with added noise and artifacts, FastICA recovered them most accurately. Across three public EEG datasets (96 participants), jamica achieved higher mean in-sample mutual information reduction than the other three methods in all nine comparisons (six significant after correction). The other separation measures did not consistently favor it. Processing the data in blocks instead of all at once reduced the peak memory of jamica's CPU fits by approximately 90% in our

---

### [419] Enhancing Zero-Shot Intention Decoding by Focusing on the Speech Planning Phase

**链接**: https://arxiv.org/abs/2612.21563
**作者**: Ha-Na Jo, Eunyeong Ko, Jung-Sun Lee
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Zero-shot intention decoding is important for speech brain-computer interfaces (BCIs), where neural activity at inference may differ from controlled conditions used for model training. This challenge becomes pronounced in noisy speech, where target-related planning activity coexists with concurrent articulation and other interfering processes. We investigate whether focusing on speech-planning-related activity provides a more transferable representation for zero-shot decoding. We jointly train electroencephalogram (EEG) decoders using overt and imagined speech to emphasize shared planning-related activity, then restrict training and inference to an early post-cue interval of 0.1--0.5 s. Experiments with five EEG decoding architectures show that joint imagined--overt training consistently improves zero-shot decoding over imagined-only training, while planning-phase-focused learning achieves further gains across all models. Temporal ablation shows that performance peaks in the early plan

---

### [420] SECI: Benchmarking Social Event Fidelity in Brain-Conditioned Video Understanding and Reconstruction

**链接**: https://arxiv.org/abs/2612.23690
**作者**: Shuai Huang, Haodong Jing, Jiaqi Zhang, Zhehao Xiao, Yongwei Zheng, Wenbo Li 等 (10 人)
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual similarity alone cannot establish whether brain-conditioned video reconstruction preserves who attends to, communicates with, or interacts with whom. We introduce \seciEmph{Social, Emotional, and Cognitive Interactions (SECI)}, a benchmark linking machine-generated event graphs for 8,100 CineBrain clips to 32,400 participant--clip observations. The graphs encode speech, affect, and directed interactions across five temporal bins. Independent annotations of 156 representative clips yielded attention F1 scores of 0.322 for same-bin agreement and 0.179 when actor identity and direction also had to match. A blinded audit of 202 jointly annotated clips confirmed gaze in 13 of 14 jointly marked cases and shared direction in three of six. We develop NeuroSECI and benchmark five decoders using electroencephalography (EEG), functional magnetic resonance imaging (fMRI), or both. All five joint decoders surpassed the training prior in actor-presence timing, but none in directed-relation ma

---

### [421] When HardNegatives Give Away the Answer in Cross-Modal Retrieval

**链接**: https://arxiv.org/abs/2612.23813
**作者**: Menghao Fang
**来源**: cs.CV cs.AI
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Selecting distractors that resemble the correct image can make the answer predictable from the candidate set alone. We reconstruct EVD-Bench Hard-10 from its published sampling rule. Choosing the image most similar on average to the other nine achieves 85% accuracy, against 10% by chance. We define gallery leakage as the advantage of the optimal gallery-only predictor over random guessing. We prove that this advantage vanishes if and only if the target distribution is uniform within every gallery of positive probability. Holding the gallery fixed and rotating each image into the target role with its own genuine query enforces this condition. In eight-way retrieval across three electroencephalography (EEG) cohorts, adding gallery centrality to the retrieval score improves accuracy with anchored targets but reduces it under uniform rotation. To retain hard negatives, we introduce Coverage-maximin. It weights galleries to equalize target frequencies across the image pool and guarantee min

---

### [422] Fault-tolerant foundation models

**链接**: https://arxiv.org/abs/2610.10311
**作者**: Trevor McCourt, Ila R. Fiete, Isaac L. Chuang
**来源**: cs.LG cs.AI cs.AR
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [423] CATAMI-aligned benchmark and vision-language foundation models for benthic image analysis

**链接**: https://arxiv.org/abs/2612.23650
**作者**: Bingqing Zhang, Yang Li, Brano Kusy, Russ Babcock, Andy Steven, Joey Crosswell 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Benthic surveys collect images faster than experts can annotate them. Closing this gap requires automated annotation under a shared taxonomy such as CATAMI (Collaborative and Automated Tools for Analysis of Marine Imagery), so that records remain comparable. Vision-language models are promising annotators because one model handles many survey tasks. However, these models lack CATAMI grounding, which public datasets cannot supply because of incompatible labels and missing reef-monitoring targets. Here, we introduce Benthic-VLBench, spanning six image-question tasks and 38,146 scene-isolated images from six sources. First, we align five public sources to CATAMI. Second, to add the missing targets, we contribute ReefVitals, expert annotations of coral disease, crown-of-thorns starfish and routine survey points. Fine-tuning four open-weight models on Benthic-VLBench yields BenthicSage. Prompting proprietary models with CATAMI labels cannot replace domain training: BenthicSage models outper

---

### [424] Beyond Graph Vocabulary: Embedded Token Flow for Graph Foundation Models

**链接**: https://arxiv.org/abs/2612.19690
**作者**: Haonan Yuan, Qingyun Sun, Jingsheng Zhang, Xingcheng Fu, Tianyu Chen, Peng Cui 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph Foundation Models seek to transfer knowledge across diverse graph domains and tasks, yet their generalization and scaling abilities remain largely limited by the absence of a unified and extensible token interface. Although the great success of Large Language Models suggests tokenization as a simple but powerful scaling principle, graph tokens differ fundamentally from language tokens: they lack explicit supervision, emerge at multiple structural scales, and vary with target contexts, which makes the finite and discrete graph vocabulary set insufficient for modeling the open and continuous space of transferable graph semantics. To address these challenges, we propose FlowGFM, a token-flow framework that conditionally generates context-aware graph tokens in a continuous embedding space for few-shot GFM adaptation. To learn a transferable token interface without explicit token-level supervision, we propose a self-supervised pre-training mechanism to construct a multi-scale token me

---

### [425] Do Echocardiography Foundation Models Read Ejection Fraction off Ventricular Size? A Preregistered Audit

**链接**: https://arxiv.org/abs/2612.19226
**作者**: Duc Nguyen Tien
**来源**: eess.IV cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Left-ventricular ejection fraction (EF) is a motion quantity, yet it is also predictable from chamber size, because dilated ventricles usually contract poorly. We test whether echocardiography foundation models read size on EchoNet-Dynamic, holding labelled EF fixed. In a preregistered test on 2,565 held-out videos, PanEcho's signed EF error changes by -3.13 points [-3.60, -2.63] per doubling of end-diastolic volume (EDV). Volume and EF labels come from one manual tracing, so label noise alone produces a negative slope of this kind: a simulation calibrated to published inter-observer variability gives -1.87 points per doubling for a perfect predictor (plausible range -1.26 to -2.41), which in the central setting meets the preregistered slope threshold by itself. Readouts that shrink towards the mean inherit only part of that term. In exploratory analyses with a gain-adjusted correction, the excess size slope at native sampling is -1.93 points [-2.45, -1.43] for PanEcho and -1.43 to -2.

---

### [426] Text-Free Multi-domain Graph Pre-training: Toward Graph Foundation Models

**链接**: https://arxiv.org/abs/2405.13934
**作者**: Chang Zhou, Xingtong Yu, Yuan Fang, Xinming Zhang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [427] Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives

**链接**: https://arxiv.org/abs/2612.23292
**作者**: Qingsong Xu, Yao Li, Jonathan L. Bamber, Xiao Xiang Zhu
**来源**: cs.CV cs.AI cs.LG physics.geo-ph
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and m

---

### [428] PhysFD: Synthesizing Signals from Physics for Fault Diagnosis Foundation Models

**链接**: https://arxiv.org/abs/2612.24409
**作者**: Zeji Li, Minxuan Hu, Linfeng He, Lucas Qingyang Fang, Shen You, Zhongshen Li 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Driven by the surge of pre-training paradigms, time-series foundation models have achieved promising performance across different tasks and exhibited remarkable adaptability with limited samples. However, dedicated foundation model development for non-stationary industrial signals remains in a nascent stage, particularly in rotating machinery fault diagnosis, which is vital to averting unplanned downtime and ensuring operational safety. This development is fundamentally constrained by triple bottlenecks: extreme dataset imbalance stemming from isolated collection; incomplete coverage of the physical condition space due to discrete and sparse operating conditions; and low scalability caused by the destructive nature of fault data acquisition. To address these challenges, we propose PhysFD, a physics-driven foundation model for fault diagnosis. By integrating fault mechanisms with sampling across the physical condition space, we synthesize physically consistent and accurately labeled fau

---

### [429] SameAs Is Not Enough: Relational Role-Guided Message Passing for Entity Alignment Foundation Models

**链接**: https://arxiv.org/abs/2612.21571
**作者**: Yuanning Cui, Zequn Sun, Wei Hu, Kexuan Xin, Yanchun Xie, Ziniu Chen 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Entity alignment foundation models aim to align unseen knowledge graph (KG) pairs by using known seed alignments as anchors. However, existing anchor-conditioned models initialize active anchors uniformly, leaving their heterogeneous structural roles implicit in cross-KG reasoning. To make these roles explicit, we propose R2MP, a relational role-guided message-passing framework that uses query-conditioned role embeddings for anchor initialization and role-pair channels for cross-KG propagation. R2MP clusters all entities in each KG according to their relation-incidence patterns and summarizes each resulting role using a sparse role profile. Role guidance is incorporated at both the representation and propagation levels. At the representation level, a query-conditioned role instantiation module interprets each profile under the current relation context and produces role embeddings for anchor initialization. At the propagation level, a role-pair encoder transforms observed role correspon

---

### [430] Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models

**链接**: https://arxiv.org/abs/2612.24482
**作者**: Filip Wolf, Bla\v{z} Rolih, Luka \v{C}ehovin Zajc
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are increasingly used as pretrained backbones for dense prediction tasks in Earth observation, such as segmentation, where downstream adaptation is commonly performed by attaching large hierarchical decoders, such as UPerNet, to backbone features. While often effective, this design inherits assumptions from classical segmentation pipelines, namely that the extracted features are already well-suited to the downstream task. In this work, we show that this is not always the case across diverse Earth observation semantic segmentation tasks. We therefore revisit the downstream adaptation stage of foundation models for Earth observation segmentation and investigate whether such heavy decoder architectures are necessary. We propose a lightweight adaptation framework that augments the backbone with a detail-oriented input encoding module and an efficient segmentation head that integrates these features with pretrained foundation model representations. Compared with commonly u

---

### [431] Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.19921
**作者**: Mohamed Zaouidi, Amel Bouzeghoub, Sophie Chabridon
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models (TSFMs) are powerful zero-shot forecasters, yet their internal mechanisms remain poorly understood. Sparse autoencoders (SAEs) are a promising method to decompose the internal activations of a large model into human-interpretable features. Existing SAEs, however, fail to uncover all TSFMs' representations as they reconstruct activations one position at a time, ignoring the temporal structure that a forecaster's internal state is designed to carry. We introduce JEPA-SAE (Joint-Embedding Predictive Sparse Autoencoder), which trains a sparse encoder jointly with a latent predictor so that learned features capture a structure that is temporally predictive. The resulting dictionary reveals time-series semantics a TSFM carries internally, from the local slopes, extrema, and spikes to the trend and seasonal regime of a whole series. We further adapt the sparse-autoencoder interpretability toolkit to time-series foundation models and evaluate JEPA-SAE across a ran

---

### [432] Encode to Decode: Scalable Knowledge Graph Foundation Models from Embedding Models

**链接**: https://arxiv.org/abs/2612.22051
**作者**: Jaejun Lee, Joyce Jiyoung Whang
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hyper-relational knowledge graphs (HKGs) effectively represent complex facts. While inferring new knowledge in HKGs is a critical problem, current methods cast it as a simple link prediction, assuming that nearly all entities and relations within a fact are known, leaving only a single blank to be filled. However, this restricted assumption may not hold in real-world scenarios in which multiple, or even all, constituent components of a fact may be missing simultaneously. To bridge this gap, we introduce a task called fact generation: generating a valid hyper-relational fact from an arbitrarily masked query, i.e., completing a partially observed fact or generating a fact from scratch. We propose MUZE, the first generative representation learning method for HKGs that learns to model the probability distributions of missing components conditioned on the local fact components and global structure of HKGs via a masked discrete diffusion. MUZE models both the intra-fact dependencies by conte

---

### [433] From Bounded Priors to First-Hitting-Time SDEs: Aligning Survival Foundation Models to Real-World Cohorts

**链接**: https://arxiv.org/abs/2612.20135
**作者**: Chulong Zhang, Guang Yang, Jiaming Wu, Xiaosheng Zhuang, Jing Cai, Tian Li 等 (7 人)
**来源**: stat.ML cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prior-data fitted networks (PFNs) amortize Bayesian survival estimation via offline simulation, yet current survival PFNs sample from bounded-support ($P(T^* \le b)=1$) or strictly proper ($P(T^* < \infty)=1$) families, assigning zero mass to long-term survivor plateaus and diverging in sparse late tails. Rather than prescribing survival curves directly, we project a latent health-reserve process onto an absorbing failure boundary via a continuous-time first-hitting-time SDE (FHT SDE) prior, blending bounded priors with exact hitting times of a drifted Wiener diffusion in multimodal operational time. Via a continuous drift phase transition onto $(0, \infty]$, it unifies conventional decay, heavy tails, crossing curves, multimodal hazards, and improper cure plateaus ($P(T^*=\infty \mid x)>0$) without discretization error, trained via cure-compatible latent-time bounded-grid CRPS on an open-ended terminal bin. Controlled $\mathrm{Bias}^2$--Variance decompositions reveal an event-count ($

---

### [434] Decision-Aligned Reinforcement Learning for Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.03928
**作者**: Yifan Bao, Jun Hao Liew, Yihao Ang, Anthony K. H. Tung, Xu Liu, Taha Aksu 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [435] Do Foundation Models Converge to the Same Representation of Fetal Ultrasound?

**链接**: https://arxiv.org/abs/2612.19954
**作者**: Tiago Cortinhal, C\'esar D\'iaz-Parga, Marta Nu\~nez-Garcia, Gabriel Bernardino
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models enable high accuracy in data-scarce medical image analysis by providing rich image representations learned from large datasets, often outside the target imaging modality. Despite their rapid proliferation, evaluations focus on downstream accuracy and not on what the models represent or whether different models learn consistent representations. The Platonic Representation Hypothesis holds that models trained with different objectives and data converge towards a shared representation as they grow in scale and capability, but fetal ultrasound differs from natural images in its noise and fine anatomical structures, raising the question of whether this convergence holds in fetal ultrasound. We compare the frozen representations of 18 public foundation models, spanning diverse architectures, pretraining objectives and pretraining data, on four public fetal ultrasound cohorts, using global (centred kernel alignment, CKA) and local (CKNNA) measures of representational similar

---

### [436] ChiVI: Plug-and-Play Chirality Injection via Signed-Volume Features for Molecular Foundation Models

**链接**: https://arxiv.org/abs/2612.19982
**作者**: Runhan Shi and Yi Jiang and Gufeng Yu and Letian Chen and Zhicheng Zhang and Yang Yang
**来源**: cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Molecular chirality plays a central role in chemical and biological systems. Capturing chirality in molecular foundation models remains challenging because many pretrained representations lack an explicit mechanism for encoding reflection-sensitive geometry. Existing chirality-aware approaches typically rely on specialized architectures, making their stereochemical mechanisms difficult to transfer across pretrained backbones. We present ChiVI, a plug-and-play framework that injects chirality-aware representations into molecular foundation models. Its chiral cross-product layer constructs reflection-sensitive signed-volume features that are invariant under translations and proper rotations, while providing information that distinguishes mirror-related structures. We establish a benchmark of seven prediction tasks spanning central and axial chirality, covering configuration classification, enantiomer ranking, optical-rotation sign prediction, and electronic circular dichroism (ECD) spect

---

### [437] MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models

**链接**: https://arxiv.org/abs/2612.20369
**作者**: Dengzhe Hou, Kazunori D Yamada
**来源**: cs.LG cs.NE
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture baselines solved none of the 11 architecture and joint tasks, while coding agents passed up to 28 of 33 runs. In case studies, agents' architecture edits lifted Uni-Mol chirality AUROC from chance to above 0.87 and recovered overlapping cells in Cellpose-SAM, where fixed-architecture baselines failed. These results show that a model's input representation and output space bound what weight editing can repair. MSP makes the architecture an editable target for zero-gradient repair, and MSP-Bench offers a common protocol to test when joint edits are needed and whether they pres

---

### [438] In-Context Learning with Tabular Foundation Models and Problem Transformations for Multilabel Antimicrobial Prediction

**链接**: https://arxiv.org/abs/2608.30337
**作者**: Anuj Pal, Raunak Kumar, Dhruvi Solanki, Parikshit Pareek, Juhi Singh and Jitin Singla
**来源**: cs.LG q-bio.BM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [439] Right Numbers but Wrong Decisions in Medical Foundation Models

**链接**: https://arxiv.org/abs/2612.25097
**作者**: Arnesh Gade
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: We tested whether a medical foundation model applies a stated rule to correctly extracted numbers when evidence changes, and what repairs its errors. Methods: From 195 meta-analytic topics we built 632 held-out decisions. Each prompt supplied absolute risk reductions and 95% intervals and a rule: intervention if the lower limit reaches the patient's required benefit, comparator if the upper limit is below it, otherwise insufficient. MedGemma 2 E4B (4-bit) answered in grammar-constrained JSON with greedy decoding under prespecified hypotheses. Balanced selective revision accuracy (BSRA) averages accuracy on decisions that should and should not change. Results: With true/false fields for the two checks preceding the decision, the model read numbers correctly in 99.5% of answers but decided correctly in 387 of 632 (BSRA 63.0). Applying the rule in code to its extracted numbers would yield 631 correct decisions (exploratory). Writing each condition with its numbers raised BSRA 

---

### [440] Registers Are More Valuable Than You Think: Out-of-Distribution Robustness in Pathology Foundation Models

**链接**: https://arxiv.org/abs/2612.19635
**作者**: Timing Yang, Wenchao Han, Reyhan Kevser Keser, Xiaoxian Zhao, Sen Xiong, Alan Yuille 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-supervised foundation models have become the default starting point of computational pathology, yet their representations encode not only the tissue but also how the slide was stained and scanned, so that a downstream model trained on one source degrades on slides from another. Existing remedies either change only the colour of the image or require scanner labels, paired scans or costly retraining of the foundation model. Yet the foundation models themselves may offer an alternative. As Vision Transformer-based models, they output registers, extra tokens that absorb internal noise and are routinely discarded. We ask whether this output is useful under distribution shift. To this end, we analyse how the tokens of pathology foundation models respond to controlled changes in acquisition, and find that the registers are robust to distribution shift while retaining the tissue information. We further propose register attention, a lightweight module that learns the useful information fro

---

### [441] Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap

**链接**: https://arxiv.org/abs/2612.20089
**作者**: Xu Lin and Zhifeng Shen and Weifu Fu and Jinlong Peng and Zixu Wang and Zehai Niu and Yanfei Zhang and Ming Ma and Ruilin Yao and Haoran Xu and Zixiang Wang and Chonghan Liu and Yunhang Shen and Xiawu Zheng and Yong Liu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a model misreads a plot, should it inspect the legend at higher resolution or spend more time reasoning about the curves? The answer depends on which evidence the model has retained and how it uses that evidence. We survey visual reasoning as compute-constrained active perceptual inference, a sequence of decisions about what to observe, what to retain, and when to answer. This perspective connects five areas of research across multimodal training, latent reasoning, agentic vision, video understanding, and inference efficiency. We analyze how training signals can favor shortcuts, when latent states lose visual information, what bounded memory can preserve for future queries, and when another reasoning step can reduce accuracy. Our survey draws on 48 selected foundational works, 991 preprints indexed from May to November 2026, and 127 open-source repositories. Across 20 benchmarks, we distinguish tests of text-only performance from comparisons that change the visual evidence while k

---

### [442] Recurrent In-Context Learning for Tabular Foundation Models

**链接**: https://arxiv.org/abs/2610.14998
**作者**: Tejas Vaidhya, Gaurav Sahu, Ishita Sanjay Hiremath, Irina Rish
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [443] MyoBench: Benchmarking Surface Electromyography Foundation Models

**链接**: https://arxiv.org/abs/2611.08199
**作者**: William Raftery, Pranav Mamidanna, Konstantinos Barmpas, Stefanos Zafeiriou, Dario Farina
**来源**: cs.LG q-bio.NC
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [444] OrganLens: Organ-Specific Representation Learning for CT Foundation Models

**链接**: https://arxiv.org/abs/2607.25164
**作者**: Zhixuan Ge, Anqi Li, Sadeer Al-Kindi, Hanwen Xu, Wei Qiu
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [445] Earth Observation Foundation Models for Terrestrial Ecohydrology: From Representation Learning to Process Inference

**链接**: https://arxiv.org/abs/2608.15282
**作者**: Yi Yu, Jian Peng, Yucheng Lin, Trevor F. Keenan, Thomas F. A. Bishop
**来源**: cs.LG cs.CV physics.bio-ph
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [446] AnoCalib: Unified Anomaly-aware Feature Calibration for Zero-shot Industrial Anomaly Detection

**链接**: https://arxiv.org/abs/2612.23687
**作者**: Tianyi Ma, Feng Xue, Dayou Huang, Xurui Li, Shilei Zeng, Yuyi Tian 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Zero-shot industrial anomaly detection (ZSAD) aims to localize industrial defects without requiring training data from target domains. Its performance hinges on powerful vision foundation models (VFMs), coupled with scoring mechanisms that measure either cross-image region discrepancy (e.g., MuSc) or image-text similarity (e.g., WinCLIP). These scoring strategies ultimately depend on the extent to which VFM features can discriminate anomalies from normal ones. However, VFMs are primarily optimized for semantic recognition of common object categories, and they lack the inherent capability to perceive and represent the wide variety of visual anomalies existing in industrial scenarios. To address this issue, we propose Anomaly-aware Feature Calibration, short for AnoCalib, a plug-and-play and test-time learnable method for boosting ZSAD via enhanced normal-abnormal discrimination. It integrates three key parts: (i) a test-time trainable adapter that injects anomaly awareness into VFMs; (i

---

### [447] Conditional Benefits of Pretraining for Seismic Monitoring: A Systematic Evaluation

**链接**: https://arxiv.org/abs/2612.20419
**作者**: Wang Xinghao and S. Mostafa Mousavi
**来源**: cs.LG physics.geo-ph
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained foundation models (PFMs) have outperformed conventional deep learning methods in many scientific fields owing to their generality across tasks and data, and the seismology community has begun to apply them to seismic monitoring. However, the contribution of pretraining itself has not yet been evaluated systematically and rigorously. Here we compare each pretrained model with its randomly initialized counterpart of the same architecture and with a no-backbone baseline, on the single-station tasks of phase picking, origin time estimation and epicentral distance estimation. The evaluation covers five adaptation methods, four data levels, and models pretrained on text, speech, time series and seismic waveforms. We find that the value of pretraining is conditional: it helps when downstream labels are scarce, the backbone is frozen, or the test data are out of distribution. With abundant in-distribution labels and a trainable backbone, a randomly initialized model can reach the sa

---

### [448] APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution

**链接**: https://arxiv.org/abs/2612.20788
**作者**: Jinhao Li, Xiaotian Qiu, Shan Huang, Jinchen Han, Chenxi He, Chao Yu 等 (9 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cloud-based foundation models have become a powerful reasoning backbone for robot-use agents (RUA), but repeated API calls incur substantial costs and latency. Model collaboration offers a promising alternative by delegating routine decisions to a smaller model while invoking cloud big models when needed. Existing collaboration methods follow two main strategies. (1) Generate-then-verify methods use edge models to generate candidate responses for cloud verification, incurring additional computation from sampling multiple candidates. (2) Route-then-generate methods use a dedicated router to select between edge and cloud models before generation, adding latency to each decision. These overheads introduce additional computational and latency costs under the resource constraints of edge deployment for robot-use agents. To address these issues, we present APXInf-RACE with three contributions: (1) Importance-Guided Routing Search. We organize planning, periodic invocation, and tool-error rec

---

### [449] Simulating Patient Trajectories at Health-System Scale with a Generative EHR Foundation Model

**链接**: https://arxiv.org/abs/2612.19656
**作者**: Pawel Renc, Florent Pollet, Matthew McDermott, Pedram Heidari, David W. Bates, Arkadiusz Sitek
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative electronic health record (EHR) foundation models simulate time-ordered future clinical trajectories from which event probabilities can be estimated. Using EHR data from a source population of more than 6 million patients at Mass General Brigham (MGB), we pretrained one generative model, ETHOS, on eligible adult records from 2000 through 2024 and evaluated it without task-specific fine-tuning across 43 acute-care tasks spanning outpatient, emergency, inpatient and intensive care. For post-cutoff prediction times and outcome windows (2025-2026), ETHOS derived each risk as the share of resolved simulated trajectories containing the outcome across returning patients, held-out patients and patients at a community hospital whose records were excluded from training. Against a benchmark of 43 task-specific models selected with MEDS-TAB AutoML, ETHOS matched or exceeded discrimination on 40 tasks in returning patients and all 43 in each of the other two cohorts, sustaining 1-year off

---

### [450] Synthetic Relational Priors (SRP) for Enhancing Relational Foundation Model Pretraining

**链接**: https://arxiv.org/abs/2612.23023
**作者**: Xuanming Hu, Kyaw Hpone Myint, Pragya Srivastava, Alexandre G.R. Day, Pranab Mohanty, Giri Iyengar
**来源**: cs.DB cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Privacy restrictions make large-scale access to real-world relational databases difficult, creating a critical data bottleneck for pretraining Relational Foundation Models (RFMs). While synthetic generators like PLUREL offer a workaround by creating databases from scratch, their simplified treatment of foreign-key connectivity, temporal dynamics, and missing values fails to capture the complex structural and distributional patterns of real datasets. To address this, we propose Synthetic Relational Priors (SRP), a novel framework for synthesizing relational databases that jointly models graph geometry and data distributions. SRP captures heterogeneous foreign-key connectivity using degree-corrected popularity parameters, models irregular temporal dynamics through continuous event-time sampling, and generates informative missingness using mixed mechanisms. Our results confirm that SRP successfully replicates real-world heavy-tailed topological structures, bursty temporal patterns, and di

---

### [451] SignEcho: Asymmetric Unification and Bidirectional Verification for Sign Language Recognition and Generation

**链接**: https://arxiv.org/abs/2612.20616
**作者**: Chang Liu, Niccol\`o Biondi, Ke Han, Gloria Isotton, Teng Long, Feng Xue 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Unified Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent efforts to unify sign language recognition and generation typically adopt a shared motion representation, either discrete tokens or continuous features. However, the two tasks have different modeling requirements, as recognition benefits from continuous features that keep the fine hand details separating similar signs, whereas generation favors discrete tokens that select one of the many valid motions of a gloss. Moreover, existing unified models largely focus on joint training, leaving their complementary capabilities underutilized at inference time. We introduce SignEcho, an asymmetric unified framework that addresses both limitations within a single language model. SignEcho uses continuous motion features for recognition and discrete motion tokens for generation. Because both directions share one model, SignEcho can perform training-free self-verification, where the model checks its own candidates in both directions, rescoring candidate glosses by how well they agree with the

---

### [452] Many Views, but When? Fusing Echocardiography Views During or After Pretraining

**链接**: https://arxiv.org/abs/2612.21841
**作者**: Simon B\"ohi, Andrea Agostini, Max Kr\"ahenmann, Julia E. Vogt, Thomas M. Sutter, Ece Ozkan
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cardiovascular diseases are the leading cause of death worldwide, and echocardiography is a cornerstone of their diagnosis. An echocardiography study consists of many videos that show the same heart from different views. In clinical practice, many diagnoses rely on the combined information of multiple views. Foundation models are now the state of the art for analysing these videos. However, they are pretrained on single images or videos. The views of a study are combined only later, when the model is adapted to a downstream task. Whether the views should be fused already during pretraining remains largely unexplored. To answer this, we propose $\textbf{LA}$VideoMAE, a masked video autoencoder that fuses the videos of a study already during pretraining. As a single-view counterpart, we pretrain VideoMAE$^+$, which differs only in the cross-view fusion. We compare fusion during pretraining with two common alternatives: fusing the views in a prediction head, and averaging per-video predic

---

### [453] ToMATOS: Tokens Meaningfully Aligned to Object Semantics

**链接**: https://arxiv.org/abs/2612.24770
**作者**: Shubham Dokania, Nhi Pham, Philipp Slusallek, Bernt Schiele, Jonas Fischer
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fixed-grid tokenization in vision transformers partitions images independent of their visual structure and disregard visual boundaries. This mismatch to actual image semantics limits their representation ability, with information of different object and background features bleeding into a single token. We introduce ToMATOS, an efficient, differentiable tokenization framework that represents images using content-adaptive region tokens with granular control. ToMATOS combines a lightweight feature extractor with a GPU-efficient feature clustering, resulting in a flexible and semantically meaningful tokenizer. We evaluate ToMATOS on supervised image classification and distilled vision foundation models of DINO variants over zero-shot segmentation tasks. In experiments ToMATOS demonstrates improved boundary alignment and attribution faithfulness, while retaining classification accuracy. Notably, distilled region-token models outperform their foundation-model teachers, e.g. DINOv3, and their

---

### [454] Predict and Intervene: What Interventional Training Adds to a Tabular Foundation Model

**链接**: https://arxiv.org/abs/2612.22012
**作者**: Andrija Petrovi\'c, Vasilije Todorovi\'c, Andreja Andreji\'c, Milo\v{s} Mili\'cevi\'c, Emilija Stevanovi\'c
**来源**: cs.LG stat.ME stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models predict p(y|x), but questions about tables are often interventional. We ask what interventional training adds to such a model. We add 1.2M zero-initialised parameters for intervention state, experimental-row flags and column labels to TabPFN-3.5, and train all weights for one million steps on a prior over structural causal models with paired factual and intervened units. The same weights can thus be compared with their exact starting point, used as a plain S-learner, or queried with do(.); prediction-only controls probe the role of the prior. We compare with fourteen baselines and with simple estimators given the same side information, on synthetic, semi-synthetic and physical benchmarks, two built after the model was final. The trained model (IPFN) estimates effects markedly better than its starting point on six of eight Do-PFN benchmark families, more so where covariate overlap fails, and better than classical and most amortised estimators. Most of the gain 

---

### [455] Surya 2.0: Beyond 3 Million Tokens - A Multimodal Foundation Model for Full Resolution Heliophysics

**链接**: https://arxiv.org/abs/2612.19091
**作者**: Sujit Roy, Johannes Schmude, Ata Akbari Asanjan, Thorsten Kurth, Rohit Lal, Kshitiz Mandal 等 (10 人)
**来源**: cs.LG astro-ph.IM astro-ph.SR cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Context length remains a fundamental bottleneck for vision foundation models operating on high-resolution imagery. Current architectures rarely exceed 1M tokens, forcing practitioners to downsample inputs at the cost of fine-grained spatial information. This limitation is particularly acute in heliophysics, where satellite instruments record full-disk solar observations at native $4096 \times 4096$ resolution across $13$ channels, and downsampling discards the small-scale magnetic structures and localized dynamics critical to understanding solar phenomena. In this work, we present the first vision foundation model for heliophysics trained at native 4K resolution on approximately $15$ years of multimodal solar data ($257$ TB) spanning eight extreme ultraviolet channels and five magnetic field and velocity products from the Solar Dynamics Observatory (SDO). We adapt MultiMAE with a dual-view formulation: $25\%$ of tokens are observed directly, while the remaining $75\%$ are replaced with

---

### [456] RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation

**链接**: https://arxiv.org/abs/2612.20098
**作者**: Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang, Chao Ren 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Remote sensing (RS) captures the dynamic world at large spatial scales with fine-grained details, and supports a broad spectrum of tasks spanning perception, understanding, prediction, and generation. However, existing RS foundation models each cover only a subset of these tasks, leaving the cross-task spatiotemporal regularities that connect them largely unmodeled. Moreover, world models developed for natural scenes cannot be directly transferred to RS due to its densely co-existing targets, tightly coupled spatiotemporal interactions, and broad scales ranging from sub-meter to kilometers and from seconds to decades. To address these gaps, we propose RingMo-World, an RS world modeling framework that couples representation learning with generative modeling through two components. The world representation model (WR-Model) integrates a hypergraph correlation module with a spatiotemporally decoupled self-attention design under a Joint Embedding Predictive Architecture, and is pre-trained 

---

### [457] RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

**链接**: https://arxiv.org/abs/2612.25122
**作者**: Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang, Zihuan Peng 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorization rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built on continuous simulation environments, RoboRSIBench comprises 30 dynamic, time-critical, and mobile manipulation tasks across kitchen, biological laboratory, and supermarket domains, organized into a three-tier skill-dependency directed acyclic graph (DAG) with fine-grained physical verification. Under a two-stage Playground-Exam protocol, agents allocate a 6,000-control-step practice budget with graded reset feedback, freeze updated experience as versioned snapshots, and undergo isolated singl

---

### [458] REFORM: Read-Only Error-Weighted Fusion of Regional Maps for Medical Vision-Language Segmentation

**链接**: https://arxiv.org/abs/2612.19192
**作者**: Tahir Miri, Arhun Abdullazade, Gautam Machiraju, Sanmi Koyejo, Christoph Lippert
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The growing adoption of internally hosted large language models (LLMs) and vision-language models (VLMs) by healthcare institutions points towards a future in which institutionally maintained foundation models become standard clinical AI infrastructure. In this setting, to preserve data privacy, operational stability, and the integrity of validated clinical workflows, any downstream application must be able to extend existing models without fine-tuning, retraining, or modification. However, existing medical image segmentation methods rely predominantly on backbone fine-tuning or internal adaptation, limiting their applicability under such constraints. We introduce REFORM, a read-only segmentation framework that operates exclusively outside pretrained medical VLMs. A lightweight trainable plug-in transforms frozen visual and textual representations into regional segmentation predictions and pixel-wise error estimates. At inference, overlapping image regions are encoded, and their predic

---

### [459] ARStereo: Rethinking Monocular Geometry Priors for Zero-Shot Non-Lambertian Stereo Matching

**链接**: https://arxiv.org/abs/2612.21621
**作者**: Zhiyue Zhang, Muxin Liu, Xiaoyang Lyu, Xiaojuan Qi
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent stereo foundation models, enabled by large-scale training data and pretrained visual representations, have demonstrated strong zero-shot generalization across diverse scenes. Nevertheless, they remain unreliable on non-Lambertian surfaces, such as reflective and transparent objects, where view-dependent appearance makes binocular correspondence inherently ambiguous. Although targeted training data can improve performance in these challenging regions, excessive specialization may compromise the general matching capability of stereo foundation models. To address this challenge, we propose ARStereo, a framework that combines complementary model-level and data-level designs. At the model level, we introduce a Monocular-to-Stereo Adapter (M2SA), which transforms intermediate representations from a frozen monocular depth foundation model into multi-scale, matching-aware structural features before cost-volume construction. We further incorporate surface-consistency guidance into recurr

---

### [460] What Validation Misses: Evaluating Low-Rank Adaptation of DINOv2 for Aerial Semantic Segmentation

**链接**: https://arxiv.org/abs/2612.24184
**作者**: Amirmohammad Montazeri, L. Minh Dang, Hyeonjoon Moon
**来源**: cs.CV eess.IV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models such as DINOv2 are adapted to aerial image segmentation by full or parameter-efficient fine-tuning, such as low-rank adaptation (LoRA). Choices between them are usually made, and often reported, on validation, because benchmarks such as LoveDA withhold test labels. We test whether validation conclusions hold on held-out test areas by adapting a frozen DINOv2 with LoRA, varying rank, backbone size, labeled fraction and decoder head, against full fine-tuning. Configurations are trained three times, and all 103 LoveDA runs are scored on the official test server, none chosen on test. On LoveDA test, validation conclusions about small differences fail: each rank doubling adds 0.41 points of mean intersection over union on validation but 0.06 on test, full fine-tuning, below LoRA on validation, is 0.98 points above it on test, and LoRA's gain over the frozen model no longer grows with model size. Validation and test scores correlate at 0.80 across all runs but 0.05 within t

---

### [461] A foundation model of visual brain activity across modalities and species

**链接**: https://arxiv.org/abs/2612.24909
**作者**: Dongyang Li, Fan Ye, Liyuan Wang, Xiaoxuan Jia
**来源**: cs.CV q-bio.NC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potentials. With repetition-averaged embeddings, top-1 image retrieval accuracy among 200 candidates reaches 96.3% on THINGS-EEG2 and 81.2% on THINGS-MEG. Under a common linear read-out protocol, NeuroPlato achieves the highest encoding scores among the models tested on six benchmarks. Both decoding and encoding improve as the training corpus grows. NeuroPlato also predicts neuronal responses in each of two held-out macaques from human recordings, electrode descriptors and unlabelled target responses wit

---

### [462] Privileged Semantic Information Bottleneck for Efficient Low-Light Image Enhancement

**链接**: https://arxiv.org/abs/2612.19553
**作者**: Lidong Xie, Ju Dai, Yang Shen, Wei Zhou, Feng Zhou, Zhen Song 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Low-light image enhancement (LLIE) remains challenging due to the severe ambiguity in under-exposed observations, where local image evidence is often insufficient for recovering reliable structures, textures, and illumination layouts. Recent methods leverage foundation models to provide semantic priors, but typically inject high-dimensional pretrained features into enhancement networks, introducing task-irrelevant semantics, backbone-specific fusion designs, and substantial computational overhead. In this paper, we propose PSIB, a Privileged Semantic Information Bottleneck framework for efficient LLIE. Instead of directly using foundation-model features, PSIB treats them as privileged information available only during training and compresses enhancement-relevant semantics into a compact stochastic bottleneck posterior. A teacher network learns this privileged posterior with access to frozen foundation-model embeddings, while a lightweight student prior generator predicts the posterior 

---

### [463] Separate Changes from Differences: Common-Feature Learning for Multimodal Remote Sensing Change Detection

**链接**: https://arxiv.org/abs/2612.23991
**作者**: Kan Wei, Jiahui Cui, Enze Zhu, Yichang Luo, Haoran Zhou, Lei Wang 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal change detection is essential for Earth observation yet remains challenging due to pervasive spatial misregistration and domain discrepancies. Existing approaches either address these issues in isolation or struggle to exploit Vision Foundation Models (VFMs) under severe cross-sensor domain shifts. We propose CoReFlow, a unified framework that bridges cross-sensor gaps by coupling common-feature representation learning (CFRL) with bidirectional flow matching. In CoReFlow, a generative reconstruction paradigm with dual modality-specific decoders and a re-encoding consistency loop drives a frozen VFM to distill modality-invariant features during training, while all generative components are discarded at inference, therefore incurring zero additional cost. Furthermore, a mutual flow matching (MFM) module performs symmetric spatial alignment to eliminate single-anchor bias, while a parameter-free similarity-guided token exchange (SGTE) mechanism suppresses pseudo-variations. Exp

---

### [464] SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision

**链接**: https://arxiv.org/abs/2612.23533
**作者**: Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing geometry foundation models carry priors from natural scenes that transfer poorly to the colon, but real colonoscopy video lacks the ground-truth labels needed to adapt them. We present SemiColon, a synthetic data pipeline that produces colonoscopy video with both realistic appearance and exact labels. First, we simulate endoscope trajectories through colon segments of CT colonography scans to produce exact depth and camera labels. Second, a video generation model conditioned on this depth produces clips with the appearance of real colonoscopy, but with only approximate geometry. Then, we fit surface materials to the generated frames and re-render each clip on the segmented geometry, giving the training images realistic appearance and exact geometry and material labels. We fine-tune the multi-view geometry model D\'ej\`a View on 25,000 SemiColon clips to obtain DV-Colon, which predicts depth, camera poses, relative albedo, and specular highlights from endoscopic video. DV-Colon

---

### [465] PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

**链接**: https://arxiv.org/abs/2612.20216
**作者**: Calvin Joyce, Vela Benedicto, Jake Honma, Thejo Tattala, Florian Richter, Tania Morimoto 等 (8 人)
**来源**: cs.RO cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robot foundation models can be fine-tuned on teleoperated demonstrations, and a demonstration records whatever force the operator applied. Most teleoperation inter- faces return no force, so operators apply more force than the task needs. This extra force can break a fragile object, and even when it does not break, the extra force ends up in the training data. When two hands hold one object, what matters is the internal force between the hands, since too little lets the object slip and too much crushes it. Feedback of grip force or vibration at each hand cannot render this force between the hands, and existing interfaces that render each hand's full force vector are grounded to a table or worn on the body. PHABS (Portable Haptic Assisted Bimanual System) is a 1.94 kg handheld device that renders the grip force at each hand and the internal force between the hands. It is self-grounded, with each hand pushing against the other. In a study with ten operators and a simulated bimanual follo

---

### [466] Same Glass, Different Risk: Scanner Shift Destabilises Foundation-Model Survival Risk Groups

**链接**: https://arxiv.org/abs/2612.19138
**作者**: Sandeep Manandhar, Ajay Rajaraman Subramanian, Julia Liu, Vaishnavi Putcha, John S. Jun, Tilak Pathak 等 (8 人)
**来源**: cs.CV cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A patient's prognostic risk group should not depend on which scanner digitised their slide. Scanner robustness of pathology foundation models (FMs) is gauged by discrimination or scanner predictability, not by whether a patient's risk group changes. We study HPV-associated oropharyngeal cancer slides digitised on three scanners (n=303) and an external cohort scanned on two (n=243). Agreement is Cohen's $\kappa$ between a patient's risk groups on two scans of the same slide, at a cutoff fixed on the training scanner. Across thirteen FMs, rescanning silently moves patients across the cutoff, dropping agreement to chance for some FMs with attention-based pooling ($\kappa$=0.00), while the median C-index changes by at most 0.01. An outcome-free, tile-level nearest-neighbour score of scanner bias separates stable from unstable FMs before survival training ($\rho$=-0.83). We fine-tune FMs with low-rank adaptation on TCGA slides under simulated scanner and stain variation, without paired scan

---

### [467] ScaleMore: Scaling Object Motion Representations for Robotic Manipulation

**链接**: https://arxiv.org/abs/2612.22658
**作者**: Shouwang Huang, Zihui Zhang, Jinxi Li, Hao Li, Yafei Yang, Peng Yun 等 (8 人)
**来源**: cs.RO cs.AI cs.CG cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> World action models often struggle with synthesizing redundant pixels rather than modeling object physical dynamics. To address this, we introduce ScaleMore, a new framework that shifts the focus from pixel generation to spatiotemporal, object-centric motion generation. Our approach comprises three key components: 1) an embodiment-agnostic spatiotemporal motion representation extracting object dynamics from 3D foundation models without cross-embodiment alignment; 2) a large-scale motion pretraining paradigm on unannotated, multi-source videos that exhibits predictable empirical scaling laws; and 3) a joint motion-action post-training integrating motion priors into downstream robot policies via bidirectional attention. By enabling anticipated object dynamics to guide action generation, ScaleMore significantly improves physical reasoning and control. Extensive experiments across diverse simulated and real-world manipulation benchmarks demonstrate that grounding robot policies in scalable

---

### [468] The Epistemological Ladder: descent for scale, ascent for understanding in AI-enabled biomedical research

**链接**: https://arxiv.org/abs/2612.19727
**作者**: Ernesto Damiani and Mariapia Abbracchio
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are rapidly entering biomedical research ahead of established evaluative standards. We show that life-science inference is stratified by epistemic value and formalize this as a three-rung Epistemological Ladder: theory-driven reasoning, interpretable machine learning, and opaque foundation models. Moving down the ladder for scale is often necessary; preserving scientific rigor requires retaining the instruments to climb back up. We define seven criteria for epistemic ascent and apply them to a published re-analysis of the terminated AMARANTH trial alongside a calibrated synthetic trial simulation. Both studies achieve only partial ascent and fail in complementary ways: simulation provides calibration unavailable in single trials, while clinical re-analysis supplies real-world cohort provenance. Finally, we propose concrete governance updates to reporting guidelines, emphasizing that declaring where machine inference stops is essential for trustworthy AI-assisted c

---

### [469] NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks

**链接**: https://arxiv.org/abs/2612.25112
**作者**: Borun Shi, Alfred Clemedtson
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. Neo

---

### [470] Mask First, Attribute Second: Training-free Joint Salient and Camouflaged Object Detection

**链接**: https://arxiv.org/abs/2612.19573
**作者**: Zhuo Dong, Chenxu Zhang, Lei Zhang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Joint salient and camouflaged object detection (JSCOD) aims to identify objects with distinct visual attributes using a unified model. However, existing methods typically rely on extensive annotations and require a predefined task during inference to activate task-specific predictions. In this paper, we propose Mask-Attribute Decoupling (MAD), a training-free framework to decouple the JSCOD task into task-agnostic foreground segmentation and context-guided attribute recognition. First, we propose Dual-Evidence Mask Selection (DEMS), which collects diverse mask candidates from multi-modal foundation models with multiple prompts, and then selects the optimal foreground mask based on complementary evidence. A multi-cue scoring module is designed to evaluate mask quality based on comprehensive scoring, while a reliability-guided re-ranking module is proposed to evaluate mask reliability based on external statistical priors. Second, we propose Relation-Grounded Attribute Assignment (RGAA), 

---

### [471] Token-Efficient Agent Skill Evolution via Adaptive Experience Selection and Empirical Convergence

**链接**: https://arxiv.org/abs/2612.20695
**作者**: Wenzhe Zhang, Jiaxin Qi, Jiaying Li, Baisheng Lai, Jianqiang Huang
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skill evolution effectively enhances foundation model agents by distilling execution feedback from target tasks into reusable operational rules. However, existing optimizers incur substantial token costs as they process training examples over multiple batches or epochs. We trace this overhead to sample redundancy from untargeted, repeated rollouts and process redundancy from continual revision and validation. To address these issues, we propose Skill Evolution with Selection and Empirical Convergence (Skill-SEC), a token-efficient closed-loop framework. Given a training set, Skill-SEC uses the current Skill and repair history to infer uncovered failure modes before execution and prioritize tasks that test them. It accepts edits when execution evidence supports their transferability and triggers termination once fresh-task outcomes under an unchanged Skill reach empirical stability, avoiding recurrent validation. Across four benchmarks and five foundation models, Skill-SEC achieves perf

---

### [472] UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control

**链接**: https://arxiv.org/abs/2612.23990
**作者**: Chenghao Liu, Haoyu Liu, WenKai Zhang, Yilun Sun, Yuanxiang Wang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video underst

---

### [473] Agreement in Disagreement: Probing Consensus Across Vision Foundation Model Paradigms and Tasks

**链接**: https://arxiv.org/abs/2612.23452
**作者**: Chinedu Nwoye, Alejandra Perez, Anita Rau, Jingpei Lu, Zhuohong He, Adam Schmidt 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When five vision foundation models spanning four training objectives (masked reconstruction, language alignment, contrastive self-distillation, joint-embedding prediction) look at the same image, do they see the same thing? We study this question across eight benchmarks, six experimental conditions, and over 680 controlled probe-training runs (each averaged over four seeds), arriving at three findings that challenge common assumptions. First, inter-model agreement is not a continuous quantity: it is binary-gated by training paradigm. DINOv2-B and DINOv2-L share CKA$\,\approx\,$1.00 despite a $3.5\times$ parameter gap, while cross-paradigm pairs fall to 0.05. An exhaustive pairwise analysis (all 10 pairs, 4 datasets) confirms that same-paradigm pairs \emph{always} reduce ensemble accuracy, while cross-paradigm pairs almost always improve it (35/36 positive, $p = 1.1\!\times\!10^{-5}$), closing a 16\,pp gap on CIFAR-100. Second, inter-FM disagreement reliably indexes sample difficulty ($

---

### [474] A multi-sequence MRI foundation model for rectal cancer assessment

**链接**: https://arxiv.org/abs/2612.23765
**作者**: Jia Yu, Qiong Ma, Liheng Liu, Danqi Sun, Jie Yuan, Jihong Sun 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rectal magnetic resonance imaging (MRI) guides rectal cancer management, yet qualitative interpretation suffers from inter-observer variability, while existing models remain task-specific or lack staging specificity. Here we present RectalFM, a disease-focused vision--language foundation model pretrained on 21,626 routine rectal MRI examinations and reports using hierarchical multi-sequence aggregation, multimodal supervision and random sequence dropout. Across 1,646 patients spanning internal, six external and prospective cohorts, frozen RectalFM outperformed generalist foundation models and fine-tuned vision transformers on 13 tumour-characterization tasks, achieving macro-averaged AUROCs of 0.775 internally, 0.713 externally and 0.804 prospectively. The same representations improved post-treatment complete response prediction alongside clinical covariates (AUROC, 0.740), enabled recurrence-risk stratification from pretreatment MRI and increased mean pathological staging accuracy acr

---

### [475] Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation

**链接**: https://arxiv.org/abs/2612.19876
**作者**: Junqi Yang, Dongping Chen
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip before the next action chunk arrives. We hypothesize that learning physical execution separately from action generation can improve control, reduce reliance on frequent upstream inference, and preserve the benefits of stronger guidance. To bridge this execution gap between black-box action generation (System 1) and low-level motor control (System 0), we introduce Sys0.5, a 319k-parameter, model-external sensorimotor executor that treats action chunks as motion guidance and adapts their execution through live proprioceptive feedback. In simulated 16-DoF LEAP Hand reorientation w

---

### [476] Self-Shot In-Context Learning for Robot-Use Agents

**链接**: https://arxiv.org/abs/2612.20074
**作者**: Qihao Zhao, Zeyang Guan, Yangyu Huang, Yalun Dai, Lingao Xiao, Rui Gong 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose foundation models can act as robot-use agents that control robots through in-context demonstrations without task-specific training. However, expert demonstrations must be collected for each task and robot, limiting their use when such data are unavailable. We propose self-shot in-context learning, in which a robot-use agent builds its own demonstration from experience during deployment. We introduce Self-Shot, which starts without a demonstration and alternates between execution and review. After each episode, it segments the trajectory into gripper interactions and uses before-and-after images to identify completed steps. It then composes these interactions with their executed actions into a demonstration, which it updates or retires based on subsequent experience. In this way, even failed episodes can provide useful examples for later attempts, without expert data, reward, environment-provided success signals, simulator state, or weight updates. We evaluate Self-Shot 

---

### [477] MTSFM: A Manufacturing Time-Series Foundation Model from Heterogeneous Industrial Data

**链接**: https://arxiv.org/abs/2612.21660
**作者**: Jongwon Kim, Minjun Son, Jaechan Lee, Juyoung Ha, Junhui Park, Samuel Yoon 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Domain-specific foundation models are emerging in fields such as finance and healthcare to improve task performance by learning from specialized data. However, foundation models for manufacturing encounter difficulties due to heterogeneous data sources and restricted access to process information. We introduce the Manufacturing Time-Series Foundation Model (MTSFM), which supports both process forecasting and fault classification. The model is developed through continual pretraining on manufacturing and related industrial time series that we collected and preprocessed. We screen 105 candidate datasets and apply a unified 4-stage preprocessing pipeline to prepare heterogeneous records for pretraining, yielding 65 contributing datasets across 11 manufacturing domains. Statistical and embedding analyses of samples from these data reveal differences from general reference data, motivating the development of a manufacturing-specialized foundation model. We also organize manufacturing evaluat

---

### [478] Multimodal Ophthalmic Diagnosis from Unimodal Foundation Priors with Limited Paired Data

**链接**: https://arxiv.org/abs/2612.21419
**作者**: Xinrong Zeng, Jianan Wei, Jiaxing Shi, Xujie Zheng, Xiaohui Song, Yujia Wang 等 (7 人)
**来源**: cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal ophthalmic diagnosis depends on complementary evidence, yet paired multimodal data are limited and available examinations vary across patients. Modality-specific ophthalmic foundation models provide strong priors, but directly fusing their heterogeneous representations can obscure modality-specific cues and amplify modality dominance. To address these gaps, we propose FOCUS, a Framework for Ophthalmic Cross-modal Unification with Supervision under limited paired data. First, FOCUS performs Evidence Decomposition to decompose foundation priors into modality-shared General Evidence and modality-specific Specialized Evidence, which are regularized by alignment and orthogonality constraints, promoting cross-modal semantic consistency and reducing redundancy. Second, we train a lightweight task-specific multimodal branch and use its output as a Synergy Anchor, against which the fused representation of the decomposed evidence is aligned to explicitly guide collaborative diagnosis.

---

### [479] Saturn: the frontier time-series foundation model for physical systems

**链接**: https://arxiv.org/abs/2612.23735
**作者**: Riccardo Maggioni, Pratik Jawahar, Jonas Petersen, Camilla Mazzoleni, Federico Martelli
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> No source on Earth produces more data than factories, 10,000 times more than all daily YouTube uploads combined, recorded to answer three important questions from a physical system: which operational regime it is in, whether it is drifting from nominal operation, and whether an event is coming. Most time-series benchmarks score value forecasting, rewarding statistical extrapolation suited to finance, retail, and web traffic rather than capturing the real physical dynamics that govern manufacturing, robotics, and energy infrastructure. A few others cover these three questions, but always one at a time, never together. The CAFE benchmark presented in this work closes this gap. Across sensor traces from 46 existing public datasets, a model's frozen representation is judged on how well it encodes the system dynamics needed to answer all three questions. Existing time-series foundation models do not learn better state representation for physical systems with scale, as those trained on hundr

---

### [480] Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

**链接**: https://arxiv.org/abs/2612.24999
**作者**: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi 等 (10 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support tra

---

### [481] Ask Twice: Turning a Frozen Quantile Forecaster into a Path Generator

**链接**: https://arxiv.org/abs/2612.23306
**作者**: Vladimir Poludnyakov, Alexey Zaytsev
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models forecast each future step separately, as a set of quantiles, but many decisions depend on the whole path: whether a peak crosses a limit or when it comes. Training-free methods couple the steps with a dependence estimated from the history, which ignores what the model expects for the coming horizon. We propose AskTwice, a training-free adapter that queries the frozen model twice, on the series and on its first differences. If two neighboring steps are each uncertain but their difference is not, they must move together, so the two forecasts give a target correlation for every pair of neighboring steps; the sampler keeps the forecast marginals and costs one extra forward pass. On targets observed after the release of every model we use (32 sources) and with 96 observations of history, AskTwice lowers the CRPS of the path maximum by 30% against the historical AR(1) copula, and by 15.5% against the same sampler fed with the historical correlation, which isolat

---
