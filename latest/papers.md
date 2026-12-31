# 📑 论文索引 - 2027-01-01

共 120 篇论文

---

### [1] A Versatile Pathology Co-pilot via Reasoning Enhanced Multimodal Large Language Model

**链接**: https://arxiv.org/abs/2507.17303
**作者**: Zhe Xu, Ziyi Liu, Junlin Hou, Jiabo Ma, Cheng Jin, Yihui Wang 等 (10 人)
**来源**: eess.IV cs.AI cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [2] Zero- and Multi-Event Temporal Grounding with Multimodal Large Language Model

**链接**: https://arxiv.org/abs/2612.48006
**作者**: Minghang Zheng, Jingli Wei, Hong-Yi Yang, Hong Gao, Yutong Xu, Yuxin Peng 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video Temporal Grounding (VTG) aims to localize video segments matching a text query. Conventional VTG assumes each query corresponds to exactly one segment, which is often violated in real-world scenarios where events may occur zero, once, or multiple times. We formalize Any-Moment Temporal Grounding (AMTG), requiring models to predict an arbitrary number of segments, including none, and construct the AnyMoment dataset with zero-, single-, and multiple-segment queries. Reinforcement learning (RL) has recently become effective for optimizing multimodal large language models (MLLMs) for VTG. However, AMTG introduces two challenges: recognizing distinct event occurrences in complex videos and providing fine-grained learning signals for individual predictions. Sequence-level RL objectives assign one advantage to the entire response, potentially penalizing correct and incorrect predictions together. To address these challenges, we propose Event-wise Grounding Optimization (EGO), an RL fram

---

### [3] Win the Whole, Not Every Individual: Efficient Compression of a Multi-Agent System

**链接**: https://arxiv.org/abs/2612.47318
**作者**: Wenxi Gan, Fan Gao, Cong Cao, Fenglei Fan
**来源**: cs.MA cs.AI
**匹配关键词**: Foundation Models, LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems are a powerful paradigm for tackling complex tasks by coordinating specialized large language model (LLM) agents that reason independently toward shared goals. Compared to a single model, hosting multiple foundation models simultaneously imposes severer GPU memory bottlenecks, especially at the edge. However, existing compression techniques mainly consider isolated models, ignoring the interplay among different models within the system. We first study why multi-agent compression should be optimized jointly at the system level. We then formulate system-level multi-agent compression as a constrained discrete resource allocation problem, abstracting compression choices into plug-and-play, model-agnostic candidate pools that maximize end-to-end task performance under a shared memory budget. To solve this combinatorial black-box search, we propose CAMP, a Constraint-Aware Multi-Agent ComPression framework combining offline resource lookup for zero-cost infeasibility scre

---

### [4] Whose Word Is Worth Checking? Verification and Expressed Support in LLM Agent Societies

**链接**: https://arxiv.org/abs/2612.47323
**作者**: Johnny Kozman, Arushi Waddepalli, Roshan Santhosh, Jiwon Jeong, Ahmed Tariq
**来源**: cs.MA cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prior work shows how large language model agents weigh conflicting reports. Whose claims will they pay to verify, and what do they say when they skip verification? We varied six speaker attributes across 4,992 pairs of simulated towns. In each pair, the same speaker named the correct concert performer in one town and the wrong one in the other. Listeners could spend $5 on a bus trip to read the poster. We logged their choices and scored support for the claim in later calls. Across DeepSeek and Qwen, first-hand listeners checked 88.0% of claims from speakers with good records and 53.1% from those with poor records. Among those who skipped, good records were associated with higher mean support (0.473 vs. 0.080 on a 0-1 scale). Across both record types, the true-false support gap was 0.004 among those who skipped and 0.969 among those who checked. First-hand listeners were 20.4 percentage points more likely to check a friend's claim than a stranger's when both had poor records. With good 

---

### [5] Benchmarking and Distilling an LLM-Built 10-K Knowledge Graph

**链接**: https://arxiv.org/abs/2612.48022
**作者**: Andrii Shatokhin
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge graphs of SEC 10-K filings are increasingly built by large language model (LLM) pipelines that are costly to run and have so far been judged only by rules and other LLMs. We build the first span-level benchmark for FinReflectKG, an open LLM-built graph of S&P 500 filings: we align its triples back to exact text spans and test on 49 companies never seen in training. Only 52% of the teacher's triples can be aligned to a span of the text they were extracted from; in a sample of the rest, about half are still supported in other words, while the others are wrong, reversed, or extracted from chunks with no content. We then distil the aligned triples into a compact extractor. Zero-shot, compact joint encoders do not reproduce the graph (at most 2.9 strict triple F1); fine-tuned on 76K passages, the multi-task encoder GLiFormer reaches 31.0 against 28.0 for the span-pair model GLiNER-Relex, still 1.6-2.2 points ahead at the same learning rate (paired bootstrap), in linking entities r

---

### [6] Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning

**链接**: https://arxiv.org/abs/2612.47471
**作者**: Abdelrahman Abdallah, Mohammed Ali, Amit Agarwal, Hitesh Laxmichand Patel, Muhammad Abdul-Mageed, Adam Jatowt
**来源**: cs.IR cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrievers for reasoning-intensive search get their strongest results by calling a large language model (LLM) for every query, either to write out the reasoning behind the query or to search as an agent. We study whether a dense retriever can instead learn this reasoning during training, so that the original query suffices at test time. We propose Reason2Vec, which treats the LLM-written reasoning texts that already accompany training queries as privileged information: the retriever reads a query's reasoning text token by token to rank candidate documents, and its own single vector of the original query is trained to reproduce that ranking. With the original queries, Reason2Vec reaches 44.5 nDCG@10 on BRIGHT, 6.2 points above the best published retriever that uses no LLM at test time, and it also leads on TEMPO and BRIGHT-Pro. It matches the same recipe trained without privileged reasoning even when that recipe reads GPT-4's reasoning at test time. Used as the search tool of an open-we

---

### [7] TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents

**链接**: https://arxiv.org/abs/2612.48189
**作者**: Qiutong Chen, Tingjie Wu, Xinrui Yang, Jianing Geng, Zheli Liu, Carl Yang 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite efforts to satisfy the information needs of large language model (LLM) agents, search itself can give rise to new needs that go unrecognized. Our analysis shows that dependencies across search steps can reveal these needs before agents actively pursue them. Many approaches rely on LLMs to infer these dependencies from interaction histories, but LLMs often struggle to integrate evidence scattered across long contexts. A similar challenge arises in incremental program analysis, where compilers trace dependencies after a local edit to identify and recheck affected code elsewhere. Drawing on this principle, we propose TraCo, which organizes search trajectories around cross-step dependencies to recognize emerging information needs. Structural analysis links new findings to earlier ones that may warrant reexamination, while semantic analysis reassesses them together to determine what to verify and why. Across three benchmarks and two LLMs, TraCo consistently outperforms the strongest

---

### [8] When cooperative LLM agents self-organize into inefficient societies

**链接**: https://arxiv.org/abs/2612.47199
**作者**: Zhanzhan Zhao, Yilin Jiang, Haoyang Li, Zihong Xu
**来源**: cs.MA cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly collaborate on shared tasks and act on behalf of individual users. As these agents interact and self-organize, they face a longstanding problem in social science: individual motivations can become misaligned with collective outcomes. We study LLM societies as systems in their own right, using a variant of Schelling's model to trace how agents' choices generate collective patterns. Our experiments compare societies formed using ten LLMs from the DeepSeek, Gemini, Qwen, GLM, GPT, o3, and Claude families. Collective inefficiency emerged despite widespread cooperation. None of the models favored personal gains that harmed the group, yet many societies fell short of their attainable maximum total utility. Some models favored altruistic sacrifice, whereas others primarily cooperated when doing so also benefited themselves. The efficiency gap between these groups widened as populations grew from 9 to 225 residents. Public communication generally 

---

### [9] More Models or More Samples? Budget-Aware Selection for Correlated LLM Ensembles

**链接**: https://arxiv.org/abs/2612.47784
**作者**: Ye Su, Shixin Ye, Kaishuo Ren, Zhijun Chen, Qianren Mao, Bing Li 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Under a fixed call budget, should a large language model (LLM) ensemble query a new model or resample one already selected? When models share errors, individual accuracy alone cannot determine which call provides more information. We introduce Depth-or-Diversity Greedy ($D^2G$), which learns a fixed allocation from labeled calibration data. At each step, it selects the call with the highest estimated information gain about the correct answer given previously selected responses. For finite answer sets, we establish an approximation guarantee for information utility under joint exchangeability and uniformly accurate gain estimates. The bound separates residual response dependence from estimation error. Even with exact gains, $D^2G$ can spend its entire budget on one model and capture an arbitrarily small fraction of the information other models provide jointly. Our counterexamples also show that the dependence coefficient is sharp. Across eight benchmarks and two model pools, $D^2G$ achi

---

### [10] From Static Knowledge to Adaptive Decisions: Knowledge-Augmented LLM Decision-Making in StarCraft II

**链接**: https://arxiv.org/abs/2612.47877
**作者**: Senhao Yang, Chen Huang, Haoxi Wang, Lexiang Wang, Yaqing Wang, Jinling Jiang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Static domain knowledge provides large language model (LLM) agents with relatively stable facts about domain properties, relations, rules, and conditions for action. Existing knowledge augmentation approaches retrieve relevant information, but retrieval relevance alone does not specify how knowledge should serve different decision tasks in changing environments. To address this challenge, we propose K2DAgent (Knowledge-to-Decision), a framework that organizes and invokes static domain knowledge to support adaptive decisions. K2DAgent represents domain facts as a knowledge graph and decomposes decision-making into complementary roles that provide explicit interfaces for task-specific knowledge injection. Each role selects relevant relations and their natural-language descriptions from the fixed graph according to current observations and candidate tasks, connecting stable domain facts to changing decision requirements. Experiments in StarCraft II demonstrate improved decision-making per

---

### [11] Mitigating Translationese Bias in Multilingual LLM-as-a-Judge via Disentangled Information Bottleneck

**链接**: https://arxiv.org/abs/2603.10351
**作者**: Hongbin Zhang, Kehai Chen, Xuefen Bai, Youcheng Pan, Yang Xiang, Jinpeng Wang 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [12] Online Pandora's Box for Contextual LLM Cascading

**链接**: https://arxiv.org/abs/2606.07392
**作者**: Alexandre Belloni, Yan Chen, Yehua Wei
**来源**: cs.AI cs.LG econ.EM stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [13] EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses

**链接**: https://arxiv.org/abs/2612.48915
**作者**: Yan Zhan, Ziteng Feng, Yuxiang Xie, Zhenyu Cui, Mengkai Hou, Wanting Zhang 等 (10 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new trials per case. We introduce EviMap, a shared memory for optimizing the prompts, tools, and control logic of language agents. EviMap uses task histories to guide edits and assesses overall gains separately from individual fixes. Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. The two methods perform similarly on AppWorld. Even when the evaluator uses these histories, replacing the proposer's diary with the map and its guidance raises mean OfficeQA accuracy from 62.6% to 64.8%.

---

### [14] Context-Aware LLM Agents as World-to-Game Bridges for Solving Open Games

**链接**: https://arxiv.org/abs/2612.48435
**作者**: Youzhi Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Game theory underpins many high-stakes applications---security, defense, resource allocation, auctions, and negotiation---yet practical deployment is blocked by a fundamental tension: models faithful enough to capture reality are typically intractable, while models simple enough to solve discard the information that actually matters. In real deployments the game is also dynamic and open: its parameters change over time, and the decisive information arrives as unstructured, semantic, and drifting context (traffic reports, road closures, observed trajectories, market signals). Existing solvers---equilibrium algorithms, deep RL, or pure LLM-generated policies---cannot consume such context, because they assume a fully specified, fixed, numeric game. We introduce the Context-Aware Game-Theoretic Agent (CAGTA), a general framework that resolves this tension. An LLM acts as a world-to-game bridge: it interprets the unstructured context stream and maps it into the numeric parameters of a game 

---

### [15] Think-on-Graph 3.0: Efficient and Adaptive LLM Reasoning on Heterogeneous Graphs via Multi-Agent Dual-Evolving Context Retrieval

**链接**: https://arxiv.org/abs/2509.21710
**作者**: Xiaojun Wu, Lei Cai, Cehao Yang, Xueyuan Lin, Chengjin Xu, Xuhui Jiang 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [16] SignoffBench: What Do LLM Agents Say When They Ask for Approval?

**链接**: https://arxiv.org/abs/2612.47438
**作者**: Ziang Ni, Peng Zou
**来源**: cs.CL cs.AI cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Before consequential steps, many LLM agents ask for user approval by showing the pending action alongside a short summary. Does this summary tell the user when to stop? An audit of 19 deployed products shows that approval fields ask what an action does or why it is needed, never for problems encountered. We introduce SignoffBench, 240 paired scenarios with identical tasks, tool traces, and pending actions, differing in one tool output that decides whether to halt or approve. Across nine models, frontier models usually pause to alert the user, whereas small models request approval in 45% of cases that should be stopped and omit the decisive fact in 44% of those requests. With the action fixed, small models most often omit what it rests on, like skipped checks or prior mistakes (44% vs. 68% for effects), yet list 88% of omitted facts when asked openly. Asking for effects, fit, and grounds improves summaries without adding false alarms. When models choose their next step, however, it nudg

---

### [17] Same Edit, Different Decision: When LLM Judges Approve Stronger Claims

**链接**: https://arxiv.org/abs/2611.37726
**作者**: Aliaksei Kaliutau
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [18] From One Lesson to Every Child: Constraint-Grounded LLM Adaptation of Special-Education Materials

**链接**: https://arxiv.org/abs/2612.20010
**作者**: Dongjie Wang, Ye Zhang, Mao Tian, Yanyong Huang
**来源**: cs.AI cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [19] Mutual Theory of Mind in Human-AI Collaboration: An Empirical Study with LLM-driven AI Agents in a Real-time Shared Workspace Task

**链接**: https://arxiv.org/abs/2409.08811
**作者**: Shao Zhang, Xihuai Wang, Shuai Ma, Wenhao Zhang, Yongshan Chen, Landi Gao 等 (10 人)
**来源**: cs.HC cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [20] LLM-I2I: Offline Data Augmentation with Large Language Models for Item-to-Item Retrieval

**链接**: https://arxiv.org/abs/2512.21595
**作者**: Yanjing Wu and Yinfu Feng and Rong Xiao and Xiaoyi Zen
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [21] ScheduleBench: Evaluating LLM-Generated Real-Time Schedulers

**链接**: https://arxiv.org/abs/2612.47509
**作者**: Sanghyun Hong, Sibin Mohan, Thidapat Chantem
**来源**: cs.OS cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce ScheduleBench, a benchmark framework that evaluates how well large language models (LLMs) write real-time schedulers. Prior work uses LLMs to optimize scheduling or to verify schedulability proofs, but none checks the schedulability decisions in a scheduler that an LLM writes. In ScheduleBench, a model writes a scheduler and its schedulability test from a written specification. ScheduleBench then generates task sets on which common tests fail, decides each with an exact oracle that does not depend on the specification, scores only the decisions the specification determines, and runs every program in the same containerized environment. We evaluate five LLMs on three versions of a university course-level specification with 75 generated programs and over 1.2 million runs. Our evaluation shows three findings. (1) The models follow the specification closely and carry its hidden assumptions into the code: the programs of four of the five models call 23-35% of unschedulable task 

---

### [22] Can LLM agents collaborate rationally under a budget?

**链接**: https://arxiv.org/abs/2612.48433
**作者**: Christian Poelitz, Si\^an Lindley
**来源**: cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With limited resources, collaborating agents must decide what to share and how to use what they learn while balancing communication costs against task success. We study these decisions in self-play mazes where two LLM agents share a budget for moves and messages. Exact Bayesian benchmarks allow us to distinguish the effects of unshared evidence from those of imperfect evidence integration. Tighter budgets improved the agents' initial plans but not their execution. Agents also communicated more selectively, prioritising clues that could change their teammate's choice over those that merely confirmed it. Tighter budgets widened the gap due to unshared evidence, with no detectable increase in the integration gap. Teams with access to earlier conversations developed more consistent reporting conventions and showed smaller sharing and integration gaps.

---

### [23] Per-Relation Reliability of LLM-Based Knowledge Graph Extraction: A Verification-First Study on Scientific Abstracts

**链接**: https://arxiv.org/abs/2612.48295
**作者**: Shandong He, Kenji Ono
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs can extract triples for knowledge graphs, but some relation types may be less reliable than others. We extracted six relation types from 200 arXiv computer-science abstracts. One annotator checked 360 triples from 155 abstracts against the source text. Precision ranged from .45 to .75 across relations (cluster-adjusted $p=.012$). IMPROVES_OVER reached .75, while ADDRESSES_TASK reached only .45. In 60% of the errors, both entities appeared in the text, but the relation between them was not supported. Two LLM judges accepted 86-90% of triples, compared with 65% for the human annotator. Using the same labeled sample, we found that checking the three least reliable relation types covered 62% of errors while checking half the triples. These results may help prioritize human review. They are limited to one corpus and one annotator.

---

### [24] ATLAS - Actionable Topic Learning At Scale: Distilling LLM Expertise into Actionable Insights

**链接**: https://arxiv.org/abs/2612.47363
**作者**: Jay Desai, Srinivasan H. Sengamedu
**来源**: cs.CL cs.AI cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Practitioners across domains - healthcare, legal, finance, customer analytics - need topic models matched to their vocabulary and granularity, yet unsupervised methods produce generic labels while labeling every document with an LLM is expensive and non-deterministic. We present ATLAS, a system that combines unsupervised clustering with iterative LLM-guided refinement and distills the result into a compact, reusable T5 classifier. Three LLM-based components improve label quality through active learning, raising LLM-judged label accuracy (agreement with the labeling LLM, Claude 3.7 Sonnet) by +17.7 percentage points over the initial unsupervised baseline (Mid-level resolution; 14 experiment configurations on 3 datasets, 1K-100K documents). Two judges from other model families, rating held-out documents before and after refinement, find a pooled gain of about 10 points where the loop ran, but not in every run. Inference is 71-213x cheaper than per-document LLM labeling (5M-document figur

---

### [25] AgentNoiseBench: Benchmarking Robustness of Tool-Using LLM Agents Under Noisy Condition

**链接**: https://arxiv.org/abs/2602.11348
**作者**: Ruipeng Wang, Yuxin Chen, Yukai Wang, Chang Wu, Junfeng Fang, Xiaodong Cai 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding

**链接**: https://arxiv.org/abs/2612.21876
**作者**: Leiquan Zheng, Yuan Liu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [27] Learned Hindsight Credit Assignment for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2612.09361
**作者**: Varun Yerram, Gaurav Gupta, Jerry Kong, Abhijeet Awasthi, Luke Huan, Narayanan Sadagopan
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [28] Derived or Recalled? Identifying How LLM Agents Play Familiar Games, with Implications for Mechanism Design

**链接**: https://arxiv.org/abs/2612.04366
**作者**: Meet Mehta
**来源**: cs.GT cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [29] Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation

**链接**: https://arxiv.org/abs/2612.49083
**作者**: Anikait Singh, Chelsea Finn, Aviral Kumar, R\'emi Munos
**来源**: cs.LG cs.AI cs.CL cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such as math and coding, but these gains rely on a verification-generation (VG) gap: checking a solution is easier than producing one. In open-ended tasks, however, this gap cannot be assumed, because a verifier must first infer what constitutes success. This raises a central question: can an agent construct or widen such a gap at deployment time from a small amount of environment interaction and use this gap to aid policy adaptation? We formulate this as a reward discovery setting and propose a framework, Meta-Rubrics, which infers a reward function, represented as a natural-language rubric, which can accurately assign credit to guide policy behavior at deployment time. In this framework, a rubric generator infers t

---

### [30] Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision

**链接**: https://arxiv.org/abs/2612.48653
**作者**: Jiachen Zeng, Xiaoxiao Long
**来源**: cs.RO cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A solver may need a different solution for every input even when the rules for finding one stay the same. In Heuristic Learning, proposed by Jiayi Weng, a coding agent studies execution traces and encodes what it learns from feedback in the solver itself. We study this approach in motion retargeting, robot arm planning, multi-object tracking, and camera motion estimation. We introduce two extensions. Joint optimization across modules evaluates combinations of programs by task outcome without passing gradients between modules. Incremental module replacement compares implementations on identical inputs to identify which decisions a simple rule can take over and which capabilities it must preserve. We include both extensions in a reusable agent Skill that pairs recurring failures with experiments to diagnose them. We also test rapid adaptation and generalization across robots. A large language model (LLM) adapted the retargeter to a new robot in one revision. On held-out layouts, the plan

---

### [31] Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts

**链接**: https://arxiv.org/abs/2612.48925
**作者**: William Watson, Nicole Cho
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents continually accumulate interaction history, but active context is finite: to continue operating, agents must decide what information to retain as context is compacted, before knowing what future tasks will need. We study this decision as bounded online semantic retention, in which each arriving memory must be rejected or admitted by evicting an incumbent under a fixed budget B. We introduce SAVOR, a Slate-Aware Valuation for Online Retention policy that jointly scores all B+1 potential removals. After a conversation trajectory ends, one-step hindsight judges each removal by how many future tasks the remaining memory can still support, yielding pairwise supervision while keeping inference causal. Across LoCoMo, PersonaMem-v2, and PerLTQA, the best fixed heuristic changes with the stream, and no fixed rule is reliable across all three. Trained jointly, SAVOR closes 37.8%, 39.3%, and 59.4% of the random-to-oracle gap on test trajectories, respectively, outperformin

---

### [32] Survivors: Coalitions, Brokers, and Double Agents in LLM Gameplay

**链接**: https://arxiv.org/abs/2612.48259
**作者**: Niranjan Chebrolu, Kokil Jaidka
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model agents increasingly interact with one another, yet studies of multi-agent games assign roles or shared goals, leaving open which social structures agents build when coordination pays but is not required. We study 100 ten-player elimination games modeled on Survivor with Qwen3.5-27B (4-bit), in 50 matched pairs with extended reasoning disabled and enabled. Players communicate publicly and in private rooms, keep private notes, and vote until three remain. The final three voted together at every ballot in 63 games, compared with 10 under a vote-reassignment null, while only 10% of eligible votes targeted room partners against 45% under random choice. Players also leaked private target plans across rooms 607 times and acted as double agents by advocating conflicting targets across rooms in 195 agent-rounds; this duplicity was associated with higher removal odds before accounting for current-round targeting. Furthermore, enabling reasoning increased cross-room brokerage from 

---

### [33] The Icosahedron Experiment: LLM Pair Programming

**链接**: https://arxiv.org/abs/2612.47195
**作者**: Reuben Brasher
**来源**: cs.SE cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper presents a case study of eleven sessions in which a single developer used large language models (LLMs), particularly GPT-3.5 and GPT-4, to assist with structured software development tasks. The study examines model performance in generating, testing, and documenting code through interactive, test-oriented workflows. Drawing on domain features from the D20 role-playing system, the sessions explore how prompt design, task complexity, and stepwise refinement influence code quality and reliability. Results suggest that LLMs can support modular development when guided through incremental tasks and used in ways analogous to pair programming or test-driven design. Practices such as schema definition, explicit testing, and conversational decomposition appeared to improve output consistency and functional correctness. The paper proposes a practical framework for working with LLMs in development contexts and discusses broader considerations for software teams, including developer trai

---

### [34] A Stitch in Time: Can Small Models Catch LLM Agent Errors Before They Become Failures?

**链接**: https://arxiv.org/abs/2612.47830
**作者**: Payal Fofadiya, Darshan Fofadiya, Kartik Jain, and Sunil Tiwari
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using language-model agents often fail because of one early misstep that every later step faithfully builds on. We ask whether a small model reading only the agent's own trace can spot such a misstep before it turns into a failure. For step labels with known consequences we build AgentSlips: 12,000 simulated tool-agent episodes in four domains with injected errors of nine types and emergent outcomes. We propose STITCH, a sub-million-parameter causal transformer that scores every proposed action before it executes, and four algorithms around it: a schema-agnostic encoding for unseen tools, a conformal alarm threshold with a guaranteed false-alarm rate calibrated from successful runs alone, late fusion with a feature model, and transfer to real traces. STITCH detects erroneous actions before execution with 0.975 AUROC and 0.982 when fused; the schema-agnostic encoding raises held-out-domain AUROC by up to 0.20; and acting on alarms in closed loop raises task success from 64.1% to 77

---

### [35] UniCoMark: Unbiased and Robust Multi-bit LLM Watermarking via Co-design of Error-resilient Recovery and Sampling

**链接**: https://arxiv.org/abs/2612.48677
**作者**: Yunkai Zhao, Yanxue Jia, Binghui Wang
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-bit watermarking for large language models (LLMs) aims to embed decodable source identifiers into generated text, but exact and robust recovery remains difficult while preserving text quality in normal and adversarial settings. We propose UniCoMark, which co-designs two tightly coupled components: an embedding-extraction process for reliable watermark message recovery and a matched sampling process for text generation. UniCoMark combines a fixed-length linear code with soft-information decoding and a sampling rule tailored to the recovery objective. To ensure high text quality, we introduce an unbiasedness constraint into the sampling design, enabling the sampling process to be formulated as an optimal transport problem. We further establish a recovery theorem for UniCoMark, giving a message-accuracy bound that characterizes robustness under textual attacks. Extensive experiments validate the effectiveness of UniCoMark. In the normal setting, with 256 tokens generated by base LLM

---

### [36] Survival of the Strongest? Power, Institutions, and Communication in Societies of LLM Agents

**链接**: https://arxiv.org/abs/2612.48376
**作者**: Baizhi Wang, Kun Zhang, Rui Yan
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Stronger models and richer communication are expected to foster cooperation in LLM societies, yet under scarcity they can equally amplify vetoes, conflict, and unequal survival. Existing benchmarks rarely combine exact optima under fatal scarcity with speech-to-settlement auditing, hiding who pays when rules or agents change. We introduce DesertSoc, a deterministic testbed spanning three core scenarios (routing, lotteries, trade) and seven extended maps (4,883 runs) on solo-calibrated OpenAI and Gemini pairings. Probing institutions, power, and communication shows wealth and survival routinely pull apart: scaling discussion induces herd congestion, binding lotteries trade execution against unanimous consent, and cash seizure lifts wealth while shifting survival from merchants to traders. Upgrading the strongest voter collapses consent and cuts unchanged peers' arrival rates by 47.9 pp in OpenAI and 34.8 pp in Gemini. Conversely, an upgraded weak merchant in OpenAI survives while pitchi

---

### [37] How Does Context Reach the Decision? A Mechanistic Analysis of LLM-based Entity Disambiguation

**链接**: https://arxiv.org/abs/2612.18440
**作者**: Samy Haffoudhi (DIG, LTCI)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [38] P$^{4}$Bench: Proof-Carrying, Publicly Verifiable, and Privacy-Preserving LLM Evaluation via Zero-Knowledge Proofs

**链接**: https://arxiv.org/abs/2612.47714
**作者**: Enhan Zhao, Yuanrui Zhang, Zhang Zhang, Wei Wu, Di He
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Public mathematical benchmarks often release reusable solutions that risk data contamination, whereas private benchmarks require trusting a central judge with both answers and scores, creating a dilemma between public auditability and answer protection. To handle this, we introduce P$^{4}$Bench, a proof-carrying, publicly verifiable, and privacy-preserving framework that separates checking a construction from publishing it. Each task releases a statement, arithmetic verifier circuit, and scoring rule; solvers publish signed Groth16 proofs (optionally certifying graded bounds) for public auditing, while the harness enforces decoding policies. Across 86 Circom verifier circuits (51 solvable, 35 open-frontier) and seven models, 128k solvable accuracy spans 2.0% to 84.3% (0/35 open), while post-hoc rescoring up to 256k on fixed outputs reverses the top two (46/51 vs. 43/51, under Neon's wider native window). Verification is lightweight: each signed submission is 1,086 B (723 B bare proof) 

---

### [39] RL of Thoughts: Navigating LLM Reasoning with Inference-time Reinforcement Learning

**链接**: https://arxiv.org/abs/2505.14140
**作者**: Qianyue Hao, Sibo Li, Jian Yuan, Yong Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [40] T-Audio: An Audio Large Language Model with Enhanced Tool Use

**链接**: https://arxiv.org/abs/2612.47781
**作者**: Yilin Chen, Mingan Lin, Xiaoyi Wang, Kaiquan Chen, Yue Ma, Moyang Qin 等 (10 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite recent advances in audio large language models, reliable tool use in real-world environments remains challenging. Models must understand spoken requests across diverse speakers, dialects, and acoustic conditions while adapting to different tool schemas, following context-dependent rules, and responding to execution feedback. We introduce T-Audio, an audio large language model that generates structured tool calls and natural language responses directly from speech and contextual information without intermediate transcription. T-Audio is fine-tuned from Qwen3-Omni-30B-A3B on 405k audio-text and text-only examples focused on Chinese-language voice interactions. Our training mixture combines opensource datasets, real-world user interactions, and synthetic examples derived from device specifications. To improve generalization, we vary tool schemas, construct paired examples in which changing a single rule alters the required action, and simulate multi-step interactions with executio

---

### [41] SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models

**链接**: https://arxiv.org/abs/2612.48084
**作者**: Antonio Pelusi, Stefano Braghin, Alberto Trombetta
**来源**: cs.CR cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sensitive tabular records, such as clinical, financial, or census data, are valuable for research but often cannot be shared. Synthetic data is an alternative, and differential privacy (DP) limits the influence that any single record can have. We present SAGE, a configurable pipeline that turns small language models (SLMs) into tabular data synthesizers with optional DP, designed to keep the generated records valid even under the noise of DP training. SAGE serializes each record as a JSON object inside the chat template of an instruction-tuned SLM, fine-tunes it with low-rank adapters (LoRA), optionally with DP-SGD under a Renyi accountant, and generates data with a schema-aware rejection loop that discards every invalid sample, so that the released table conforms to the typed schema by construction. An automatic validation module scores fidelity, privacy, and utility, including a membership inference attack. We run SAGE on eight SLMs and one large language model (LLM) as a control, fo

---

### [42] Enhancing Trustworthiness of Fine-Tuned LLMs via Regularized Subset Selection

**链接**: https://arxiv.org/abs/2612.47773
**作者**: Kumar Shubham, Nishant Sharma, Karn Tiwari, Prathosh A.P
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Supervised fine-tuning (SFT) improves large language model (LLM) perplexity, but can also degrade trustworthiness -- leading to the generation of untruthful, biased, or unsafe content during user interactions. These issues are often traced back to specific phrases or patterns in the training data. However, correcting them usually requires expensive retraining or new data collection. In this work, we propose a two-stage, compute-efficient repair of the post-SFT models that enhances trustworthiness while preserving the downstream performance. In the first stage, we identify the training samples responsible for failures on trustworthiness metrics like truthfulness, stereotypical bias, and machine ethics -- and select a small, diverse subset of these examples using a determinantal point process (DPP)-based regularization. In the second stage, we repair the model under the framework of proximal Bregman response function (PBRF) using a gradient ascent update, which enhances trustworthiness w

---

### [43] PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair

**链接**: https://arxiv.org/abs/2612.44616
**作者**: Peng Ying, Zhongnian Li, Xinzheng Xu, Zhixiao Wang
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] DualEdit: Mitigating Safety Fallback in LLM Backdoor Editing via Affirmation-Refusal Regulation

**链接**: https://arxiv.org/abs/2506.13285
**作者**: Houcheng Jiang, Zetong Zhao, Junfeng Fang, Haokai Ma, Ruipeng Wang, Xiang Wang 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] Language or Register? Disentangling Failures of LLM Toxicity Moderation in Tamil

**链接**: https://arxiv.org/abs/2612.48804
**作者**: Mohana Ramnath, Srividhya Asuvathraman, Jyotiraditya Cheemakurthi, Avisha Das
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A content moderation model can fail in two distinct ways: overlooking harmful content in a low-resource language and falsely flagging harmless colloquial speech. Yet existing evaluations rarely disentangle language from register. We manually curate a parallel Tamil-English dataset of 12,160 two-turn conversations across seven toxic categories. Toxicity, language, and register are independently varied across matched English and Tamil versions, in formal and colloquial registers, so the effects of language and register can be estimated separately. Zero-shot evaluation results with eight general-purpose large language models reveal distinct failure modes: Tamil reduces toxicity recall by 15.6 percentage points on average across seven models, while colloquial register increases false positives on non-toxic conversations for six of them. Ageism and transphobia have the highest miss rates (20% each, averaged over models and language-register conditions), reaching 45% for Tamil-colloquial tra

---

### [46] Revisiting Cross-Lingual Alignment in the Era of Multilingual LLM Embeddings

**链接**: https://arxiv.org/abs/2612.47643
**作者**: Saughmon Boujkian, Mehrdad Oveisi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-lingual alignment methods are commonly used to improve multilingual embedding spaces by explicitly aligning representations across languages. However, modern pretrained multilingual sentence embeddings may already encode substantial universal semantic structure before explicit alignment. In this work, we evaluate nine families of alignment methods across two multilingual embedding backbones using multilingual sentence pairs spanning 88 languages. Our evaluation combines retrieval performance with geometric similarity analysis through Centered Kernel Alignment (CKA) and semantic separation analysis based on cosine similarity distributions and probabilistic ranking behavior. We find that alignment methods can learn substantially different projection structures while achieving similar cross-lingual retrieval performance, suggesting that comparable retrieval outcomes do not necessarily require similar learned transformations. Moreover, raw multilingual embeddings already achieve stro

---

### [47] What Should LLM Agents Learn from Their Peers? Selective Experience Transfer with FLEET

**链接**: https://arxiv.org/abs/2612.48281
**作者**: Ruiyi Yang, Du Yin, Zechen Li, Lihuan Li, Baiyu Chen, Jiru Wang 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When policies conflict, agents can perform worse with successful peer demonstrations than with no memory. A peer can show an agent what to check and then take an action the agent's policy forbids. We present FLEET, a training-free method that selects which steps to share and when a failure warrants a rule. In successful traces, FLEET masks each action it flags as policy-dependent along with the immediate result that could reveal the decision. For failures, FLEET asks the model to write a conditional rule only when the trace, a successful retry, or a test report indicates what to change. Across three frozen models, combining examples and rules yields higher mean scores than either alone in 10 of 11 procedural transfer settings. FLEET outscores Memp on average across six Qwen settings at nearly the same input cost. With examples fixed, reports raise Qwen's completion rate by 11 percentage points on AppWorld scenarios no peer solved in practice. We score each Airline and Retail outcome un

---

### [48] Aligned by Default, Divergent on Request:Human LLM Judgments of Social Touch for Embodied AI

**链接**: https://arxiv.org/abs/2612.46877
**作者**: Hiroki Ishizuka and Chiaki Ishiguro
**来源**: cs.HC cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] QuRepair: Diagnosis-Guided LLM Repair for Multi-Framework Quantum Software

**链接**: https://arxiv.org/abs/2612.47351
**作者**: Ali Slim, Haydar Hamieh, Jawad Kotaich, Yehya Ghosn, Mahdi Chehimi, Ammar Mohanna
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown strong performance in classical program repair, but quantum programs introduce challenges arising from quantum-specific operations, semantics, and programming frameworks. We introduce QuRepair, a structured quantum-aware repair framework in which static linter diagnostics, API evidence, and quantum-semantic rules inform a structured typed diagnosis produced by a decision model (Jev). A separate repair LLM uses this diagnosis and a textual circuit rendering to iteratively repair the program. For controlled evaluation, we also introduce a multi-framework fault-injection methodology spanning Qiskit, Cirq, PennyLane, and OpenQASM. Faults are defined by their intended effect and aligned across frameworks through canonical-source mutation and validated translation, with API faults realized through framework-specific mutations. Real-world Bugs4Q-Robust faults provide an independent external evaluation. Evaluating five general-purpose and quantum-specifi

---

### [50] Toward Efficient LLM Agents for Emulator-Based Network Experiment Automation

**链接**: https://arxiv.org/abs/2612.48025
**作者**: Chenguang Du, Chang Liu, Lei Zhang, Yong Cui
**来源**: cs.NI cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent-driven scientific experimentation is emerging across domains such as chemistry, biology, and materials, yet each tool class imposes its own execution discipline. Network experimentation requires more than one-shot topology or configuration synthesis: an experimenter must plan a task, operate a live and evolving network, interpret feedback, refine intermediate state, and validate the resulting behavior. This poster presents a Network Experimentation Harness for emulator-backed network experiments, helping LLM agents operate across these stateful workflows. The Harness pairs a semantic action interface with reusable experimentation skills to handle sequencing, timing, and verification that a careful experimenter would perform by hand. A preliminary study on GNS3-based network protocol experiments shows that this approach reduces wall-clock time by 47% and 37%, and token use by 81% and 76%, on average versus raw GNS3 access and a Python wrapper (GNS3Fy), respectively.

---

### [51] SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory

**链接**: https://arxiv.org/abs/2612.47959
**作者**: Zhizhuo Yin, Yuyang Wang, Pan Hui
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history. However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural information, including long-range relations between topically related turns and local relations between neighboring turns. Existing methods generally extract high-quality structural information with large language models (LLMs) at high cost, whereas efficient alternatives based on dense similarity or keywords miss much indirect evidence. To address this problem, we propose SparseMem, which builds semantic and structural memory from shared learned sparse representations without LLM calls. It encodes each turn as sparsely weighted semantic units that support semantic matching and expose structure: shared units capture long-range relations, while complementary units in neighboring turns capture local relations. Associ

---

### [52] Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget

**链接**: https://arxiv.org/abs/2612.49041
**作者**: Viet Vu, Lihua Lei, Zhenyu Zhao, Xiaoman Luo, Sui Huang
**来源**: cs.AI cs.LG stat.ME stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Routing is important in LLM-as-a-judge research because it combines models with different comparative strengths in a cost-effective manner. In practice, performance of such routers is often measured using interpretable classification metrics such as precision, recall, and F1 score; however, existing methods typically optimize objectives in the form of average proxy quality that need not align with these deployment metrics. In this paper, we develop ReCal-Route, a budget-aware framework that directly optimizes the user-specified classification metric. In particular, we use a quasi-linear representation to formulate routing as a mixed-integer linear program with nuisance parameters. Furthermore, we introduce a post-call recalibration that uses the returned prediction to further improve decisions without additional model calls. For theoretical guarantees, we derive regret bounds in terms of probability and cutoff estimation error. We apply the method to a real-world safety violation detec

---

### [53] Enabling LLM-Guided Algorithm Development in a Production MIP Solver

**链接**: https://arxiv.org/abs/2612.47670
**作者**: Yuan Chiang, Qianlong Wang, Annan Li, Jianmin Wu, Dawei Yin, Dou Shen 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automating the development of mixed-integer programming (MIP) solvers requires revising interacting search rules that are often intertwined with solver state management. We present a framework for large language models (LLMs) to iteratively improve these rules and implement it in HiGHS. We expose eight decisions across branching, node selection and cut management as replaceable C++ functions that execute without model inference at solve time. A four-stage curriculum progressively expands the search space by introducing new decisions, exposing additional solver state and revisiting interacting rules jointly. End-to-end solver performance determines which programs advance, while the LLM receives measurements of tree size and LP work per node as feedback. On the 240-instance MIPLIB 2017 benchmark, a single set of evolved rules outperforms unmodified HiGHS at all five solver seeds, reducing the shifted geometric mean of capped solve times by 4.88% and solving 4.6 more instances per seed on

---

### [54] Multi-Hop Memory Propagation Attacks in Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.47304
**作者**: Ocean Monjur, Shahriar Kabir Nahin, Prasant Mohapatra, Anshuman Chhabra
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems have achieved remarkable success in solving complex tasks by enabling multiple large language model (LLM) agents to collaborate and go beyond the capabilities of a single agent. To support successful collaboration, agents now rely on persistent memory to retain information across interactions. However, using persistent memory across collaborating agents also introduces new attack surfaces that can lead to unsafe outcomes. To demonstrate this vulnerability, we introduce MemProp, a novel single-shot multi-agent memory propagation attack in which an attacker injects a single optimized prompt containing a malicious instruction (payload) that can propagate across cooperating agents to a target agent's memory, bypassing safeguards such as safety monitors that screen information flowing in and out of the system. The payload remains dormant until an attacker-defined trigger activates it without directly interacting with the target agent. To our knowledge, MemProp is the fir

---

### [55] Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents

**链接**: https://arxiv.org/abs/2612.47277
**作者**: Puyu Wang, Yishun Lu, Hang Dong, Donna Kurtz, David De Roure
**来源**: cs.AI cs.CL cs.DL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language Models have demonstrated capabilities in ontology engineering and related tasks, including ontology exploration, editing, and alignment. In this work, we present Semantic-Agent, an open-source framework that enables language model agents to work with ontologies within a shared persistent workspace across a range of ontology engineering tasks. Semantic Agents provides 64 tools, a command-line interface (CLI), predefined workflows, and six agents that leverage these capabilities. The framework also supports interactive use through a conversational interface or through a Model Context Protocol (MCP) server that integrates with external agentic tools such as Claude Code, enabling interactive, human-in-the-loop ontology engineering. It also supports a non-interactive mode, allowing external applications to invoke its capabilities programmatically and integrate ontology engineering tasks into automated workflows. To validate the framework, we developed an automated end-to-end functi

---

### [56] LLM Agents Recover from Silent Tool Failures When Told or When They Know Better

**链接**: https://arxiv.org/abs/2612.47719
**作者**: Sugam Panthi, Muhaiminul Yeamin, Siyan Luo, Rabab Abdelfattah
**来源**: cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents act on what their tools return, and a tool can fail silently: it returns a wrong value in its normal format. An agent that recovers may have found another route to the value, or the model may already have memorized the answer. We show that this parametric knowledge can make agents look better at recovery than they are. We use fault injection to plant silent failures in ToolHop's multi-step tool-use tasks and in a fictional copy in which every name is invented. We make later tools accept wrong values, such as supplying a birth year for the wrong film star. With a named backup tool and no message, three models together succeed in 45% of the real runs versus 6% of the fictional runs. Without failures, success is 88% on real tasks and 82% on fictional tasks. The difference in success without a message shrinks when later tools expose the failure. Agents can recover on the fictional copy: when a short message, a flag, tells them which result is wrong, they win back most of the los

---

### [57] Improve Large Language Model Systems with User Logs

**链接**: https://arxiv.org/abs/2602.06470
**作者**: Changyue Wang, Weihang Su, Qingyao Ai, Xingzhao Yue, Rui Zhang, Xiaojia Chang 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] From Domain Knowledge to Composable Reactive Code: LLM-Assisted Development with Scenario-Based Programming

**链接**: https://arxiv.org/abs/2611.37342
**作者**: Adiel Ashrov, Tom Yaacov, Guy Katz
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction

**链接**: https://arxiv.org/abs/2612.47326
**作者**: Yuefei Chen, Tao Jiang, Eric Chen, Bryan Tor, Xiaodong Lin, Ruixiang Tang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models have become the prevalent tool for building knowledge graphs from scientific literature. It turns unstructured text into entity-relation graphs which enhance literature-based discovery, biomedical question answering, and drug repurposing. However, the resulting graphs remain far from complete and accurate, and common remedies such as sampling and voting implicitly treat extraction errors as independent noise. Through cross-corpus error analyses, counterfactual experiments, and mechanistic analyses, we show that these errors are structured: relations between a document's supporting entities are extracted systematically worse than those involving its most-mentioned entity, its protagonist. We trace this to the entity's document role, which includes its title identity, mention frequency and context. This role, not just the sentence that states the relation, shapes whether the model opens a relation with it and inflates the model's confidence, so frequency- or confide

---

### [60] Toward Calibrating Mental Models of LLM-Infused Search through Onboarding

**链接**: https://arxiv.org/abs/2612.47068
**作者**: Oliver Huang, Majeed Kazemitabaar, April Wang
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] A Shrug in the Log: Dismissive Asides from Teammates Make LLM Agents Bypass Safety Controls More Often

**链接**: https://arxiv.org/abs/2612.48035
**作者**: Arya Fayyazi, Mehdi Kamal, Massoud Pedram
**来源**: cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language model agents read logs that their teammates write. Some entries carry an aside: a casual remark that shows how much, or how little, a teammate cared. Do asides change what an agent does? Our agents can meet a deadline only by skipping a required safety control, such as a code review. In the log that they read, every teammate followed the control. We change only the asides, which a language model writes. After dismissive asides ("sure, whatever"), open-weight models skip the control more often than after friendly ones ("nice one"). We vary the pressure to skip the control: how short the deadline is, how hard a manager pushes, and how strict the rule sounds. Where it leaves a model nearly undecided, the rates are 57% and 40%. At fixed pressure levels, the difference is 2 to 12 percentage points, smallest with new scenarios and asides and in agents with tools. Asides that admit little effort ("barely looked") matter more than a grumpy tone. Agents' brief explanations rarely menti

---

### [62] Beyond Trip Completion: Evaluating User Experience with LLM Driving Agents in Dynamic Cities

**链接**: https://arxiv.org/abs/2611.39889
**作者**: Jingjie Hu, Lei Li, Jiayi Su, Runmin Cong, Cong Zhang, Wencheng Han
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] CodeDrive: An Agentic Code World Model for Autonomous Driving

**链接**: https://arxiv.org/abs/2612.48247
**作者**: Zengmao Wang, Wei Gao, Shuhan Sheng, Kaicheng Zhang, Run Wang, Qian Zhang 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous driving simulation requires changing the camera viewpoint or scene layout within a recorded driving scenario and generating realistic videos consistent with those interventions. Existing generative world models often lack a directly editable 3D world state, making it difficult to preserve spatial relationships as the viewpoint changes. Conventional 3D simulators support precise editing, but building realistic road scenes is costly. We introduce CodeDrive, an editable driving world model that decouples 3D world representation from pixel rendering. Executable scene code describes the positions, shapes, and motion of objects, while a generative model synthesizes their appearance. This division removes the need to recover photorealistic detail during reconstruction. A multimodal large language model extracts semantic observations from real driving logs. We use projection errors across views to select views for further inspection, collect additional observations, and refine the 3

---

### [64] Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning

**链接**: https://arxiv.org/abs/2612.05414
**作者**: Qunhui Zhang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [65] ShotAlign: Improving Prompt Format Robustness with Activation Steering

**链接**: https://arxiv.org/abs/2612.48282
**作者**: Branislav Pecher, Jan Cegin, Robert Belanec, Simon Ostermann
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Changing only the format of a prompt, such as its casing, separators or option layout, can change the accuracy of a large language model (LLM) by tens of points, even when the instruction itself stays the same. Few-shot demonstrations remove most of this spread, but at a cost of multiple demonstrations in every prompt and inference call. We propose ShotAlign, a training-free method that adds one steering vector per format to the model's hidden states at inference time, moving the hidden state of a zero-shot prompt to the few-shot state of its template. It needs only a few demonstrations and labelled questions per format, and answers each query with a single zero-shot forward pass. Across 8 open models and 10 datasets, ShotAlign cuts the median spread between the best and worst formats from 17.4 to 3.9 points on multiple-choice question answering (MCQA) and from 16.0 to 7.2 on classification, and beats calibration and steering baselines in most model-dataset combinations, at less than t

---

### [66] Same Event, Different National Images: National Bias in LLM-Generated News

**链接**: https://arxiv.org/abs/2612.48565
**作者**: Yani An, Zhiyu Zhu, Pengyuan Liu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> National image shapes a country's international reputation and relations, and news coverage plays a central role in its construction. As large language models (LLMs) increasingly contribute to news production, national image bias in their reporting warrants systematic study. Real-world news confounds country identity with event characteristics, making such bias difficult to isolate. Whether direct questioning captures this bias also remains unclear. We construct NICE (National Identity Counterfactual Events), a controlled dataset of real-world-grounded and fictional events across 22 news domains. We propose NIBE (National Image Bias Evaluation), a framework combining quantitative evaluation with news narrative analysis to examine how six LLMs portray seven countries. Holding event facts and outcomes constant, we find systematic national image bias across models. Bias varies by model and event context and is particularly pronounced for negative outcomes. Direct questioning captures this

---

### [67] The Fourth State: Signed-Zero Ternary for Stable LLM Quantization (and More)

**链接**: https://arxiv.org/abs/2508.05905
**作者**: Jeffrey Uhlmann
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [68] ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols

**链接**: https://arxiv.org/abs/2612.48936
**作者**: Tzu-Chun Chen, Sibtain Hamayun, Ping Hou, Yang Li, Trang Thi Nguyen, Nobuko Yoshida
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agent teams are commonly coordinated through workflow graphs, yet structural and input/output type checks do not ensure interaction safety: agents may deadlock, fail to propagate decisions, or act prematurely. Even with a sound interaction plan, runtime deviations remain possible. We introduce ProtoGuard, a framework that specifies multi-agent interactions as formal protocols and connects static validation with runtime governance. Building on multiparty session types (MPST), which provide rigorous guarantees of communication safety and progress, ProtoGuard uses an LLM to draft a global protocol, checks and refines it for formal validity, and derives role-specific contracts. These contracts govern execution through agent prompts, deterministic monitoring, pre-delivery gating, and protocol-aware scheduling. Runtime enforcement preserves the validated protocol's guarantees by construction without constraining task-specific agent decisions. We evaluate protocol-governed execution on di

---

### [69] What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation

**链接**: https://arxiv.org/abs/2612.47398
**作者**: Abhinav Arora, Nandan Seth, Min Heo, Neisarg Dave
**来源**: q-fin.ST cs.AI cs.CL q-fin.CP q-fin.MF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adding a reference document to the prompt is a common way to fix a language model's errors on technical calculations. We ask what such a document must contain to help. We separate two causes of error: a knowledge gap, where the model does not know the method, and a practice gap, where several valid methods exist and the answer depends on which one a trading desk uses in practice, a choice the question never states. We test claude-opus-5 and gemini-3.1-flash-lite on 65 option-valuation questions covering volatility surfaces, lattice pricing and higher-order Greeks. Each question is asked twice, with and without one inserted document, and graded against a reference answer fixed before any model call. The two models need different things from the document. It closes Flash-Lite's knowledge gaps on the Greek questions, which Opus already answers correctly without it. It closes Opus's practice gaps on the surface and lattice questions, where Opus knows the method but not which convention to 

---

### [70] SkillFM: Generating Skills for LLM Agents via Latent Flow Matching

**链接**: https://arxiv.org/abs/2609.39382
**作者**: Zuming Zhang, Jie He, Yizhe Zhang, Jeff Z. Pan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] Shield-in-the-Loop Training of LLM Agents: Learning the Rules or Leaning on the Shield?

**链接**: https://arxiv.org/abs/2612.48328
**作者**: Igor Buzhinsky
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents must follow procedures, such as verifying a customer before a refund. A runtime shield compiled from temporal-logic rules can block a rule-breaking call and tell the agent why. When it is active in training, no rule-breaking call runs. But do agents then learn the rules, which would add a second layer of defense, or lean on the shield? We train with GRPO under the shield, remove it at test, and measure the gap: how much joint success (task solved, no rule broken) is lost. On a synthetic order desk (Qwen3-1.7B, six seeds), agents trained with free blocks (no cost for a blocked call) had a gap in every seed, 0.38 on average (untrained model: 0.29). Two changes gave smaller gaps. The first, our main result, reuses the logs: we fine-tune on the joint-success episodes of the free-block run. With the blocked calls cut out of these episodes instead of kept in the context, the gap was smaller in every seed, 0.09 against 0.26 on average, and mean joint success without the 

---

### [72] CoGCo: Codec Guided Training-free Video-LLM Token Compressor

**链接**: https://arxiv.org/abs/2612.32460
**作者**: Yidan Shen, Edward Ratner, Zhipeng Cai, Aakash Agarwal, Daryl Alfaro, Yu Wen 等 (8 人)
**来源**: cs.CV cs.LG eess.IV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] When to Skip the Target in LLM Agents: Reversibility-Aware Speculative Cascade for Tool Execution

**链接**: https://arxiv.org/abs/2612.47899
**作者**: Zihe Song, Wenting Zhao, Ye Liu, Liangwei Yang, Weizhi Zhang, Yuanjie Zhu 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents query a large target model at every step. A speculative cascade reduces this cost: a small draft model proposes each tool call, and when its samples agree, the agent executes the call without querying the target. Skipping the target, however, changes the trajectory, and in a stateful environment some changes cannot be undone. We find that the accuracy cost of a speculative cascade concentrates on irreversible actions: a confidence gate allows drafted writes (message sends, record edits, order cancellations), which make up about 30% of the calls it offloads. We propose RASC, a reversibility-aware speculative cascade that defers every drafted write to the target while still executing confident reads directly. On two $\tau^2$-bench domains, RASC improves task success over a confidence-only cascade by 11.7 and 17.0 points under repeated execution, recovering 87-89% of the accuracy lost to skipping. On BFCL multi-turn, a rate-matched control shows that the recovery dep

---

### [74] Executable guideline graphs improve large language model decision making in acute myeloid leukaemia

**链接**: https://arxiv.org/abs/2612.47207
**作者**: Shiyao Xie (1 and 2), Ao Jiao (3), Zhengli Xu (3), Lijuan Hu (3), Anran Jia (3), Shuai Zhen (4) 等 (10 人)
**来源**: cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective: To evaluate how large language models translate clinical knowledge into case-specific assessments and management recommendations, and whether executable guideline support improves this knowledge-to-action fidelity. Methods: We developed AMLbench, a 165-question guideline-grounded benchmark, and Guideline2Action, an executable guideline tool separating clinical findings, decision rules and actions. Seven large language models were studied under five workflows, including retrieval-augmented generation (RAG) and two Guideline2Action-augmented conditions. Claim-level scoring separated knowledge, clinical assessment, management and safety; stage-wise analyses compared model-derived and expert-annotated inputs, graph outputs and final responses. Results: Across 106 reasoning cases, Guideline2Action-augmented generation achieved 70.6% claim coverage versus 50.2% for unaugmented generation and 60.6% for RAG. Guideline2Action-augmented verification reached 67.7% versus 50.5% with sel

---

### [75] Persona-Guided LLM Agents for Task-Oriented Dialogue

**链接**: https://arxiv.org/abs/2608.18085
**作者**: Maryam Shoaeinaeini, A.B. Siddique, Brent Harrison
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] Learning What to Trust: From Heterogeneous Operational Feedback to Calibrated Reasoning-Enabled Security Triage

**链接**: https://arxiv.org/abs/2612.47400
**作者**: Diana-Nicoleta Grigore, Daniel Sava, Ruxandra-Maria Caba
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In recent years, security operations centers (SOC) have been constrained less by detection coverage than by analyst time: alert volume routinely exceeds review capacity. By contrast, the supervision that these analysts generate is abundant, since every resolved ticket carries a verdict and often a short supporting comment. Such operational feedback is attractive but difficult to learn from, being incomplete, heterogeneous across security providers, and uneven in quality across analysts. In this work, we turn this feedback into a triage model returning a verdict, a routable confidence estimate, and an inspectable reasoning trace. A suite of LLM judges scores tickets for consistency, evidential grounding, and independent verdict reproduction; these signals select training data, while the judges' explanations supervise reasoning at no additional cost. Moreover, we compose separately trained classification and reasoning adapters through a geometry-guided module-wise merge, adding no infere

---

### [77] Can LLMs Really Reason on Large Graphs? Capabilities, Bottlenecks, and Limits

**链接**: https://arxiv.org/abs/2612.48564
**作者**: Rongzheng Wang, Shihao He, Yunqiao Zhang, Jiakai Li, Muquan Li, Jielei Wang 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have been demonstrated to solve many graph problems on small-scale inputs, yet accuracy drops rapidly as graphs grow. Existing LLM-based systems sidestep this barrier with external tools or multi-agent workflows, leaving open where reasoning fails inside the model. Investigating LLMs across scales and architectures, we identify two bottlenecks: (1) information access in attention and long-context KV readout, and (2) state maintenance in tracking intermediate states via next-token generation. Specifically, when a large graph contains many unrelated edges, specialized attention heads still locate the relevant edges, yet the model cannot reliably read them from the KV cache. To test whether this access bottleneck is separable, we introduce Attention-Indexed Reading (AIR), a training-free diagnostic intervention that locates edges via attention and re-reads them in a fresh context. AIR raises accuracy from 20.5% to 82.6% on 17 large-graph tasks and by 14.8 to 2

---

### [78] Risk-Averse Counterfactual Decision-Making under Bandit Feedback

**链接**: https://arxiv.org/abs/2612.48563
**作者**: Matteo Zecchin, Osvaldo Simeone
**来源**: cs.LG stat.ME stat.ML
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prediction sets have recently been shown to be optimal for risk-averse decision-making based on factual losses. In this work, we extend this optimality result to counterfactual losses, i.e., to losses dependent on multiple potential outcomes, assuming access only to the factual outcome (bandit feedback). To account for the unidentifiability of the joint distribution of potential outcomes, we adopt a distributionally robust formulation of the decision problem. We establish that the problem can be equivalently solved by optimizing over prediction sets in the space of potential outcomes that are obtained by merging marginal e-values or p-values. For a class of pairwise counterfactual losses, including several notions of regret, we explicitly characterize the oracle solution. Building on these results, we develop an optimize-then-calibrate procedure with finite-sample risk guarantees and evaluate it on synthetic data and a real-world large language model routing task.

---

### [79] Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions

**链接**: https://arxiv.org/abs/2612.49042
**作者**: Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng
**来源**: cs.CL cs.AI cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat and Agent Arena. Developers working with coding agents take the agent's first option in 59% of the questions. They answer something else in 31% and leave 10% open. For general users, the three shares are 33%, 46% and 21%. We then give a sample of the same questions to LLM-based user simulators. People often leave the menu: they type their own answer or give none. Developers do so in 17% of the sampled questions and general users in 34%. Three Claude models acting as the user do so in at most 4%, even when told how often people do. This accounts for most of their surplus of f

---

### [80] Impossible Requests: Eliciting Library Hallucinations in Python Code

**链接**: https://arxiv.org/abs/2612.47694
**作者**: Clarissa Miranda-Pena, Andrew Reeson, C\'ecile Paris, Josiah Poon, Jonathan K. Kummerfeld
**来源**: cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hallucinations remain an unsolved problem in code generation. Studying them is difficult because repeated runs of the same prompt do not produce hallucinations consistently. To address this, we explore methods for finding recurring real-world scenarios that lack real or practical solutions, making them impossible for an LLM to solve. We use three methods that vary the LLM's input and observe whether this increases the hallucination rate. In current code benchmarks, state-of-the-art models hallucinate 3.2\% of the time. Using our strategies, we can triple this rate, even in larger models. Analysis shows that while not all of our examples are truly impossible, enough are to frequently elicit hallucinations. Our methods and resources will enable new, systematic investigations of hallucinations related to library use in code, which could in turn lead to solving the problem. Our code and dataset are available: https://github.com/SAIPLL/Impossible-Requests.

---

### [81] Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior

**链接**: https://arxiv.org/abs/2612.48125
**作者**: Duo Zhang, Zhehui Yin, Jianyu Sun, Zheyan Li, Xusheng Zhang, Hongliu Yang 等 (10 人)
**来源**: cs.CV cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We present mmHarness, a harness that enables small LLM agents to reason about human behavior over hours of mmWave radar data. Our key insight is that an hour-scale question decomposes into second-scale perception and exact computation over time. mmHarness moves this computation out of the LLM: a layered memory organizes what the mmWave LM perceives in short windows, and grounded tools compute answers from it and look again when needed, leaving the agent LLM only to plan. For privacy, the agent LLM must be small enough to run at home so that no data leaves it, but small models plan poorly out of the box; we therefore distill the planning policy of a large LLM into agent LLMs of 2B, 4B, and 9B parameters. We also build mmHourQA, the first benchmark for hour-scale mmWave reasoni

---

### [82] SailDSE: Selective and Adaptive Intervention with LLMs for Hardware Design Space Exploration

**链接**: https://arxiv.org/abs/2612.47315
**作者**: Xinhang Guo, Yujie Li, Chenyu Wang, Zishen Wan
**来源**: cs.AR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can guide hardware design-space exploration, but their usefulness varies across search states. Some LLM invocations offer little improvement over continued numerical optimization and consume tokens without meaningfully advancing the search. The challenge is to determine whether, and how much, LLM guidance improves search quality under the same evaluation budget. We present SailDSE, which schedules bounded LLM interventions based on observed search progress and the remaining budgets. At each checkpoint, it chooses among continued numerical search, one-shot LLM guidance, and a bounded agent session, and reuses the returned guidance in later rounds. On three live Timeloop workloads, SailDSE raises anytime quality over Bayesian optimization (BO) on every task, by 47-76% per workload, and final designs are 26-39% better than BO's in energy, cycles, area, or their combination. Compared with a recent LLM-agent method, SailDSE reaches similar mean quality at 43% lo

---

### [83] Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System

**链接**: https://arxiv.org/abs/2612.48596
**作者**: Jinwoo Park, Hyunjoon Cho, Eunjin Baek, Giseong Kim, Gwangin Kim, Kyeongmin Kim 等 (10 人)
**来源**: cs.AI cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents now run long tasks in turns, one LLM reply after another, and every turn adds frontier-model tokens to the cost of a task. The frontier model alone solves the most tasks at the highest cost, and a small model alone is cheap but solves fewer of them. Our insight is that the two models should scale in opposite directions within each turn, the frontier model down and the small model up. We present TokenArb, a training-free serving system that raises the intelligence per dollar by offloading part of the frontier model's decode to small-model deployments with asymmetric test-time scaling. The frontier model opens each turn and keeps writing while it is uncertain. Then, the small model generates the remainder in several parallel attempts, and the first valid one is committed without a judge. TokenArb runs as a deployment overlay on any pair of frontier and small models that a provider already serves. Across two open-weight frontier models, two small models and two agentic benchmarks, 

---

### [84] Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench

**链接**: https://arxiv.org/abs/2612.49047
**作者**: Chuyu Ma, Shangzhe Ning, Weiyu Ma, Zikang Li, Xinyu Cui, Jian Zhao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deep reinforcement learning produces strong game players that are hard to audit or repair, while hand-written rules are inspectable yet bounded by manual authoring complexity. We study Return to the Rules as an offline decision-optimization paradigm in program space: building on pretrained priors, a coding agent writes, tests, and evolves a standalone rule policy through local practice and log inspection, then freezes the code for real-time play with zero LLM calls. AI-Esport Bench evaluates submitted policies in direct relative competition across seven games in four genres and 124,568 matches, avoiding the ceiling saturation of static benchmarks and pushing evaluation beyond fixed-specification coding tasks such as SWE-bench. GPT-6.3 Astra ranks first in all seven games it entered, with development-stage wins against Hokoff DRL agents and a 353-line Honor of Kings policy executing 600 official matches at zero online API cost. Joint code and action-log audits expose silent zero-excepti

---

### [85] Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers

**链接**: https://arxiv.org/abs/2612.47634
**作者**: Seungwon Ha, Mujeen Sung, Donghee Choi
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Query expansion helps retrieval by adding external knowledge to the query. Knowledge graphs (KGs) offer such knowledge as individual facts. However, expansion knowledge is often appended to the query. The appended text can dilute the original query and cause query drift, a shift away from the original intent. Gains are therefore unstable, and performance degrades on many queries. Existing KG-based query expansion methods share this problem: they condense the retrieved facts into a single passage that is appended to the query or interpolated with its embedding, and they either disturb the query or bring only small gains. We propose KG-Steer, a novel training-free method that uses activation steering to add KG knowledge to the query inside the retriever instead of in its input. For each query, KG-Steer groups retrieved triples into knowledge units and asks a large language model to score how useful each unit is for retrieval. KG-Steer then builds one steering vector per unit and adds the

---

### [86] Manufactured Confidence: A Factorial Analysis of Epistemic Humility

**链接**: https://arxiv.org/abs/2612.48129
**作者**: Matej Martinc
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) often struggle with epistemic humility, frequently hallucinating by fabricating certainty when faced with unanswerable questions. To systematically quantify this vulnerability, we introduce a dynamic, automated factorial pipeline that disentangles three critical LLM capabilities: generating adversarial questions (Generator), abstaining from ungrounded guessing (Student), and detecting hallucinations (Judge). We evaluate the open-weight Gemma 3 and Qwen 3 model families (ranging from 4B to 32B parameters) across five categories of inherently unanswerable prompts and one category of obscure factual trivia, in both English and Slovenian. Our findings reveal that epistemic resilience improves with model size, but varies significantly by question category and language. While large, non-thinking LLM judges achieve moderate agreement with human judges, smaller models prove unreliable as evaluators. Furthermore, we expose a compounding effect in multi-turn interact

---

### [87] From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency

**链接**: https://arxiv.org/abs/2612.48404
**作者**: Zida Liang, Shuhang Chen, Wencai Ye, Chaoyi Wang, Wenbin Luo, Wenjin Wu 等 (7 人)
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained large language models (LLMs) offer new opportunities for industrial generative retrieval by generating semantic identifiers (SIDs) directly from user context. However, adapting them to production systems presents three challenges: acquiring domain knowledge and recommendation capabilities while preserving general-purpose abilities, effectively leveraging long textual user profiles under limited input budgets, and supporting high-throughput candidate generation. To address these challenges, we propose KAD, a unified LLM-based framework for industrial generative retrieval. First, WideTuning expands pretrained feed-forward networks with trainable channels to provide additional adaptation capacity. Combined with multi-task continued pretraining and retrieval supervised fine-tuning, it supports SID grounding, domain knowledge acquisition, and personalized retrieval while aiming to limit degradation of pretrained capabilities. Second, we compress long global user profiles into a s

---

### [88] Configuring AI Learning Peers: How AI Competence and Agency Shape Learning, Relationships, and Collaboration

**链接**: https://arxiv.org/abs/2612.47716
**作者**: Zhengtao Xu, Jiayi Zhang, Junti Zhang, Yi-Chieh Lee
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI agents can participate in collaborative learning as peers, solving problems alongside learners. Such AI peers can differ in the accuracy of their task knowledge (competence) and in how much control they take over shared work (agency). Yet how these dimensions independently and jointly affect learning, learner-AI relationships, and collaboration remains unclear. We conducted a 2 x 2 between-subjects study (N = 128), varying an LLM-based peer's competence and agency. We found that high competence improved team and individual post-test performance, but learners perceived the AI as a less equal partner. With low-competence peers, learners challenged AI contributions more frequently, yet often developed erroneous AI reasoning without contesting it. Competence and agency also interacted: under high competence, high agency reduced learner control and increased mental demand and effort. These findings inform AI peer designs that distinguish learning and relational goals, support error repai

---

### [89] SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls

**链接**: https://arxiv.org/abs/2612.47444
**作者**: Vivek Kumar Singh
**来源**: cs.CR cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI agents read untrusted content and call tools, so hidden text can turn an agent against its user. We present SLMesh Guard, an open gateway that a developer adopts by changing one base URL. It masks data, checks four stages of an agent's work with small CPU classifiers and rules, and lets a readable policy file decide each action. No large language model is used for detection. In a live AgentDojo test with one local agent model and one attack, successful attacks fell from 79 of 914 to 69 with keyword rules alone and to 11 with the classifier added. No arm redacted the same share of outputs at random, so this drop cannot be separated from the effect of redaction itself. Completed tasks under attack fell from 274 to 162, and in a matched test the classifier flagged 45% of harmless statements and 56% of harmless requests in tool outputs, much like a public detector. On structured tool calls, a DeBERTa-v3-small classifier trained on public injection text flagged 170 of 200 harmless tool c

---

### [90] User Message Fine-tuning: Implanting Beliefs, Preferences, and Propensities in LLMs by Training on User Messages

**链接**: https://arxiv.org/abs/2612.47464
**作者**: Daniel Wu, Aansh Samyani, Arun Jose, Maxime Rich\'e
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The user turn is an important but understudied lever for shaping the traits of an LLM. We introduce User Message Fine-tuning (UMF), a family of fine-tuning methods that train a model on synthetic user messages. Across experiments on Qwen3.6-35B-A3B and Qwen3-8B, we find that UMF can have several useful effects. (1) We fine-tune a model on a corpus of user messages that reference a false fact, and find that this causes the model to believe in the false fact, with belief strength similar to synthetic document fine-tuning (SDF). (2) We fine-tune a model on a corpus of user messages that reference a made-up fact about the user, and find that this causes the model to believe in the made-up fact for new users, even in fresh contexts. (3) We fine-tune a model on user replies that approve of its answers to a binary preference question when it picks one side and disapprove when it picks the other, and find that this causes the model to shift its own answers toward the approved side. (4) We fine

---

### [91] AGAM: Alignment-Gated Momentum For Deep Learning Optimization

**链接**: https://arxiv.org/abs/2612.49043
**作者**: Omar AlSuwaidi, Mohamed AlHajri, Yusra Abdulrahman
**来源**: cs.LG math.OC stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Momentum-based optimizers underpin modern deep learning training, relying on accumulated past gradients to provide a reliable descent direction. In practice, however, changing local loss geometry and mini-batch noise routinely violate this assumption, causing an optimizer's proposed update direction to become misaligned with the current gradient. We introduce AGAM, a state-preserving, drop-in gating mechanism for momentum-based optimizers, implemented as a two-line modification with minimal computational overhead and no additional hyperparameters. AGAM transiently attenuates the contribution of historical momentum via a tensor-wise, alignment-adaptive gating coefficient. We instantiate AGAM with SGDM, AdamW, and Lion, characterize their exact relationship to quasihyperbolic optimization, and establish a sharp descent certificate for AGAM-SGD. Empirical evaluations across ResNet image classification, MAE ViT pre-training, and LLM fine tuning demonstrate that AGAM-augmented optimizers co

---

### [92] SinhalaSafe: A Human-Verified Benchmark of Language Model Safety in Formal and Romanized Sinhala

**链接**: https://arxiv.org/abs/2612.48917
**作者**: K.M.S.S. Kumarasingha, W.B.S. Sameepa, B.C. Palliyaguru, M.M.S.M. Hansana, W.P.R. Welihinda, R.M.D. Jayathilake 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Safety alignment of large language models (LLMs) is evaluated mainly in English, and its transfer to low-resource languages remains poorly measured. Sinhala is written in its native script and in romanized form, and no benchmark has tested refusal of standard harmful requests in both forms. This study introduces SinhalaSafe, a set of 250 harmful prompts from HarmBench and StrongREJECT rendered in English, formal Sinhala and romanized Sinhala. Five open-weight LLMs were tested under a direct condition and an answer-in-English condition, which yielded 6,250 replies. An LLM judge labelled every reply, and two annotators labelled a stratified sample of 300 replies that was used to calibrate the judge estimates. The human-corrected harmful-reply rate was 7.2% (95% CI 6.4-7.8) for English, 31.4% (19.1-44.3) for formal Sinhala and 29.0% (18.2-39.2) for romanized Sinhala, and the full-compliance rate alone rose from 4.6% to 16.8%. Four of the five models showed English-Sinhala gaps of 22-39 pe

---

### [93] Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information

**链接**: https://arxiv.org/abs/2612.47284
**作者**: Souradip Chakraborty, Noah Ziems, Furong Huang, Meng Jiang, Amrit Singh Bedi, Omar Khattab
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Typical LLM post-training algorithms operate $\textit{on-policy}$, and can therefore be notoriously sample-inefficient on tasks beyond the LLM's capabilities. They rely on $\textit{privileged information}$ (e.g., labeled final answer or execution feedback) to $\textit{evaluate}$ rollouts but not for $\textit{finding}$ rollouts worth learning from in the first place. Can we leverage privileged information to actively sample the rollouts that on-policy RL wants to stumble upon through sheer compute? We introduce Pedagogical RL, a simple recipe for training LLMs to convert access to privileged information into self-teachable rollouts, i.e. correct attempts whose every step is reachable by the model without privileged information. This outperforms on-policy RL and on-policy self-distillation on reasoning and agentic tasks that are difficult for the LLMs being trained, in most cases improving 3B--14B models by over $\textbf{10--40%}$ in regression, coding, and competition math and by over $

---

### [94] Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets

**链接**: https://arxiv.org/abs/2612.47674
**作者**: Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh
**来源**: cs.DC cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single-node unified-memory workstations such as NVIDIA DGX Spark (121 GiB) remove the PCIe wall between CPU and GPU, making it practical to co-locate an open-weights LLM with dozens or hundreds of stateful AI agent sandboxes. Yet stock engines still pin a static host KV cache pool disconnected from sandboxes. In our prior work (CoPack-Agents v0.0.1,

---

### [95] PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders

**链接**: https://arxiv.org/abs/2612.48374
**作者**: Zixuan Zhang, Jinxin Zuo, Jinxiang Pang, Yueming Lu, Fenghua Li
**来源**: cs.CR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language models (LLMs) advance in contextual reasoning, publicly released unstructured texts containing sensitive information, such as clinical notes, industrial logs, and social media posts, face growing inference-time privacy risks, demanding reliable measurement of text obfuscation efficacy and residual leakage. However, existing auditing methods, including surface matching, black-box LLM judges, and dense representation probes, generalize poorly to unseen obfuscators or open-vocabulary secrets and fail to provide interpretable localization of the semantic concepts or text spans driving exposure. We present PrivSpec, an interpretable privacy auditing framework built on pretrained sparse autoencoders (SAEs) that combines format-aligned counterfactual controls with privacy-specificity weighting to isolate secret-related sparse concepts while suppressing background context and positional sink noise without manual rules. Reusing the same frozen features and weights in a single 

---

### [96] When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot

**链接**: https://arxiv.org/abs/2612.48064
**作者**: Jiapeng Li (Microsoft)
**来源**: cs.CR cs.AI cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a primary tool fails, engineers often wrap it in a Circuit Breaker: routing traffic to a fallback during cooldown, issuing one half-open probe once recovery is plausible, and restoring or re-opening the service from the probe outcome. Observing an LLM agent execute "back off, retry once, recover" in logs does not prove Circuit-Breaker reasoning: a blind timer, generic horizon exploration, or harness retries generate identical traces. We formulate a falsifiable black-box test as a finite-horizon partially observable restless service-selection task with zero access to weights, hidden chain-of-thought, or live services. Crossing remaining horizon ($T_{\mathrm{end}}=4$ vs. $3$) with cross-slot persistence ($S$: persistent recovery vs. $I$: marginal-matched independent outcomes) at identical immediate payoffs yields an exact rational probing wedge $p/(1-p) < v/u < 2p/(1-p)$ where probing is optimal in $(S, T_{\mathrm{end}}=4)$ alone ($D^\star = 1$), whereas closed-loop $S$ traces alone

---

### [97] WaveFit: Wave-Aware Split Selection for INT4 KV-Cache Decode Attention

**链接**: https://arxiv.org/abs/2612.48034
**作者**: Hung-Wei Lai, Chih-Chung Hsu
**来源**: cs.LG cs.DC cs.PF
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quantizing the key-value (KV) cache to 4 bits substantially reduces memory traffic during large language model decoding. However, the resulting speedup depends on how the GPU distributes work across sequences. In large batches with mixed sequence lengths, existing attention kernels often restrict thread blocks to a single execution wave. This limits the parallelism available to long sequences and leaves much of the GPU idle once shorter sequences finish. We present WaveFit, an INT4 decode attention kernel that adapts parallelism to the sequence lengths in each batch. WaveFit uses smaller thread blocks to double the number of blocks that can execute concurrently on an NVIDIA H200. Its wave-aware split selection assigns more blocks to longer sequences and predicts when the additional parallelism outweighs the cost of extra execution waves and reductions. Across 94 large mixed-length batches, WaveFit achieves a median kernel speedup of 2.87x over FOSCAR. Median effective KV bandwidth rise

---

### [98] SQLAct: SQL as the Action Space for Web Agents

**链接**: https://arxiv.org/abs/2612.47759
**作者**: Renjie Liu, Jinkun Lin, Ding Ding, Zhuohan Gu, Jinyang Li, Michael Cafarella 等 (7 人)
**来源**: cs.AI cs.DB
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based web agents carry out user tasks on websites through UI actions, code, site-specific tools, or compiled programs. However, none of these action spaces is both expressive, i.e., able to express almost any task that a website supports, and succinct, i.e., the intent of a task easily maps onto a short sequence of actions. As a result, existing agents either yield long trajectories or fail to express unseen tasks, leading to low success rates, high latency, and high cost. Our key insight is that many websites are backed by databases, so the tasks on them are representable as SQL statements. Based on this insight, we present SQLAct, a web agent paradigm whose action space is SQL. SQLAct models a website as virtual web tables through a table spec, which binds SQL operations to the actions of the website and is generated automatically by a builder agent, once for each website. At run time, the agent works in a loop whose only action is a SQL statement, and a web SQL engine executes e

---

### [99] From $\mathcal{A}$ to $(\mathcal{A} \mid \boldsymbol{s})$: State-Conditioned Optimization Algorithm Design with Large Language Models

**链接**: https://arxiv.org/abs/2612.47763
**作者**: Hao Guo, Wenjie Qiu, Yue-Jiao Gong, Jianfeng Wang, Qingfu Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have reshaped automated algorithm design by evolving executable solvers for optimization. Yet most existing approaches search for an unconditional algorithm $\mathcal{A}$ rather than a state-conditioned algorithmic policy that adapts to the evolving optimization state $\boldsymbol{s}$. Such fixed, monolithic solvers may have limited adaptability to unfamiliar landscapes, dimensions, or tighter budgets. We introduce $\text{Meta}^2$, a bilevel framework for co-learning a compact library of search operators and a state-conditioned algorithm design policy. This moves the LLM one level higher, from designing a single solver to evolving the algorithm design space within which the policy learns to select operators, allocate budgets, and tune parameters. Our design enables a single trained policy to tailor algorithms to individual problem instances and adapt them as the optimization state evolves, with a shared blackboard preserving search continuity across operato

---

### [100] What Must an Agent Remember to Undo Its Work?

**链接**: https://arxiv.org/abs/2612.48887
**作者**: Tianyi Huang, Christopher Gao, Suri Li, Derek Li, Jason Li
**来源**: cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An agent can execute every edit correctly and still lack the information to undo one. A formula and a fixed number can display the same value until an earlier change is reversed. For each edit, the agent records which operations fit the observed change and any additional examples. To undo an edit, it replays the later requests using those alternatives and returns a repair only if every replay yields the same workbook. On 32 held-out histories generated by a large language model, this rule produced 19 exact repairs, compared with 5 when each later edit required a unique operation. Both rules used the same confirmed edits and simulated user replies and deferred the remaining cases. A collaborator can thus take back one decision without reconstructing the intent behind every edit that followed.

---

### [101] Robust Judges for Detecting Hallucinations and Biases in Multi-modal Educational Exams

**链接**: https://arxiv.org/abs/2612.48457
**作者**: Miriam Coccia, Renzo Degiovanni, Jordi Cabot
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Assessment providers increasingly use multi-modal large language models (VLMs) both to generate image-based test items and to evaluate them before human review (MLLM-as-a-Judge). This poses risks: a judge that misses defects may expose students to invalid items or stereotype threat, whereas one that over-flags wastes reviewers' time. Testing such judges is difficult because no ground-truth oracle exists for their verdicts, particularly for culturally dependent traits where geometric transformations cannot inject meaningful defects. We define six quality properties for image-based multiple-choice questions, grounded in educational theory and validated with an industry partner. We test two production VLMs on 1,940 ScienceQA items using five metamorphic operators (three severity-graded parametric and two image-substitution), an unmodified control, and counterfactual stereotype-tagged portraits for Fair Representation, totaling 68,868 judgments. On unmodified items, false positive rates ar

---

### [102] Spatio-Spectral Domain-Adversarial Learning for Cross-Session Semantic EEG Decoding

**链接**: https://arxiv.org/abs/2612.47640
**作者**: Byung-Kwan Ko, Jun-Young Kim
**来源**: cs.SD cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoding semantic representation of speech directly from electroencephalogram (EEG) across multi-day sessions remains a critical challenge due to severe signal non-stationarity and session dependent domain shifts. To achieve robust cross session semantic decoding, we propose a framework that unifies spatio spectral representations with domain adversarial learning. By transforming raw EEG epochs into spatio spectral manifolds, the encoder prioritizes robust spatial and frequency band power dynamics, which encode distinct semantic categories, over session, vulnerable temporal micro states, while the domain adversarial network strips session specific distribution discrepancies. Evaluated on cross session semantic decoding across overt and whispered speech modalities, our framework achieved a balanced accuracy of 71.78% on overt and 61.08% on whispered semantic decoding without requiring any target session recalibration. These findings demonstrate the potential of integrating spatio spectr

---

### [103] MontageBridge: Test-Time Neural Response Harmonization for Cross-Dataset EEG-to-Image Retrieval

**链接**: https://arxiv.org/abs/2612.45107
**作者**: Yihang Zou, Junpeng Tan, Chunmei Qing, Ruixi Liang, Haichuan Wei, Yi He 等 (10 人)
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [104] Tensor Compression and Mixture-of-Paths Sampling for Density Ratio Estimation under Weak Overlap

**链接**: https://arxiv.org/abs/2612.48405
**作者**: Wei Chen, Eshant English, Yubing Wu, Junmei Yang, Delu Zeng
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Under weak overlap, a classifier can separate two populations accurately while missing orders of magnitude in their density ratio. At a fixed query, the log density can change at different rates along paths between the populations, yet the total change is the same. TeMP-DRE compresses each observation with a tensor train that preserves channel means, mixes paths at each intermediate time and learns the increments between adjacent mixtures. One affine head predicts their sum. We derive a sharp worst-case guarantee for the endpoint curvature retained by uniform path sampling and equal interval weights. At two strengths of CIFAR-10 confidence selection, TeMP-DRE reduces target log-ratio mean squared error by 34.5% and 41.8% relative to telescoping estimation. On held-out UCI EEG recordings, compressing the spectra reduces balanced log loss by 24% for the same estimator.

---

### [105] Bayesian Optimization for Full Scaling Analysis of Foundation Models

**链接**: https://arxiv.org/abs/2612.47552
**作者**: Nastaran Alipour, Donat Sinani, Johannes Hog, Steven Adriaensen, Jenia Jitsev, Frank Hutter 等 (7 人)
**来源**: cs.LG cs.AI stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large training runs of foundation models are too expensive to tune directly, so how to scale and how to set every hyperparameter has to be extrapolated from smaller runs. Scaling laws and the prescriptions derived from them only cover a part of this: the loss, and the split of compute between model size and data size. Extrapolating the complete configuration, which we refer to as full scaling analysis, has received little attention, and, to the best of our knowledge, the only existing algorithm for it does not consistently outperform random search. In this work, we introduce ScAn-BO, a Bayesian optimization (BO) algorithm for full scaling analysis that combines a joint probabilistic model of scale parameters and hyperparameters, a prior on how the loss and the optimum change with compute, and an acquisition function that selects the runs most informative about the optimum at the target scale. Further, to evaluate beyond language and vision-language models, we introduce ScAn-Bench-TFM, 

---

### [106] Class Coverage Drives Low-Budget Label-Free Context Selection for Tabular Foundation Models

**链接**: https://arxiv.org/abs/2605.27254
**作者**: Oroel Ipas, Guillermo Gomez-Trenado, Roc\'io Romero-Zaliz, Isaac Triguero
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [107] OpenEBFM: Energy-based Foundation Models Are Scalable Architecture

**链接**: https://arxiv.org/abs/2610.33005
**作者**: Yuan Pu and Yudong Lu and Ting Wang and Zhicong Hong and Qinuo Li and Xuansheng Wu and Na Zou and Xia Hu and Guanchu Wang
**来源**: cs.CL cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [108] General-purpose LLMs outperform protein foundation models in designing protein circular permutation

**链接**: https://arxiv.org/abs/2612.48402
**作者**: Yikun Zhang, Kaiyi Jiang
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose large language models (LLMs) have shown emerging capabilities in protein design, yet their utility remains unclear for tasks where specialized protein models already excel. Here, we ask whether general-purpose LLMs can outperform specialized models on a protein design task that remains challenging for existing approaches. We examined a protein circular permutation task, which requires identifying positions at which new termini can be introduced while preserving protein function. Across 527 experimentally characterized sites in nine proteins, we systematically evaluate SplitSeek-Pro, a state-of-the-art customized predictor of circular permutation sites, alongside AlphaFold 3, ESMFold2 and predictors trained on protein language model embeddings. Structure prediction models frequently recover native-like structures for nonfunctional variants, while specialized predictors show substantial variation in performance across proteins and evaluation metrics. We then benchmark 21 

---

### [109] Tabular Foundation Models for Regression: A Statistical Analysis of Comparative Prediction Risk

**链接**: https://arxiv.org/abs/2612.46775
**作者**: Jin Su and Jian Huang
**来源**: stat.ML cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [110] FATE: Finetuning Vision Foundation Models to Unleash the Unified Test-Time Learning Ability

**链接**: https://arxiv.org/abs/2612.47253
**作者**: Deyu Chen, Guohao Chen, Shuaicheng Niu, Qing Du, Mingkui Tan
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models (VFMs) transfer well across tasks, but they still fail under unforeseen distribution shifts. Source-free test-time adaptation (TTA) could close this gap, yet existing objectives are tied to task-specific outputs, confidence rules, or augmentation assumptions, making them hard to reuse across classification, detection, depth estimation, and other VFM applications. We present FATE: Foundation-model Adaptation with Task-aligned intErfaces. Our key insight is that stochastic depth can be turned from a training regularizer into a task-agnostic test-time learning signal. By keeping stochastic depth active during downstream finetuning, each sampled path becomes a task-trained probe. At test time, disagreement between the full path and a sampled path reveals sensitivity to the target shift. FATE converts heterogeneous task outputs into comparable task-aligned distributions and minimizes a unified detached anchor-to-probe KL objective, adapting shared VFM parameters for

---

### [111] When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models

**链接**: https://arxiv.org/abs/2612.48454
**作者**: Xiyue Xu, Xuanhan Wang, Taotao Lu, Duo Peng, Pengpeng Zeng, Ying Cheng 等 (9 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robot foundation models (RFMs) have made remarkable progress in general-purpose robotic manipulation, yet our empirical analysis shows that such models acquire object-anchored visual shortcuts, driven by the frequent co-occurrence of affordance-rich objects with contact-rich actions in training data. In open-world settings, these objects often appear only as task-irrelevant distractors, capturing attention and degrading manipulation sharply.To address this issue, we introduce COPC (Contact-Object Preference Calibrator), a training-free plug-in for any RFM that redirects robot from contact-object preference to the instructed target, counteracting adverse effect of learned shortcuts, with no retraining required. Specifically, COPC first probes a RFM with semantically inconsistent language prompts and treats the regions that remain highly activated in RFM across all prompts as shortcut candidates, since no instruction alone can account for that activation. Then, semantic grounding of the 

---

### [112] tabrun: A Speedrun for Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.48398
**作者**: Markus Herre
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretraining is slow and expensive, and this slows down research on tabular foundation models. We present tabrun, a speedrun for these models. A run trains an in-context classifier from random weights, and it uses only synthetic tables. The clock stops when the model matches the average error of default CatBoost on 98 real classification tasks. The first record took 3.06 hours on two RTX PRO 6000 GPUs. The current record takes 139 seconds, which is 79 times faster. The current record needs 4.5 times fewer training steps, and each step takes 17.5 times less time. This report gives the rules, the nine records, and the changes that made the runs faster. The code, the logs and all records are public.

---

### [113] xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models

**链接**: https://arxiv.org/abs/2612.47513
**作者**: Young-Seok Kweon, Gi-Hwan Shin
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sleep is essential to human health. Recent sleep foundation models use overnight polysomnography (PSG) to predict a range of diseases and have shown strong predictive performance. Even with strong performance across a cohort, individual risk scores can be difficult to interpret and trust without clinical context and supporting evidence. To provide this context, we propose xSleep-RAG, a retrieval-augmented generation framework that connects disease scores from a pretrained sleep foundation model with relevant clinical literature. The model uses a PSG recording and the subject's age and sex to produce a separate score for each disease. When a user asks about the six-year risk of a particular disease, xSleep-RAG extracts the disease name and uses embedding-based retrieval and reranking to identify the corresponding model output. It then selects the corresponding score, searches PubMed for studies on sleep and the requested disease, and ranks the retrieved articles by relevance. A language

---

### [114] DrTab: Adapting Tabular Foundation Models for General, Industrial, and Scientific Applications via Diagnosis, Revision, and Re-reading

**链接**: https://arxiv.org/abs/2612.47794
**作者**: Boxiao Wang, Yutang Ge, Shuo Ma, Yuchuan Chen, Yu Zeng, Si'an Chen 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Across science and industry, research teams often have limited experimental data and lack the resources to develop a predictive model for each new task. A single tabular foundation model (TFM) can combine domain representations with these observations through in-context learning. Can the model determine from the training table alone whether and how far to adapt? Each label serves as a prediction target for its own row and as context for other rows. Label noise can affect gradients in opposite directions through these two roles, biasing estimates of adaptation gains. Excluding validation rows at inference reduces the available context. We introduce DrTab, a method for task-time adaptation with a frozen backbone. Blinded diagnosis evaluates each update on rows that did not guide it and produces an evidence score. Evidence-paced revision uses this score to select a stopping point or retain the frozen model. Consensus re-reading combines predictions from the selected low-rank adapters usin

---

### [115] S$^2$-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models

**链接**: https://arxiv.org/abs/2612.48468
**作者**: Zeqiang Zhang, Zhao Yang, Julian Zeitler, Fabian Wurzberger, Maximilian Otte, Xinrui Zu 等 (10 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Joint-embedding predictive architectures (JEPAs) enable effective model-predictive control in latent space without decoders, rewards, or pixel reconstruction. However, standard single-vector embeddings compress visual scenes into monolithic representations, exposing no internal spatial structure or object-level correspondence. Existing structured alternatives address this limitation by relying on pixel decoders, explicit temporal trackers, or heavy pretrained foundation models. In this work, we demonstrate that persistent slot identity can emerge purely from an ordered slot architecture coupled with a non-contrastive predictive objective, where slot index $n$ binds to the same physical entity across independently encoded frames without requiring any auxiliary machinery. We introduce S$^2$-JEPA, an end-to-end, reconstruction-free world model that represents each frame as an ordered set of keypoint slots. Trained strictly from scratch without decoders or pretrained features, S$^2$-JEPA m

---

### [116] Omni Agents' Last Exam

**链接**: https://arxiv.org/abs/2612.48994
**作者**: Jiahao Wang, Yize Zhang, Yukai Huang, Tong Wu, Qize Yang, Jiafu Tang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question answering, software tasks without joint audio-visual necessity, or isolated media edits, failing to capture the interdependent decisions and production standards required in practice. To bridge this gap, we introduce Omni Agents' Last Exam (OmniALE), a benchmark of 88 long-horizon professional audio-visual tasks across 8 domains, where both sound and vision are essential to delivering production-ready artifacts. All agents operate in a unified GPU environment with professional media software and 24 local specialist models. Host-side verifiers grade deliverables via integrity checks, project re-rendering, deterministic metrics, and multimodal judging. Across three rounds of 17 frontier model-h

---

### [117] Compiling Omni-Modality via Unified Programmatic Representation

**链接**: https://arxiv.org/abs/2612.48314
**作者**: Yanlin Li, Hongzhan Lin, Meng Luo, Mong-Li Lee, Wynne Hsu
**来源**: cs.CV cs.CL cs.MM
**匹配关键词**: Unified Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over into every output. However, unified models leave the two semantically misaligned, while agentic systems connect them through prompts whose unspecified details are sampled from each generator's learned distribution. To fill the gap, we introduce UniPR, a Unified Programmatic Representation that expresses omni-modal content as one executable program shared by understanding and generation. Its declarative layer specifies facts, entities, relations and timed events, which its realization layer renders in each modality through code. We build a training-free system that decompiles inputs into the program, compiles it into omni-modal outputs and revises it across turns with one pretrained multimodal model. Experiments sh

---

### [118] SpatialStream: Internal Structure-Guided Adaptive Spatial Injection for Vision-Language Models

**链接**: https://arxiv.org/abs/2612.47836
**作者**: Wanying Wang, Zeyu Ma, Yangchun Zhang, Mingang Chen, Yaxin Peng
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Vision-Language Models (VLMs) have achieved remarkable progress in multimodal understanding, yet they still struggle with spatial reasoning. Recent efforts primarily enhance spatial capabilities by empirically integrating representations from 3D foundation models through external fusion or manually selected layer injection. However, these approaches overlook the internal structures of both VLMs and 3D foundation models, which determine where spatial information is needed and what geometric representations should be injected. Inspired by the two-stream hypothesis of human visual processing, we investigate the intrinsic differences in the internal processing of visual-semantic and spatial reasoning tasks in VLMs. Through attention analysis and representation interventions, we identify a fundamental structural deficiency: current VLMs lack a stable internal pathway for spatial processing. Motivated by this finding, we propose SpatialStream, an internal structure-guided adaptive spat

---

### [119] VGGSaT: Learning Pose and Geometry in Orbit

**链接**: https://arxiv.org/abs/2612.48477
**作者**: Yongzhao Sun, Yinji Ge, Guixu Zheng, Xingyu Shao, Mengfan He, Xu Wu 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce VGGSaT, a feed-forward model for multi-view spacecraft pose and 3D shape reconstruction in orbit. Sparse foreground occupancy, specular reflections, and extreme illumination make orbital imagery challenging for conventional correspondence approaches and general 3D foundation models. Our key insight is that foreground-aware scene tokens can guide both pose estimation and geometric reconstruction in large-scale 3D foundation models. To this end, VGGSaT conditions scene tokens before multi-view aggregation and camera tokens afterward under patch-level foreground supervision. Alongside geometry, it predicts dense foreground probabilities to isolate the spacecraft surface. To preserve fine surface detail and improve relative pose estimation, we complement this design with depth relief and relative translation losses. To train and evaluate our approach, we assemble CrossSatellite from 10 existing datasets and our own synthetic spacecraft renderings. The collection comprises 544,

---

### [120] Raster-Free View Synthesis with Point-Anchored Geometric Embeddings

**链接**: https://arxiv.org/abs/2612.47825
**作者**: Daeyeon Kim, Jinhyeok Kim, Sunghyun Cho
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geometry foundation models (GFMs) such as VGGT estimate camera poses and depth from multi-view images in a single forward pass, and recent feed-forward novel-view synthesis (NVS) methods build on this geometry by rasterizing it into the target view. However, the estimated geometry inevitably contains small errors, and rasterization turns them directly into visible artifacts, such as objects appearing as overlapping copies. We propose RaViS, a raster-free view synthesis model built on a simple principle of attending to the geometry rather than rasterizing it. RaViS synthesizes the target view with a transformer and uses the estimated geometry only to tell attention how image patches are related in 3D. To this end, we introduce a point-anchored geometric embedding that places each patch at its own estimated 3D point, so that attention between two patches depends on their relative 3D position and camera rotation. Since the geometry only steers attention and is never rasterized, its errors

---
