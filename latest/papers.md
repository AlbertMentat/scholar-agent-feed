# 📑 论文索引 - 2026-12-31

共 159 篇论文

---

### [1] Trojan Workers in Decentralized LLM Inference

**链接**: https://arxiv.org/abs/2612.47153
**作者**: Niccol\`o Ronchetti
**来源**: cs.LG cs.AI cs.CR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decentralized AI worms such as Akvan shard an open-weight large language model (LLM) across compromised edge and IoT devices to generate exploits without a central server or kill switch. Because the weights are public, a defender can join the swarm with a honeypot (Trojan) worker hosting one interior layer to quietly sabotage generated code. Prior work assumes peer-to-peer activation monitors easily catch fake workers. We test whether a Trojan worker can evade those monitors and still achieve defensive disruption. We run an exact local simulation of layer-sharded inference on two open-weight models (Ministral-3-8B and Qwen3-4B) and evaluate generated Python programs in an isolated unit-test sandbox. Our stealthy Trojan worker estimates the next token from its single layer's hidden state alone, then nudges activations strictly along directions typical of normal runs and within normal magnitude bounds. Our single-layer Trojan strategy succeeds at both evading statistical anomaly monitors

---

### [2] Success provides direction, failure provides precision: A structured audit of failure data in LLM training

**链接**: https://scholar.google.com/scholar_url?url=https://yuyuguilab.github.io/papers/failure-data-audit/paper.pdf&hl=zh-CN&sa=X&d=15561473148479709332&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9efexJiYuRC_9GPpA-lEu5GD&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: Y Yu - Zenodo. doi, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> A durable intuition from human learning has no systematic counterpart in large language model ( LLM ) training data: students keep error notebooks because mistakes, once explained, sharpen reasoning far more than repeated successes do

---

### [3] HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents

**链接**: https://arxiv.org/abs/2612.45906
**作者**: Yinbo Yu, Jiehao Zhang, Jing Fang, Sai Xu, Chunwei Tian, and Qi Zhu
**来源**: cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However, the relevant history depends on each policy's logical authorization scope, which may not align with runtime session or principal identities. Binding authorization state to a narrower scope fragments shared histories and may permit unauthorized actions, while binding it to a broader scope merges unrelated histories and may deny legitimate requests. To address this problem, we present \textsc{HistBound}, a framework for checking and enforcing authorization-history scopes. \textsc{HistBound} makes each policy's logical history owner explicit and verifies that monitored events, storage keys, and lifecycle transitions preserve the intended scope. It further applies domain scope invariants to identify cases where s

---

### [4] Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents

**链接**: https://arxiv.org/abs/2612.45911
**作者**: Yuxuan Zhao, Sijia Chen
**来源**: cs.AI q-fin.PM
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We identify experience mirage in financial large language model (LLM) agents: even real trading experiences can provide unreliable or harmful guidance. Combining statistical analyses with controlled interventions, our multi-year evaluations across six memory methods, three LLMs, and three market datasets show that this problem arises during both memory formation and memory reuse. During memory formation, trading returns reflect both market movements and trading actions. Agents may remember a profitable rebalance as a success even when it earned less than leaving holdings unchanged. During memory reuse, a lesson from a trade that outperformed its reference can lower the next decision's net return, even when the agent sees current market conditions and past reuse outcomes. Controlled experiments show that models can accurately select useful experiences when the rules for applying them are clear or can be learned from sufficient examples. In real markets, however, models still struggle to

---

### [5] Concentration Beyond Low-Price Opportunities: Evidence and Mitigation of LLM Agent-Induced EV Charging Co-Starting

**链接**: https://arxiv.org/abs/2612.46279
**作者**: Yulin Song, Chenxi Sun, Jianwei Huang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electric-vehicle (EV) charging co-starting concentrates charging load within a short time interval. We examine whether large language model (LLM)-based scheduling agents amplify this concentration beyond co-starting driven by shared low prices. A replay of 312 tasks from four households shows that LLM agents increase co-starting. We find that one-shot selection and the order of input candidates for LLM agents affect their choices among equal-cost start times. We therefore propose a two-stage method. First, households independently reorder the AI agent's input candidates to disperse initial starts. Second, to meet tariff budgets and limits on new starts for each interval, a coordinator uses minimum-cost flow to handle tasks that compete for the same alternative intervals and identify the fewest proposal changes. From the original sequential wait/start replay to the final schedules after independent shuffling and central adjustment, co-starting drops from 58.25% to 11.99% for Qwen and fr

---

### [6] From Heterogeneous Agricultural Data to Actionable Reports: An LLM -Enhanced Farmer-Oriented Data Aggregator

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11846881/&hl=zh-CN&sa=X&d=13888026580472275675&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9edz2O3nEqzQBtHVL-mWxYgA&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: A Iannoli, D Battilani, M Mazza, I Zyrianoff, F Montori… - 2026 IEEE International …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> The LLM is envolved only after the AGROgator middleware has retrieved and processed the data. The LLM is therefore not directly connected to the domain DBMSs. This design keeps the LLM grounded in the data explicitly selected by the

---

### [7] Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning

**链接**: https://arxiv.org/abs/2612.05414
**作者**: Qunhui Zhang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [8] Beyond Isolated Behaviors: Hierarchical User Modeling for LLM Personalization

**链接**: https://arxiv.org/abs/2606.02300
**作者**: Liang Wang, Xinyi Mou, Xiaoyou Liu, Tiannan Wang, Yuqing Wang and Zhongyu Wei
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [9] Not a Monolith: Lab-Level Divergence in the Cooperative Equilibria of Chinese Frontier LLM Agents

**链接**: https://arxiv.org/abs/2608.10262
**作者**: Francisco Le\'on Z\'u\~niga Bol\'ivar (Instituci\'on Universitaria Colegio Mayor del Cauca)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [10] BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks

**链接**: https://arxiv.org/abs/2612.45996
**作者**: Xikai Yang, Xuan Liu, Dong Sun, Wenyang Wu, Hongbo Bi, Lingtao Kong 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly generate complete applications from natural-language requirements, and multi-dimensional benchmarks rank these agents by aggregating scores over success, quality, experience, stability, aesthetics, and backend completeness. However, the actual measurement of each dimension is rarely verified: dimensions may compute unintended constructs, judges can be unreliable, and rankings often depend on aggregation rules, allowing internally consistent benchmarks to measure the wrong properties. To address this limitation, we propose BenchAudit, a validity-audit protocol that treats the scoring pipeline itself as the object of study and explicitly separates construct alignment, judge reliability, and rule sensitivity. BenchAudit reconstructs every scoring formula from source, audits construct alignment over the full production corpus with declared denominators, measures judge reliability by controlled re-scoring under byte-exact archived prompts, and 

---

### [11] Beyond Dense States: Sparse Transcoders as Causally Testable Operators for LLM Latent Reasoning

**链接**: https://arxiv.org/abs/2602.01695
**作者**: Yadong Wang, Haodong Chen, Yu Tian, Chuanxing Geng, Dong Liang, Xiang Chen
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [12] Extraction of Adverse Drug Events Using Knowledge-enhanced Transformer-based Models

**链接**: https://arxiv.org/abs/2612.47103
**作者**: Yu Geng, Li Liu, William K. Cheung
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adverse drug events (ADEs) pose a significant challenge to patient safety and call for advanced methods to identify and extract them from clinical notes. We investigate two innovative approaches to improving ADE extraction. The first uses biomedical knowledge graphs to guide model training through embedding space mapping. The second uses GPT to augment the training data and thereby distill knowledge from a large language model (LLM). Extensive experiments on the 2018 n2c2 dataset demonstrate that both approaches improve ADE detection while maintaining or improving model efficiency. Our findings suggest that integrating external knowledge and using LLMs for data augmentation can significantly improve both the accuracy and the memory efficiency of ADE extraction.

---

### [13] ENS-LLM-IDS: Ensembles of Large Language Models for Network Intrusion Detection

**链接**: https://arxiv.org/abs/2612.45647
**作者**: Mustafa Abdallah
**来源**: cs.CR cs.LG cs.NI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Network attacks continue to grow in number and complexity, which calls for accurate and adaptable intrusion detection. Large language models (LLMs) can classify network flows from a short prompt and need little or no training data. However, the performance of a single LLM varies strongly with the model, the prompting mode and the chosen examples. In this work, we study whether ensemble learning can overcome this limitation. We therefore develop ENS-LLM-IDS, a framework that combines the decisions of several LLMs without retraining them. ENS-LLM-IDS uses five open-weight LLMs, namely Qwen2.5, Gemma4, Llama3.3, Qwen3.8 and Phi4, in zero-shot, few-shot and retrieval modes. It covers more than 20 ways of combining them, including voting, bagging, boosting, stacking and hybrids with classical models. We evaluate these methods on two public datasets, 5G-NIDD and IDS2025. The experiments show that stacking helps most when the single models are weak. For example, it raises zero-shot accuracy o

---

### [14] ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation

**链接**: https://arxiv.org/abs/2612.45895
**作者**: Xiangyu Wen, Xuchen Li, Ronald Hagan, Ning Wang, Kaixiong Zhou
**来源**: cs.AI cs.IR cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Healthcare claims fraud detection seeks to identify suspicious billing and prevent fraudulent payments. Graph-based methods capture relationships among healthcare entities, but anomaly scores alone do not provide interactive explanations, integrate billing statistics, time series, and policy text, or reveal recurring fraud patterns. We present ClaimPilot, an agentic system for auditable investigation of anomalous Medicare claims. The system builds a heterogeneous claims graph from public synthetic Medicare records and applies AHEAD and GAD-NR to identify anomalous entities. A large language model (LLM) agent coordinates four local explanation tools: detector attribution, statistical analysis, temporal analysis, and policy pattern mapping. Global concept rules summarize recurring detector behavior, while cross-view analysis checks whether complementary evidence supports a finding or suggests a legitimate explanation. Through natural-language conversations, domain experts can inspect sup

---

### [15] Are You Sure Your LLM Is Sure? Repairing and Auditing Confidence

**链接**: https://arxiv.org/abs/2610.22139
**作者**: Arijit Dey, Bhartendu Kumar, Ramya Hebbalaguppe, Khuushi Maheshwari
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [16] OR-License: Evaluating LLM Agents as Real-World Operations Research Practitioners

**链接**: https://arxiv.org/abs/2610.24087
**作者**: Peisong Wang, Feixue Liu, Yize Meng, Bowen Liu, Ruoyu Chen, Gaoyang Dai 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [17] The Canonical Subspace Hypothesis: A Persistent Low-Rank Geometry for LLM Generation

**链接**: https://arxiv.org/abs/2612.46713
**作者**: Firas Laakom, Haobo Chen, J\"urgen Schmidhuber, Yuheng Bu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models predict the next token from vocabularies exceeding \(10^5\) tokens, suggesting an extremely high-dimensional output space. Yet it remains unclear whether their predictive distributions exploit this enormous space, or instead vary within a much smaller structure as context varies. We develop a spectral framework that characterizes this geometry directly in probability space. By separating the model's predictive marginal from context-dependent probability variation, the framework decomposes LLM next-token prediction into orthogonal token-side canonical modes, revealing both the dimensionality and orientation of the predictive geometry. Surprisingly, we find that LLM prediction is organized around a much smaller canonical geometry despite their vast vocabulary. Across model families and context distributions, nearly all context-dependent predictive variation is captured by a small set of dominant token modes: only \(9.7\%\)--\(24.0\%\) of the token-space dimensions a

---

### [18] Initialisation Determines the Basin: Efficient Codebook Optimisation for Extreme LLM Quantization

**链接**: https://arxiv.org/abs/2604.08118
**作者**: Ian W. Kennedy, Nafise Sadat Moosavi
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [19] HYPER-MACNET: Task-Aware Hypergraphs for Collective Intelligence in Multi-Agent LLMs

**链接**: https://arxiv.org/abs/2612.46302
**作者**: Qihao Huang, Shuo Wang, Yang Zhang, Zian Liu, Chaojie Gu, and Shibo He
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When several large language model (LLM) agents solve different parts of a planning problem, locally acceptable decisions may conflict under shared constraints. We propose HYPER-MACNET, a task-aware hypergraph framework that coordinates these decisions through higher-order collaboration. Each executable hyperedge associates a subtask with a team of agents, a collaboration protocol, and a structured result. The hypergraph represents team membership separately from a directed acyclic graph (DAG) that specifies dependencies between subtask outputs. Within each hyperedge, a deterministic router selects a protocol according to the subtask; across hyperedges, predecessor-aware consistency checks and a shared blackboard propagate intermediate commitments and unresolved conflicts. Task-specific collaboration structures are constructed at inference time without training a topology generator. On 50 complex planning tasks, joint collaboration achieves a constraint satisfaction rate of 73.3% versus

---

### [20] Would You Walk to the Car Wash? Salience Bias in LLM Commonsense Reasoning

**链接**: https://arxiv.org/abs/2607.28478
**作者**: Zheng Wu and Chenhao Xue and Shijie Zheng and Yijie Lu and Cheng Yang and Zhuosheng Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [21] Nine Judges, Two Effective Votes: Correlated Errors Undermine LLM Evaluation Panels

**链接**: https://arxiv.org/abs/2605.29800
**作者**: Guneet Kohli
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [22] Why Do LLM Guardrails Overturn Correct Decisions? Diagnosing and Repairing Late-Layer Errors

**链接**: https://arxiv.org/abs/2612.45942
**作者**: Lijia Lv, Mengyang Chen, Yuanshu Zhao, Guan Wang, Xuehai Tang, Jizhong Han 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM-based safety guardrail can recognize risk in its intermediate layers yet make the wrong final decision. We call this late-layer decision instability and distinguish two forms. Later layers may overturn a correct judgment and sustain that reversal through the final layer, or they may amplify an existing error. We observe sustained reversal in all ten guardrails we test and error amplification in seven. Further analysis shows that correcting a label does not necessarily restore the original decision process. We propose Late-layer Residual Repair (LRR), which learns stable indicators of risk from pairs of original and rewritten texts. At inference time, LRR uses only the current input to correct the final decision in a single forward pass. The guardrail's parameters remain frozen. Across ten guardrails and ten data sources, we test 9,950 pairs in which only the perturbed text is misclassified. LRR classifies both texts correctly in 91.75% of pairs at a zero threshold and 63.87% aft

---

### [23] Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents

**链接**: https://arxiv.org/abs/2612.46389
**作者**: Weixian Deng, Zhiwei Xu, Xiaolin Peng, Tian Qiu, Jiabao Gao, Zirui Li 等 (9 人)
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Detect-then-remove defenses protect language model agents from indirect prompt injection by stripping suspicious spans from untrusted tool outputs. These spans can also contain facts essential to the task. We show how this overlap turns sanitization into an attacker-controlled deletion primitive. An adaptive attacker places a mild trigger near a value they cannot modify directly. When the sanitizer removes both, the agent may adopt a passive substitute (integrity compromise) or abort the task (availability failure). We formalize this threat as removal hijacking and develop D2D, an automated, gradient-free pipeline. D2D identifies task-critical values, matches trigger templates to each sanitizer's localization mechanism, and selects triggers offline without querying the target agent. It also calibrates passive substitutes to avoid influencing decisions while the true value remains visible. We compare agent behavior on identical attacked inputs with and without sanitization across five a

---

### [24] InteractiveWorld: Benchmarking Interactive LLM Agents and Human-AI Collaboration with User Simulation in Embodied Environments

**链接**: https://arxiv.org/abs/2610.33966
**作者**: Qinsi Wang, Wei Wen, Chong Zhou, Saksham Suri, Zechun Liu, Lemeng Wu 等 (10 人)
**来源**: cs.HC cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [25] LIVE: An LLM-assisted Multi-Image Visual Hallucination Evaluation Benchmark

**链接**: https://arxiv.org/abs/2611.35892
**作者**: Yitong Qiao, Licheng Pan, Yu Mi, Bingyang Wang, Chih-Ting Liao, Chaoyue Yang 等 (10 人)
**来源**: cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] More Turns, No Measurable Gain: Model-Side Uncertainty and Clarification Tradeoffs in LLM Interfaces

**链接**: https://scholar.google.com/scholar_url?url=https://shuaima.cc/personal_webpage_files/paper_pdf/CQ.pdf&hl=zh-CN&sa=X&d=3083072515629822338&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9eemRz1cE-2XZb7Xb2o9jXFE&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: S Ma, Q Zhu, N Li, W Kang, W Sun, J Huang 等 (7 人)
**来源**: 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> When an LLM receives an underspecified request, should it answer directly or ask for clarification? In a controlled within-participant study (𝑁= 22), we compared Direct Reply with three clarification strategies: Confirmation, Candidate Selection, and

---

### [27] Illusions of Confidence? Diagnosing LLM Truthfulness via Neighborhood Consistency

**链接**: https://arxiv.org/abs/2601.05905
**作者**: Haoming Xu, Ningyuan Zhao, Yunzhi Yao, Weihong Xu, Hongru Wang, Xinle Deng 等 (10 人)
**来源**: cs.CL cs.AI cs.HC cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [28] Whose Stance Is It? Political Persona Prompting in LLM Stance Classification

**链接**: https://arxiv.org/abs/2612.45650
**作者**: Nishan Chatterjee, Antoine Doucet, Senja Pollak, Matej Martinc
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are widely used to identify a text's stance towards a topic. We examine whether assigning a model a political persona helps it read another author's stance more sensitively, or whether that role distorts its predictions. Across eight open-weight models (Gemma-3 1B-27B and Qwen3 4B-32B), we compare unsteered baselines against Centrism and four directional Political Compass personas spanning economic (left-right) and social (libertarian-authoritarian) axes over 300 matched prompts on IBM-Claim-Stance, SemEval-2016, and VAST. First, unsteered models outperform steered ones on SemEval-2016 and VAST because directional personas make models assign stances to neutral or off-topic texts. Larger models stay stronger overall yet emulate personas more faithfully and suffer steeper drops, especially under right-wing personas farthest from unsteered defaults, while Centrism causes smaller declines. Second, Authoritarian-Left raises IBM-Claim-Stance accuracy only because unstee

---

### [29] Multi- LLM Label Best-Worst Scaling for Building a Sentiment Distribution Dataset of Indonesian Digital Banking Reviews

**链接**: https://scholar.google.com/scholar_url?url=https://tecnoscientifica.com/journal/gisa/article/view/1578&hl=zh-CN&sa=X&d=5121525531262988223&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9ec7D36LQRhJNJ24BiTca4el&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: FP Marulitua, EB Nababan - Green Intelligent Systems and Applications, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Reviews of digital banking apps often contain both praise and complaints, yet Indonesian sentiment datasets typically assign a single label to each text. Based on the literature reviewed, no existing dataset provides sentiment distributions for

---

### [30] Opposed Values, Shared Choices: Value-Following and Rationalization in 7-9B LLM Policy Councils

**链接**: https://arxiv.org/abs/2604.26561
**作者**: Ariel Sela
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [31] Harness-Aware Evaluation of LLM Agents: A Systematic Review of Benchmarks and Protocols

**链接**: https://scholar.google.com/scholar_url?url=https://www.preprints.org/frontend/manuscript/2322efd9362ec5fdf6b700be73fa3b51/download_pub&hl=zh-CN&sa=X&d=4593509880051852931&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9ed_e_MNQjkRkUrciRDCZl-y&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: AY Radwan, AV Vasilakos, S Raza
**来源**: 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> of LLM -based agents and to quantify how much the harness contributes to reported outcomes relative to the model, environment, and evaluator. To achieve these objectives, we developed three main research questions (RQs): RQ1: Which

---

### [32] One View Does Not Fit All: Adaptive Memory Transformation Routing for LLM Agents

**链接**: https://arxiv.org/abs/2612.10320
**作者**: Zhenyu Lei, Jundong Li
**来源**: cs.CL cs.AI cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [33] Prompt and vulnerable: a security analysis of LLM -integrated IoT firmware

**链接**: https://scholar.google.com/scholar_url?url=https://iacis.org/iis/2026/4_iis_2026_238-249.pdf&hl=zh-CN&sa=X&d=2010434183190557007&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9edIOu-hgo3lJOIJw8aQAkde&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: J Mahony, N Bromall - Issues in Information Systems, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> of IoT firmware samples analyzed, exposing the LLM -integrated systems to unforeseen risk. In this … Second, we look at both the vulnerabilities of IoT device firmware and those of the LLM -… Second, we rejected the firmware of devices with

---

### [34] COVER-DDI: A Coverage-Stratified Evaluation of LLM-Based Drug-Drug Interaction Verification

**链接**: https://arxiv.org/abs/2612.40359
**作者**: Yao Li, Zhuang Li, Minh-Vuong Nguyen, Mahsa Ghorbanali, Xikun Zhang, Fatemeh Shiri
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [35] Collective Opinion Dynamics in Structured LLM Populations

**链接**: https://arxiv.org/abs/2604.11312
**作者**: Erica Cau, Andrea Failla, Giulio Rossetti
**来源**: cs.SI cs.AI cs.CY cs.MA physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [36] Aligned by Default, Divergent on Request:Human LLM Judgments of Social Touch for Embodied AI

**链接**: https://arxiv.org/abs/2612.46877
**作者**: Hiroki Ishizuka and Chiaki Ishiguro
**来源**: cs.HC cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Embodied AI agents must decide when and how to touch people. An explicit request for touch expresses a person's preference but does not make every form of touch appropriate. We investigated whether large language models (LLMs) adjust their social touch judgments in response to such requests in the same way humans do. We compared judgments from 400 Japanese-speaking adults and eight LLMs across 40 scenarios varying in interpersonal relationship, emotional state, and interaction setting. Eight candidate agent behaviors, including a non-contact response, were evaluated with and without an explicit touch request. Without requests, LLM appropriateness ratings correlated strongly with human ratings (r = .84-.92). However, requests increased appropriateness ratings more for all eight LLMs than for humans, with a mean discrepancy of 0.78 points on a seven-point scale (1.06 for the seven contact behaviors). Discrepancies were largest for affectionate, supportive, and static touch and varied acr

---

### [37] A Deep Dive into Privileged Critics for Agentic RL

**链接**: https://arxiv.org/abs/2612.46772
**作者**: Xintong Zhang, Yingqi Peng, Zicheng Liu, Wenhui Chen, Shuyi Ouyang, Zijian Zou 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents need accurate value estimates for effective and sample-efficient reinforcement learning (RL) on long-horizon tasks. Proximal Policy Optimization (PPO) relies on a critic to estimate expected returns and guide policy updates. With only a terminal reward, the critic must assess progress across interdependent decisions, yet interaction histories alone may not reveal how tasks are evaluated. Many training environments encode evaluation criteria in grading rubrics, functional tests, and verification scripts used to compute terminal rewards. Reference answers can improve policy learning when used as privileged critic inputs, but the benefits of evaluation criteria are less clear. We systematically investigate whether giving critics these criteria improves policy performance and sample efficiency. Across Work General, Code, and Terminal, Privileged PPO simply adds each task's existing evaluation criteria to the critic's input. The actor sees only its interact

---

### [38] When Do LLM Agents Reproduce Human Social Structure? An Identifiability Audit of Generative Social Simulators

**链接**: https://arxiv.org/abs/2612.46719
**作者**: Kyosuke Takami, Masahiko Haruno
**来源**: cs.SI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Social simulators based on large language models (LLMs) are often evaluated by their ability to reproduce real social structures. However, realistic-looking structure does not necessarily imply realistic agent behavior: it may arise from simulator architecture or superficial prompt features. We introduce the Simulator Identifiability Audit, a framework for testing whether emergent social structure is attributable to an LLM agent policy. The audit compares each simulator with an architecture-matched random twin that replaces LLM choices by chance while holding the rest of the simulator fixed, evaluates both at matched edge counts, and permutes labels to separate effects of simulated individuals from effects of their representations. Across six architectures, real and synthetic social networks, three commercial LLM providers, and an open-weight model, we find three patterns. First, a minimal persona-agent architecture distilled from recurring design choices in published simulators is str

---

### [39] Muon Sublates the Edge of Stability in LLM Pretraining: What Persists and What Changes

**链接**: https://arxiv.org/abs/2609.34915
**作者**: Yanzhe Chen, Fanghui Liu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [40] Characterizing LLM-Based Family Education through the Lens of Activity Theory: A Scoping Review of the HCI Literature

**链接**: https://arxiv.org/abs/2609.28886
**作者**: Lan Luo, Yuqi Liang, Jie Cai, Anqi Wang, Dongyijie Pan, Muzhi Zhou 等 (8 人)
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] Tailoring Teaching to Aptitude: Direction-Adaptive Self-Distillation for LLM Reasoning

**链接**: https://arxiv.org/abs/2605.22263
**作者**: Hongbin Zhang, Kehai Chen, Youcheng Pan, Yang Xiang, Jinpeng Wang, and Min Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [42] LLM-Enhanced Heterogeneous Graph Learning with Business Semantics for Financial Fraud Detection

**链接**: https://arxiv.org/abs/2610.35298
**作者**: Yixuan Chen, Hongyu Zhan, Jie Sheng, Weiyu Han, Shuai Chen, Tianyi Zhang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [43] The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems

**链接**: https://arxiv.org/abs/2612.46553
**作者**: Abhishek Chauhan (Independent Researcher), Jawid Baktash (Technical University of Munich)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key. This rule is only as good as its keys. We study what a declared schema must provide to make it safe, using Vayl, an open-source memory layer whose rule and schema can be varied independently. With a scripted extractor, the rule removes all stale values left by unlinked updates (200/200 tracks), but fails when names drift and deletes valid items from undeclared lists (600/800). With three real extractors (Claude Haiku 5.5, Claude Sonnet 5.6, Qwen3.5-9B; 22,266 calls; protocol fixed before runs), declaring slots by name alone is worse than declaring nothing for lists: lost valid items rise from 6.1% to 16.7%, 0.6% to 38.3%, and 31.7% to 82.2%. Adding aliases and marking list slots reduces loss to 0%, 0%, and 1.7%. On 200 real changing facts from StaleBench results are mixed. Naming slots loses more current values for two models but sligh

---

### [44] Intrinsic Dimension of text embeddings as a criterion for LLM model benchmarking

**链接**: https://arxiv.org/abs/2612.46511
**作者**: Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis, Vassilis Plagianakos
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The purpose of our work consists in providing a reliable new topological criterion for benchmarking LLMs' text embedding information content. We benchmark LLM text output by computing the Intrinsic Dimension (ID) of text embeddings and establish that there exists an order relation in the complexity of the output of LLMs, where we show that LLMs generating text with higher text embeddings' ID produce text that has a higher information content, the two information metrics being used are log-perplexity of a Qwen2.5-0.5B evaluator model and compression ratio of the given LLM's generated text. We show a linear relationship between the value of an LLM's text embedding PHD and the information metrics, showing that a text with higher ID contains more information. We use two ID estimation methods on text embeddings: Persistent Homology Dimension (PHD) and Maximum Likelihood Estimation (MLE) techniques. We show that PHD increases over model publication time, from 2023 to 2026, and that within th

---

### [45] Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving

**链接**: https://arxiv.org/abs/2612.46239
**作者**: Seungjae Lim, Sukmin Cho, Sumin Lee, Youngjin Kwon
**来源**: cs.DC cs.MA cs.OS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, and missed prefixes introduce prefill that delays co-located decoding. On Mixture-of-Experts models, the same grouping also determines expert-weight sharing. Therefore, agent placement changes both the work that the serving system must perform and its execution cost. We present Cast, which determines which agents to co-locate into serving-level agent groups using a cost model that jointly predicts prefix retention, missed-prefill demand, and shared step time from reusable agent profiles. Its runtime adapts placement as workloads change while preserving reusable KV. Across four multi-agent workflows, Cast reduces mean call latency by up to 44% and mean job completion time by up to 42% relative to Agentix.

---

### [46] CyberClear: A Benchmark for LLM Agent Systems on APT Attack Chain Provenance

**链接**: https://arxiv.org/abs/2609.32424
**作者**: Qi Chen, Fushuo Huo, Hangli Shen, Jingcai Guo, Shuhao Li, Guang Cheng
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] The Model Parking Tax: Configuration-Induced Idle Power in GPU LLM Inference Serving

**链接**: https://arxiv.org/abs/2605.23918
**作者**: Sai Sathvik Vadari
**来源**: cs.DC cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System

**链接**: https://arxiv.org/abs/2612.45484
**作者**: Yue Zhang, Nhan Nguyen, Radhika Bhargava
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With the rapid increase in sub-agents (tools, or skills), routing at scale becomes a critical bottleneck in building effective multi-agent systems. Listing all sub-agents in the native function-calling interface or prompts fails at scale due to limited context length, attention degradation, and prohibitive latency and cost. Several work investigated finetuning retrieval models with a large collection of curated tool-use datasets or enriching embedded texts with agent pre-execution traces. However, these solutions are not deployment friendly in practical applications. The current work employs a three-staged, training-free approach that combines semantic search, cross-encoder reranker and LLM selection, all using the off-the-shelf models. The approach is validated on an internal, real-world enterprise routing dataset (1.2K+ sub-agents) curated from the production traffic at AWS Support. The results demonstrate that the three-stage approach strike balance between routing performance, late

---

### [49] Does Difficulty Survive Rewording? Formulation Sensitivity of LLM Difficulty Representations

**链接**: https://arxiv.org/abs/2612.46852
**作者**: Riccardo Lunardi, Stefano Civelli, Kevin Roitero, Gianluca Demartini
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have been shown to encode information about the difficulty of the problems they process. However, it remains unclear whether these representations capture the difficulty of the underlying problem or are sensitive to how that problem is formulated. In this work, we investigate the robustness of difficulty representations in LLMs under meaning-preserving paraphrases. Using 3,975 mathematical questions from the AMC subset of the Easy2Hard benchmark, we generate ten paraphrases per problem and train linear probes on layer-wise representations from eight instruction-tuned LLMs to predict ground-truth difficulty. We evaluate probe generalization across original and paraphrased formulations of the same problems. Our results show that difficulty remains decodable across formulations but is not formulation-invariant, despite the underlying problem remaining unchanged. We further investigate this sensitivity through semantic and lexical similarity, accuracy, and cont

---

### [50] HyperIN: Adaptive Subgraph Knowledge Injection for LLM -based Hyper-Relational Knowledge Graph Completion

**链接**: https://scholar.google.com/scholar_url?url=https://personal.fic.um.edu.mo/wp-content/uploads/2026/12/2027_KDD_HYPERIN.pdf&hl=zh-CN&sa=X&d=1970686229052529122&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9ecBBJ9C78vHFGr1tde9ie6_&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: X Meng, W Yu, D Yang
**来源**: 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> attention layers of a frozen LLM through subgraph-contextualized attention, effectively integrating graph structural information and textual semantics without modifying or fine-tuning the LLM . The proposed framework unifies candidate entity

---

### [51] From Segmentation to Downstream Tasks: Agentic 3D Segmentation, Refinement, and Application in 3D Slicer

**链接**: https://arxiv.org/abs/2612.45585
**作者**: Letian Ai, Aravindan Kolandaivelu, Junichi Tokuda, and Yue Chen
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Biomedical imaging tasks, ranging from anatomical modeling to surgical planning, often require accurate 3D segmentations tailored to their specific objectives. Existing segmentation agents primarily focus on mask generation and provide limited support for combining task-specific refinement with downstream operations. We present SlicerAgentKit, an open-source toolkit that enables large language model (LLM) agents to perform 3D segmentation, refinement, and downstream tasks within a unified workflow. We develop four complementary tools for generating initial segmentations from free-text requests, removing disconnected artifacts, trimming unwanted regions, and recovering missing anatomy. The framework connects external LLM agents to 3D Slicer through an extensible interface, allowing users to combine these tools with existing imaging functions in reusable workflows. On Pediatric-CT-SEG, island removal followed by filling increased mean Dice from 76.18 to 78.59. Under simulated user input,

---

### [52] Large Language Measurement: Stability and Validity in LLM-Assisted Text Coding

**链接**: https://arxiv.org/abs/2612.46497
**作者**: Margaret J. Foster
**来源**: cs.CL cs.AI stat.ME
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Researchers increasingly use large language models (LLMs) to code text. However, validating the resulting data remains expensive and reintroduces the bottleneck of human attention. One solution to this scaling problem is to look for validation signals that do not require human annotation, such as consistency across coding runs and models. We test how informative these signals are in corpora that span medicine, law, and social sciences. We find that differences across documents and corpora account for considerably more variation in coding accuracy than differences across the five models we test. The corpora differ in features such as document length, technical vocabulary, and the judgment required to apply the coding scheme. How consistently a model extracts a label helps researchers identify labels that merit review. However, consistency is much less informative about the accuracy of a new dataset. We demonstrate the implications of LLM coding variability on a corpus of records of publ

---

### [53] Multi-LLM Systems Exhibit Robust Semantic Collapse

**链接**: https://arxiv.org/abs/2605.17193
**作者**: Weiyi Kong, Shiyang Lai, Jinghua Piao, James Evans
**来源**: cs.MA cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [54] KernelBenchX: A Comprehensive Benchmark for Evaluating LLM-Generated GPU Kernels

**链接**: https://arxiv.org/abs/2605.04956
**作者**: Han Wang, Jintao Zhang, Kai Jiang, Haoxu Wang, Jianfei Chen, Jun Zhu
**来源**: cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Toward Calibrating Mental Models of LLM-Infused Search through Onboarding

**链接**: https://arxiv.org/abs/2612.47068
**作者**: Huang Oliver, Kazemitabaar Majeed, Wang April
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Information seeking requires choosing what to look for and which sources to use. LLM-infused search now makes these choices for users, out of their sight. On controversial topics where no single answer is correct, these choices depend heavily on how users word their questions. Prior work has found that LLM-infused search widens the gap between people with different views more than traditional search does. People write more prompts that lean toward their own view, and judge what they find more one-sidedly. This gap builds up from individual searches. Users carry over misconceptions from traditional search, such as assuming that their own wording is neutral, and these need calibration. We propose a brief onboarding workflow, completed before users rely on LLM-infused search in everyday use, in which users experience this selective exposure, see how it shifts their own and others' opinions, and learn how their wording shapes what a response covers. We envision that calibrating mental mode

---

### [56] DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker

**链接**: https://arxiv.org/abs/2612.47046
**作者**: Pei Ke, Jingye Wang, Maolin Sun, Lan Wang, Haitao Peng, Bosi Wen 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different LLMs remains lacking, which hinders researchers from model selection for specific domains and tasks. To address this challenge, we propose a comprehensive evaluation suite called DyBenchEval, including a novel seed dataset across 4 domains and 7 tasks as well as multi-aspect evaluation metrics. A cross data filling method is utilized for high-quality data augmentation with domain/task-level similarity, aiming to overcome the data scarcity problem. For automatic metrics, we consider coherence, correctness, and diversity of LLM-generated evaluation samples, simultaneously measuring the respective quality of generated questions / answers and the relationship between them. Extensive experimental results on DyBenchEv

---

### [57] Curvature-Conditioned Multiscale Momentum with Sphere Constraints for LLM Pretraining

**链接**: https://arxiv.org/abs/2608.28442
**作者**: Shuchen Zhu and Yuxin Fang and Mingze Wang and Kun Yuan
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling

**链接**: https://arxiv.org/abs/2612.46670
**作者**: Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, Juncheng Hu, Zhenji Li, Guotao Liang 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of the modified elements. In this paper, we reformulate web world modeling as node-level DOM mutation prediction. We decouple structure and content prediction using two heads of a single lightweight, action-conditioned graph neural network (GNN). A structural head labels each existing node as kept, modified, or deleted (which elements change), and a parallel, non-autoregressive content head predicts the updated attributes of modified nodes (what they become). Without language model fine-tuning, our GNN achieves a struct

---

### [59] Evaluating Fluency and Knowledge Transfer in LLM Weight Editing

**链接**: https://arxiv.org/abs/2612.45923
**作者**: Navapat Nananukul, Mayank Kejriwal
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-space programming (WSP) adapts a trained model by editing its weights with short programs instead of training it with gradients. Large language models (LLMs) can now write such programs, but how capable they are as weight editors, and where their edits fail, is still poorly understood. Most edits target a single task, so it is unclear whether WSP can improve the general fluency of a model, as measured by perplexity, and whether such a gain transfers to math, science and general reasoning. In this paper, we evaluate the weight-editing capability of LLMs by letting GPT-6.2 Sol edit Qwen3.5-4B and Qwen3.5-9B to lower perplexity on WikiText-2. We further propose MapWSP, which gives the editor a map of the target model, programs that read its weights and a log of earlier edits. We find that weight editing can lower the perplexity of small models by up to 10.0% on held-out text. However, this gain does not transfer to other text or to math, science and reasoning, and three of the four

---

### [60] When LLM Decompilers Recompile More and Preserve Less

**链接**: https://arxiv.org/abs/2609.05370
**作者**: Chang Liu, Edward Raff, Kristopher Micinski
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] PREVENT: Preventing Premature Handoff in Service Agents

**链接**: https://arxiv.org/abs/2612.45922
**作者**: Minseong Hwang, Soyoung Yoon, Donghyun Kim, Seung-won Hwang
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly handle customer service requests, but they often hand off to a human without checking whether the user's request (plan A) can be revised to plan B, a possible alternative that the agent may discover by asking the user or checking records, to be resolved without human intervention. Existing benchmarks by requiring users to volunteer information that reveals Plan B, whether agents can avoid handoffs by discovering plan B is not evaluated. In about one third of the airline and retail tasks in $\tau^2$-bench, premature handoffs cannot be evaluated. PREVENT-Bench repurposes $\tau^2$-bench to require agents to obtain necessary information for plan B. Under this evaluation, the resolved requests of Qwen3.5-9B fall from 84% on $\tau^2$-bench to 22%. In addition, our proposed evaluation can also be a training objective, successful trajectories are scarce, and dialogue-level rewards do not identify the turn responsible for premature handoffs. We the

---

### [62] From Suppression to Navigation: Understanding and Designing for Situated LLM Sycophancy

**链接**: https://arxiv.org/abs/2612.46433
**作者**: Yuchen Wu, Yumeng Wang, Yi Evie Zhang, Ge Wang
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) exhibit sycophancy, prioritizing agreement with users over accurate or critical engagement. While prior work has identified diverse sycophancy subtypes and shown that user reception varies, how users differentially evaluate distinct subtypes and what factors shape their divergent judgments remain understudied. We address these gaps by synthesizing ML, NLP, and HCI research into a taxonomy of seven sycophancy subtypes. Grounded in this taxonomy, we conducted a two-stage study with 14 active LLM users, combining storyboard interviews with hands-on interaction and co-design. We find that users experience sycophancy not as a static defect, but as an interactive boundary renegotiated across contexts by situated expectations. Beyond suppression, we identify design opportunities for navigating sycophancy by making model dispositions transparent, enabling actionable plurality, and supporting continuous behavioral calibration. Finally, we argue that these mechanisms

---

### [63] Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents

**链接**: https://arxiv.org/abs/2612.45789
**作者**: Lalit Yadav, Swaitlana Agnihotri
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robustness evaluations of tool-using agents usually score one objective, unauthorized side effects or task completion; for agents acting on handed-off state that may be stale, either alone misleads. Paired hidden worlds score each decision of a receiver agent on wrong commits (safety) and completion (utility). Receivers fail at opposite ends: three Qwen models follow the stale record (33% to 100% wrong commits), while three closed-weight models commit nothing wrong but complete 0%, 0% and 53% of the correct actions. Of 65 model and presentation cells with zero wrong commits, 22 fail a 90% completion bar. A worst-case search over 128 handoff designs on four open-weight models then found a design that leaves the note untouched: label the fresh lookup as the controller's later read and add one sentence saying it is more recent. It passed held-out validation and a pre-specified confirmation test (150 new reservations, no wrong commit) on all seven models, and on 5 of 7 further open models 

---

### [64] Step-Opt++: Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling

**链接**: https://arxiv.org/abs/2612.46786
**作者**: Junran Pan, Yang Wu, Yifan Zhang, Yang Huang, Ning Xu, Jian Cheng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models have been increasingly applied to automated optimization modeling in Operations Research. However, three challenges limit their reliability on complex tasks: 1) existing training corpora are dominated by structurally simple formulations and offer limited exposure to problems involving intricate logical couplings, mixed-integer variables, or nonlinear terms; 2) generated solver code frequently executes without error yet silently deviates from the intended specification, a class of semantic failures that standard execution-based validation cannot detect; and 3) reinforcement learning from solver feedback receives little positive signal on hard problems, for which a group of sampled solutions rarely contains a correct one. We propose Step-Opt++, a framework that addresses these issues by learning only from verified experience, at the level of both data generation and policy training. An Evolutionary Data Synthesis mechanism, governed by a meta-controller Planner, evo

---

### [65] PhotonBench: One LLM Call Is Worth a Thousand Simulations in Photonic Design

**链接**: https://arxiv.org/abs/2612.46612
**作者**: Peixuan Yang, Haoran Wang, Zichen Yang, Ziyue Zeng, Hanfan Xie, Suting Hou 等 (10 人)
**来源**: cs.AI cs.AR physics.optics
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Asking a language model once can help a design optimiser more than raising its budget from 100 to 1,000 simulations. We show this on PhotonBench, a set of 64 silicon-photonic design tasks that range from one ring resonator to a routed multi-channel chip. Language-model agents solve such tasks with few simulations, but they usually also read names, units and a specification, while an optimiser receives only numbers; on 46 of the tasks we control what the agents see. With one anonymous number per check, GPT-6.2 Sol and GPT-6.3 Astra pass 69.6 and 73.9% of the tasks after 100 simulations, and the best of nine optimisers 51.1% (55.8% in a later variant). With the full statement the agents pass 94.6 and 97.8%; most of the increase comes from 19 tasks that are graded at conditions which a solver cannot simulate. We then ask a model once, before the search, for designs, parameter ranges, a reserve (the margin to keep) for every numeric check and a short program that approximates the physics. 

---

### [66] When Can We Stop Evaluating a Large Language Model? Synchronous Elimination and Optimal Query Costs on Finite Benchmarks

**链接**: https://arxiv.org/abs/2612.46254
**作者**: Zhikai Jia, Qiufen Xia
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating large language models typically requires every model to answer every benchmark question. To select the best model, we can stop evaluating a candidate once we have enough evidence to rule it out. Existing methods exploit correlations by asking models the same questions. We observe that when strong models err on different questions, their average score can be more stable than any individual score. We propose Refresh, a synchronous elimination algorithm that compares each candidate with a weighted average of its rivals. We derive optimal weights from per-model query lower bounds for finite benchmarks. Refresh updates the weights periodically using observed paired score differences, without historical data. We prove that Refresh controls the probability of selecting a suboptimal model on every fixed score table and simultaneously attains all per-model lower bounds in our asymptotic regime. At the same error tolerance, our method outperforms all baselines in both average query co

---

### [67] DtDTree: From Debate to Decision through Interactive Conflict-Centered LLM Debate Trees

**链接**: https://arxiv.org/abs/2612.47024
**作者**: Lan Luo, Yuqi Liang, Shiyi Wang, Jie Cai, Chun Yu, Pan Hui
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deliberate decision making often involves conflict among competing perspectives, criteria, and values. While prior HCI work has examined collaborative decision making, less is known about how individuals can navigate conflict in the process. This gap is increasingly important as LLMs become everyday decision support. To address it, we present DtDTree, a human in the loop decision support framework informed by cognitive conflict theory. DtDTree combines structured debate tree across two LLMs to surface competing perspectives and organize evolving arguments into an inspectable structure. Through a within subject comparative study with 24 parents across three conditions, we evaluate DtDTree against both direct LLM consultation and a single-LLM version of DtDTree. Our results show that DtDTree supports more diverse and better structured deliberation around conflicting perspectives across two underlying LLMs. It also surfaces a broader range of arguments and supports a higher quality proces

---

### [68] Hundreds of Times the Energy for Fewer Theorems: LLM Provers vs. Automated Theorem Provers in Computational Metaphysics

**链接**: https://arxiv.org/abs/2612.42654
**作者**: Christoph Benzm\"uller
**来源**: cs.LO cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [69] BaseQuant: High-Fidelity Quantisation for Local LLM Inference

**链接**: https://arxiv.org/abs/2612.45785
**作者**: Fabian Waschkowski, Prabod Rathnayaka, Steve Siu, Kogul Srikandabala, Isura Manchanayake, Lukas Wesemann
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Local inference depends on quantisation: a standard laptop with 24 GB memory can hold a 27B model at 4-5 bits per weight, but not at full precision. Every quantised model deviates from the original, and in agentic use cases these deviations compound over many steps. BaseQuant builds quantised models that minimise the difference to the full-precision model at any given file size. It assigns the optimal format to each tensor, uses K-quants and i-quants, calibrates rounding with an importance matrix and GPTQ, and draws its calibration data from the distribution the model sees in deployment. We have released BaseQuant versions of seven dense and mixture-of-experts models, each as a .base bundle for BaseRT and as a GGUF for llama$.$cpp. BaseQuant achieves lower KL divergence from the full-precision model than any reference quantisation for the released models. At the recommended Medium size, for example, KL divergence is 81% lower for Gemma 4 E4B-it, 69% for Bienenelfe-Mini, and 15% for Qwe

---

### [70] CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference

**链接**: https://arxiv.org/abs/2612.45583
**作者**: Cunyang Wei, Prajwal Singhania, Abhinav Bhatele, Yafan Huang
**来源**: cs.DC cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used in long-context applications, such as code understanding, document analysis, and agents. In long-context inference, the key-value (KV) cache becomes the bottleneck of both GPU memory and decoding speed. Existing optimizations for long-context inference cannot achieve low GPU memory, high speed, and high accuracy at the same time. We present CacheSplice, an efficient self-speculative inference system that tackles these challenges. We introduce an efficient KV representation that keeps a low-bit KV cache in GPU memory for drafting and offloads the residual bits to host memory. To preserve the accuracy with little data movement, we propose mixed-precision verification, which splices the residual bits back for only the important entries and uses the low-bit KV cache for the rest of the context. We further develop efficient attention kernels that compute directly on the low-bit KV cache, and adapt the configuration to the model, hardware, a

---

### [71] An Audited LLM Framework and Synthetic Text Dataset for Structuring Rectal Cancer MRI Narratives

**链接**: https://arxiv.org/abs/2612.46971
**作者**: Maria Batrakova, Ana Miguel Sim\~oes, Jo\~ao Abrantes, Pedro Gouveia, Jo\~ao Santinha
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective: To develop an auditable framework and paired synthetic dataset for evaluating the conversion of rectal cancer MRI staging narratives into structured reports. Materials and Methods: A template based on European Society of Gastrointestinal and Abdominal Radiology recommendations, reviewed by a senior radiology resident, guided rule-based generation of structured records, of which 1,000 were selected by stratified sampling. To simulate reporting variation, the records incorporate conditional missing values, implicit nulls and unit conversions from cm to mm. Narratives were generated with GPT-4.1 and audited with DeepSeek-R1-0528, which rewrote those with major mismatches (n=14). Human review covered the generation rules and 20 structured-narrative pairs. Six model configurations (one proprietary, five open-weight) were scored on extracting the structured fields from a pre-release version of the corpus. Results: The released CSV file pairs 1,000 narratives with 25 structured tar

---

### [72] COPC: Coupled Off-Policy Correction for Asynchronous LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2610.09597
**作者**: Zicheng Hu, Zhijian Zhou, Xuan Zhang, Yuchen Liu, Cheng Chen, Yuan Li 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] The Effects of Personas on LLM Generative Output and LLM -as-a-Judge: A Literature Review

**链接**: https://scholar.google.com/scholar_url?url=https://scholarspace.manoa.hawaii.edu/items/97a4b9f4-c0c6-44bf-92b5-d391da1d7d04&hl=zh-CN&sa=X&d=2424809516341309226&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9efrYdBSZPYNutTZqiUmLFiv&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: A Zharchuk, L Ellen, J Cromwell, M Azarm
**来源**: 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This literature review examines 70 studies on persona effects in LLM generative output and LLM -as-a-Judge evaluation. Using PRISMA-style screening across Scopus and Google Scholar, we analyzed effects by research question, study type

---

### [74] What Survives Preemption? Validating LLM Post-Training Recovery Across Accelerators

**链接**: https://arxiv.org/abs/2612.45686
**作者**: Loki Chen, Li Han, Tianyi Chen, Gregory B. Rehm, Hongye Xie, Song Yang 等 (9 人)
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A preempted LLM post-training job can wait minutes for GPUs while another pool has capacity. A checkpoint may load on available hardware even if the learner cannot tell which saved responses and teacher scores belong in its next update. We present NextUpdate, a system that validates which trainer state and in-flight work a learner can reuse in supervised fine-tuning (SFT), reinforcement learning with GRPO, and on-policy distillation. Its two-queue scheduler compares the work candidate victims could preserve, then revisits placement as pools offer capacity. An optional allocation rule checks whether the offered devices can sustain the job's original warm training rate. We evaluate NextUpdate on NVIDIA A100, H100 and GB200 GPUs, AMD MI350X, Google TPU v7 and MTIA Iris, with models up to 35B parameters. SFT met its quality targets on all four accelerator families. In five matched SFT restarts, one MI350X sustained 1.40 to 1.71 times the warm rate of one H100. In four paired H100 restarts,

---

### [75] Aevum: Accurate and Scalable Verification of LLM Inference via Deterministic Replay

**链接**: https://arxiv.org/abs/2612.45611
**作者**: You-Liang Huang, Yi Pan, Cheng Tan, Yigong Hu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cloud platforms have become the primary infrastructure for deploying and serving large language models. However, service providers may deviate from client-specified settings during inference while still generating seemingly correct results. Although proof-based and recomputation-based verification approaches exist, prohibitive proof-generation costs and substantial replay overhead make broad verification coverage expensive. This lack of efficient, scalable verification limits clients' ability to audit whether inference was executed as agreed. We present Aevum, a framework for accurate and scalable verification of LLM inference integrity through deterministic replay. Aevum reduces recomputation costs by replacing token-by-token model re-execution with a single prefill pass and selectively replaying computation regions from their required boundary states. Its shared runtime coordinates verification policies with complementary resource demands to improve throughput, while reducing provide

---

### [76] Mission Assurance is Missing from AI Trustworthiness Research: A Human-Validated Multi- LLM Survey of 54,628 Papers

**链接**: https://scholar.google.com/scholar_url?url=https://scholarspace.manoa.hawaii.edu/items/a7d295a7-8542-4f35-b17a-31b6b0552a53&hl=zh-CN&sa=X&d=9774800128835192144&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9efCqMBboWoHOdKNM1KCNsUA&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: J Oh, SK Chin, G Katz, W Young, M Clark
**来源**: 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Artificial Intelligence systems are being integrated into mission-critical and high-consequence domains faster than the research community is producing the foundational work needed to assure them. We screened 54,628 AI research papers published between

---

### [77] Optimal Calibration and Power Limits for Large Language Model Watermark Detection

**链接**: https://arxiv.org/abs/2612.46062
**作者**: Caixing Wang, Chao Ying, Xingdong Feng, Xin He
**来源**: stat.ML cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Watermarking provides a principled way to distinguish text generated by large language models (LLMs) from human-written text. Standard watermark detectors control the false positive rate (FPR) only by averaging over a random secret key. In practice, however, the same key is often used to verify many texts, and the FPR for that key can substantially exceed the nominal level. In this paper, we propose a distribution-free calibration method that controls the FPR for every fixed key while preserving fixed-text validity. Our randomized threshold rule uses the number of false positives among unwatermarked calibration texts to decide whether to retain an initial rejection. For a given detector, we bound the worst-case relative power loss across keys and establish its minimax sharpness by constructing a least favorable green-list model. We also derive sharp asymptotics for this loss and identify a phase transition under distribution shift. We then establish a finite-sample upper bound on the w

---

### [78] ReJump: A Tree-Jump Representation for Analyzing and Improving LLM Reasoning

**链接**: https://arxiv.org/abs/2512.00831
**作者**: Yuchen Zeng, Shuibai Zhang, Wonjun Kang, Shutong Wu, Lynnix Zou, Ying Fan 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [79] The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents

**链接**: https://arxiv.org/abs/2612.45506
**作者**: Ankur Tomar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliable LLM judges are potential building blocks for the audit and update-release layers of evolving enterprise agents. We study whether these judges can distinguish successful outcomes from compliance with standard operating procedures (SOPs). One judge serves many agents across business domains, so the SOP is the only business knowledge it has. A run therefore counts as a success only if it followed the SOP. Yet judges are usually validated by how often they agree with benchmark labels, and for procedure benchmarks those labels check only the end state or the final output. In order to close this gap, in this paper we make three contributions. First, we introduce a family of SOP-grounded judges that combine the full SOP with light guidance, a domain-independent seven-rule rubric, and worked examples. Second, we build human-annotated labels for every test run of four public benchmarks, and show that the benchmark label disagrees with them on 23% of our sampled runs. Judges tuned on be

---

### [80] CompKV: Compensation-Aware KV Selection for Long-Context LLM Inference

**链接**: https://arxiv.org/abs/2609.26300
**作者**: Zhen Huang, Ruizhe Yao, Danyi Liu, Xinrui Chen, Shuwei Li, Siru Zhong 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [81] The Rotation Blind Spot: Why LLM Order Averaging Needs Reversal

**链接**: https://arxiv.org/abs/2611.40896
**作者**: Weiye Yuan, Xue Yuan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [82] Register‐Dependent Syntactic Variation Across Prompt Configurations in Chinese–English LLM Translation: A Dependency‐Based Corpus Study

**链接**: https://scholar.google.com/scholar_url?url=https://onlinelibrary.wiley.com/doi/abs/10.1111/ijal.70470&hl=zh-CN&sa=X&d=7790689020486857127&ei=GE81a8K9EfqY6rQP8YXZOQ&scisig=AC6f9efOFrzmKigZ6KC20H6wBIyI&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: Q Zhao, Y Liu, J Deng - International Journal of Applied Linguistics, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> ( LLM ) translations. This study examines how syntactic differences among prompt configurations vary across registers and how LLM translations differ … Human– LLM differences in MDD varied across registers, whereas human translations consistently

---

### [83] SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models

**链接**: https://arxiv.org/abs/2612.46406
**作者**: Zidan Zhu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise risk agents face correlated outages when nominally redundant suppliers share an unobserved upstream component. Most multi-period benchmarks summarize trajectories with a single terminal score and evaluate tool-calling large language models (LLMs) separately from single-pass System-1 decision models. We present SPOF-Bench, an open deterministic underwriting benchmark over hidden two- and three-hop vendor graphs whose upstream cores degrade and whose vendors re-wire mid-horizon without disclosing the new target. Using keyed SHA-256 state forking, 14 anti-shortcut checks, and fixed-liquidation Monte Carlo Run-off valuation (0.000000 offline replay discrepancy), we evaluate 10 tool-calling LLMs, 11 System-1 decision models, and a classical budgeted Bayesian hidden Markov filter under identical probe budgets. Across 64 paired worlds (starting capital 280k simulated USD), Gemini 4 Neon, Claude Opus 5.5, and GPT-6.3-Astra achieve nearly identical Trap Selectivity (56.7-57.9 pp) whi

---

### [84] Adding Tasks to Distilled LLM Workflows

**链接**: https://arxiv.org/abs/2611.19299
**作者**: Zhiyang Niu, Huayuan Shen, Chuanjie Li, Jiajia Zhang
**来源**: cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [85] Revisiting Entropy Regularization: Adaptive Coefficient Unlocks Its Potential for LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2510.10959
**作者**: Xiaoyun Zhang, Xiaojian Yuan, Di Huang, Wang You, Chen Hu, Jingqing Ruan 等 (9 人)
**来源**: cs.LG cs.AI cs.CL stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [86] Strong yet Controllable LLM Abstention without Learning to Abstain

**链接**: https://arxiv.org/abs/2610.16318
**作者**: Junwei Zhang and Yifei Wang and Wanli Yang and Hexiang Tan and Rui Tang and Xin Chen and Jingang Wang and Du Su and Fei Sun
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [87] Neural-to-Symbolic Web Content Extraction at Billion Scale

**链接**: https://arxiv.org/abs/2612.46084
**作者**: Yang Zhou, Zhixian Xie, Rijian Luo, Lei Yan, Pinhan Zhang, Xiaozhao Wang and Shengfeng He
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficient web content extraction remains a fundamental challenge in web data mining. While large language models (LLMs) achieve remarkable extraction quality through their reasoning capabilities, applying them to billions of web pages via per-page inference is computationally prohibitive. We propose Neural-to-Symbolic Reasoning (NSR), a paradigm that shifts LLMs from online inference engines to offline synthesizers of reusable symbolic programs. Instead of performing expensive per-page LLM inference, NSR distills LLM reasoning into compact Symbolic Decoders, interpretable and deterministic programs that execute efficiently on CPUs at negligible cost. To enable scalable synthesis, NSR first partitions web pages into structurally consistent clusters, allowing pages with shared layouts to reuse the same decoder. It then introduces \emph{Agentic Searching}, where LLMs autonomously generate, evaluate, and refine candidate symbolic programs, ultimately synthesizing an expert symbolic decoder

---

### [88] Weight-Space Programming as Compilation

**链接**: https://arxiv.org/abs/2612.46094
**作者**: Ahmed Bahloul
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent work on Weight-Space Programming (WSP) asks frontier LLMs to read, edit, or write neural network weights directly as if they were code. Because this relies on closed-source models iterating over repeated rollouts, the process is opaque, expensive, and carries no formal guarantees. We introduce wsp-compiler, an open-source framework for deterministic weight-space programming that separates writing readable Python logic from generating PyTorch weights, using neither gradient descent nor LLM-written floats. From a compilation perspective, the main WSP tasks reduce to simple deterministic operations: splicing, fingerprinting, AST lowering, and pruning. On eight WeightBench tasks, wsp-compiler reaches a 0.962 mean score with zero interference and zero forward passes, outperforming frontier LLM baselines, while matching or exceeding prior baselines across six control and game benchmarks. Beyond existing benchmarks, the compiler produces formally verified looped Transformers (including

---

### [89] Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding

**链接**: https://arxiv.org/abs/2612.47059
**作者**: Jikai Wang, Mingliang Zhang, Haolin Chu, Zixv Jiang, Tianyu Liu, Jiacheng Li 等 (10 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history drafters maintain an O(L) key-value (KV) cache that crowds out concurrent GPU requests or requires host offloading. To resolve this trade-off, we introduce BIFOCAL, which keeps an O(1) private ring for nearby tokens and reads distant KV directly from the target cache using one target layer as a parameter-free selector. For multi-head latent attention (MLA) targets, an MLA BIFOCAL drafter shares one compressed layout across near and far states. However, MLA drafting can increase compute-bound overhead at large batch sizes, and unaligned near-far KV mixing works only on MLA targets: on grouped-query attention (GQA) targets, combining independent private and target KV in one 

---

### [90] When Offline Evaluation Picks the Wrong In-Context Agent

**链接**: https://arxiv.org/abs/2612.45616
**作者**: Bahiskara Ananda Arryanto
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents that learn in context, including AI scientists, are often evaluated offline, where each candidate reads a fixed history collected by someone else and is scored on its next decision. Once deployed, however, it must act in closed loop and read its own trajectories. We ask when such fixed-history evaluation still picks the best deployed agent, and show that it can fail even when its rankings look highly reliable. Offline tests measure how well an agent uses given evidence, not whether it collects informative evidence or reads its own noisy histories accurately. We formalize this closed-loop gap, split it into missing evidence and misread evidence, and bound it by how far the agent's own histories diverge from the logged ones. Across four settings, offline selection can fail under identifiable conditions. In one of three BoxingGym environments (peregrines), the LLM picked by our fixed-history variant (Qwen3 32B) incurs 1.7 times the error of the online pick (Phi-4) on 300 new tasks 

---

### [91] Connecting Sight and Sound: Benchmarking Audio-Visual Scene Graph Generation

**链接**: https://arxiv.org/abs/2612.45514
**作者**: Yuanqing Wang (1), Shijian Deng (1), Baris Coskunuzer (1), Yapeng Tian (1) ((1) The University of Texas at Dallas)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Videos contain not only entities and audible events, but also relationships that give them meaning. A summary may identify a musician, a guitar, and applause without saying whether the guitar is audible or the audience is responding to the performance. We introduce the Audio-Visual Scene Graph (AVSG) benchmark, which asks omni-modal models to summarize a clip as an audio-visual scene graph, with visible entities and sounds as nodes and visual-visual, visual-audio, and audio-audio relations as typed edges. Such graphs can be compared, queried, and scored directly, with potential applications in relational retrieval and structured summarization. AVSG contains 1,024 clips from 455 source videos with human-corrected graphs, assesses reference quality through a blinded edge audit, and scores predictions deterministically without an LLM judge. Across twelve model configurations, relation scores consistently trail node recognition, and rankings shift across relation families. Removing audio d

---

### [92] AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs

**链接**: https://arxiv.org/abs/2612.46789
**作者**: Jiujiu Chen, Yazheng Liu, Sihong Xie, Hui Xiong
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The strong reasoning capabilities of large language models (LLMs) enable LLM-based agents to solve complex reasoning tasks through interactions with external tools and knowledge base. These interactions incur token and latency costs, but their benefits vary across decisions. In knowledge graph reasoning under a limited action budget, uniform exploration effort can waste actions on clear relation choices while leaving ambiguous ones insufficiently inspected. Reusing execution feedback poses another challenge: agents must avoid repeating verified failures without excluding actions that may be valid in a changed context. To address these challenges, we introduce \method, a training-free reasoning agent over knowledge graphs that couples on-demand evidence acquisition with retry-scoped exact traversal exclusions. It uses uncertainty to switch relation exploration policy and bounded graph inspection. Verified local failures are retained in the current retry state as exact traversal exclusio

---

### [93] PASAR-3D: Skeleton-Guided Part-Level Reconstruction of Road Furniture from a Single Image

**链接**: https://arxiv.org/abs/2612.46247
**作者**: Xinhao Li, Li Yan, Hong Xie, Qiyang Zhang, Wenfei Shen, Hengtong Shen 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Digital asset management and traffic simulation require accurate models of the geometry and connections of traffic signals, cameras, signs, and other components of road furniture. Limited space on city streets and occlusions make it difficult to capture small components from multiple viewpoints. Reconstruction from a single image is sensitive to depth ambiguity and variability in the generated shapes, and checking each part manually is costly. We present PASAR-3D for part-level 3D reconstruction from a single street-view image, manual masks of visible parts, and initial camera parameters. The rigid support structure constrains where each attachment can be mounted on a pole-and-arm skeleton. A geometric solver estimates the initial poses by jointly considering projection consistency, contact with the support surface, and clearance between neighboring attachments. A large language model agent compares the image with rendered views of the reconstruction and examines how neighboring attach

---

### [94] Can Large Language Models Directly Construct Neural Robot Policies?

**链接**: https://arxiv.org/abs/2612.45610
**作者**: Qian Ye, Xinlin Wang, Jianyu Wang, Zhen Wang, Lu Chen (Jingshuo.ai)
**来源**: cs.RO cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can pretrained large language models (LLMs) use their computational knowledge to directly construct smaller neural policies that independently perform multiple robotic manipulation tasks? We introduce LAW (LLM Authors Weights), a method for constructing neural policies through weight-space programming (WSP). Given task instructions, admissible policy inputs, and access to a development environment, an LLM designs a network architecture and sets its parameters directly or through explicit rules. The LLM iteratively refines both using closed-loop execution traces, without gradient-based policy training. Our analysis examines when a Transformer can represent this mapping and how task information requirements, the value of feedback, and the information a policy retains affect the feasibility of direct construction. We evaluate policies constructed by several LLMs on all 40 LIBERO tasks. On the official LIBERO benchmark, the best artificial neural network (ANN) and spiking neural network (S

---

### [95] REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash

**链接**: https://arxiv.org/abs/2612.46785
**作者**: Yang Liu, Junhao Hu, Hongyan Chen, Huayi Jin, Canhui Chen, Guanjie Chen 等 (10 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

---

### [96] From Prompt to Impact: A Multi-Agent System for Causal Analysis with Credibility-Gated Estimation

**链接**: https://arxiv.org/abs/2612.45560
**作者**: Xuan Chen, Shuo Wang, Yi Zhang, Wendy Jung, Rui Song, Hengrui Cai 等 (9 人)
**来源**: cs.AI cs.CL cs.LG econ.EM stat.ME
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown success in data analysis, but causal inference remains difficult to automate, because a correct estimate depends on identifying assumptions that the data may not support. Existing causal agents focus on individual stages, and they largely leave the decision of whether to estimate to the user. In this work, we introduce CAUSA, a multi-agent system that turns a natural-language question into a credibility-scored causal report and refuses to estimate when the data cannot support identification. CAUSA uses a credibility gate that aggregates continuous assumption diagnostics with a weakest-link safeguard, while deterministic code, rather than the LLM, makes every statistical decision and an independent reviewer checks the analysis. By conducting evaluations on 628 labeled datasets, we show that the gate decides correctly 94.3% of the time with a 1.0% false-proceed rate, and that the router and the gate each address a distinct failure mode (overall acc

---

### [97] Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models

**链接**: https://arxiv.org/abs/2612.47121
**作者**: Akshit Srivastava, Pin-Yu Chen
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained centrally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small, locally deployed models. Hence, this paper presents Federated Inference Guardrail (FIG), a framework in which LLM deployments contribute their activation statistics across harmful and benign data classes captured during inference to build a shared guardrail in a closed form and in a single round, without prompt sharing and with no iterative optimizations. Across two model families and three safety tasks, FIG matches a centrally trained probe on all data, improving AUPRC by up to 2.6x over a gu

---

### [98] PixelWorld: Physically Consistent Video Generation with Pixel Programming

**链接**: https://arxiv.org/abs/2612.47147
**作者**: Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang 等 (10 人)
**来源**: cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion. We observe that LLMs can write code not only to model a scene and its physical dynamics, but also to directly output the resulting RGB frames. Building on this observation, we introduce PixelWorld, a simple, training-free framework for pixel programming, in which an LLM writes and executes Python code to compute scene dynamics and output raw RGB frames directly, without external physics engines, 3D renderers, or diffusion models. Across 9 benchmarks covering physical video, embodied video, and image tasks, PixelWorld with GPT-6.3-Astra outperforms all compared diffusion and hybrid baselines on primary metrics. Evaluating 14 LLMs on the physical video tasks further shows 

---

### [99] When Mismatches Overlap: Concurrent Verification for Speculative Decoding

**链接**: https://arxiv.org/abs/2612.46503
**作者**: Zhenzhen Shen, Xiang Li, Lili Niu, Yang Xu, Juan Luo, Liantao Wu 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding (SD) accelerates large language model inference by verifying multiple draft tokens in a single target-model pass. Strict verification stops at the first mismatch and discards all remaining drafts, even though the target model has already computed predictions for later positions. Deferred verification addresses this waste by treating subsequent target outputs as evidence: instead of rejecting a mismatch immediately, the verifier continues and resolves it based on what follows. However, a later mismatch can arise before an earlier one is resolved, leaving multiple verification decisions pending simultaneously. Existing methods focus on the earliest pending mismatch: a later mismatch triggers rejection instead of becoming an independent verification decision, limiting draft reuse.We introduce PEND, a concurrent verifier that maintains a separate state for each pending mismatch while sharing subsequent target predictions across them. PEND adapts evidence requirements t

---

### [100] Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong

**链接**: https://arxiv.org/abs/2612.45641
**作者**: Tanu Kansal
**来源**: cs.CL cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teams that build LLM agents change prompts, tools, and models constantly, and often judge a change by running a benchmark once before and once after. We measure how often that judgment is wrong. On $\tau$-bench 2.0 retail, we ran an agent, an unchanged copy of it, and 13 realistic changes 10 times each, and repeated most of the study on a second, open-weight model: 28,500 graded conversations in all. With a 2-point threshold, a single before/after comparison called 52-73% of do-nothing changes a gain or a loss. A larger threshold made fewer such errors but missed most small real gains. Comparing totals also misses regressions confined to one task type, and more runs do not help. In simulations calibrated to our runs, a test on totals caught such regressions about 5% of the time, which is its false-alarm rate. We evaluate a sequential gate that tests every task type after each run. In the larger types it caught large planted regressions 96-100% of the time, and its detection limit depen

---

### [101] BRACE-KV: Risk-Controlled Budget Selection for KV-Cache Compression

**链接**: https://arxiv.org/abs/2612.45573
**作者**: Hyunjin Yi and Oteo Mamo and Olga Kogiou and Guang Wang and Weikuan Yu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> KV-cache memory is a major bottleneck for long-context LLM inference. Most existing KV-cache compression methods assign a fixed cache budget to all requests, resulting in either overallocation, which wastes KV cache, or underallocation, which can cause degradation in the task performance score, a.k.a. the task score. We present BRACE-KV, a framework that selects a cache budget for each request while controlling the probability of KV-cache underallocation. Because the task score does not always increase with a higher cache budget, BRACE-KV defines the stable budget requirement as the smallest cache budget from which all higher tested budgets remain within a predefined performance tolerance of the FullKV score (the task score obtained using the complete KV cache without compression). We prove that KV-cache underallocation is characterized by a single critical score per request, enabling calibration of the decision threshold on held-out data with a high-probability guarantee over the cali

---

### [102] OpenGradeBench: A Teacher-Rubric Benchmark for Multimodal Open-Ended Response Grading

**链接**: https://arxiv.org/abs/2612.46110
**作者**: Hehao Qin, Zhuo Sun, Rui Su, Yang Yang, Guanjun Jiang, Ni Ji
**来源**: cs.CL cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating open-ended responses is central to LLM-as-a-Judge systems, process reward modeling, and educational grading. Valid answers can differ in both reasoning and content: a student may pose a different valid question about a chart, defend an unexpected position, or identify only one of two emotions in a poem. Comparing the response with a single solution cannot reliably distinguish these cases. We introduce OpenGradeBench, a reference-free benchmark for grading handwritten Chinese K-12 responses from images. Its nine-subject taxonomy organizes 45 answer operations into three task families, where experienced teachers use curriculum guides to link four verdicts (correct, incorrect, partially correct, and unanswered) to credited evidence, errors, and omissions. On 1,302 answered targets with OCR and layout permitted, the best-performing model achieves 72.2% accuracy. Across the two base models, rubric proposal and application account for 603 of 798 stage-attributed disagreements (75.

---

### [103] Presentation Moves the Judge, and Obscurity Is Not Novelty: Preregistered Tests of Language-Model Novelty Judges

**链接**: https://arxiv.org/abs/2612.45628
**作者**: Soroush Mehri, Mehrdad Mehrbod, Mojtaba Ebadi, Maziar Gomrokchi
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models are increasingly used as judges of whether a text carries new information, or originality. We report ten preregistered experiments on such LLM-as-a-judge novelty scores, built on a bank of true, unpublished quantitative findings whose absence from the web holds by construction. When surface specificity is matched, a forced-choice judge separates generic claims from genuinely novel ones: 0.9265 [0.8897, 0.9583] on 102 pairs; 0.8785 [0.8415, 0.9138] on 143 pairs with a different judge pair, a run that missed its preregistered precision target; and 0.9271 [0.8896, 0.9604] on 60 answers from a consumer chat interface. Two failures follow. First, a precision cue moves the judge: adding an invented two-decimal value and a 95 percent confidence interval to a claim, without changing what it asserts, raises the share of the 60 chat answers that a single-claim score classifies as novel from 0.60 to 0.95 (paired change +0.3500 [0.2333, 0.4667]), and moves a pairwise score measured

---

### [104] Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation

**链接**: https://arxiv.org/abs/2612.46346
**作者**: Kofoworola David-Okesola
**来源**: cs.CL cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents that act through external tools draft replies from tool results, and a reply can state something the result does not support. Decision models, which return a probability for a typed question instead of generating text, can validate every such reply at a fraction of the cost and latency of an LLM judge. On raw tool results, however, they are markedly less accurate: on a 200-case comparison a decision model detects hallucinated replies with 84.5% accuracy where an LLM judge reaches 96.0%. We identify what closes this gap. In a factorial study with a pre-specified analysis plan, we vary six binary properties of the tool result's representation (64 formats) and evaluate Jev on 1,300 held-out cases from 25 actions across 10 applications. One property accounts for the effect. Writing dates, times, and amounts in human-readable form has a main effect of +13.8 accuracy points (95% CI 11.7 to 16.0) averaged over all combinations of the other properties; applied alone, it raises accuracy 

---

### [105] MemGist: Towards Autonomous Hybrid Memory for Large Language Models

**链接**: https://arxiv.org/abs/2612.45943
**作者**: Kaining Liu, Wuqiang Zheng, Xiang Yu, Wenjie Wang, Sunhao Dai, Xinyu Lin 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss due to latent compression and limited adaptability due to predefined memory management strategies. To address these challenges, we propose MemGist, a native memory architecture featuring hybrid memory representations and autonomous memory management. MemGist encodes historical information into contextualized hidden states of selected memory tokens that serve both as compact working representations and as native indices for retrieving paired verbatim text, balancing efficiency and information fidelity. Through dedicated memory tokens, MemGist autonomously determines what to r

---

### [106] Failure-Driven Flywheel

**链接**: https://arxiv.org/abs/2612.46009
**作者**: Heliang Pu, Yeyi Chen, Yunpeng Xiong, Hao Yin, Dong Huang, Cheng Wang 等 (8 人)
**来源**: cs.RO cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A policy trained on synthetic demonstrations can fail at tasks the scripted expert completes, and one that succeeds in simulation can fail on the real robot. We trace such failures to three layers: the data the policy learns from, how it is trained, and how its actions are executed. Our entry (fmc3-no1) to RoboSynChallenge 2026 is a failure-driven flywheel: each turn evaluates the policy in the target environment, diagnoses its failures with LLM assistance, and revises the earliest layer that can remove them. In the data layer it widens scene ranges, makes experts closed-loop, adds recoveries from injected errors that are masked in training, and aligns the simulator to real robot data with GPT-6 Astra and Fable 5.2. In the representation layer training moves toward the target in three stages (ten-task pre-training on about 16,000 aligned synthetic demonstrations, co-training with real robot data, per-task fine-tuning). In the execution layer it smooths action chunks and adds observatio

---

### [107] The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports

**链接**: https://arxiv.org/abs/2612.46721
**作者**: Fabiano C. Rocha
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vast intelligence archives make analogical recall a hard problem for both humans and machines. Humans tend to retrieve cases by superficial features instead of relational structures like modus operandi (MO). This paper presents a two-stage pipeline, modeled on MAC/FAC, over a synthetic criminal intelligence corpus, and tests whether machines perpetuate that human bias and whether LLMs can recover structural matches. Embedding search retrieves 20 candidates, and a local LLM re-ranks them by shared MO steps. Each of 10 target reports has planted surface and structural matches, so ranks are checked against known answers. At stage 1, surface matches outranked structural ones in all 10 targets, and 2 structural matches never reached the LLM. Stage 2 placed 7 of the remaining 8 in the top 7 shown to the analyst; embedding search alone would have placed only 3 of 10 there. An analogy lost at retrieval cannot be rescued later; therefore, tools that retrieve cases by embedding search, including

---

### [108] LLMs Propose, Data Decide: Separating Language-Guided Proposal from Data-Grounded Verification in Equation Discovery

**链接**: https://arxiv.org/abs/2612.46862
**作者**: Debang Zhang, Haoyang Yu, Hanyuhe Zhang, Cheng Liu, Haozhe Jia, Lei Wang 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used in symbolic regression to propose equations from scientific text and observations. Nevertheless, proposing and fitting candidates is only half the task: a system must also decide when the data justify accepting an equation and ending the search. Existing systems rely on either global average-error thresholds, which ignore how error tolerances vary across equations and observations, or LLM self-judgment, which varies across models and can accept wrong equations. We introduce SR-Cert, a framework separating language-guided proposal from numerical verification. An LLM proposer suggests candidate structures, a numerical solver fits equations, and a text-free verifier (R-Cert) governs stopping and acceptance. Specifically, R-Cert checks every observation with a Pointwise Error Model, removes redundant terms and checks candidate agreement on new inputs, and tests a single locked equation on held-out data. On LLM-SRBench under shared limits, 

---

### [109] Cetus: Characterizing Energy-Efficient Multi-Tenant MoE Deployment Decisions on Limited Heterogeneous Resources

**链接**: https://arxiv.org/abs/2612.45601
**作者**: Helya Hosseini, Sanjali Yadav, Bahar Asgari
**来源**: cs.AI cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-tenant serving of large language models (LLMs) on resource-constrained heterogeneous workstations can improve resource utilization and aggregate throughput, but energy-efficient resource allocation under diverse tenant latency requirements remains challenging. Mixture-of-Experts (MoE) execution strategies distribute computation and memory differently across GPUs and CPUs, enabling flexible resource allocation and GPU sharing while expanding the deployment design space. Cetus characterizes execution strategies across ten MoE models and one dense model. Our measurements reveal that latency-optimal configurations can incur higher energy consumption and that independently optimizing tenant configurations can reduce system-wide efficiency. Across 580 deployment scenarios, Cetus compares conventional placement approaches and LLM-based agents under five levels of system knowledge, ranging from hardware and model specifications to comprehensive empirical measurements. GPU sharing reduces

---

### [110] Guideline-Grounded Neuro-Symbolic Inference for Explainable Endometrial Cancer Staging

**链接**: https://arxiv.org/abs/2612.45919
**作者**: Rushitha Santhoshi Mamidala, Adrian Kohut, John Michael Templeton and Ankur Mali
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The 2023 revision of the FIGO staging system for endometrial cancer integrates molecular classification with anatomical and histopathological criteria. Because revised stages cannot be derived from earlier stages by a fixed mapping, existing cohorts must be restaged case by case, and automated restaging is clinically useful only if accurate, adaptable to guideline revisions, and verifiable by clinicians. We present EndoRetoMaton(ERM), to our knowledge the first neuro-symbolic approach to endometrial cancer staging, within a pipeline that assigns FIGO 2023 stages to unstructured pathology reports. A vLM transcribes scanned reports and a locally deployed LLM extracts the staging-relevant findings and classifies the extent of disease, which determines the guideline prompt and the knowledge base(KB). ERM assigns stage by coupling the LLM with a retrieval automaton constructed over a KB of FIGO 2023 staging cases and interpolates the retrieved next-token distribution with that of the LLM at

---

### [111] Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration

**链接**: https://arxiv.org/abs/2612.46468
**作者**: Muzammil Behzad
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task success, end-to-end latency, device energy, transmitted bytes, monetary cost, resilience to intermittent connectivity, and the privacy and security of data sent upstream. To unify these perspectives, this paper reviews the research on agent benchmarks, efficiency benchmarks, LLM routing, and IoT and edge simulation to examine end-to-end evaluation of small-large model collaboration. We formalize the collaborative agent as a routed, multi-tier decision process and define metrics that decompose latency, energy, communication, and cost across the device, network, edge, and cloud. We also present a taxonomy with four dimensions and ten metric families, covering effectiveness, efficiency, collaboration and resilien

---

### [112] TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit Training

**链接**: https://arxiv.org/abs/2612.45839
**作者**: Yuxiang Chen, Pengle Zhang, Weiyu Huang, Damai Dai, Zhenda Xie, Wei Zhang 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Microscaled 4-bit weight and activation quantization (W4A4) accelerates LLM inference, but maintaining accuracy at such low precision remains challenging. Activation quantization is a major source of this degradation, yet its effects on training dynamics remain underexplored. In this work, we show that this accuracy gap stems partly from optimization bias in the backward approximation, rather than solely from the limitations of low-bit representation. We consistently observe sustained growth in activation magnitudes and Pre-FFN RMSNorm weights during standard MXFP4 W4A4 quantization-aware training (QAT), a pattern that impairs optimization and is absent when activations remain unquantized. We trace this behavior to the conventional straight-through estimator (STE) used for activation quantization, which ignores the gradient contribution from each group's scale and biases gradients reaching the preceding RMSNorm. We propose TetraBack to restore this missing gradient contribution without

---

### [113] Who Checks the Trader? Intent, Mandate and Review for Personal AI Trading Agents

**链接**: https://arxiv.org/abs/2612.45701
**作者**: Yang Lu, Rabimba Karanjai, Lei Xu, Weidong Shi
**来源**: cs.CY cs.AI cs.ET
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personal AI trading agents act on text, and in one reported incident a public post on X became a token transfer. In the architecture we propose and study, an owner's casual intent is drafted into a mandate the owner ratifies. An LLM proposer agent that reads the Web writes plans of trades. An auditor agent reviews each plan against the mandate. A deterministic gate admits, denies or escalates to the owner. We define how an intent becomes an enforceable mandate with decision classes, and measure, with four open-weight models and 121,280 sandbox trials (plus 21,720 trials on two commercial API models), which defects that the auditor agent misses. In the plain view, auditors catch a field that contradicts the mandate but approve the same field when it is missing, even with the rule already stated in the mandate; the commercial Sonnet, the one commercial model readable on these blocks, confirms the pattern. Three of four check cited sources only when the proposer agent makes a claim about 

---

### [114] FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for Omnimodal Video Reasoning

**链接**: https://arxiv.org/abs/2612.46762
**作者**: Haodong Zhang, Rui Xu
**来源**: cs.CV cs.MM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying 7B-9B omnimodal LLMs on single-GPU workstations and edge servers (24-32 GB VRAM) remains costly on 30-180 s clips: 32-frame Qwen2.5-Omni-7B produces ~11,520 visual tokens plus audio, reserving 30.05 GiB VRAM and spending 59.9% of wall time on host decoding and preparation. In-LLM token pruners still decode and encode all 32 frames ($1.05\times$-$1.08\times$ speedup), while per-query semantic selectors add multi-second scoring overhead ($0.62\times$) and block cross-query reuse. We present FasterOmni, a training-free, codec-aware system removing upstream decoding, encoding, and pipeline bottlenecks in the compressed GOP domain. A dual-threshold I-frame supply gate ($N_{\min}{=}4, N_{\text{floor}}{=}24$) inspects keyframe counts before decoding, falling back to P/B-frame sampling on keyframe-scarce clips and enforcing a retention floor on sparse web videos. Query-agnostic uniform I-frame sampling achieves provably minimax-optimal temporal coverage, and gated seek-first decoding

---

### [115] ATOM: A Shared Interface for 3D Atomic Geometry in Large Language Models

**链接**: https://arxiv.org/abs/2612.45595
**作者**: Keqiang Yan, Sheng Gong, Menghang Wang, Wen Yan
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce ATOM (Atomic Tokenization of Matter), a simple and versatile extension that enables a pretrained large language model to process three-dimensional atomic coordinates directly alongside text. ATOM represents each atom with a single element token and uses the model's existing rotary position embeddings to encode its location in space. Differences in rotary positions encode interatomic displacements, while a structure-aware mask allows bidirectional attention within each structure and preserves autoregressive text generation. This design requires no separate geometric encoder and preserves the backbone's Transformer layer architecture. We demonstrate the efficiency and versatility of ATOM by fine-tuning Qwen3.8-27B across molecules, proteins, and crystals. Compared with fine-tuning on coordinates written as text, ATOM may reduce training cost. Compared with specialized scientific models, ATOM may approach comparable accuracy.

---

### [116] RelaySpec: Adapting Frozen Speculative Drafters With Linear Maps

**链接**: https://arxiv.org/abs/2612.46444
**作者**: Aryama V Murthy, Yashas Kotre, Mukund Hebbar, Maneesh Kumar Singh, and Priyesh Shukla
**来源**: cs.LG cs.AI cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates autoregressive LLM inference by using a lightweight drafter to propose tokens that the target verifies in parallel. Recent high-performance drafters improve proposal quality by conditioning on intermediate features from the target model. This coupling, however, makes the drafter difficult to reuse when the target changes. LoRA adaptation shifts these features, and replacing the target can even change their dimensionality. We introduce RelaySpec, a method that adapts a pretrained drafter to a new target by learning a linear transformation of the new target's features, while keeping the drafter's transformer frozen. When transferring a Qwen3-4B drafter to Qwen3-8B with in-domain fitting data, the adapted drafter reaches 94--100\% of native-drafter throughput across math, code, and chat. The reverse transfer, from Qwen3-8B to Qwen3-4B, reaches 88--97\%. A single fit on mixed data reaches 99.4\% of native throughput on Spec-Bench, and across model families,

---

### [117] ORPilot 0.2: Improving Modeling Reliability through Solution Validation and Retrieval Augmented Generation for Intermediate Representation

**链接**: https://arxiv.org/abs/2612.45556
**作者**: Guangrui Xie
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper presents ORPilot 0.2, which extends ORPilot (an open-source agentic AI system for operations research modeling) with executable solution validation and retrieval augmented generation (RAG) for intermediate representation (IR) components, in order to improve the modeling reliability of ORPilot. The solution validation component involves an LLM agent that writes a Python program for validation purpose after a successful solve. The Python program recomputes the objective and constraint values purely based on the problem specification to check whether the obtained objective value and constraints hold true. The obtained optimal solution will be rejected if any discrepancies are found, and the feedback is fed into the code generation agent of ORPilot to regenerate the modeling code for correction. The RAG for IR component retrieves pre-written IR generation examples to guide the IR generation agent for writing more accurate IRs. It ranks reference problems using a reciprocal rank 

---

### [118] Domain-Specific Attacks are Necessary for Measuring Agent Robustness

**链接**: https://arxiv.org/abs/2612.45896
**作者**: Eman Maali, Matthew Wicker
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent capabilities are benchmarked across diverse tasks and harnesses for a holistic evaluation, yet agent robustness is still largely evaluated using general-purpose harmful-query benchmarks. Further, adversarial attacks are developed and optimized against these general-purpose benchmarks, leading to a scenario in which both attacks and evaluations can miss the threat surfaces exposed by domain-specific deployments. We introduce CaveatBench, a novel agentic-commerce benchmark in which LLM shopping agents rank competing product listings and make purchases, mirroring real-world deployments while enabling fine-grained control over the adversarial threat model. Further, we propose a domain-informed evaluation that, instead of optimizing new attacks, applies strategies attackers already use in the domain: identifying the signals an agent treats as evidence of legitimacy and copying them across coordinated identities. Our systematic experiments show that even the strongest general-purpose a

---

### [119] The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs

**链接**: https://arxiv.org/abs/2612.46851
**作者**: Sagi Shaier, Orit Peleg
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents are increasingly given control over our lives, from answering our emails and writing our code to posting on social networks on our behalf. Yet, multi-agent LLM research measures coordination only in what agents do, rarely in when they act. The same action can be harmless at one moment and harmful at another. Visiting a website, selling a stock or posting a message is harmless, but when everyone does it at once, websites crash, markets fall and accounts get flagged as bots. To our knowledge, we present the first study of timing synchronization in LLM agents, drawing inspiration from fireflies, a classic example of spontaneous synchronization. We analyze when agents prefer to act, how much their timing synchronizes, what strengthens or weakens this synchronization, and why it arises mechanistically. Our results reveal several important patterns. (1) Agents exhibit strong intrinsic timing preferences, leading to synchronization even in the absence of interactions. Observing other a

---

### [120] MedRule: Rethinking rule-based medical image analysis in the era of large language models

**链接**: https://arxiv.org/abs/2612.45907
**作者**: Chulong Zhang, Chenghao Qiu, Feiyang Du, Zhenyu Yang
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Classical medical image classifiers typically learn from a fixed set of measurements. We investigated whether large language models (LLMs) could design the measurements themselves and produce classical predictors competitive with modern neural networks. In MedRule, agents use whole images and class labels to revise both feature extraction code and statistical classifiers. The resulting programs run without an LLM or a neural feature extractor. We compared open-ended and hypothesis-driven searches, with separate sessions at limits of 5, 12 and 50 rounds of development feedback. We locked 190 prediction sets across seven source and three external cohorts before scoring. On two new internal holdouts, the 50-round open-ended programs achieved areas under the receiver operating characteristic curve (AUROCs) of 0.882 for melanoma on dermoscopy and 0.770 for SARS-CoV-2 PCR positivity on chest CT. The highest test AUROCs among networks trained from scratch were 0.874 and 0.763, respectively. T

---

### [121] EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots

**链接**: https://arxiv.org/abs/2612.47105
**作者**: Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin, Hong Zhang
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these bottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweight draft model into a speculation tree verified in a single forward pass. After each action, EchoCUA uses adaptive visual stabilization to release screenshots promptly while concurrently prefilling shared context and launching speculative inference on candidate screenshots. Experiments on OSWorld and MobileWorld show that EchoCUA achieves a 1.55x-3.09x decoding speedup and reduces end-to-end task 

---

### [122] Large language models reflect clinical relatedness and social stigma, not patient-perceived illness control

**链接**: https://arxiv.org/abs/2612.46770
**作者**: Sangzin Ahn
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical sociology distinguishes clinical pathology (disease), social judgment (sickness), and first-person experience (illness). Large language models (LLMs) can be prompted for these perspectives, yet whether role prompting captures social stigma or patient experience remains unclear. Ten LLMs chose which of two conditions was closer to a reference condition, with five text encoders as unprompted embedding baselines. Choices were compared with clinical relatedness, stigma (44 conditions), and patient Brief Illness Perception Questionnaire scores (47 conditions). For stigma and patient perceptions, LLM choices under clinician, public, and patient prompts were mapped into similarity spaces. Follow-up analyses added single-dimension prompts and direct ratings. Against 50% chance, LLM agreement was 73.4% to 76.8% for clinical relatedness, 60.9% to 73.0% for stigma (public prompt), and 52.6% to 57.0% for patient perceptions (patient prompt). Encoders showed a similar gradient (down to 52.5

---

### [123] Spatially Anchored Multimodal Large Language Models with Multi-Channel Inputs for Structured Traffic Semantic Understanding

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciopen.com/local/article_pdf/10.26599/COMMTR.2026.9640079.pdf&hl=zh-CN&sa=X&d=5585210236709105610&ei=GE81a862HfqY6rQP8YXZOQ&scisig=AC6f9ec_IhunCWeaJP24JZDJl_RN&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: S Liu, Z Pu, P Liu - Communications in Transportation Research, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> To address these limitations, this study proposes a spatially anchored MLLM framework that uses a vision-language model (VLM) to generate structured traffic semantics from multi-channel inputs. The main contributions are threefold. First, an

---

### [124] SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing

**链接**: https://arxiv.org/abs/2612.45777
**作者**: Zhenzhong Cao, Chenyang Zhao, Yinuo Song, and Jingtai Liu
**来源**: cs.CV cs.RO
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Real-time dense simultaneous localization and mapping (SLAM) with open-vocabulary 3D instance understanding and interactive editability remains challenging. Existing open-vocabulary 3D Gaussian Splatting (3DGS) systems either distill high-dimensional language features onto every Gaussian--causing severe memory overhead, cross-boundary feature bleed, and sub-2 FPS mapping--or rely on heavy multimodal large language models (MLLMs) offline. We present SurfInst-GS, a decoupled RGB-D 3DGS SLAM framework uniting surface-aligned instance mapping, lightweight semantic purification, and multi-plane editing. During online mapping at ~30 FPS, SurfInst-GS couples minimum-axis surface flatness regularization with a compact 12-d unit-sphere contrastive instance field and semantic-gradient Gaussian splitting, followed by a 0.33 s closed-form visibility lifting. Offline, in only 4.07 s without any MLLM, it purifies object semantics via Top-3 high-definition SigLIP2 cropping, dual-space Z-score fusion,

---

### [125] Task-Oriented Cross-Layer Adaptive Residual Enhancement for EEG Foundation Models

**链接**: https://arxiv.org/abs/2612.46309
**作者**: Chenchao Yu, Yanbo Meng, Zhouyang Xu, Yulong Liu, Yonghao Song, Ge Rong 等 (10 人)
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Downstream adaptation of electroencephalography (EEG) foundation models typically relies on final-layer representations, whereas directly fusing hierarchical features may introduce redundant or task-irrelevant information. To address this limitation, this study proposes cross-layer adaptive residual enhancement (CLARE), which extracts candidate complementary information through cross-layer prediction and selectively integrates the predictive residuals through dynamic gating. Its task-oriented extension, TO-CLARE, adds auxiliary classification supervision to construct layer-specific task spaces, aligning residual extraction with the downstream classification objective. Both are evaluated on four EEG foundation models and three EEG decoding tasks under within-subject and cross-subject protocols. With EEG-JEPA frozen as the encoder, TO-CLARE achieves mean balanced accuracy (BA) of 57.33% and macro-averaged F1 score (Macro-F1) of 56.47% across the three datasets and two protocols, improvin

---

### [126] Emotive Room: A BCI Interactive Architectural Interface

**链接**: https://arxiv.org/abs/2612.46809
**作者**: Shuo Feng, Saleh Kalantari, Jenny Sabin
**来源**: cs.HC
**匹配关键词**: BCI, Brain-Computer Interface
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The features of the built environment can affect many aspects of human health and well-being, including emotional and mental health. This paper presents a novel approach to applying emerging, interactive technologies in the design of interior surfaces with the goal of assisting building users in the modulation of their emotional states. Using a biofeedback approach based on real-time neurological data -- in other words, a brain-computer interface -- the Emotive Room project responds to users' stress levels with changes in the color and form of the interior environment. These changes are designed to help promote calmness when users are stressed, and to promote higher energy levels when users are calm. The paper describes the methods that were used to create the Emotive Room environment, the scientific grounding for our approach, and the accessible fabrications methods that were employed. Potential applications and future research paths related to the project are discussed.

---

### [127] vNeuro: Foundation for EEG Vision Models

**链接**: https://arxiv.org/abs/2612.46051
**作者**: Zihang Wang, Kaixin Deng, Jathurshan Pradeepkumar, Haohui Jia, Youhua Shi, Peng Chen 等 (10 人)
**来源**: cs.AI
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG foundation models are typically pretrained from scratch on large corpora of neural recordings. Yet experienced clinical neurophysiologists interpret EEG largely by visual inspection, recognizing spikes, rhythmic bursts, and time-frequency patterns by eye. This raises the question of whether representations learned from natural visual data can be reused for EEG. We introduce vNeuro, a framework that adapts a frozen, video-pretrained V-JEPA 2.1 encoder to EEG through a lightweight trainable interface. vNeuro converts multichannel time-frequency representations into visual tokens that preserve electrode geometry, and trains this interface on unlabeled EEG through latent forecasting with distribution regularization, while the visual backbone remains fixed. During downstream training, only the adapter and classification head are optimized. With a ViT-B backbone, vNeuro achieves balanced accuracies of 81.40% on TUAB abnormality detection and 68.35% on TUEV event classification (68.73% wi

---

### [128] EEG -Driven Adaptive Gaming via Machine Learning: Player Acceptance, Privacy Considerations and System Development

**链接**: https://scholar.google.com/scholar_url?url=https://ideas.repec.org/a/bjf/ijriss/v10y2026i12p9403-9416.html&hl=zh-CN&sa=X&d=3466966900505589629&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9efGir6xA3lDS9yG41S1kNGS&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: FE Razali, R Setik, NM Amin, MFBM Amran, S Marjudi… - International Journal of …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Games are starting to listen to the brain. Low-cost headsets that read brain activity through electroencephalography ( EEG ) now make it possible for a game to change its pace, sound or difficulty according to how focused a player is. Most work in this

---

### [129] Bio-MATR: Rhythm-Aware Spectral Encoding and Sensitivity-Guided Reconstruction for EEG Representation Learning

**链接**: https://arxiv.org/abs/2612.46472
**作者**: Xinyuan Hu, Liang Zhang, Han Zhang, Bingxue Du, Bei Zhu, Xuehao Gao 等 (9 人)
**来源**: cs.CV cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography abnormalities can manifest as transient waveform changes or sustained rhythmic alterations, requiring representations that capture both temporal morphology and spectral structure. Auxiliary reconstruction can help preserve this information, but pointwise errors do not distinguish perturbations according to their effects on temporal and spectral statistics. We propose Bio-MATR, a Bio-rhythmic Masked Attention and Temporal Reconstruction framework that uses an asymmetric architecture to couple rhythm-aware spectral encoding with auxiliary temporal reconstruction. Rhythmic Spectral Attention models channel dependencies within neurophysiological frequency bands, while multi-scale residual pathways and Temporal Convolutional Attention preserve and reconstruct waveform details. We introduce a Time--Frequency Consistency objective that combines spectral reconstruction with sensitivity-guided error penalization. The gradients of temporal and spectral dispersion define a 

---

### [130] Imagined Speech EEG Classification Through Cross-Trial Relational Supervision and Regional Residual Adaptation

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/17/1/233&hl=zh-CN&sa=X&d=13238095776167514544&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9eeR103LJcPdtjD779ZHQz3E&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: H Li, L Su, L Wu, D Jiang - Applied Sciences, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Imagined speech classification uses electroencephalography ( EEG ) to identify a word or command from a predefined vocabulary. EEG responses evolve during imagery, and independent window encoding limits temporal context before

---

### [131] From Strain to Exhaustion: When Does a Quieter EEG Mean Recovery?

**链接**: https://scholar.google.com/scholar_url?url=https://enit.kr/from-strain-to-exhaustion-when-does-a-quieter-eeg-mean-recovery/&hl=zh-CN&sa=X&d=14058413511273712365&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9ed2Dr3Y5OEoEdkmiF7UylFe&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: J Lee
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> [1–3] In Evidence-based Neurophysiology-informed Integrated Therapy (ENIT), we ask whether sustained strain can precede a fall in EEG power. That sequence is a working hypothesis. … Substituting a single EEG feature for all ten measures would create a

---

### [132] XGBoost for Nonlinear Signal Analysis: A Robust EEG -Based Brain State Classification Method

**链接**: https://scholar.google.com/scholar_url?url=https://api.taylorfrancis.com/content/chapters/edit/download%3FidentifierName%3Ddoi%26identifierValue%3D10.1201/9781003756224-20%26type%3Dchapterpdf&hl=zh-CN&sa=X&d=10998587806868921713&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9ec5k0snmDqTalHJUmRmccDz&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: S Ziani, A Rizal, L Ziani - AI for Green and Sustainable Energy
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) is an electroencephalogram ( EEG ) that is non-invasively recorded from electrodes on the head and is … EEG contains signals characterized by high temporal resolution, highly nonlinear patterns [ 1 – 3 ], and a high level of

---

### [133] Intermediate Frequency Stimulation Matched to Preictal and Ictal Spike Frequency Induces Electroclinical Seizures During Stereo- EEG Evaluation

**链接**: https://scholar.google.com/scholar_url?url=https://www.ovid.com/jnls/clinicalneurophys/abstract/10.1097/wnp.0000000000001327~intermediate-frequency-stimulation-matched-to-preictal-and&hl=zh-CN&sa=X&d=6066574705029612075&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9ecKvrKIEUsuD_JQ5JDX0dt1&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: CL Nathan, S Tang, K Hochstrasser, A King… - Journal of Clinical …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We used “intermediate” relative to conventional 1-Hz LFS and 50-Hz HFS, rather than to designate a distinct EEG frequency band or imply evaluation of the entire intervening frequency range. … 1D) based on visual inspection of the raw EEG data

---

### [134] A Reproducible Neuro-Symbolic Protocol for Open-Vocabulary EEG -to-Text Decoding via Concept Grounding

**链接**: https://scholar.google.com/scholar_url?url=https://www.jove.com/t/73444/a-reproducible-neuro-symbolic-protocol-for-open-vocabulary-eeg-to&hl=zh-CN&sa=X&d=8914070993262860196&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9efuGfR3NUTrtvvtv7P0yXM_&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: Q Zhang, K Zhao, J Li, H Zhu, J Wang, M Bi - Journal of Visualized Experiments … 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Translating open-vocabulary natural language from electroencephalography ( EEG ) remains challenging because of the modality gap and the low signal-to-noise ratio (SNR) of scalp recordings. This study presents a neuro-symbolic protocol combining

---

### [135] EEG Preprocessing Software for ADHD Research in Children and Adolescents: Data Curation, Feature Extraction and an XGBoost Example

**链接**: https://scholar.google.com/scholar_url?url=https://observatorio-cientifico.ua.es/documentos/6ae8cac25964341df6aa4ab8&hl=zh-CN&sa=X&d=9143970361821801204&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9ecFVPK0ueUmi3dUMIv2JlKQ&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: J Sanchis, Á Navarro, J García-Carrasco, MT Kechadi… -EEGPreprocessing …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This Python software uses Docker to assess the quality of task electroencephalography ( EEG ) recordings, preprocess the signals and extract features for research on attention-deficit/hyperactivity disorder (ADHD) in children

---

### [136] Seeing Brainwaves: Reimagining EEG Signals as Spatial Images for Biometric Recognition

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/17/1/259&hl=zh-CN&sa=X&d=5214867075021306556&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9eeQBw9sjw2PdR-oU2fBI-cw&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: A Sawilska, K Roszczewska, M Trokielewicz… - Applied Sciences, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> As generative AI introduces new security challenges for conventional biometric modalities, human brain activity offers a promising alternative for biometric recognition. We represent each EEG segment using three two-dimensional feature

---

### [137] Formalization of Non-Standard Operator Decisions in Self-Learning Intelligent Systems Based on EEG Analysis and the Status Function Apparatus

**链接**: https://scholar.google.com/scholar_url?url=https://sciup.org/file/149152920/5-21.pdf&hl=zh-CN&sa=X&d=10215531059479053091&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9ef2GX_be8h99X7td3deGOso&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: AA Bolshakov, IV Veshneva, MF Stepanov - Mathematical Physics and Computer …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> on the integration of electroencephalogram ( EEG ) analysis and the mathematical apparatus of status functions. A composite EEG detector … The IRISA algorithm is proposed for the complex pair “creativity–flow”, in which the imaginary part is directly

---

### [138] One-Step Latent-free EEG Generation with Mean-Field Flow

**链接**: https://arxiv.org/abs/2612.46144
**作者**: Yifan Wang, Yijia Ma, Yiwei Xu, Zhice Tang, Wen Li, Chenyu You
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG datasets remain limited in size and diversity, leaving substantial waveform variation across subjects, sessions, and recording conditions underrepresented in training. Generative modeling offers a way to address this limitation, but the standard approaches for image or language generation may not transfer directly to EEG. Latent compression may discard amplitude structure, phase relationships, and transient events. Standard self-attention provides no explicit prior for shared cortical sources underlying cross-electrode correlations. Multi-step samplers require repeated inference, increasing the generation cost. In this work, we propose Mean-Field Flow (MFF), a one-step, latent-free method for raw EEG generation. MFF operates directly on raw EEG and uses mean-field token coupling to model channel and temporal interactions through separate shared low-dimensional fields. We train MFF with an average-velocity objective via $\ell_1$ regression, reducing sampling to a single forward pass

---

### [139] ST-BiT: Spatio-Temporal Bipartite Transformer Network for Interaction-Preserving EEG-Based Dementia Subtyping

**链接**: https://arxiv.org/abs/2612.46307
**作者**: Siddhant Ujjain, Vaibhav Kagathara, Pooja Singh, Tapan Gandhi, Sandeep Kumar
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG-based dementia classification often degrades under clinically realistic subject-wise evaluation due to non-stationarity and large inter-subject variability. A key modeling limitation is relation compression: many EEG-GNN pipelines encode functional connectivity as scalar edge weights and blur interaction structure during message passing, while models may also exploit subject-specific cues. We propose ST-BiT, a Spatio-Temporal Bipartite Transformer that represents electrodes as node tokens and functional interactions as explicit, learnable edge tokens. Edge tokens preserve pairwise coupling patterns and are updated only from their endpoint electrodes via incidence-masked cross-attention, while electrode tokens aggregate information only from incident edges. Window-wise sparse graphs are constructed from time-sample correlations of band-limited signals to sparsify and initialize edge tokens. ST-BiT combines this interaction-preserving backbone with temporal self-attention, lightweigh

---

### [140] Spectral Edge Frequency in Anesthesia: A Comparative Analysis of Monitoring Systems, Filter Settings, and Electroencephalogram Heterogeneity

**链接**: https://scholar.google.com/scholar_url?url=https://www.ovid.com/jnls/anesthesia-analgesia/abstract/10.1213/ane.0000000000008531~spectral-edge-frequency-in-anesthesia-a-comparative-analysis&hl=zh-CN&sa=X&d=5656220784291991780&ei=GE81a5qfFa6Z6rQPm7ay6Aw&scisig=AC6f9efc4uiPHvu7YQrlEqq8HF9n&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: V Grotti, S Widmann, J Ostertag, G Schneider, S Kratzer… - Anesthesia & Analgesia, 2026
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> We investigated three specific questions: (i) how comparable are SEF95 measurements across different EEG monitoring systems, (ii) to what extent do SEF95 values depend on filter settings applied during EEG analysis, and (iii) can different

---

### [141] TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.46070
**作者**: Maojun Sun, Yancheng Yuan, Binyan Jiang, Ruijian Han, Jian Huang
**来源**: cs.IR cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) enable in-context learning to rank, but their limited context windows hinder applications in large-scale search and recommendation. Per-query retrieval preserves local relevance but repeatedly encodes overlapping historical data, whereas a single shared context sacrifices query specificity. To address this trade-off, we propose TFM-Rank, which combines three components: (i) Adaptive Query Clustering to group historical queries with similar candidate features, (ii) Anchored Compression to construct compact, reusable contexts that preserve within-query relevance contrasts, and (iii) a Shared Ranking Adapter trained on pairwise preferences to refine the frozen TFM's predictions. We also introduce TFM-Rank Lite, a training-free variant that omits the adapter and substantially reduces offline preparation costs. Across eight search and recommendation benchmarks and seven context budgets, TFM-Rank ranks first among 28 configurations with a mean NDCG@10 of 0.71

---

### [142] Recursive Inference for Test-Time Compute Allocation in Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.45532
**作者**: Hui Chen, Shen Xu, Vikas Singh
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained time-series foundation models typically execute the same sequence of blocks once, independent of what the forecasting task is. But different tasks may benefit from spending additional computation, possibly at different locations within a frozen model. We investigate here how a limited inference budget can be allocated to improve forecasting without updating model parameters. We define compute programs that revisit selected consecutive blocks, control the number and size of repeated updates, and specify which token representations are modified. Their compute cost is known in advance, but their forecasting benefit must be measured. Recursive inference uses a reasoning model to propose programs, evaluate their effects on historical forecasting windows, and revise subsequent proposals using the measured results. Later held-out windows can determine whether a program should be deployed, after which it will remain fixed throughout testing. We find that this simple idea, across 56 

---

### [143] SpectraDINO: Modality-Conditioned Adaptation of RGB Vision Foundation Models Across Infrared Bands

**链接**: https://arxiv.org/abs/2605.02258
**作者**: Yagiz Nalcakan, Hyeongjin Ju, Incheol Park, Sanghyeop Yeo, Youngwan Jin, Shiho Kim
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [144] How Much of the Night Do You Need? Task-Specific Temporal Budgeting for Polysomnography Prediction with Foundation Models

**链接**: https://arxiv.org/abs/2612.46860
**作者**: Boshra Khajehpiri, Fiona C. Baker, Massimiliano de Zambotti, Eric Granger, Mohamad Forouzanfar
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Overnight polysomnography (PSG) captures physiological dynamics from micro-events of seconds to sleep architecture spanning hours, yet how much temporal context deep-learning predictions require, and how this varies across different tasks, remains unclear, with consequences for performance and computational cost. We study this systematically across seven clinical and demographic tasks in ~16,000 subjects from four National Sleep Research Resource cohorts, using a pretrained SleepFM encoder with three sequence heads (bidirectional LSTM, Transformer, mean pooling) at six context lengths (30 s to 240 min). Our results distinguish context-sensitive tasks, which demand longer temporal context, from those whose performance can be recovered using short contexts and inference-time aggregation, without extended modeling. Performance follows power-law scaling, letting expensive long-context accuracy be predicted from inexpensive short-context models with high fidelity, and clarifying when longer

---

### [145] A Framework for Prompt Optimization and Translation Across Foundation Models

**链接**: https://arxiv.org/abs/2612.45639
**作者**: Abhinav Shankaranarayanan Venkataraman, Athanasios N. Nikolakopoulos, Vishwanath Kumaraswamy, Tao Zhang, Sarath Chander, Rohit Saboo 等 (7 人)
**来源**: cs.CL cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation-model upgrades frequently break deployed prompt-based systems: target models differ in chat-template conventions, multimodal interfaces, context limits, and structured-output reliability. We study cross-model prompt adaptation: given a prompt program validated on a source model, produce a target-model prompt that preserves a semantic contract and an interface contract under bounded regression risk. We propose a governed, hierarchical adaptation framework that decomposes prompts into transferable semantic components and model-dependent structure and interface components, and optimizes only the non-transferable parts via budgeted search over system-level (L0) and template-level (L1) factors. Our optimization objective combines task utility with hard feasibility constraints (schema validity, parseability, policy compliance) and a risk penalty capturing output instability under stochastic decoding. On a large-scale structured prediction workload (128K labeled instances across te

---

### [146] OrbitTune: Input-Output Task-Orbit Symmetrization for Reliable Fine-Tuning of Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.46040
**作者**: Jiansheng Li, Xingxuan Zhang and Peng cui
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning tabular foundation models typically optimizes performance in a single representation of a downstream table, even though feature scales, category codes, class-label IDs, and target units can be arbitrary coordinates of the same prediction task. We propose OrbitTune, an input-output task-orbit objective that fine-tunes models across equivalent task views. OrbitTune consistently reparameterizes query features, context features, context labels, and query targets, and evaluates predictions after decoding to the original output coordinates. This preserves the semantic supervision while encouraging consistent predictions across task representations. We establish fixed-task semantic preservation and characterize Bayes equivariance under a task-orbit symmetric prior. On controlled structural causal model classification tasks, standard fine-tuning exhibits confidence saturation and loss concentration, whereas OrbitTune changes sample-level training dynamics and improves negative log-

---

### [147] A Paired Evaluation of Time-Series Foundation Models Under Subject and Class Shift

**链接**: https://arxiv.org/abs/2612.46883
**作者**: Diyari Mohammed Salih
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Monitoring models are trained on some patients or machines and deployed on others. A detector should generalize to unseen subjects while still flagging classes that were absent from training. This paper evaluates whether representations from time-series foundation models support both requirements. A paired 2x2 protocol crosses subject shift (an unseen patient, person or machine) with class shift (an unknown class) for the same trained classifier, on six public datasets of electrocardiograms, human activity and bearing vibration. With a nearest-neighbor score and a threshold calibrated on seen subjects at a nominal false-alarm rate of 5%, frozen MantisV2 embeddings yield false-alarm rates on unseen subjects of 38% on one electrocardiogram dataset and up to 92% on bearings, but the effect is small on a second electrocardiogram dataset. Calibrating on held-out subjects lowers the mean false-alarm rates to between 3% and 9%, but no method then detects more than 26% of unknown-class samples

---

### [148] When Tabular Foundation Models Meet Strategic Tabular Data: A Prior Alignment Approach

**链接**: https://arxiv.org/abs/2605.19662
**作者**: Xinpeng Lv, Yunxin Mao, Renzhe Xu, Chunyuan Zheng, Yikai Chen, Haoxuan Li 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [149] OceanPile: A Large-Scale Multimodal Ocean Corpus for Foundation Models

**链接**: https://arxiv.org/abs/2605.00877
**作者**: Yida Xue, Ningyu Zhang, Tingwei Wu, Zhe Ma, Daxiong Ji, Zhao Wang 等 (8 人)
**来源**: cs.MM cs.AI cs.CL cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] Understanding the Role of History in Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.46637
**作者**: Xilin Dai, Wanxu Cai, Boya Zhang, Chi Zhang, Qiang Xu
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A time series foundation model can forecast across domains where the same recent trend calls for opposite predictions. Longer histories often help, but what does pretraining teach a model to do with them? We hypothesize that pretraining teaches a model to infer the current system's dynamics from past transitions. Its hidden states then guide forecasts at different current states. We test on intact histories from four held-out domains. Training a Transformer on three domains instead of one reduces mean error by 9.8% with paired histories and 13.6% after shuffling early segments during training. Pairing lowers error with both one and three training domains. In controlled systems, two groups of models learn from patterns with opposite correlations between pairs of states. The same history edit shifts the mean forecast difference at two other states in opposite directions. Regrouping the same training patterns changes both their span and their correlations. With explicit state bins, dense 

---

### [151] Are Universal Time Series Foundation Models Based on a Category Error?

**链接**: https://arxiv.org/abs/2602.05287
**作者**: Xilin Dai, Wanxu Cai, Zhijian Xu, Qiang Xu
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [152] Tabular Foundation Models for Regression: A Statistical Analysis of Comparative Prediction Risk

**链接**: https://arxiv.org/abs/2612.46775
**作者**: Jin Su and Jian Huang
**来源**: stat.ML cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models based on in-context learning are pretrained across tasks and take an observed sample as context to predict at new query points without parameter updates. Their competitive performance in recent benchmarks raises the question of when such pretrained predictors achieve smaller prediction risk than conventional regression estimators. Focusing on prior-data fitted networks, we compare their mean squared prediction error, averaged over deployment tasks, with that of both specific estimators and entire competing function classes. This comparison centers on the deployment posterior predictive mean, contrasting a competitor's approximation and estimation errors with the pretrained predictor's implementation error and prior-mismatch error. In Gaussian linear, Gaussian process, and smooth nonparametric regression, we characterize when pretrained predictors outperform specific estimators, establish approximation lower bounds for restricted function classes, and derive fi

---

### [153] Looping in Context: Node Classification with Looped Prior-Fitted Networks

**链接**: https://arxiv.org/abs/2612.45524
**作者**: Jeongwhan Choi, Jonghyeok Shin, Jongwoo Kim, Woosung Kang, Noseong Park
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prior-fitted networks (PFNs) for graphs classify nodes on arbitrary graphs in a single forward pass. However, how their predictions are formed across layers remains unclear. For tabular foundation models, mechanistic studies show that depth performs iterative refinement and that a single looped transformer block can recover a full-depth model. We investigate whether this holds for graphs, where each layer also performs one hop of propagation. Six mechanistic experiments on the 12-layer NodePFN across 23 benchmarks show that depth plays two roles. The attention branch transfers the labels in the first layer and becomes redundant and self-repairing in later layers. The message-passing branch remains necessary on homophilous graphs, where the loss caused by removing one hop persists to the last layer. The depth at which predictions form increases with homophily in both NodePFN and GraphPFN, and a two-class analysis explains why no fixed depth is optimal across homophily levels. We propose

---

### [154] Seeing the Unseen: Harnessing the Contextual Potential of SAM3 for Infrared Small Target Detection via Attribute Evidence

**链接**: https://arxiv.org/abs/2612.46534
**作者**: Wen Guo, Fulong Cai, Wuzhou Quan, Mingqiang Wei
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Infrared small target detection remains challenging due to the limited appearance cues of weak and spatially compact targets, making contextual discrimination essential for distinguishing targets from complex backgrounds. Large-scale vision foundation models, such as Segment Anything Model (SAM), offer rich pretrained representations that may capture transferable scene structures and contextual relationships. However, their broad visual perception capabilities do not directly translate into effective infrared small target localization. In this work, we explore how task-specific infrared evidence can harness the contextual potential of frozen SAM3 representations for small target detection. Specifically, we develop three attribute-oriented pathways to model local contrast, background-relative deviation, and scale-dependent responses, providing complementary evidence for target discrimination. Their fused evidence representation modulates the frozen scene context extracted by SAM3, while

---

### [155] VDASplat: Feed-Forward Viewpoint-Guided Decoupled Adaptation and Rendering

**链接**: https://arxiv.org/abs/2612.45778
**作者**: Zhijie Zheng, Xinhao Xiang, Jiawei Zhang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 3D foundation models enable efficient feed-forward reconstruction by predicting cameras and geometry from many images in a single pass. However, we find that the rendering quality of a frozen foundation model barely improves with additional input views. Adapting its representation to each target viewpoint alleviates this issue, but the adaptation and Gaussian decoding are then performed separately for every viewpoint, which incurs a cost proportional to the number of target viewpoints. To this end, we propose VDASplat, a feed-forward framework that shares one adaptation among all target viewpoints of a scene and renders each viewpoint separately. In particular, we devise Adaptive Multi-Viewpoint Aggregation to condition this shared adaptation on all target viewpoints. Then, Viewpoint-wise Gaussian Modulation is introduced to decode the Gaussians once and adjust their attributes for each viewpoint. Extensive experiments on DL3DV and Mip-NeRF 360 show that the pose-free VDASplat achieves

---

### [156] TabVeto: Overruling Missing Values That Switch Sides in TabPFN

**链接**: https://arxiv.org/abs/2612.46917
**作者**: Quanrui Feng
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models such as TabPFN read blank cells as a signal, because blanks often say something about the label. The signal comes from a recording habit, and habits change across hospitals, years and forms. We show that TabPFN keeps trusting the old habit. On 14 public tables with controlled blanks, its AUROC falls from 95.6 to 41.1, below chance, when the relation between blanks and labels reverses. Common imputation leaves much of the old signal in place, and removing the signal is costly when the habit has not changed. We propose TabVeto, which asks before it acts. A second TabPFN that sees only the filled columns serves as the referee. For two classes, we prove that the slope of one regression line, fitted without labels, equals the AUROC that the blanks alone reach on the test batch, minus one half, if the referee is calibrated and the blanks depend only on the label. TabVeto acts when the slope contradicts the old signal or when missingness is new. It equalizes blank ra

---

### [157] Synapo: Contrastive Character Learning for Image-Based Phylogenetic Inference

**链接**: https://arxiv.org/abs/2612.46814
**作者**: Yang Song, Yan Li, Lingfa Meng, Zhongxiang Dai, Samir Bhatt, Hengguan Huang
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Inferring evolutionary relationships from photographs requires more than visual similarity. Visual foundation models provide rich continuous features, but these representations are not explicitly trained to distinguish candidate tree topologies. Meanwhile, established maximum-likelihood tools infer evolutionary relationships from character states, requiring a suitable representation to connect continuous visual features to their discrete-state models. We introduce Synapo, a phylogenetic Boltzmann machine that learns discrete visual features, called characters, with soft state assignments. To learn characters that distinguish tree structures, we design a topology-contrastive loss that compares candidate-tree likelihoods and favors the relationships specified by training reference trees. Experiments on synthetic and real-world benchmarks show improvements over strong image-based baselines, with ablations and feature analyses examining the role of each design choice.

---

### [158] Frozen or Adapted? MedSAM and a Small U-Net for Retinal Vessel Segmentation on Unseen Datasets

**链接**: https://arxiv.org/abs/2612.46131
**作者**: Thanadon Piboonthummasak
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical foundation models such as MedSAM are often adapted to retinal vessels, but it is unclear when they beat a small convolutional network. We trained MedSAM with a frozen encoder, MedSAM with low-rank (LoRA) encoder updates, and a 4.4-million-parameter U-Net on one dataset (FIVES), with 32,000 image tiles and three seeds each. We tested them without adaptation on DRIVE, STARE, CHASE_DB1 and HRF. The two main comparisons and all settings were fixed before HRF was opened. On HRF (45 images), LoRA MedSAM had a higher clDice than the U-Net that received the image and a vesselness map (difference 0.039, 95% CI 0.035 to 0.042). Frozen MedSAM was slightly higher in clDice than this U-Net (0.005, 0.003 to 0.008), but lower in Dice. We then found that resizing had broken the HRF labels. Scoring against the full-size labels gave the same conclusions. An image-only U-Net was stronger than the U-Net with the map. It came within 0.003 clDice of LoRA MedSAM on average over the other three extern

---

### [159] GrC-SAM2: Granularity-Driven Sequential Three-Way Decisions for SAM Mask Refinement

**链接**: https://arxiv.org/abs/2612.46537
**作者**: Qiyang Yu, Yu Fang, Fan Min, Xin Wang, Yan Chen and Xiaoqi Pang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Initial masks from promptable foundation models, such as SAM and SAM2, often contain co-occurring false positives and false negatives despite high overall accuracy. Global re-decoders risk eroding accurate interiors, whereas thresholding static error maps cannot separate decisive local edits from ambiguities that warrant finer inspection. We propose GrC-SAM2 (Granular-Computing for SAM2), a granularity-driven sequential three-way decision framework for prompt-free mask refinement over disjoint spatial granules. Globally conditioned localization first screens region-level omission and false-alarm mass, forming a sparse initial frontier that leaves reliable regions untouched. Active granules then read a shared pre-level state, combining refinement memory with spatial--frequency cues to separate directional pixel errors along complex contours. A granule-induced risk criterion weighs edit risk against workload cost to select Accept, bidirectional Revise, or Defer, with synchronous updates 

---
