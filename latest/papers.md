# 📑 论文索引 - 2026-12-22

共 169 篇论文

---

### [1] Language Differences in Large Language Model Responses to Personality Assessment using Situational Judgment Tests: Evidence for partial cross-language consistency of ChatGPT using a Situational Judgement Test (SJT) to measure personality

**链接**: https://arxiv.org/abs/2612.30924
**作者**: Maximilian Paul, Patrick Mussel
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Research on the output of large language models (LLMs) when prompted with personality measures developed for the assessment of human personality has pinpointed the problem of demanding introspection from a model designed to make predictions from context. In order to systematically study typical LLM behavior along a psychologically meaningful concept in a contextualized setting, we assess the output of a legacy model (GPT-3.5 Turbo) when repeatedly prompted over 100 calls with a Situational Judgement Test (SJT) developed for the measurement of Big-Five personality facets in humans in two language conditions (German vs. English). While no uniform mimicry of human derived SJT scores is observed, repeated calls appear temporally reliable. A Bayesian item-level model shows little evidence for a language effect on SJT-responses for three out of the Big-Five personality facets included. Additionally, descriptive facet ordering (O > C > A > E > N) repeats across language condition and posterio

---

### [2] Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning

**链接**: https://arxiv.org/abs/2612.30824
**作者**: Haoyu Wang, Guangyuan Dong, Xiaoguang Zhu, Jiachen Luo, Haoran Liu, Liang He
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time computation strengthens large language model reasoning only when the additional work changes the answer that the system ultimately returns, so deciding where and how much to recompute is central to compute-efficient inference. Existing methods face two challenges in making this decision. First, they target candidate correctness, continuation progress, or search coverage, yet a frozen selector can reject a repair or let a higher-scoring error replace a correct answer, so better generation does not by itself yield a better returned answer. Second, question-level allocation does not directly estimate the post-selection value of retaining a particular prefix and assigning it a continuation budget. To address the first challenge, we propose Recoverability-Aware Value of Computation (RAVEC), which learns the post-selection repair and damage of each prefix intervention from randomized same-parent interventions with a frozen generator and selector, and we prove a selector-gating iden

---

### [3] ND-DiagNet: Fusion modeling of multiscale rs-fMRI and LLM -driven clinical semantics for neurodegenerative disease diagnosis

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0031320326024519&hl=zh-CN&sa=X&d=8110338560664720680&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9edGx1GL_Dr_ZoFxZyTTNqki&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: G Li, R Chu, B Liu - Pattern Recognition, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> and clinical semantics driven by a large language model ( LLM ) for ND diagnosis. Specifically, we first … For clinical information, we employ an LLM to reconstruct structured clinical data into … We introduce an LLM to perform semantic

---

### [4] Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving

**链接**: https://arxiv.org/abs/2612.31105
**作者**: Jaeyeong Park, Changjo Lee, Myeonggyun Han
**来源**: cs.DC cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches. However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding. We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape. Our system predicts candidate acceptance and decoding-round cost to jointly select batch-wide drafting depth and per-request verification lengths, balancing expected token progress against speculation overhead. Fixed-shape verification, position-consistent token selection, and committed-prefix state management support reproducible execution across decoding rounds. On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. In a representative work

---

### [5] Linear Token Unlearning: A Zero-Dependency Framework for Multimodal LLM Unlearning

**链接**: https://arxiv.org/abs/2612.30720
**作者**: Hong kyu Lee, Ruixuan Liu, Li Xiong
**来源**: cs.CL cs.AI cs.CR
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine unlearning aims to eliminate the influence of designated training data from a model to preserve user privacy or remove unsafe content. For multi-modal large language models (MLLMs), this requires removing cross-modal and uni-modal knowledge; however, most existing MLLM unlearning frameworks only address the cross-modal case. Furthermore, these methods rely on external resources such as retain sets, auxiliary models, or human annotations to guide the unlearning process, significantly limiting their practical applicability. To address these shortcomings, we propose Linear Token Unlearning (LTU), a fast, resource-free token-level optimization framework capable of removing both cross-modal and uni-modal knowledge. LTU employs a first-order linear approximation to identify the tokens causally linked to the memorization of a given sequence in an efficient single-backward pass while avoiding the perturbation bias of prior brute-force scoring; it performs targeted token-level optimizat

---

### [6] LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information

**链接**: https://arxiv.org/abs/2612.30988
**作者**: Ge Zheng, Guangya Hao, Lea Karbevska, Alexandra Brintrup
**来源**: cs.MA cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Supply chain disruption recovery requires timely coordination among firms with partial information. We investigate large language model (LLM)-based coordination in simulated production recovery involving a buyer, supplier, and carrier. We evaluate three LLM-based multi-agent settings (baseline, decision aids, and decision aids with guardrails) against a rule-based benchmark using 192 disruption cases. Baseline LLM agents incur higher operating costs than the benchmark. The setting with decision aids reduces cost-inefficient recoveries but increases missed recovery opportunities. Guardrails reduce costs relative to decision aids alone, but identifying the least-cost recovery package remains challenging. This highlights the importance of information acquisition and action constraints.

---

### [7] MINT: Online Monitoring of Model Internals During Distributed LLM Training

**链接**: https://arxiv.org/abs/2612.29748
**作者**: Sixian Xiong, Nengneng Yu, Yibo Zhao, Wei Wang, Zaoxing Liu
**来源**: cs.LG cs.DC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretraining a large language model takes weeks, yet operators still judge it by loss curves and occasional benchmarks that can miss a fault confined to a single layer or expert. Model internals carry much richer information, but monitoring them continuously requires moving large, sharded tensors off the GPU without slowing down training. We present MINT, a system for online monitoring of model internals in distributed training. Our key observation is that training is periodic. The windows in which device-to-host copies do not interfere with training recur in every iteration, and MINT learns online how much data each window can carry. On three MoE models with up to 32 H100 GPUs, MINT adds 0.002-1.94% overhead per signal, versus 7.53-71.42% for hook-based tools. Its signals track downstream performance better than validation loss (Pearson 0.809-0.861 vs. 0.670) and catch an injected corruption and a reproduced expert-duplication bug at the first affected iteration, while training loss ch

---

### [8] ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows

**链接**: https://arxiv.org/abs/2612.30585
**作者**: Yuanjun Li, Dapeng Li, Lingming Zeng, Shengtao Zhang, Rong Shen, Mingchao Zhang 等 (10 人)
**来源**: cs.MA cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model multi-agent workflows increasingly use reinforcement learning to optimize specialized agents toward a shared system-level objective. This raises a fundamental question of what should be shared across agents and what should remain agent-specific. Existing parameter-sharing strategies either force multiple agents to update the same adaptation parameters or separate their adaptations entirely, creating a tension between parameter reuse and individual adaptation. To this end, we propose Agent-Specific Parameter-Efficient Core Tuning (ASPECT), which separates shared task-aligned adaptation structure from agent-specific parameter updates. ASPECT constructs a shared adaptation space from task calibration data and assigns each agent a compact private core within this space. This design allows agents to reuse common task structure while retaining distinct parameter adaptations and workflow-level coordination. Extensive experiments on Math and Code tasks demonstrate that ASP

---

### [9] Spec2Track: Compiling Multimodal Specifications into Deterministic Behavior-Tracking Software

**链接**: https://scholar.google.com/scholar_url?url=https://www.biorxiv.org/content/biorxiv/early/2026/12/09/2026.12.06.771725.full.pdf&hl=zh-CN&sa=X&d=17500891933517498426&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9efOCqOUwOE4dPhG5v8V29TW&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=9&folt=kw-top
**作者**: JK Chen, X Song, CI Lin, J Krizan, A Bertram… - bioRxiv, 2026
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Invoked once during development and refined through closed-loop visual review, a multimodal large language model ( MLLM ) compiles those constraints into frozen classical vision software carrying no neural weights, stochastic calls, or network

---

### [10] DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents

**链接**: https://arxiv.org/abs/2612.30014
**作者**: Wenxin Xu, Chen Jason Zhang, Xiao-Yong Wei, Yuanfeng Song
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is difficult because the policy and harness control separate strategies, yet each update changes the problem faced by the other. In this paper, we cast their interaction as a common-payoff game in which each side is improved against the other's current configuration. The idealized fixed point of this coupling is a mutual best response, a Nash equilibrium of this game. We therefore introduce DuetHarness, which implements this coupling by alternating learned updates analogous to approximate best-response steps. With the policy frozen, the editor learns to revise the harness from rollout feedback; with the harness fixed, the policy adapts to it by training against both the current and historical harn

---

### [11] Tracing Epistemic Change in Software Interoperability Models and Methods: A Bibliometric and LLM-Assisted Full-Text Analysis

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchsquare.com/article/rs-11986001/latest.pdf&hl=zh-CN&sa=X&d=8822874695187685745&ei=HWEpa_rgON7GieoP68-u0Ak&scisig=AC6f9eeFc9liJorLBw21HZlQ33f2&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=2&folt=kw-top
**作者**: AC Wardhana, A Amrulloh, AR Bahtiar, AJT Segara
**来源**: 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> large language model (LLM)-assisted full-text analysis complement each other in tracing epistemic change across software interoperability models … Real-corpus classifications are anchored by verbatim quote matching and multi - model

---

### [12] VideoAHE: Annotation-Free Harness Evolution for Multi-Task Video Understanding

**链接**: https://arxiv.org/abs/2612.30523
**作者**: Wenhao Zhang, Jiaqi Ma, Yuxuan Chen, Kuanwei Lin, Ge Li
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The performance of multimodal large language model (MLLM) systems on video understanding depends on both the model and its harness. Recent work employs a coding agent to iteratively propose, evaluate, and retain harness variants. However, current methods face three limitations: overfitting to a single pre-selected dataset, yielding dataset-specific rather than generalizable gains; lacking prior knowledge to navigate vast search spaces and open-world exploration; and retaining revisions whenever repairs outnumber regressions, regardless of actual capability gains. To address these issues, we propose VideoAHE, a framework that evolves video harnesses directly from unannotated videos. For video question answering, temporal grounding, and retrieval, it automatically generates and verifies evidence-grounded tasks from raw videos. Evolution then proceeds in two stages: an exploration stage actively interacts with the open world, examining the impact of individual component modifications befo

---

### [13] Pre-registered tests of solid-state-physics-inspired LLM compression: a cluster-level negative result at small-language-model scale

**链接**: https://arxiv.org/abs/2609.34292
**作者**: Jun-qiang Lu
**来源**: cond-mat.dis-nn cond-mat.mtrl-sci cond-mat.other cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [14] Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning

**链接**: https://arxiv.org/abs/2612.31065
**作者**: Haosheng Chen, Yun Hua, Xiangfeng Xu, Wenhao Li, Xiangfeng Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Encouraging longer chains of thought is a common design practice for improving LLM reasoning. However, recent studies show that thinking more can backfire. In response, prior studies have typically employed augmented reasoning strategies to enhance performance. While these approaches often improve reasoning robustness and yield higher accuracy, they may also generate excessively long chains, which introduce redundant checks, demand disproportionate reasoning effort, and ultimately lead to inefficient consumption of cognitive resources. This paper introduces Adaptive Reasoning via Cognitive Allocation (ARCA), a structured reasoning framework that adaptively allocates cognitive resources across reasoning phases based on their reasoning state, thereby mitigating the efficiency-accuracy trade-off. The core idea of ARCA is to structure the reasoning procedure into classified phases, while grounding the process and suppressing incoherent drift. Within each phase, ARCA generates candidate dir

---

### [15] Ask Less, Ask Right: Evaluating Multi-Turn History Taking in Single- and Multi-Specialty Clinical LLM Agents

**链接**: https://arxiv.org/abs/2612.30413
**作者**: Aniruddha Mukherjee, Adithya Ubaradka, Hrishikesh Haritas
**来源**: cs.CL cs.AI cs.CE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM doctors are increasingly popular due to their accessibility, speed and low cost. However, most benchmarks evaluating them are exam-style MCQs - where the full case history is available ab initio and 4 options are provided. Whereas, in the real clinics, patients arrive with an initial complaint, and clinicians ask questions to uncover key case information to make a diagnosis i.e. a multi-turn conversation. Several works examine the drop in performance from exam-style benchmarks to realistic multi-turn settings without 4 answer choices (i.e. free text evaluation). Recently, Multi-agent clinical LLM frameworks, which mimic a hospital -- with various agents specializing in different fields of medicine -- have emerged as the new standard for LLM medical diagnosis. However, Multi-agent frameworks have only been evaluated on exam-style benchmarks. Remedying this, we measure the deterioration of single and multi-agents when switching from these benchmarks to the realistic multi-turn free t

---

### [16] Physics Checks Expose, but Forced Repair Fabricates: Auditing LLM Extraction of Perovskite Solar Cell Data with a Deterministic Provenance Gate

**链接**: https://arxiv.org/abs/2612.29853
**作者**: Hong Cuong Nguyen, Dinh Long Do
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to build materials databases from the literature, often testing extracted records against physical rules and asking the model to repair failures. We tested this safeguard on 15,139 device records from 1,785 open-access perovskite solar cell articles. Deterministic rules flagged 462 records (3.05%). An inverse-probability-weighted audit of a stratified 100-paper gold set showed that 71.56% (95% CI 56.31-85.46%) of flagged records faithfully reproduce source-article inconsistencies, whereas 44.74% (33.41-56.30%) of unflagged records carry silent errors, mostly scope over-extractions invisible to single-record rules. Under forced repair, arm-blind dual adjudication classified 91.28% of GPT outputs (272/298) and 85.33% of Qwen outputs (128/150) as constraint-satisfying fabrication: values changed to pass the current-voltage identity while contradicting the source, even for mismatches of at most 2%. Adding only an abstention option left 17.

---

### [17] Rank-Aware Differentially Private Release of Listwise Preferences for LLM Alignment

**链接**: https://arxiv.org/abs/2610.37682
**作者**: Junwei Chen, Manjiang Yu, Pengpeng Qiao, Yang Cao
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [18] TACO-KAN: An auditable malware detector based on LLM -grounded ATT&CK concepts and a monotone Kolmogorov–Arnold verdict

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2214212626003868&hl=zh-CN&sa=X&d=5046745672836986920&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9ef8FbIRzErNCGlMiaU8DuCk&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: M Tawfik, IS Fathi - Journal of Information Security and Applications, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Static malware detectors reach very high accuracy on public benchmarks, but they explain their decisions, if at all, through low-level features, and their accuracy decreases as malware evolves. In this paper, we propose TACO-KAN, a malware

---

### [19] Conformity Dynamics in LLM Multi-Agent Systems: The Roles of Topology and Self-Social Weighting

**链接**: https://arxiv.org/abs/2601.05606
**作者**: Chen Han, Jin Tan, Bohan Yu, Wenzhen Zheng, Xijin Tang
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [20] Fast Reward Evaluation in Reinforcement Learning via Simulation Optimization

**链接**: https://arxiv.org/abs/2612.29901
**作者**: Haosheng Chen, Junkai Zhao, Yun Hua, Xiangfeng Wang, Jun Luo
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) plays an increasingly critical role in modern artificial intelligence, including decision-making tasks and large language model (LLM) training. In RL, the reward function determines what behavior the policy is optimized to learn. In practice, different candidate rewards can lead to substantially different policy performance, making \emph{reward evaluation} crucial for selecting rewards that effectively guide policy optimization. However, evaluating candidate rewards often requires training a separate policy for each candidate, resulting in substantial computational cost and making reward evaluation a major bottleneck. To address this challenge, we reframe reward evaluation as a \emph{simulation optimization} problem in operations research, which studies efficient selection under limited budgets. Under this formulation, reward evaluation is cast as a sequential budget allocation problem. We then propose \emph{Fast Reward Evaluation} by adapting Optimal Comput

---

### [21] Rethinking Item Response Theory for LLM Evaluation with Item-Marginalized Maximum Likelihood

**链接**: https://arxiv.org/abs/2612.29610
**作者**: Longwei Cong, Leon Camus, Sebastian Gombert, Zhifan Sun, Daniel Bengs, Hendrik Drachsler 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Item Response Theory (IRT) is increasingly used to rank language models, analyze benchmarks, and reduce evaluation cost. Yet conventional IRT estimation was developed for a response matrix geometry with many examinees and comparatively few items. Modern LLM evaluation often reverses this regime, comparing a small number of models on hundreds or thousands of benchmark items. We study the consequences of this mismatch and develop item-marginalized IRT estimation as an alternative formulation which treats evaluated model abilities as fixed inferential targets and benchmark items as random effects. Across simulations calibrated to six benchmarks, we find a systematic geometry-dependent crossover. Conventional person-marginalized IRT performs better when models are abundant, whereas item marginalization becomes increasingly advantageous as the response matrix becomes item rich. With only 12 models, item marginalization reduces average Kendall ranking loss across six benchmarks by 56% relati

---

### [22] … shield tunneling performance enhancement through human–machine collaboration: Integrated multi-objective optimization and LLM -based decision support

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0926580526006874&hl=zh-CN&sa=X&d=11300630041877920424&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9eeL6dKZnIp5k1Zmg9n_is8V&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: F Su, H Chen - Automation in Construction, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> language model ( LLM ) be integrated to generate explainable parameter recommendations under complex geological conditions? This paper presents the development of the DL–MOO– LLM framework, which injects prediction and

---

### [23] Rubric Optimization for LLM-Based Automated Grading with Data Synthesis

**链接**: https://arxiv.org/abs/2612.29950
**作者**: Hang Li, Kaiqi Yang, Yucheng Chu, Yue Xing, Hui Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have recently emerged as a promising approach for automatic grading (AG) due to their strong instruction-following and reasoning abilities. Recent work has explored automatic rubric optimization using labeled student responses to address rubric quality issues. However, its effectiveness is often limited by the scarcity of annotations. In this work, we propose a new optimization paradigm, RODS, which leverages the generative capabilities of LLMs to synthesize responses as supplementary data, enabling existing rubric optimization methods to perform robustly under limited-label settings. To mitigate noise in synthetic labels, we design a consistency-based optimization mechanism. We further introduce a generative adversarial-based quality control (GAQC) module to improve the fidelity of synthetic samples, reducing distribution shift and enhancing alignment with real student responses. In addition, we integrate both synthetic and scarce human-labeled data within

---

### [24] From Relevance to Utility: Yuanbao Search for LLM Agents

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.29115&hl=zh-CN&sa=X&d=4533608850046993667&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9ed-jyhfbgzst5AzvT8FDSAu&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: Y Lu, L Zou, J Xi, K Jiang, H Xu, D Qing 等 (9 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Yuanbao Search is a Tencent-built search engine designed for LLM agents rather than human browsing. Conventional search systems primarily optimize human-centric relevance and interaction signals, which are not directly aligned with the utility of

---

### [25] Verify Before You Sign: Benchmark Sensitivity and Tool-Output Deference in LLM Portfolio Advice

**链接**: https://arxiv.org/abs/2612.29821
**作者**: Nithilan Karthik, Arjun Subramanian
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A financial agent can produce a plausible portfolio and still be unsafe to sign. We audit two distinct failure modes on 16 synthetic household-allocation tasks: sensitivity to the evaluator's portfolio benchmark and deference to provided tool-like output. Relative to a declared one-year CRRA surplus benchmark, gpt-5.6-luna has a mean certainty-equivalent gap of 88 basis points of assets, but a two-by-two moment grid moves the dollar gap from $917 to $1,872. The foreign obligation is not the main source of that gap: an optimizer fit at zero remittance loses only $35 when scored at the high remittance. The benchmark-independent stress test is more operational. gpt-5.6-luna copies a fitted portfolio and also copies 14 of 16 planted portfolios that violate the printed cash floor; claude-sonnet-5.5 copies 9 of 16 fitted portfolios but 0 of 16 planted ones. The results motivate a sign-off rule for financial agents: report benchmark sensitivity explicitly, but enforce hard portfolio constrain

---

### [26] Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning

**链接**: https://arxiv.org/abs/2612.30147
**作者**: Guangming Lu, Huimin Han, Cong Feng, Mengyin Lu, Yu Sun
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning with verifiable rewards (RLVR) has become the dominant paradigm for eliciting sophisticated reasoning in large language models, but it often suffers from low sample efficiency when the initial policy struggles to explore high-reward trajectories: on the hardest problems -- those where the base policy rarely produces a correct rollout -- few positive trajectories are sampled, on-policy updates have little successful behavior to amplify, and the student effectively stops improving on the problems that most require improvement. We address this sample-efficiency bottleneck through scaffolding: during training we transiently expose the student to a portion of a stronger teacher's correct reasoning, and gradually withdraw that scaffolding so that the final stage of training is plain RL under the verifiable reward alone. The scaffolding restores a learning signal on problems where the verifiable reward by itself provides little, while the fading schedule ensures the con

---

### [27] AutoIR: Auto Research for Image Restoration with LLM Agents

**链接**: https://arxiv.org/abs/2612.30322
**作者**: Zheyuan Li, Boyun Li, Jinjin Gu, Kemou Li, Chao Dong and Jiantao Zhou
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing image restoration (IR) research follows a human-driven paradigm, where researchers manually characterize degradations, design specialized architectures, and iteratively tune models through empirical evaluation. Despite significant progress, this paradigm requires substantial per-scenario human expertise and is difficult to scale manually across diverse degradation scenarios. In this work, we introduce the first instantiation of the Auto Research paradigm to IR, enabling an autonomous closed-loop workflow that characterizes observed degradations, specializes restoration models, and iteratively refines with minimal human intervention. Based on this paradigm, we present AutoIR, an agentic IR framework consisting of three key components: Degradation Characterization (DC), Restorer Specialization (RS), and Closed-loop Refinement (CR). Specifically, DC characterizes target degradations, RS develops degradation-specialized restorers, and CR iteratively refines both degradation percep

---

### [28] Engineering spherulite architecture in LLM -105: Polymer–solute interactions as drivers of branching and densification

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2666647226001363&hl=zh-CN&sa=X&d=5891038030781465788&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9ed6X17c52L22KoYVcbulCr0&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: F Jiao, X Zhou, C Wen, R Xu, H Li, Q Zhang - Energetic Materials Frontiers 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We also compared the XRD patterns of raw LLM -105, raw PVP, and LLM -105/PVP Mix. It was observed that the sample LLM -105-H differed from the LLM -105/PVP Mix, confirming that we obtained a mixed amorphous structure of LLM -105 and PVP

---

### [29] Human-LLM Co-Optimization of Graph-Structured Prompts for Generative Design

**链接**: https://arxiv.org/abs/2612.27835
**作者**: Jingjing Qiu, Yi-Chi Liao, Christian Holz
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [30] When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization

**链接**: https://arxiv.org/abs/2612.30771
**作者**: Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti, Muhammad Fadhil Amri, Ganjar Widiatmansyah, Evan Purnama
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks. However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined. We conduct an empirical investigation of LLM as teacher contrastive distillation along these two axes. First, we evaluate margin based contrastive learning across four resource configurations on BART-Base, applying pairwise Wilcoxon signed rank tests to assess statistical robustness. Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration. Our analysis reveals that the benefit of contrastive learning over standard finetuning is resource dependent: it emerges robustly only under sufficient data and training duration, where contrastive learning trades lexical overlap

---

### [31] THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules

**链接**: https://arxiv.org/abs/2612.30616
**作者**: Jin Nakamura, Naoki Takahashi, Yoshihide Sawada, Fumiya Uchiyama, Shota Takashiro, Masanori Koyama 等 (7 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims; it evaluates what agents write, not their internal states. Across four models, errors vary by model and change type; even explicitly reported changes are sometimes misdescribed. To test whether detected errors hinder progress, we resume execution from identical states and histories, with and without a message describing a selected unreported or misreported change. The intervention improves reporting accuracy for the selected changes and increases aggregate level attainment in both Qwen3.8-Max and Opus5, consistent with the diagnosed errors having limited progress at some of t

---

### [32] Drifting and Merging: The Dynamics of LLM Degeneration

**链接**: https://arxiv.org/abs/2612.30866
**作者**: Xin Du, Shan Yin, Bin He
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM can continue generating long after its output has stopped making meaningful progress. What determines whether generation continues to develop the text or becomes generic, incoherent, or repetitive? Since Holtzman et al. (2020), much research has focused on decoding and fine-tuning methods to reduce these problems, but how they develop during generation remains poorly understood. We organize these forms of text degeneration through two autoregressive effects: drifting moves the distribution of generated text away from the natural-language distribution, while merging makes predictions from different histories increasingly similar. To test this framework quantitatively, we focus on persistent repetition, whose onset is relatively easy to identify. We call this onset time the collapse time. We define and measure drifting and merging times, $\tau_{\mathrm{drift}}$ and $\tau_{\mathrm{merge}}$, from prompts alone and use them to predict collapse time. Across 16 models, five corpora, an

---

### [33] DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training

**链接**: https://arxiv.org/abs/2612.30244
**作者**: Renxing Chen, Hongjian Fang, Meng Li, Han Zhu, Qinghao Hu, Xing Lan 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pre-training large language models (LLMs) from scratch requires computational resources, making efficient model scaling an important problem. Existing model growth methods provide a practical alternative by expanding a smaller pretrained model into a larger one, but they mainly focus on structural expansion and parameter reuse while leaving the training data distribution unchanged. This creates a mismatch between model growth and training difficulty, since newly expanded models require training signals at different stages of continued pre-training. To address this problem, we propose \textbf{D}ifficulty-\textbf{A}ware \textbf{M}odel \textbf{G}rowth (\textbf{DAMG}), a growth based pre-training framework that jointly considers model expansion and difficulty-aware data scheduling. DAMG expands model capacity through depth and width growth. Middle layer replication with an auxiliary residual gate is used for depth expansion, while progressive sparse updates are applied during width expansi

---

### [34] Co-Authoring Interactive 3D Scenes with LLM Agents: Editable Layout Plans and Behavior Nodes in a Running Scene

**链接**: https://arxiv.org/abs/2612.30598
**作者**: Phong Nguyen, Duc Pham, Tuan Tran Anh, Muhammad Abu Ahmad, Arham Ahmed, Hiep Nguyen 等 (9 人)
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents powered by large language models (LLMs) can generate interactive 3D scenes from natural-language requests, but this form of authoring has several limitations. Natural language can be cumbersome for specifying precise positions, dimensions, and timings; generated implementations may not behave as intended; and users who do not read the generated code have limited means to inspect, correct, or refine the results beyond issuing further requests. We present SetPiece, a desktop and virtual reality (VR) authoring system that aims to make authoring with agents more flexible and precise: users can ask the agents for a change or make it by hand, because the agents' work appears in two editable forms. Before objects are generated, the agents can propose a layout plan of labeled 3D boxes that the user can move, rotate, scale, and select. Once a behavior is generated, it appears as a node (in VR, as a panel) whose objects and parameters the user can edit by hand. Generated code is loaded at

---

### [35] LLM as a Privacy Agent: Investigating Interdependent Privacy Decisions

**链接**: https://arxiv.org/abs/2612.31206
**作者**: Wesley H. Kwan, Fabiha Neaz, Dev Mayank Thakkar, Rakibul Hasan
**来源**: cs.CR cs.AI cs.CY cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly being considered to be used as privacy agents, making data-sharing decisions on behalf of their owners. However, in many cases, data subjects may include other people in addition to the owner. This gives rise to interdependent privacy (IDP), a condition in which an individual's privacy is affected not only by their own decisions but also by the data-sharing behaviors of others. As LLMs increasingly make privacy decisions, it is crucial to understand if their privacy assessments vary when the data subject is their owner versus other people, and what contextual factors may explain such variations. In this work, we investigate whether LLMs make different privacy decisions for IDP and non-IDP scenarios, how contextual factors influence these decisions, and whether persona prompting can align LLM agents' decisions with their principals' preferences. We developed 1620 vignettes depicting real world data-sharing scenarios, with matched pairs for I

---

### [36] ATLAS: Adaptive tiling and load-aware scheduling of tensor programs for NPU-based high-throughput LLM serving

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1383762126004376&hl=zh-CN&sa=X&d=13023779474705170982&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9efAmeXWKtjV-1KVCjHUKuoc&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: Y Jiao, Z Huang, B Wang, X Wu, Y Liu, M Chen - Journal of Systems Architecture 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> scheduling framework designed for NPU-based high-throughput LLM serving. ATLAS reformulates runtime scheduling as a highly efficient … We begin by characterizing the dynamic memory wall in contemporary LLM serving, and then

---

### [37] Delegated-Authority Underuse in Large Language Models

**链接**: https://arxiv.org/abs/2612.30125
**作者**: Tiantian Liu, Jue Wang, Ningming Nie, Meng Wan, Zhiqiang Liang, Yangang Wang
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Suppose you ask a large language model (LLM) to revise a welcome email and give it the final say on the wording. The model gives you a draft and asks for your approval, handing the final decision back to you. We call this failure to exercise explicitly delegated final decision authority delegated-authority underuse (DAU). We introduce DelegatedAuthorityBench to study this behavior in five widely used LLMs. In our experiments, we found a baseline error rate of 74.0% across all three languages on multiple-choice cases where the models held final approval. This result shows that DAU was common in some settings. To address this behavior, we propose the Delegated Authority Response Controller (DARC). With a brief addition to the prompt, DARC lowered the error rate to 4.2% on the same cases.

---

### [38] Agentic Neurosymbolic AI in Industry: A NeSyOps Methodology for Safe AI Deployment

**链接**: https://arxiv.org/abs/2612.29823
**作者**: Luis C. Lamb
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neurosymbolic AI brings together sound formal reasoning and fast neural-based machine learning to provide a methodology for AI design, development and deployment. Key advantages of this methodology are the principled design and formal verification of AI systems that can be safely deployed in industry. Large Language Model-based agent models have made AI systems potentially deployable at an unprecedented scale in industry. This raises significant challenges for those who design, develop and, more importantly, deploy AI and Machine Learning systems and technologies in safety-critical domains. In this paper, I argue that neurosymbolic AI is a natural architecture for agentic AI systems that combines LLM agility and flexibility with provable guarantees offered by symbolic formal methods like automated reasoning. I illustrate the argument by a staged software engineering-grounded workflow (NeSyOps) and two examples: an airline refund policy and Dijkstra's Dining Philosophers problem. This s

---

### [39] A Declarative SDK-Based Framework for Reliable LLM -Driven Geospatial Processing

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/16/24/12553&hl=zh-CN&sa=X&d=17237251688151880936&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9ecZubhHi54BtfDsqpbqMH0V&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: J Wang, W Xie, S Yue, M Chen, Y Wen - Applied Sciences, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study proposes a declarative GeoSDK framework for LLM -driven geospatial processing. GeoSDK provides predefined high-level GIS operations … These findings suggest that declarative computational graphs can support more

---

### [40] The Cost of Comparing Coupled Generators for LLM-as-a-Judge Evaluation

**链接**: https://arxiv.org/abs/2612.30229
**作者**: Dongsheng Luo, Wei Cheng
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pairwise evaluation of language models consumes resources both to generate responses and to judge their quality. Coupled sampling offers a way to reduce this cost by sharing randomness across generators. We study how to use this shared randomness to estimate the independent-output win probability at a target precision. Our approach compares outputs across independent coupled pairs. When both pairs contain matching responses, symmetry determines the average comparison score and the judgment is skipped. We combine this construction with adaptive stopping and characterize its generation and judgment costs in terms of the probability that coupled outputs differ. The analysis reveals a linear dependence for generation and a quadratic dependence for judgment when the error tolerance is small relative to this probability. Lower bounds establish both dependencies on the same instances. On E2E and CommonGen, the proposed method uses up to 59% fewer generated responses and 89% fewer distinct jud

---

### [41] Stacking LLM Inference Optimizations: When Individual Speedups Fail to Combine

**链接**: https://arxiv.org/abs/2612.29477
**作者**: Arif Billah, Jarin Anan Jasia
**来源**: cs.PF cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Inference deployments combine training-free techniques that are usually evaluated one at a time; we ask whether a technique's speedup on its own predicts whether to enable it alongside the others. We measure all 32 combinations of prompt-lookup speculation, SnapKV eviction, windowed attention, int4 weights and a batch size of one or eight across three Qwen2.5 model sizes in ten implementation and workload contexts, and replay selection rules against the measured grid. Enabling every technique that helps alone can yield a poor choice: on the 7B model in our CUDA-graph loop, the best combination decodes 2.04 times as fast, a gap reproduced on a second GPU and partly caused by verifying nine positions per sequence, which increases the row count per weight-matrix multiplication and erases int4's gain under batching (verifying three positions narrows the gap to a factor of 1.20). In vLLM, the conditional slowdown appears in 11 of 13 Qwen settings with calibrated weights; with batch size fix

---

### [42] AnnotateLLM: A Web Application Tool for LLM-based Text Annotation

**链接**: https://arxiv.org/abs/2612.30774
**作者**: Maxim Filimonov, Yuefeng Shi, Jose Camacho-Collados
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present AnnotateLLM, an interactive web application developed to support domain experts in various fields to use LLMs for text annotation purposes. The system combines a user-friendly interface with many LLM-specific settings that users can adjust to optimise their particular tasks based on accuracy, cost, and time necessary to perform annotations. Crucially, the tool enables users to understand the implications of different LLM choices and variations in their annotations. In this paper, we describe the system architecture, design, and demonstrate its effectiveness on real-world examples through annotating different datasets, while showing how AnnotateLLM can accelerate the annotation process and lower the barrier for non-experts to conduct their research.

---

### [43] Characterizing Generative Diversity in LLM-Assisted Qualitative Assessment: A Case-Based Analysis

**链接**: https://arxiv.org/abs/2405.18632
**作者**: Toru Ishida, Tongxi Liu, Hailong Wang, and William K. Cheung
**来源**: cs.CY cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] Beyond role‐play: A data‐grounded cognitive LLM simulation to enhance teacher self‐efficacy in collaborative learning design

**链接**: https://scholar.google.com/scholar_url?url=https://bera-journals.onlinelibrary.wiley.com/doi/abs/10.1111/bjet.70105&hl=zh-CN&sa=X&d=14811294554493591395&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9efal2xyQ9XDkwr_kgoA0oz0&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: Y Yan, C Liang, H Ogata - British Journal of Educational Technology, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Third, regarding simulation validity and fidelity, we acknowledge the inherent constraints of current LLM technology. Despite the … Fourth, although the simulated agents are grounded in authentic learner data, their cognitive explanations are

---

### [45] FlowState: Execution State as Memory for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2609.34565
**作者**: Minghao Li, Bangyan Li, Zifan Wang, Yulong Li, Hu Xu, Gan Zhang 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] Zero-LLM Cross-Lingual Graph-Constrained MCP Dispatch: Non-Bijective Statutory Chaining, Split-Conformal Abstention, and the Linear-Readout Expressivity Dichotomy

**链接**: https://arxiv.org/abs/2612.29724
**作者**: Madhulatha Mandarapu, Sandeep Kunkunuru (VaidhyaMegha Private Limited, India)
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Routing queries across 22 Scheduled Languages to typed Model Context Protocol (MCP) tools exposes three failure modes: small language models incur cross-script schema drift and multi-second latency; flat vector indexes invert statutory supersession chains and sever Supreme Court precedent retrieval across the 2024 Indian Penal Code to Bharatiya Nyaya Sanhita transition; and uniform cosine thresholds fail under script-anisotropic floors. We present an embedded Rust property-graph framework (JanSetu-Graph on Samyama-Graph) unifying a Five-Mode Schema-Compiled NLQ and MCP Spectrum: direct clients, bi-encoder HNSW programs (Mode 1), fixed-head and dynamic decision models (Modes 2A--2C), generative MCP or Cypher models (Modes 3--4), and hybrid $G_{\mathrm{esc}}$ cascades (Mode 5). From one embedding, Mode 1 probes parallel HNSW indexes over tool exemplars and entity slots, resolves $1{:}N$ splits, $M{:}1$ merges, and $1{:}0$ omissions via two-way disambiguation $\mathcal{D}(\mathbf{z}, s_0)

---

### [47] PolyClone: Probe-Anchored Multi-Domain Model Extraction

**链接**: https://arxiv.org/abs/2612.31139
**作者**: Jeonghyun Lee, Seungjin Ryu
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The value of a large language model (LLM) lies in its breadth: one model translates, summarizes, writes code, and answers expert questions. Research on model extraction, however, still targets one domain at a time. This lags behind practice and understates the threat: an adversary wants an LLM's combined ability across many domains, not its performance on a single task. We present PolyClone, to our knowledge the first LLM extraction method that covers several domains under a single query budget. PolyClone works under a realistic threat model: the adversary holds only a few in-domain inputs per domain, the probes, and draws all other queries from a public out-of-domain pool. It is a framework that comprises a query selection rule and a training method, designed for multi-domain extraction. Its selection rule lets all domains choose one common set of pool queries that resemble their probes, so that a query that several domains need is bought once and no domain is neglected. Its training 

---

### [48] Context or Mini-Labels? The Utility and Limits of Unlabeled Text in LLM Classification

**链接**: https://arxiv.org/abs/2612.30587
**作者**: Yong Guo
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can use unlabeled text as natural language context for classification without updating their parameters. Motivated by the role of context in social science research, we examine whether unlabeled texts from the same corpus improve classification across three datasets, three LLMs, and three retrieval depths. Of the 81 metric comparisons in the main experiment, 21 yielded 95% paired bootstrap intervals entirely above zero, all for the small model. The effect of retrieving more texts varied by task. Across datasets, semantic neighbors shared the target label more often than expected under independence. In seven of the nine model-dataset combinations, label agreement showed a clear positive association with classification correctness. Semantic similarity showed no such association in any combination. Adding context clearly strengthened the association with label agreement in only one combination. These findings suggest that the value of unlabeled text for classi

---

### [49] Parallax: Simulating Organizational AI Adoption Across Many Worlds

**链接**: https://arxiv.org/abs/2612.30254
**作者**: Ernest Bitkivskij, Bokang Jia, Neha Sengupta, Satheesh Katipomu, Larry Murray, Ashish Koshy
**来源**: cs.MA cs.AI cs.CY cs.SI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When leaders introduce an intervention, such as a new incentive, policy or tool, its effect on behaviour is difficult to predict. Large language model (LLM) agent simulations have been proposed as one way to explore such questions, yet it remains unclear how they can help decision makers design, observe and evaluate interventions and quantify the effects that emerge. We present Parallax, a framework for studying interventions through LLM agent simulations of hybrid social settings, in which a rule-based environment determines the consequences of actions while agents, each taking the role of an individual, act and communicate in natural language. Parallax replays each intervention across many worlds with identical starting conditions. Parallel runs give a distribution of outcomes for quantitative comparison, while each world's record of actions and conversations helps reveal qualitative phenomena of interest to intervention designers. Our system also supports intervention discovery: a d

---

### [50] When the Same Prompt Gives Different Answers (and the Same Answer Isn't Always Right): A Taxonomy of Failure Mechanisms, Testing, and Mitigation Strategies for LLM-Assisted Evidence Synthesis Read-and-Evaluate Tasks

**链接**: https://arxiv.org/abs/2610.39070
**作者**: Carole Lunny, Ian Goodman, Stefano Berrone, Connor TA Brenna, Emma K Reid, Ivan Perez-Neri 等 (10 人)
**来源**: cs.AI cs.PF stat.ME
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] Exploring the Topology and Memory of Consensus: How LLM Agents Agree, Fragment, or Settle When Forming Conventions

**链接**: https://arxiv.org/abs/2606.04197
**作者**: Aliakbar Mehdizadeh, Martin Hilbert
**来源**: cs.MA cs.CL cs.SI physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [52] Cut Generation with Large Language Models and Formal Verification

**链接**: https://arxiv.org/abs/2612.29783
**作者**: Yuan Sun, Andreas T. Ernst, Xiaodong Li, Angus Kenny, Simon Bowly
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cutting planes are an important component of modern mixed integer programming solvers. However, developing a new cut family traditionally requires substantial effort from optimisation experts to prove its validity and design an effective separation algorithm. In this paper, we develop a Neuro-Symbolic Cut Generation (NSCG) framework to automate this process. We use a large language model (LLM) to propose cut families and their separation algorithms, while Lean 4 checks their mathematical properties required. For each generated family, the LLM needs to prove that every cut is valid for the integer-feasible solutions of all problem instances. For each separator, it needs to prove that every returned cut belongs to the family and is violated by a fractional solution supplied at run time. An invalid cut cannot pass formal verification and thus cannot reach the solver. We apply NSCG to the capacitated vehicle routing problem (CVRP) and the maximum edge-disjoint paths problem. The experiment

---

### [53] ProvMem: An Authority-to-Commit Monitor for Persistent-Memory LLM Agents

**链接**: https://arxiv.org/abs/2612.31089
**作者**: Xu Zheng, FeiYu Wu, YiMing Dai, Zhuocheng Wang, Hui Li
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Persistent-memory LLM agents reuse past observations and summaries when proposing durable actions. Authentic records alone cannot establish current authority for an exact operation, target, payload, and execution context. Current authority alone cannot justify a material change to the proposal. ProvMem is an application-layer monitor that verifies current evidence or reconstructs provenance through a trusted resolver, checks exact issuer-key grants, and authorizes the complete action. It automatically executes only exact or canonically equivalent proposals. Material changes require fresh, version-bound confirmation. An isolated executor rechecks the typed authority certificate, snapshot, confirmation, nonce, and idempotency key in the PostgreSQL transaction that records the outcome. Recovery-Enabled IFC and Always-Resolve Exact match ProvMem on several safety and task outcomes. In a post-hoc audit of 1,800 terminal-matched artifact pairs, both Recovery-Enabled IFC and ProvMem artifacts

---

### [54] AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents

**链接**: https://arxiv.org/abs/2612.30089
**作者**: Rui Zhang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For memory-augmented LLM agents, retaining a longitudinal history does not guarantee that downstream reasoning receives the relevant evidence or its cross-time relationships. This gap is especially salient in affective histories, where interpreting local expressions often requires relating observations across interactions. We investigate longitudinal context construction through two complementary dimensions: historical evidence availability and cross-time representation. We introduce AffectLedger, a host-modular memory layer that separates persistent evidence preservation from access-time longitudinal context construction. At write time, it retains source-grounded local affective observations in an append-only Ledger. At memory access, it first assembles relevant observations into a bounded historical evidence sequence, then reconstructs compact, evidence-linked claims that make their supported cross-time relationships explicit. These claims supplement the existing memory Host's contex

---

### [55] Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates

**链接**: https://arxiv.org/abs/2612.29776
**作者**: Mariyam Mohamed Ayoob
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To prevent AI agents from executing costly mistakes, such as improper refunds or access grants, teams increasingly place a second LLM "gate" in front of the agent to approve or block actions before execution. A design question is whether the gate should see the agent's explanation. While explanations can provide context, a plausible rationale for a wrong action could pull the gate into making the same mistake, a correlated failure. We run a pre-registered experiment across 600 synthetic operations decisions (445 correct, 155 wrong) to test two LLM gate configurations under three conditions: action only, action plus the agent's unedited explanation, and action plus explanation with a distrust warning. For the confirmatory configuration (A), showing the explanation produced no observed increase in misses (0/155 in both conditions) and no statistically supported change in false blocks (3 vs. 4 of 445). For the lower-cost, exploratory configuration (B), misses increased from 4 to 14 of 155

---

### [56] AuthDiff: Measuring and Constraining Authorization Drift in LLM Agents

**链接**: https://arxiv.org/abs/2612.29904
**作者**: Zhiyuan Li, Jingzheng Wu, Guanyao Huang, Tianyue Luo, Xing Cui, Xiang Ling
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents update their authorization policies during execution to accommodate task requirements revealed by tool results. Existing agent-security evaluations focus on attack success rate and task completion, leaving changes to the policies themselves unmeasured. We identify and define authorization drift: successive policy updates permit requests that were initially denied, without a supporting trusted grant. Drift can make the monitor permit later messages, file changes or transfers beyond the initial authorization boundary, even when tasks succeed and injections fail. We introduce AuthDiff to measure and constrain drift. AuthDiff compares decisions on the same requests before and after each update, checks expansions against the initial policy and trusted grants, and uses an online guard to reject flagged updates. We observe drift in two dynamic authorization systems, Progent and DRIFT. All eleven evaluated agent models exhibit drift under Progent. On GPT-5.6-Luna, the guard reduces 

---

### [57] Evaluation of LLMs from a Preparation for Teacher Recruitment

**链接**: https://arxiv.org/abs/2612.30714
**作者**: Yukihiro Katada, Yasuo Narukawa
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The Curriculum Guidelines established by Japan's Ministry of Education, Culture, Sports, Science and Technology serve as the standard for educational curricula in Japanese schools and are legally binding. In teacher training programs at Japanese universities, it is essential for students to accurately master the terminology used in the Curriculum Guidelines. In this study, we had a large language model (LLM) answer fill-in-the-blank questions extracted from the Curriculum Guidelines and evaluated its performance regarding accuracy. The experimental results confirmed instances of hallucinations, such as the LLM generating answers using terminology that did not align with the Curriculum Guidelines or skipping certain questions. In particular, for questions the model could not answer correctly, we conducted a follow-up experiment in which we provided the Curriculum Guidelines as an attachment to the LLM before it generated its response. As a result, while accuracy improved, no model was a

---

### [58] SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination

**链接**: https://arxiv.org/abs/2612.30897
**作者**: Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang, Cheng Ouyang 等 (7 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report. We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results. We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the r

---

### [59] Handoff Detection and Drift Mitigation for Multi-Turn Multi-LLM Systems Built on Top of LiteLLM

**链接**: https://scholar.google.com/scholar_url?url=https://webthesis.biblio.polito.it/43361/1/tesi.pdf&hl=zh-CN&sa=X&d=4788296712289240535&ei=HWEpa_rgON7GieoP68-u0Ak&scisig=AC6f9edS3q1vSa09vekK9MhRu5VH&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=3&folt=kw-top
**作者**: F Maddahzadeh
**来源**: 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Over the past few years, the way large language models are deployed has changed considerably. What began as largely single-prompt, … This chapter reviews the literature most relevant to multi-turn, multi - model LLM orchestration and

---

### [60] Harness Engineering in LLM Tool Use via Agent-Native Reusable Tool Primitives

**链接**: https://arxiv.org/abs/2609.01736
**作者**: Haibo Jin, Suijin Wang, Xucheng Yu, Haojing Luo, Haohan Wang
**来源**: cs.SE cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] Learning to Cache LoRA Adapters and Route Requests for Edge LLM Serving

**链接**: https://arxiv.org/abs/2604.16583
**作者**: Shaoang Li and Jian Li
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Discovering Open Source Software for Social Good with LLM Agents: A Curated Dataset

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.27548&hl=zh-CN&sa=X&d=3351786938596478917&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9edXa_C4Nk0DzE7L_KjSLb8r&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: M Ouf, A Odumuyiwa, M Guizani - arXiv preprint arXiv:2612.27548, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> 2) We develop an automated pipeline of LLM agents that identifies OSS4SG projects and their SDGs from repository contents, recovering 93% of known OSS4SG projects in the dataset of Huang et al. [1]. 3) We launch a public

---

### [63] Toward LLM-PROMs: Reconstructing Standardized Vision Health Questionnaire Scores from Open-Ended Human-AI Dialogues

**链接**: https://arxiv.org/abs/2612.30914
**作者**: Tobias Schneider, Corinna Schmalohr, Lorenz Sparrenberg, Jan Henrik Terheyden, Rafet Sifa
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Patient-reported outcome measures (PROMs) capture the patient's perspective on their health, but their repetitive, static questionnaire format burdens patients and limits compliance. We investigate LLM-PROMs, where an LLM conducts a free-form, personalized interview in place of fixed questionnaire items, and study whether standardized PROM scores can be reconstructed from the resulting dialogue. Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on frozen text-embedding representations of the dialogue to predict the composite score. We systematically compare 15 embedding models, five task instruction configurations, two regression architectures, and varying training set sizes. The strongest embedding model reaches a Pearson correlation of 0.79 at a mean absolute error of 5.98 on the 0-100 scale, with well-scaled, unbiased predictions and near-o

---

### [64] Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability

**链接**: https://arxiv.org/abs/2612.22475
**作者**: Chao Li, Yingying Yu, Ruixia Sheng, Tao Wang, Bengu Wu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [65] Garbage In, Generated Insight Out? Why LLM-Based Visualization Needs Data Management

**链接**: https://arxiv.org/abs/2612.30762
**作者**: Christina Fa{\ss}bender and Benjamin Greiner
**来源**: cs.HC cs.GR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) and AI-assisted software development challenge a long-standing assumption in visualization research: that transferring a visualization technique into practice requires researchers to build and maintain complete visualization applications. Modern coding agents can increasingly generate interfaces, connect software libraries, transform data, and compose use-case-specific visualization workflows on demand. This raises the provocative possibility that generic visualization applications may become less important research artifacts. We argue that this development does not eliminate the gap between visualization research and practical application, but shifts its bottleneck. Generated visualization systems still depend on data whose quality, structure, semantics, transformations, provenance, and usage constraints must be represented and managed correctly. While graphical interfaces may increasingly become generated and disposable, the underlying data infrastructure

---

### [66] Contextual Credit Diffusion for LLM Post-training

**链接**: https://arxiv.org/abs/2612.30570
**作者**: Wenze Lin, Xitai Jiang, Jiale Zhao, Qianli Ma, Jiyuan Long, Fukang Wen 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM post-training has long relied on a single objective at each position: optimizing a weighted log-likelihood of a single reference token in the vocabulary. This reference token is either the sampled action in RL methods such as PPO and GRPO, or the ground-truth label in SFT. The loss can be written in the unified form $\mathcal{L} = -\mathbb{E}_t [w_t \cdot \log \pi_\theta(a_t^{\mathrm{ref}} \mid s_t)]$, where $w_t$ is an advantage in RL methods or a constant in SFT. However, solving a reasoning problem often admits multiple valid paths that all lead to the correct answer, yet the forced-reference objective locks the model onto a single path at each step and penalizes alternative tokens in the vocabulary that could also lead to a valid answer. We propose Contextual Credit Diffusion (CCD). CCD diffuses the reference token's credit across the vocabulary according to their contextual interchangeability, measured by the logit difference in the model's next-token distribution under the cu

---

### [67] Developing a Super Intelligence (SI) agent system for NCNR tools and data

**链接**: https://arxiv.org/abs/2612.29481
**作者**: Arin Joshi, Minjae Youn, Brian B. Maranville, William D. Ratcliff, Alan Munter
**来源**: cs.CY cond-mat.mtrl-sci cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly proposed as a way to help researchers work with instruments, data, and software of user facilities, but less attention has been given to what a facility must already have in place for such an agent to be useful. This question is examined by CHRNS-SI, an agent built on NIST's on-premises RChat LLM service for the NIST's Center for Neutron Research (NCNR), which hosts hundreds of guest researchers each year across 28 instruments. CHRNS-SI gives the model access to 20 tools through the Model Context Protocol, covering instrument schedules, raw data catalogs, experiment logsheets, the personnel directory, live helium inventory, retrieval over facility documentation, and the reductus reflectometry reduction service. Most of these tools are thin wrappers over application programming interfaces (APIs) that the facility developed in the past, and reductus was integrated with no changes to its code. This experience suggests that a facility's SI

---

### [68] Calibrating LLM Explanations to Human Decisions with Reinforcement Learning

**链接**: https://arxiv.org/abs/2610.17306
**作者**: Dong Shu, Ziyang Guo, Negar Kamali, Matthew Groh, Jessica Hullman
**来源**: cs.HC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [69] Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression

**链接**: https://arxiv.org/abs/2612.31030
**作者**: Patrik P. S\"uli, Gerg\H{o} Szab\'o, Gy\"orgy Eigner, N\'andor Fodor, Roland Holl\'os
**来源**: cs.AI cs.LG cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them using the scientific context. A large language model (LLM) agent configures and steers PySR and sparse identification of nonlinear dynamics (SINDy) searches without access to known equations, and these searches only propose candidates. Numerical code fits each candidate, excludes those that conflict with the context or with the literature (retrieved by an LLM web search or supplied by the user), and ranks the rest by cross-validated error. The recommended equation is scored on a holdout, checked aga

---

### [70] SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation

**链接**: https://arxiv.org/abs/2612.30909
**作者**: Yuxiang Li, Yixin Song, Dazhong Shen, Chao Wang
**来源**: cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation. SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information. It then employs a lightweight factor-conditioned scorer and Shapley attribution to quantify the interaction-specific support of each factor for the current prediction. Finally, SPA incorporates selected factors, signed attribution signals, and scorer-derived in

---

### [71] Neuro-Symbolic AI-Augmented BIM Framework for View-Conditioned Element Selection

**链接**: https://arxiv.org/abs/2612.29801
**作者**: Meng-Ju Hsieh, Suhyung Jang, Sylvain Hellin, Pei-Yu Wu, Andr\'e Borrmann
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Building information modeling (BIM) system users refer to building objects through viewports, whereas artificial intelligence (AI) agents operate on BIM data structures. This egocentric-referential and allocentric-context mismatch remains unresolved in interactive element selection, a fundamental step in agent-augmented BIM authoring. We propose the ReferBIM framework, a neuro-symbolic framework for view-conditioned element selection combining (1) large language model (LLM)-based semantic parsing, (2) view-conditioned scene graph (VCSG)-based symbolic candidate formation, (3) vision-language model (VLM)-based visual assessment, and (4) grammatical-number-aware selection and abstention. We also introduce ifc-bench-VG, a 1,000-referring expression visual-grounding benchmark covering 15 BIM models. Evaluated with the Qwen3-VL series, the ReferBIM framework achieves 83.0% exact selection accuracy after calibration and outperforms native VLM grounding by 17.0-23.8 percentage points without 

---

### [72] Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs

**链接**: https://arxiv.org/abs/2612.30879
**作者**: Luca M\"uller, Rolf Drechsler
**来源**: cs.LO cs.AI cs.AR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Formal verification is a standard part of circuit design, but its runtime is unpredictable in the general case. Polynomial Formal Verification (PFV) addresses this problem by proving that the verification of a whole class of circuits takes polynomial time, e.g., with Binary Decision Diagrams (BDDs). However, these bounds rest on long pen-and-paper case analyses over BDD sizes, and none of them has been proved by machine for all input widths. In this work, we formalize the adder results of previous PFV work in Lean 4 and Mathlib. On a semantic model of BDD size and of the cost of If-Then-Else (ITE) calls, we prove exact BDD sizes, functional correctness and polynomial verification cost for the Ripple Carry Adder (RCA), the Conditional Sum Adder (CoSA) and the Carry Lookahead Adder (CLA) over any prefix network, for every width. A Large Language Model (LLM) agent writes the proofs under human guidance, and the Lean kernel checks all of them. The formalization yields tighter upper bounds,

---

### [73] Uni-GraphLLM: Unified Graph Large Language Model for Multi-Domain Multi-Task Graph Alignment Instruction Tuning

**链接**: https://arxiv.org/abs/2605.12197
**作者**: Haibo Chen, Xin Wang, Jiaheng Chao, Ling Feng, Wenwu Zhu
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] Perceived Role Fidelity of LLM-Generated Internal Family Systems-Inspired Inner-Part Utterances

**链接**: https://arxiv.org/abs/2612.30717
**作者**: Adrian Ryser, Tim Schlippe
**来源**: cs.CL cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used in reflective and mental-health-adjacent applications, including systems that externalize internal voices or simulate psychologically meaningful inner parts [1]-[4]. However, it remains unclear to what extent current LLMs can produce utterances that humans perceive as faithful to psychologically grounded inner-part constructs. To address this gap, we investigated LLM-generated utterances intended to represent three IFS part categories---Manager, Firefighter, and Exile---and the Self [5], [6]. We derived role descriptions for these constructs from prior IFS literature and prompted four LLMs (GPT-5.2, Claude Sonnet 4.5, Gemini 3 Pro Preview, and DeepSeek V3.2) to generate short first-person utterances for two everyday affective scenarios. We then conducted a user study in which 85 participants selected which LLM-generated utterance they perceived as best fitting the target inner part, with an additional "none fits" option. Our evaluation

---

### [75] Unfolding the Leech Lattice: Fused Multi-Shell Decoding and VRAM Layouts for 2-Bit LLM Weights

**链接**: https://arxiv.org/abs/2609.02652
**作者**: Pier-Jean Malandrino (Scub)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] BioVirtualCellBench: Can LLM agents predict how cells respond to genetic perturbation?

**链接**: https://arxiv.org/abs/2612.30162
**作者**: Junbo Wang, Jiaxin Hu, Wei Chu, and Kuanye Li
**来源**: cs.AI q-bio.GN
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting how cells respond to genetic perturbations can guide experimental design and help prioritize interventions, a central goal of recent virtual-cell initiatives. Existing biological agent benchmarks either test wet-lab knowledge through text-based formats (multiple choice, gene lists, or free text) or grant full computational freedom on dry-lab workflows such as sequencing analysis, but none asks an agent with unrestricted code execution to predict quantitative wet-lab outcomes. We introduce BioVirtualCellBench, a benchmark of 100 single-gene and two-gene perturbation tasks drawn from 15 public single-cell datasets across 9 studies, spanning CRISPR interference, CRISPR activation, open reading frame overexpression, and Cas13 RNA knockdown. In each task, an agent works offline inside a Docker container with only unperturbed control cells and a target gene specification, writes its own code, and submits a predicted single-cell expression matrix to an isolated scoring container. A

---

### [77] LLM2VM: Constrained Distillation of LLM Recommenders into Value Models

**链接**: https://arxiv.org/abs/2612.30726
**作者**: Luoshu Wang, Yukang Yang, Yihong Hu, Qicheng Huang, Jintao Liu, Liwei Wang 等 (10 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Industrial recommendation systems usually rely on a lightweight value model to combine dozens of predictions and signals into a single score that ranks candidates, so every trade-off between competing objectives is made there. This model is often a hand-tuned formula, manually re-calibrated whenever user behavior or upstream predictions drift. Large language models, which learn jointly from user, item, and context signals, produce the holistic ranking judgments that such tuning approximates, but their long chains of thought are too expensive to serve in an industrial ranker, which must respond within milliseconds at millions of queries per second. We present LLM2VM, an end-to-end framework that trains a strong LLM recommender as a teacher and distills it into a lightweight online value model. The teacher is post-trained in two stages: supervised fine-tuning teaches it to rank each request's candidates listwise, and a second stage trains it on its own rollouts, either with our proposed 

---

### [78] SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions

**链接**: https://arxiv.org/abs/2612.31328
**作者**: Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environment. Specifically, we replace random actions or observations with plausible alternatives and reward the policy for identifying them in a single response. Across agent benchmarks, SOLO outperforms behavior cloning and world modeling baselines and provides an effective initialization for online RL. More importantly, SOLO achieves large gains on tasks harder than those seen in training and transfers to a new task in the same environment, where behavior cloning collapses, suggesting that learning to 

---

### [79] Enhancing Knowledge Tracing with Feedback-Driven Difficulty Assessment and LLM -Based Semantic Modeling

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0893608026015030&hl=zh-CN&sa=X&d=10615445597342469826&ei=HWEpa9-eJvTWieoPgvjj0AU&scisig=AC6f9ef1JynOmuRe1FTRAmGWHX_g&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: Z Yu, W Cai, G Li, A Shimada, Y Jiang - Neural Networks, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> difficulty modeling and textual semantic mining, this paper proposes LLM4KT, an LLM -enhanced KT framework with two core modules. The first is … By integrating personalized difficulty assessment with LLM -based semantic modeling, LLM4KT

---

### [80] Musical Concepts in the Latent Space of Symbolic Music LLMs

**链接**: https://arxiv.org/abs/2612.30933
**作者**: Federico Simonetta, J. J. Morgado-Vega, Esteban \maketitle
**来源**: cs.SD cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained symbolic-music models output embedding spaces whose geometry may reflect musically meaningful dimensions. We test this idea with an anchor-based projection method that builds a one-dimensional axis from a small set of labeled examples and predicts target values from positions along that axis. We compare handcrafted symbolic descriptors extracted with musif (which includes jSymbolic and music21 features) against global MIDI embeddings from the pretrained ARIA and CLaMP3 models. We evaluate four continuous axes: composition chronology, valence, arousal, and pitch. Model selection uses a grid search over anchor-selection rules, anchor cardinality, representation-space transformations, and projection variants, with validation based on Spearman correlation. On music LLM embeddings, our method improves rank recovery on most settings while typically selecting simpler pipelines and smaller anchor sets. On ASAP chronology, embeddings reach Spearman 0.93 versus 0.72 for handcrafted de

---

### [81] ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback

**链接**: https://arxiv.org/abs/2612.31059
**作者**: Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated and probing manipulation tasks in simulation, ExecWorld extracts structured and quantified feedback across visual consistency, physical validity, and task constraints. This multi-level evidence identifies failure causes and guides targeted revisions to both the world representation and its associated policies. Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with subs

---

### [82] LARVAE: Lightweight Aligned Residual Variational Autoencoders

**链接**: https://arxiv.org/abs/2612.31244
**作者**: Levon Papikyan, Elliot Lichtman, Awni Altabaa, John Lafferty
**来源**: cs.CL stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder and a prefix-conditioned decoder. To disentangle specific attributes, we align the latents to external reference distributions. However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $\Delta h = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model. As a case study, we show how the proposed LARVAE architecture separates topical information from language information when trained on English documents, enabling zero-shot c

---

### [83] From Deterministic Routing to Agentic Systems: Operational Trade-offs in a Voicebot

**链接**: https://arxiv.org/abs/2612.30628
**作者**: Luca Bernecker, Oskar Rasmusson, Marcel Urrutia Nilsson, Mateusz Slominski, Peng Liu, Simon Hellbe
**来源**: cs.AI cs.SI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Does an agentic design improve the opera- tional performance of an LLM-based customer- support voicebot, and at what cost? Field evi- dence is thin. We answer in production, with a two-week A/B test at IKEA in Australia, Italy, and Sweden. It compares a flow-based baseline, which follows predefined steps, with an agen- tic rebuild in which a language model decides which tool to use at each step. The agentic pipeline lifts the recorded containment rate, the share of calls that end without a handover, er- ror, early hang-up, or repeat contact within 30 minutes, by +148% overall (p<.001), with in- creases in every market. The trade-offs: repeat contact within 30 minutes is 20% higher, me- dian interactions run 67% longer, and median backend response time increases by 110%. A separate cost analysis of the revised combined- judge design finds an agentic turn about 40% cheaper than a flow-based topic turn, but con- versations contain more turns, so model cost per conversation is about 1.8 ti

---

### [84] Learning to Resist Poisoned Memories: An Empirical Analysis

**链接**: https://arxiv.org/abs/2612.30670
**作者**: Qianshan Wei, Zheming Zhang, Zechen Li, Jiaming Wang, Xueliang Yang, Chunzheng Zhu 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents improve their capabilities by storing and reusing prior experiences as memory, but this reliance also creates an attack surface for memory poisoning. Existing safeguards address this threat by screening retrieved memories before they are used for agent reasoning and action. While effective, this paradigm treats memory safety primarily as an access-control problem: it determines which memories are exposed to the agent, but does not teach the acting policy how to respond when untrusted information remains in context. Our core idea is that the agent itself should learn how retrieved experience ought to influence its behavior, rather than rely solely on an external component to determine which memories it may observe. The decisive event is not retrieval alone, but whether a memory is incorporated into the agent's reasoning, planning, or action. Based on this insight, we propose On-Policy Counterfactual Reflection (OPCR), a reinforcement-learning framework that internalizes

---

### [85] How Well Can LLMs Translate Emergency Warnings? An Evaluation of Translation Quality Using Human Error Annotations

**链接**: https://arxiv.org/abs/2612.30044
**作者**: Kemal Kurniawan, Hassan Ali, Ali Almutairi, Ghadir Alselwi, Umar Farooq, Yongwei Guo 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs' capabilities for emergency warning translation and their evaluation remain understudied. We annotate translations of CrisiText dataset samples using MQM, identify common error categories, and meta-evaluate LLM-based metrics. We show that despite their high-quality translations, LLMs still struggle with emergency-critical information. We also show that while LLM-as-a-judge correlates best with humans, the correlation remains moderate for judging individual translations. Our work highlights opportunities to improve LLM-based machine translation of emergency warnings.

---

### [86] A site-resolved representation for language-model reasoning on large crystals

**链接**: https://arxiv.org/abs/2612.30272
**作者**: Jaehwan Choi, Kunik Jang, and Yousung Jung
**来源**: cond-mat.mtrl-sci cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model agents can design materials, yet they struggle to interpret atomic arrangements in large crystals. Here we introduce Crystal Society, a site-resolved dual representation built on a periodic crystal graph. Each atom's simulation index links deterministic geometric measurements to a chemical observation written by a lightweight language model. Bonded atoms exchange these observations. A downstream language model achieved 99.1% atom-set F1 across 96 queries at the 3,200-atom target. LLM annotations raised local-environment macro F1 from 79.0% to 83.7%. The model identified element-specific changes in coordination shells more accurately with the target atom's observation (65.1%) than with another's (44.6%). Shuffling the sources of neighborhood labels reduced boundary macro F1 from 72.2% to 42.3%. Atom indices guided trajectory analysis and first-principles force calculations. With deterministic and LLM-assisted site selection, fine-tuning reduced force errors on held-out de

---

### [87] Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces

**链接**: https://arxiv.org/abs/2612.30344
**作者**: Mehmet Murat Huyut
**来源**: cs.CL cs.SE
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can a large language model locate an injected fault when its position varies across attempts at the same task? We identify 339 pairs of Who&When Pro traces with the same question and actor sequence but different injection positions. Each model evaluates one trace at a time. With direct answers, Gemma, DeepSeek and GLM locate 73.8%, 70.4% and 54.8% of individual injections, respectively. They locate both injections in 56.6%, 49.3% and 29.8% of pairs. Under the same prompt, Gemma solves 66.1% of pairs with thinking enabled and a higher output limit. Pair counts in all four settings fall within the 95% reference ranges obtained by shuffling hits while preserving individual accuracy by framework and true injection position. In an exploratory analysis of Magentic-One, Gemma's gain appears only in pairs where the marked actor changes. A supervised classifier also solves many pairs by scoring each message separately. Pair success alone therefore offers limited evidence that a model reasoned a

---

### [88] DuoGate: Action and Context Control for Reliable Language Agents

**链接**: https://arxiv.org/abs/2612.29806
**作者**: Han Guo, Mingshi Chen, Pengtao Xie
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can report success without executing the actions a task requires. When runtime checks correct such failures, their explanations provide learning signals beyond the final task outcome. Using this feedback effectively requires deciding when an interaction warrants learning and which lessons to retain. We introduce DuoGate, a framework that connects action control with selective context adaptation through execution feedback. Its action branch checks selected proposals against available evidence, directs recovery toward detected gaps, and preserves correction feedback for learning. Its context branch uses outcomes and execution signals to select learning updates. For these updates, a reflection and curation workflow derives candidate guidance from the interaction and correction reasons. Separate admission checks screen this guidance before it enters a playbook for later prompts, so an intervention need not become a retained lesson. We evaluate DuoGate on AppWorld, $\tau^2$-Bench

---

### [89] DeeperSWE: Same Repository, Deeper Tasks for Coding Agents

**链接**: https://arxiv.org/abs/2612.30583
**作者**: Sicong Li, Zhaoyang Zhu, Zihan Liao, Luyao Ma, Zhihua Zhang, Lei Liu 等 (9 人)
**来源**: cs.CL cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Repository-level coding benchmarks and reinforcement learning (RL) datasets draw many tasks from pull requests where fixes touch only one or two functions because surrounding helper logic is already in place. As agents master these localized fixes, benchmarks lose discriminative power and within-group RL reward variance vanishes, while collecting new pull requests or synthesizing specifications risks prompt-test mismatch, reward hacking, and costly container setup. We introduce SWE-Carve, a deterministic method that expands tasks from existing benchmarks and RL datasets while preserving the issue description, test patch, and base Docker environment. Given a passing reference patch, SWE-Carve traces the call graph and runs tests without invoking an LLM to identify supporting functions whose removal breaks passing tests. Removing varying fractions of these functions from the base commit creates multiple difficulty levels where agents must resolve the issue and restore missing code. Audit

---

### [90] Which Function First? Evaluating Code LLMs for Pre-Confirmation Security Review Prioritisation

**链接**: https://arxiv.org/abs/2612.30962
**作者**: Radowanul Haque, Aftab Ali, Sally McClean, Naveed Khan
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Code LLMs can identify potential source-code vulnerabilities, but this does not answer a practical security-review question: which unconfirmed function should be inspected first? Unlike vulnerability recognition, review urgency also depends on attacker reachability, access constraints, and potential consequences. We investigate whether independent code-LLM judgements can induce urgency-sensitive review queues from code and operational context available before vulnerability confirmation. We construct 120 technically validated vulnerable-patched C pairs with provisional, AI-assisted urgency grades, and evaluate four code LLMs under Code-only and Code+Context conditions alongside random and Flawfinder baselines. Claude places vulnerable variants in all 24 initial Code-only review positions at a 10% budget. Yet, in a separate retrospective ranking of the 120 known-vulnerable functions, its tie-averaged urgency NDCG@10% is 0.320, against a random expectation of 0.388. Conditional urgency-pe

---

### [91] Look Closer, Segment Better: Query-Guided Visual Token Unfolding

**链接**: https://arxiv.org/abs/2612.30454
**作者**: Wenbin Liao, Heyu Sun, Xinyuan Liu, Hao Zhu, Feng Dai
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) demonstrate strong vision-language understanding capabilities, yet precise pixel-level segmentation remains challenging. Existing methods primarily focus on mask representation and generation, while the visual tokens fed into the large language model are typically spatially compressed, weakening local details and limiting segmentation accuracy for complex objects. To address this issue, we propose query-guided Visual Token Unfolding (VTU), which enables fine-grained visual tokens to directly perform in vision-language interaction before mask prediction. VTU first processes coarse-grained visual tokens to achieve a global understanding of the image and the text query, and employs a lightweight router to select tokens for unfolding. The corresponding tokens are inserted before the segmentation token, allowing the segmentation representation to integrate global context and local details. We further introduce router supervision targeting mixed-regio

---

### [92] SimPhysQA: Evidence-Bound Language Annotation of Physical Simulations for Grounded Scientific Question Answering

**链接**: https://arxiv.org/abs/2612.30746
**作者**: Ashraf Abdul-Muumin, Yuxin Zi, Mohammed Yusuf Mujawar, Noorbakhsh Amiri Golilarz, Kaushik Roy
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Simulator-grounded question answering is not new: physical-reasoning benchmarks already pair simulated videos and driving scenes with generated questions. What remains scarce is a reusable language layer that describes dynamical rollouts at trajectory and timestamp level while preserving explicit links to simulator evidence. We introduce SimPhysQA, a resource and annotation pipeline that adds this layer to physics-simulator trajectories from four domains: robotic arm, driving, object pushing/stacking, and tethered loads. An LLM writes trajectory summaries and per-timestamp descriptions from a projection that contains only permitted public evidence. Each sentence carries JSON-pointer bindings to source fields, deterministic code adds event and controller descriptions, and validators check bindings, numerical fidelity, units, frames, timestamps, and specified unsupported-assertion patterns. In a focused audit, three reviewers independently judged 100%, 83%, and 87% of 140 annotation pack

---

### [93] MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal--Organic Frameworks

**链接**: https://arxiv.org/abs/2612.30384
**作者**: Hao Wang, Kehua Feng, Jiyu Cui, Qiang Zhang, Keyan Ding, Huajun Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Metal--organic frameworks (MOFs) have demonstrated strong performance in gas adsorption, storage, and separation. However, their modular construction from diverse metal nodes, organic linkers, and framework topologies gives rise to a vast combinatorial design space, making efficient inverse design challenging. Existing MOF generative models can propose candidate structures, yet they often rely heavily on training distributions, underuse explicit scientific knowledge, and follow one-shot generate-and-screen pipelines that fail to learn from unsuccessful trials. We propose MOFAgent, a knowledge-enhanced self-evolving agent framework for accelerated MOF discovery. MOFAgent integrates MOF knowledge graphs, literature-derived design rules, and historical design experience into an LLM-based planning process, enabling domain-grounded candidate proposal and validation. To improve search under limited proposal budgets, we introduce a self-evolving feedback loop that updates the agent's design s

---

### [94] IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory

**链接**: https://arxiv.org/abs/2612.30095
**作者**: Yilin Zhang, Chunyu Wei, Yueguo Chen
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory systems for conversational agents differ in how they organize memory but share one retrieval primitive: dense embeddings ranked by cosine similarity. We argue that this primitive, not the memory structure, is the bottleneck, because personal recall hinges on rare user-specific identifiers whose exact identity mean pooling averages away. We reframe recall as imprint-following, where each rare token is a trace pointing back to its source session, and instantiate it in IMPRINT, whose single Token Profile Table serves as an IDF-weighted inverted index and drives an online consolidation pool, with no retrieval training, no LLM calls at indexing, and no GPU at query time. We prove that rarity-weighted exact matching keeps a separation margin independent of the retrieval-unit length, whereas the dense margin decays as $L^{-1/2}$; the same result explains why session-level sparse retrieval was dismissed by prior work. On LoCoMo (27 sessions) and LongMemEval (500 sessions), IMP

---

### [95] How Do Stories Influence Online Conversations?

**链接**: https://arxiv.org/abs/2612.31017
**作者**: Joel Mire, Sophie Wu, Karina H. Halevy, Jocelyn J. Shen, Maria Antoniak, Steven R. Wilson 等 (8 人)
**来源**: cs.SI cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How does informal storytelling influence diverse online discourse? Narrative communication has been theorized as a means of persuasion and perspective-taking, yet prior research has mostly relied on lab experiments or narrow observational settings, limiting ecological validity. To address this gap, we conduct a matched observational study of narrative influence on various forms of reader perspective in $25{,}458$ conversations across $48$ online communities, using context-grounded LLM predictions of reader stance, empathy, and integrative reasoning. We further investigate how communicative intent and reader engagement moderate narrative influence. We find that while narrative communication has small positive associations with stance support and, more weakly, empathy in replies, it has a weak negative association with integrative reasoning, and that the heterogeneous storytelling contexts in social media complicate prominent psychological accounts of narrative influence. Altogether, our

---

### [96] Evaluating Cultural Knowledge and Reasoning in LLMs Through Persian Allusions

**链接**: https://arxiv.org/abs/2612.30536
**作者**: Melika Nobakhtian, Yadollah Yaghoobzadeh, Mohammad Taher Pilehvar
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Allusion recognition, a task demanding contextual activation of cultural knowledge, serves as a critical test of LLMs' ability to deploy stored information in open-ended, figurative settings. We introduce a framework for evaluating Persian literary allusions through (1) classical poetry annotations and (2) LLM-generated texts incorporating allusions in novel contexts. By combining knowledge assessments, multiple-choice tasks, and open-ended recognition, we analyze whether failures stem from knowledge gaps or activation challenges. Evaluations across eleven LLMs highlight a notable observation: models exhibit strong foundational knowledge and high multiple-choice accuracy, yet performance drops substantially in open-ended tasks, especially for indirect references. Reasoning-optimized models generalize better to novel contexts, whereas distilled models show marked degradation in cultural reasoning. The gap underscores that LLMs' limitations arise not from missing knowledge but from diffi

---

### [97] MedCOBE: Diagnosing LLMs' Collaboration Failures before Clinical Deployment

**链接**: https://arxiv.org/abs/2612.30989
**作者**: Kai Tzu-iunn Ong, Juhyun Park, Eun Young Choi, Seung-won Hwang, Daye Nam, Jinyoung Yeo
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly deployed as collaborative partners in the clinical domain, supporting clinicians through interaction. Yet their evaluation often relies on MedQA-style benchmarks that assess LLM knowledge in non-interactive, standalone settings. This evaluation-deployment gap raises a question: does an LLM's standalone performance reflect its ability to support clinicians through interaction? Across 20 LLMs, we observe large performance drops in deployment-like interactions, even on cases that the LLMs can solve in standalone settings (e.g., Claude-Opus-5 exhibits an 11.4% drop in decision accuracy). This shows that standalone evaluation alone is not sufficient to anticipate LLMs' failures in deployment. To address deployment-time failures before deployment, we introduce MedCOBE, a simulation sandbox that evaluates LLMs via deployment-like clinician-AI interactions. MedCOBE quantifies LLMs' interaction behavior: ability to properly react to clinician input in inte

---

### [98] Recovering Unlearned Information in LLMs via Inter-Layer Guidance Decoding

**链接**: https://arxiv.org/abs/2612.30611
**作者**: Wenxuan Li, Jialei Fan, Geng Hong, Zhenxing Qian, Xiaoyu You, Yun Xiong 等 (8 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM unlearning aims to remove sensitive or copyrighted knowledge introduced during pretraining without full retraining. However, prior work shows that limited post-unlearning updates may recover supposedly forgotten content. We investigate the mechanism behind this reversibility by tracing target-related signals across layers during generation. Our analysis reveals a clear rise-and-fall pattern in late layers: the target signal builds through late-intermediate layers and peaks just before the final layer, only to be sharply suppressed at the final decoding step. This superficial unlearning effect exposes an inference-time recovery channel. Motivated by this abrupt reversal, we introduce Inter-Layer Guidance Decoding (IGD), which recovers target information by reusing pre-suppression evidence at inference time without parameter updates. We further observe a central-concept recall pattern, with shared target-related concepts emerging in intermediate layers. Building on this observation, 

---

### [99] Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research

**链接**: https://arxiv.org/abs/2612.30146
**作者**: Yi Wu, Klemen Kloboves, Ruixiao Sun, Daokun Jiang, Mengyu Fu, Yujie Zhou 等 (10 人)
**来源**: cs.IR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can now implement new modeling ideas in hours, shifting the bottleneck in large-scale recommender systems from ideation to evaluation, where verifying a change in production still takes weeks to months. A common way to evaluate faster is to train on a random subsample of traffic, but random subsampling thins out the user-item interaction graph and degrades model quality. We instead propose the Regional Sandbox: train the unchanged production architecture on all data from one small, self-contained region, preserving dense local interactions at a fraction of the cost. Evaluated on the ranking model of a major short-form video platform, the Regional Sandbox matches production quality in a live regional experiment, whereas an equal-size random-subsample model significantly degrades satisfied user engagement. It trains an order of magnitude faster in streaming mode -- and nearly two orders of magnitude faster on a materialized snapshot -- while producing an offline signal with lo

---

### [100] When What to Model Is Unclear: Developing Social Simulations for Wicked Policy Problems

**链接**: https://arxiv.org/abs/2612.30558
**作者**: Yuxuan Li, Kyzyl Monteiro, Sauvik Das, Hirokazu Shirado
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Social simulations can help policy practitioners reason about wicked problems involving rare, high-stakes situations difficult to observe directly. Yet informing a concrete setting requires representing consequential context, which may not be fully known in advance. We study how contextualized social simulations can be developed through a 28-month collaboration with emergency preparedness professionals. Our analysis shows provisional simulations made assumptions and behaviors inspectable, helping practitioners identify consequential context and grounding needs; successive revisions exposed further dependencies. We characterize this pattern of iterative development as recursive modeling. Context expanded beyond agent characteristics to social relationships, physical conditions, institutional procedures, and historical knowledge. LLM agents supported this process by making emerging context easier to enact, while behavior under incomplete specifications increased grounding needs. Our find

---

### [101] Beyond AI for Software Engineering: When Agent Skills Leave the Codebase

**链接**: https://arxiv.org/abs/2612.30917
**作者**: Matteo Vaccargiu, Giuseppe Destefanis, Daniel Graziotin
**来源**: cs.SE cs.AI cs.CY
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative AI reaches people as patients, clients, and citizens, and software agents extend what it does for them through skills: natural-language instruction files that tell an agent what to do and when. The skill format was designed for software engineering (SE) tasks and carries none of the review that SE applies to code, yet millions of skill files have appeared on GitHub, and which domains they serve is unknown. If skills encode procedures from medicine or law, the format has reached people who hand professional tasks to agents and who may not be able to check what a skill instructs. We select 253,002 skills from the GitSkills dataset with a domain-keyword filter, classify them into the OECD Fields of Research and Development with zero-shot large language model prompting validated against manual annotation, and compare how widely skills in each field are copied and how often they are revised. We find that (i) 40.8% of these keyword-selected skills target professional domains outsi

---

### [102] Community Alignment for AI Community Note Writing

**链接**: https://arxiv.org/abs/2612.30715
**作者**: Haiwen Li, Soham De, Xiaoyang Cao, Jay Baxter, Brad Miller, Martin Saveski 等 (7 人)
**来源**: cs.CL cs.AI cs.SI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can generate contextual notes to address potentially misleading online content, but determining when and what additional context would be helpful remains challenging. This is a key challenge in crowdsourced fact-checking communities such as X Community Notes, where contributors with diverse viewpoints typically disagree. Inspired by Reinforcement Learning from Human Feedback, we develop the community-aligned writer (CA writer). This writer learns from historical community evaluations to predict individual evaluations and aggregates these predictions to guide note writing and submission toward helpfulness across perspectives. In a 45-day study conducted via Community Notes' AI Note Writer API, the CA writer increased the production of "Currently Rated Helpful" (CRH) notes, notes that are rated helpful across perspectives and are therefore displayed publicly alongside the post on X, by 29.7% relative to a strong prompted-LLM baseline using the same underlying

---

### [103] Cross Encoders for Natural Logic: Data and Models

**链接**: https://arxiv.org/abs/2612.30435
**作者**: Maximilian Petrowitsch, David Bourget, Chris Kapulkin
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural language inference is almost always treated as a three-way task with the labels entailment, contradiction and neutral. Natural logic distinguishes seven relations instead, separating for example equivalence from entailment and the denial of a sentence from a merely incompatible sentence, but there is almost no data to learn them from. We build a seven-way training corpus from existing three-way and paraphrase datasets. Each human annotation fixes a set of possible relations, and an LLM decides which member of the set holds. We add pairs manufactured by logical operations and a synthetic corpus with exactly computed labels. On this corpus we train cross-encoders that predict the seven relations directly, through the four primitives of natural logic, or both, with a loss that learns from label sets. The LLM labels clearly improve every test of logical relations, while label sets add little. Building the primitives into the model helps only where the labels leave the relation open

---

### [104] MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay

**链接**: https://arxiv.org/abs/2612.30181
**作者**: Leikun Liang, Guoshuai Wang, Yushan Han, Xingsheng He, Qifang Zhao, Xiaoxiao Xu 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) has become an increasingly common paradigm for training LLM memory builders that compress multi-session dialogues into external memory. Yet existing rewards leave retention under-supervised: terminal rewards re-test old facts only once at the end, while dense session-level rewards certify only that newly written content is answerable now. Later memory maintenance can therefore render previously answerable questions unanswerable without these rewards noticing---a failure mode we formalize as silent forgetting and measure with a longitudinal protocol separating never-acquired, stably retained, and silently forgotten outcomes, plus the normalized Memory Retention Length (nMRL). We propose MemRetain, which replays historical questions against the current memory as a retention reward. Uniform replay already reduces forgetting, yet a training-side diagnosis shows that it squanders most of its budget: ${\sim}75\%$ of replay groups score identically across rollouts 

---

### [105] Scaling Relationships and Family Resemblance Effects in LLMs Across Self-Knowledge and Self-Regarding Disposition Metrics

**链接**: https://arxiv.org/abs/2612.29685
**作者**: Elijah N. Boardman
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Some LLM self-modeling constructs vary strongly with scale, while others depend primarily on model family. A variety of previously published self-recognition and self-regarding disposition metrics are tested under a unified protocol over 60 models spanning 20 model families from 0.26B to 402B non-embedding parameters. Many self-related metrics increase with model scale, including stated goal-guarding, verbal eval-awareness, persona consistency, self-prediction, and paired text self-recognition (but the relationship disappears after text quality control). Across these metrics, self-related size scaling is largely inseparable from capability on multiple-choice tests (MMLU-Pro). Model family effects (spec, architecture, training, etc.) explain more variability than scale in some cases, including two-role self-preservation tendencies and stated goal-guarding for changes that are neutral or more-HHH (helpful, honest, and harmless). For example, although a model's stated resistance to changi

---

### [106] TTS-Route: Query-Adaptive Test-Time Scaling Graphs on the Fly

**链接**: https://arxiv.org/abs/2612.29495
**作者**: Fali Wang, Jingying Zeng, Zhenwei Dai, Ziwei Dong, Pasan Dissanayake, Yue Xing 等 (10 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-Time Scaling (TTS) improves large language models (LLMs) by allocating additional computation at inference time. However, existing work typically optimizes task-level compute allocation, such as using a single TTS graph across a task, overlooking substantial variation in per-query compute requirements. We therefore study a novel problem of query-adaptive TTS routing: given a weak-to-strong LLM pool and a target average compute budget, the goal is to adaptively select the model, scaling strategy, and realized TTS graph for each query. This is challenging because non-Euclidean TTS graphs are difficult to predict directly, informative configuration signals remain unclear, and global compute must be allocated adaptively across queries. To address these challenges, our pilot experiments reveal three insights: (1) TTS graphs should adapt to runtime response quality; (2) per-action success probabilities provide a stable learning target; and (3) low-cost probe responses and verifier feedb

---

### [107] PromptDub: Multimodal Director Prompts for Expressive Dubbing Resynthesis

**链接**: https://arxiv.org/abs/2612.29967
**作者**: Waris Quamer, Fanjie Kong
**来源**: eess.AS cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Expressive dubbing resynthesis requires speech that mirrors the emotional arc and delivery style of the original performance. Many expressive TTS systems use static emotion labels, text-only prompts, or utterance-level style cues that overlook the visual and acoustic context human dubbing artists naturally use. We introduce PromptDub, a multimodal dubbing-director pipeline that converts video, audio, and script into concise, human editable natural language directions for an LLM based TTS model. A vision language model captures scene dynamics and character affect; an audio language model extracts vocal delivery cues; and an LLM fuses both into structured director prompts encoding global affect and within-utterance emotional progression. We also introduce a DTW-based emotion trajectory metric for evaluating frame-level temporal emotional coherence in synthesized speech. On the MELD-ST benchmark, PromptDub improves global emotion similarity to 0.90 (vs. 0.87), reduces emotion-trajectory D

---

### [108] iMS Priority: A Resilient Scheduler for Chains of Intelligent Microservices

**链接**: https://arxiv.org/abs/2612.29803
**作者**: Sajad H. Al Hamada, Arvind Krishnamurthy, Dongfang Zhao (University of Washington)
**来源**: cs.DC cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM agent turns one user request into a chain of dependent model calls: a ReAct loop, a tree search, a multi-turn conversation. Serving engines still schedule each call as an independent request, and schedulers that look across calls rank an agent only by the service it has already received. We view the design patterns inside an agent as Intelligent Microservices: each is invoked by a prompt, keeps state in the KV cache, and follows a characteristic computation rhythm, the way its remaining work changes as it runs. iMS reads that rhythm from the structure of the running call graph with a meta-trained graph encoder and orders requests in a multi-level feedback queue whose levels come from the predicted remaining time of the agent's pattern. A bounded TD3 residual, trained with a slowdown reward that charges an agent for its own waiting and for the delay it inflicts on others, shifts each agent by at most one level. All learning runs in a control plane beside the engines, off the toke

---

### [109] VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding

**链接**: https://arxiv.org/abs/2612.30433
**作者**: Zha Zhongyi, Jiawen Wei, Guangrui Ma, Yanbo Chen, Yuanbo Peng
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The generative model produces text and temporal tokens through a shared head; a separately adapted regression variant provides numerical forecasts. Evaluation distinguishes history-only, history-predicted text, and target-derived oracle text. On M4, the regression variant achieves weighted OWA 0.8685 without future text and 0.8485 with PatchTST-predicted L2 context, although gains vary across datasets and the added TOTEM baseline remains stronger overall. The model also leads five held-out synthetic understanding metrics and a

---

### [110] Advancing Auto-bidding with Theory-Empowered LLMs

**链接**: https://arxiv.org/abs/2612.29837
**作者**: Qingmao Yao, Qun Hu, Zhaohua Chen, Xinyu Zhang, Shiping Song, Qianyu Zhu 等 (10 人)
**来源**: cs.GT cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose LLM4Bid, an auto-bidding heuristic that uses only a general-purpose LLM to interpret the bidding environment and directly make numerical decisions online. We provide the LLM with a decision context comprising three components: guidance derived from prior theoretical work on auto-bidding; recent bidding states, decisions, and outcomes; and empirical reference ranges for bidding decisions. On AuctionNet, LLM4Bid achieves state-of-the-art performance and outperforms an expert-dependent baseline using the same LLM backbone, challenging the widely held view that LLMs lack the numerical precision needed for effective auto-bidding and suggesting that sufficient domain-specific guidance may be key to successful LLM bidding. LLM4Bid also adapts better to unseen constraints than Decision Transformer, underscoring the potential of LLM reasoning to support adaptation to new bidding scenarios. Further analysis indicates that theory guidance is the most influential of the three decision-c

---

### [111] RoLT: Robot Learning with Text

**链接**: https://arxiv.org/abs/2612.30082
**作者**: Zhipeng Cai, Shugao Ma, Xitong Yang, Beibei Liu, Sizhe An, Robert Wang 等 (7 人)
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text. We reveal two bottlenecks for text-based approaches: 1) Model task-irrelevant details with text hurts performance. 2) Consume single time-step inputs is sub-optimal. RoLT solves them by: 1) Predicting sparse Ramer-Douglas-Peucker actions. 2) Using 2 time-step visual inputs. With standard VLM training, RoLT achieves 99.1%, 88.9% and 61.0% success rates on LIBERO, RoboTwin 2.0 and RoboCasa-GR1, outperforming SOTA VLAs with similar or more training budgets. Leveraging standard LLM acceleration technique

---

### [112] An AI-Based Virtual Client for Educational Role-Playing in the Training of Online Counselors

**链接**: https://arxiv.org/abs/2612.29487
**作者**: Eric Rudolph, Natalie Engert, Jens Albrecht
**来源**: cs.CY cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The paper presents the Virtual Client for Online Counseling (VirCo), a novel system for training online counselors through simulated client interactions. Addressing the rising need for digital communication skills in counseling, VirCo leverages large language models (LLMs) to create a chatbot that generates realistic responses from different client personas. The approach complements traditional role-playing methods in academic training, offering independent practice opportunities without direct supervision. To ensure privacy VirCo's chatbot interface uses an open-source LLM for response generation. The system's dataset comprises detailed persona descriptions and transcripts from role-play sessions, contributing to the authenticity of the training experience. The evaluation of the quality of the conversations utilized both human evaluators and LLMs. Results show a high degree of coherence and persona alignment in responses, highlighting VirCo's effectiveness as a training tool. The pape

---

### [113] VideoTBA: Building Time Budget Awareness into Long-Video Reasoning Agents

**链接**: https://arxiv.org/abs/2612.30006
**作者**: Kangsan Kim, Bhagyashree Puranik, Rohit Gupta, Jayakrishnan Unnikrishnan
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Current long video agents ignore how long the user is willing to wait. Given a short time budget, they frequently fail to answer within the budget, and when forced to answer, they are much less accurate. To address this, we introduce time-budgeted long video question answering, a new problem in which a video agent must answer within a user-specified wall-clock budget, and study how to train agents to adapt their strategy to the given budget. We first build a time-budgeted harness that reports the remaining time at every turn and enforces a strict deadline, and train VideoTBA, an 8B multimodal LLM agent, in two stages. Supervised fine tuning distills a teacher, whose trajectories are timed by a simulated student clock, which predicts how long each turn would take the student, so that it learns its own pace. Next, we introduce Time-Budgeted GRPO which rewards answers given in time and grounded in the retrieved evidence. Evaluated under diverse time budgets from 15 to 120 seconds on four 

---

### [114] Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference

**链接**: https://arxiv.org/abs/2612.31103
**作者**: Changjo Lee, Suhwan Kim, Myeonggyun Han
**来源**: cs.DC cs.CL cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference. However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching. Existing approaches reduce expert weight demand through expert skipping and mixed-precision quantization, but largely leave the input-dependent trade-off between expert count and precision underexplored at runtime. We present an on-device MoE inference system that jointly optimizes expert count and per-expert precision for each token and MoE layer under a shared average bit budget. Our system employs calibration-aware error prediction to evaluate candidate configurations without executing their experts, and combines phase-aware sensitivity estimation with online budget control to adaptively allocate bits across tokens and layers. Experiments wi

---

### [115] Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence

**链接**: https://arxiv.org/abs/2612.30761
**作者**: Yihong Tang, Guilong Li, Chunwei Yang, Fengjie Liang, Junlin He, Ao Qu 等 (10 人)
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many LLM agent frameworks for automated discovery have emerged recently. They usually bundle single-agent search and multi-agent orchestration designs into one system. Which component drives their gains remains underexplored. To study this, we build Agent Stave, an extensible and composable infrastructure that fairly evaluates these methods. It faithfully ingests task environments, single-agent search, and multi-agent orchestration methods from their source code, and then composes these designs and evaluates them under identical settings. We find that existing multi-agent methods do not consistently outperform their single-agent counterparts. Agents sharing progress without maintaining distinct search directions tend to converge early, while pruning agents by score can discard promising solutions that these agents are still developing. We propose Polyphonic Agents, where a hierarchy of orchestrators coordinates parallel agent tracks in separate workspaces. Each track has its own orches

---

### [116] LR-Bench: Diagnosing and Mitigating Left-Right Confusion in MLLMs for Human-Centric Spatial Understanding

**链接**: https://arxiv.org/abs/2612.30357
**作者**: Jiahang Zhang, Yushuo Guan, Yuanxing Zhang, Shuai Yang, Jiaying Liu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human subject-centered left-right (LR) discrimination, i.e., answering ``which is his left hand'' in the depicted person's own frame of reference (FoR) rather than in screen coordinates, is a fundamental capability for human-centric vision-language applications. We find that current multimodal large language models (MLLMs) fail at this task in a systematic way. Most open-source models score near chance, and for most mirror pairs their prediction stays the same after the input is horizontally flipped, which means the errors are systematic rather than random. To diagnose this failure, we introduce LR-Bench, a benchmark of 8,048 human-annotated binary QA pairs over 2,942 in-the-wild images and 1,809 video clips, spanning appearance, action & pose, spatial relation, and temporal dynamics, and evaluated with binary accuracy, a mirror-paired consistency score, and an LLM-judged caption protocol. Beyond evaluation, we propose Spatial Latent Prompt (SLP), a plug-in that injects an input-derive

---

### [117] KNIT: Recovering the Passage That Top-k Truncation Cuts

**链接**: https://arxiv.org/abs/2612.30020
**作者**: Zongye Lyu, Yu Liu, Lizhen Qu
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-augmented generation (RAG) passes the top k passages of a retrieval pipeline to the LLM that answers. For a multi-hop question, the evidence is complete only when the top k holds every passage of the question's evidence chain. But top-k selection scores each passage on its own, by how well it matches the question. The passage that completes a chain is often linked to the others only through a bridge entity the question never names, so it ranks low and falls outside the top k. We introduce KNIT, a training-free layer that selects the top k as a set. KNIT keeps the pipeline's relevance scores and adds links between passages that share an entity, read from a graph built once per corpus. A graph stage selects 2k linked passages that together cover the question, and one LLM call keeps k of them. We apply one configuration, fixed on MuSiQue, to five published retrieval pipelines on five corpora. We measure chain completion: the share of questions whose top 5 holds the whole chain. 

---

### [118] Evidence-Guided Scientific Agents for Molecular Photophysics

**链接**: https://arxiv.org/abs/2612.31142
**作者**: Kuo-cheng Wu, Zexin Wei, Zijie Qiu, Tan Lee, Shuquan Ye, Zhihui Wang
**来源**: cs.AI cs.CL physics.chem-ph
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. Mechanism recovery is scored against source-reported annotations, evidence support with mechanism-specific criteria (MechRubric), and both jointly with ES-nDCG@3. Neither chemistry-specialized models nor tool-augmented LLMs reliably outperform direct reasoning. We propose MechCAL, a planner-centered multi-agent loop that targets evidence gaps, collects structural and computational evidence, and audits each claim. Across three backbones, MechCAL improves ES-nDCG@3 

---

### [119] Newer Models, Same Mistakes: Measuring Package Hallucination Across Successive Language Model Releases

**链接**: https://arxiv.org/abs/2612.29676
**作者**: Ruining Yang, Nick Nikiforakis
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Developers are increasingly relying on large language models (LLMs) to generate code. Existing research indicates that LLMs are prone to hallucinating nonexistent package names. This creates a potential supply chain attack: attackers can register these names on public package registries (such as PyPI) and hijack code generated by an LLM. Although model providers frequently release model updates, it remains unclear whether newer releases produce fewer such package hallucinations than older ones. In this paper, we investigate package hallucination across different model releases through a two-part analysis. First, we review nine related studies, summarizing their evaluation methodologies and synthesizing their agreements and disagreements regarding package hallucination. We find that due to the differences among these studies in their prompts and measurement methods, their results cannot be combined and their comparisons within a model family reach different conclusions. To address this 

---

### [120] Code as Policies via Geometry-Conditioned Branching and Evolution

**链接**: https://arxiv.org/abs/2612.30258
**作者**: Yuanlin Duan, Wensen Mao, He Zhu
**来源**: cs.RO cs.AI cs.LG cs.PL cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Synthesizing robot-control programs from language requires geometric information that object poses alone do not provide, including functional directions and interaction locations. We introduce LOGIC, a geometry-conditioned policy synthesis framework that maps task instructions to a search space structured around geometric hypotheses and task-relevant control parameters. For each hypothesis, an LLM constructs an execution plan, identifies the parameters needed to carry it out, and generates parameterized control programs. Environment rollouts guide both parameter optimization and selection among hypothesis-conditioned programs. Execution feedback also refines the search space itself: failures guide revisions to the geometric hypotheses and task-relevant parameterizations that define subsequent policy candidates. New programs are then generated and optimized within this revised space. This combination of search-space construction, execution-based optimization, and feedback-driven refinem

---

### [121] Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes

**链接**: https://arxiv.org/abs/2612.29884
**作者**: Chaoyi Huang, Gangyi Luo
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI agents do millisecond-scale work between second-scale LLM waits. A bare-metal Claude Code trace makes the mismatch concrete: 54.31 s of LLM calls, 0.30 s of exclusive tool execution, and 1.1-1.3 ms for a Python source-file read or write. Stateful sandbox systems resume a full microVM before such work; published reference figures are approximately 570 ms on E2B and less than 500 ms on Agent Substrate, so over 99% of compute time can be spent swapping state rather than doing agent work. This report presents Sandswap, a compute-disk decoupled tinyVM pooling architecture. A tinyVM is not a smaller microVM: it is a stateless, hardware-isolated execution slot that runs a custom-hardened Linux kernel but has no persistent disk and only a PID 1 Warden at rest. Sandswap keeps a resident clean tinyVM pool and hot-swaps each agent's SandFS (the agent's rootfs) through virtio-fs. Warm gateway P95 is 0.88-0.96 ms, cold P95 is 1.99-2.19 ms, and asynchronous swap-out is approximately 3.1 ms; one t

---

### [122] Enhancing 3D Medical MLLM via Reverse Chain-of-Thought Reasoning

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.28370&hl=zh-CN&sa=X&d=2598621163203818295&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9ee9gA4fEqwOnKppb8k8Jny7&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=1&folt=kw-top
**作者**: W Cao, J Liu, S Ma, W Chang, R Yuan, B Shi 等 (8 人)
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In this paper, we present MORSE, a knowledge-guided and hypothesis-driven reverse reasoning MLLM for 3D medical imaging that generates verifiable pathways and improves diagnostic performance. To provide the essential visual and linguistic

---

### [123] Combining MLLM and Topic Modeling for Automated Video Analysis: A Case Study of the Belarusian Protest Documentary» We Didn't Know Each Other Before This …

**链接**: https://scholar.google.com/scholar_url?url=https://zfdg.de/2026_016&hl=zh-CN&sa=X&d=6997700088137310602&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9ecUcWEW5XSIp6W4jKYH_BLk&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=2&folt=kw-top
**作者**: I Sulzhytski, G Howanitz, M Kaltseis - Zeitschrift für digitale Geisteswissenschaften, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This case study demonstrates how multimodal large language models (MLLMs) can extend manual film analysis. It combines automated image annotation with established Digital Humanities methods into a› distant viewing‹ pipeline and applies

---

### [124] Can Multimodal Large Language Models Perceive Landscapes Like Humans? A Systematic Review of MLLM -Based Visual Environmental Perception

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2073-445x/15/12/2487&hl=zh-CN&sa=X&d=3104668863100042462&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9ecLVeH3VPs9iE05r3RJTiV6&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: H Gao, SA Bakar, S Maulan, J Yang, R Smardon - Land, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Multimodal large language models (MLLMs) are increasingly used, typically zero-shot, to rate perceptual attributes of landscape scenes, but their correspondence with human judgement remains unclear. Following PRISMA 2020, we searched Web of

---

### [125] Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation

**链接**: https://arxiv.org/abs/2612.29722
**作者**: Aviya Maimon, Issar Tzachor, Amir David Nisan Cohen, Rami Ben-Ari, Reut Tsarfaty
**来源**: cs.CV cs.CL
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal Large Language Models (MLLMs) are typically evaluated using benchmark scores that are often interpreted as stable measures of model capability. In this work we demonstrate inconsistencies in the VLM/MLLM performance measures in popular benchmarks. Instead, rankings tend to align with benchmark identity. That is, tasks within a single benchmark, even those targeting different capabilities, yield similar model rankings. % Crucially, we identify \emph{task formulation}, the textual definition of the task input and output format, as a source of such discrepancies. To study this, we construct controlled variants of benchmarks, holding the visual content and semantic goal fixed for each item, while varying the task formulation (binary, multiple-choice, or open-ended). We demonstrate that this change can substantially alter model success on the same example, the resulting overall model rankings\rev{, and on items verified to be semantically equivalent across formulations. Model ran

---

### [126] Probabilistic Keyframe Selection for Efficient Video Understanding with Multimodal LLMs

**链接**: https://scholar.google.com/scholar_url?url=https://www.diva-portal.org/smash/get/diva2:2126328/FULLTEXT01.pdf&hl=zh-CN&sa=X&d=18437372236494910142&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9ecmmLQ7anloGCGwek7mKE2R&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=7&folt=kw-top
**作者**: H Eidmann
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> We propose ProbQFS, a two-stage pipeline that requires no modification of the underlying MLLM . In the first stage, the query–frame similarity signal—measured by the cosine similarity between CLIP embeddings—is modelled as a latent function of

---

### [127] A Wearable Multimodal Mobility Support System for Visually Impaired People

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11819373/&hl=zh-CN&sa=X&d=16738046369665544699&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9ecZw2kf0y8IrLuVfDu_sb2a&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=5&folt=kw-top
**作者**: KC Zhu, JQ Liu, T Tateyama, YW Chen - 2026 IEEE 15th Global Conference on …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> A third, network-dependent MLLM function is invoked at startup and when selected object classes are detected to describe visual context … The MLLM is used for two functions outside the time-critical processing loop. At system startup, after

---

### [128] Prompt Refinement for Vision-Language-Action Models Under Incomplete Instructions for Robot Control

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11819408/&hl=zh-CN&sa=X&d=4865415934071012581&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9efnglZjP06JRxi82KoVu82N&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=3&folt=kw-top
**作者**: S Kawamura, T Seino, N Saito, R Togo, T Ogawa… - 2026 IEEE 15th Global …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Our approach uses an MLLM to iteratively convert incomplete user instructions into executable prompts by analyzing image sequences and execution logs from failed simulated episodes. Experimental results showed that the method improves

---

### [129] When Gaze Meets Speech: Multimodal Multi-Person Speech and Gaze Behaviour Understanding

**链接**: https://scholar.google.com/scholar_url?url=https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/00430.pdf&hl=zh-CN&sa=X&d=3259950506208967720&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9edIQbZkT46UG_MUXCFzX5Ne&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=8&folt=kw-top
**作者**: C Peng, T Lian, O Celiktutan
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> We leverage an MLLM to generate scene-level descriptions that provide high-level … text by MLLM in Figure 4. Each frame in the picture shows a conversational scene in the Easycom-Gaze dataset. The text below each image corresponds to the sentence

---

### [130] Performance Optimization for Semantic Communication Driven Multi-Agent Collaboration System

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/8782661/8901158/11849592.pdf&hl=zh-CN&sa=X&d=17710758020455901537&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9ec2Wj0vebtrV4wOzCcQkdah&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=6&folt=kw-top
**作者**: J Zhang, H Tong, H Shi, P Si, Z Yang, T Luo 等 (8 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> heterogeneous MLLM parameters, leading to divergent interpretations of the same semantic information. To this end, this paper proposes a semantic communication driven multi-agent framework where each agent uses soft prompt

---

### [131] YOLO2MLLM: object-centric cross-architecture distillation for spatially aware multimodal large language models

**链接**: https://scholar.google.com/scholar_url?url=https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14539/1453915/YOLO2MLLM--object-centric-cross-architecture-distillation-for-spatially-aware/10.1117/12.3139380.short&hl=zh-CN&sa=X&d=14886826033859994492&ei=HmEpa8vtBMa36rQP5fnK2AU&scisig=AC6f9efCdNFHY_dH6gm9DSCTmGJw&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=4&folt=kw-top
**作者**: J Zhang, Y Wang, M Fan, Z Jiang - … Conference on Intelligent Computing and System …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> MLLM . Importantly, we do not claim feature, relational, response distillation, or pseudo-instruction tuning to be individually novel. Instead, teacher detections provide shared object indices and spatial anchors; the pre-merge MLLM … -to-autoregressive- MLLM

---

### [132] MANAS-2: Constrained Reconstruction for EEG Foundation Models

**链接**: https://arxiv.org/abs/2609.13717
**作者**: Arvasu Kulkarni, Aditya Ray Mishra, Jeet Bandhu Lahiri, Mahir Jain, Parshva Runwal, Lakshya Saini 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [133] Beyond Accuracy: Robustness, Interpretability and Expressiveness of EEG Foundation Models

**链接**: https://arxiv.org/abs/2605.17562
**作者**: Urban \v{S}irca, Maryam Alimardani, Stefanos Zafeiriou, Konstantinos Barmpas
**来源**: cs.LG cs.AI cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [134] Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining

**链接**: https://arxiv.org/abs/2612.31108
**作者**: Honglin Li, Ang Li, Haifeng Liu, Longjie Ran, Zhenyu Wang, Honglin Hu
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG foundation models aim to learn general-purpose latent representations from raw recordings, yet different physiological structures are not equally easy to discover in a single signal space. We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space. Although a deterministic change of feature space adds no information, it can make target structures more accessible to a finite learner. Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space. Without any learning, our parameter-free operators already perform better than most released pretrained models, underscoring the role of the feature space prior to representation learning. We ins

---

### [135] Beyond Visual Realism: Testing the Neural Separability of Real and AI-Generated Faces with Single-Trial EEG

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/16/24/12566&hl=zh-CN&sa=X&d=11857898241688685908&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9ecfhSyofvj9KN1evQzIRW3i&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: E Mengozzi, AM Proverbio - Applied Sciences, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> , yet whether single-trial electroencephalography ( EEG ) carries sufficient information to decode … We analysed 9878 EEG trials from 26 participants viewing photographs and StyleGAN2-… These findings demonstrate that single-trial EEG

---

### [136] NeuroRegen: Development Considerations for Wearable EEG , Multimodal Sensing and AI in Mood and Attention Assessment

**链接**: https://scholar.google.com/scholar_url?url=https://www.intechopen.com/online-first/1267100&hl=zh-CN&sa=X&d=1024209355845072786&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9efI64RWf2oftYXy3fhg2CHa&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: J Gao, J Fan, CPW Cheng
**来源**: 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Wearable electroencephalography ( EEG ) allows … EEG spectral and task-related features, autonomic measures, recording artifacts, and the influence of medication and everyday context. NeuroRegen is presented as a multimodal research strategy

---

### [137] Exploratory selection of stage-wise EEG features associated with test anxiety during a Sternberg working-memory task

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41539-026-00467-x_reference.pdf&hl=zh-CN&sa=X&d=3422764762091902600&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9efWD2t74rbO8-_0lOa5TKfB&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: J Xia, B Zhang, S Yang, W Liu, C Dai, H Wei 等 (8 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This secondary analysis examined task-state electroencephalographic ( EEG ) features associated with test anxiety during a Sternberg working-memory task. EEG data from 75 Chinese undergraduates classified as having high or low test anxiety

---

### [138] EMDiT: A Multimodal Diffusion Transformer for Unified EEG Decoding

**链接**: https://arxiv.org/abs/2612.30935
**作者**: Weihao Li, Jiaxin Qi, Shaofeng Zhang, Xinting Hu
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A fundamental challenge in EEG-based brain-computer interfaces (BCIs) is to model the relationships among stimulus-evoked neural responses, perceived visual content, and natural language. However, existing frameworks typically treat EEG image reconstruction and EEG captioning as separate tasks, training task-specific models independently and leaving shared image-text semantics underexploited. To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly models both tasks within one backbone. Specifically, EMDiT first learns an image-text-aligned EEG representation via contrastive learning, and then projects the aligned EEG, image, and text features as separate token streams into a joint image-text space in a multi-stream MM-DiT. Modeled through cross-modal attention and mask-conditioned generation, this shared space enables text supervision to enforce semantic fidelity in image reconstruction and visual features to enrich EEG captions with fine-g

---

### [139] Frequency-Aware Deep Learning with Electrode-Position Harmonization for Multi-Class EEG Analysis Across Heterogeneous Neurological Cohorts

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2227-7390/14/24/4685&hl=zh-CN&sa=X&d=13569836177903632419&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9eenOrf9qCbi4HnEs1680pSm&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: C Bunterngchit, LH Baniata, MH Baniata, J Atwan… - Mathematics, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG pipelines relied on and learns discriminative patterns directly from the recordings [4]. Yet three issues keep recurring in the literature. First, many existing EEG … This study investigates frequency-aware representation learning across

---

### [140] NeuroSAGE: Selective-Fallback Scalp- EEG Classification Under Analytical Edge-Communication Constraints

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2504-2289/10/12/441&hl=zh-CN&sa=X&d=4938843648870694523&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9efgYWhmprRVKu1ThJedpWH4&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: ALS Al-Karawi, H Yılmaz, R Yılmaz, H Albayati… - Big Data and Cognitive …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Background: Previous versions of this study used a mixed 32-position input template that included undocumented auxiliary signals, preventing a defensible interpretation as scalp- EEG channel reduction. We therefore performed a complete reviewer-resolution

---

### [141] Prespeech EEG covaries with upcoming speech rate during conversation

**链接**: https://scholar.google.com/scholar_url?url=https://academic.oup.com/cercor/article/36/12/bhag208/9259298&hl=zh-CN&sa=X&d=2346389298717334493&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9edSWisdgkoWuBlUEShliJ3L&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: H Yamasaki, P Blache, D Schön - Cerebral Cortex, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Neurally, mass-univariate mixed-effects analyses showed that prespeech EEG covaried with the participant’s upcoming speech rate. A … no corrected EEG association with partner rate before self-speech onset. Thus, upcoming production

---

### [142] Neural Signatures of Programming Expertise: Classifying Programmer Skill Levels Using EEG Data

**链接**: https://arxiv.org/abs/2606.30879
**作者**: Maurice Rekrut, Mahima Mahabaleshwar Acharya, Taisiia Ulianova, Norman Peitek, Annabelle Bergum, Mariya Toneva 等 (7 人)
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [143] EEG microstate alterations during virtual reality cue-induced craving in alcohol use disorder

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41398-026-04611-4_reference.pdf&hl=zh-CN&sa=X&d=18446498180707573546&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9ecRM4CZkvLz8YDF7FnJMZwu&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: X Wang, G Tao, Q Huang, S Huang, Z Liao, X Chen… - Translational Psychiatry 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study developed a virtual reality (VR)-based alcohol cue exposure paradigm to investigate electroencephalography ( EEG ) microstate characteristics and their clinical relevance in individuals with alcohol use disorder (AUD). A total of 110

---

### [144] Virtual Reality Applications for Youth Anxiety and Depression: Current Evidence and Perspectives on EEG Integration

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S3117438826000300&hl=zh-CN&sa=X&d=7197957294297677003&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9eeLmXYavrqCJwQcLfdaTGhI&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: HL Liu, C Zhao, C Kang, L Cao, N Ma - Brain Science and Child Development, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) may complement VR by providing time-resolved measures … However, the clinical utility of EEG -based biomarkers and machine learning approaches … the opportunities and challenges of VR- EEG integration

---

### [145] AdaRelate: Learning to Acquire Multiscale Evidence for EEG Emotion Recognition

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.28615&hl=zh-CN&sa=X&d=1349070233790311440&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9ecpdIasngb3svhyt9iLs5Ex&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: Q Li, B Chen, Z Song, Y Wang, G Huang - arXiv preprint arXiv:2612.28615, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Emotion-related EEG structure spans individual channels, geometry-defined regions, and relations between regions, yet the useful scale and target change with each recording. Existing static and sample-adaptive graphs generally instantiate a broad

---

### [146] Brain-Guided Personalized Calibration for EEG -to-Image Retrieval Beyond Encoder Adaptation

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.28754&hl=zh-CN&sa=X&d=8898595333501889702&ei=HWEpa5jIL-LKieoP7ZLuoAU&scisig=AC6f9ef6kzd9t6IcJb3SnW5FeN2r&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: K Haydarov, X Liu, Y Fu, Y Wang, H Ombao, E Adeli… - arXiv preprint arXiv … 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> The bias they cause persists after fine-tuning, and averaging more repeated EEG responses makes … On THINGS-EEG2, BrainPC improves each of 13 EEG encoders, including the five most … With uncalibrated EEG encoders and the five

---

### [147] Riemannian Geometry-Preserving Variational Autoencoder for MI-BCI Data Augmentation

**链接**: https://arxiv.org/abs/2603.10563
**作者**: Viktorija Po\c{l}aka, Ivo Pascal de Jong, Andreea Ioana Sburlea
**来源**: cs.LG
**匹配关键词**: BCI
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [148] Time Series Foundation Models Can Be Effective Forecasters for Irregular Time Series

**链接**: https://arxiv.org/abs/2612.29573
**作者**: Chin-Chia Michael Yeh, Minghua Xu, Leo Arnal, Mukul Goyal, Jingze Sun, Yuhan Ellen Song 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models (TSFMs) offer strong zero-shot forecasting across domains. Their ability to transfer without task-specific training makes them attractive for sparse irregular forecasting, yet they are typically applied to regularly sampled sequences. Inspired by temporal point process modeling, we study an inference-time event-sequence interface that represents each observed event by its value and inter-event interval, enabling frozen TSFMs to produce next-event value and timing forecasts without regular-grid imputation. On 85 Time-IMM series from nine dataset families, the event-sequence interface achieves lower normalized value MAE and MSE than regular-grid interfaces for each of the five evaluated TSFMs; both errors are also lower in 8 of 9 dataset families. Both interfaces use the same frozen TSFM checkpoint and are evaluated on the same held-out examples, providing evidence that the input interface can be an important performance bottleneck for frozen TSFMs on irregu

---

### [149] PathDense: Dense Morphological Representation Learning for Histopathology Foundation Models

**链接**: https://arxiv.org/abs/2612.30310
**作者**: Yiyan Luo, Minxi Ouyang, Taojie Zhu, Jiawen Li, Weiming Chen, Tian Guan 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models have achieved strong trans ferability in computational pathology, especially for ROI and WSI-level semantic tasks. However, dense histopathol ogy tasks require more than global semantic abstraction: they depend on fine-grained morphological features that pre serve local structures, tissue boundaries, and spatial orga nization. We identify this mismatch as the dense morphol ogy gap, where strong global representations do not neces sarily lead to strong dense morphological transfer. To ad dress this problem, we propose PathDense, a dense-oriented pathology foundation encoder that strengthens fine-grained patch-level representation learning while maintaining global pathology semantics. PathDense uses patch-size-8 tokeniza tion, token-role specialization, and cross-patch-size distilla tion with patch-size-aware overlap-weighted alignment, a bal anced summary loss, and EMA-based spatial consistency. Across 18 histopathology segmentation datasets, PathDense improv

---

### [150] State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions

**链接**: https://arxiv.org/abs/2612.31051
**作者**: Arturo Fiorellini-Bernardis, Sebastien Boyer, Oliver Bent
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to. We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention (PRIMA-A), and a hybrid state-space/attention stack (PRIMA-H). Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall. At 8M the benchmarks barely separate the mixers. At 150M they separate, and PRIMA-H matches or outperforms models several times larger. On SKEMPI-R it re

---

### [151] PPG-Bench: A Unified Benchmark for PPG Foundation Models

**链接**: https://arxiv.org/abs/2610.13435
**作者**: Arvasu Kulkarni, Mahir Jain, Aditya Ray Mishra, Sandeep Singh, Siddharth Panwar
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [152] $\mu$Match: Foundation Models for Semi-supervised Learning and Domain Adaptation in EM

**链接**: https://arxiv.org/abs/2606.21605
**作者**: Marei Freitag, Olesia Korchevaia, Luca Freckmann, Anwai Archit, Constantin Pape
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [153] NuFormer 2.0: The next generation of finance foundation models

**链接**: https://arxiv.org/abs/2612.30145
**作者**: Aman Gupta, Shao Tang, Daniel Braithwaite, Abhishek Patnia, Taylor Foust, F\'abio Souza 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present NuFormer 2.0, a family of financial foundation models that learns from sequential user events to predict customers' future financial outcomes. A shared task-conditioned decoder supports 40 prediction targets across five categories (default, delinquency, spending, balances, and loss severity) for different products, populations, and prediction horizons. The largest configuration, NuFormer 2.1, reaches 2 billion parameters and a 32K-token context window, approximately 6x the parameter count and 16x the context length of our previously published NuFormer 1.0. We train NuFormer 2.0 using next-token prediction on financial histories and parallel token prediction for numerical outcomes. With 2.1, we scaled this training setup to an estimated 9 trillion token positions across pretraining and fine-tuning. Our new models combine Gated DeltaNet (GDN) linear attention with softmax attention. Compared with full-attention models, they train faster on long sequences and achieve better pre

---

### [154] SAREO-FM: Decoupled Semantic Supervision for SAR-EO Foundation Models

**链接**: https://arxiv.org/abs/2610.09317
**作者**: Jeonghyeok Do, Munchurl Kim
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [155] Privacy leakage or distribution shift? Post-hoc Privacy Auditing of foundation models

**链接**: https://arxiv.org/abs/2612.30256
**作者**: Qiaoyue Tang, Hadrien Lautraite, S\'ebastien Gambs, Mathias L\'ecuyer
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Membership inference attacks (MIA) provide theoretically grounded privacy auditing for machine learning models, but applying it post-hoc to foundation models (LLMs/VLMs) is challenging. Indeed, MIAs quantify leakage by distinguishing data used in training (members) from non-members from the same distribution. In practice, auditors have to collect non-members from different sources, resulting in a distribution shift that biases privacy leakage measurements. In this work, we extend recently proposed debiased post-hoc privacy auditing techniques to make them practical for LLMs. First, we reduce the distribution shift by rewriting non-members in the style of member data and filtering all data for greater empirical overlap. Second, we strengthen MIAs on LLMs by adding paraphrase-related features that compare model behaviour on suspected members with model behaviour on semantically similar paraphrases. A thorough experimental evaluation on text and vision-language MIAs under distribution shi

---

### [156] Orbital Chaos Maps as a Test of Transferability in Continuum-Dynamics Foundation Models

**链接**: https://arxiv.org/abs/2612.29861
**作者**: Di Wu and Nata\v{s}a Todorovi\'c and Aaron J. Rosengren
**来源**: cs.LG astro-ph.EP nlin.CD
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models trained on PDE-governed physical systems have shown promise in predicting the evolution of fluid, thermal, and elastic fields. We investigate whether their learned representations transfer to a structurally different problem: mapping orbital chaos in the Sun--Jupiter system. Using the MEGNO chaos indicator, we construct two-dimensional maps of orbital stability over semi-major axis and eccentricity in the Jovian co-orbital region and its surroundings. Although these maps resemble continuous physical fields, each grid point is generated by an independent orbital integration rather than through local spatial coupling. We use these maps to evaluate Walrus, a pretrained continuum-dynamics foundation model, across two modes of variation: changes in orbital phase (phase-offset) and increasing integration time (temporal). \textbf{Zero-shot prediction fails to recover the phase-dependent structure, while retaining substantial fidelity in the temporal evolution of the maps. Fr

---

### [157] Attribution-based diagnostics for single-cell foundation models

**链接**: https://arxiv.org/abs/2611.02335
**作者**: Farnoush Rezaei Jafari, Tristan Lazard, Kenza Bouzid, Shruthi Bannur, Jeremiah Wander, Ashley Mae Conard 等 (9 人)
**来源**: cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [158] Solving 3D Brain MRI Tasks Out of the Box with a Frozen Multimodal Language Model

**链接**: https://arxiv.org/abs/2612.30321
**作者**: Shuting Xu, Weidong Guo, Yangyang Li, Bingyan Li, Meng Wang, Lei Liu 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We show that a frozen generalist multimodal language model (e.g., GPT) can solve 3D brain MRI segmentation and classification out of the box, without task-specific training, labeled examples, or external medical predictors. Rather than predicting voxel maps or diagnoses directly from raw images, we give the model a 3D volume and a Python interpreter inside a simple offline sandbox, where it inspects 2D slices, writes and executes classical 3D image-processing code, and visually checks its outputs. In effect, it solves each scan by synthesizing a case-specific analysis program at test time. Across nine public brain MRI benchmarks, this zero-shot approach matches or outperforms four 3D MRI foundation models and supervised baselines on most tasks, and naturally adapts to an external postoperative glioma cohort lacking contrast-enhanced scans where fixed multi-sequence networks degrade. Analyzing the generated programs and errors reveals that fine-grained subregion classification can remai

---

### [159] The Principal-Agent Problem in Language Models: Small White-Box LMs Audit Black-Box LMs

**链接**: https://arxiv.org/abs/2612.30868
**作者**: Paul Youssef, Zhixue Zhao, J\"org Schl\"otterer, Christin Seifert
**来源**: cs.LG cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As agentic AI systems built on foundation models become widely adopted, the interests of their users and providers can diverge, giving rise to a principal-agent problem. For example, providers may benefit from outputs that are unnecessarily long or deceptive, while users want honest, and concise answers. Detecting such behavior is challenging when the user has only black-box access to the remote language model (LM). We propose an approach in which the user employs much smaller local LMs, with white-box access, as surrogates to audit the remote model's answers. We compute the loss of an unfinetuned local model on these answers under contrasting system prompts that simulate either provider-favoring or user-favoring behavior. The prompt yielding the lower loss usually matches the remote model's true behavior, but not consistently across datasets and local models. We therefore introduce a gradient-based criterion that selects a suitable model from a pool. Our criterion compares the gradien

---

### [160] From Passive Observation to Natural Conversation with a Multimodal fMRI Foundation Model

**链接**: https://arxiv.org/abs/2612.29697
**作者**: Ricardo Santana and Ekaterina Torubarova and Julia Udden and Andre Pereira
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In live conversation, people alternate between listening and speaking, and what they say influences what they hear next. Whole-brain fMRI foundation models, however, are pretrained and evaluated almost exclusively on passive perception. We test whether such a model transfers to live dialogue by adapting TRIBE v2 to a dataset of unscripted participant-confederate conversations, with separate audio streams for the two speakers. Given the same text, audio, and video features, the adapted model predicts held-out BOLD 17% better than a participant-specific ridge encoder (r=0.187 vs. 0.160), a gain that depends on both pretrained initialization and fine-tuning the shared trunk. The adapted model transfers zero-shot to an independent conversational corpus (r=0.100 vs. 0.018 for raw TRIBE v2) and is a better initialization for fine-tuning there, on measured and motion-denoised targets alike. To separate stimulus content from temporal turn structure, we compare against the same architecture giv

---

### [161] AnyVIA: A Universal Visible-Infrared Adapter for UAV Perception

**链接**: https://arxiv.org/abs/2612.29882
**作者**: He Yao, Yujie Lu, Yisong Liu, Lingzhu Deng, Shixi Yao, Junlong Cheng 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models (VFMs) provide transferable representations. However, aerial visible-infrared (VI) perception benefits from jointly modeling the complementary cues present in visible and infrared imagery. Most VFMs are pretrained primarily on RGB data and are not explicitly optimized for such cross-spectral modeling. Pretraining a dedicated aerial VI VFM is constrained by the cost of collecting large numbers of cross-spectrally registered image pairs, while existing VI adapters are typically tied to particular encoders and tasks. We introduce AnyVIA, a 299K-parameter encoder-agnostic adapter that transforms and spatially upsamples frozen VFM features for aerial VI perception. AnyVIA is pretrained once and then reused in frozen form across heterogeneous VFMs and downstream tasks. For each modality, a Raw Guidance Encoder (RGE) derives attention queries and keys solely from the input image, while host features enter only as values. This design decouples AnyVIA's learned weights 

---

### [162] Before the Target Is Made: Reducing Mask-Induced Target-Coordinate Mismatch in Time-Series Pretraining

**链接**: https://arxiv.org/abs/2612.30136
**作者**: Taihua Chen, Tailin Zhan, Wenhao Li, Yixin Zhang, Xuanbing Zhu, Xiang Ma
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Masked prediction provides scalable supervision for time-series foundation models by transforming observed sequences into reconstruction tasks. Yet in normalized masked pretraining, a mask changes more than what the model sees: it determines the visible-subset statistics that set the origin and scale of hidden-target coordinates, a phenomenon we call target-coordinate mismatch. Mean mismatch shifts target locations, whereas scale mismatch rescales the same raw residual and changes its effective training weight. These mask-dependent coordinate changes destabilize normalized supervision across pretraining instances and hinder optimization. We therefore introduce Mismatch-Guided Mask Sampling (MiMS). Before target construction, MiMS evaluates candidate masks against full-series statistics and softly reweights the underlying masking-protocol distribution toward candidates with smaller mean and scale mismatch. Afterward, the Calibrated Linear-Bulk Transform sets an unseen-length-adaptive th

---

### [163] Underwater Uncertainty: A Multi-Annotator Image Dataset for Benthic Habitat Classification

**链接**: https://arxiv.org/abs/2612.31022
**作者**: Galadrielle Humblot-Renaux, Anders Skaarup Johansen, Jonathan Eichild Schmidt, Amanda Frederikke Irlind, Niels Madsen, Thomas B. Moeslund 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Continuous inspection and mapping of the seabed allows for monitoring the impact of anthropogenic activities on benthic ecosystems. Compared to traditional manual assessment methods which are impractical at scale, computer vision holds great potential for widespread and long-term monitoring. We deploy an underwater remotely operated vehicle (ROV) in Jammer Bay, a heavily fished area in the Greater North Sea, and capture videos of the seabed for habitat classification. The collected JAMBO dataset is inherently ambiguous: water in the bay is typically turbid which degrades visibility and makes habitats more difficult to identify. To capture the uncertainties involved in manual visual inspection, we employ multiple annotators to classify the same set of images and analyze time spent per annotation, the extent to which annotators agree, and more. We then evaluate the potential of vision foundation models (DINO, OpenCLIP, BioCLIP) for automating image-based benthic habitat classification. W

---

### [164] Profile, Adapt, Lock: Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation

**链接**: https://arxiv.org/abs/2612.30389
**作者**: Choo Sin Wai, Dake Zhong, Jingye Zhang, Zirong Ding, Kangjie Chen, Dongbin Zhang 等 (9 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Continual fine-tuning of foundation models must preserve both newly learned tasks and pretrained capabilities. We introduce Profile, Adapt, Lock (PAL), an in-place fine-tuning method that requires neither replay nor changes to the inference graph. In one forward pass over U-PROBE, PAL profiles row activity in the upper gated feed-forward layers across ten text and multimodal capabilities. An $L_p$ envelope highlights rows that specialize in a single skill. PAL adapts rows that respond strongly to the new task and weakly to prior skills. Once a row is committed, PAL locks its weights and releases its optimizer state. The row remains active in the forward pass. On continual sequences spanning mathematics, logic puzzles and video reasoning, two-stage PAL beats all four supervised baselines in final average accuracy on three of four checkpoints, including both vision-language models, and yields the least off-domain forgetting after logic training alone. On these three models, only PAL exce

---

### [165] One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates

**链接**: https://arxiv.org/abs/2612.30987
**作者**: Mengqi He, Xin Shen, Xinyu Tian, Shu Zou, Jinhong Ni, Linwei Zhang 等 (9 人)
**来源**: cs.CV cs.CR cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests. We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under leave-one-model-out registration. A coordinate-conditioned generator then maps a fixed benign seed and a low-dimensional coordinate to a request-independent image and text carrier. For a new target, the pretrained generator is frozen and only a spar

---

### [166] TTT-360: Geometry-Guided Test-Time Training for Zero-Shot Panoramic Depth Estimation

**链接**: https://arxiv.org/abs/2612.30232
**作者**: Jiayi Yuan, De Wen Soh, Na Zhao
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Panoramic depth estimation is essential for 360{\deg} spatial perception, but its progress is constrained by the scarcity of large-scale panoramic depth annotations. A promising alternative is to exploit the strong geometric priors of perspective depth foundation models by projecting a panorama into perspective views, estimating their depths, and fusing them back into the panoramic domain. However, panorama-derived views deviate from the perspective training distribution in field of view, camera configuration, and spherical sampling, often causing cross-view misalignment after fusion. In this work, we revisit divide-then-fuse panoramic depth estimation through the lens of test-time training and propose TTT-360, a zero-shot framework that adapts pretrained depth models to each test panorama. Our key insight is that overlapping regions between perspective views are more than fusion boundaries; they expose cross-view discrepancies that can be transformed into self-supervised test-time geo

---

### [167] ODADi: Online Detection and Attribution of Forest Disturbances

**链接**: https://arxiv.org/abs/2612.29827
**作者**: Yohann Perron, Damien Robert, Jonas Viehweger, Manuela Hirschmugl, Loic Landrieu, Jan Dirk Wegner
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rapidly detecting forest disturbances and identifying their causes is essential for timely and appropriate intervention. However, the scarcity of expert annotations limits the development and evaluation of models capable of performing both tasks. We introduce ODADi, the first open benchmark for joint online detection and attribution of forest disturbances, assembling 5.0M Sentinel-1 and 1.5M Sentinel-2 images into expert-annotated, multi-year time series monitoring 3777 sites across Europe for six disturbance classes. This spatio-temporal task also provides a challenging and practical testbed for geospatial foundation models (GFMs), allowing us to assess their pretrained representations through both learned and nonparametric probes. We further propose a simple recurrent monitoring pipeline that processes satellite images as they arrive and issues attributed disturbance alerts. Our best models outperform all tested baselines, detecting disturbances earlier and more accurately than near 

---

### [168] Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement

**链接**: https://arxiv.org/abs/2612.29692
**作者**: Jingzi Guo, Ge Jin, Siyang Shao, Yiren Wang, Kefei Yan, Frank F. Yang 等 (7 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Claims about generalisation rest on splitting a benchmark into familiar and novel items, and foundation models increasingly write such splits. A model-written split is itself evaluation data: it can be audited, and conclusions may depend on it. We study one case on ARC-AGI-3, a benchmark of simulated grid games without novelty annotations. A vision-language model (VLM) labels each level as familiar (S), reconfigured (V), or new (N) from rendered first frames and auxiliary game information. We freeze the labels for a pre-registered test of whether a multimodal agent reuses its self-written tools more on familiar levels, and audit them with five human annotators who had not seen the labels, a second VLM, and fixed-prompt reruns. The agent reuses about a quarter of its tools, but whether it prefers familiar levels remains inconclusive under every model label set (77% vs. 78% with the original labels). The audit shows that the comparison depends on the labeller: Cohen's $\kappa$ is 0.27 to

---

### [169] Off-the-Shelf CLIP and DINOv2 Embeddings for Ocular Age and Gender Estimation

**链接**: https://arxiv.org/abs/2612.30668
**作者**: Mahmoud Alibrahim, Kevin Hernandez-Diaz, Fernando Alonso-Fernandez
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Estimating age and gender from the ocular region is challenging due to the limited facial information available. This paper investigates the use of general-purpose foundation models for ocular soft-biometric estimation without task-specific adaptation of the feature extractors. We evaluate frozen visual embeddings from CLIP and DINOv2 using four downstream classification methods: LinearSVC, five-shot SVM, five-shot cosine similarity, and cosine similarity to class-mean embeddings computed from the full training set. Experiments are conducted on 22,598 ocular images extracted from 11,299 face images of the Adience database, following its predefined five-fold protocol. LinearSVC achieves the highest accuracies, reaching 75.21% for gender and 43.04% for age-group classification with DINOv2. Mean-vector cosine similarity performs relatively close to LinearSVC for gender without requiring classifier training, whereas age estimation is considerably more challenging. Although CLIP and DINOv2 

---
