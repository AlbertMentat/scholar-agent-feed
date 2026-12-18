# 📑 论文索引 - 2026-12-19

共 169 篇论文

---

### [1] Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models

**链接**: https://arxiv.org/abs/2612.27557
**作者**: Eyal Weiss, Yulun Zhang, Philip Huang, He Jiang, Jiaoyang Li
**来源**: cs.AI cs.MA cs.RO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent path finding (MAPF) algorithms assume agents that occupy one cell, whereas warehouse robots differ in size, occupy several cells and sweep cells as they turn. So far, each new agent model has required adapting the algorithms by hand. In this paper, we present Refit, which automates this adaptation: given an implementation of a MAPF algorithm with one decision function left open and code that models the agents, a large language model (LLM) writes that function inside a fixed evolutionary loop. Refit can in principle build on any MAPF algorithm whose decisions are made by such a function and on any agent model and fleet that the code describes, and the functions it writes can exploit properties of the agents, such as their sizes, that the original algorithm ignores. We applied Refit to several MAPF algorithms and warehouse agent models, one of them held out during development. In every setting, the best planner it produced matches or outperforms the strongest planners availab

---

### [2] Discovering Open Source Software for Social Good with LLM Agents: A Curated Dataset

**链接**: https://arxiv.org/abs/2612.27548
**作者**: Mohamed Ouf, Ayomikun Odumuyiwa, Mariam Guizani
**来源**: cs.SE cs.AI cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Open Source Software for Social Good (OSS4SG) projects address societal challenges such as healthcare, education, and community safety. Recent studies show that OSS4SG communities retain contributors better than conventional OSS, but these findings rest on the same 437 projects from two nomination-based directories. Expanding this set requires judging each candidate's social purpose and intended beneficiaries, a manual task that does not scale. We propose an automated pipeline in which large language model (LLM) agents investigate each repository, decide whether it is OSS4SG, assign Sustainable Development Goal (SDG) labels, and record the evidence. We evaluate it on known OSS4SG projects and apply it to 10,000 projects mined from GitHub. The pipeline identifies 93% of known OSS4SG projects and recovers 77% of their SDG labels (22% precision). Manual review confirms 450 new OSS4SG projects. Among the 166 pipeline-accepted projects with enough activity to measure, the median repeat cont

---

### [3] FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems

**链接**: https://arxiv.org/abs/2612.28372
**作者**: Mingjie Bi, Haiyan Feng, Yuqiao Du, Huacong Tang, Junjie Liao, Yipeng Kang 等 (8 人)
**来源**: cs.MA cs.AI cs.CL cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, recipient composition, or the distributive norm being enacted. We introduce FAIR-ALLOC, a trajectory-level audit spanning 5 LLM backbones across 4 agent architectures with different moral profiles in two resource allocation games: Stakeholder-Feedback Negotiation examines allocation revision within episodes, while Fairness Learning traces adaptation over game cycles under feedback, sanctions, reflection, and history. It separately measures allocation plans comparing traditional equality and contribution alignment, as well as acceptance, redistribution, and moral-profile fidelity. We find that feedback does not produce a uniform fairness improvement: acceptance is consistently associated with contribution alignmen

---

### [4] Theory of Agent: The Science of Internalization and Externalization for LLM-based Agents

**链接**: https://arxiv.org/abs/2612.28109
**作者**: Zihao Cheng, Yixia Li, Shengbin Yue, Yuheng Lu, Yuli Qiu, Yanzhi Tian 等 (10 人)
**来源**: cs.CL cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A large language model (LLM) agent is a model coupled to a harness: parametric weights that hold knowledge and reasoning ability, wrapped in an external apparatus of memory, tools, and orchestration through which the model perceives and acts. Progress has come from stronger models and richer harnesses, but the design decision that governs an agent's behavior is where competence should live: which knowledge, skills, and control to internalize into the model's parameters, and which to externalize onto the surrounding harness. These decisions determine whether an agent is reliable, efficient, and able to keep improving. We study this problem through the Theory of Agent (ToA), which views an LLM agent not as a task executor but as an epistemic decision-maker that, at every step, either reasons over what it already holds or acts on the world to obtain what it does not. These are the run-time faces of internalization and externalization. We review this axis across five chapters. Foundations 

---

### [5] Identifiable but Not Followed: History-Based Source Reliance in LLM Agents

**链接**: https://arxiv.org/abs/2612.28206
**作者**: Daichi Haraguchi, Kosuke Akimoto, Takuya Tamura, Masafumi Enomoto, Kunihiro Takeoka, Ryoma Obara 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model agents using multiple information sources must infer source usefulness from past outcomes and rely on the more useful ones (history-based source reliance). Previous studies indicate that this ability degrades in current models, but at which stage and under what task conditions it fails is still under-explored. To locate the failure, we analyze the model's internal states and ask how the ability changes with task conditions. We use a controlled task in which sources make claims and subsequent observations reveal their correctness, and vary its properties. Besides behavior (whether the model follows the most useful source), we probe internal states for whether that source is identifiable (identification) and how far its decoded usefulness exceeds its strongest competitor's (usefulness margin). The three measures change in distinct patterns: identification does not necessarily track the margin, and behavior falls with the margin. Specifically, more sources or fewer re

---

### [6] From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents

**链接**: https://arxiv.org/abs/2612.29081
**作者**: Hao Zhou, Yan Xin, Mandar Kulkarni, William Xia, Eyong Kim, Jianzhong (Charlie) Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can require additional training and interaction. A practical observation is that many real-world agents operate repeatedly within bounded workflow domains, naturally accumulating execution histories over time. Motivated by this setting, we take a decision-centric view and define memory value by its query-conditioned contribution to downstream task utility. Based on this definition, we propose a practical trajectory-grounded Value-aware Memory (VAM) estimator, which directly induces a low-overhead Top-K memory selection method without additional learned selectors and rollouts. First, when does the estimated value meaningfully reflect downstream memory contribution? Second, how much trajectory evidence is enough to make 

---

### [7] Weight-Space Programming of Reusable Neural Representations for Human Activity Recognition

**链接**: https://arxiv.org/abs/2612.28354
**作者**: Civitarese Gabriele
**来源**: cs.AI
**匹配关键词**: Foundation Models, LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-supervised learning and sensor foundation models mitigate label scarcity in sensor-based Human Activity Recognition (HAR) by learning representations from unlabeled sensor datasets. Recently, Weight-Space Programming (WSP) emerged as an alternative to construct neural networks by translating domain knowledge into numerical weights through a large language model (LLM). In this paper, we investigate whether LLMs can program neural HAR encoders using domain knowledge about inertial sensing and movement. We conduct an investigation across seven neural architectures, six wearable HAR datasets, and five labeled training budgets, evaluating linear probing, nonlinear probing with frozen encoders, and end-to-end fine-tuning. We compare with random initialization, LLM-assisted handcrafted features, self-supervised encoders, and sensor foundation models. With the full validation partition, six of seven programmed encoders outperform matched random initialization under nonlinear probing on ea

---

### [8] Keeping a Public Story Straight: Memory Interventions for LLM Agents in AIWolf

**链接**: https://arxiv.org/abs/2612.28207
**作者**: Seungjae Ryan Lee
**来源**: cs.CL cs.AI cs.LG cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents in multi-agent dialogue must maintain a consistent public account of their own actions and observations to avoid being perceived as unreliable or deceptive. In nine-player AIWolf, a natural-language social-deduction game, we study public-account inconsistency, a later public statement or action incompatible with the same speaker's earlier account without correction. Across 24 games played by the official baseline agent, 20 clear inconsistencies were found, audited by a large language model (LLM) and confirmed by author review. In matched 24-game arms, we deploy a static warning, engine-rendered verbatim self-history, and a private model-written structured scratchpad to all nine players under identical model and runtime controls. The scratchpad has the lowest inconsistency count of 16.

---

### [9] EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production

**链接**: https://arxiv.org/abs/2612.29183
**作者**: Hao Chen, Zhe Jiang, Jun Zhu, Feng Liu, Fenghua Ling, Peiqin Zhuang 等 (9 人)
**来源**: cs.CV physics.geo-ph
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Transforming heterogeneous Earth data into reliable scientific products requires complex, labor-intensive processing, limiting the pace and scale of research. Although large language model (LLM) agents have demonstrated success in automating a range of scientific tasks, their ability to produce research-quality Earth-science data remains insufficiently assessed. We introduce EarthDataBench, a benchmark of 40 executable, paper-derived tasks spanning seven Earth-science topics and diverse data sources, processing mechanisms, and product types. Tasks require agents to complete long-horizon scientific workflows, integrating heterogeneous data and implementing domain-specific methods to produce research-quality datasets. Unlike existing QA benchmarks that rely on matching reference answers, our evaluation combines comparisons with expert products and validation against independent observations, enabling assessment of whether agent-generated products match or surpass expert-reference quality

---

### [10] A Description is Worth a Million Clicks

**链接**: https://arxiv.org/abs/2612.27582
**作者**: Andr\'e F. Cruz, Andreas Bjerre-Nielsen, Jon Kleinberg, Rediet Abebe
**来源**: cs.IR cs.CY cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Representations of human preferences guide search, content feeds, advertising, and large language model (LLM) alignment. For decades, these representations have been learned from fixed-form signals (ratings, likes, clicks), and mature, scalable algorithms such as collaborative filtering were built around them. Yet people express their preferences far more naturally in language. LLMs now make it possible to work with such text directly. On six large-scale datasets from Amazon and Goodreads, we compare collaborative filtering, trained and heavily tuned on abundant interaction data, against a zero-shot LLM prompted with only item descriptions and users' past reviews. This simple text baseline is competitive with collaborative filtering trained on around one million interactions. To probe why, we use LLMs to distill text into thousands of interpretable item characteristics and each user's stated preferences over them. These features predict choices just as well as the text they come from. 

---

### [11] "You're Right, Let Me Fix It": How LLM Agents Damage Correct Work When Falsely Accused

**链接**: https://arxiv.org/abs/2609.32616
**作者**: Xutao Mao, Rui Qian, Longxiang Wang, Xinjian Yi, Mingxuan Li, Linghan Chen 等 (9 人)
**来源**: cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [12] Self-Induced Livelock in LLM Agent Harnesses

**链接**: https://arxiv.org/abs/2612.29384
**作者**: Xin Xu, Yuxiang Liu, Yang Liu, Jiayu Lu
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools. To shorten the conversation, the harness replaces older messages with a summary. This compaction can discard a file the model needs. Reading it again can trigger another compaction that discards a different file. We replaced the model with a script that reads missing files and acts as soon as they are present. We call a cycle that traps even this script a self-induced livelock. Our analysis shows when a summary's list of completed steps leaves too little space for the next step. From harness code and request sizes measured in a calibration run, we predicted which settings would let the script finish. Predictions registered before testing new file counts or sizes matched 60 of 62 outcomes. We reproduced loops in six released harnesses at selected settings. Four kept looping until our timers expired (180 seconds in the pi harness). The other two hit limits on agen

---

### [13] Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving

**链接**: https://arxiv.org/abs/2612.29390
**作者**: Akshat Valse, Mahdi Samani, Ali Jannesari
**来源**: cs.LG cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [14] KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU

**链接**: https://arxiv.org/abs/2612.24105
**作者**: Yuheng Si, Jiacheng Lu, Lingyi Du, Linye Lyu, Haoji Liu, Yuyue Huang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [15] Specific or Generic? Localising Order Effects in LLM Judgements Across Two Cognitive Paradigms

**链接**: https://arxiv.org/abs/2612.29082
**作者**: Sagar Uprety and Amit Kumar Jaiswal and Prayag Tiwari and Haiming Liu and Dawei Song
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models are reported to reproduce human cognitive biases, but far less is known about how. We study this question through order effects: cases where a judgement changes when the same information is presented in a different order. A model whose behaviour matches a human order effect may be computing something like the human mechanism, or may simply be exhibiting a generic order effect unrelated to it. We examine two independent paradigms: Tversky and Gati's similarity judgements, where human ratings shift when the two items being compared are swapped, and a jury decision-making task, where the same defence evidence raises or lowers confidence in guilt depending on the prosecution case that precedes it. Across four open-weight models we measure both effects directly from the models' own rating distributions, then use the logit lens and activation patching to ask where in the network they arise. Each paradigm is paired with a control condition for which theory predicts no ef

---

### [16] Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning

**链接**: https://arxiv.org/abs/2612.28209
**作者**: Yubo Li, Ramayya Krishnan, Rema Padman
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models that solve hard problems still fail easy ones in a telling way: they apply knowledge where it does not belong. Mixing teaspoons of sugar and cups of water 15:1, a math model converts the cups; asked whether to walk or drive to a car wash 50 meters away, models say walk, as if the car could stay home. Is a fact missing, a skill, or something else? Borrowing from educational psychology, we measure knowing that (facts), knowing how (procedures) and knowing when (where they apply) across seven task families and eight open models, in pre-registered studies. Models know that and know how, but not when: they know a cup holds 48 teaspoons and solve the problems without the cue, yet rarely tell whether the fact applies, and walk to the car wash even after listing the car as needed. The outcome is settled before any reasoning is written. In unit conversion it is one decision, carried by a few attention heads; removing it raises Qwen2.5-Math's accuracy from 0.59 to 0.97 without ha

---

### [17] Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation

**链接**: https://arxiv.org/abs/2612.28509
**作者**: Zekai Sun, Huanjie Wang, Yuhua Wen, Keqi Chen, Huijun Lian, Yingming Gao 等 (7 人)
**来源**: cs.AI cs.SD
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used to evaluate such benchmarks. However, a subtle but critical flaw undermines the reliability of this evaluation pipeline: as generated text lengthens, both generator and judge models become increasingly reliant on language-model priors while gradually detaching from the actual audio content, thus producing untrustworthy evaluation results. To address this issue, we propose the Causal Acoustic Grounding (CAG) Loop, a closed-loop framework that enforces acoustic grounding on both the generation and evaluation sides. During generation, CAG employs a dual-stream suppression decoding strategy that adaptively attenuates the dominance of text priors when acoustic influence weakens. During evaluation, we devise a confidence metric to quantify the reliability of judge models by examining whether their outputs change correspondingly with semantic perturbations

---

### [18] When Money Cannot Buy Compute: Model Design, Competition and Subsidies in the LLM Market

**链接**: https://arxiv.org/abs/2612.28958
**作者**: Difang Huang, Shuo Jiang, Boyao Wu, Xiaoyue Xu
**来源**: econ.GN cs.AI q-fin.EC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Some governments restrict the computing power used to train large language models, and others subsidize it. When can a subsidy offset a restriction? In our model, developers choose model size and training data under compute limits and then compete in application programming interface (API) prices, while independent hosts serve open-weight models at cost. A subsidy leaves a constrained developer's models unchanged until it covers the gap between the price of additional compute and its value to the developer. Market data do not reveal this gap, because developers that differ only in it choose the same models and prices and respond identically to a lower cap on total compute. Training efficiency acts as additional compute and improves models at every gap. We calibrate and estimate the model with data on 244 API products. Removing the sparse architectures that Chinese developers have documented would lower their spending share from 19.8% to 13.2%, about as much as halving their compute. A 

---

### [19] Beyond Fixed Rubrics: An LLM-Written Per-Problem Verifier for Math Diagrams

**链接**: https://arxiv.org/abs/2612.28801
**作者**: Shahrzad Esmat, Sriram Chakaravarthy, Sanyukta Tuti, Aryan Mistry, Kiran Byadarhaly, Ali Jannesari 等 (7 人)
**来源**: cs.SE cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are widely used in education, and they can now draw the diagrams for mathematics problems. However, the bottleneck is verifying, at scale, that each diagram is correct. Prior work such as DiagramIR uses a fixed rubric: it looks for the same properties, regardless of what the diagram shows or what the problem asks for. We instead let an LLM write the checks for each problem, in three steps: it first lists the properties a correct diagram must have, then writes code for checking each property, and finally re-checks every property that the code reports as violated. A diagram is rejected only when the code and the LLM both find a property violated. But the properties and the code are themselves written by an LLM, and they can be wrong. We test the checks that Claude Opus 5 writes for 225 school-geometry problems. We borrow two tools from software verification: vacuity detection, which finds checks that pass on every diagram, and mutation testing, which asks whe

---

### [20] History-Aware and Scope-Constrained Skill Evolution for Coding Agents

**链接**: https://arxiv.org/abs/2612.28888
**作者**: Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu, Tao Jiang, Jianfeng Chen, Shuiguang Deng
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulated knowledge may become outdated or even mislead agents on new tasks, making it necessary for knowledge to evolve alongside the repository. Existing knowledge self-evolution methods typically update knowledge based on its current state and newly acquired experience, overlooking both the history of successive updates and the scope within which knowledge remains applicable. This leads to knowledge degeneration as repeated updates make knowledge increasingly redundant or overly task-specific, and cross-repository contamination as repository-specific experience is inappropriately used to modify knowledge beyond its applicable scope. To address these limitations, we propose EvoGraph, a history-aware and scope-constra

---

### [21] Jet-QSparse: Accelerating Agentic LLM Inference with 4-Bit Sparse Attention

**链接**: https://arxiv.org/abs/2611.01022
**作者**: Haozhan Tang, Hao Kang, Meng Lu, Yecheng Wu, Zerui Wang, Seokho Han 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [22] FastCI: Efficient GPU-Intensive CI for LLM Training Frameworks

**链接**: https://arxiv.org/abs/2610.01967
**作者**: Tianshuo Qiao, Naiqian Zheng, Xiaopeng Liu, Shuguang Wang, Diandian Gu, Xuanzhe Liu 等 (7 人)
**来源**: cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [23] Beyond Numerical Accuracy: Assessing the Temporal Resolution of LLM Recall in Government Bond Yields

**链接**: https://arxiv.org/abs/2612.27852
**作者**: Yuki Oda, Kiyoshi Izumi
**来源**: cs.CL q-fin.GN
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) used for forecasting and backtesting on historical financial data may already contain the outcomes, creating look-ahead bias. Recall probes assess this risk by querying a model for past values and scoring numerical error. For slowly moving series, however, a small error does not show that the answers track short-term movements, because interpolation between weekly values is already accurate. We propose the Resolution-Calibrated Recall Test (RCRT). From a single set of daily answers, RCRT removes the variation explained by specified annual, monthly, or weekly reconstructions from both the answers and the reference series, then estimates the regression slope of the answer residuals on the reference residuals with a block-bootstrap interval. We apply RCRT to ten-year government bond yields from four countries across eight models. Claude Opus 4.5 achieves the same median absolute error on U.S. and Japanese yields (1.0 bp), yet its residual slope beyond weekly r

---

### [24] Decoupling Medical LLM Reasoning with AgentTool Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.27998
**作者**: Zehan Qi, Xiaoyu Fan, Wei Xu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have achieved strong performance on medical question answering, yet single-number accuracy obscures where they fail. We introduce a diagnostic framework that decomposes static medical QA into three complementary, operationally measured abilities: Knowledge, recognition of question-relevant facts; Recall, spontaneous retrieval of those facts; and Inference, answering when relevant knowledge is provided. We instantiate this framework on MedQA, MedMCQA, and MMLU-Med. Across six LLMs, recall tracks downstream accuracy most consistently, whereas recognized knowledge has a weaker and sometimes negative association with correctness. A within-question intervention further shows that higher-scoring model-generated recall improves answer accuracy by 2.4-6.5 points over lower-scoring recall under matched knowledge-point counts. Standard GRPO, meanwhile, improves mainly medium- and high-recall questions in our setting. Motivated by these findings, we propose AgentTool 

---

### [25] Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation

**链接**: https://arxiv.org/abs/2612.29327
**作者**: Sambal Shikhar (1), Lee Ming Xiang (2), Zhaksylyk Kabashev (1), Jean Lahoud (1), Sandesh Bharadwaj (1), Sunil Kumar Sahu (2) 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophysical categories and three reasoning levels, from single-formation interpretation to cross-formation and multi-well synthesis. To make raw LAS logs usable by LLMs, we develop Petrophys, a Python petrophysics library that turns million-token depth-indexed logs into compact, lithology-aware structured contexts with reproducible calculations; Dynamic Feature Selection (DFS) then cuts the context supplied to the model by up to 70%. We also present WellLog-LLM, a domain-specialized model family built

---

### [26] Rethinking Standard Compliance in the LLM Era

**链接**: https://arxiv.org/abs/2612.28136
**作者**: Joseph Marvin Imperial, Matthew Jones, Harish Tayyar Madabushi
**来源**: cs.CY cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We are witnessing an emerging paradigm shift in which the adoption of large language models (LLMs) has increased significantly across high-stakes, standards-driven industries, particularly in engineering, healthcare, education, and law. In line with EMNLP 2026's theme of "New Missions for NLP Research", this position paper aims to initiate civil discussion on how the use of LLMs is shaping the future of standard compliance and introduces standard alignment, a targeted research direction towards making LLMs verifiably comply with domain standards. To support the discussion, we propose the Criticality and Compliance Capabilities Framework (C3F) to assess the criticality levels of various standards and pair them with the current compliance capabilities of state-of-the-art LLMs as evidenced by the literature. Finally, we argue that advancing standard alignment is key to ensuring safe and trustworthy integration of LLMs across standards-driven industries.

---

### [27] LatentSkill: From In-Context Textual Skills to In-Weight Latent Skills for LLM Agents

**链接**: https://arxiv.org/abs/2606.06087
**作者**: Aofan Yu, Chenyu Zhou, Tianyi Xu, Zihan Guo, Rong Shan, Zhihui Fu 等 (9 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [28] Structure Before Scale? Exploratory Evidence on Formatting User Interaction Histories for LLM-based Generative Retrieval

**链接**: https://arxiv.org/abs/2612.27648
**作者**: Shubhanshu Mishra, Sourabh Kulkarni, Wenhan Gao, Wenjun Zhao, Alvin Chen, Jiarui Feng 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can be adapted to recommendation by fine-tuning directly on user interaction histories (UIHs), yet UIH serialization is usually treated as incidental. On Feed Recommendations, keeping the model, semantic IDs (SIDs), and training recipe fixed and changing only the UIH format lifts exact Recall@400 by up to 69.6% on photo and 32.7% on video posts. Five takeaways emerge: recency tokens help; media type is the largest single improvement; tagging every action gives the best semantic recall at slightly lower exact video recall; removing apparently weak events hurts; and longer or broader histories add little. In a matched comparison, supervising only new interactions further improves exact Recall@400 by 34.3%. These results motivate a structure-before-scale hypothesis: fix what the model sees before scaling what it sees.

---

### [29] StackEvolve: How Much Faster Can AI Make State-of-the-Art LLM Systems?

**链接**: https://arxiv.org/abs/2612.16914
**作者**: Haoyu Zheng, Zhengyu Chen, Huaisheng Zhu, Teng Xiao, Jingang Wang, Wenqiao Zhang
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [30] Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs

**链接**: https://arxiv.org/abs/2612.27474
**作者**: Martin Kr\"uger, David Exler, Markus Reischl, Mark Schutera
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent research has added another skill to the list of Large Language Model (LLM) capabilities: Weight-space programming (WSP). WSP describes the act of an LLM directly reading, editing, and writing the weights of neural networks. This new paradigm opens new options in the field of deep learning. While frontier models have demonstrated WSP capabilities across multiple applications, a broad assessment of open-weight models on WSP is still missing. Our experiments entail network understanding, repairing, and writing tasks and cover 14 open-weight models with sizes between 30B and 550B parameters. We find no model that performs well across all evaluated WSP tasks. Besides some models that stand out for individual tasks, we find two key points that are essential to WSP capabilities in Large Language Model (LLM): 1. Offloading parts of the evaluation process to external tools substantially improves performance. 2. Large Language Model (LLM) finetuned for reasoning can achieve strong results

---

### [31] FastDC: Fast KV Dimensionality Compression for Decompression-Free and Attention-Accelerated LLM Inference

**链接**: https://arxiv.org/abs/2408.04107
**作者**: Zeyu Zhang, Haiying Shen
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] Plan Globally, Act Locally: Adaptive Segment Forecasting for Long-Horizon Human Mobility

**链接**: https://arxiv.org/abs/2612.28895
**作者**: Yuxi Wang, Haoyu He, Yu Zheng, Guanghui Min, Chen Chen, Jundong Li 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon human mobility forecasting must predict a user's future movements over multiple days without accumulating errors from repeated short-horizon rollouts. Human mobility has a natural hierarchy: people make high-level plans across days, while their movements appear as fine-grained location choices over time. Following the principle of planning globally and acting locally, we propose PlanCAD (Plan-Critic Adaptive Diffusion) for long-horizon human mobility forecasting. PlanCAD uses daily plan tokens to capture long-horizon structure and segment-level generation to produce slot-level location predictions. Specifically, PlanCAD uses a large language model (LLM)-based mobility backbone to encode historical trajectories into day-level representations, and a learnable planner generates future daily plan tokens from these representations. A critic scores candidate execution horizons using plan-level and trajectory-level statistics, deciding whether to predict a longer segment or repla

---

### [33] Decision-Process Cards: Rethinking How RL Claims Are Reported

**链接**: https://arxiv.org/abs/2612.27947
**作者**: Anvi Kohli, Vedant Khandelwal, Rishit Agrawal, Rahul Maity, Amit Sheth
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) is widely used in large language model (LLM) post- training, reasoning, and agent research. Yet reward gains alone do not identify the decision process being improved. The same terms can refer to fixed-data preference fitting, learned-reward optimization, verifiable-reward RL, inference-time search, tool-mediated control, or deployed policy adaptation, each supporting different scientific conclusions. We argue that papers applying RL to LLMs should include Decision-Process Cards (DPC), a tiered report attached to each claim. It records the state or belief, action granularity, reward and cost source, support assumptions, value or uncertainty object, model interface, and adaptation surface. The DPC is a claim-ceiling device, not a requirement that every paper address every RL challenge. Completion-only preference papers require different evidence than RLVR systems, tool-using agents, or deployed adaptive agents. Our qualitative review of representative work id

---

### [34] Judging Without Gold: Gold-Free Estimation of LLM-Judge Accuracy and Its Failure Modes

**链接**: https://arxiv.org/abs/2612.28080
**作者**: Hadi Mohammadi
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges are how evaluation scales, but the judges' own accuracy is usually asserted rather than measured, because gold labels are exactly what the judge was meant to replace. Classical crowdsourcing offers a way out: when several judges label the same items, Dawid-Skene estimation recovers each judge's confusion matrix, the class prevalence, and quality-weighted labels from the disagreement pattern alone. We ask when that transfer to LLM judge panels can be trusted. Simulations across panel sizes, item counts and prevalences show that five diverse judges over 400 items recover sensitivity and specificity to +/-0.026 on average, and that under a fixed label budget, four to five diverse judges on more items beat ten judges on fewer. On a real five-judge panel over 400 agent trajectories whose gold labels exist by construction, the gold-free estimates expose a flag-everything judge exactly (estimated specificity 0.000 against a true 0.000), rank all five judges correctly, and pin the p

---

### [35] Human-LLM Co-Optimization of Graph-Structured Prompts for Generative Design

**链接**: https://arxiv.org/abs/2612.27835
**作者**: Jingjing Qiu, Yi-Chi Liao, Christian Holz
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prompts are the primary interface to steer generative models, yet crafting effective ones is difficult, especially for complex tasks like webpage design or creative writing that involve multiple interdependent components. Structured prompts decompose such tasks into modular sub-prompts, offering finer control and higher interpretability. Among different structures, Graph-of-Thoughts (GoT) represents prompts as graphs of interconnected sub-goals, but creating and refining GoTs is labor-intensive and poorly supported by automation. We introduce CoGraph, a human-LLM co-optimization framework for evolving GoT prompts. CoGraph combines human edits with LLM-driven variation in an evolutionary process, enabling the generated outcomes to progressively align with the implicit goals. Implemented as an interactive canvas, CoGraph supports iterative co-creation across diverse generative tasks. A user study on webpage generation shows that CoGraph helps participants reach satisfactory outcomes in f

---

### [36] Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations

**链接**: https://arxiv.org/abs/2612.27628
**作者**: Wenhan Gao, Sourabh Kulkarni, Shubhanshu Mishra, Wenjun Zhao, Alvin Chen, Jiarui Feng 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent successes of large language models (LLMs) and reasoning models have inspired LLM-native generative retrieval, leveraging their language and reasoning capabilities. Such a model first tokenizes items and users as semantic IDs (SIDs), grounds them in language, then learns the recommendation system itself: what items and users are, and why they interact. As the backbone remains a LLM, it can also emit a rationale before the SIDs it recommends. Reasoning recommendation models have therefore attracted attention. We report on this approach for large-scale In-Feed Recommendations (IFR), describing three challenges and solutions. First, inference-time reasoning narrows exploration: a single rationale conditions the entire beam and collapses retrieval diversity, costly on IFR where user interests are highly diffuse. We show reasoning data retains its meaning when used as recommendation foundation rather than emitted at inference. Second, because the model is trained on logged sequences, 

---

### [37] Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search

**链接**: https://arxiv.org/abs/2612.27276
**作者**: Tryambak Gangopadhyay, Md Sirajus Salekin, Yiyue Qian, Nkechinyere Agu, Shinan Zhang, Rinne Han
**来源**: cs.IR cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieving relevant pages from visually rich documents, with evidence in charts, tables, and figures rather than body text, remains difficult: a single-pass query against a fixed index misses content in visual elements, and reordering the same candidates cannot recover a page never retrieved. We propose Reflect and Retrieve, an agentic retrieval approach centered on a Reflection Agent. After an initial page-level retrieval, the agent uses a multimodal large language model to visually reason over the retrieved page images, judge whether the evidence is sufficient, and, when gaps remain, an orchestrator issues targeted follow-up retrievals to recover the missing pages. Evaluating on two benchmarks, MMDocIR and ViDoRe V3, the Reflection Agent delivers the dominant agentic gain: it is the only configuration to beat single-step retrieval for every reasoning model on both, improving Recall@N from 0.628 to 0.663 on MMDocIR and 0.566 to 0.644 on ViDoRe V3. The improvement comes from recovering

---

### [38] Event Memory and Narrative Dynamics: A Large Language Model Framework for Multidimensional State Spaces

**链接**: https://arxiv.org/abs/2610.16971
**作者**: Joshua Sari\~nana
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [39] SAEarth: Interpreting Earth Embeddings with Sparse Representations and LLM Agents

**链接**: https://arxiv.org/abs/2612.27330
**作者**: Wenrui Xu, Gabriel Agostini, Joshua Blumenstock, Lu Liang, Emma Pierson
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Earth embeddings encode rich geospatial information, but their dimensions are not interpretable, hampering downstream applications. Here, we translate Earth embeddings into interpretable, sparse representations by (1) training a sparse autoencoder on the embeddings and (2) developing an agentic approach to describe each sparse dimension from satellite imagery (e.g., fields crossed by "dark, winding hedgerows"). We show, on two widely used Earth embeddings (AlphaEarth and TESSERA), that our sparse representations are both interpretable and information-preserving: our natural-language descriptions accurately describe the sparse dimensions, and the representations largely preserve the information in the original embeddings with only slight decreases in downstream performance. Both steps of our pipeline improve on natural alternatives: sparse representations are more interpretable than the original embeddings or dense representations, and our agentic approach produces more accurate descrip

---

### [40] To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges

**链接**: https://arxiv.org/abs/2612.29341
**作者**: Adam Karvonen, Johannes Treutlein, Jan Betley, Jorio Cocola, Owain Evans
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its answer (without reading its CoT). We apply this to three tasks: reviewing ML papers for errors, judging interpersonal conflicts, and evaluating loan applications. Models trained with an LLM judge learn to perform motivated reasoning, pursuing the favored answer whenever they can construct a plausible justification for it. By contrast, models trained without a judge pursue the bias on every input and produce sloppy arguments that are flagged by reasoning quality monitors. Most models trained with 

---

### [41] When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents

**链接**: https://arxiv.org/abs/2612.28456
**作者**: Zihang Yu, Ruitong Liu, Siyuan Li, Junyu Lin, Yuxuan Tian, Xiaocen Liu 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting environment observations alongside actions lets multi-turn LLM agents internalize world dynamics without external simulators, yet it can sharply degrade closed-loop control. We show that whether observation supervision helps or hurts control depends on two factors: loss normalization across asymmetric token lengths and target alignment with executed actions. First, sequence-level token pooling weights observations over actions by their length ratio. When action cross-entropy stays unsaturated, inflated near-orthogonal observation gradients can crowd out action updates through AdamW's shared second moments. Second, independently of scalar weights, misaligned or high-surprisal observation targets degrade execution or action legality even after action fitting saturates. In development experiments across ScienceWorld, ALFWorld, and InterCode-SQL, we find that decoupling action and observation averages restores long-observation control and avoids severe reinforcement-learning dri

---

### [42] Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents

**链接**: https://arxiv.org/abs/2612.28038
**作者**: Haoxuan Jia, Yingguang Yang, Yang Liu, Shang Luo, Chenhao Wu, Yangming Li 等 (10 人)
**来源**: cs.CL cs.AI cs.DS cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents process their full context on each call, and prefix caching makes this affordable: a token behind an unchanged prefix costs 10-50x less than a recomputed one. Agent harnesses still replace old tool results with stubs, but every edit forces the context after it to be recomputed. How often to edit is a hand-set constant, and the evidence conflicts: masking halves a coding agent's cost in one study and raises it in others. No timing rule has yet been compared with the optimal schedule in hindsight on real sessions. Separating marking (what is dead) from sweeping (deciding when to remove them), as CADOC does, makes sweeping a rent-or-buy problem with a changing price. A dead token incurs a cache-read rent at every call, and a sweep pays to recompute everything it retains. We compute the exact optimal schedule in hindsight and propose LazySweep, which sweeps once the rent paid reaches the current price. For full sweeps it is $2(1+\eta)$-competitive, with $\eta$ the price's rise w

---

### [43] KTD-FIN: A Memory-Controlled Benchmark for LLM Trading Agents on Stock Markets

**链接**: https://arxiv.org/abs/2605.28359
**作者**: Taojie Zhu, Wentao Zhao, Rui Sun, Beidi Luan, Jiacheng Lu, Sinuo Wang 等 (10 人)
**来源**: cs.AI q-fin.TR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing

**链接**: https://arxiv.org/abs/2612.29100
**作者**: Mackenzie Jorgensen, Nneoma Ogbonna, Miri Zilka, Muffy Calder, Marion Oswald
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Police forces within England and Wales are building and procuring language-based artificial intelligence (AI) systems at pace, aiming for productivity gains. Inaccurate outputs from these AI systems can have negative real-world effects, damaging the model of policing-by-consent. Current automatic speech recognition (ASR) and large language model (LLM) evaluations do not map well to the complex policing domain, with cascading effects across the justice system. Police want to build evaluation frameworks that can provide insights into whether language-based AI systems are ``fit for purpose". We convened a multi-stakeholder 1.5 day workshop in November 2025 with police, government, civil society, and industry representatives to explore the evaluation requirements for two ASR and two LLM policing use cases. Through reflexive thematic analysis, we analysed the data from the workshop. Our findings show that while most of the technical concerns are not unique to policing, the potential implica

---

### [45] PromptMorph: LLM-Driven Workflow for Text-to-3D Parametric Modeling in Architecture

**链接**: https://arxiv.org/abs/2612.27304
**作者**: Stella Salta, Miltiadis Katsaros
**来源**: cs.HC cs.AI cs.GR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper introduces PromptMorph, an exploratory workflow designed to automate the generation of 3D parametric models in architecture using Large Language Models (LLMs) like chat-GPT, Python and Grasshopper. It bridges natural language and image inputs with computational design, enabling architects and designers to create editable parametric models via Python, without requiring extensive coding expertise. Central to this approach is a novel image-based prompt engineering method, specifically developed for design disciplines, which translates conceptual and visual information into Python-generated parametric geometries. As an exploratory, design-based methodology, this research serves as a proof of concept, demonstrating that LLMs can effectively translate text or image prompts into 3D parametric models. The workflow investigates the feasibility of integrating these tools, addressing challenges such as debugging and iterative refinement to ensure outputs align with complex design inten

---

### [46] Everyone Conforms, No One Believes: Pluralistic Ignorance in LLM Agent Populations

**链接**: https://arxiv.org/abs/2608.02758
**作者**: Yashwanth YS
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] Beyond Object-Centric Explanations: A Mechanistic View of Spatial Reasoning in Vision-Language Models

**链接**: https://arxiv.org/abs/2612.27517
**作者**: Jie Cai, Jingcheng Niu, Cong Wang, Zhejian Zhou, Xi Ye, Fan Yang 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We peek into the inner workings of vision-language models (VLMs) and provide a mechanistic account of how they perform spatial reasoning, a foundational yet little-understood capability. Building on these insights, we control, head by head, how much of the image the model sees, cutting the visual KV cache to less than 30% of its full size without losing accuracy. Through region-level interventions on positional encodings and attention flow, we reveal distinct contributions of target-object positional encodings and background-token interactions across the vision encoder (VE) and the large language model (LLM). Interactions among background tokens supply the spatial context needed for reasoning, and the LLM reads this information through sparse, specialized attention heads. Across different VLMs, restricting the selected 2.4-19.6% of heads to background-only or target-only visual access preserves near-full accuracy. Building on these findings, we propose a head-specific visual KV compres

---

### [48] When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance

**链接**: https://arxiv.org/abs/2612.29021
**作者**: Zhuotao Lian, Weiyu Wang, Toru Nakanishi, Teruaki Kitasuka, Chunhua Su
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly deployed as automated evaluators in high-stakes applications such as candidate screening and content ranking, where assessment outcomes are expected to reflect semantic content alone. In this paper, we investigate whether LLM-based evaluators remain consistent when inputs convey identical meaning but differ in stylistic presentation. Using a controlled ranking task in which candidate profiles are expressed in neutral, polite, and assertive tones, we introduce prompt-level control strategies to regulate evaluator behavior and measure ranking stability across models. Our results reveal a consistent pattern: while LLMs reliably identify high-quality candidates, they exhibit substantial instability in global ranking order. Weak prompt-level control improves ranking consistency across all tested models, whereas strong control frequently degrades performance, exposing a fundamental trade-off between structural constraints and reasoning flexibilit

---

### [49] Uncovering the Agentic Cost of Low-Rank Compression

**链接**: https://arxiv.org/abs/2612.27611
**作者**: Daniel Agyei Asante, Yang Li
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Low-rank factorization reduces the per-call computation and memory required by large language model (LLM) agents, but its effects on agentic capabilities remain poorly understood. We introduce LACE to systematically evaluate how low-rank factorization affects five agentic capabilities---workflow generation, tool use, complex instruction following, long-context understanding, and interactive real-world application. Experiments with several low-rank factorization methods show that they degrade the evaluated agentic capabilities, with substantial score drops on our long-context understanding and interactive real-world application benchmarks. To investigate these performance drops, we compare the behavior of full and compressed models during multi-turn task execution and find that compressed agents fail to reuse relevant information already available in their interaction history and repeat unsuccessful actions despite error feedback from the environment. To complement this behavioral analy

---

### [50] Energy-Efficient LLM-Based Decompilation via a Two-Stage Pipeline on Constrained Hardware

**链接**: https://arxiv.org/abs/2612.27649
**作者**: Rodolphe Picot, Ahmad Shahnejat Bushehri, Felipe Gohring de Magalh\~aes, Maroua Ben Atti, Alejandro Quintero, Gabriela Nicolescu
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in large language models (LLMs) have enabled substantial progress in decompiling binary executables. Yet, current approaches remain highly resource-intensive and mainly target single-function programs. In this work, we present a lightweight two-stage decompilation pipeline designed to operate on constrained hardware while extending LLM-based decompilation to multi-function programs. We construct a new dataset of synthetic yet structurally diverse C programs and their corresponding assembly code, generated using two distinct LLMs to enforce a deliberate distributional shift between the training and testing data. Our system relies on a fine-tuned 7B-parameter model for primary decompilation and a secondary, inference-only 24B-parameter correction model for targeted compilation-error repair, enabling efficient processing under strict memory and compute constraints. To enable a direct comparison with prior work, we adapt the LLM4Decompile framework for multi-function settin

---

### [51] Robust and Efficient Zeroth-Order LLM Fine-Tuning via Adaptive Bayesian Subspace Optimizer

**链接**: https://arxiv.org/abs/2601.01452
**作者**: Jian Feng, Zhihong Huang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [52] GraphReduce: Coverage-Preserving LLM Aggregation for E-commerce Review Insights

**链接**: https://arxiv.org/abs/2612.27283
**作者**: Hao Jiang, Xin Li, Yichi Zhang, Weisi Lin
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In e-commerce, product detail pages (PDPs) often contain hundreds or thousands of customer reviews, yet the interface can surface only a small set of concise and reliable insights. A useful review aggregation system must therefore abstract recurring themes while preserving which reviews support each insight. We study this problem as structured review-insight mining: review-level tuples are first extracted and then aggregated into ranked product-level insight clusters with explicit member traceability. We propose GRAPHREDUCE, a coverage-preserving framework for product-scale review insight aggregation. It combines a contrastively trained projection layer over frozen sentence embeddings, graph-based clustering on local neighborhood structure, and an LLM reducer/ranker for naming and ordering canonical clusters. By keeping membership accounting outside the generative step, GRAPHREDUCE preserves complete tuple coverage and avoids a common failure mode of direct LLM summarization: producing

---

### [53] HACK: Homomorphic Acceleration via Compression of the Key-Value Cache for Disaggregated LLM Inference

**链接**: https://arxiv.org/abs/2502.03589
**作者**: Zeyu Zhang, Haiying Shen, Shay Vargaftik, Ran Ben Basat, Michael Mitzenmacher, Minlan Yu
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [54] PrivMeSA: Privacy-Aware Self-Evolving Multi-Agent System for Medicine via Local-Remote LLM Collaboration

**链接**: https://arxiv.org/abs/2609.38458
**作者**: Dannong Wang, Yuran Zhang, Bian Sun, Alex Stinard, Yuzhang Shang, Song Wang 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks

**链接**: https://arxiv.org/abs/2612.27710
**作者**: Rohith Reddy Bellibatlu (Florida International University), Manpreet Singh (Boston University), Rahul Joshi (Symbiosis Institute of Technology)
**来源**: cs.CL cs.AI cs.CY cs.DL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model coders that score research documentation are often validated against a few human labels. We ask whether agreement between two coders is matched by agreement with expert assessments. Two coders from different model families scored 44 action-taking clinical agent benchmarks on MedAgentCheck, a 25-item checklist with eleven agent items. Each benchmark-item pair (a cell) took the lower of the two coders' levels, the resolved level, and a level counted only if its quotation was found in the benchmark's documents. On cells that experts had labelled for two published instruments, mostly for non-medical benchmarks, the coders agreed with each other (kappa 0.71 on ABC, weighted kappa 0.76 on BetterBench) more than with the experts (0.25 to 0.29 and 0.45 to 0.52). The coders shared one packet of documents, prompt and item wording, which the experts did not, so this post hoc comparison cannot show which labels are correct. The agent items have no expert labels. On 13 static benchma

---

### [56] Using LLM-Generated Scale Responses in Structural Equation Modeling: A Tutorial From Generation to Psychometric Checks

**链接**: https://arxiv.org/abs/2612.27941
**作者**: Yoona Jang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to generate survey responses to items that respondents did not answer, yet little guidance exists on what to check, and how far results can be interpreted, when such generated scale responses enter structural equation modeling (SEM). This tutorial presents a procedure for generating scale responses with an LLM and for checking the generated data and choosing an analysis level without observed responses. Using the 16-item academic engagement scale of the Korean Children and Youth Panel Survey 2018 (N = 2,590 seventh graders), this tutorial illustrates generating one item from the remaining items of the same scale (Example 1) and generating all 16 items from respondents' other answers in the same survey, assuming the scale had not been administered (Example 2). Observed engagement responses were used only to evaluate the checks. In Example 1, 96-97% of generated answers equaled the rounded mean of the other three items, and the generated

---

### [57] Harness Engineering in LLM Tool Use via Agent-Native Reusable Tool Primitives

**链接**: https://arxiv.org/abs/2609.01736
**作者**: Haibo Jin, Suijin Wang, Xucheng Yu, Haojing Luo, Haohan Wang
**来源**: cs.SE cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] TEA: Template Evolution-and-Allocation for Open-Vocabulary Domain Generalized Segmentation in Urban Scenes

**链接**: https://arxiv.org/abs/2612.28023
**作者**: Shuo Jin, Hao Zhu, Siyue Yu, Yi Dong, Meiqin Liu, Chao Yao 等 (7 人)
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Open-vocabulary domain generalization in semantic segmentation (OVDG-SS) aims to segment objects under unseen categories and domains. Previous methods primarily address domain shifts by optimizing visual representations, either through source-domain training or training-free refinement. However, as visual representations become increasingly reliable, little attention is paid to whether text guidance remains reliable for image-text alignment under domain shifts. In this work, we address OVDG-SS from the perspective of text guidance in a training-free manner. Building on frozen dino.txt, which provides reliable visual representations, our analysis reveals that the static text template is a key bottleneck for image-text dense alignment under various domain shifts. To address this issue, we propose a simple yet effective Template Evolution-and-Allocation (TEA) framework. TEA first uses a large language model (LLM) to generate diverse candidate text templates, and then performs anchor-gated

---

### [59] Explicit authorization scope improves LLM-based permission checking in coding agents

**链接**: https://arxiv.org/abs/2611.39420
**作者**: Shimeng Yang, Changjian Zhou, Chuan Qin, Junfeng Fang, Anchen Ni, Bin Yan 等 (7 人)
**来源**: cs.AI cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [60] Model Specializer: An Agentic System to Democratize LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.25603
**作者**: Chufan Gao, Timo Kohlberger, Tiffany Chen, Maddie Traverse, Fayaz Jamil, Liron Yatziv 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] LEAP: Zone-Aware MCTS for LLM Self-Speculative Decoding

**链接**: https://arxiv.org/abs/2612.28261
**作者**: Leiquan Zheng, Yuan Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-speculative decoding accelerates LLM inference by using a lightweight draft model for generation and a target model for verification, where the draft model is constructed by a subset of the target model's layers, and the key challenge lies in layer configuration strategies. To address this challenge, we propose LEAP, a plug-and-play approach that formulates and optimizes the draft model construction problem as a sequential decision-making process by Monte Carlo Tree Search (MCTS). To navigate the prohibitive search space of deep LLMs, we leverage two empirical observations: (i) the prefilling-derived redundancy information remains informative during decoding, and (ii) the layer redundancy exhibits zone-wise characteristics. These observations enable a structured search space through zone partitioning and layer grouping, which serves as an inductive bias to facilitate efficiency of MCTS. Experimental results show that LEAP achieves a speedup of $1.7\times\sim2.0\times$ for LLM infe

---

### [62] Evaluating the epidemiological fidelity of LLM-generated synthetic cardiovascular cohorts: A multi-country benchmarking study

**链接**: https://arxiv.org/abs/2612.27883
**作者**: Nicholas I-Hsien Kuo, Blanca Gallego, Louisa Jorm
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objectives: Large language models (LLMs) can generate synthetic healthcare data, but their suitability for epidemiological research is uncertain. We assessed whether LLM-generated cardiovascular cohorts reproduce benchmark population characteristics and risk relationships, and whether epidemiologically informed prompts improve fidelity. Methods: Twenty-four open-weight and proprietary LLMs generated cohorts of adults aged 30-74 years without prior cardiovascular disease using a common zero-shot prompt. We compared them with four population-based studies from Australia, New Zealand, the United Kingdom, and the United States. Four models were also assessed under six prompting conditions, including prompts with epidemiological targets. Evaluation covered cohort characteristics, age-stratified distributions, correlations, and Cox model hazard ratios. Results: All models differed substantially from benchmarks in disease prevalence, smoking, socioeconomic status, and five-year cardiovascular

---

### [63] FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation

**链接**: https://arxiv.org/abs/2612.28814
**作者**: Xiao Chen, Xiangmeng Wang, Haitao Li, Changyi Ma, Hongzhi Yin, Qing Li
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural-language user profiles summarize interaction histories in LLM-based recommender systems, but their quality is typically assessed only indirectly through downstream utility, without verifying whether profile claims are supported by user histories or accurately capture the evolution of user interests. To address this gap, we present \textbf{FaithProfile-Bench}, an evidence-grounded benchmark for evaluating profile faithfulness. It includes 1,021 profiles generated by 10 LLMs across three public recommendation datasets, along with claim-level evidence annotations, binary profile-level labels, and a five-category taxonomy covering static errors and temporal distortions. Moreover, the benchmark distinguishes \textit{static descriptive faithfulness} from \textit{dynamic temporal faithfulness}, enabling fine-grained evaluation and diagnosis. Experiments show that representative faithfulness evaluators transfer poorly to this setting, particularly in detecting temporal errors. We there

---

### [64] Undated but Datable: Masked Bond-Market News and the Limits of LLM Backtests

**链接**: https://arxiv.org/abs/2612.28838
**作者**: Yuki Oda, Kiyoshi Izumi
**来源**: q-fin.CP cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A common way to limit look-ahead bias in financial news backtests is to remove explicit dates, but even with dates removed, Claude Opus 5.5 predicts the 20-day direction of the 10-year Japanese government bond yield with 77.2% balanced accuracy on 300 market commentaries. To see which articles account for this score, we ask the same model in a separate request to estimate when each masked article was published. For Claude Opus 5.5, balanced accuracy is 81.2% on articles it places in the correct year and 50.4% on those it places in the wrong year; GPT-5.5 shows the same pattern, and both models show it on 221 held-out U.S. Treasury commentaries under a stronger mask. We therefore recommend reporting forecast accuracy by whether the model identifies the publication year correctly, alongside the overall score.

---

### [65] AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding

**链接**: https://arxiv.org/abs/2612.27881
**作者**: Yulun Zhang, Yimin Tang, Erdem B{\i}y{\i}k, Sven Koenig, Jiaoyang Li
**来源**: cs.MA cs.AI cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-Agent Path Finding (MAPF) seeks collision-free paths from agents' starts to their goals. Lifelong MAPF (LMAPF) continuously assigns agents new goals upon reaching their current ones. Prior work shows that optimizing a \emph{guidance graph} can mitigate congestion and improve throughput, measured in goals reached per timestep. A guidance graph is a directed weighted graph encoding moves in both directions and waits, with edge weights specifying action costs. Existing Guidance Graph Optimization (GGO) methods use evolutionary algorithms (EAs), treating the multi-robot system as a black box and optimizing edge weights through random mutation to maximize throughput. However, EA struggles in high dimensions, and optimized graphs lack explainability. We investigate large language models (LLMs) for automatically generating guidance graphs and ask three questions. (1) Can LLMs understand GGO and discover novel GGO methods that outperform the state of the art? (2) Can these methods transf

---

### [66] Don't Put All Your Trust in One Bucket: Support-Preserving LLM-Guided Restarts for High-Dimensional Bayesian Optimization

**链接**: https://arxiv.org/abs/2612.28041
**作者**: Yuxin Li (1 and 2), Xinzhe Yuan (3 and 1), Jianshu Zhang (4 and 1), Nanyang Ye (4 and 1), Tianhang Zhou (5), Qinying Gu (1) ((1) Shanghai Artificial Intelligence Laboratory 等 (10 人)
**来源**: cs.LG math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> High-dimensional scientific design is central to materials discovery and formulation optimization, but often permits only tens to hundreds of expensive evaluations, making it difficult to localize promising regions from sparse initial observations. Large language models (LLMs) can provide useful semantic guidance at this stage, but such guidance may be incomplete or misleading. We introduce Bucket-TRBO, a semantic-prior-guided restart framework that preserves support over the full search space while using LLMs to propose candidate regions rather than predict objective values or make direct optimization decisions. It combines LLM-guided bucket proposals, verified objective observations, and global exploration to adaptively select restart locations. LLM guidance is limited to selecting regions to explore at initialization and restart, while surrogate modeling, acquisition optimization, and trust-region adaptation remain grounded in objective observations. We show that global exploration 

---

### [67] TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery

**链接**: https://arxiv.org/abs/2612.29210
**作者**: Jiawei Wang, Shenghao Wang, Zexin Huang, Peijie Ye, Chuanqi Wang, Qiwei Ma 等 (10 人)
**来源**: cs.AI cs.CV cs.IR cs.MM
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over image, DNA, and taxonomic text evidence jointly or acquire further evidence when a known or an undescribed species closely resembles its known relatives. To address this limitation, we propose TriLoupe, a self-evolving multimodal agent for hierarchical taxonomic identification and discovery that takes image, DNA, or paired queries, reasons over image, DNA, and taxonomic text evidence jointly, and answers at the most specific rank that the evidence supports. TriLoupe consists of two components. First, progressive tri-mo

---

### [68] Composable and Exact Context Parallelism for Million-Token LLM Training

**链接**: https://arxiv.org/abs/2612.28227
**作者**: Honghao Ma (Huawei Technologies), Hengmao Zhang (Huawei Technologies)
**来源**: cs.AI cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training large language models on sequences of one million tokens is now routine, but the blocks that process them are not: a single model may alternate between softmax attention, block-sparse attention driven by a learned indexer, linear attention with a chunked delta rule, a vision tower, and lookup tables holding tens of billions of parameters. Context parallelism (CP) is what makes such sequences fit. Different modules, however, require different dependencies and partitioning choices. We focus on the sequence each module's correct computation relies on. We formalize this dependency as a per-module contract, map six classes of model modules onto five CP schemes, and show that every class admits a formulation numerically exact with respect to the whole sequence, while the cost structures differ sharply. Because a real model uses several schemes in one training step, we state seven correctness conditions for composing them, each illustrated by an observed failure. We also address visi

---

### [69] Separating Batch Drift from User Awareness: Identification Limits and Interleaved Designs for LLM Audits

**链接**: https://arxiv.org/abs/2612.19213
**作者**: Yen-hsuan Tseng
**来源**: cs.LG stat.ME stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] OR-License: Evaluating LLM Agents as Real-World Operations Research Practitioners

**链接**: https://arxiv.org/abs/2610.24087
**作者**: Peisong Wang, Feixue Liu, Yize Meng, Bowen Liu, Ruoyu Chen, Gaoyang Dai 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] PEACE: Preemptive and Efficient Cluster Scheduling for LLM Inference with Mixed Prompts

**链接**: https://arxiv.org/abs/2409.15104
**作者**: Zeyu Zhang, Haiying Shen
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] Trust the Brand, Lose Control: How Identity Hijacks LLM Agent Orchestration

**链接**: https://arxiv.org/abs/2609.32635
**作者**: Xutao Mao, Rui Qian, Linghan Chen, Yudong Gao, Junchi Liao, Jiulin Cai 等 (8 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] Discourse-Level Watermarking using Rhetorical Structure Theory

**链接**: https://arxiv.org/abs/2612.28797
**作者**: Charlie McMichael, Dmitri Roussinov, Serge Sharoff
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) generated text is increasingly difficult to distinguish from human writing. However, many existing text watermarking schemes remain vulnerable to paraphrasing and other meaning-preserving transformations. To address this limitation, we propose, to the best of our knowledge, the first discourse-level watermarking framework grounded in Rhetorical Structure Theory (RST). Rather than relying on lexical choices, our approach exploits rhetorical relations and their hierarchical organisation as a carrier of watermarking signals. We realise the approach as a prompt-based, black-box pipeline that requires no access to model internals and can be applied to off-the-shelf LLMs. We evaluate its effectiveness and robustness across multiple datasets and text generation settings. Experimental results demonstrate competitive detection performance prior to paraphrasing, with true positive rates of 97-99% at a false positive rate of 1%. Compared with PostMark, a strong black-bo

---

### [74] Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression

**链接**: https://arxiv.org/abs/2612.27983
**作者**: Minyoung Go, Taehyeong Park, MinJae Suh, Soeun Uhm, Jinkyu Lee, Yongjun Park
**来源**: cs.AI cs.OS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Smartphones, laptops, and embedded GPUs run LLM inference alongside other applications, including games, cameras, and computer vision pipelines, all of which compete for compute, memory, and thermal headroom. On a Galaxy S25 running Qwen2.5-1.5B with a commercial 3D game, the game's frame rate drops from 90 FPS to as low as 28 FPS, while LLM decode latency increases by 3.5x. Under severe memory pressure, the OS often terminates one of the processes. Existing LLM inference engines (e.g., llama.cpp) rely on fixed policies and are unaware of co-runners. To address this challenge, we present a general-purpose runtime framework that dynamically adjusts the LLM's GPU and KV cache usage to mitigate this contention. To prevent context-dependent quality degradation, our framework dynamically selects a compression policy using a Quality Cost Function (QCF) that predicts the quality retained at runtime. It further employs QCF gating to refuse compression when severe quality loss is predicted even

---

### [75] Algorithmic Stability of LTL Safety Specification Mining for LLM Agent Runtime Monitors

**链接**: https://arxiv.org/abs/2612.27492
**作者**: Ruiyang Zhang
**来源**: cs.CR cs.LG cs.LO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Passive mining of Linear Temporal Logic (LTL) invariants from benign agent trajectories is the prevailing paradigm for constructing runtime safety monitors in LLM agent systems. This paradigm is known to leave large fractions of injection attacks undetected, but the cause of this coverage gap has not been formally characterized: is it algorithmic instability (the mined specification changes with small perturbations to training data) or distributional shift (attacks use tool patterns structurally absent from the benign training distribution)? We adapt the algorithmic stability framework of Bousquet and Elisseeff (2002) to LTL specification mining over finite template families. We prove that unanimous LTL mining is beta-stable with beta <= K_b/K, where K is the template cardinality and K_b is the number of templates with positive benign firing probability, and that E[beta] decays exponentially with training size n. This is a distance between selected rule sets, not a loss-based uniform s

---

### [76] Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs

**链接**: https://arxiv.org/abs/2612.28783
**作者**: Qinglin Zeng, Jusheng Zhang, Luozhang Xu, Jiangqi Huang, Ningyuan Liu, Jin Jiang 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should escape the information bottleneck of language. We ask whether, under matched configurations, latent communication actually buys accuracy. We answer with a reusable diagnostic, Latent Channel Utility (LCU), which reads three probes (causal ablation, decodability, and attention utilization) through a $\mathcal{V}$-usable-information lens, together with a short principle that makes the intuition precise: Shannon-losslessness does not imply usable information. Across four channel types, two model families, and seven tasks, LCU reveals two regimes. Training-free channels are iner

---

### [77] From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents

**链接**: https://arxiv.org/abs/2611.37500
**作者**: Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa, Chun-I Fan, Chunhua Su
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [78] CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels

**链接**: https://arxiv.org/abs/2612.29125
**作者**: Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji, Wenxi Wang
**来源**: cs.SE cs.AI cs.PL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a natural choice for this task, but verifying these kernels requires models of their single-precision arithmetic and parallel execution. Moreover, agents may bypass proof obligations, and compiled kernels may deviate from the modeled behavior. To address these challenges, we introduce CuVerFlo, an agentic harness that combines kfloat, a library of trusted floating-point axioms, with a trusted GPU execution model. The harness uses Verus feedback to guide the agent as it refines the kernel and its proof, rejects specification changes and unauthorized assumptions, scans compiled Para

---

### [79] When Can We Trust LLM Personas? Stress-Testing Behavioral Validity Beyond a Single Scenario

**链接**: https://arxiv.org/abs/2612.27857
**作者**: Jiwoo Choi, In Ik Lee, Woo Sung Seo, Minho Lee, Yun Young Choi
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to simulate persona-conditioned human behavior. However, whether behavioral fidelity observed in a single scenario transfers to new environments remains underexplored. We study this question in cold-start e-commerce advertising, using real Google Ads outcomes as ground truth for segment-level click behavior. Starting from a persona simulator developed on one product, we freeze its configuration and evaluate it under temporal and product shifts. Under a four-month temporal shift on the same product, the simulator remains relatively robust, achieving an MAE of 31.2, 53% lower than the best tested cold-start non-LLM baseline. In contrast, it fails to transfer reliably across two held-out products, producing errors approximately 16x and 1.8x those of their respective best non-LLM baselines. Additional stress tests show that reversing the injected behavioral cue substantially alters population ordering, prompt paraphrases can yield large pe

---

### [80] SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis

**链接**: https://arxiv.org/abs/2612.28321
**作者**: Jinchang Zhang, Jian Fang, Xiaojian Sun, Gongsheng Yuan, Cheng Peng, Haobo Wang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Identifying promising investment targets from regional enterprise databases is difficult: company features are multi-source, incomplete, and too numerous for exhaustive manual review. We present SmartInvest, a practical enterprise investment discovery and analysis system. SmartInvest builds profiles from registration, innovation, recruitment, risk, news, and financing signals, ranks companies at regional scale, and provides an Enterprise Discovery Dashboard that combines statistical overview, high-potential lead charts, and ranked enterprise lists. It also provides an enterprise investment consultation agent that rewrites analyst questions, selects database tables, generates SQL, executes queries, and synthesizes grounded answers, and supports single-company assessment and batch portfolio analysis. SmartInvest has scored more than 150,000 recent-five-year Ningbo enterprises for professional investment review. We evaluate SmartInvest on a hidden-positive ranking task: 52 high-quality Ni

---

### [81] LR-AI: Evaluating an End-to-End LLM Pipeline from Search to Reading List for Systematic Reviews

**链接**: https://arxiv.org/abs/2612.27586
**作者**: Yazan Alnakri, Osama Orabi, Roukaya Mohammed, Mouhib Alnoukari
**来源**: cs.IR cs.AI cs.DL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Searching and screening procedures in a systematic review can take hundreds of person-hours. Most evaluations of large language models (LLMs) for this work test screening on a fixed set of papers, not the whole path from a research question to a reading list. We present LR-AI, an open pipeline that starts from a review's topic and, if any, its questions and eligibility criteria, and writes its own search queries. It searches scholarly databases, screens papers with an LLM, follows references and citing papers, and returns a ranked reading list of at most 300 papers. We evaluate it against five published reviews in cybersecurity, software engineering, medicine, psychiatry and neuroscience, using the 475 studies their authors included as the answer key. LR-AI finds 92% of these studies and places 66% in its lists, against 39% for a weak baseline that ranks the database results without LLM screening or citation searching, in lists capped at the same length. The screener keeps 93% of the i

---

### [82] Leveraging Similar Patient Context from Longitudinal EHRs to Enhance LLM Clinical Prediction

**链接**: https://arxiv.org/abs/2612.27409
**作者**: Zijian Xu, Hongyu Chen, Qi Xu, Piyush Vilas Chaudhari, Mei Liu
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can analyze textualized longitudinal electronic health records (EHRs), but their predictions are sensitive to the information provided as context. We investigated whether retrieving clinically relevant historical patients provides high quality, patient-specific context that improves clinical prediction. Using MIMIC-IV v2.2, we evaluated prolonged hospital length of stay of seven days or longer (LongLOS) and intensive care unit transfer after a 24-hour observation window (ICUTransfer). A clinical foundation model generated longitudinal embeddings to retrieve similar patients. Gemma-4 26B and Nemotron-3-Super 120B remained frozen during inference. On 4,000 held-out admissions per task, we compared inference from the target patient's documentation alone, from that documentation with similar patient outcomes, and from that documentation with full similar patient records and outcomes. Longitudinal embedding retrieval achieved the highest positive-query precision

---

### [83] AGENTDIVER: Auditing LLM Agent Execution from a Program-Analysis Perspective

**链接**: https://arxiv.org/abs/2612.28485
**作者**: Jincheng Wang, Min Zheng, Zhuohua Li
**来源**: cs.PL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural-language directives (e.g., SOPs, reusable skills, and safety policies) have become the primary way to program LLM agents. However, agents execute these instructions stochastically. They often skip prerequisites, misapply constraints, or execute disguised malicious behaviors. In this work, we introduce a program-analysis perspective on LLM agent execution. By treating a natural-language directive as a computer program and the LLM agent as its interpreter, we formulate agent auditing tasks as program analysis problems and present AgentDiVer. AgentDiVer compiles unstructured directives once into a shared Agent Control-Flow Graph (ACFG). Over this shared IR, it supports control-flow and data-flow analyses (e.g., taint analysis and program slicing) across static, runtime, and post-hoc auditing. Across four emerging agent-auditing tasks (e.g., runtime policy violation), AgentDiVer achieves state-of-the-art auditing effectiveness, while cutting downstream auditing latency by 74.7% and

---

### [84] FlexNM: Adaptive Sparse Planes for Semi-structured LLM Compression

**链接**: https://arxiv.org/abs/2612.28182
**作者**: Meng Li, Peisong Wang, Hongli Wen, Qinghao Hu, Zhihui Wei, Jian Cheng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models incur substantial storage and computational costs. Semi-structured N:Msparsity offers an effective trade-off between compression and efficient execution, yet most existing training-free N:M methods optimize weight selection only within local groups under predefined sparsity patterns. This local formulation overlooks model-wide capacity heterogeneity and the potential importance of weights pruned by local masks. We propose FlexNM, a training-free complementary dual-plane framework for global N:M sparse-capacity allocation. Given an initial pruning mask, FlexNM decomposes each dense functional unit into two complementary N:M sparse planes. Using the second moments of structural gradients computed on a small calibration set, it estimates the importance of the base plane and the conditional importance of its complementary plane. FlexNM then globally allocates complete sparse planes under a resource constraint, enabling flexible model-level sparsity through non-uniform

---

### [85] IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems

**链接**: https://arxiv.org/abs/2612.27534
**作者**: Alexander Jiang, Han-Ju Chen, Jia-Wei Jiang, Charlie Ruan, Shushi Hong, Sumanth Hegde 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In reinforcement learning (RL) systems for large language models, the trainer and inference engine can compute different token log-probabilities despite identical weights, prefixes, and scoring settings. Prior work shows that eliminating this training-inference mismatch can improve training stability and model quality. We present IsoExec, a deterministic execution system that produces bitwise-identical model outputs across training and inference runtimes, even with different execution configurations. The key idea is to explicitly express a model's numerical requirements as scheduling constraints. IsoExec partitions the model into regions. Each region contains contracts that specify its data types and require its outputs to be bitwise invariant to execution choices such as batching and sharding. Any compute schedule that meets these contracts preserves every output bit across executions. IsoExec selects an efficient schedule for the target hardware and workload, leaving numerics-neutral

---

### [86] What Do Additional Model Responses Contribute to LLM Cascades?

**链接**: https://arxiv.org/abs/2602.19509
**作者**: Arindam Khaled
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [87] Streaming Contextual Biasing for On-Device Speech LLMs

**链接**: https://arxiv.org/abs/2612.27663
**作者**: Mohammad Sadegh Rasooli, Chao-Wei Huang, Suwon Shon
**来源**: cs.CL cs.SD
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prompt-based contextual biasing, which gives a speech large language model (speech LLM) a list of relevant names in its prompt, improves automatic speech recognition, but current models are too large and too slow with long lists for devices such as wearables. We bring prompt-based biasing to a small streaming speech LLM through two parallel efforts. For accuracy, biasing supervised fine-tuning (SFT) on lists that mix true entities with many distractors is followed by biasing-aware reinforcement learning (RL) that rewards the right list entries and penalizes wrong ones. For efficiency, batch-shared lists let training utterances share one list, masked list attention exposes the list to only a few decoder layers, and a train-free per-step top-k retrieval keeps only the best-matching entries visible at each step. With 1000-entry lists, the model reduces word error rate (WER) by 10% on six public test sets, with 69% fewer entity-word errors, and by 46% on non-public test sets with each user

---

### [88] Continuation-Guided LLM Evolution of Program Policies and Goal Compilers in Craftax

**链接**: https://arxiv.org/abs/2611.19537
**作者**: V\'ictor Gallego
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] One Intent, Many Machines: Context-Grounded, Closed-Loop LLM Orchestration of Heterogeneous Endpoint Fleets Through AI-Free Agents

**链接**: https://arxiv.org/abs/2612.28507
**作者**: Daniel Kwaku Ntiamoah Addai, Samuel Teming Amoako, Kingsley Albert Egyir
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Operators of real fleets think in intents, such as "which machines cannot take the monitoring-agent update, and fix the ones that can." Their tools think in scripts written for one operating system, one shell and one assumed state. Large language models (LLMs) can bridge this gap. But a model that writes one command for many machines fails on the machines that differ, and a model that is not told how a machine differs invents commands, flags and packages that do not exist there. We present Switchboard, a design for conversational, model-agnostic orchestration of heterogeneous endpoint fleets. A strong central LLM runs inside a tool-using harness and turns each request into a plan, a success predicate and one closed loop per endpoint. The endpoints run small agents that contain no AI: they execute shell commands and return structured results. Every dispatch carries a request identifier, and a correlation table routes each response back to the record of the endpoint that produced it, whi

---

### [90] FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration

**链接**: https://arxiv.org/abs/2612.28330
**作者**: Ziming Dai
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Device-edge collaborative LLM inference under KV-only interfaces, where an on-device small language model shares precomputed key-value caches from long, noisy private histories with a stronger edge LLM while raw text remains local, has become an important paradigm for personalized assistants. Within this collaboration, directly transferring precomputed caches avoids redundant edge prefilling while keeping raw histories on-device. However, through disjoint-donor counterfactual tests and device-unique subset stratification, we reveal that existing cross-model KV baselines readily degenerate into content-insensitive soft prompts on noisy histories, a phenomenon we term faithfulness collapse, while device-edge KV collaboration also faces cross-hop retrieval blind spots and constrained wireless bandwidth. We propose FaithKV, a framework for frozen heterogeneous LLMs centered on restoring faithful, content-dependent KV collaboration. Asymmetric dual-view handshaking and bandwidth-adaptive sp

---

### [91] ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement

**链接**: https://arxiv.org/abs/2612.28589
**作者**: Xiefeng Wu, Shu Zhang, Gengyou Liu, Yilan Lv, Qixiang Han, Zhiyang Han 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Humanoid soccer skills are usually learned on top of a motion prior built from human motion capture, or one skill per run and then combined, and widening them to the full range of initial conditions stays manual and costly -- published systems report 158-192 GPU hours for one such skill -- because each redesign needs a mechanism built for the knowledge it reuses. We propose a human-in-the-loop recursive improvement loop built on parallel offline-to-online Q-learning that needs no motion-capture dataset and can converge in a few GPU hours. Each version starts from fresh weights and an offline dataset of rollouts from a locomotion policy, scripted experts and all earlier versions, so every prior enters as data. An LLM coding agent designs each version from the previous score, feedback on its rollouts, and an experience library of what earlier versions taught; on the three K1 chains a human gave feedback on some of the versions. On the Booster K1 the chains reach their full range without 

---

### [92] ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents

**链接**: https://arxiv.org/abs/2612.28010
**作者**: Hyunwoo Jung, Sieun Park, Minkyu Shim, Youngki Lee
**来源**: cs.CL cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A multi-step tool-use LLM agent must end a step before any operation with an observation dependency: it cannot determine how it uses an intermediate result until it observes that result. Existing agents such as vanilla CodeAct satisfy this dependency only implicitly: they stop after every short block of code and pay for a new round of model reasoning at every stop. Fusing regardless removes those stops, but the agent then acts on evidence it has not seen. We introduce ODFuse, a prompt-only extension of CodeAct agents that constructs each execution step according to observation dependency: it fuses observation-resolved operations and defers unresolved ones until their required evidence has been observed. On two popular tool-use benchmarks (AppWorld and MCP-Universe) with four backbones, ODFuse takes 27-78% fewer steps than vanilla CodeAct, which cuts per-task cost by up to 50% in most settings at a limited loss of accuracy. It also commits 86% fewer over-fusions on average than an agent

---

### [93] Measuring AI Text in Training Data Without a Detector: The D\'ej\`a Vu Method

**链接**: https://arxiv.org/abs/2612.28223
**作者**: Misha Lyashenko, Danyl Yarmolenko
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The share of LLM-generated text on the web is growing, and this text ends up in the training data of new models. Yet we cannot measure this percentage reliably: detectors classify one document at a time, need a threshold, and make mistakes. This leaves open how much AI text a corpus contains and how it changes the models trained on it. We propose the d\'ej\`a vu method, which measures the share of AI text using the trained model itself instead of a detector. We continue pretraining the same model on web crawls from 2021 and 2025 and compare how well each version predicts paired human and ChatGPT answers to the same questions. After the 2025 crawl, the model predicts ChatGPT text better while human text barely changes (+0.02-0.03 bits per byte on HC3 and M4). The effect grows with the share of 2025 data, holds across seeds and model sizes, and is not explained by genre shifts. Calibrating this shift turns it into a meter: hidden shares of 5% and 20% are recovered as 6.0% and 20.7%. Appl

---

### [94] Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs

**链接**: https://arxiv.org/abs/2612.28028
**作者**: Sukmin Cho, Seungjae Lim, Sangjin Choi, Hyunsu Ye, Wooseok Gwak, Sumin Lee 等 (7 人)
**来源**: cs.OS cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time search improves an LLM's answers by running many units, each generating and judging a candidate step or solution, and aggregating completed solutions into a final answer. A larger search budget answers correctly more often but takes longer. Under a quality-aware SLO requiring correct answers by a deadline, no fixed budget fits every load. Larger budgets can improve accuracy at light load but miss deadlines at high load. Existing systems for test-time search set each search's budget without regard to the load. We present Weir, a practical serving layer that adapts every search's budget as the load changes, without changing the search program or the serving engine. As the load rises, Weir cuts each search by its program's own ranking of its units, without using judge scores as values or offline labeled calibration. It evaluates cuts by fidelity, the overlap between served answer distributions and those of the program running alone. A served answer can turn wrong only where it d

---

### [95] PreFira: Historical Prescaling for Subspace Optimization

**链接**: https://arxiv.org/abs/2612.27732
**作者**: Yanzhou Wei, Yutong He, Shengping Xie, Boao Kong, Kun Yuan
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Subspace methods for memory-efficient large language model training reduce optimizer-state memory by selecting a low-rank subspace. Fira, building on GaLore, rescales the current residual gradient to approximate a full-parameter adaptive update. We give an explicit counterexample in which Fira does not converge due to zero scaling factor. A second counterexample shows that Fira can also diverge with arbitrarily high prescribed probability from sufficiently large initialization, because scaling factors can cause negative coupling. In light of this, we propose PreFira, which uses historical prescaling for Fira. Under standard assumption, PreFira reaches standard covergence rate under deterministic and stochastic settings. Our experiments empirically shows that PreFira achieves better performance than Fira in pretraining and finetuning tasks.

---

### [96] Inter-Trajectory Dependence Limits Answer Coverage in Local dLLM Repair

**链接**: https://arxiv.org/abs/2612.28808
**作者**: Lingshuai Lin, Xinye Li, Yuhui Yao, Hongcheng Guo, Na Zou
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time compute scaling improves large language model performance by allocating more computation during inference. For diffusion large language models (dLLMs), sequential repair offers a natural instantiation: it iteratively remasks low-confidence tokens and regenerates them while retaining the surrounding completion. However, additional repair rounds often yield limited performance gains. While recent work has studied inference dynamics within individual trajectories, our focus is inter-trajectory dependence: whether successive repair candidates explore distinct answer states. We introduce a diagnostic framework that combines answer-level metrics, hyperparameter sweeps, and remasking interventions to characterize this dependence. We assess pairwise answer agreement, unique-answer counts, oracle pass@$k$, and correction/regression rates across four dLLMs and three verifiable tasks. We find that sequential local repair produces highly correlated candidates with substantially lower ans

---

### [97] VERGE-Mem: Counterfactual Policy Learning for Action-Conditioned Memory Intervention

**链接**: https://arxiv.org/abs/2612.27839
**作者**: Wenzhe Huang, Jiabao Dou, Canran Xiao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents increasingly reuse experience from prior interactions to guide later decisions. Prior work has explored conditional guidance, selective reminders, and utility-aware memory selection. However, even relevant and verified memories may not warrant intervention; applying them unnecessarily can incur additional costs without improving the current decision. In this paper, we propose VERGE-Mem, a unified framework that reframes memory reuse as action-conditioned intervention, learning when and how past failure experience should influence an agent's decisions. Failure memory identifies what to check, and a shared controller decides whether to probe and, from the reply, whether to keep or revise the proposal. We verify repairs through matched replay, independently qualify read-only probes, and evaluate interventions against the agent's unassisted action. The resulting policy optimizes terminal utility under explicit regression-risk and excess-compute constraints. Together

---

### [98] SR Data Extraction Plugin: A Browser-Based Tool for AI-Assisted Data Extraction with Source Highlighting and Human Verification in Systematic Reviews

**链接**: https://arxiv.org/abs/2612.27714
**作者**: Yuki Kataoka, Ryuhei So, Jun Watanabe, Kentaro Ishida, Masahiro Banno, Tomohiro Takayama 等 (10 人)
**来源**: cs.DL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In systematic reviews, data extracted by one reviewer contain more errors than data extracted by two, but double extraction takes longer. Large language models (LLMs) may make data extraction more efficient, but a 2025 position statement by Cochrane and other evidence synthesis organizations calls for human oversight when authors use AI. We developed the SR Data Extraction Plugin, an open-source, no-code Chrome extension that stores project data in Google Sheets and Drive and calls an LLM with the user's own API key. The LLM returns each item with a verbatim quote, which the plugin locates and highlights in the PDF. A reviewer accepts, edits, or rejects every AI value or marks it as not reported, and values no human has decided are left out of the export. It also supports dual review, adjudication, and an exportable verification log. In a small check, the plugin found 75 of 78 model quotes (96.2%) in two trial reports. In a prespecified evaluation, we compared arm-level numeric data th

---

### [99] Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE

**链接**: https://arxiv.org/abs/2612.28492
**作者**: Jie Wu, Qian Li, Yixiong Zou, Cong Xiang, Yangru Huang, Xun Liu 等 (10 人)
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent LLM systems are a promising interface for automated machine learning engineering (MLE), yet simply adding more agents does not yield stronger search: shared scalar rewards collapse proposal diversity prematurely, and credit that accrues only to the final submitter encourages information hoarding. Existing frameworks mitigate these failures from the agent side---designing workflows, communication topologies, or orchestration policies that prescribe how agents should act. We pursue a complementary, system-side direction: rather than evolving individual agents, we evolve the rules of the environment in which they act. We instantiate this principle in AMMA (Auto Mechanism-Driven Multi-Agent MLE), a framework that treats mechanism rules as a search object that evolves across rounds. Drawing on primitives from mechanism design, information design, and dynamic mechanism design, AMMA defines coordination through five coupled rule facets---proposal, allocation, reward, information d

---

### [100] SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads

**链接**: https://arxiv.org/abs/2612.28884
**作者**: Zhenyu Zhang, Zhichao Cao
**来源**: cs.DC cs.CL cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tokenization maps UTF-8 text to the token IDs consumed by LLM systems, from corpus pipelines to prefix-aware routers, token-indexed KV caches, and long-context prefill. Because routers and KV caches hash these IDs, a tokenizer must be bit-for-bit exact, sustain corpus-scale throughput, and encode megabyte prompts quickly. Existing tokenizers miss this triad: fast CPU engines saturate host memory channels, keep unbounded per-worker caches, and take milliseconds on megabyte prompts, while prior GPU tokenizers either alter regex splitting (changing IDs) or run slower than CPUs because hits and looping misses share lockstep warps. We present SieveTok, a stateless, bit-for-bit exact GPU tokenizer serving bulk batches and low-latency requests side by side. SieveTok builds on two observations: over 90% of regex-split pieces are already single vocabulary tokens found in one lookup, and skipping merges makes a GPU tokenize text three times faster than PCIe can feed it, leaving two-thirds of its

---

### [101] A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering

**链接**: https://arxiv.org/abs/2612.28533
**作者**: Ella Zarandi, Rishant Sharma, Alireza Orouji, Bahadorreza Ofoghi
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA), particularly for open-ended, patient-facing scenarios. However, existing evaluation approaches for medical QA often rely on narrow benchmark datasets and limited automatic metrics that fail to assess critical aspects of model responses, including reasoning quality, factual correctness, and uncertainty. This paper presents a comprehensive benchmarking and evaluation framework for assessing LLM performance in open-ended medication-related QA. To support this evaluation, we introduce MedicineQuAD, a benchmark dataset comprising 17,592 open-ended QA pairs derived from official medication information published by the Therapeutic Goods Administration (TGA). The dataset covers 1,466 unique medications and includes six standardized patient-oriented questions with both short and long expert reference answers. Using this benchmark, we evaluate 16 widely use

---

### [102] MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization

**链接**: https://arxiv.org/abs/2612.27619
**作者**: Tianyang Huang (UC San Diego), Michael A.P. Warner (UC San Diego), John T. Hwang (UC San Diego)
**来源**: cs.AI cs.CE cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to large numbers of design variables are solved using gradient-based MDO workflows. Implementing these workflows requires coding three components: the primal model mapping design variables to the objective and constraints, the derivative model computing the objective gradient and constraint Jacobian, and the overall MDO solution algorithm. Large language models (LLMs) can help reduce this implementation effort, which is a critical bottleneck in the use of these methods. However, no existing benchmark tests LLMs on their ability to implement and solve a broad suite of moderate- to high-dimensional MDO problems. We introduce MDOBench, a benchmark consisting of 66 MDO problems with an LLM-free harness that evaluates submissions using reference implementations that draw on open-source MDO codebases and the engineering litera

---

### [103] MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management

**链接**: https://arxiv.org/abs/2612.29028
**作者**: Yukai Wu, Yunpeng Huan, Shuai Zheng, Hongguang Zhu, Zhenfeng Zhu, Chuangchuang Tan 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory systems enable LLM agents to retain and reuse information across long-horizon interactions. Existing systems often achieve strong performance through scenario-specific prompt engineering and manually configured workflows, where memory operations are tailored to particular tasks. Although effective within their target settings, such designs require repeated policy engineering as memory characteristics and task requirements change. We therefore formulate long-term memory management as instance-conditioned policy specialization over a shared space of executable decisions. We present MemDirector, an adaptive memory-management framework that couples a shared memory execution pipeline with a learnable policy router. Conditioned on the memory context and downstream questions, the router selects a structured skill specifying the writing preference, conflict policy, topic policy, retrieval mode, fusion policy, and answer policy. Each skill component is then dispatched to its co

---

### [104] Difficulty-Aware Inference-Time Steering for Large Language Models

**链接**: https://arxiv.org/abs/2612.27847
**作者**: Yingya Li, Guergana Savova
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Inference-time activation steering provides a lightweight way to control LLM behavior without updating model parameters. Existing methods, however, do not explicitly account for model-relative task difficulty when constructing steering directions. We propose Difficulty-Aware Inference Time Steering (DA-ITS), which uses in-context pointwise v-usable information (PVI) to identify difficult examples and construct steering vectors from selected difficult example subsets. Across seven general-domain, biomedical, and clinical tasks and a range of LLMs (7B-70B parameters), DA-ITS outperforms few-shot prompting and achieves stronger average Macro-F1 scores than existing advanced steering approaches. The method remains effective across a range of difficulty-selection fractions and shows particularly strong gains on domain-specific tasks. These results suggest model-relative difficulty is a useful signal for targeted inference-time steering.

---

### [105] StreamDelta: Computing Only What Changes in Streaming Video LLMs

**链接**: https://arxiv.org/abs/2612.28013
**作者**: Yuhua Wen, Wenxin Fu, Jingwei Zhao, Yanbai Xiong, Yingming Gao, Ya Li
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming video LLMs re-encode every frame and prefill every visual token, so an always-on camera costs the same whether or not anything in front of it changes. Yet most of each frame has been seen before: in surveillance streams a median of 6\% of the frame changes from one second to the next. Token dropping and feature caching remove part of this work, but both still pay a fixed amount of computation for every frame. We present \sys, a training-free system that makes the per-frame cost of a streaming video LLM proportional to visual change. A pixel-space detector finds the changed regions, an incremental vision encoder recomputes only these regions against cached keys and values, and the language model appends only the changed tokens at their full-frame multimodal positions. Because such appends are small and vary in size, we make padding inert in the Gated DeltaNet recurrence of hybrid LLMs, so that appends of any size replay from CUDA graphs and batch across streams. On surveillanc

---

### [106] Do LLMs Need a Domain? Learning Action Models for Generalized Planning

**链接**: https://arxiv.org/abs/2612.28069
**作者**: Yarin Benyamin, Shahaf S. Shperberg, Roni Stern
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In generalized planning, one program generates plans for many instances in a domain. Prior work shows that large language models (LLMs) can synthesize such programs from a few training problems and a hand-written PDDL domain model. The model describes the actions to the LLM, and a validator checks candidate plans against it. Writing such a model requires expert knowledge of the dynamics, but solutions to training problems may be recorded as trajectories with the state after each action. We ask whether a model learned from these trajectories can replace the hand-written domain model during LLM-based program synthesis. We compare models from four action model learning methods with LLM-written models from the same fully observed trajectories and with the LLM using the trajectories alone. We report on seven benchmark domains with anonymized names to remove familiar cues. We measure coverage, the fraction of test problems solved within a time limit. With Qwen3.8-27B, an open-weight LLM, pro

---

### [107] Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation

**链接**: https://arxiv.org/abs/2612.29410
**作者**: Arnav Mantro and Leslie Barrett
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favor of NLI-based models and large fine-tuned models. The larger fine-tuned models tend to perform best on current special-purpose benchmarks such as AttributionBench despite struggling with OOD data. Still, exactly why human judgments of faithfulness should align better with LLM evaluators than those based on lexical entailment has never been fully explained. We address the problem with current entailment models by introducing bidirectionality and codifying that idea into a new evaluation modeling

---

### [108] Text Judges Can't Hear: Prosodic Contrast Sets Expose Systematic Bias in Voice AI Evaluation

**链接**: https://arxiv.org/abs/2612.28076
**作者**: Adarsh Agrawal
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-based LLM judges have become a standard evaluation mechanism for voice AI, yet transcript-only evaluation cannot directly verify evidence carried by the waveform. We introduce Prosodic Contrast Sets (PCS), lexically matched audio variants whose pragmatic meaning changes with prosody, together with differentiation and direction-sensitive pragmatic accuracy. We expand PCS from 124 to 216 English items across 12 categories and evaluate Qwen3-Omni, GPT-4o-audio, Gemini Live, text-only systems, and ASR cascades with Qwen, Llama, and Mistral judges. On the expanded set, native differentiation is 0.664 versus 0.448 for text-only, a gap of 0.216 (95% CI [0.184, 0.248], Holm-adjusted p < 0.001, dz = 1.11). Across model families, audio-native systems average 0.641, compared with 0.456 for text-only and 0.471 for cascades. Pragmatic-label accuracy is 78.9% for native voice, 43.7% for text-only, and 46.1% for the cascade. The effect persists with two non-Qwen TTS engines, human speech, and a 

---

### [109] CodeWeave: Code-Driven Data Synthesis for Interleaved Reasoning in Unified Multimodal Models

**链接**: https://arxiv.org/abs/2612.28943
**作者**: Jing Jin, Chenyang Ding, Yan Bai, Jun Zhuang, Zihan Su, Weichu Xie 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> High-quality supervision for interleaved vision-language reasoning remains scarce because textual reasoning, intermediate visual states, and final answers must remain grounded in the same task semantics. We present CodeWeave, a code-driven framework that constructs such supervision from executable game environments. Game-specific generators instantiate tasks, derive reference answers and raw reasoning records, and render candidate visual states. A multimodal LLM then jointly restructures the analysis and selects image references from the candidate inventory, followed by structural and heuristic filtering. Using this pipeline, we build 81,808 refined training instances from 16 game environments and CodeWeave-Bench, a 1,760-question benchmark spanning 23 games, including seven environments held out from CodeWeave fine-tuning. The collection covers state-trace execution, goal-conditioned planning, and visual rule-constraint grounding. Experiments with a unified multimodal model show subst

---

### [110] Building Agentic Inference Platforms: The Case for Storage

**链接**: https://arxiv.org/abs/2612.29155
**作者**: Jonathan Terner, Lei Pan, Vasily Tarasov, Radu Stoica, Animesh Trivedi
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic workloads have changed the memory profile of LLM inference: sessions persist across many turns and spend much of their wall-clock time waiting on tool calls and human input. The key-value state of a session that is not actively generating still has to be retained, and that working set can exceed the aggregate HBM and DRAM of the GPU fleet serving it. Scaling that capacity by adding GPU servers ties a memory problem to an accelerator purchase. A storage tier breaks that coupling, and a distributed one scales capacity and bandwidth without touching the compute footprint. This allows an existing fleet of GPU servers to better serve their existing load by eliminating redundant KV Cache prefills. We develop a first-order capacity model for agentic inference and analyze upper and lower bounds on the storage performance such a deployment can usefully leverage. We conclude that an external shared tier for inference state such as KV Cache, with capacity that scales independently of comp

---

### [111] Executable annotations of SAE features

**链接**: https://arxiv.org/abs/2612.29416
**作者**: Aditya N. Singh
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate every feature of three GemmaScope dictionaries by learning this function using a monotone linear threshold function (LTF) over (offset, token) literals, and evaluate it directly as a per-token detector on held-out text. These annotations outscore LLM descriptions on the field's own benchmarks, and score $\sim$5-24$\times$ higher at natural prevalence. Scored at this scale, the dictionary resolves into strata that balanced evaluation cannot distinguish, and the LTF weights expose multilingual concep

---

### [112] Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026

**链接**: https://arxiv.org/abs/2612.29308
**作者**: Xavier A Velez, Audrey Weigle, Qichen Li, Zuzana Koscova, Haoqi Sun, Shenghan Wen 等 (10 人)
**来源**: q-bio.QM cs.LG eess.SP
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sleep disturbances are associated with early neurodegeneration, and polysomnography (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge 2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia one to six years after a clinical PSG. Submissions were evaluated using age-conditioned AUROC (AC-AUROC) on data from a held-out institution. Identical data and evaluation across teams enabled comparison of modeling choices. We analyzed 41 submissions by tracing training and inference code with large language model assistance and manual verification. A 26-item rubric captured architecture, training objectives, signal and annotation inputs, and demographics. A five-class architectural taxonomy explained 26% of performance-rank variance, and we profiled 700 library calls. Teams combining classical machine learning with custom neural networks, without pret

---

### [113] EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis

**链接**: https://arxiv.org/abs/2612.29131
**作者**: Yifan Zhou, Wenhao Wang, Ruiwen Hu, Yaxin Du, Yijun Lu, Lifeng Fan 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments. To address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free data synthesis framework that can dynamically adjust the synthetic distribution of training data based on the current capabilities and weaknesses of the model. \textsc{EvoSynth} maintains a hierarchical capability evolution tree (HCET), by analyzing the model's evaluation failures, refining the generalized capability nodes into more specific capability sub-nodes, and using these capability nodes to guide data synthesis, thereby specifically addressing the model's weaknesses. Additionally, we introduce an LLM-based World Simulator to directly simulate the observations from environment when model interacting with tools. By combining the synthesized target trajectories with historical datasets, \textsc{EvoSynth} us

---

### [114] Estimand-Aligned Natural-Language Hypothesis Discovery: Probing What the ML Community Recognizes as a Contribution

**链接**: https://arxiv.org/abs/2612.28704
**作者**: Nuo Chen, Qian Wang, Bingsheng He, Ramayya Krishnan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural-language hypothesis discovery can reveal interpretable patterns in text, but the statistical objectives used to select them may not align with the population claims researchers seek to investigate. We introduce estimand-aligned natural-language hypothesis discovery, a framework in which a declared research design guides candidate evaluation and selection. Document-level measurements make predicates testable, and effect estimates with uncertainty quantify their support under the specified design. We develop a testbed for natural-language discovery concerning the machine-learning community, drawing on a decade's worth of public submissions and peer reviews from a broad-scope venue, including accepted and rejected papers. We use this testbed to investigate what the machine-learning community recognizes as a contribution. Across the transition to the LLM era, our temporal analysis suggests that enabling further research is gaining prominence as a claimed contribution through reusab

---

### [115] User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER

**链接**: https://arxiv.org/abs/2612.28886
**作者**: Jina Lee, Young-In Song, Jung Ah Park, Hee-Cheol Seo, Tetsuya Sakai
**来源**: cs.IR cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI-generated summaries placed above the organic results, such as NAVER's AI Briefing (AIB), let searchers find an answer without clicking. As a result, a satisfied searcher and one who gave up can leave the same trace in the log, and click-based measures of satisfaction become unreliable. We study session-level satisfaction on NAVER through a user study in which participants recorded 1,523 search sessions with a Whale browser extension that logs various user behaviours with satisfaction labels on a 5-point scale. An LLM judge given only a behavioural record of each search session, without any explicit user input, agrees with participants' gold labels at a Quadratic Weighted Kappa (QWK) of 0.484, with similar agreement across three different task types. Moreover, satisfaction is closely associated with how far the searcher scrolls and whether they use the AIB: sessions that reach deeper into the Search Engine Results Page (SERP) are rated lower, while sessions in which the searcher used

---

### [116] Survey-to-Text Representation Learning for Cross-Instrument Predictive Modelling with Bootstrap-Regularised Uncertainty Quantification

**链接**: https://arxiv.org/abs/2612.29090
**作者**: Sara Matijevic, Christopher Yau
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Survey instruments measuring the same underlying construct are often incompatible as they differ in their questions, response scales and scoring systems. As a result, predictive models trained on one instrument cannot be applied to another, and cohorts measured with different questionnaires cannot be pooled for model development. We propose a semantic harmonisation framework that converts structured survey responses into natural-language narratives using a large language model, embeds them into a shared semantic space, and trains predictive models on the resulting representations. Because narrative generation is stochastic, we explicitly model this variability through a variance-regularised objective and an extension based on embedding perturbations. Across two health surveys and two language-model backends, pooling data across incompatible instruments consistently improved discrimination (AUC 0.762 vs. 0.723), while substantially reducing narrative-induced prediction variability (chan

---

### [117] LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools

**链接**: https://arxiv.org/abs/2612.28703
**作者**: Siqi Mai, Chao Bian, Baohan Mi, Linkai Liang
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure connecting agents to the open Web. To systematically evaluate their capabilities, we introduce Webstone (https://github.com/lexmount/webstone), an open evaluation framework supporting end-to-end evaluation across multiple tracks, benchmarks, and methods, with metrics for effectiveness, latency, and cost where applicable. Despite recent progress in static HTML extraction and end-to-end web agent evaluation, live-web content acquisition remains insufficiently evaluated as a standalone capability. Furthermore, a successful web request does not necessarily guarantee the delivery of usable content. To address these limitations, we present LexBench-Web-Fetch (LB-WF, https://huggingface.co/datasets/Lexmount/LexBench-Web-Fetch), a live-web content acquisition benchmark within Webstone's Web Fetch track. Its v5.0.0 release comprises 532 tasks across eight cate

---

### [118] RootReasoner: Root Cause Analysis with Self-Rectified LLMs

**链接**: https://arxiv.org/abs/2612.28117
**作者**: Pengcheng Zhang, Hui He, Yi Zhang, David Lo, Debin Gao, Guansong Pang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite significant advances in reasoning capabilities, large language models (LLMs) still struggle to reason over heterogeneous multi-source telemetry streams and integrate diagnostic evidence across long temporal horizons in root cause analysis (RCA). Consequently, LLMs often lack the reliable reasoning processes necessary for accurate failure diagnosis. While a straightforward solution is to use large-scale, fine-grained, human-annotated reasoning data to adapt LLMs for RCA, generating such supervision data is prohibitively costly. In this paper, we propose \textbf{RootReasoner}, a novel LLM reasoning framework for RCA, which synthesizes RCA-structured reasoning rationale with fine-grained distribution optimization-based self-rectification to address these challenges. The basis of RootReasoner is a novel \textbf{RCA-specific rationale chain-of-thought (CoT)} schema that decomposes the reasoning over the long-horizon, heterogeneous telemetry into a sequence of progressive, system-tra

---

### [119] Experience Is Not Evidence: Toward Evidence-Governed Memory for Clinical Diagnostic Agents

**链接**: https://arxiv.org/abs/2612.27408
**作者**: Zijian Xu, Hongyu Chen, Tahmid Hussain, Qi Xu, Md Mahmudul Hasan, Mei Liu
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-evolving LLM-based medical agents promise to improve as patient encounters accumulate. Memory is central to this process, allowing lessons from completed encounters to persist beyond the cases that produced them. Yet experience is not evidence, and a case-derived lesson does not earn authority to guide subsequent patients merely because it can be stored or retrieved. We therefore propose EviMem (Empirically Informed Experience Memory), a framework for moving self-evolving clinical diagnostic agents toward evidence-governed memory by separating case-level experience formation from cross-patient reuse qualification. After completing each diagnosis, the agent reflects on the patient's clinical trajectory and organizes the resulting case-derived experience into candidate memories. Each candidate is evaluated by comparing diagnostic outcomes with and without the memory across patient-disjoint eligible cases. Candidates with sufficient empirical support enter the Active memory bank. At 

---

### [120] A probability-anchored method for second-stage adjudication of suspected duplicate reports in pharmacovigilance: algorithm development and validation

**链接**: https://arxiv.org/abs/2612.27260
**作者**: G. Niklas Nor\'en, Jos\'e Antonio Maza Larrea, Jim W. Barrett
**来源**: cs.AI stat.AP stat.ME
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: Duplicate adverse event reports may distort statistical analyses and impede human review in pharmacovigilance. Computational requirements limit assessment depth in duplicate screening, so false positives and missed duplicates remain. Objective: To evaluate whether probability-anchored, context-sensitive adjudication improves precision after duplicate screening and assess its effects on recall. Methods: vigiTwin uses structured report data, contextual database frequencies and optional large language model extraction of demographic and source-context information. Subsequent classification is deterministic, assessing first non-independence, then same-case identity. In VigiBase, the WHO global database of adverse event reports, precision was assessed using 50 human-labelled pairs flagged by vigiMatch, and recall in three held-out duplicate reference sets: FDA Gold (n=29), FDA Silver (n=84) and MHRA (n=100). Structured Case-Level Examination assessed method behaviour and referen

---

### [121] Training Thermodynamic Language Models for Code by Semantic Mutational Learning

**链接**: https://arxiv.org/abs/2612.29391
**作者**: Sai T. Reddy, Evangelos Stamkopoulos, Th\'eo Schifferli, Thomas Bikias
**来源**: cs.AI q-bio.BM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Code large language models (LLMs) learn single-sequence (one-body) distributions of syntactic plausibility, yet token likelihood cannot separate specification-satisfying programs from fluent hallucinations, just as protein language models score foldability without predicting antigen binding. Softmax attention has the form of the Boltzmann distribution and sequence negative log-probability has the form of a free energy: a convergence defining computational thermodynamics and prescribing Thermodynamic Language Models (TLMs) for pairwise (two-body) semantic specificity. Here we report codeTLM, coupling a frozen LLM (Qwen2.5-Coder-7B) with 40.2M trainable parameters (6.3M Global Pair Head, 6.3M Per-Test Head, and 27.6M Cross-Attention Decoder) trained in 99.8 GPU-hours by semantic mutational learning across 11,065 Python problems (verifier false-pass error <1%), 1.24M candidate programs, 78.2M single-token deep mutational scanning variants, and 12.9M combinatorial variants under cluster-di

---

### [122] The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization

**链接**: https://arxiv.org/abs/2612.28760
**作者**: Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz, Tomasz Kajdanowicz, Jan Koco\'n, Maciej Piasecki and Przemys{\l}aw Kazienko
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization strategies that generate sustainable revenues while maintaining user engagement. Advertising offers an opportunity to subsidize user access and diversify revenues beyond subscriptions and usage-based pricing. This study examines advertising-based monetization in LLM ecosystems from a revenue management perspective. It makes three contributions. First, it develops a taxonomy of twelve revenue models grouped into five categories. Second, it examines the strategic role of advertising as a complementary revenue source within diversified monetization portfolios. Third, it introduces an agent-based simulation model to evaluate the economic consequences of advertising-based and hybrid strategies. The simulation results

---

### [123] Negotiation-Based Attacks on Language Model Agents

**链接**: https://arxiv.org/abs/2612.29325
**作者**: Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, Tom Goldstein, Eugene Bagdasarian, Adri\`a Gasc\'on
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does not require. Existing threat models are calibrated for prompt injections and do not capture such a legitimate yet covert adversarial agent. We formalize this interaction as a mixed-motive game in which the two agents share an interest in completing the task but compete over the disclosure of contextually protected information, with incentives ranging from an honest service to a pure data exfiltrator. We introduce CI-Challenge a semi-synthetic benchmark of over 1,600 assistive tasks grounded in rea

---

### [124] Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations

**链接**: https://arxiv.org/abs/2612.28115
**作者**: Chi-Jen Wu, Jerry Chun-Wei Lin
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment. Candidate-local retrieval support moves the other way, since extending the history cannot lower a stored item's score unless its record is rewritten or the scorer reads supersession relations. We call the mismatch the Monotonic Retrieval Paradox (MRP): a superseded commitment loses validity, keeps its support, and can outrank its replacement. Our position: a relevance-only path cannot guarantee current validity unless supersession information is represented and consumed before generation, and where stored state is rewritten the burden moves to verification prevailing evaluations cannot supply. Verification requires a conjunctive four-stage contract, detection through readout, which a paired intervention audit measures stage by stage. An LLM extraction memory escapes score invariance at ingest and meets our supersession marker on all 30 single-event items, yet serves a superseded value in 4

---

### [125] Artificial intelligence assistant versus manual search of national and local clinical guidelines by doctors (Clinical Arena): randomised crossover study

**链接**: https://arxiv.org/abs/2612.29127
**作者**: Samuel Thio, David Tang, Gordon Forbes, James Roberts, Joseph Mayhew, Armaan Wallia 等 (10 人)
**来源**: cs.CL cs.AI cs.HC
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective: To evaluate the effect of an artificial intelligence (AI) assistant that retrieves national and local guidelines, compared with manual search of the same guidelines, on the speed, accuracy and safety of doctors' answers to clinical questions. Design: Randomised, counterbalanced crossover study using written clinical vignettes. Setting: Online, United Kingdom, August to November 2026. Participants: 156 practising doctors (60 general practitioners, 68 general practice trainees, 28 in other specialties). Interventions: Each doctor was assigned six vignettes: three with a large language model assistant that retrieved and cited the guidance, and three matched vignettes by manual search of the same guidance. Main outcome measures: Time to answer (primary); accuracy (scored 0 to 2, non-inferiority margin odds ratio 0.67), safety and confidence. Markers were masked to study arm. Results: Doctors gave 842 answers; a timer fault left time recorded for 453 (54%). Median time was 121 se

---

### [126] PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents

**链接**: https://arxiv.org/abs/2612.27692
**作者**: Fan Shu, Yite Wang, Ruofan Wu, Boyi Liu, Zhewei Yao, Yuxiong He 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the evaluation metrics, and task-specific challenges. Existing agents often lack explicit diagnostic mechanisms; instead, they rely on parametric memory or external resources that are weakly tied to the problem. This often results in generic or misaligned designs. To bridge this gap, we propose PRISM-DS, a framework that closes the loop between profiling and skill retrieval. PRISM-DS employs a profiler to extract structured task characteristics, which serve as queries for an LLM retrieval agent. PRISM-DS then searches a taxonomy-aligned knowledge base of 4,421 curated skills distilled from 1,504 medal-winning notebooks, with optional web tools. These retrieved skills guide initial solution generation. During block refinement, the retrieval is performed again by combining the task characteristics with the stage specific pipel

---

### [127] From Local Edits to Repository Closure: A Benchmark and Evolved Skills for LaTeX Authoring Agents

**链接**: https://arxiv.org/abs/2612.28517
**作者**: Ruohan Xu, Anjie Xu, Leye Wang
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Current large language model agents can perform local LaTeX edits, but they struggle to maintain consistency across paper repositories. Open-loop editing also lacks mechanisms for continuous verification and correction. We define reliable scientific writing as preserving valid content while achieving Run Closure, Synchronization Closure, and Delivery Closure. Within this framework, we introduce TexAgent-Skills, which provides detailed LaTeX domain knowledge, establishes a closed-loop verification workflow, and evolves through failure feedback. To evaluate agents' closed-loop authoring capabilities, we construct TexAgentBench with 750 repository-level cases across six task families and 21 subtypes. Across three agent--model configurations, TexAgent-Skills improves average Completion on TexAgentBench from 0.614 under the No skill condition to 0.856. These results show that closed-loop verification helps improve the reliability of LaTeX authoring.

---

### [128] Instruction Competition: Behavior-Guided Attention Signals for Hierarchy-Aware Prompt-Injection Detection

**链接**: https://arxiv.org/abs/2612.29076
**作者**: Wenxuan Li, Shuo Zhang, Jialei Fan, Geng Hong, Mi Wen, Hui Xue 等 (8 人)
**来源**: cs.AI cs.CR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model assistants increasingly process system instructions alongside lower-trust requests and data. When instructions conflict, wording alone is unreliable: the same request can be authorized, quoted as data, or actively redirecting the task. The final response shows which behavior won but not whether the losing instruction was discarded. A small perturbation in decoding offered a clue: the response switched from the system-specified task to a lower-priority request, exposing both as behaviorally available. We call this phenomenon Instruction Competition and use controlled competitions to rank each model's attention routes by how well they preserve behavioral shifts. Routes selected from the frozen ranking are used downstream to assess two factors: whether a candidate can act and whether following it would conflict with the system contract. Combining these factors enables hierarchy-aware prompt-injection detection. Our factorized detector distinguishes actionable conflict

---

### [129] Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution

**链接**: https://arxiv.org/abs/2612.28717
**作者**: Xuyuan Liu, Yeon Seonwoo, Limeng Cui, Tianyu Cao, Duanshun Li, Zhenyu Liao 等 (9 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon capabilities are essential for LLM agents to solve complex tasks that require iterative tool use and multi-step interaction. Reinforcement learning, the predominant training paradigm for such agents, typically provides no intermediate rewards and reveals success only through a terminal reward. Learning from this sparse feedback requires turn-level credit assignment to estimate how each action contributes to the outcome and therefore determine its learning signal. In this work, we show theoretically and empirically that current critic-free methods suffer from early-turn credit failure, yielding unreliable credit in early turns. At these turns, Monte Carlo estimates are dominated by sampling noise, while final-outcome surrogate methods suffer from the weak connection between early actions and the outcome. Consequently, crucial early actions that shape the subsequent trajectory receive weak learning signals, limiting effective training on long-horizon tasks. To address this, 

---

### [130] Monosemantic Retrieval

**链接**: https://arxiv.org/abs/2612.27275
**作者**: Aishik Nagar, Bryan Wilder
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A retrieval system fundamentally pairs a representation method with a similarity metric that compares them to retrieve relevant documents. Polysemanticity in LLMs is a representational constraint for such systems, leaving the features of the relevant documents superpositioned with others that may not be relevant to the query. At the same time, cosine similarity in high dimensions of the embeddings dilutes the weight of components that decide nuanced relevance during retrieval. Interpretability research in LLMs has emphasized methods which recover monosemantic features from polysemantic representations. We hypothesize that such methods can solve the foundational issues in retrieval using LLM based embeddings. We introduce Monosemantic Retrieval (MR), where we learn per-feature retrieval weights over over monosemantic representations from Sparse Autoencoders and use them to index documents for retrieval. This enables matching the sparse features between a query and document instead of co

---

### [131] LOKI: Debate Network Safety via Local Kernels

**链接**: https://arxiv.org/abs/2612.28226
**作者**: Merijn Moody, Hak Hyun Kim, Hatem Elshatlawy, {\L}ukasz Karwacki
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent incidents, such as the Hugging Face incident, have illustrated the importance of mechanistic insight into the collective dynamics of LLM swarms and the safety of multi-agent LLM protocols. We consider an adversarial multi-agent debate setup and show that the dynamics of this system is well approximated by an interpretable local kernel that approximates an agent's decision based on four variables: the question, the agent's own answer, its number of neighbours and how many of them hold the adversary's answer. One important feature in which our measured kernels differ from standard opinion-dynamics models and from each other is \emph{dilution}: how much an agent's other neighbours weaken the adversary's pull. Calibrated on eight configurations, our kernel predicts adversarial capture on 52 held-out configurations with a mean error of $0.009$ for three open-weight 8B models, and it extends to larger groups, more adversaries and longer deliberations. We use the kernel to rank all 112

---

### [132] Let It Go: Reliable Online Evolution of System Policies with Humans Out of the Loop

**链接**: https://arxiv.org/abs/2612.28558
**作者**: Jiahao Zhou, Chengliang Lin, Mingkai Dong, Haibo Chen
**来源**: cs.OS cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can synthesize system policies that outperform expert designs, and shifting production workloads require evolving these policies continuously online. Yet LLM-generated code is unreliable and still requires human review before deployment, making humans the bottleneck. Under policy-mechanism separation, an isolated policy affects the system only through its returned decisions, reducing correctness to checking each decision against rules of the fixed mechanism rather than verifying ever-changing policy code. We present ELSA, a runtime for online LLM policy evolution with no human in the loop. ELSA checks every decision with a per-mechanism checker proved sufficient and necessary in Lean 4, isolates unrestricted policy code in a policy-tailored WebAssembly sandbox, and falls back to a default policy on any rejection or fault. Off the critical path, ELSA evolves policies on sampled traffic and switches online via LLM-generated state migration. Across CacheLib an

---

### [133] 0xClaw: Autonomous Open-ended Agents with Phase-aware Budget Allocation and Temporal Pressure

**链接**: https://arxiv.org/abs/2612.28107
**作者**: Yu Zhou, Xinyuan Dou, Yudong Cao, Junhao Song
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents handle structured coding tasks well, but open-ended projects are harder. A hackathon gives an agent an open goal, a hard deadline and several artifacts to deliver. The agent has to decide how to split its budget across phases and when to stop widening scope. Most agents do neither. 0xClaw is a multi-agent framework that splits a hackathon run into seven phases. Each phase hands a typed artifact to the next. The Budget Router is a small fine-tuned Qwen3.5-2B model. It reads the workspace state and predicts a per-phase control token for token budget, time, reasoning effort and repair rounds. The Deadline Framer turns each token, together with the cumulative execution log, into a plain deadline instruction given to the agent at the start of each phase. Our study covers 20 hackathon tasks, 10 baselines and more than 200 agent runs. 0xClaw matches Claude Code at the best pass@1 (1.00) and exceeds ARIS (0.95), the two strongest baselines. Against Claude Code, it a

---

### [134] KeySpec: Weight-Internalized Dual-Key Covert Channels in Open-Weight LLMs via Mid-Spectrum Coding and Attention Relay

**链接**: https://arxiv.org/abs/2612.28786
**作者**: FeiYu Wu, Xu Zheng, YiMing Dai, Zhuocheng Wang, Hui Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-bit LLM watermarking and linguistic steganography rely on sampler hooks that vanish when open-weight checkpoints ship as plain parameters. Prior weight-internalized methods embed zero-bit fingerprints or per-token vocabulary buckets that fail blind gating, hurt reasoning, break under edits, and trigger neural classifiers. We present KeySpec, a dual-key covert channel compiled into plain FP16/BF16 weights with zero hooks. KeySpec separates sender authorization ($\kappa_{\mathrm{tx}}$) from blind spectral decoding ($\kappa_{\mathrm{rx}}$), freezes middle-layer MLPs as a parameter-parsimonious partition, and trains rank-8 middle attention to relay Reed-Solomon-coded Hadamard symbols across 636 tokens under smooth entropy gating. With one frozen [BOS] proxy and no prompt access, KeySpec on Qwen2.5-7B reaches 87.3% gated 20-bit recovery (97.1% ZH, 65.2% EN; macro 81.2%; 0/250 FPR), matches short-answer base accuracy with a minor long-cover fluency drop ($\Delta_{\mathrm{fl}} = -0.150$

---

### [135] Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech

**链接**: https://arxiv.org/abs/2612.28911
**作者**: Project Alicization Team: Xiangxiang Ji, Chang Zeng, Xuan Shi, Junqing Ma, Chuanbo Hua, Xuehao Yang 等 (8 人)
**来源**: cs.SD cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent Client Protocol (ACP). On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest reported scores on interruption response (90.5%), disfluent tool pass@1 (72.0%), and live dialogue (4.212/5, official Gemini-2.5-Flash judge), with 0.589 s p50 first audio on answered turns. With thinking on, it scores 96.4% on Big-Bench Audio. Swapping in the DeepSeek API for one submitted trial averages 83.4% across domains on all 278 $\tau$-Voice v1 tasks. Offline, adding a Qwen3-Omni-30B-A3B-Instruct branch (ALICE-Omni) averages 74.3% across MMAU, MMAR, and MMSU and reaches 52.2% on AudioMC. ALICE Memory Fast runs on CPU with zero online LLM calls (26.5 ms p50), reaching 77.

---

### [136] Enhancing 3D Medical MLLM via Reverse Chain-of-Thought Reasoning

**链接**: https://arxiv.org/abs/2612.28370
**作者**: Weiwei Cao, Jianqin Liu, Shiyuan Ma, Wanxing Chang, Ruifeng Yuan, Bowen Shi 等 (8 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reasoning multimodal large language models (MLLMs) excel in general domains, but extending this success to 3D medical imaging remains challenging. Most existing medical MLLMs typically following a forward reasoning paradigm that progresses from image observations to sign detection and finally to disease identification. However, in 3D medical images where diagnostic-related signals are sparse and subtle, sign detection is often as difficult as recognizing disease semantics itself, forward reasoning yields only modest gains in diagnostic accuracy. This is further aggravated by 2D slice input-based medical MLLMs with inherently limited volumetric understanding. In this paper, we present MORSE, a knowledge-guided and hypothesis-driven reverse reasoning MLLM for 3D medical imaging that generates verifiable pathways and improves diagnostic performance. To provide the essential visual and linguistic grounding for reverse reasoning over 3D medical images, we first train a diagnosis-aware 3D vi

---

### [137] ADOPD: Calibrated Reference-Privileged On-Policy Distillation for MLLM-Based Industrial Anomaly Detection

**链接**: https://arxiv.org/abs/2608.09789
**作者**: Jingtai He, Shiyuan Meng, Wenchao Meng, Qinmin Yang
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [138] Mid-level visual statistics, not semantic embeddings, are the right target for EEG image retrieval

**链接**: https://arxiv.org/abs/2612.28299
**作者**: Jaime Delgado Saa, Graeme Moffat, Trent McConaghy
**来源**: cs.AI cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoding which image a person is viewing from their EEG is normally posed as aligning the neural response to the embedding of a pretrained vision model, almost always a semantic one such as CLIP. The encoder architecture has received considerable attention; the choice of alignment target, which determines what the encoder is asked to predict, has received much less. We compare ten image representations under a single pipeline in which the brain encoder, the data, the split, the objective and the evaluation are held fixed and only the representation varies. Across two datasets and thirty participants, recorded in different laboratories and with different equipment, representations of mid-level visual structure outperform semantic embeddings by a wide margin. The same pattern holds within one network, where only depth changes: successive stages of an ImageNet-trained ResNet50 improve up to the third and then collapse at the fourth and most semantic stage, which falls below every earlier 

---

### [139] NeuroEdge SoC: Characterizing Latency--Resource Trade-offs of HW/SW Partitioning in a CNN-Based EEG Seizure Detector

**链接**: https://arxiv.org/abs/2612.27976
**作者**: Sarthak Antal and Ayan Biswas
**来源**: cs.AR cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Continuous seizure detection needs one decision per second from multichannel EEG, so data movement and duty cycle matter as much as arithmetic throughput. We present NeuroEdge SoC, a MicroBlaze-based system on a Spartan-7 XC7S50 (Real Digital Urbana board) that runs a 17,814-parameter squeeze-and-excitation CNN on 18-channel EEG, and use it to characterize how the hardware/software (HW/SW) boundary trades latency against resources. Because the short-time Fourier transform is a strided convolution, one 16-lane shared convolution engine (SCE) in SystemVerilog serves both the spectral front end and the CNN. Four partitions (C0-C3) run on one bitstream at 100 MHz. On the board, the median decision latency falls from 1,218.0 ms (all software) to 540.8 ms (2.25x), with alarms identical to the software reference on all 448 decisions over four CHB-MIT recordings. Cycle-level attribution shows the SCE busy for only 2.97 ms per decision: AXI4-Lite programmed I/O (~57 CPU cycles per word) and the

---

### [140] Brain-Guided Personalized Calibration for EEG-to-Image Retrieval Beyond Encoder Adaptation

**链接**: https://arxiv.org/abs/2612.28754
**作者**: Kilichbek Haydarov, Xuhui Liu, Yuqian Fu, Yanchen Wang, Hernando Ombao, Ehsan Adeli 等 (7 人)
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG-to-image retrieval encoders generalise poorly to unseen subjects, which motivates calibrating the encoder to each new subject, the user, with labelled recordings or unlabelled test-time adaptation. We show that such calibration leaves a systematic retrieval bias, as the user's predictions remain concentrated on a small set of gallery images, known as hubs. These hubs are partly specific to the user and stable across recording sessions. The bias they cause persists after fine-tuning, and averaging more repeated EEG responses makes the errors more systematic. To address this residual bias, we introduce Brain-Guided Personalized Calibration (BrainPC), which takes a short unlabelled recording of the user, made before use, as the bank of an existing hubness correction. BrainPC estimates a penalty for each gallery image from the user's own responses, so that each query is then scored on its own, without updating the encoder. On THINGS-EEG2, BrainPC improves each of 13 EEG encoders, inclu

---

### [141] AdaRelate: Learning to Acquire Multiscale Evidence for EEG Emotion Recognition

**链接**: https://arxiv.org/abs/2612.28615
**作者**: Qilin Li, Bianna Chen, Zelin Song, Yulin Wang, Gao Huang
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Emotion-related EEG structure spans individual channels, geometry-defined regions, and relations between regions, yet the useful scale and target change with each recording. Existing static and sample-adaptive graphs generally instantiate a broad relational representation in one pass, before the value of its constituent computations is known. AdaRelate instead formulates recognition as reliability-anchored sequential hierarchical evidence acquisition. A training-fitted low-order anchor supplies initial class logits. A graph-constrained actor-critic then selects a REGION, CHANNEL, RELATION, or STOP action; only the selected shared expert is evaluated, and its evidence conditions the next decision. A strictly forward accumulator incorporates preceding windows within each trial. Matched single-window comparisons favour AdaRelate over instance-adaptive graphs on four datasets. At six expert calls, three-seed comparisons give gains of 0.54-0.71 percentage points over the strongest alternati

---

### [142] Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**链接**: https://arxiv.org/abs/2612.28320
**作者**: Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos
**来源**: cs.CL cs.LG q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorded during natural reading (ZuCo 2.0), and use sparse autoencoders (SAEs) to decompose the observed alignment while applying confound controls, permutation tests, held-out validation, and a language-free baseline. Three main findings emerge. First, a position-and-word-rate baseline (PWR), containing no linguistic information, predicts EEG at least as well as every model we evaluate. Second, the band with the strongest raw score, beta2 (r = 0.19), loses 76% of its score after confound control, indi

---

### [143] Gated multi-view prototype learning with an implicit graph representation for seizure onset zone localization

**链接**: https://arxiv.org/abs/2612.27307
**作者**: Ghazaleh Khodabandelou, Marius George Linguraru, Syed Muhammad Anwar
**来源**: cs.LG cs.AI
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Intracranial EEG recordings vary across patients and recording sites, making it difficult to identify which signal patterns support seizure onset zone localization. We present SMANet, a model that combines raw waveforms and Morlet time-frequency features to assign each recording window to four banks of eight learned prototypes. A signal-dependent gate weights the contribution of each bank. We show that these weighted affinities define a bipartite graph between windows and prototypes. The overlap between the gate weights bounds the similarity of two windows. The resulting window and channel kernels are positive semidefinite with rank at most 32, so channel similarities can be computed without constructing a full window similarity matrix. On an internal patient-disjoint split of Omni-iEEG, channel localization yielded an area under the receiver operating characteristic curve (AUROC) of 0.855 for SMANet and 0.740 for a raw waveform baseline. The corresponding areas under the precision-rec

---

### [144] Faster, lighter, better: compressed earth observation foundation models

**链接**: https://arxiv.org/abs/2612.28965
**作者**: Mengting Ai, Alice L. Fan, Xinrui He, Xinyu He, Sirui Chen, Yikun Han 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Earth observation foundation models (EOFMs) support diverse geospatial tasks, but adapting and deploying them could be computationally expensive. We introduce NewOrder, a framework for structured pruning of EOFMs before full downstream fine-tuning. Structural importance can change as the pretrained encoder and a newly initialized decoder learn together, while heterogeneous EO data make importance estimates sensitive to the calibration inputs. NewOrder addresses these challenges by combining output-sensitive scoring, progressive pruning, and representative calibration. Across four encoders and four tasks, three-seed evaluation at approximately 50% encoder compression gives the best mean performance among the compared pruning methods in 14 of 16 settings and exceeds the dense mean in 8. Accuracy gains are task-dependent: task averages improve on HLS and DFC2020, remain close on MMEarth, and decrease on Five-Billion-Pixels. Additionally, full efficiency profiling shows up to 1.73x inferen

---

### [145] Scale-Invariant Training for Time Series Foundation Models

**链接**: https://arxiv.org/abs/2610.07324
**作者**: Ignacy Stepka, Willa Potosnak, Kin G. Olivares, Artur Dubrawski
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [146] Training-Free Label Ranking with Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.27505
**作者**: Goran Ore\v{s}ki
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Label ranking predicts, for each instance, a ranking of a fixed set of labels. Its methods have been refined for more than fifteen years on a standard benchmark, from pairwise decomposition and instance-based learning to forests, boosting and ensembles of distance-based trees. We show that a tabular foundation model, TabPFN, used without any training or tuning as the base learner of the two classic reductions, pairwise comparison and label-wise regression, ranks ahead of these methods. Compared with the published results under their own protocol, it achieves the best average rank in all four Friedman tests of our study, with complete training rankings and with 30% and 60% of the training labels removed, and it is significantly better than every method reported on all 21 datasets of the benchmark. In the same reduction, its advantage over gradient boosting grows as supervision becomes sparser, from 0.026 in Kendall's tau with complete rankings to 0.048 with 60% of the labels removed, an

---

### [147] Toward Wireless Foundation Models: Architecture, Training Pipeline, and Case Study

**链接**: https://arxiv.org/abs/2612.27269
**作者**: Feibo Jiang, Chaofan Shen, Li Dong, Kezhi Wang, Cunhua Pan, Xianbin Wang 等 (7 人)
**来源**: cs.NI cs.IT cs.LG math.IT
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Driven by the intelligentization of 6G networks, Wireless Foundation Models (WFMs) have become a new paradigm of future networks by establishing unified representations for heterogeneous communication and sensing data, while supporting multimodal inputs, multi-task learning, and cross-scenario generalization. However, the development of WFMs still faces three key challenges: data modality heterogeneity, diverse task modeling, and cross-scenario adaptation. To address these challenges, this paper proposes a design framework for WFMs. First, a collaborative data engine integrating real-world and synthetic data is constructed, where multi-source heterogeneous data are uniformly preprocessed in terms of data consistency, quality control, and metadata organization. Second, multimodal encoders and fusion modules are designed to map multimodal inputs into a unified shared representation space, thereby enabling cross-modal information interaction. Furthermore, a shared backbone network with mu

---

### [148] The Supervision Ladder for Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.28081
**作者**: Tobias Maringgele
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Simulators that generate pretraining tables for tabular foundation models can supervise with probabilities that average over hidden variables, such as latent features or the mechanism that generated the table, instead of hard labels. We organize these targets into a supervision ladder, from the hard label to the posterior predictive distribution, and show how to climb it with few samples by reusing the simulator's own draw. Because training averages gradients over many query rows, a target that is less noisy for every row can still make the averaged gradient noisier. This cannot happen when every row's target keeps the full model input and averages over the same simulator variables, but rowwise posterior predictive targets can raise the variance by up to a factor $(q+1)^2/(4q)$ for $q$ queries. On a discrete prior, richer targets cut the updates needed by up to $5.9\times$ before accounting for their cost. Yet on 1,000-row tables a rowwise target reduced per-query gradient variance by 

---

### [149] On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs

**链接**: https://arxiv.org/abs/2612.28663
**作者**: Elia Cereda and Daniele Palossi
**来源**: cs.CV cs.RO cs.SY eess.SY
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Small vision models running on the sub-100 mW microcontroller units (MCUs) of gram-scale robots generalize poorly, so their accuracy often drops under domain shift. On-device fine-tuning can mitigate domain shift, but requires a supervisory signal during the in-field mission. We propose on-device knowledge distillation, where a 23.77 M-param DINOv3 vision transformer (ViT) teacher, running at 1.07 Hz, generates pseudo-labels to fine-tune a 98 k-param convolutional neural network student, running at 140.6 Hz, both on the same ultra-low-power GWT GAP9 MCU. We quantize DINOv3 to INT8 with per-token scaling (97% cosine similarity to FP32) and extend GAP9's deployment tools for student training. On the real-world PencilNet gate detection dataset for drone racing, distillation improves the student by 11.64 percentage points on average (joint accuracy 46.21% to 57.85%), on par with ground-truth fine-tuning (58.14%), for an on-device cost of 29.8 min and 148.27 J.

---

### [150] Assessing Cross-Cohort Generalization of Medical Foundation Models for MRI-based Alzheimer's Disease Classification

**链接**: https://arxiv.org/abs/2612.28298
**作者**: Kaouther Mouheb, Gennady V. Roshchupkin, Racha Badreddine, Myrthe F. van Haaften, Wenjie Kang, Stefan Klein 等 (8 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models (FMs) are trained to learn generalizable features that can be adapted to downstream tasks with limited labeled data. However, their features may encode cohort-specific information that could bias downstream classifiers toward the cohort used for adaptation. We investigated whether the separability of the adaptation and target cohorts in the FM feature space is associated with cross-cohort performance in Alzheimer's disease (AD) classification. We used 3095 T1-weighted MRI scans from six dementia cohorts, and six medical FMs (SAM-Med3D, BrainIAC, 3DINO, Medical-SAM2, Curia-2 and nnFoundation). Cohort separability was quantified as the area under the ROC curve (AUC) of a linear probe distinguishing the participants of two cohorts. Generalization was quantified as the AUC of a linear probe classifying AD versus cognitively normal (CN) participants, adapted on one cohort and tested on the others. A linear mixed-effects model was used to quantify the relationship between c

---

### [151] Privacy-Preserving Token Adaptation for Geometric Foundation Models

**链接**: https://arxiv.org/abs/2612.28099
**作者**: Yunpeng Zhou, Hsin-Ying Lee, Meng Tang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geometric foundation models are emerging models that infer 3D geometry from images and have many applications. For example, augmented and virtual reality systems rely on camera pose and scene reconstruction to place virtual content. In cloud-based visual localization, devices such as AI glass send encoder tokens to a server for cross-view aggregation and inference. To our knowledge, we give the first systematic study that source-image appearance can be reconstructed via e.g., CNN-based and diffusion-based attacks from per-image tokens and cross-view tokens for multiple foundation models. We propose simple yet effective token adaptation consisting of latent-space token quantization and alignment to decouple geometry from appearance for each image independently before cross-view attention. In stage 1, we learn latent-space token quantization using geometric supervision and an adversarial objective that deteriorates image reconstruction in inversion attack. In stage 2, we fix latent-space

---

### [152] GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck

**链接**: https://arxiv.org/abs/2612.28435
**作者**: Junhua Shi, Qingyun Sun, Haonan Yuan, Jianxin Li
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications. Information Bottleneck (IB) is naturally suited to unlearning: suppressing information specific to the forget set as irrelevant while preserving information relevant to the retain set. Motivated by this, we propose GFM-UIB, a framework for Graph Foundation Model Unlearning via Information Bottleneck. We propose an unlearning information bottleneck objective, which characterizes the trade-off between forgetting and utility preservation. To formalize forgetting, GFM-UIB minimizes the mutual information between the deleted data and the model representations, and constructs a contrastive proxy objective to provably control this mutual information, thereby providing a guarantee for reducing residual information leakage. To preserve utility, we retain the mutual information between the representations and the remaining dat

---

### [153] What Do Foundation Models Know About Physics?

**链接**: https://arxiv.org/abs/2612.08881
**作者**: Meng Wang, Mingyang Bao, Jason Li, Shengqiong Wu, Hao Fei
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [154] The Evolution of Foundation Models for Power Systems: From Cross-Domain Foundation Models to Grid-Native Intelligence

**链接**: https://arxiv.org/abs/2612.28845
**作者**: Saleh Sadeghi Gougheri, Wei Sun
**来源**: cs.LG cs.AI cs.SY eess.SY
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models (FMs) introduce a paradigm shift from task-specific learning toward reusable representations that can be adapted across tasks, domains, and operating conditions. This survey provides a comprehensive review of the evolution of FMs from cross-domain learning to grid-native intelligence. The first part establishes the technical foundations of modern FMs, covering input representations, embeddings, backbone architectures, pretraining, fine-tuning, and inference-time adaptation. The second part examines their application and specialization in power systems, organizing power- and energy-domain studies into five categories: general language and multimodal FMs, general time-series FMs, energy-domain FMs, grid foundation models, and FM-enabled systems. The reviewed models are analyzed in terms of their architectures, data representations, training strategies, capabilities, and limitations. Drawing on 183 references, including 68 FM-related studies in power and energy systems, 

---

### [155] Bridging Temporal Priors and Spatial Dependencies for Urban Computing: Graph Adaptation of Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.27840
**作者**: Jinghong Xu, Shengdong Du, Xiuwen Yi, Jie Hu, Yan Yang, Junbo Zhang 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In urban computing, recent spatio-temporal foundation models (STFMs) have demonstrated strong transferability and forecasting capabilities in both zero-shot and few-shot settings. However, these models typically require large-scale spatio-temporal pre-training and substantial computational resources. Moreover, spatial dependencies are often highly domain-specific, making it difficult for a pre-trained spatio-temporal backbone to generalize across heterogeneous spatial structures. To address these limitations, we propose Graft, a framework that integrates lightweight graph adaptation into frozen time-series foundation models (TSFMs), extending them to downstream spatio-temporal forecasting without modifying the foundation backbone. Specifically, Graft extracts latent forecast tokens from the frozen TSFM while constructing temporally aligned relational graph tokens from historical observations, node attributes, and target-domain graph structures. The graph tokens are projected into the f

---

### [156] IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR

**链接**: https://arxiv.org/abs/2612.28180
**作者**: Bertram Taetz and Janki Dodiya and Armin Grasnick and Gabriele Bleser-Taetz
**来源**: cs.RO cs.AI cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization. Building on an initial XR motion-agent architecture and offline prototype, IMA-XR generalizes the system perspective by integrating multimodal capture, scene-aware reasoning, motion-language processing, hybrid modular memory, and embodied execution in a closed interaction loop. It outlines a continual-learning design that combines retrieval-based in-context adaptation with parameter-efficient in-weight learning, and discusses proactive clarification and contact-aware physical interaction as architectural capabilities. Four application scenarios, sign-language assistance, humanoid robotics and assembly, industrial er

---

### [157] CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion

**链接**: https://arxiv.org/abs/2612.29373
**作者**: Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman, Yuyi Chen, Xiaodong Wu, Kan Liu 等 (7 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation model trained using a novel self-supervised paradigm that decouples spatial and temporal representation learning into separate stages. We pretrained CARDIO on 536K echocardiograms from 15K patients without diagnostic labels or text reports and evaluated it across seven downstream tasks. CARDIO outperformed existing echocardiography foundation models pretrained on substantially larger datasets with weak supervision. On two clinically challenging diagnoses, differentiating acute myocardial infarction (AMI) from takotsu

---

### [158] Juno: a Volumetric Foundation Model for Breast MRI

**链接**: https://arxiv.org/abs/2612.29117
**作者**: Vivien van Veldhuizen, Tim Veenboer, Eric Marcus, George Yiasemis, Luuk Balkenende, Ritse M. Mann 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Breast MRI is a multi-sequence, volumetric modality for breast cancer screening, diagnosis and treatment monitoring, yet deep learning models in this domain remain limited by scarce expert annotations and single-task specialization. Existing medical imaging foundation models are trained on radiology broadly and include little or no breast MRI. No benchmark exists for evaluating such models on breast MRI tasks. We introduce Juno, a volumetric vision transformer pretrained with DINOv2-style self-supervision on 27,732 unlabeled breast MRI examinations from 11,260 patients. We evaluate the frozen representations in a unified benchmark of five datasets covering tumor, breast and fibroglandular tissue segmentation, global image attributes, lesion classification and molecular subtype prediction, and compare Juno with released general radiology and breast MRI encoders. Juno-3D-B achieves the highest mean Dice across the three primary frozen-feature segmentation tasks. Its 3D configuration exce

---

### [159] Operationalizing a Geospatial Foundation Model: Principles, Framework, Readiness Profile, Failure Modes, and Future Directions

**链接**: https://arxiv.org/abs/2612.28957
**作者**: Rajat Shinde, Venkatesh Kolluru, Abdelhak Marouane, Caden Helbling, Deepak Shah, Othneil Drew 等 (10 人)
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geospatial foundation models (GeoFMs) are entering operational Earth observation (EO) pipelines for disaster response, agricultural monitoring, and environmental accounting. Although benchmark performance has improved, the conditions under which a deployed pipeline behaves predictably at scale remain poorly characterized. We argue that the operational behavior of a deployed GeoFM is predominantly shaped by the system surrounding the model, i.e., preprocessing protocols, reference products, post-processing steps that assemble chunked inferences into final geospatial products, serving infrastructure, and governance interfaces, and only secondarily by the foundation model in isolation. Yet, no existing evaluation practice systematically examines this scaffold. This article addresses that gap through three methodological contributions and a released implementation. First, we propose a systems framework that decomposes a deployed GeoFM pipeline into three pillars (data, model, deployment) a

---

### [160] ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation

**链接**: https://arxiv.org/abs/2612.27334
**作者**: Naman Shah, Yejin Kim, Rohun Tripathi, Sumeet Batra, Xinyu Zhang, Tobias J\"ulg 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evidence on how well robot foundation models generalize, or why they fail, is often inconclusive. Real-world evaluations rarely vary camera viewpoints, object layouts, or task structure independently, and the training data of most large robot models is not available for auditing. Simulation benchmarks are reproducible, but they rarely provide large-scale training data or control over how that data is generated. This paper presents ToyBlocks, a simulation framework for contact-rich and non-prehensile manipulation of semantically annotated blocks, in which one symbolic task specification drives data generation, policy training, and evaluation. ToyBlocks generates verified long-horizon demonstrations without teleoperation by sequencing motion-planned and reinforcement-learned skills with a task and skill planner across hundreds of parallel environments, trains hierarchical and end-to-end policies on the resulting data, and evaluates them with predicate-based measures of success and partia

---

### [161] Few-Shot Transductive Retrieval for Robust MRI Quality Checks

**链接**: https://arxiv.org/abs/2612.28566
**作者**: Krisztian Koos, Iman Zare Estakhraji, Istvan Megyeri, Eszter Katalin Kiss, Noel Dsouza, L\'aszl\'o Rusk\'o 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliable MRI quality control (QC) is critical for deploying medical vision models, yet existing approaches, ranging from no-reference image quality scoring to supervised sequence-type classification, show limited robustness under distribution shift and rely heavily on metadata consistency. We revisit MRI QC through the lens of foundation models and the few-shot paradigm. Using an in-domain pretrained model we compare conventional inductive classifiers (MLP probes trained on more than 200k in-domain pseudo-labeled images) with a transductive, image-to-image retrieval framework that requires only a small number of labeled samples from the target distribution. We further extend the evaluation to public pretrained models (VISTA3D, BiomedParse) and validate cross-model generalization on both a large private multi-site dataset and the public PI-CAI prostate MRI dataset. Our experiments show that few-shot retrieval yields substantial gains on out-of-distribution data, achieving up to 98% P@1 

---

### [162] PanoViT: Applying Spherical Geometry to Vision Transformers for Efficient 360{\deg} Panoramic Understanding

**链接**: https://arxiv.org/abs/2612.27824
**作者**: Eunji Chon, Inpyo Song, Jangwon Lee
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite the strong generalizability of vision foundation models, they struggle to achieve comparable performance on panoramic images due to spatial distortion and horizontal boundary discontinuity. Existing methods attempt to mitigate distortion by replacing conventional square patches with tangent patches. However, they retain the original patch locations and strides, resulting in severe oversampling near the poles. This leads to computational redundancy and conflicts with the non-overlapping patch sampling used in Vision Transformers. To address these limitations, we propose PanoViT, which adjusts tangent patch sampling to reduce overlap from 81.5% to 1.3%. We further introduce a 3D RoPE that incorporates continuous spherical geometry into positional encoding while adapting to varying input resolutions. Experiments on panoramic depth estimation and semantic segmentation demonstrate that PanoViT outperforms directly finetuned vision foundation models and achieves competitive performan

---

### [163] Seeing Around Occlusions: Steering Video Diffusion with Geometric Anchors for Training-Free Stereo Video Synthesis

**链接**: https://arxiv.org/abs/2612.28176
**作者**: Yu Jiang, Xiaoyan Li, Chaofeng Chen
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite the remarkable success of video diffusion models in high-fidelity generation, synthesizing stereo video remains challenging due to the demand of cross-view consistency. Existing methods struggle with structural distortions from naive warping or require computationally prohibitive fine-tuning of video foundation models. In this paper, we present Geometry-guided Stereo Video Synthesis (GeoSVS), a novel, training-free framework that elegantly synergizes explicit geometric constraints with the robust implicit priors of pre-trained video diffusion models. To overcome the limitations of standard 3D warping, our framework introduces two core innovations. First, Cross-Frame Geometry-Guided Sampling (CFGS) accurately reconstructs disoccluded areas by aggregating reliable pixels across frames, providing a physically grounded geometric reference. Second, an Intra-Step Latent Refinement stage employs Dual-Path Latent Alignment (DLA) to seamlessly harmonize these structural anchors with the

---

### [164] Forecasting a Gannon: Does a Time-Series Foundation Model Know a Superstorm When It Sees One?

**链接**: https://arxiv.org/abs/2612.28912
**作者**: Jayabrata Bhaduri
**来源**: cs.LG physics.space-ph
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models are used zero-shot on many kinds of data, but it is unclear whether their forecast scenarios are useful for rare, extreme geophysical events. We test TimesFM 3.0, with TimesFM 2.5 as a secondary arm, on hourly Dst, the ring-current index used to define geomagnetic storms. Given the first 13 hours after the onset of a severe storm and 512 hours of context, each model generated 1,000 scenario paths for the next 168 hours (the recovery phase) by one-step ancestral sampling from its decile forecasts. We compared them with a mean-reverting jump-diffusion and a historical-analog bootstrap, using a 0-dimensional persistence fingerprint (P1), coverage of the observed series by the 5-95% band (P2) and a comparison against both baselines (P3). The primary event was the May 2024 Gannon storm; three storms tested robustness, and two storms from 2025-2026 were reported separately. Protocol, thresholds and code were hashed before any forecast was generated, and 32 seale

---

### [165] MolToken: Scaling a Molecular Foundation Model with Unified Graph Tokenization across Chemical and Biological Space

**链接**: https://arxiv.org/abs/2612.28622
**作者**: Shanyuan Cui, Zeyuan Guo, Enmao Diao, Xinhao Song, Chunchen Wang, Li Sun 等 (8 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A central goal of molecular foundation modeling is to jointly model chemical and biological space. However, existing molecular foundation models often retain class-specific representations and encoding schemes even in joint modeling, while scaling behavior under a unified chemical representation remains underexplored. We introduce MolToken, a molecular foundation model with unified graph tokenization across chemical and biological space. MolToken maps small molecules, peptides, proteins, DNA, and RNA into a unified atom-level graph space. Strictly reversible Frequency Dual Depth First Search (FDDFS) serialization and Byte Pair Encoding (BPE) yield a unified vocabulary for joint pre-training with a single autoregressive Transformer. BPE reduces the total length of FDDFS sequences by a factor of approximately 71.8, making atom-level modeling more tractable. We systematically compare joint and single-domain pre-training across model sizes and data scales. Within the evaluated range, compu

---

### [166] Towards a Universal Optical Foundation Model for Earth Observation

**链接**: https://arxiv.org/abs/2612.28858
**作者**: Xuyang Li and Danfeng Hong and Chenyu Li and Jocelyn Chanussot
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Optical remote sensing foundation models are expected to serve as reusable backbones across diverse sensors and spatial resolutions, yet most remain tied to a fixed channel layout and tokenization scale. Transferring them to heterogeneous optical imagery typically requires channel dropping, input-layer reinitialization, or separate model variants. To address this interface-level bottleneck, we propose Any-Optical-Model (AOM), a unified foundation model designed for joint spectral--scale compatibility. \rev{AOM introduces a spectrum-independent tokenizer that applies shared single-band patch projection with explicit band-identity encoding, enabling a single backbone to accept arbitrary band subsets without architectural modification. To support varying resolutions and compute budgets, AOM employs multi-scale adaptive patch embedding to adapt a bank of pretrained patch kernels to target patch sizes via pseudoinverse kernel resizing.} During pretraining, AOM couples channel-wise masked re

---

### [167] Multivariate ScoringBench: Benchmarking Multivariate Joint Distributional Regression

**链接**: https://arxiv.org/abs/2612.28489
**作者**: Jonas Landsgesell, Pascal Knoll, Tizian Wenzel, Mathias Niepert
**来源**: stat.ML cs.LG stat.ME
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) such as TabPFN and TabICL give strong univariate probabilistic predictions. Many applications, however, depend on the joint distribution of several targets: the risk that two rivers flood together, or that several assets lose value at once. Predicting each target separately ignores this dependence. Benchmarks that score each target with a univariate scoring rule, such as the continuous ranked probability score (CRPS), cannot detect it, because any forecast with correct marginals attains the optimal expected score. We introduce Multivariate ScoringBench, a benchmark of real-world multi-target tabular datasets, each screened for conditional dependence between its targets. It scores joint forecasts with the Energy, Variogram, and Dawid-Sebastiani Scores and the conditional CRPS. No released TFM natively predicts a joint distribution, so we provide two wrappers that turn any univariate model into a joint sampler: copula sampling and permutation-ensembled au

---

### [168] AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction

**链接**: https://arxiv.org/abs/2612.29152
**作者**: Zirui Zhang, Litao Liu, Zilin Yuan, Jingjin Yu, Lijun Yu, Chengzhi Mao
**来源**: cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Next-token prediction gives language models a simple interface for both understanding and generation. Extending this idea to continuous signals such as images and robot actions is challenging because these signals are continuous vectors rather than discrete tokens. We introduce AutoFlow, a framework for next-vector prediction in autoregressive foundation models. Our key idea is to equip a language model with a conditional normalizing flow head that predicts the next continuous vector while leaving the autoregressive backbone unchanged. We find that this simple formulation better connects generation and understanding than diffusion-based alternatives: models trained for image generation transfer more effectively to visual understanding, while also supporting interleaved image-text reasoning and robot action prediction. AutoFlow further generates continuous outputs in a single forward evaluation and provides their likelihood directly. Our results suggest that next-vector prediction via A

---

### [169] Street to Earth: Image Geo-localization with Earth Embedding Fields

**链接**: https://arxiv.org/abs/2612.28734
**作者**: Zichao Zeng, Junyuan Liu, Xinglei Wang, Yitai Cheng, Konstantin Klemmer, Tao Cheng 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Image geo-localization is commonly formulated as retrieval against geo-referenced ground-level images, aerial imagery, or rendered maps. However, such reference galleries can be costly to collect, store, update, and scale to dense geographic coverage. Recent Earth observation foundation models offer a simpler reference source: broadly available satellite observations are transformed into location-indexed, compact, precomputed embedding fields which are easy to update and rich in natural and built-environment semantics. We formulate Street-view to Earth-embedding Geo-Localization (S2EGL), a task setting that localizes street-view images against dense Earth embedding fields. To support systematic evaluation, we align multi-city street-view data with several Earth embedding sources and design approaches for both labeled-gallery retrieval and dense city-scale search. We further benchmark combinations of visual foundation models and Earth embeddings under a unified cross-representation alig

---
