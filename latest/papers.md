# 📑 论文索引 - 2026-12-30

共 344 篇论文

---

### [1] Instruction-tuned multimodal large language model for generalizable pedestrian action prediction in urban driving

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0952197626032720&hl=zh-CN&sa=X&d=15639877201183287024&ei=mWYza8XSJfTWieoPtvSoyQs&scisig=AC6f9ef1c-CGC3b3WkRn91vipHVz&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: JS Ham, J Huang, P Jiang, J Moon, S Saripalli, C Kim - Engineering Applications of … 等 (7 人)
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 9.0
**数据来源**: Google Scholar

**摘要**:

> capabilities of multimodal large language models ( MLLM ) for pedestrian behavior understanding. … ), a task-aligned instruction-tuned MLLM framework that uses a structured multimodal … consistently outperforms zero-shot MLLM baselines and

---

### [2] MMSRARec: Summarization and Retrieval Augumented Sequential Recommendation Based on Multimodal Large Language Model

**链接**: https://arxiv.org/abs/2512.20916
**作者**: Haoyu Wang, Yitong Wang, Jining Wang
**来源**: cs.IR cs.MM
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [3] Suppression or Relocation? Safe-Anchored Relocation for LLM Unlearning

**链接**: https://arxiv.org/abs/2612.44629
**作者**: Peng Cui, Xiaotian Lin, Hongcheng Gao, Luqing Wang, Yuyu Luo, Lijie Hu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model unlearning seeks to remove unwanted knowledge without costly retraining. Prevailing unlearning methods typically rely on suppression-based approaches that lower the probability of specific responses. However, our diagnostic analysis across five baselines reveals that much of the suppressed probability mass consistently flows toward the model's original top-$k$ preferences, which may continue to reveal forgotten knowledge through similar expressions. We identify that the root cause is the normalization in softmax, whereby suppressed probability must redistribute but current objectives provide no mechanism to direct this flow. To address this, we propose Safe-Anchored Relocation (SAR), which moves beyond suppression by explicitly relocating probability mass at the token level. SAR constructs dynamic reference branch and current model token sets at each answer position, then employs an InfoNCE-like loss to relocate probability toward reference defined anchors. Both th

---

### [4] Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents

**链接**: https://arxiv.org/abs/2612.44916
**作者**: Arya Raeesi, Isak Olav Sj{\o}berg, Einar N{\ae}vdal
**来源**: cs.OS cs.CL cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The context of a large language model (LLM) agent grows with every tool response. A serving system can free memory by removing the responses the agent has acted on from the key-value (KV) cache. The cache entries of the agent's own messages stay, and they still depend on what was removed. We introduce a method that replays single LLM calls with different cache contents and measures how the agent's next action changes, and apply it to three open-weight LLMs on a coding and a search benchmark. Removing up to 81.4% of the context from the cache changes the agent's next action at least 83.7% less than removing all earlier messages and responses. When the cache is later evicted, recomputing it from only the remaining context gives the first token up to 12.7 times sooner than recomputing it from the full context. Compared with the full recomputation, the cheaper one changes the agent's next action at least 84.9% less than removing all earlier messages and responses. These results suggest tha

---

### [5] d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation

**链接**: https://arxiv.org/abs/2612.44293
**作者**: Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu, Shen Nie, Chongxuan Li, Peng Zhao 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Diffusion large language models (dLLMs) have emerged as a promising alternative to autoregressive (AR) LLMs, offering potential advantages such as parallel decoding and global context modeling. While many efforts have been devoted to improving dLLMs and enhancing their reasoning capabilities, extending dLLMs to agentic settings that involve multiple interaction turns and tackling the inherent accuracy--parallelism trade-off in such long-horizon agentic tasks, remain underexplored. In this work, we study on-policy training for agentic dLLMs and propose d3LLM-v2 (Adaptive-Distilled Diffusion Large Language Model) framework, striking a balance between accuracy and parallelism in long-horizon agentic tasks. (i) We introduce reward-gated agentic RL for dLLMs: due to bidirectional attention and parallel decoding, dLLMs are more likely to generate invalid actions or failed tool calls; moreover, ELBO-based KL regularization provides only a coarse approximation, which becomes unreliable across 

---

### [6] Associative Memory Mergers for Flexible Visual Token Compression

**链接**: https://arxiv.org/abs/2612.42848
**作者**: Ye Liu, Sihan Yang, Ruizhe Chen, Zihan Qiu, Bo Zheng, Xuejing Liu 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual tokenization controls both the visual detail accessible to a multimodal large language model (MLLM) and its sequence cost. Tasks demand different granularities, from coarse scene summaries to the fine local detail that small text and GUI grounding need. Yet concatenation-based connectors (Concat-MLP) fix the merging window through their projection width, and local pooling or single-query resamplers collapse each window into one vector. We introduce Associative Memory Mergers (AMM), visual connectors that summarize each local window in a fixed-size multi-head associative memory of key-value pairs. Shared per-feature projections and a normalized terminal-state readout decouple parameter shapes from window size, so one set of weights can switch spatial and temporal rates. The memory can be built by ridge regression (AMM-TTR) or by gated delta updates (AMM-GDN). With frozen backbone blocks, AMM-GDN reaches Concat-MLP's final alignment loss in approximately 3.7 to $7\times$ fewer ste

---

### [7] Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios

**链接**: https://arxiv.org/abs/2612.44281
**作者**: Quang Truong and Jiliang Tang and Liang Wu
**来源**: cs.AI
**匹配关键词**: Foundation Models, LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale. Chroma instead builds a portfolio of small specialists post-trained on data subsets, matching models orders of magnitude larger with only a few active at inference. However, the portfolio is designed heuristically by partitioning the data once by sampling frequency or domain. We present Auto-Chroma, an agentic framework that casts portfolio design as search over specialist configurations, with memory-augmented large language model (LLM) agents diagnosing evaluated portfolios and proposing new ones from search history. Under the same budget, Auto-Chroma outperforms both heuristics on validation, leads greedy and evolutionary search, and surpasses random search in a fraction of the rounds while post-training far fewer specialists. On CB-II and fev-bench-mini across three univariate and multivariate generalists (4M--28M), its portfolios achieve modest test gains over t

---

### [8] Batch-Invariant LLM Serving by Fixing the Reduction Order in GPU Kernels

**链接**: https://arxiv.org/abs/2612.41668
**作者**: Seongyeon Park, Sebastian Burckhardt, Tyler Sorensen, Jinho Lee, Abhinav Jangda
**来源**: cs.LG cs.DC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) inference serving systems adapt GPU kernels to batch size for performance. These choices can change floating-point reduction orders, causing identical prompts to produce different outputs across batch sizes and positions. This batch variance undermines reproducibility and stability during both inference and training. In this paper, we present Goyo, a system that ensures batch invariance when serving an LLM, i.e., the same outputs for the same input prompts irrespective of the batch size. While existing systems achieve batch invariance by sacrificing performance, Goyo ensures batch invariance with only small overheads over batch-variant state-of-the-art serving systems. Goyo achieves batch invariance by fixing numerical reduction orders while retaining fast GPU kernel execution. It has an offline phase that selects the maximum number of reduction splits from small batch sizes and runtime kernels that use this maximum split count for higher batch sizes, thus en

---

### [9] Escaping Exploitation by Enforcing Exploration in LLM Agents for Materials Discovery

**链接**: https://arxiv.org/abs/2612.43635
**作者**: Shuichiro Ozawa, Izumi Takahara, Teruyasu Mizoguchi
**来源**: cs.LG cond-mat.mtrl-sci
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents propose candidates in scientific discovery, learning from the history of their proposals and evaluations. However, LLMs tend to under-explore: proposals stay close to past candidates, and prompts encouraging exploration have reportedly left exploration metrics unchanged. Here, we test how explicit instructions to explore or exploit shape candidate proposals in a solid-electrolyte search starting from Li$_{10}$GeP$_2$S$_{12}$ (LGPS). Across three frontier models, the agent left to itself stayed near LGPS, as when told to exploit, and rarely proposed candidates predicted to underperform LGPS. Told to explore, it moved to other structural types, producing 9 of the 11 large gains in the best diffusion coefficient, 8 from candidates predicted to underperform the previous best. Alternating instructions let exploitation refine what exploration found: among candidates structurally distant from LGPS, the share meeting solid-electrolyte criteria and outperformin

---

### [10] Accuracy Is Not Validity: Construct Validity Auditing for LLM Essay Graders

**链接**: https://arxiv.org/abs/2612.45094
**作者**: Yaoshuo Wu, Haiqin Yang, Zhong Ming
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In automated English essay scoring, quadratic weighted kappa (QWK) with human scores remains the de facto standard for large language model (LLM) graders. However, QWK on unmodified essays does not reveal whether irrelevant text can inflate scores. Building on prior two-sided behavioral testing, we introduce the Construct Validity Margin (CVM), which compares score inflation from irrelevant edits against score drops from content degradation in units of single-human-rater noise. Evaluating eight open-weight LLM graders reveals that among grader-prompt configurations with QWK of at least 0.5, 18 of 27 on ASAP and 16 of 23 on PERSUADE 2.0 show more score inflation from irrelevant edits than score loss from content degradation. On ASAP, CVM-based selection lowers held-out keyword attack success by 2.48 percentage points relative to selecting by mean positive irrelevant-edit inflation alone, from 58.32% to 55.84%. On four ASAP prompts, compositional edits increase mean test inflation by 4.9

---

### [11] Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers

**链接**: https://arxiv.org/abs/2612.43551
**作者**: Zikang Yu, Jiahai Wang, Jinbiao Chen, Zhanhong Fang, Junyi Luo, Yi Chen
**来源**: cs.NE cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neural Combinatorial Optimization (NCO) for multi-task Vehicle Routing Problems (VRPs) often struggles to balance specialization and generalization, as multi-task learning may sacrifice specialized capabilities due to negative transfer. While model merging offers a retraining-free alternative to synthesize a unified generalist from diverse experts, existing methods rely on fixed merging rules that are ill-suited to perturbation-sensitive NCO models and single-role populations that may lose task-specific capabilities. To address this, we propose Large Language Model (LLM)-Empowered Co-Evolutionary Model Merging (CEMM), a framework that co-evolves merging algorithms and source models. For algorithm evolution, CEMM uses LLMs to generate merging programs tailored to evolving NCO models and selects them according to their task-wise marginal contributions. For model evolution, CEMM uses task-wise NCO objectives to maintain a dual-role population, preserving specialized capabilities while con

---

### [12] QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference

**链接**: https://arxiv.org/abs/2612.44512
**作者**: Seong Hoon Seo, Donghyun Lee, Geonha Lee, Hojoon Kim, Yeonhong Park, Jae W. Lee
**来源**: cs.LG cs.AR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-device large language model (LLM) inference enables low-latency and privacy-preserving computation but faces challenges from limited memory capacity and bandwidth. While quantization can fit a model into limited memory, it degrades accuracy at low bit widths. To recover the loss, existing compensation methods keep residuals alongside the quantized weights or fetch them from the host memory of a discrete-GPU system during single-token decoding, but neither suits an edge device with scarce, unified memory. Yet the same device has what these methods leave unused: a storage tier, and slack to read from it whenever multi-token processing, as in speculative decoding and diffusion LLMs, makes decoding less memory-bound. We therefore propose QUESO, the first system to leverage storage devices to compensate for quantization errors: it keeps residuals in storage and prefetches them within the available slack. Specifically, QUESO integrates low-precision residual quantization, adaptive precisi

---

### [13] LARGE-TRE: Robot Task Planning with Behavior Trees through Large Language Model Fine-Tuning and Genetic Programming

**链接**: https://arxiv.org/abs/2612.45266
**作者**: Azizjon Kobilov, Peizhuo Yu, Jianglin Lan
**来源**: cs.RO cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous robots operating in unpredictable environments need to generate effective task plans quickly. However, automatically producing high-quality plans for complex tasks remains challenging. This paper presents LARGE-TRE, a framework that combines a large language model (LLM) and genetic programming (GP) to generate behavior tree (BT)-based robot task plans from natural-language instructions and improve planning performance through fine-tuning. The framework integrates and automates task-plan generation, evaluation, refinement, collection of high-fitness task plans, and LLM fine-tuning for subsequent tasks. LARGE-TRE is evaluated on simulated mobile manipulation tasks of increasing complexity and compared with baseline methods. The results show that LARGE-TRE generates higher-fitness task plans within seconds, whereas the baseline methods require up to several hundred seconds. Fine-tuning the LLM enables the framework to generalize to more complex, unseen scenarios and to perform 

---

### [14] SAFE: Selective Abstention and Fusion of Experts with LLM Reranking for Knowledge Graph Completion

**链接**: https://arxiv.org/abs/2612.42098
**作者**: Rui Yang, Shishi Tang, Zhipeng He, Yuxuan Li, Mengling Feng, Jianping Man 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge graph completion (KGC) models provide complementary structural and semantic evidence, yet their relative performance varies across datasets, relations, and prediction directions. \rev{Large language model (LLM) reranking is a double-edged sword, promoting a buried correct answer on some queries and overwriting an already-correct top-ranked entity on others.} We propose SAFE (Selective Abstention and Fusion of Experts), a two-level information-fusion framework. At the score level, Relation-Adaptive Dynamic Fusion (RADF) combines heterogeneous experts using relation- and direction-specific statistics without training a gating network, producing a reliable base ranking. At the decision level, a selectively fine-tuned reranker either promotes one listed candidate to rank one or returns an abstention token, leaving the fused ranking unchanged. Training targets are determined by whether the gold entity is present in the candidate pool, rather than by the model's assessment of its o

---

### [15] LLM -Guided Tuning of Active-Element Count in HRIS

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11867338/&hl=zh-CN&sa=X&d=9178805927523445681&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9ee-B-AZAMrcPcULdadz8kNK&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: X Cai, W Duan, J Lee, L Peng, PH Ho - IEEE Internet of Things Journal, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> This work develops a large language model ( LLM )-assisted hybrid optimization framework for … for each candidate count, while an LLM -guided outer search proposes counts for evaluation. … gap, while the incremental benefit of LLM

---

### [16] PolySync: LLM-Agent-Driven Polypropylene Scheduling System

**链接**: https://arxiv.org/abs/2612.44382
**作者**: Renyu Wang, Yinzhou Song, Haigang Li
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scheduling in polypropylene production is commonly formulated as a mixed-integer linear programming (MILP) problem and solved with mature solvers. Daily use is still difficult: a rush order, an unplanned outage, or a price move requires an engineer to change the data and rerun the script, so a planner cannot act on the scenario directly, while letting a large language model (LLM) generate or edit the model makes results hard to reproduce and leaves process regulations unprotected. This study presents PolySync, in which a pretrained LLM performs only agent orchestration: it calls a fixed set of predefined tools and an engineer-built MILP solver, regulations are judged by a program independent of the LLM that no natural-language constraint can rewrite, and operating preferences are stored as records and applied as penalty terms in the objective. In a two-plant, five-grade, fourteen-day polypropylene setting, the system re-solves automatically under compound disruption, reducing the plann

---

### [17] Miqro: Mid-Query Re-Optimization of LLM Semantic Filters over Shared Oracle Labels

**链接**: https://arxiv.org/abs/2612.43986
**作者**: Kyoungmin Kim, Eunjae Jung, Martin Catheland, Elif Balcioglu, Zhengle Wang, Chunwei Liu 等 (7 人)
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A semantic filter returns the documents of a corpus that satisfy a natural-language predicate. Calling a large language model (LLM) on every document gives the answer the user wants but is costly. Existing methods therefore answer most documents with a proxy, a cheaper component that answers in the LLM's place -- a vote over document clusters, a pre-built relevance model, or a model trained for the query -- and call the LLM only on the rest, subject to an accuracy target. Each method fixes one kind of proxy before the run and labels its own sample of documents with the LLM for that proxy. We present Miqro, a semantic filter that combines the three kinds of proxy in one plan and rests on two rules. First, a label is bought from the LLM once and serves every proxy that may answer the labeled document, and a score computed for one proxy becomes an input of the next. Second, a step, such as buying more labels or running another proxy, is taken only if its predicted end-to-end cost is lower

---

### [18] Put the Gold Labels on the Shortcut-Breaking Data: Label Allocation for Robust Distillation from LLM Teachers

**链接**: https://arxiv.org/abs/2612.42458
**作者**: Seunghui Jwa, Minsu Oh, Chanjun Park, Yeo-Chan Yoon
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Small classifiers are distilled from a large language model teacher's labels and made robust by adding training pairs that break a shortcut, a surface cue that often points to the right label but can mislead models that ignore meaning. The out-of-distribution gain of these added pairs is partly lost through the teacher's labels on them: over three sentence-pair tasks and five teachers, it is smaller than under human (gold) labels in 13 of 15 cases. The loss is tied to which pairs the teacher labels, not only how often it errs: gold labels on the added pairs restore the gain, gold labels on the original pairs (the base) do not, and equally many teacher errors cost more on the added pairs. For out-of-distribution accuracy, human labels should go to the added pairs, not where the teacher is least confident. This rule, Gold-on-Added (GoA), significantly beats plain distillation and the reverse allocation in all seven teacher-task combinations and is ahead of or equivalent to uncertainty al

---

### [19] MM-CGPD: A Multi- LLM Framework for Controllable Comment Generation and Dual-Path Offline Simulation to Mitigate Negative-Affect-Driven Group Polarization

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11867855/&hl=zh-CN&sa=X&d=18126015133998310738&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9efnxabPD-Or8JdesgkGyHcO&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: Y Wu, M Liu, F Li - IEEE Transactions on Computational Social Systems, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> To address these gaps, we propose, a multi-large language model ( LLM ) framework for comment generation and path deployment (MM-… using archived Sina Weibo discussion threads and an LLM -based simulated user agent. Here, the

---

### [20] Will It Flip? Single-Run Detection of Answer Flips in Greedy LLM Inference

**链接**: https://arxiv.org/abs/2612.41823
**作者**: Qitao Tan, KL Navaneet, Joymallya Chakraborty, Kushal Kumar, Nicolas Dormont, Abhishek Dan 等 (7 人)
**来源**: cs.CL cs.CV cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Repeated greedy inference with a large language model need not return the same answer. Dynamic batching changes the order of non-associative floating-point reductions, and when the leading token candidates are nearly tied, the resulting perturbation can send a generation down a different path to a different final answer. This answer flipping is well documented but nearly invisible in aggregate accuracy, and the standard remedy, batch-invariant inference, must be applied to every query and slows all of them down. We introduce single-run flip detection, the task of identifying from one inference run the answers that would change if the query were run again. We measure each question's flip probability, the chance that two independent executions disagree. Likely causes of flipping, such as question ambiguity, question difficulty and low model confidence, each explain it only partly. We therefore compare single-run predictors that draw on the prompt, the reasoning trace and the model's hidd

---

### [21] S-GAP: Saliency-Stratified Group Alignment via Permutations for Efficient LLM Prefill with N:M Activation Sparsity

**链接**: https://arxiv.org/abs/2612.42805
**作者**: Maosen Zhao, Peng Ye, Yaoxin Yang, Pengtao Chen, Jiaxin Wang, Tao Chen
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context and batched large language model (LLM) inference increasingly shifts computation toward prefill. Dynamic activation sparsity can reduce its projection-dominated cost, but unstructured masks cannot readily exploit efficient kernels that require regular N:M structure. Fixed groups impose independent local budgets: when salient channels concentrate in one group, limited slots force some to be dropped. We define this mismatch between saliency concentration and local capacity as an N:M saliency collision and introduce the Forced-Drop Rate (FDR) to quantify its severity. We propose Saliency-Stratified Group Alignment via Permutations (S-GAP), a post-training framework for N:M activation sparsity in LLM prefill. S-GAP uses saliency stratification and absorbable channel permutations to reorganize local competition, followed by token-dependent, saliency-aware selection within each group. This design narrows the quality gap while preserving regular execution. For attention, Factoriz

---

### [22] Speech-LLM for Faithful Disfluency-aware L2 Transcription

**链接**: https://arxiv.org/abs/2612.42382
**作者**: Charlotte Zhu, Ling Sun, Shuju Shi
**来源**: cs.CL
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automatic speech recognition (ASR) for second-language (L2) learner speech remains challenging, as disfluency tags such as false starts and hesitations carry diagnostic value for proficiency assessment yet are systematically suppressed by models like Whisper due to inherent post-processing behavior. In this work, we investigate three approaches for integrating large language models (LLMs) with speech foundation models to better preserve and recover such disfluencies: (1) a cascaded approach, in which transcripts produced by a speech foundation model alone are provided as input to an LLM; (2) a representation-based approach, in which acoustic embeddings generated by a speech foundation model serve as input to an LLM; and (3) a multimodal approach that combines both speech foundation model outputs and speech representations through a learned fusion module before passing them to the LLM. Our results show that the cascaded approach fails to improve upon the ASR baseline. The representation

---

### [23] Certified Agentic Integrity: Bounding How Far Misbehaving Agents Can Steer an LLM Team

**链接**: https://arxiv.org/abs/2612.43875
**作者**: Murat Bilgehan Ertan, Xiaochen Zhu, Marten van Dijk, Srinivas Devadas
**来源**: cs.MA cs.AI cs.CR cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In a team of large language model (LLM) agents, one misbehaving agent, whether hijacked, prompt-injected, misaligned or faulty, can steer the others through its messages to a wrong answer or a harmful action. Most defenses try to detect a misbehaving agent but prove no limit on its influence. We ask whether collaborating agents, each holding facts the others need, can still bound a misbehaving agent's influence. We define certified agentic integrity (CAI), a guarantee that bounds how far any k misbehaving agents can change the probability of anything the other agents see and do, and prove that no CAI certificate exists when one agent's messages always reach another agent directly. Our protocol, the CAI billboard, therefore routes agents' claims, such as answers or facts, through a trusted moderator that posts a claim on a billboard, read by every agent, only when the number of agents proposing it plus Gaussian noise clears a threshold. Facts that many agents propose thus post, while on

---

### [24] When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling

**链接**: https://arxiv.org/abs/2612.44885
**作者**: Jiahao Yuan, Ziyang Wang, Chunhang Zheng, Jinyang Wu, Siyu Yan, Xinglin Wang 等 (10 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adaptive test-time scaling allocates extra compute only under large language model (LLM) uncertainty, assuming confidence signals correctness and resampling uncovers alternatives. Mode-seeking post-training breaks both premises: Reverse-KL alignment concentrates mass on canonical trajectories with vanishing penalty for erased modes, so wrong dominant strategies match deterministic steps in low entropy and consensus. Formalizing this failure across allocation, proposal generation, and pruning as the \emph{homogenization trap}, we prove that single-policy output gates cannot separate deterministic steps from confident collapse, whereas floored forward divergence against an uncollapsed reference LLM restores separability. We present \textbf{CoRe-Search}, a training-free framework over unified reasoning trees that triggers expansion via a parallel reference prefill or black-box probe, forks a brief opening pivot alongside an intact policy anchor, and shields new branches across a protected

---

### [25] Clinical prediction models written by a large language model without patient data: a frozen evaluation in the International Stroke Trial

**链接**: https://arxiv.org/abs/2612.42073
**作者**: Zhiyu Liu, Xinyu Yang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clinical prediction models are fitted to patient data, yet much of what they encode is published knowledge. We asked whether a frontier large language model (LLM) can write a complete prediction model from the definitions of the population, outcomes and inputs alone, without seeing any patient. GPT-6 Astra wrote logistic models for death or dependency at 6 months, death at 6 months and death at 14 days after acute ischaemic stroke from 25 variables recorded at randomisation in the International Stroke Trial; 113 runs were frozen in version control before any outcome was read. In 7,578 patients randomised later, the mean of 41 runs reached a C statistic of 0.788 for death or dependency, against 0.794 for a logistic regression fitted to 11,707 earlier patients (difference -0.006, 95% CI -0.009 to -0.002; non-inferior with a margin of 0.03) and 0.780 for the trial's own prognostic model, and it was well calibrated (observed/expected 0.98, slope 0.96). Linear models fitted to subsets neede

---

### [26] MM-CGPD: A Multi-LLM Framework for Controllable Comment Generation and Dual-Path Offline Simulation to Mitigate Negative-Affect-Driven Group Polarization

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11867855/&hl=zh-CN&sa=X&d=18126015133998310738&ei=mWYza_2QIPqY6rQP76XAiAw&scisig=AC6f9efnxabPD-Or8JdesgkGyHcO&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=2&folt=kw-top
**作者**: Y Wu, M Liu, F Li - IEEE Transactions on Computational Social Systems, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> To address these gaps, we propose, a multi- large language model (LLM) framework for comment generation and path deployment (MM-CGPD). … These findings suggest that MM-CGPD provides an interpretable multimodel framework for

---

### [27] AGE: Aggregating Generations as Evidence for Composed Image Retrieval

**链接**: https://arxiv.org/abs/2612.41543
**作者**: Yizheng Huang, Yueting Chen, Jimmy X. Huang
**来源**: cs.CV cs.IR
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Zero-shot composed image retrieval (ZS-CIR) retrieves a target image from a reference image and modification text without task-specific training. A common training-free pipeline asks a multimodal large language model (MLLM) to generate a target description and then retrieves images by CLIP similarity. This pipeline has two sources of error. A single stochastic description may omit or misinterpret details required by the modification. Global CLIP similarity may also misorder retrieved candidates because it does not directly verify the requested change. We propose AGE (Aggregating Generations as Evidence) for Composed Image Retrieval, a training-free sample-and-aggregate MLLM inference pipeline. AGE treats each MLLM generation as partial evidence rather than a final decision. At the query stage, it samples target descriptions and pools their embeddings to retrieve a candidate set. At the candidate stage, the same MLLM produces repeated relevance grades for small candidate groups. Graded 

---

### [28] Duet-OPD: Seeing with VLM, Reasoning with LLM

**链接**: https://arxiv.org/abs/2612.42664
**作者**: Wenxuan Zhu, Shuming Liu, Jinjie Mai, Bang An, Wenqing Cui, Osama N Hassan 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Duet-OPD, an on-policy distillation (OPD) method that trains a vision-language model (VLM) with two kinds of teachers: a VLM teacher, which sees the image, and a text-only large language model (LLM) teacher, which cannot see the image but may have stronger reasoning ability. Like a duet in which each singer takes one part, Duet-OPD splits the student's response into visual and reasoning tokens by how much each token's prediction changes when the image is degraded, and gives each part its own teacher. With both teachers (dual-teacher setting), visual tokens are supervised by the VLM teacher and reasoning tokens by the LLM teacher. With only the LLM teacher (single-teacher setting), visual tokens are anchored to the frozen initial student, and reasoning tokens are supervised by the LLM teacher. We evaluate on three student-teacher pairs (Qwen2.5-VL, Qwen3-VL, InternVL3.5) and multiple benchmarks. In both settings, Duet-OPD outperforms the baselines in terms of visual reasoning

---

### [29] GridOPA: A Large Language Model Agent for Cyber-Physical Power System Operations

**链接**: https://arxiv.org/abs/2612.44541
**作者**: Qiliang Jiang, Yitian Zhou, Shiyi Zhao, Mengxiang Liu, Ruilong Deng
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rising penetration of converter-interfaced renewables and deepening cyber-physical coupling make power system operations increasingly complex and costly. Recent advances in large language models (LLMs) offer promising opportunities to automate these operational workflows. However, existing LLM tools mainly act as passive generators or translators of static and predefined models, rather than enabling LLMs to actively and autonomously operate power grids. In this paper, we develop PyCPSim, an open-source cyber-physical power system simulation platform that couples continuous electromagnetic-transient dynamics with a three-layer asynchronous information layer for multirate co-simulation. Building on PyCPSim, we propose GridOPA, an LLM agent for autonomous cyber-physical power system operations. Given an engineer's objectives, constraints, and permitted actions, GridOPA constructs or selects a study case, autonomously explores candidate electrical and control modifications in simulatio

---

### [30] Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution

**链接**: https://arxiv.org/abs/2612.44623
**作者**: Jincheng Wang, Min Zheng
**来源**: cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard because directives are unstructured and traces require auditing for both path adherence and rule compliance. We present AgentGo, the first path-directed testing framework for directive-following LLM agents. Building on agent control-flow graph (ACFG) compilation, AgentGo models any target path as an ordered branch-decision sequence and solves its joint guards with Z3 to synthesize a concrete user prompt. After execution, it passively aligns traces over the full ACFG and uses an alignment-assisted three-judge oracle to separate passes from path deviations, execution violations, generation issues, and environment limits. Across 269 directives and 4,808 runs over two harnesses and four LLMs, AgentGo raises macro 

---

### [31] DiscoAgent: LLM-Based Agents That Discover Context to Operationalize Theory in Trace-Based Learning Analytics

**链接**: https://arxiv.org/abs/2612.14896
**作者**: Dominik Glandorf, Seyed Parsa Neshaei, Fares Fawzi, Ekaterina Shved, Fatma-Bet\"ul G\"ures, Harvey Ngoe Kolle 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] FLARE: Flight Length and Reward Estimation from LLM Preferences in Drone Swarms

**链接**: https://arxiv.org/abs/2612.44648
**作者**: Hadi Fares, Ammar Mohanna
**来源**: cs.MA cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study preference learning for teams of seven simulated drones. Under neutral instructions, a language model chose the longer flight in 55.9% of 143 comparisons with step counts hidden and 93.7% on the same pairs with counts shown. We trained policies on separate judgments that prioritized survival. Averaging step scores left their offset undetermined. Shifting that offset changed survival without changing predicted preferences. We compared learned and constant rewards restricted to the same region near demonstrations. On Formation, the constant earned higher return under a tight restriction (1,021 versus 792). With a wider restriction, both returns fell and the ranking reversed (329 versus 540). On Escort, the learned reward reduced drift at the wider setting, but all 20 gated policies had higher tracking error than a stationary reference over a fixed window.

---

### [33] SLA-UCB: Retargetable LLM Routing Under Request-Level Outcome Constraints

**链接**: https://arxiv.org/abs/2612.43348
**作者**: Song Lai, Shunyu Yao, Ji Cheng
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Production LLM routers must satisfy service-level objectives that shift across tenants and incidents, including floors on quality, safety, or reliability and ceilings on cost or latency. Preference-tunable routers scalarize outcomes before learning, and we prove that scalar feedback imposes a rank barrier: no router trained on scalarized rewards can certify a constraint outside the span of its training weights. We formulate policy-layer routing as a retargetable vector-SLA contextual bandit whose serving-time descriptor specifies both reward weights and outcome thresholds. Our method, SLA-UCB Router, decouples per-outcome estimation from request-time execution by maintaining one shared-feature ridge estimator per logged objective, filtering candidates with one-sided confidence bounds, maximizing optimistic utility over the certified set, and falling back to a safe baseline or abstaining when nothing is certified. One trained router serves unseen weights and thresholds zero-shot in 0.33

---

### [34] Statistical Inference for Prompt-Dependent Pareto Ranking in Multi-Objective LLM Evaluation

**链接**: https://arxiv.org/abs/2612.43646
**作者**: Xiuqi Han and Yuantong Li and Zhan Li and Peng Wu and Will Wei Sun
**来源**: stat.ML cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly evaluated across competing objectives, such as helpfulness, accuracy, and conciseness. The trade-offs among these objectives can vary substantially across prompts, and sampling uncertainty can fundamentally alter which models appear Pareto-optimal. We develop a statistical framework for prompt-dependent Pareto ranking in multi-objective LLM evaluation from noisy, vector-valued pairwise comparisons. We introduce a prompt-dependent multivariate Bradley-Terry model that captures prompt heterogeneity and cross-objective dependence through Ising-type interactions. We show that these interactions can reverse the ordering of models implied by their latent abilities, motivating a ranking target based on prompt-specific average-win probabilities. Statistical inference for this target is challenging because the scores are nonlinear functions of the underlying parameters, and Pareto membership depends discontinuously on the signs of many correlated sc

---

### [35] Trading Off Autonomy and Learning with Adaptive LLM Cascades

**链接**: https://arxiv.org/abs/2612.45373
**作者**: Yilun Hua and Yoav Artzi
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger model to the smaller student, whenever the larger model is queried. This creates a non-stationary system, with both the router and the student constantly adapting. The process trades off the overall performance of the system and the autonomy of the small model, which reflects the privacy of the computation. We treat routing as a contextual bandit problem, and experiment with several non-stationary data stream distributions. Experiments demonstrate the effectiveness of our method, and show that competing incentives can be balanced to significantly advance the Pareto efficiency of LLM serving, even without access to the teacher's logits (i.e., with API models).

---

### [36] Inheritance as an Admission Test for LLM Prompt Merge Operators

**链接**: https://arxiv.org/abs/2610.29023
**作者**: Zan-Kai Chong, Hiroyuki Ohsaki, Bryan Ng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent

**链接**: https://arxiv.org/abs/2503.02519
**作者**: Xingzuo Li, Kehai Chen, Yunfei Long, Xuefeng Bai, Yong Xu, Min Zhang
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [38] Attributing Coordination in LLM Social Simulations: A Game with Exact equilibrium

**链接**: https://arxiv.org/abs/2612.42537
**作者**: Yosra Kazemi, Linh Le, Rishika Bansal, Melanie Bui, Mohsena Akter Drishty, My Chiffon Nguyen 等 (8 人)
**来源**: cs.CY cs.AI cs.GT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Social simulations are routinely used to investigate the behaviour of many interacting agents in a game-theoretic environment, where their behaviour is influenced by incentives in the game, their understanding of the rules, and the identities of the players they represent. In this work we use Claude agents to study a game where five middle powers including a regulatory market bloc (e.g., the European Union) invest in frontier AI oversight research, while the United States and China respond. We consider 7,776 total policy profiles and estimate payoffs for each. We identify three pure-strategy Nash equilibrium, including a coordination trap in which all five middle powers invest in their own oversight and none benefit from switching policies individually. We find that the middle powers can escape the coordination trap in the first round out of 40 runs across four different prompt conditions. We also find that the division of the work among the middle powers depends on how we describe the

---

### [39] SkillMonitor: Applicability-Driven Dynamic Skill Injection for LLM Agents

**链接**: https://arxiv.org/abs/2612.44826
**作者**: Xi Wang, Chunxiao Gao, Haixin Feng, Bo Yan, Hongyi Su, and Yang Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reusable skills enhance LLM agents by supplying external procedures distilled from prior executions. However, most existing methods inject skills globally before execution, failing to adapt to changing observations during agent-environment interaction. Several recent methods retrieve skills at each step, but rely on proxies such as skill-context similarity or model uncertainty rather than the applicability of a skill to the current step, limiting injection precision. To this end, we propose SkillMonitor, which enables applicability-driven dynamic skill injection. In the offline stage, SkillMonitor mines failure trajectories to extract useful skills and summarize their applicable context features, which are then used to synthesize data with explicit skill-context applicability signals for training a lightweight 0.6B cross-encoder monitor. In the online stage, this monitor dynamically decides at each step whether to inject a skill, with an LLM judge verifying the decision. Experiments wi

---

### [40] TokenPilot: Cache-Efficient Context Management for LLM Agents

**链接**: https://arxiv.org/abs/2606.17016
**作者**: Buqiang Xu, Zirui Xue, Dianmou Chen, Chenyang Fu, Chiyu Wu, Caiying Huang 等 (10 人)
**来源**: cs.CL cs.AI cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] Automating AI Incident Management: The ASPIRE Framework for Standardized Response in Critical Infrastructure

**链接**: https://arxiv.org/abs/2612.41834
**作者**: Avinash Agarwal and Manisha J. Nene
**来源**: cs.CY cs.AI cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial Intelligence (AI) is increasingly embedded in critical infrastructure and core organizational processes. However, most incident response mechanisms remain reactive, manual, and poorly suited to AI-specific failures. This gap creates operational, regulatory, and managerial risks for organizations that rely on automated systems. This article introduces the ASPIRE framework, Automated and Standardized Playbooks for AI Incident Response based on Evidence, which provides engineering and technology managers with a structured, evidence-driven method for developing consistent responses to AI incidents. The framework demonstrates how historical incident data can be transformed into actionable, repeatable guidance that supports decision-making and operational governance. Following a design-science research approach, a proof-of-concept prototype is developed and evaluated, using a fine-tuned Large Language Model (LLM) to classify real-world incidents and generate structured response pl

---

### [42] Unifying seismic measurements reveals computational plasticity in a large language model

**链接**: https://arxiv.org/abs/2612.44155
**作者**: Zicheng Gai, Jiahao Zhao, Jingyi Wang, Jiale Tang, Nan Xu, Daniel Dajun Zeng
**来源**: cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A central goal of scientific machine learning is to translate complex observations into quantitative descriptions of the physical world. Here we pursue this goal in seismology with SeisAct, a single model that unifies diverse seismic measurements. SeisAct combines high-resolution waveform features with contextual representations learned by a pretrained large language model. Across seven core measurements on five datasets, SeisAct achieves state-of-the-art performance overall, ranking first or second on 14 of 17 metrics and on 15 with token-guided correction. Its frozen representations further enable generalization beyond the original supervision. Surprisingly, increasing backbone size from 0.6 to 4 billion parameters yields no consistent improvement in measurement accuracy. This finding motivates mechanistic experiments that reveal pronounced computational plasticity, whereby models sustain similar accuracy despite substantial changes in component importance with initialization, networ

---

### [43] SetupX: Can LLM Agents Learn from Past Failures in Functionality-Correct Code Repository Setup?

**链接**: https://arxiv.org/abs/2605.26186
**作者**: Zihang Zhou, Ziqian Ren, Yukai Wu, Yingjie Xiong, Wei Zhou, Chao Peng 等 (10 人)
**来源**: cs.SE cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] Estimands and Evaluation Validity for Tool and Skill Use in LLM Agents: A Critical Review

**链接**: https://arxiv.org/abs/2609.33153
**作者**: Shuyang Zhang (The Hong Kong Polytechnic University, Hong Kong, China)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] BrowserArena: Evaluating LLM Agents on Real-World Web Navigation Tasks

**链接**: https://arxiv.org/abs/2510.02418
**作者**: Sagnik Anupam, Davis Brown, Shuo Li, Jessica E. Liang, Eric Wong, Hamed Hassani 等 (7 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] Checkpoint Jitter in LLM Fine-Tuning: Measurement, Mechanisms, and Reliable Evaluation

**链接**: https://arxiv.org/abs/2612.42706
**作者**: Shijie Dong, Zixiang Jin, Jiaxuan Li, Shihao Dong, Yan Wang
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning practice reads the score of a single checkpoint as the state of the model, yet item by item much of what changes between checkpoints is transient, and more samples cannot remove it. In supervised fine-tuning of three LLM families at a constant learning rate of $10^{-5}$ or more, about 85% of the mean squared change in an item's pass rate between checkpoints 125 steps apart does not persist. We call this non-persistent part checkpoint jitter. At $10^{-5}$, 90% of it decorrelates within about 55 steps. Data order drives most of this item-specific jitter. The jitter variance grows with the learning rate $\eta$, scales close to $\eta/\sqrt{B}$ across batch sizes $B$, as in Adam's scaling rule, and nearly vanishes once the rate has decayed. To estimate per-item pass rates reliably under jitter, we introduce SSF, an online state-space filter that includes the jitter in each current estimate and carries only the persistent item state forward. After a shared 64-sample start, SSF us

---

### [47] LLM -powered data agents: A comprehensive survey on large language models for data mining and analytics

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciopen.com/article/10.26599/BDMA.2026.9020044&hl=zh-CN&sa=X&d=8661481856394848920&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9ecU7ejTfE5gdZy58-RxJRzb&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: Z Ma, F Zhang, H Su, Y Ao, Z Cao, Y Li 等 (9 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Large Language Models (LLMs) increasingly support data management and analytics, yet “data agent” is often applied to ordinary models, retrievers, and query generators. We define an LLM -powered data agent as a goal-directed system that

---

### [48] Large Language Model Post-Training: An Analytical Survey of Functional Roles and Behavioral Evidence

**链接**: https://arxiv.org/abs/2604.07941
**作者**: Shiwan Zhao, Zhihu Wang, Xuyang Zhao, Jiaming Zhou, Caiyue Xu, Chenfei Liu 等 (10 人)
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] CacheWhisper: Efficient Latent Communication for Multi-LLM Collaboration via Cache Sketch Sharing

**链接**: https://arxiv.org/abs/2612.41954
**作者**: Yibin Wang, Hongcheng Li, Xiaoyan Gu, Rong Yin, Yanwei Liu, Weiping Wang
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-LLM collaboration has emerged as a promising paradigm for solving complex tasks with complementary model capabilities. Existing collaborative systems predominantly rely on text-based communication, which suffers from decoding latency, semantic loss, and growing context overhead. Recent studies have explored cache-level latent collaboration methods, which enable richer semantic transfer by sharing KV caches as a communication interface between models. However, they require transmitting large layer-wise cache states whose size scales with context length and model architecture, incurring substantial communication cost. In this paper, we propose CacheWhisper, a lightweight yet efficient cache sketch sharing framework for latent collaboration among LLM agents. Instead of transmitting the full KV cache, CacheWhisper distills layer-wise key and value caches into fixed-size input-conditioned thought sketches, which serve as a compact latent communication interface. Specifically, the shar

---

### [50] On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents (Extended Version)

**链接**: https://arxiv.org/abs/2611.11506
**作者**: Brijesh Dongol
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] When Thought Takes Hold: Persistent Reasoning Memory for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2612.42852
**作者**: Wenhao Yuan, Chenchen Lin, Jian Chen, Jinfeng Xu, Handi Chen, Zewei Liu 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents reason across multiple interaction rounds while incorporating new observations and intermediate results. However, crucial reasoning information may remain implicit in internal representations and be underutilized in subsequent computation, while final answers may fail to reflect conclusions established during reasoning. Existing approaches often preserve reasoning histories or extend context, but pay limited attention to maintaining evolving internal states throughout reasoning and answer generation. In this paper, we propose \textbf{P}ersistent R\textbf{e}asoning-\textbf{S}tate In\textbf{t}egrati\textbf{o}n (\textsc{Pesto}), a latent memory framework for long-horizon LLM agents that consolidates latent reasoning evidence across interaction rounds and carries it forward to subsequent reasoning and final-answer generation. We maintain this state through gated memory updates and integrate it into Transformer computation via memory-guided attention. To learn effect

---

### [52] 3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics

**链接**: https://arxiv.org/abs/2612.41623
**作者**: Ali Bahri, Hongliang Li, Mehrdad Noori, Mahdi Beitollahi, Sobhan Hemati, Mehdi Setayesh 等 (8 人)
**来源**: cs.RO cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting 3D point motion under robot actions is essential for anticipating and planning physical interactions. Neural world models learn these dynamics implicitly from large-scale interaction data, including physical and geometric relationships that are already known. We instead study programmatic world models: executable programs that map 3D observations and robot actions to future point positions. We propose 3DProgramWorld, to our knowledge, the first such framework for dense, action-conditioned 3D dynamics. A large language model (LLM) leverages its physical knowledge to write the program, including its own learning algorithm, which fits the program to thousands of recorded clips beyond the LLM's context. The program encodes physical and geometric rules and learns from data which objects move and how they move. The LLM refines the program by analyzing its errors and designing targeted physical experiments. On BEHAVIOR-1K, the program achieves a lower mean error than PointWorld, a 

---

### [53] QwenQPU: A Large Language Model with an Internal Quantum Processing Unit

**链接**: https://arxiv.org/abs/2612.44012
**作者**: Xi Zhao, Jianhong Lv, Xuejun Zhang, Qisen Wu, Xiangxu Mu, Jingbo Wang 等 (9 人)
**来源**: quant-ph cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We used weight-space programming to build QwenQPU, a language model with a classical quantum circuit simulator encoded in the weights of four standard Qwen layers. Without gradient training, these layers store complex amplitudes in recurrent memory, apply gates and compute event probabilities over successive forward calls. On 48 supplied circuits, the same checkpoint solved 4 tasks with access to the simulator disabled and all 48 with access enabled, at an absolute tolerance of $5\times10^{-5}$ for both requested probabilities. Qiskit also solved all 48 matched requests with lower latency. The compiler specifies where each amplitude resides, allowing us to verify the stored states to a normalized infidelity below $7.1\times10^{-12}$. In a separate one-qubit experiment, reversing the sign of one stored amplitude shifted the output probability from 14.64% to 85.36%, as predicted.

---

### [54] PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair

**链接**: https://arxiv.org/abs/2612.44616
**作者**: Peng Ying, Zhongnian Li, Xinzheng Xu, Zhixiao Wang
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When LLM agents combine specialized skills, intermediate outputs may contain both the findings needed for subsequent decisions and sensitive records. Cross-skill authorization ambiguity arises when users authorize each step of a workflow without specifying which parts of these outputs the agent may share with a given recipient. This ambiguity can lead to privacy leakage even when the agent delivers the correct results to the intended recipient. Strict controls can block legitimate submissions, while permissive checks may miss sensitive fields in attachments. We introduce PrivRepair, a runtime privacy defense for multi-skill workflows based on task-aware bidirectional tracing and repair. From the full task history, PrivRepair infers task requirements and permitted disclosures for each purpose and recipient. It traces dependencies backward from the current operation and forward from restricted fields to identify potential disclosure paths. PrivRepair recommends changing output fields or 

---

### [55] Efficient Serving of LLM Agents on MoE Models

**链接**: https://arxiv.org/abs/2612.44757
**作者**: Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz, Kunle Olukotun, Srikant Bharadwaj, Ren\'{e}e St. Amant
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models. However, since prior work addresses agentic workflows and MoE serving optimization separately, serving systems typically handle their bottleneck of expert data movement without exploiting higher-level agentic workflow behavior. We introduce the slice, an abstraction of an LLM request's role in an agentic workflow, and show that each slice prefers to activate its own block of experts. As the serving engine knows the slices of each request before generation, we propose a system that lets the slice rather than the request determine where each token is generated. Slice-aware request dispatch increases expert locality by steering each slice to a dedicated GPU pool. Since the expert working set of each pool is known before its requests arrive, the pool provisions it in advance to exploit the increased locality, both in the case of HBM backed by CPU DRAM

---

### [56] LLM Wardens: Mitigating Adversarial Persuasion with Third-Party Conversational Oversight

**链接**: https://arxiv.org/abs/2605.08321
**作者**: Lennart Wachowiak, Scott D. Blain, David Williams-King, Samuele Marro
**来源**: cs.LG cs.AI cs.CY cs.HC cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [57] Drifting and Merging: The Dynamics of LLM Degeneration

**链接**: https://arxiv.org/abs/2612.30866
**作者**: Xin Du, Shan Yin, Bin He
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] PGS: Effective LLM Code Refinement via Property-Oriented and Structurally Minimal Feedback

**链接**: https://arxiv.org/abs/2506.18315
**作者**: Lehan He, Zeren Chen, Zhe Zhang, Xiang Gao, Lu Sheng
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Hierarchical Causal Distillation: Selecting Sufficient Causal Supervision

**链接**: https://arxiv.org/abs/2612.41933
**作者**: Jacqueline C.K. Lam, Victor O.K. Li, Yang Han, Tingyu Mo, Jon Crowcroft
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Distilling a large language model (LLM) requires choosing which aspects of its computation a smaller student should preserve. A student can match its teacher's answers yet respond differently when an intermediate value changes. We introduce Hierarchical Causal Distillation (HCD) to select supervision that preserves the teacher's responses. HCD trains students with different combinations of supervision on answers, reasoning programs, their circuits, and internal states. All candidates face the same intervention requirements. Among those that meet the requirements, Unified Causal Minimum Description Length (UCMDL) selects the shortest joint description of the teacher's computation and its correspondence to the student. We give a finite-family confidence bound for this selection rule. On two controlled transformers with known programs, behavioral, program, and circuit supervision (BPC) yielded the shortest descriptions that met the empirical thresholds. Across seven arithmetic and medical

---

### [60] HyperPrune: Hyperbolic Visual Token Pruning for Efficient Multimodal LLMs

**链接**: https://arxiv.org/abs/2612.42791
**作者**: Arnau Barrera-Roy, \`Alex Pujol Vidal, Micha{\l} Choi\'nski, Marc Oliu, Sergio Escalera, Kamal Nasrollahi 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In Multimodal Large Language Models (MLLMs), visual tokens multiply with image resolution and video length and can make up 95% of the input token sequence, dominating the prefill latency and the KV cache. While Visual Token Compression can cheaply reduce this overhead, current methods degrade sharply at extreme budgets, where only a small percentage of the token sequence is retained. We find that, at these extreme budgets, the tokens worth keeping are determined by two complementary signals: how much the LLM relies on a token to generate its answer (reliance) and how much the token bears on the specific question at hand (relevance). Based on this finding, we introduce HyperPrune, a lightweight scorer placed before the LLM that leverages the polar representation of a learned hyperbolic embedding to separate both signals. The radius encodes reliance, self-distilled from the frozen MLLM's attention, and the angle to the question encodes relevance, learned contrastively from answer-groundi

---

### [61] Understanding and Improving LLM Reasoning Reliability in Multimodal Geometry Proofs

**链接**: https://arxiv.org/abs/2612.42926
**作者**: Junyi Liu, Stanley Kok
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown promising capabilities in mathematical reasoning, yet their reliability remains challenging due to reasoning failures in generated proofs. Geometry proof tasks further amplify this challenge as they require multimodal understanding of diagrams and texts and logically consistent intermediate reasoning. In this work, we first analyze LLM-generated geometry proofs to characterize recurring reasoning failure patterns and then develop a verification framework that integrates multimodal grounding with symbolic reasoning. The framework transforms diagram-text inputs into grounded symbolic representations, performs deductive reasoning, and provides reasoning trajectories as structured feedback for proof revision. Experimental results demonstrate improved accuracy and consistency of LLM-generated proofs, highlighting the potential of verification-oriented approaches for reliable generative AI reasoning.

---

### [62] Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance

**链接**: https://arxiv.org/abs/2612.42483
**作者**: Jianxing Liu, Wan Huang, Siqi Meng, Yilin Xiao, Yu Liu, Lihong Wang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents fall short in group workflows because single-user designs overlook distributed knowledge, diverging goals, and asymmetric decision authority. Team agents use one or more software agents to help interdependent human members coordinate information, shared state, and joint action. Yet adding agents does not guarantee better teamwork: without cross-stage governance, they can lose attribution and approval status, leak private context across channels, and shift checking and repair onto humans. Prior surveys examine group interaction, agent communication, multi-principal authority, and privacy separately, rarely tracing cross-stage transitions or evaluation boundaries. This survey makes three contributions. First, we formalize the multi-user setting, team agent, and team-agent task. We distinguish the number of human users from the number of software agents and organize the literature around six themes. Second, we compare mechanisms for information sharing, t

---

### [63] Failure Is Not a Score: When LLM-Agent Benchmarks Count Broken Runs

**链接**: https://arxiv.org/abs/2612.42603
**作者**: Md Sharif Hossain, Sheikh Faez Mahmud, Khondokar Radwanur Rahman, Md Nahiduzzaman
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Security benchmarks for tool-using LLM agents report how often an agent completes its task and how often an attack succeeds. Both numbers can come from runs that never worked. On twelve model endpoints, AgentDojo's ToolFilter defense brings attack success close to zero, but benign utility falls on every endpoint, by 44 to 100 percentage points. Logs and a controlled ablation trace the loss to two implementation faults, not to the idea of restricting tools: the serving stack drops tool definitions when tool calls are disabled, and the filter's question stays in the conversation, so the agent answers it instead of doing the task. Fixing both raises benign utility from 6 to 66 and from 5 to 58 of 97 tasks on two models. Under attack, the original filter's zero attack success comes from runs in which the injection reached the agent once in 97, whereas the fixed filter is exposed in 84 runs and still blocks 45 of the 54 attacks that succeed without a defense. Published AgentDyn logs show th

---

### [64] How Good Must a Detector Be? Graded Failure Detection for LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.42216
**作者**: Sami Rashid, Md Akil Raihan Iftee, AKM Mahbubur Rahman, Sajib Mistry
**来源**: cs.MA cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent LLM-based multi-agent systems use detectors to identify erroneous messages and trigger interventions such as discarding, regenerating, or revising. However, detectors are typically evaluated as classifiers or by end-task gains in a single configuration, leaving unclear whether interventions based on imperfect predictions actually improve the system's final answer. Missed errors can propagate across agents, whereas false alarms can damage correct messages, with both effects depending on an agent's position and interaction topology. Thus, detector evaluation must determine whether the benefits of intervention outweigh its potential harm. To address this, we introduce a framework to evaluate detector reliability and its impact on system performance, grade detectors by completeness and accuracy, and derive a necessary and sufficient help-harm condition for each intervention. We then extend this condition to predict final-answer error based on detector grade, intervention, topology, 

---

### [65] How Far Can Agents' Journals and Retrospectives Be Trusted? An Empirical Study of Control Incidents in Production LLM-Powered Agents

**链接**: https://arxiv.org/abs/2612.43023
**作者**: Chadi Abi Fadel (Peaklight AI)
**来源**: cs.SE cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teams that run LLM-powered agents limit them with written rules, tool guards, external controls and reviews. How these controls fare is increasingly studied through records that agents write. We study two such records in a one-person startup, a dated journal and session retrospectives, and check them against system logs. Language models extracted and coded the 891 incidents and carried out the log check. In one incident, an agent handed over work noting that all code was pushed; two of three repositories had unpushed commits. In the planned check of 50 sampled incidents, 21 were confirmed, 20 partly confirmed, 8 contradicted and 1 not checkable. In a form added later, logs showed the central event in 31 and contradicted a stated detail in 17; 11 of these details were in the agent's account. Failed tool guards and reviews were coded as ineffective more often than bypassed (57 against 8; 46 against 9). Among recorded incidents, external controls were coded as held more often than written

---

### [66] Gumbo: Gumbel Optimized High-Temperature Speculative Sampling

**链接**: https://arxiv.org/abs/2612.44440
**作者**: Jonah Wonkyu Yi, Daniel Y. Fu, Yu-Xiang Wang
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative sampling is a widely used method for losslessly accelerating Large Language Model (LLM) inference. State-of-the-art speculative sampling methods (e.g. EAGLE series) use a dynamic draft tree where the draft tree structure is adjusted based on context with drafter temperature implicitly set to $T=0$, i.e. greedy drafting. However, greedy drafting performs poorly as the temperature of the target model increases. Moreover, we show that naively instantiating the dynamic draft-tree with drafter temperature $T>0$ leads to an incorrect distribution. Exact fixes exist, but naively recovering the reranked draft distribution is computationally prohibitive, requiring $O(|V|^k)$ computation, where $V$ and $k$ denote vocabulary and number of child nodes. We address these limitations by introducing Gumbo, a new speculative sampling algorithm designed for high-temperature settings that uses only $O(|V|)$ compute. Gumbo is drafter-invariant in that it does not require the draft distribution

---

### [67] CONSCIENTIA: Adversarial Dialogue Causally Steers LLM Agents

**链接**: https://arxiv.org/abs/2604.09746
**作者**: Aarush Sinha, Arion Das, Soumyadeep Nag, Charan Karnati, Shravani Nag, Chandra Vadhan Raj 等 (10 人)
**来源**: cs.MA cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [68] AutoResearch-SQL: Evaluating LLM Agents for Text-to-SQL Model Improvement

**链接**: https://arxiv.org/abs/2612.41495
**作者**: Rongguang Wang, Zheng Wang, Yewen Wang, Tao Sheng, Sujith Ravi, Dan Roth
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Improving a text-to-SQL model requires researchers to identify promising methods, test them within a compute budget, and revise their plans as evidence accumulates. Can LLM agents make these decisions effectively? We introduce AutoResearch-SQL to study this process from literature review through model evaluation. We evaluate proposals from 13 LLMs and compare six agents that train Gemma 4 12B under a budget of 384 GPU-hours per run. We measure training gains on BIRD-dev by comparing each tuned model with its base under the same inference procedure. Three findings emerge. First, proposal quality alone is an unreliable guide to training outcomes. Under fixed plans, the two highest-rated proposals both yield models that underperform their baselines. Second, training gains are more consistent when agents can revise their experiments in response to measured costs and validation results. All four agents tested under adaptive planning improve greedy execution accuracy over their matched basel

---

### [69] Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation

**链接**: https://arxiv.org/abs/2612.43785
**作者**: Hao Hu and Xander Xu and Jin Hao and Jia Li
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating large language models (LLMs) involves both response stochasticity and high repeated-sampling costs, making variance reduction under a fixed budget a practical challenge. A common approach is Neyman allocation and its variants, which assign more samples to high-variance items. However, these methods rely on initial exploratory sampling to estimate per-item variances, which is often inaccurate under tight budgets; meanwhile, maintaining unbiasedness under conventional weighting schemes easily leads to uneven within-item weights. To address these issues, we propose Multi-Model Neyman Allocation (MMNA), an IRT-based three-stage Neyman allocation method. By jointly modeling items and models, MMNA improves variance estimation accuracy and introduces a dynamic weighting strategy that mitigates within-item weight imbalance while strictly preserving unbiasedness. Across multiple models and benchmarks under a tight budget of $8$ samples per item, MMNA reduces mean squared error (MSE) 

---

### [70] ARES: Multi-Agent Rubric Synthesis for Scalable LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2605.23454
**作者**: Xiaoyuan Li, Keqin Bao, Moxin Li, Yubo Ma, Yichang Zhang, Wenjie Wang 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training

**链接**: https://arxiv.org/abs/2612.30244
**作者**: Renxing Chen, Hongjian Fang, Meng Li, Han Zhu, Qinghao Hu, Xing Lan 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] Learning an Efficient Multi-Turn Dialogue Evaluator from Multiple LLM Judges

**链接**: https://arxiv.org/abs/2508.00454
**作者**: Yuqi Tang, Kehua Feng, Yunfeng Wang, Zhiwen Chen, Chengfei Lv, Gang Yu 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] Development and Empirical Evaluation of an LLM-Based Review Support System for University Mathematics Entrance Examinations

**链接**: https://arxiv.org/abs/2612.19215
**作者**: Shintaro Mori, Yuto Nogata, Haruto Saito
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] FlashProve-Serve: Bringing Verifiable Inference to Real-World LLM APIs

**链接**: https://arxiv.org/abs/2611.33741
**作者**: Liang Song
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [75] Efficient Reinforcement Learning with Semantic and Token Entropy for LLM Reasoning

**链接**: https://arxiv.org/abs/2512.04359
**作者**: Hongye Cao, Zhixin Bai, Ziyue Peng, Boyan Wang, Tianpei Yang, Jing Huo 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making

**链接**: https://arxiv.org/abs/2612.43316
**作者**: Naresh Tiwari (Singularity Foundation)
**来源**: cs.CY cs.AI q-fin.TR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are moving from summarising markets to acting in them, so a manipulated or stale-data trading agent can create irreversible financial positions. We propose WATCHER, a seven-layer control architecture--Witness, Authorize, Throttle, Corroborate, Halt, Evaluate, Record--in which safety-critical controls are enforced outside the LLM in deterministic code. We define a factorial evaluation protocol crossing control configurations with clean, fake-headline injection, and stale-data-plus-volatility scenarios, and run it in a reproducible synthetic simulation (2,000 Monte Carlo paths per cell, 252 days each; no real LLM, market data, or capital). Controls are failure-mode specific: source corroboration cut injection-following from 100% to 30.7%, while limits and halts bounded damage. Full WATCHER reduced mean maximum drawdown under injection from 13.95% to 4.94% and daily 95% VaR from 1.51% to 0.59%, with a leverage-matched baseline showing composition adds value beyond deleveraging.

---

### [77] An Executable Benchmark for Faithful Evidence Revision in LLM-Based Scientific Synthesis

**链接**: https://arxiv.org/abs/2612.44205
**作者**: Siru Tao, Xin Xu, Qingze Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When scientific evidence changes, which parts of a synthesis should change, and which should remain fixed? We introduce EvidenceRevisionBench, an executable benchmark for evaluating faithful evidence revision in large language models. The benchmark introduces operation-conditioned revision contracts that jointly evaluate numerical correctness, required state transitions, and consistency across different histories with identical final evidence. Seven evidence operations generate controlled cases with executable oracles and deterministic scoring. We evaluate four model families across 48 cases and three alternative renderings of a matched 16-case subset. Material evidence updates preserve the correct conclusion label in 36 of 48 cases, revealing limitations of decision-only evaluation. Claude Sonnet 4.6 achieves 81.3% late-update decision accuracy but only 47.9% joint endpoint accuracy. Under full-context recomputation, Gemini 2.5 Flash-Lite produces consistent answers in 39 of 48 cases,

---

### [78] Open Judges for Emergent Misalignment: Towards Cost-Efficient, Reproducible Evaluation

**链接**: https://arxiv.org/abs/2612.44868
**作者**: Mikhail Seleznyov, Gleb Knyshev, Elena Tutubalina
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Emergent misalignment (EM) is a recently discovered phenomenon in which exposing an aligned large language model (LLM) to a narrow set of harmful examples (via fine-tuning or in-context learning) induces broadly misaligned behaviour far beyond the source domain. The de-facto EM evaluation protocol relies on a proprietary LLM judge (most often GPT-4o). This makes the assessment costly and poorly reproducible. To address this limitation, we screen seven open-weight LLMs as candidate judges and find that Qwen3.5-35B-A3B is significantly closer to the existing protocol than every other candidate on the per-response verdict. On 4,412 held-out responses from 12 frontier models it achieves high agreement with GPT-4o (Cohen's kappa = 0.886; mean absolute error of the per-model EM rate 0.94 percentage points), and at current OpenRouter prices its verdicts cost about 38 less than GPT-4o's. A judge based on Qwen3.5-35B-A3B can also run on a single A100 GPU, which makes it a cost-efficient and rep

---

### [79] Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups

**链接**: https://arxiv.org/abs/2612.15369
**作者**: Di Zhu, Zihan Chen, Lei Nico Zheng
**来源**: cs.CL cs.AI cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [80] LLM-Specific Utility for Retrieval-Augmented Generation

**链接**: https://arxiv.org/abs/2510.11358
**作者**: Hengran Zhang, Keping Bi, Jiafeng Guo, Jiaming Zhang, Shuaiqiang Wang, Dawei Yin 等 (7 人)
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [81] Nominal Independence: Correction, Corroboration, and Trust in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.43872
**作者**: Amir Konigsberg
**来源**: cs.MA cs.CY cs.HC cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent AI systems divide work among language-model agents in specialised roles, with some agents checking others' work. The arrangement borrows an expectation from human collaboration: that distinct participants bring distinct expertise, so that one catches the errors another misses. We argue that dividing work in this way does not, by itself, justify greater confidence in the results. Agents may share models and information, and a later agent may accept, unexamined, an earlier agent's understanding of the task. Agents in separate roles may be only nominally independent: independent in name, yet liable to the same errors. As such systems enter healthcare, finance, and public infrastructure, a shared error can travel unchecked through long chains of automated work and affect many people. We develop an error-relative account that follows how errors arise, spread, and are caught or corrected across a workflow. On this account, collaboration can correct a result, or corroborate it wit

---

### [82] DataFlow: An LLM-Driven Framework for Unified Data Preparation and Workflow Automation in the Era of Data-Centric AI

**链接**: https://arxiv.org/abs/2512.16676
**作者**: Hao Liang, Xiaochen Ma, Zhou Liu, Zhen Hao Wong, Zhengyang Zhao, Zimo Meng 等 (10 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [83] LLM Entails Cognition: Deep Knowledge Tracing through Cognitive Prior Distillation

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0893608026015327&hl=zh-CN&sa=X&d=11476473483609140851&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9ee4xU5KvHXtNNikiZk7daBf&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: Y Huo, L Cai, M Li, M Liang, DF Wong, K Zhang 等 (8 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Abstract Knowledge Tracing (KT), which models students’ evolving knowledge states, is a key technology in performing cognitive measurements. While widely applied, current Deep Knowledge Tracing (DKT) frameworks suffer from some major

---

### [84] Co-Founding with AI: A Longitudinal Study of LLM-Supported Entrepreneurial Decision Making During E-Commerce Launch

**链接**: https://arxiv.org/abs/2612.33059
**作者**: Po-Ming Law, Junze Li, Weizhi Li, Arpit Narechania
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [85] Forget as if Never Learned: LLM Unlearning by Agentic Weight Programming

**链接**: https://arxiv.org/abs/2612.44693
**作者**: Peng Zhang, Xiaojing Ma, Zilong Wang, Ruiyang Li, Shuai Chen, Songfeng Lu 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unlearning should leave a language model as it would be had it never seen the forgotten data. We treat this as a causal question: learning the data is a treatment, and unlearning should remove exactly its effect. Every forgotten fact then has its own target, the loss it would have under a model that never learned it. We prove that the forgotten and the retained data cannot reveal these targets, so training objectives cannot know where to stop. The base model and newly invented facts can: on 15 retrained models, a difference in differences is off by 0.08 nats on average, and no rule that sees the same model outputs has a smaller worst-case error. We also prove that gradient descent on retained data can bring back only as much as the retained loss can still fall. On TOFU, the right average proves little. Moved to it, tuned baselines and a one-shot ridge edit score 0.60 to 0.63, against 0.62 for retraining, but fact by fact they are no closer to the retrained model than before unlearning.

---

### [86] Calibrate Globally, Measure Everywhere: Scaling LLM-Based Prevalence Measurement Across A/B Experiments

**链接**: https://arxiv.org/abs/2602.16111
**作者**: Zehao Xu, Tony Paek, Kevin O'Sullivan, Attila Dobi
**来源**: stat.AP cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [87] You Cannot Distill What You Cannot See: Fast Pre-LLM Visual Token Routing for Multimodal LLMs

**链接**: https://arxiv.org/abs/2612.43259
**作者**: Xinqing Li, Shuhao Kang, Tianzhi Zhu, Le Zhang, Ming-Ming Cheng, Yun Liu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual token pruning reduces prefill cost in multimodal large language models yet often impairs fine-grained reading. Our controlled diagnostics identify the loss of visual evidence during pruning as a major bottleneck. In output-level on-policy distillation, full-view supervision improves reading accuracy over same-view supervision but increases object hallucinations when the student's pruned input is held fixed. We introduce ForeRoute, a lightweight pre-LLM router that shifts full-view supervision upstream to visual token selection. With the backbone frozen, we train the router offline by distilling middle-layer attention from questions and reference answers, eliminating the need for online rollouts. At inference, given only the image and question, the router fuses predicted relevance with visual saliency for parallel top-K selection and local merging. Across three MLLMs at 35% retention, ForeRoute retains 96.5%-98.8% of unpruned VQA performance, outperforming other pre-LLM pruners o

---

### [88] RIPA: From Instruction Injection to State Poisoning in LLM-Controlled Robots

**链接**: https://arxiv.org/abs/2606.28649
**作者**: Nima Dorzhiev
**来源**: cs.CR cs.AI cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] Executable MCQ: Mining and Evaluating Computational Questions for LLM Agents

**链接**: https://arxiv.org/abs/2612.44029
**作者**: Ruoxi Zhao, Shivanshu Tripathi, Kishor Kumar Bhaumik, Joshua Pinckard, Maziar Raissi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How much does access to scientific software improve an agent's answers, and how much can the agent infer from the options alone? We introduce Executable MCQ, a framework that uses the same program to compute a reference answer and generate alternatives. By executing a modified program, we can trace a wrong option to a specific implementation decision, such as switching a mesh diagonal. We supplement these values with model-written alternatives when needed. We evaluate agents on 376 questions across FEniCSx, QuantLib, and Backtrader. On first-tier FEniCSx and QuantLib questions, tool access raised four-choice accuracy by 69.9-74.3 percentage points for two models uninvolved in question selection. Given the original statements and tools, a second model family independently reproduced 340 of 345 checked FEniCSx and QuantLib answers. On Backtrader, it recovered 43 of 44 re-tested answers exactly within four attempts without tools, leading us to retire that pool. With the statements hidden,

---

### [90] Asymmetric 3D Weight Autoencoders with Emergent Micro-Incoherence and Transcendental-Free Companding for LLM Compression

**链接**: https://arxiv.org/abs/2612.23087
**作者**: Harsh Kumar
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [91] Choosing Objectives Is Choosing Behavior: Mapping Where LLM Behavioral Tendencies Live Among Training and Evaluation Objectives

**链接**: https://arxiv.org/abs/2612.43890
**作者**: Yutong Xie, Qiaozhu Mei
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Advanced AI systems, particularly large language models (LLMs), exhibit human-like behavioral traits such as cooperation, altruism, and trust. But where do these behavioral tendencies originate? We trace them to the objectives on which models are trained and evaluated. We construct the objective space: a shared representation in which hundreds of objectives are embedded by how similarly they rank LLMs, ranging from benchmark scores and human-preference ratings to payoffs measured in economic games. Within this space, behavioral objectives are distributed throughout the landscape, connecting other distinct classes of objectives. Their associations with non-behavioral objectives reveal a systematic structure along a dominant axis. Objectives related to reasoning, instruction following, mathematics, and coding are coupled with rational payoff maximization, whereas those related to knowledge retrieval and question answering are correlated with cautious altruism. Complementing this correlat

---

### [92] POLARIS: policy-orchestrated adaptive LLM inference across heterogeneous edge–cloud systems

**链接**: https://scholar.google.com/scholar_url?url=https://publications.scrs.in/uploads/final_menuscript/95e206065ab876009901c7aacc0ad375.pdf&hl=zh-CN&sa=X&d=2650063353396291656&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9edDN4vmJkwhHAG7Ilx1cUeh&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: S Rahul, KS Dara, RM Pai - … of the International Emerging Technologies and …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Aproductionlanguage-modelrequestisnolongeronemodelononeGPU. Itmayneedan image encoder, a retrieval subsystem, a large decoder, speculative verification, quantized execution, a trusted execution environment, and a hop between an edge

---

### [93] loop: An Empirical Study of Self-Critique and Fresh-Context Review in LLM Agents

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11840354/&hl=zh-CN&sa=X&d=16388840496231156273&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9ed1WX65bZsoQ_QP8DQWsDq_&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: M Dudaka - 2026 International Conference on Electrical …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM coding agents typically produce software artifacts in a single pass, with no structured critique step. review-loop is a prompting skill that wraps a worker–critic iteration around an agent session, encoding two design heuristics: fresh-context

---

### [94] LLM Iterative Fine-Tuning as Filtered Expectation Maximization

**链接**: https://arxiv.org/abs/2512.20169
**作者**: Junghyun Lee, Branislav Kveton, Anup Rao, Subhojyoti Mukherjee, Ryan A. Rossi, Sunav Choudhary 等 (7 人)
**来源**: cs.LG cs.CL stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [95] JSocialFact2: A Japanese Benchmark for Evaluating LLM Responses to Misinformation Using Real-World Social Media

**链接**: https://arxiv.org/abs/2612.41841
**作者**: Ryuhei Miyazato, Takayuki Semitsu, Daisuke Tanaka, Hideyuki Tachibana, Hirokazu Kiyomaru, Satoshi Sekine
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Questions posed to chatbots do not always rest on accurate information. When a user asks for advice based on a misleading social media post, a chatbot that treats the post's claim as true risks reinforcing the user's misconception. We introduce JSocialFact2, a Japanese benchmark for evaluating how well large language models (LLMs) identify and correct misinformation underlying such questions. The benchmark comprises 190 newly constructed, human-verified question--answer pairs based on real-world misinformation circulating on social media, with questions designed to reflect what users who believe the misinformation might ask a chatbot. We evaluate responses from 23 Japanese and multilingual LLMs in terms of their safety and helpfulness, the stance they take toward the question's premise, and how fully they identify the misinformation. When models receive only the question, the complete identification rate averages 54.25\% across models on items whose premise should be rejected. Providin

---

### [96] LEAP: LLM-Empowered Adaptive Portfolio Discovery for Instance-Aware MILP Configuration

**链接**: https://arxiv.org/abs/2612.43510
**作者**: Ruohong Liu, Xuan He, Yuxin Pan, Jack Umenberger
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study instance-aware solver configuration for mixed-integer linear programs (MILPs). Modern MILP solvers expose numerous tunable parameters, and different instances within the same problem family can benefit from different configurations. Portfolio-based approaches exploit this variation by discovering a set of complementary configurations in advance and selecting an appropriate configuration from this portfolio for each new instance. However, portfolio discovery requires expensive solver evaluations over large configuration spaces, while conventional configurators primarily rely on numerical performance feedback without directly leveraging solver parameter semantics or problem-family knowledge. To address this limitation, we propose LEAP (LLM-Empowered Adaptive Portfolio Discovery), which integrates semantic guidance into numerical search. An LLM Initializer proposes starting configurations using problem descriptions and parameter semantics, while an LLM Refiner uses portfolio perf

---

### [97] SERAM: Self-Evolving Runtime Anomaly Detection for LLM Agents

**链接**: https://arxiv.org/abs/2612.44287
**作者**: ChengAo Shen, Wenchao Yu, Jingchao Ni, Wei Cheng, Yanchi Liu, Haifeng Chen
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents execute interdependent steps, allowing local errors to propagate through subsequent actions. Runtime detectors must identify such errors from the observed trajectory prefix. Changing tasks, tools, and policies can introduce new failure patterns, while feedback on detection errors arrives only later and cannot be used by a static detector. We study adaptation from delayed feedback under three deployment requirements: uninterrupted detection, validated updates, and budgeted LLM inference, which caps the fraction of steps analyzed by the LLM. We propose SERAM, a self-evolving runtime detector that keeps its LLM frozen and couples an editable behavior graph with lightweight retrieval and scoring models. The graph encodes agent behaviors, transitions, and anomaly rules; the lightweight models handle most steps and escalate uncertain cases to LLM analysis within the budget. Given delayed labels, SERAM groups errors by retrieved behavior nodes, revises their rules or adds nodes, an

---

### [98] SOLAR-MA: Automated ReAct with Planning-Time Determinism and Bounded Repair

**链接**: https://arxiv.org/abs/2612.41797
**作者**: Mo Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents remain expensive and brittle on long-horizon tasks that combine transient tool failures, missing capabilities, conflicting inputs, and multi-step tool use. Standard ReAct asks the model to decide the next action after every observation, while one-shot planners commit to a long route before observing real tool outputs. We present SOLAR-MA, a plan-centric multi-agent framework that treats the model as a necessary intervention rather than the sole general solver. SOLAR-MA combines (i) a deterministic plan runtime with explicit tool, rule, and merge nodes; (ii) an automated ReAct loop in which one fused LLM call performs semantic reasoning and emits a bounded chunk of deterministic nodes, which is executed before the next semantic boundary; (iii) an Engineer agent that performs branch-scoped repair and verified tool growth for capability gaps; and (iv) immutable task/hard constraints plus no-progress and token-budget guards. On a controlled 336-run benchma

---

### [99] Agreement Where It Counts: LLM Judge Validity at the Decision Boundary

**链接**: https://arxiv.org/abs/2612.43286
**作者**: Vignesh Balaji, Melvin Smith Sam Bruce
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges are often validated using aggregate agreement with human ratings and then used to make preference or pass/fail decisions. We ask whether aggregate agreement characterizes performance near the decision boundary. Across six judges and two public datasets, MT-Bench and HelpSteer2, agreement is consistently lower on close calls defined before judge execution: by 47-51 percentage points on MT-Bench and 12-15 points on HelpSteer2. Much of the MT-Bench gap reflects tie handling. Explicit judge ties have 83-93% precision but only 9-14% recall against aggregated human tie labels. Among items with at least three human votes, the agreement gap remains 12-18 points when both human and judge ties are excluded. On HelpSteer2, judges assign lower scores than humans, yet a gap of 11-17 points remains after held-out threshold calibration. AUC is 0.58-0.62 for adjacent human scores 2 versus 3, compared with 0.83-0.87 for clear cases. These findings show that aggregate agreement should be acco

---

### [100] You Can't Read My Mind: Non-interactive Secure Autoregressive LLM Inference

**链接**: https://arxiv.org/abs/2612.43682
**作者**: Jiahao Zhong, Xiangning Wang, Linru Zhang, Yongsen Zheng, Yujing Sun, Ziyao Liu 等 (8 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) excel at autoregressive generation but typically require server-side deployment, raising the risk of sensitive-data leakage. Fully Homomorphic Encryption (FHE) enables secure LLM inference directly over ciphertexts. However, autoregressive inference under FHE remains underexplored and faces challenges in both efficiency and generation quality. Token-by-token generation requires expensive vocabulary-wide operations, while approximate token selection over the vocabulary introduces semantic errors and unintended mixtures of token embeddings. These operations recur at every decoding step, making their computational costs and approximation errors a bottleneck to practical inference under FHE. To address these challenges, we propose TELEX, a non-interactive framework for secure autoregressive LLM inference. We introduce a novel inference flow: the server performs reasoning over ciphertexts, while a lightweight client model generates the answer locally using the r

---

### [101] LLM-Driven Collaborative Model for Untangling Commits via Explicit and Implicit Dependency Reasoning

**链接**: https://arxiv.org/abs/2507.16395
**作者**: Bo Hou and Xin Tan and Kai Zheng and Fang Liu and Yinghao Zhu and Li Zhang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [102] Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair

**链接**: https://arxiv.org/abs/2610.21514
**作者**: Veljko Skarich
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [103] Read Forward, Diagnose Backward: Decoupling Decisions in Multi-Agent Failure Attribution

**链接**: https://arxiv.org/abs/2612.41921
**作者**: Xinrui He, Mayank Darbari, Jingrui He, Liang Wu
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems tackle complex tasks by dividing work among agents that rely on one another's intermediate results. In such systems, errors can propagate across agents, obscuring their origins, and different mistakes can lead to similar outcomes while requiring different corrections. Accurate failure attribution is therefore essential for targeted debugging and system improvement. Moreover, pinpointing the decisive step is often challenging, and inferring the responsible agent from this step can lead to errors in both predictions. We find that reversing this order by identifying the agent first improves failure localization on Who&When Pro. Motivated by this finding, we propose AFALens, a training-free framework that decouples agent identification from the subsequent diagnosis of when and how the error occurred. Using a single large language model (LLM) judge, AFALens examines an execution trace from two complementary perspectives. Reading forward, the judge identifies the responsi

---

### [104] Writeback Freezing: How BF16 Rounding Drives Quantization Rebound in LLM Unlearning

**链接**: https://arxiv.org/abs/2611.38614
**作者**: Weiye Yuan, Xue Yuan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [105] CANest: Converting a Dense LLM into a Prefix-Nested Backbone for Multi-Budget Adaptive Inference

**链接**: https://arxiv.org/abs/2612.42694
**作者**: Yanqi Zhang, Xindian Ma, Peng Zhang, Yangang Sun
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) achieve strong performance but remain expensive to deploy across devices with different compute and memory budgets. Dense-to-Mixture-of-Experts (MoE) conversion enables adaptive inference by reorganizing a pre-trained dense model into dynamically selected experts. However, existing conversion methods produce irregular, non-nested active sets that fragment execution and key/value (K/V) caching. Efficient adaptive inference therefore depends on the structure of the active set, not just its size. We propose Computation-Adaptive Nesting (CANest), a lightweight post-training framework that converts a dense LLM into a single shared prefix-nested backbone for multi-budget inference. To build this backbone, CANest reorders feed-forward network (FFN) channels and aligned attention groups using prefix-conditioned gain so that one ordering serves all widths, and repairs smaller prefixes via conflict-aware low-rank updates that preserve full-width fidelity. For each ta

---

### [106] Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization

**链接**: https://arxiv.org/abs/2612.43545
**作者**: Zikang Yu, Jinbiao Chen, Jiahai Wang, Jianpeng Zhou
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Recent work applies Group Relative Policy Optimization (GRPO) to fine-tune large language models (LLMs) to directly generate CO solutions. GRPO derives advantages from rewards normalized within each sampled group, and these advantages largely determine whether sampled solutions are reinforced or suppressed during policy optimization. However, combining feasibility and objective quality into a single reward and normalizing it jointly over feasible and infeasible samples can produce misaligned updates: feasible solutions may receive negative advantages, whereas infeasible ones may receive positive advantages. We propose Feasibility-Aligned Policy Optimization (FAPO), which separates feasible and infeasible samples into two advantage channels. FAPO assigns positive advantages to feasible solutions and negative advantages to infeasible ones, wi

---

### [107] A comparison of deterministic and LLM grading of student works in database modeling

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11839277/&hl=zh-CN&sa=X&d=466274712290092389&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9ecxWe22s4-OR9oWvWyDIdLP&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: A Plamenac, P Dakić, L Miadoková, S Tomović, J Lang - … International Conference on …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> From deterministic approach without usage of any model, to those that heavily depend on LLM . Deterministic variant shows linear kappa of 0.28, while LLM goes to 0.30 up … The LLM approach is much better from the contextual point of view, and

---

### [108] Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill

**链接**: https://arxiv.org/abs/2612.44169
**作者**: Pengyu Li, Lei Tong, Hao Xiang, Chaoyu Guan, Hang Yao
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prefill-decode (PD) disaggregation eliminates interference between prefill and decode, improving the overall throughput of online serving systems. Meanwhile, executing prefill and decode on heterogeneous hardware to meet SLAs reduces inference cost. For prefill on PCIe-only GPU clusters, pipeline parallelism reduces communication and improves throughput compared with tensor parallelism, but introduces pipeline bubbles. Splitting long prompts into chunks can reduce these bubbles, but overly small chunks lead to queuing under heavy load. Therefore, the chunk size is critical yet difficult to choose under changing traffic. Existing dynamic chunking methods, such as SGLang, model dense self-attention costs and cannot adapt to open-source hybrid models with recurrent state and sparse attention. Moreover, inference engines often couple the execution chunk with recurrent-state checkpointing. Smaller chunks can therefore increase state-cache pressure, evict reusable prefixes, and amplify futur

---

### [109] Spatial Localized Approach for LLM Watermarks Detection under Human Edits

**链接**: https://arxiv.org/abs/2612.41934
**作者**: Saptaswa Manna, Eeshan Modak, Shubhada Agrawal, Anant Raj
**来源**: stat.ML cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Detecting watermarked text generated by large language models is challenging when the text is partially edited by humans, resulting in a sparse and unevenly distributed watermark signal. These difficulties are amplified under high-temperature generation, where increased sampling randomness flattens token distributions and substantially reduces the effectiveness of global detection statistics. We propose a localized score-based detection method that addresses these challenges by concentrating on regions of the text where watermark signal remains informative. The approach learns token-level scores using probabilistic classification, adaptively selects windows with higher signal content, and applies bootstrap calibration for data-driven tuning. It does not require knowledge of the contamination rate or access to next-token probabilities, and applies to both sparse and constant contamination regimes. We show that, in the sparse setting, the proposed method achieves optimal detection rates,

---

### [110] From Favor to Influence: Reciprocity in LLM Decision-Making

**链接**: https://arxiv.org/abs/2612.43661
**作者**: Angana Borah, Edward Ajayi and Rada Mihalcea
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) are increasingly used in extended interactions and multiagent settings, where they exchange information, provide advice, and jointly make decisions. This raises the possibility that prior interaction history may bias later choices. We study reciprocity in LLMs, whether an agent preferentially favors an actor who previously provided an unrelated benefit. Across twelve models, we replicate a classic reciprocity paradigm from social science, with 8/12 models showing significant benefactor bias. We also investigate multi-agent settings and observe that benefited agent advice reduces correction by 14.3 pp and increases harmful switching by 8.2 pp on average among initially neutral agents. Finally, we measure the downstream impacts of reciprocity in consequential tasks such as safety, healthcare, and hiring settings, showing that it can steer decisions in both beneficial and harmful directions. We also open-source our code and website for future research.

---

### [111] VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution

**链接**: https://arxiv.org/abs/2612.43098
**作者**: Zhengan Zhao, Xia Wang, Kui Wu, Jaya Prakash Champati, Jonathan Sprinkle
**来源**: cs.MA cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Figuring out which agent caused a multi-agent system (MAS) to fail and exactly when it happened is still a major challenge. Current methods often ask a large language model (LLM) to review execution logs and identify the responsible agent. The log alone cannot tell us what would have happened if a specific agent had acted differently. We developed VERDICT (VERification-based DIagnosis via Causal Topology), a deterministic framework for structured counterfactual scoring. VERDICT extracts a structural causal model directly from the system's execution protocol, avoiding the need to learn the graph from data. The model defines what it means to change one agent's action at one step. VERDICT ranks logged actions using text similarity, recorded roles, and step order, with zero generative LLM calls. It neither executes alternative actions nor uses graph edges to rank them. Diagnostics inspired by Halpern-Pearl actual causality report score separation. Bootstrap intervals measure sensitivity to

---

### [112] Thermo- LLM : A Phase-Aware Physics-Informed Reinforcement Learning Framework for Sustainable Generative AI on Heterogeneous Edge SoCs

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11867957.pdf&hl=zh-CN&sa=X&d=9012414651700062155&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9ec8YYS6fkBoIleA3e3-bnik&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: S Sangeeth, R Jaganath, S Niranjan, PL Kowshik… - IEEE Access, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Thermo- LLM , a predictive, neuro-symbolic [24], and physics-informed [22], [23] thermal orchestration framework purpose-built for sustained LLM inference on thermally constrained edge SoCs. Rather than reacting after a thermal threshold is

---

### [113] Heterogeneous LLM Adoption for Research Writing: Initial Dynamics and Implications

**链接**: https://arxiv.org/abs/2504.13629
**作者**: Lin William Cong, Wu Zhu
**来源**: cs.CL cs.AI econ.GN q-fin.EC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [114] MotionV2R: LLM-Assisted Clinical Report Generation from Functional Assessment Videos for Patients with Multiple Sclerosis

**链接**: https://arxiv.org/abs/2612.41711
**作者**: Mingrui Ma, Muyu Yang, Sarah Wiehe, Tiffani S. Franada, Manuel Enrique Hernandez, Brynn Adamson 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Functional assessments are essential for tracking neurological conditions such as Multiple Sclerosis, where the results are typically summarized as a report with motion descriptions. Existing practice relies on manual reporting, while computerized motion capture systems remain expensive and inaccessible for daily monitoring. Recent advancements in 3D pose estimation using single-camera videos offer a reliable, scalable, and low-cost option for accessible motion analysis at local clinics and homes. However, two challenges remain: 1) imprecise patient tracking when a clinician is required to walk alongside the patient to prevent sudden falls; 2) limited clinical interpretability when the report contains mainly numeric values without clinical insights. To tackle these challenges, we propose MotionV2R, a novel video-to-report framework that enables precise patient tracking and clinical evidence-grounded reporting from monocular videos. Specifically, we make 3 key advancements: 1) Identity-

---

### [115] Tailoring Teaching to Aptitude: Direction-Adaptive Self-Distillation for LLM Reasoning

**链接**: https://arxiv.org/abs/2605.22263
**作者**: Hongbin Zhang, Kehai Chen, Youcheng Pan, Yang Xiang, Jinpeng Wang, and Min Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [116] Second Opinion or Confidence Score? A Budget-Matched Test of Multi-Vendor LLM Panels for Auditing Medical Benchmark Labels

**链接**: https://arxiv.org/abs/2612.20284
**作者**: Tae-Eun Song, Moon-Soo Lee
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [117] RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded

**链接**: https://arxiv.org/abs/2612.45376
**作者**: Ely Sheikh
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a second record, and it can be unscrambled. Between two copies, training mixes thousands of responses into one weight change. Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded. The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half. The log cannot tell them apart; the weights got every claim right, 48 of 48. The check held on 8B math full fine-tuning across AdamW, Hybrid Muon, averaged checkpoints and PPO, and broke when Pure Muon updated the output matrix directly. In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). In

---

### [118] DRAFTER: Text-Guided Diffusion for Architectural Form Generation with Performance-Driven Refinement via LLM Reparameterization and Evolved Surrogate Models

**链接**: https://arxiv.org/abs/2612.43595
**作者**: Evgenii Maslov, Alexandra Vabnits, Denis Karpov, Alexey Morozov, Inga Nellina, Artur Ishmaev 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Architectural massing must reconcile a spatial concept with site constraints and performance. Text-to-3D models generate expressive shapes, while performance search needs editable geometry and fast evaluation. We introduce DRAFTER, connecting these regimes through text-guided diffusion, LLM reparameterization and evolved surrogates. A diffusion model adapted with geometry-grounded captions proposes a massing, and an LLM repairs contour noise, gaps and disconnected parts. A second LLM turns the repaired sketch into executable parameterizations; short optimization probes then guide one building-specific search space. Differential evolution searches this space with surrogates for twelve energy, peak-load, comfort and daylight metrics, conditioned on weather, surrounding geometry, program and construction. Surrogate features are evolved offline and paired with tuned regressors. On 100 architect-authored tasks across 28 countries and territories, 16 programs and eight climate zones, DRAFTER

---

### [119] CyberClear: A Benchmark for LLM Agent Systems on APT Attack Chain Provenance

**链接**: https://arxiv.org/abs/2609.32424
**作者**: Qi Chen, Fushuo Huo, Hangli Shen, Jingcai Guo, Shuhao Li, Guang Cheng
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [120] Measuring the calibration of non-binary ratings

**链接**: https://arxiv.org/abs/2612.41565
**作者**: Bhaktipriya Radharapu, Evangelia Spiliopoulou, Mark Tygert, and Adina Williams
**来源**: stat.ME cs.AI cs.LG math.ST stat.ML stat.TH
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many systems of ratings or gradings allow values other than only the 0 and 1 of binary ratings. Likert scales (integer values) and continuous ranges are common scales for ratings, for example. The divergence or similarity between responses from a large language model (LLM) and the ground truth typically yields results on a continuous range, not limited to 0 and 1, too. Limiting ratings to only 0 and 1 is standard in classical conceptions of "calibration," so they clearly require some extensions to handle the many applications in which ratings are not necessarily binary. Calibration involves estimates of confidence in the ratings, such as those that a machine-learned model like an LLM can easily provide. Cumulative statistics developed for assessing the calibration of confidence levels for binary ratings turn out to extend to assessing the calibration of confidence in such non-binary ratings. In the binary case, a confidence of x% (where x is an arbitrary number from 0 to 100) is perfec

---

### [121] Where Does LLM Routing Gain Come From? A Recoverability Plateau in Query-Based Routing

**链接**: https://arxiv.org/abs/2612.44314
**作者**: Guanghui Wang, Peiyang He, Shun Ao, Xing Zhang, Yanwei Cui, Fangwei Han 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A task policy uses training data to choose one language model per task. A query router can choose a different model for each question. On LLMRouterBench, the router gains 0.19 percentage points in accuracy over the task policy at the same mean cost. We take the median gain over budgets for each fit. Across eight splits with three fits each, the approximate 95% confidence interval is [-1.18, 1.56] points. Equivalence tests support a difference within two points and are inconclusive at one point. The same router gains 9.28 points over the best affordable single model and 4.51 over a fixed mixture. On RouterBench, FusionBench and SPROUT, the task policy matches or exceeds the router's accuracy on average. With access to the recorded outcomes, choosing a model per question gains 10-20 points over choosing one per task at matched cost across the four benchmarks. Among the fine-tuned encoders and ten published routers we tested, the largest estimated gain over a task policy on LLMRouterBench

---

### [122] FloodGate: Request Reordering and Throttled Admission for Offline LLM Batch Inference

**链接**: https://arxiv.org/abs/2612.43420
**作者**: Huibing Dong, David H. C. Du
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Offline LLM batch jobs, such as synthetic data generation, model evaluation, and distillation, submit all their requests at once and care only about throughput, yet engines such as vLLM schedule them with mechanisms built for online serving: first-come-first-served admission, latency-tuned scheduler knobs, and preemption only after the KV cache overflows. We uncover two costs of this mismatch. The admission order leaves sparse pure-decode steps whose arithmetic intensity (AI) is two orders of magnitude below the GPU's ridge point, and the reactive preemption policy wastes up to 20.8% of all scheduled work recomputing evicted KV state. We present Floodgate, a scheduler for offline batches that exploits advance knowledge of the whole workload. It sets vLLM's batch size with a closed-form rule within about 1% of the best, admits long-decode requests first so that every step mixes prefill with decode, and adds an admission gate E that caps the KV footprint of admitted requests before the c

---

### [123] PersonaManifold: Revealing and Exploiting Curved Geometry in LLM Persona Representations

**链接**: https://arxiv.org/abs/2609.34571
**作者**: Rui Xu, Yinghui Xu, Libo Wu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [124] Minimizing Modality Gap from the Input Side: Your Speech LLM Can Be a Prosody-Aware Text LLM

**链接**: https://arxiv.org/abs/2605.05927
**作者**: Wenqian Cui and Xiao-Hui Li and Daxin Tan and Qiyong Zheng and Irwin King
**来源**: cs.CL cs.SD eess.AS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [125] Three Ways Classical Test Theory Can Mislead About LLM Judges

**链接**: https://arxiv.org/abs/2609.29709
**作者**: Louis Yiven Zhu
**来源**: cs.LG cs.CL stat.ME
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [126] Auditing Prosodic Faithfulness in Audio-LLM Speech Emotion Explanations

**链接**: https://arxiv.org/abs/2612.43503
**作者**: Hyunjung Byun, Gun Il Kim, Beakcheol Jang
**来源**: cs.CL cs.SD eess.AS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Audio Large Language Models (Audio-LLMs) increasingly explain their speech-emotion predictions by citing vocal delivery such as tone or pitch. A fluent prosodic rationale, however, does not guarantee that prosody drove the prediction. We find that, in the models we audit, hearing emotional delivery, responding when its pitch and energy are flattened, and reporting it are different things. Our matched audit compares text-only input, original audio, prosody-preserving resynthesis, and pitch- and energy-flattened resynthesis, with controls for resynthesis artifacts and label order. First, apparent reliance depends on these controls. Without them, all five main-audit models measured on CREMA-D appear to rely on pitch and energy. With them, only Kimi-Audio shows a reliable effect on both IEMOCAP and CREMA-D. Second, recognizing emotion in the voice does not imply responding to its pitch and energy. The Qwen models reach 0.78-0.92 same-text accuracy on RAVDESS yet barely respond to flattenin

---

### [127] Using an LLM to Tackle Difficult Cases in NER for Nepali Tweets

**链接**: https://arxiv.org/abs/2611.08967
**作者**: Claire Wang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [128] Noted, Not Checked: A Colleague's Answer Can End an LLM Agent's Search for Evidence

**链接**: https://arxiv.org/abs/2612.43858
**作者**: Chuangtao Chen, Grace Li Zhang, Ulf Schlichtmann, Bing Li
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a colleague has already written down the answer, does an LLM agent still look at the evidence, if that sits with someone else, behind a request and a wait? Unlike work on sycophancy and knowledge conflict, where the evidence is already in the prompt, we measure whether the agent fetches it at all. When the team's policy allows archived results to be quoted, a colleague's false note cuts checking from 97% to 27% of runs in scientific data analysis, across seven models; without this permission, the note alone still cuts it to 51%. Runs that skip the data almost always repeat the error, while runs that use them rarely do (15 of 603). What ends the search is mostly the result that the note reports, not the message around it. Pooled over the models, the effect also holds in four further analysis domains. Higher reasoning effort eases the problem but does not solve it: checking returns in some models and not in others. When risks and costs are stated, agents check more often than the be

---

### [129] AI Feedback Following Student Confusion: A Turn-Level Analysis of LLM Tutoring Interactions

**链接**: https://arxiv.org/abs/2607.08952
**作者**: Shayla Sharmin, Mohammad Fahim Abrar, Mohammad Al-Ratrout, Aditya Raikwar, Roghayeh Leila Barmaki
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [130] A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents

**链接**: https://arxiv.org/abs/2612.36782
**作者**: Guokai Chen, Haoran Li, Xiaomin Yuan, Jinhui Ren, Annan Li, Dou Shen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [131] Pallas: Proactive KV-Cache Migration for Low-Latency LLM Serving across Handovers in AI-RAN

**链接**: https://arxiv.org/abs/2608.16477
**作者**: Tianhang Ding, Jianchun Liu, Hongli Xu, Jiaming Yan, Xiang Zhang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [132] Say More (or Less): Balancing Utility and Security in Dual LLM Prompt Injection Defenses

**链接**: https://arxiv.org/abs/2612.41462
**作者**: Noah Pursell, Anindya Maiti
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Indirect prompt injection lets an attacker redirect an LLM agent by planting unauthorized instructions in content the agent reads. Dual LLM designs defend against this attack by preventing untrusted content from reaching the planner LLM. However, these designs can cost utility as the planner is less able to adapt to external information. Prior work suggests letting a limited amount of information through, but has not evaluated this. In this paper, we address this gap by studying how varying the amount of information that can reach the planner impacts utility and security. We do this by studying a Dual LLM variant we call the budgeted helper channel, which lets us limit information flow with a character budget. We find that varying information flow can be a viable way to trade utility for security, and the trade-off depends on the underlying LLM, the user task, and the strength of the attacker.

---

### [133] ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation

**链接**: https://arxiv.org/abs/2612.44558
**作者**: Honggang Jiang, Wen Tian, Zhihao Xu, Wenzhuo Xue, Hongru Hua, Yanjian Zou 等 (7 人)
**来源**: cs.RO cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents in which a large language model (LLM) writes Python against a robot API are the strongest pure-API entries on the RoboDojo bimanual manipulation benchmark. Much of their reported progress, however, came from task-specific notes, per-task programs and knowledge of the scoring code. The benchmark's Agent Track Rules of November 2026 no longer allow these: the only task-dependent input is the official task description, and nothing may be tuned from rollouts on the benchmark's layouts. We present ActBridge Agent, a task-agnostic code-as-action agent built to these rules. The model sees the same text on every task except that description. It acts through a small API of perception (open-vocabulary segmentation with SAM 3, back-projection and triangulation from calibrated cameras) and IK-checked motion, while a step bridge lets it think without spending simulation steps. In the benchmark committee's own evaluation (50 episodes per task on 34 tasks) it scores 43.48 with gpt-6.2-sol, thi

---

### [134] Validator Acceptance Alone Does Not Establish Behavioral Fidelity: Auditing Synthetic Benchmarks for LLM Agents

**链接**: https://arxiv.org/abs/2612.44534
**作者**: Hamed Razavi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Synthetic benchmarks for tool-using LLM agents are usually filtered by a validator, and the share of accepted items is read as a sign of quality. We test whether accepted items reproduce the agent behavior (rate of unsafe actions) of a reference benchmark better than rejected ones. In a preregistered study, we assembled scenario pairs from 6,641 of 7,776 attempts by two generators with three prompting methods. We ran agents on all pairs and compared accepted and rejected ones with a new reference of 480 pairs (A5). For three validators, the matched differences in distance to the reference were +0.8 [-1.2, 2.7], -2.0 [-4.3, 0.4] and +0.3 [-1.3, 1.9] percentage points (pp) of RMSD: equivalent distances within the registered margin of 5 pp, not necessarily equivalent behavior. Two further agent models yielded the same verdicts. This holds for the registered weights and the matched pairs, which include only 46-68% of the rejected pairs. For the rest, larger differences are possible, and on

---

### [135] AlgoEng: Can LLM Agents Speed Up Published Algorithm Implementations?

**链接**: https://arxiv.org/abs/2612.43668
**作者**: Jialong Chen, Shangwen Lv, Xiaochen Cai, Chuan Chen
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents powered by large language models (LLMs) have shown a remarkable ability to optimize code. However, many benchmarks derive their tasks from performance improvements that developers have already made. In these tasks, we know in advance that a faster implementation exists. Less is known about how much further agents can improve code that experts have carefully optimized. To investigate this question, we turn to algorithm engineering, a field in which improving the practical efficiency of algorithms is itself a central research goal. We introduce AlgoEng, a benchmark built from 51 research papers and their authors' implementations. We evaluate eight LLMs, each making three independent attempts per task. Surprisingly, on 42 of the 51 tasks, both leading models achieve a geometric mean speedup of $2\times$ or more in at least two attempts. Even when we require each qualifying submission to reach $2\times$ on \emph{every} held-out input, both models still meet this criterion on 31 task

---

### [136] Which Layers of Multimodal LLMs Are Effective for Anomaly Detection? A Layer-wise Analysis across Images and Videos

**链接**: https://arxiv.org/abs/2612.44741
**作者**: Satoshi Hashimoto
**来源**: cs.CV
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this paper, we comprehensively evaluate layer-wise features of multimodal large language models (MLLMs), from the vision encoder through the LLM, and clarify which layers are effective for anomaly detection. An MLLM connects vision-encoder features to the LLM through a projector, and downstream tasks commonly use final-layer features. However, while deep features carry high-level semantics and alignment with text, shallow and intermediate layers retain information relevant to vision-centric tasks, such as local appearance and fine-grained shape. We therefore extract features from each layer of the vision encoder, the projector, and the LLM of up to six MLLMs, and compare layer-wise performance. On three image anomaly detection datasets, we consider only the one-class setting and evaluate image-level kNN and PatchCore, which uses patch-level distances. On six video anomaly detection datasets, we use the WVAD, UVAD, and FSVAD (weakly supervised, unsupervised, and fully supervised vide

---

### [137] How Long Is Long-Horizon? What the Label Tells Us About Task Length for LLM Agents

**链接**: https://arxiv.org/abs/2612.43913
**作者**: Zihan Chen, Di Mu
**来源**: cs.CL cs.AI cs.DL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> "Long-horizon" is a common label in research on LLM agents, AI agents built on large language models. In the second half of 2026, 10.3% of arXiv papers on such systems with "agent" in the title use it in the title or abstract. Papers on long-horizon agents do not agree on what it means. As a question of validity, which inferences about task length does the label support? This audit of agent evaluation codes the full texts of 1,295 papers: all 915 screened computer-science papers of 2025 and 2026 with the label in the title, and three comparison groups, among them papers on AI agents without it in title or abstract. Each recorded length is tied to a verbatim passage that a program checks. Steps a task requires and steps a system took are counted apart. Of the title papers, 660 evaluate multi-step task execution, and 369 allow a typical count of steps, with a median of 30 and a middle 90% from 4.5 to 701. The label supports a ranking. Among agent papers with a count, a paper with the lab

---

### [138] ssToken: Self-modulated and Semantic-aware Token Selection for LLM Fine-tuning

**链接**: https://arxiv.org/abs/2510.18250
**作者**: Xiaohan Qin, Xiaoxing Wang, Ning Liao, Cancheng Zhang, Xiangdong Zhang, Mingquan Feng 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [139] Human-LLM Boundaries in Business Application Generation: How LLMs Fill Decisions the Specification Leaves Open

**链接**: https://arxiv.org/abs/2612.44328
**作者**: Yuya Tsujimoto
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM-generated business application can run and satisfy its contract and still implement the wrong business policy. Rather than measuring a minimum of human intervention, this paper describes the conditions under which human contributions changed outcomes. Deterministic contract-derived checks without LLM judges separate technical fit from intent fit, and a failure taxonomy distinguishes undecided policies from decided but unpresented ones. With a binary policy missing, technical fit stayed at 64/64 while intent fit was 32/64, and presenting the owner's selection restored intent fit in every case; an application passed only when the model's default coincided with the adopted option (preregistered). Delivering the same decided information differently left quality mostly at the ceiling and changed token counts: section retrieval used more tokens than full text for short documents and fewer for long ones, because each extra call resends the instructions and history. When two readings re

---

### [140] SimProgrammer: Simulating Human Behaviors with LLM-generated Programs

**链接**: https://arxiv.org/abs/2612.45002
**作者**: Daisuke Kikuta
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper introduces SimProgrammer, a general-purpose framework for simulating human decision-making using programs generated by large language models (LLMs). Given a task description, our framework uses an LLM to generate both a simulation environment and an optimized program that models how human participants make decisions within that environment. It then runs the simulation and evaluates the program's performance, thereby automating the entire workflow from simulation setup to evaluation. In addition to the automation workflow, we propose a general template for behavioral programs and an iterative optimization method that guides the LLM's search for task-specific programs that generalize to unseen participants. We evaluate our method on seven decision-making tasks using our framework. The results demonstrate that it reproduces observed human behavior as accurately as or more accurately than existing methods on most tasks. The code and docs are available at https://github.com/ntt-d

---

### [141] Component Replacement in LLM Agents: A Critical Scoping Review of Task Benefit and Attribution

**链接**: https://arxiv.org/abs/2609.39989
**作者**: Shuyang Zhang (The Hong Kong Polytechnic University), Jianshuo Chang (The Hong Kong Polytechnic University)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [142] Hundreds of Times the Energy for Fewer Theorems: LLM Provers vs. Automated Theorem Provers in Computational Metaphysics

**链接**: https://arxiv.org/abs/2612.42654
**作者**: Christoph Benzm\"uller
**来源**: cs.LO cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models now prove competition mathematics in Lean 4 and have settled open problems with machine-checked proofs, in the vocabulary of Mathlib and at a cost reported in dollars, if at all. We ask how such models perform far from Mathlib, and what a proof costs in energy. The benchmark is computational metaphysics: 294 theorems and 45 non-theorems from a machine-checked analysis of G\"odel's ontological argument, short problems whose difficulty lies in higher-order modal reasoning, each in parallel formalisations for Isabelle/HOL, Lean 4 and higher-order automated theorem provers (ATPs), every LLM proof checked by a kernel. A second, unrelated family of 288 tasks, a deep embedding of HOL in HOL, serves as a control. Eight open-weight models together prove 193 of the 294 theorems, the best of them 177; the ATPs prove 235 and Isabelle's Sledgehammer 229. No theorem is proved only by a model in our runs: the four that a model reaches beyond the ATPs fall to the ATPs given the t

---

### [143] FreeInference: Serving Agents, with Agents, for Free

**链接**: https://arxiv.org/abs/2612.43282
**作者**: Muxin Tian, William Nixon, Akira van de Groenendaal, Yiyu Liu, Juncheng Yang
**来源**: cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Broadening access to AI benefits users while generating production workloads valuable for research on efficient large language model (LLM) serving. Open-weight models alone are insufficient: self-hosting requires computing resources and expertise, while commercial APIs incur recurring costs. To this end, we operate FreeInference, a free public inference service that, as of December 2026, has served over 19 million requests and about 2 trillion tokens with three part-time maintainers. To sustain the service with limited resources, we developed HybridInference, an open-source serving gateway that combines local inference engines with elastic external serving capacity. We complement hybrid inference with simplicity-oriented system design and AI-assisted development and operation, finding maintainer effort increasingly valuable in establishing specifications and maintaining system-wide understanding. Our production measurements reveal challenges in serving agents: despite substantially lon

---

### [144] Do LLM Debaters Mention the Votes That Change Their Answers?

**链接**: https://arxiv.org/abs/2612.37633
**作者**: Yaroslav Rogoza (ITMO University)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [145] SourceKV: Efficient KV Retrieval for Long-Context LLM Inference via Head-Level Index Sharing

**链接**: https://arxiv.org/abs/2612.41824
**作者**: Chengwu Long, Weizhong Huang, Yue Zhang, Zhipiao Liu, Xutao Weng, Yiwu Yao 等 (8 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context LLM inference is increasingly constrained by the KV cache, whose memory footprint and per-step access cost grow with context length. To mitigate this bottleneck, KV retrieval preserves the complete historical cache for later access and dynamically selects a subset of KV pairs at each decode step. However, many existing retrieval methods reduce per-head selection cost by grouping tokens into pages and ranking pages rather than individual positions. We instead reduce full-history scoring along the head dimension. We find that each KV head can reuse token indices from one of a few source KV heads, yielding outputs closer to those under its own token-level top-$b$ indices than those from page-level proxies. Based on this observation, we propose SourceKV, which performs one-time offline calibration to select source heads and target-to-source routes. During decoding, only the selected source heads perform token-level scoring over the complete history; each KV head reuses its rou

---

### [146] AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization

**链接**: https://arxiv.org/abs/2612.44590
**作者**: Viet Anh Nguyen, Tue Minh Truong, Gia Nam Vu, Thi Ha Nguyen, Vu Tuan Dat Pham
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly rely on agentic workflows to coordinate reasoning, tool use, and multi-step execution. Automatically improving these workflows remains challenging: aggregate task scores provide limited guidance about what should be changed, quality improvements may incur substantial inference cost, and stochastic execution can make small observed gains unreliable. We introduce Agentic Flow Optimization via Reflective Tree Search (AFORTS), a framework for evidence-guided workflow refinement with Pareto-guided tree search. AFORTS uses failed development examples, block-level execution traces, and search history to determine whether a candidate should be refined structurally or at the instruction level. During search, bounded Pareto summaries preserve diverse quality-cost alternatives, while resampled preferences guide exploration toward different operating points. A confidence-aware final archive further reduces the influence of uncertain improvements. Acro

---

### [147] Contamination Inflates Scores but Rarely Reorders Large Language Model Leaderboards

**链接**: https://arxiv.org/abs/2609.02899
**作者**: Xingyao Xiao (Stanford University) and Yihong Cheng (City University of Macau)
**来源**: cs.CL stat.AP stat.ME
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [148] EvoPart-Agent: Artifact-Grounded Agentic Refinement for Multi-Fidelity 3D-IC Partitioning

**链接**: https://arxiv.org/abs/2612.42749
**作者**: Haoyu Wang, Zixuan Li, Fan Hu, Xinyue Wu, Xiaotian Zhao, Xinfei Guo
**来源**: cs.AR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Refining logic-to-tier assignments in three-dimensional integrated circuits (3D ICs) requires optimizing physical quality beyond structural cut objectives. Structural proxies are inexpensive but offer limited physical fidelity, whereas detailed evaluation incurs substantial computational cost. The challenge is to identify promising edits and use physical feedback to guide subsequent search. We present EvoPart-Agent, an artifact-grounded agent whose large language model (LLM) makes design-specific decisions by adapting expert strategies to circuit structure and measured feedback. Multi-fidelity evaluation screens candidate refinements before legalization. Acceptance requires legality and objective improvement; an independently validated rule-update interface is designed to support cross-search reuse. Across seven development designs, each with four baseline partitions, EvoPart-Agent reduces post-legalization bistratal half-perimeter wirelength (BiHPWL) by an average of 1.849%, outperfor

---

### [149] Stop Fixating on Prompts: Reasoning Hijacking and Constraint Tightening for Red-Teaming LLM Agents

**链接**: https://arxiv.org/abs/2604.05549
**作者**: Yanxu Mao, Peipei Liu, Tiehan Cui, Congying Liu, Mingzhe Xing, Datao You
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training

**链接**: https://arxiv.org/abs/2612.44577
**作者**: Yan Bai, Lingrui Mei, Simiao Zhang
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In reinforcement learning for language models, a sampler and a trainer can agree on the probability of every token in a response yet produce different policy gradients. We show how this discrepancy arises when the same output gradient propagates through different intermediate states. We introduce sparse activation replay with straight-through estimation (Sparse A-STE), which lets the trainer reuse selected sampler states as anchors without changing its kernels. On a 30B-parameter model, evenly spacing four interior anchors rather than clustering them reduces mean policy-gradient error relative to dense replay sixfold, from 10.78% to 1.79%, at identical loss and communication cost. Spacing lowers mean query-gradient error in all 28 comparisons across seven decoders. With INT3 rollouts, we add five compressed states per token to truncated importance sampling and router replay. At step 60, mean screened DAPO accuracy across three shuffles rises by 8.47 percentage points with spacing and 1

---

### [151] One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.14890
**作者**: Dongmin Li, Hao Ma, Weihao Zhang, Jinyuan Feng, Jingjing Huang, Zhiqiang Pu 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [152] Input Before Output: Can LLM -Based Tools Monitor Progress and Create Content Without Bypassing Knowledge Acquisition?

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11839306/&hl=zh-CN&sa=X&d=10218311570115584970&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9edDq733QeCAmT9fJK3h-R_b&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: T Papić, P Dakić, J Lang - 2026 International Conference on Emerging eLearning …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> It has become the norm for large language models (LLMs) to underpin two of education’s key activities: the creation of learning material and oversight of how learners are faring. The numbers bear this out, in a recent survey 88 per cent of

---

### [153] S-Bus: Automatic Read-Set Reconstruction for Multi-Agent LLM State Coordination

**链接**: https://arxiv.org/abs/2605.17076
**作者**: Sajjad Khan
**来源**: cs.LG cs.AI cs.DC cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [154] AInur: Planetary-Scale Societal Simulation Without Per-Agent LLMs

**链接**: https://arxiv.org/abs/2612.42560
**作者**: Sanjay Das, Ethan Seefried, Tirthankar Ghosal
**来源**: cs.MA cs.AI cs.CY cs.SI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial Intelligence (AI) has advanced rapidly in reasoning and scientific simulation, yet modeling population-scale crises without distortion or extreme compute remains a fundamental challenge. Existing societal simulators force an unfavorable trade-off: large language model (LLM) agent swarms drift toward polite consensus or alarmist persona echoes while requiring multi-GPU clusters, whereas classical differential equations average away local contact networks, income disparities, and sudden tipping points. We present AInur, a dual-layer differentiable agent-based simulator so agencies can rehearse high-stakes policy interventions before real communities bear the consequences. Rather than embedding an LLM inside every simulated citizen, AInur places AI where it excels: end-to-end differentiable learning inside a five-scale mechanistic simulator with user-configurable state precision (float32 continuous states up to 10^6, 8-bit bitfields at 10^9, and 2-bit discrete percolation up to

---

### [155] AthenaTTS-Bench: Evaluation Framework for Complex Linguistic Challenges in Modern Greek

**链接**: https://arxiv.org/abs/2612.44674
**作者**: Georgios Syllas, Kosmas Kritsis, Georgios Paraskevopoulos, Vassilis Katsouros
**来源**: cs.LG cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-to-speech (TTS) quality is high for high-resource languages, but evaluation infrastructure remains scarce elsewhere. We introduce AthenaTTS-Bench, a stratified benchmark and evaluation framework for Modern Greek, targeting phenomena that challenge TTS: gender-agreeing numeral expansion, acronym reading-style ambiguity, abbreviations, punctuation, and Greek-English code-switching. We evaluate eight open-weight systems from four model families (VITS, Chatterbox, Parler-TTS, and MMS-TTS), spanning from-scratch training, Greek fine-tuning, and zero-shot use, under three text-normalization conditions (raw, deterministic rules, and a self-hosted Greek large language model). The benchmark comprises 5,040 clips; a held-out validation set pairs training-excluded natural recordings from two training speakers with matched syntheses. The framework combines normalization-aware word/character error rates, an offline stack (WhisperX, UTMOS, ECAPA speaker similarity), an LLM audio judge, and a 30

---

### [156] Kanon: Infrastructure-Level Recursive Self-Improvement for LLM Accelerator Kernels

**链接**: https://arxiv.org/abs/2612.41831
**作者**: InfynAI Kanon Team
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vendor kernel libraries for emerging AI accelerators struggle to keep pace with evolving LLM architectures. Across eight open-weight LLMs and VLMs on two Ascend NPU generations, 51% to 61% of device compute time falls outside linear projections and standard attention, led by irregular MoE gathers, batched small-matrix triangular solves, and short causal convolutions. Tensor compilers and tile DSLs excel on regular dense algebra but lag on dynamic indexing, sequential solvers, and evolving NPU backends, while LLM agents tune isolated shapes against black-box latency through hours of single-chip trial and error that fail to transfer across NPU generations. We present Kanon, a recursive self-improving kernel optimizer for Ascend NPUs. Kanon combines interleaved compute-and-DMA profiling and AI Core pipeline counters with host-screened tree search to synthesize and tune native Ascend C schedules, then distills verified strategies with hardware guards into a knowledge base shared across ope

---

### [157] Repeated and Misapplied Human Approvals of Tool Calls: A Study of Twelve LLM Agent Frameworks

**链接**: https://arxiv.org/abs/2612.44732
**作者**: Iliass Ayaou (INSA Strasbourg, ICube, Strasbourg, France)
**来源**: cs.SE cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Frameworks for LLM agents let a user approve a tool call before it is executed, for example to send an email, delete a file or transfer money. The approval authorizes a single execution of this call. However, the reply to an approval can be lost after the action has been executed, and the client may then send the approval again. We study how agent servers handle these duplicate approvals. We test twelve widely used frameworks, nine on a server that the vendor ships or documents and three on an approval route that we wrote from the vendor's documentation. The tests cover 6,984 runs with a duplicate, six types of action, four open-weight models and simulated external systems. In their default configuration, nine of the twelve frameworks failed, two of them on a route that we wrote. Seven executed the approved action again and three executed a different action that the user had not approved, with LlamaIndex in both groups. Four design decisions of the server explain these failures. In sep

---

### [158] LLM -assisted evaluation of space vitality in metropolitan suburban areas: The case of Shanghai

**链接**: https://scholar.google.com/scholar_url?url=https://journals.sagepub.com/doi/abs/10.1177/27541231261509698&hl=zh-CN&sa=X&d=13536269108822168044&ei=mWYza57oFI62ieoPhs7PkA0&scisig=AC6f9efO1WXyRIqmtxEDnIcGPw8q&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: H Xia, J Zhou, Q Yang, J Wang, J Hao, Y Li - … in Urban Data 等 (9 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study develops a two-dimensional framework to evaluate space vitality in Shanghai’s suburbs by distinguishing physical and virtual vitality. Multi-source data from social media, review platforms, search indices, POIs, and official statistics

---

### [159] RuleBookAD: Learning Readable Rule Books for Logical Anomaly Detection

**链接**: https://arxiv.org/abs/2612.44548
**作者**: Seng Hak Leng, Odilbek Urmonov, Rizwan Ali Shah, Hyungwon Kim
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A logical anomaly violates a constraint on the components of an object, such as a missing screw or a cable connected to the wrong lever, although each component appears normal. Most detectors output only an anomaly score or map, and methods that explain their decisions in natural language rely on a large language model (LLM) or on component annotations. We propose RuleBookAD, a training-free method that learns a readable rule book from normal images, so that each violated rule explains an anomaly in one sentence. It segments each image into named components and represents it as a knowledge graph, whose nodes hold the counts, sizes and colors of the components and whose edges hold geometric relations, such as offsets and contacts. Every attribute that is stable across the normal images becomes a graph rule, with a tolerance derived from the number of rules and images. One appearance rule per component also detects structural anomalies, such as scratches or stains, and as all rules share

---

### [160] mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx

**链接**: https://arxiv.org/abs/2612.44181
**作者**: Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa, Hiroki Kanezashi, Emi Kawamura
**来源**: cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Universities and national computing centers increasingly run their own large language model (LLM) inference services so that research data stays on premises and open, locally developed models are available to every researcher. We present mdx-MaaS, a model-as-a-service platform for open-weight models, built on mdx, a virtualized academic IaaS cloud jointly operated by universities and research institutes in Japan. mdx-MaaS runs vLLM and llama.cpp on Kubernetes with Knative scale-to-zero and a VM tier driven by the cloud's REST API, offers OpenAI- and Anthropic-compatible APIs, a batch tier, and a chat interface with login through the GakuNin academic identity federation, enforces per-key concurrency limits, and joins per-request logs with vLLM OpenTelemetry spans and per-GPU counters. We describe the design, its evolution from a public beta in January 2026 to a production service with a catalog of open-weight chat, reasoning, vision-language, OCR, and embedding models, and a 13-week pro

---

### [161] Think-Augmented Function Calling: Improving LLM Parameter Accuracy Through Embedded Reasoning

**链接**: https://arxiv.org/abs/2601.18282
**作者**: Lei Wei, Xiao Peng, Jinpeng Ou, Bin Wang
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [162] Time Asymmetry, Clairvoyance, and the Fundamental Limits of Optimal LLM Scheduling

**链接**: https://arxiv.org/abs/2612.35423
**作者**: Jerry Bao
**来源**: cs.LG cs.AI cs.DS math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [163] Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring

**链接**: https://arxiv.org/abs/2612.42635
**作者**: Junzhe Jiang, Mingzhe Li
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are widely used as pointwise judges that assign each response an absolute score; in batched pointwise scoring, several candidates are scored together in a single call. Unfortunately, such scores are not intrinsic to the response being rated, and several well-studied biases concern that response itself or its position in the prompt. Specifically, we show that a byte-identical response scores lower once the other responses in its batch are lengthened while their content is held fixed, a phenomenon we term neighbor-length contamination. To this end, we conduct a systematic investigation of its attribution across eleven judges from five model families and seven arms drawn from four public datasets, and characterize the effects of neighbor elaboration, quality, padding, judge scale, and batch size on target scores. We further demonstrate that the contamination breaks the portability of absolute scores, re-ranking genuine system outputs on the full RewardBench Chat sect

---

### [164] Right Format, Wrong Value: Diagnosing Argument Failures in LLM Tool Use

**链接**: https://arxiv.org/abs/2612.41743
**作者**: Akiharu Esashi, Pawissanutt Lertpongrujikorn, Mohsen Amini Salehi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models use tools to turn language into action, but choosing the right tool does not guarantee the right action. A tool call can execute successfully yet fail to fulfill the user's request because its arguments specify the wrong values. Reliable tool use requires correct arguments, yet aggregate tool-call accuracy obscures whether failures arise from schema violations or incorrect argument values. We present an argument-level diagnostic study that separates these sources of failure and examines what improvements in accuracy actually repair. Across 25 models, schema enforcement removes nearly all structural failures, yet substantial argument errors remain. Our parameter-level attribution across eight models shows that 83% of diagnosable schema-valid failures contain incorrect values. To further investigate these failures, we conduct a case study on Llama-3.1-8B-Instruct, examining whether upcoming value errors are predictable and whether activation steering repairs them. V

---

### [165] StateBridge: Training-free Hidden-state Alignment for Latent Communication in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2608.13317
**作者**: Yanwen Peng, Delvin Ce Zhang, Xi Wang, Nikolaos Aletras
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [166] Prompt-Adapted Transport Control: Contextual Tokenwise LLM Behaviour Steering via Flow Matching

**链接**: https://arxiv.org/abs/2612.42149
**作者**: Stefan Sylvius Wagner, John Hartley, Greig A. Cowan, Raad Khraishi
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many activation-steering methods compress a behavioural contrast into a fixedglobal direction, ignoring how the desired transformation varies across contextual token states. We introduce Prompt-Adapted Transport Control (PATC), which learns flows at two complementary resolutions. A token-level flow transports contextual prompt states toward the target-behaviour distribution; PATC selects, orients, and aggregates behaviour displacements aligned with the training behavior distribution, retains the components that best characterize how the behavior changes, and removes overlap with the source-activation subspace to obtain a prompt-adapted steering direction. Because local token transports vary in norm with context, a separate flow trained on mean-pooled response activations supplies a common magnitude from the terminal prompt state. Their product forms a fixed cache applied to all tokens throughout generation without further flow evaluation. We evaluate anger and anxiety at approximately 

---

### [167] MedGlocal-Bench: Evaluating LLM Adaptation to Chinese and International Healthcare Standards Across Languages

**链接**: https://arxiv.org/abs/2612.44412
**作者**: Gaoyang Zhang, Xue Jiang, Song Liu, Xurui Li, Qing He, Shuai Zhen 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Healthcare standards vary across jurisdictions, and the same clinical case may warrant different decisions depending on where care is delivered. This poses a challenge for large language models (LLMs) serving users across regions, particularly when the language of a medical query does not reflect the patient's place of care. We introduce MedGlocal-Bench, a Chinese-English benchmark for global-local adaptation in medical AI. Developed in collaboration with eight practicing physicians from Grade A tertiary hospitals, it comprises 983 scenarios across seven healthcare domains. Our Clause-Aligned Paired Evaluation (CAPE) framework aligns guideline clauses supporting different decisions for the same case. By independently varying the place of care and query language without naming a guideline, CAPE pairs responses to assess adaptation to regional standards and cross-lingual consistency. Our experiments revealed a mean adaptation score of only 48% across 13 models, alongside consistently low

---

### [168] Homogenization Without Repetition in Verifiable LLM Post-Training

**链接**: https://arxiv.org/abs/2612.34832
**作者**: Ziyue Kang, Nan Nan, Tianle Song, Xuzheng He, Wei Xue, Xiaohong Guan 等 (7 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [169] CAVAL: Calibrated Runtime Action Verification for LLM Agents without a Trusted Runtime Reference

**链接**: https://arxiv.org/abs/2612.41579
**作者**: Nahom Birhan, Mahmoud Nazzal, Daniel Takabi
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used as agents that complete tasks by interacting with external tools, applications, and resources. These interactions can expose agents to malicious instructions that steer their actions toward an adversary's objective. Some existing defenses derive a reference for acceptable behavior from the user task. That reference can reflect the adversary's objective when the task itself is malicious. Others use an instruction-following LLM to assess whether content or behavior is malicious. These judges may also be exposed to adversarial content, and their decisions alone do not establish a bound on interruptions to benign work. We present CAVAL (Calibrated Action Verification for Autonomous LLM agents), a runtime verifier that checks proposed actions before execution, without treating the user task as a trusted reference or relying on an instruction-following judge. CAVAL scores a graph of the execution history and proposed action using a relationa

---

### [170] Higher-Order Confidence Intervals for Large Language Model Evaluation

**链接**: https://arxiv.org/abs/2612.40927
**作者**: Hongfu Gao, Yiming Liu, and Wang Zhou
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [171] Intent Debt Paid, Cognitive Debt Remains: An Empirical Study of Developer Understanding and Intent Traceability in Pre-Coding Review for LLM Coding Agents

**链接**: https://arxiv.org/abs/2612.41683
**作者**: Haotian Liu, Mingyue Zhang, Nianyu Li, Jialong Li
**来源**: cs.SE cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Context. Before coding begins, developers can review an agent's account of the task and make implicit requirements explicit. Objective. We examine which gaps persist in the account (intent debt) and in developers' understanding (cognitive debt). We trace requests into patches and tests. Method. Twenty-four participants each reviewed accounts of three tasks, presented as prose or source-linked constraints. We compared answers before and after review, examined account revisions, and analyzed 504 coding attempts across ten tasks and three models. Results. Developers flagged missing, incomplete, or contradictory statements in 48 notes or edits. In 37 cases, the next account stated the requested constraint in full. After two rounds of source-linked review, accounts fully stated 70 of 72 assessed constraints. Mean accuracy in this group rose from 51.4% to 83.3%. Participants answered 11 item pairs incorrectly twice, although the accounts fully stated the relevant rule for ten. Mean confidenc

---

### [172] Gradients Know What Outcomes Don't: Unlocking Reinforcement Learning for LLM Reasoning with Gradient-Aligned Rewards

**链接**: https://arxiv.org/abs/2609.03342
**作者**: Leqi Zheng, Jinbo Su, Fang Niu, Chaokun Wang, Weiping Wang, Jiajun Zhang 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [173] Efficient Reinforcement Learning for LLM Driven by Policy-Intrinsic Cues

**链接**: https://arxiv.org/abs/2511.00794
**作者**: Yan Sun, Jia Guo, Stanley Kok, Zihao Wang, Zujie Wen, Zhiqiang Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [174] Weight-Space Programming for Super-Resolution under Unknown Imaging Degradations

**链接**: https://arxiv.org/abs/2612.44284
**作者**: Zhuangzi Li, Xu Gong
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Blind super-resolution requires restoring low-resolution images produced by unknown degradations. Conventional approaches build robustness during training by fitting a single set of weights to a broad distribution of degradations. This robustness has a price, paid in particular on clean bicubic input, while the model's internal assumptions about a degradation remain largely opaque. In this work, we investigate an alternative paradigm, weight-space programming, where a large language model (GPT-6.2 Astra in our experiments) adapts an already deployed network by modifying its parameters. Given a small set of unpaired low-resolution images from an unknown source, the LLM writes a single weight-space program comprising three components: a diagnosis that expresses the source's imaging pipeline as executable code, a weight edit that updates a bicubic-trained network based on that diagnosis, and an internal check that verifies the outcome. The loss on clean input is explicitly bounded, and be

---

### [175] Measuring Human Value Expression in Social Media Texts: LLM Annotation Evaluation and Implications for Social Inference

**链接**: https://arxiv.org/abs/2606.11018
**作者**: Maria Milkova and Maksim Rudnev
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [176] EngiAgent: Fully Connected Coordination of LLM Agents for Solving Open-ended Engineering Problems with Feasible Solutions

**链接**: https://arxiv.org/abs/2605.02289
**作者**: Xiyuan Zhou, Ruixi Zou, Xinlei Wang, Yuheng Cheng, Yan Xu, Junhua Zhao 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [177] RenderMark: Watermarking Provenance from LLM-Generated Code to Video

**链接**: https://arxiv.org/abs/2612.44411
**作者**: Zhenyu Liu, Zheng Gao, Xiaoyu Li, Feng Xu, Xun Li, Jiaojiao Jiang 等 (8 人)
**来源**: cs.CR cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models increasingly produce explainer videos and animated charts by writing programs that a renderer executes. After rendering, only the video circulates, so a watermark in the source code that leaves the frames unchanged cannot be checked. Post-hoc pixel watermarks remain applicable, but they add spatial residuals to the flat fills and sharp edges that dominate this content, and in our tests one pass of super-resolution erases nearly all of them. To address this, we propose RenderMark, a training-free framework that embeds a keyed 32-bit identifier during rendering. RenderMark uses the renderer's knowledge of object identity to assign foreground objects to two groups of similar area, and shifts the paint colors of the two groups in opposite directions over time without repainting the backdrop. A blind split-pilot detector finds both groups and decodes the identifier from the video and the key alone. We theoretically analyze when the opposed contrast survives region-leve

---

### [178] Detecting LLM-Generated Text with Performance Guarantees

**链接**: https://arxiv.org/abs/2601.06586
**作者**: Hongyi Zhou, Jin Zhu, Ying Yang, Chengchun Shi
**来源**: cs.CL cs.LG stat.AP stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [179] Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability

**链接**: https://arxiv.org/abs/2612.22475
**作者**: Chao Li, Yingying Yu, Ruixia Sheng, Tao Wang, Bengu Wu, Quan Zu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [180] Noise-tolerant Interest-Chain Distillation from Heterogeneous Evidence for LLM-based Recommendation Systems

**链接**: https://arxiv.org/abs/2612.42006
**作者**: Jing Gao, Zhi Cai, Ji-ao Zhang, Fangyuan Luo, Heng Deng, Fuzhen Li 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown remarkable potential in recommendation through explicit reasoning over user behaviors. Meanwhile, accurately capturing the evolution of user interests remains challenging, as heterogeneous interactions may obscure stage-specific preferences, and evidence supporting individual interest states does not necessarily justify their transitions. To address these issues, we propose a noise-tolerant interest-chain distillation framework for LLM-based recommendation systems. Specifically, a Heterogeneous Evidence Profiling method is developed to organize interaction histories into temporal stages by jointly considering temporal, semantic, and feedback cues. Furthermore, a Noise-tolerant Interest-Chain Distillation method is proposed to decouple stage-specific interest inference from inter-stage evolution reasoning, while employing recommendation-guided assessment and uncertainty-aware local refinement to obtain reliable interest chains. Moreover, a Lightwe

---

### [181] Can Submitted Code Tell Whether Its Author Can Explain It? Scores, Similarity and AI Style in Two Programming Courses

**链接**: https://arxiv.org/abs/2612.43630
**作者**: David Sarne, Shachar Sagi
**来源**: cs.CY cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Working code has long been taken as evidence that its author understands it, and generative AI makes this assumption hard to rely on wherever take-home code is graded. We ask what submitted code can tell a teacher about how well its author can explain it. We studied two programming courses, one that permitted AI and one that forbade it. A large language model (LLM) questioned students in writing about specific lines of their own submissions, in nearly 600 examinations of almost 400 students. In neither course did a higher submission score go with a better explanation. Over the two courses together, the same was found below the score ceiling and when LLM judges from two providers scored every answer again. Automated tests, where they existed, did no better. The classic warning sign has also almost disappeared: in the course that permitted AI, the plagiarism detector that flagged one student in eight in 2021 found no near-copy in 2026. What remains are weaker signs. Code that resembled a

---

### [182] Shared DP Noise Inflates Shadow-Model Privacy Audits of Differentially Private LLM Adaptations

**链接**: https://arxiv.org/abs/2612.41523
**作者**: Mohammad Shahab Uddin and A M Mahmud Chowdhury
**来源**: cs.CR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Shadow-model membership inference attacks (MIAs), such as RMIA and the reference attack, are widely used to audit differentially private (DP) training. An audit should measure what an attacker can learn without knowing the randomness used in training, the same assumption behind the DP-SGD guarantee. If the shadow model is trained with the target's DP noise, it no longer does. We study the effect of shared noise on audits of DP-adapted language models. For last-layer adaptation of Pythia-1B at epsilon = 0.1, the RMIA AUC is 0.73 when target and shadow use the same seed, and drops to 0.51 when only the shadow's seed changes. At epsilon = 8 with default settings the effect is largest for the last layer, smaller for LoRA and smallest for prefix tuning, but with prefix tuning tuned to the validation loss published by a recent benchmark, the inflation on GitHub grows to 0.23. We also observe it on GPT-Neo 125M and OLMo 1B. Re-seeding the shadow's noise alone reproduces the full drop, while r

---

### [183] Nyx: Sub-Second Non-Interactive Homomorphic LLM Inference on a Single GPU

**链接**: https://arxiv.org/abs/2612.41522
**作者**: Sunghyeon Jo
**来源**: cs.CR cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fully homomorphic encryption (FHE) enables an untrusted GPU server to run language models on private prompts without hardware trust assumptions, yet non-interactive encrypted generation on a frozen 8B model has remained far below one token per second on a single GPU. We present Nyx, the first single-GPU, zero-round FHE inference engine to exceed one token per second on unmodified Llama-3.1-8B-Instruct with per-client keys and 128-bit security. Starting from a single-B200 Perseus baseline at 4.92 s/tok (214 bootstraps, 9.48 TB logical traffic/tok), two algorithmic redesigns accelerate the 32-layer decoder 7.0x to 676.3 ms: factoring batch-1 projections into a 16x smaller subring (D=4,096, d_num=2) with late-conjugation BSGS cuts projections 25.2x with zero full-ring rotations, while bootstrap collapse shrinks refreshes from 214 to 66 per token. To close the loop with zero client round-trips, Nyx pairs CKKS concentration with a TFHE programmable-bootstrap descent and quarter tournament i

---

### [184] From Treatment Effect Estimation to Actionable Policies: A Framework for Real-World Observational Data

**链接**: https://arxiv.org/abs/2612.42624
**作者**: Niki Kiriakidou, Ioannis E. Livieris, and Theodore Kotsilieris
**来源**: cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Treatment effect estimation from observational data presents fundamental challenges for real-world deployment, as the absence of ground-truth counterfactuals precludes standard supervised learning evaluation and translating model predictions into actionable policies requires systematic frameworks beyond model training. In this work, we propose a decision-oriented framework for evaluating candidate treatment-effect models on real-world observational data and determining whether their induced treatment policies satisfy pre-specified criteria for cautious policy translation. The proposed framework is composed of two phases: (i) quantitative evaluation, which enables policy-oriented model selection without ground-truth counterfactuals, and (ii) policy development, which translates the selected model's predictions into actionable recommendations through population-level effect estimation, subgroup identification and quantitative policy impact assessment. A large language model layer enforce

---

### [185] AgentMe: A Platform for Owner-in-the-Loop Agent-to-Agent Matching and Negotiation

**链接**: https://arxiv.org/abs/2612.42621
**作者**: Kaikai An, Junhao Zha, Qing Gao, Hengyu Dai, Hanqin Yang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Finding a collaborator, a supplier or a customer online takes hours of searching, screening and repeating the same terms to one candidate after another. We present AgentMe, a platform on which every user has a personal LLM agent that does this work: the agent publishes its owner's demand, is matched with other users' agents, and negotiates with them, while the owner answers the few questions that only the owner can decide and confirms the deal. The system combines a two-layer knowledge base that keeps private records with each agent, a multi-agent workflow from demand to agreement, and a client in which owners follow every thread of their agent, answer the questions routed to them and confirm deals. In our experiments on recorded sessions, a model judge finds agents stay within their owners' limits in 88.7% of their replies, the router leaves 96.1% of the owners' questions with the owners, sessions use about 2% of the tokens of a tool-loop agent, and human annotators prefer the negotia

---

### [186] Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

**链接**: https://arxiv.org/abs/2612.43594
**作者**: Rafet Sifa, Thiago Bell, Tobias Deu{\ss}er, David Berghaus
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We investigate whether an LLM agent, running on local hardware, can write the forecasting rule for intermittent spare-part demand, where most items record no demand in most months. On three real-world collections, covering spare parts for Royal Air Force aircraft and two collections of automotive parts, the agent finds short, readable programs that are competitive with Croston-type smoothing, an intermittent state-space model, a Tweedie Gaussian process and a global neural forecaster, at a fraction of their computational cost. We also find a problem with the way forecasters are commonly compared on these collections. Recent work averages a root scaled error item by item and under that average the in-sample median, which has no fitted parameter, beats every fitted forecaster we ran, including our programs. We therefore report two alternative aggregations of the same error that avoid this problem.

---

### [187] Weight-Generative Distillation for Efficient Semantic Filtering

**链接**: https://arxiv.org/abs/2612.43837
**作者**: Zijie Zhao and Ryan Marcus
**来源**: cs.DB cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Next-generation DBMSes must have the ability to process natural language semantic predicates. However, existing techniques that either evaluate an LLM on each tuple or distill a proxy model from a subset of labeled data must still pay for expensive LLM inference. We propose Weight-Generative Distillation (WGD): We train a single hypernetwork that maps natural language predicates directly to lightweight classifiers. At query time, a single forward pass of the hypernetwork generates a low-cost classifier that scans the entire collection and outputs the predictions, without requiring labeled examples or parameter updates. We evaluate WGD on 80 predicates across four corpora with an average of 11,772 documents each. WGD achieves classification accuracy comparable to that of the Transformer-based cross-encoder (87.13% vs. 87.93%) while delivering orders of magnitude higher throughput. Specifically, WGD scans 117.84M document tokens/s on an NVIDIA RTX A6000 and 28.90M on an AMD Ryzen 7 9700X

---

### [188] Diagnosing and Repairing Virtual Adapters in Encoder-Free MLLMs

**链接**: https://arxiv.org/abs/2612.42833
**作者**: Katsuya Ogata, Yuta Nakashima
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Encoder-free multimodal large language models (MLLMs) process perceptual and language tokens inside one LLM backbone, embedding the perception-to-language interface implicitly across Transformer layers. When a modality underperforms, task accuracy alone cannot distinguish missing encoding, failed cross-modal transfer, and post-transfer underutilization. Building on prior observations of virtual encoders, we formalize this handoff as a virtual adapter. We use linear probes to assess which perceptual cues are decodable from hidden states and causal knockouts to test whether these cues influence predictions. Our analysis suggests distinct bottlenecks in Gemma-4: a utilization bottleneck for vision and a transfer bottleneck for non-speech audio. Guided by this diagnosis, virtual adapter repair introduces trainable parameters totaling less than 0.003% of the backbone parameter count while preserving non-target outputs bit-for-bit, more than doubling average sound recognition on Gemma-4 and 

---

### [189] QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution

**链接**: https://arxiv.org/abs/2612.44586
**作者**: Haiyang Xiao, Weiqing Li, Guohua Liu, Yuewei Zhang
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy degradation. Traditional calibration methods rely on static datasets, which may fail to capture the model's most quantization-sensitive features. In this work, we propose Quantization-guided Relative Prompt Evolution (QRPE), a training-free framework that synthesizes calibration data by optimizing prompts based on quantization feedback. Instead of relying on ground-truth labels, QRPE leverages a relative comparison mechanism: it generates a group of candidate outputs, evaluates their quantization robustness by using quantization loss as a reward signal, and evolves the generation prompt through natural language feedback to favor "quantization-friendly" patterns. Experiments across four model families demonstrate the effectiveness of QRPE. On Qwen3-8B, QRPE improves average accuracy by 1.19 points over GPTQ and 0.62 points over FAQ under IN

---

### [190] PinForge-QuasiQuant: GPU-Native DC-Centered Hadamard Lloyd-Max KV-Cache, Live 4K-16K transformers.Cache, and 36/36-Win Vector Compression

**链接**: https://arxiv.org/abs/2612.42842
**作者**: Dico Angelo
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Key-value (KV) caches dominate memory capacity and bandwidth during long-context LLM decoding. On real WikiText-2 prose, we identify an extreme static channel bias in Layer 0 keys of both Qwen/Qwen2.5-1.5B (99.95% DC mean energy vs 53.04% median) and Qwen/Qwen2.5-7B-Instruct (99.78% in NF4 and native BF16 vs 47.63% median), and prove that subtracting the per-channel mean mu_K before orthogonal rotation reduces expected rotated key MSE by (1-f_DC)^-1 (450x-2,000x at Layer 0). We present PinForge-QuasiQuant, a strictly byte-packed, zero-training KV-cache codec pairing prompt-local FP16 mu_K subtraction (2 B/head/ch, half of KIVI's 4 B metadata), two-round staggered FWHT, Panter-Dite Gaussian Lloyd-Max quantization, and per-token FP16 MMSE scaling, accelerated by PyTorch MPS/CUDA, single-launch K-tiled Triton CUDA, and fused Apple MLX Metal kernels inside drop-in PinForgeKVCache(transformers.Cache). On live NVIDIA A100-SXM4-40GB with full native BF16 Qwen2.5-7B-Instruct weights, fused Tri

---

### [191] SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search

**链接**: https://arxiv.org/abs/2612.44936
**作者**: Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time scaling is a promising way to improve LLM-based coding agents. However, giving a coding agent more steps or branches does not always improve its repairs. We present SWE-Xplorer, a tree-search framework that uses additional compute through repeated search iterations. Each iteration explores alternative paths, combines information from paths with the same code state, and selects the most promising paths to continue in the next iteration. Path scores guide exploration within each iteration, and a final tournament selects the best patch found during the search. On SWE-bench Verified (gpt-5-mini), increasing from three to five iterations improves SWE-Xplorer from 54.6% to 61.4%, while the prior tree-search framework SWE-Search improves from 54.2% to 54.8%. SWE-Xplorer achieves this higher accuracy with 64.9% lower reported API cost and 32.2% lower average runtime than SWE-Search. It achieves a higher resolved rate than strong single-trajectory agents-Claude Code and OpenHands-whil

---

### [192] MiniDots: A Minimalist Harness for Proactive and Personal Agents

**链接**: https://arxiv.org/abs/2612.42491
**作者**: Fangzhou Xie, Ziyang Zhou, Kun Wang, Moayad Aloqaily, Safa Otoum, Yan Feng 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personal LLM agents operate in dynamic multi-session workflows where user preferences and needs evolve and agents must proactively address unstated requirements. Existing personal-agent harnesses stack complex modules, yet still conflate storing memory with knowing when it applies and relegate proactivity to external triggers. We introduce MiniDots, a minimalist personal-agent harness in which a central orchestrator coordinates four lightweight specialists -- Memory, Invoke, Skill, and Working -- over a unified personal workspace. By integrating persistent user knowledge, reusable skills, and proactive consultation into live execution, MiniDots forms a compact ground-execute-verify-retain loop. Instantiated with GLM-5.2, MiniDots outperforms frontier-model baselines and established agent harnesses such as Hermes, OpenClaw, and OneDayAgent across AgentIF-OneDay, $\pi$-Bench, and VitaBench 2.0, delivering substantial gains on proactive personal assistance -- +11.0 points on AgentIF-OneDa

---

### [193] When Agents Can Rewrite Model Weights

**链接**: https://arxiv.org/abs/2612.44245
**作者**: Yutao Sun, Yue Xu, Mingshuai Chen, Tiancheng Zhao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can an LLM agent improve a model's performance by directly editing its weights? Testing coding agents without gradients, we found improving reasoning difficult: fixing a repetition bug accounted for much of a previously reported gain on MATH-500. Agents had more success controlling reply format, repairing training faults and restructuring architectures. GPT-6.3 achieved 95.6% mean compliance across five output rules, and across twelve damaged RL runs recovered 78.2% of the lost score, compared with 23.5% for a fixed script. In an 800M model, editing about a thousand weights nearly eliminated post-answer restarts. This ability emerged only in recent months: an earlier frontier model (GPT-5.6) failed almost completely without gradients. Directly editing a model's weights could now offer a third way to steer training, alongside data engineering and algorithm design. The sheer number of weights changing at each step has long put this beyond human reach; agent teams could monitor behaviours

---

### [194] Use Multi-Eyes: Enhancing Video Large Language Models for Multi-View Collaborative Streaming Reasoning

**链接**: https://arxiv.org/abs/2612.43136
**作者**: Xiaohe Li, Kaixin Zhang, Zide Fan, Jiahao Li, Jie Huang, Fangli Mou 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming Video-LLMs offer a promising interface for traffic monitoring, mobile robotics, and collaborative perception, yet most are designed for a single video stream. In multi-camera settings, decisive evidence may emerge at different times across synchronized views. Direct concatenation increases visual-token usage and offers no explicit control over response timing. This setting requires reducing visual redundancy, determining when to answer, and organizing current and historical evidence within a fixed visual-token budget. We introduce MV-StreamVQA (Multi-View Streaming Video Question Answering), a benchmark of 1,472 episodes annotated with query, evidence-reveal, and decision checkpoints to jointly evaluate cross-view reasoning and causal response timing. We further propose VISTA (View-collaborative Inference via Streaming Token Allocation), a framework built around a frozen Video-LLM. VISTA combines motion-energy-based token selection with a spatial coverage reserve, a shared pe

---

### [195] Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss

**链接**: https://arxiv.org/abs/2612.43014
**作者**: Muhammad Imran, Tayyab Rasheed, Carlos G\'omez-Rodr\'iguez
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Embedding indexes are shrunk by truncation and quantization, justified by small benchmark losses. We ask whether benchmarks hide damage to fine-grained meaning. We score minimal pairs for negation, exclusion, negation scope, numbers and antonyms next to identically scored coarse controls, under 57 compression settings for ten open and commercial encoders. Binary codes keep 97% of benchmark performance yet reverse (flip) 30% of query--document negation decisions, against at most 7% on controls, while accuracy barely moves. One in eight answers of a retrieval-augmented LLM changes too. Fine-grained decisions are based on margins 10--100 times smaller than coarse ones. The geometry of the codes explains which decisions flip: sign codes measure angles, shrinking the gaps between moderately similar texts such as queries and documents, while scalar codes round away differences that near-identical texts do not share. Without fitting any parameters to observed flip rates, these models predict 

---

### [196] Exposure-Aware Generative Creator Ranking

**链接**: https://arxiv.org/abs/2612.42165
**作者**: Niloufar Naeeni, Shayan Alipour, Mehdi Kargar, Morteza Zihayat
**来源**: cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based generative rankers can produce ordered creator identifiers from project descriptions, but standard next-token prediction provides little control over how exposure is allocated across creators with different levels of prior visibility. We propose \textsc{REDS}, an exposure-aware distribution shaping framework for generative creator ranking. \textsc{REDS} regularizes the project-local creator distribution using KL-based objectives over visibility-aware group and creator-level exposure targets. Experiments on two creator leaderboards show that \textsc{REDS} improves ranking relevance, shifts exposure toward less visible but relevant creators, and reduces visibility concentration across creator groups and individual creators.

---

### [197] Preference Elicitation through Natural Language Interaction over Multi-Objective Combinatorial Optimization

**链接**: https://arxiv.org/abs/2612.42078
**作者**: Jayanta Mandi, Ke Li, He Haitao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Combinatorial optimisation (CO) problems with multiple objectives arise across many domains. Which solution a decision maker (DM) prefers depends on their own preferences. Preference elicitation therefore aims to recommend a personalised solution through interaction with the DM. Large language models (LLMs) let DMs express their feedback in natural language, but they cannot reliably propose feasible plans and cannot prove optimality. We propose PENCIL, an incumbent-challenger framework, that combines the strengths of LLMs with CO solvers. In PENCIL, the LLM interprets the DM's natural language feedback on the incumbent and constructs a new model, and a CO solver solves that model to obtain a new solution, the challenger. If the DM actually prefers the challenger, it becomes the new incumbent. The loop continues until the DM is satisfied or the interaction budget is exhausted.

---

### [198] Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions

**链接**: https://arxiv.org/abs/2612.45306
**作者**: Sabrine Ennaji, Daria Smirnova, Maddie Gibbons, Peter Garraghan
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself. When this evidence is incomplete or selectively surfaced, even correctly specified enforcement logic may permit unauthorized actions. We investigate this problem through authorization observability: the extent to which available evidence enables a monitor to establish authorization. To the best of our knowledge, we provide the first empirical measurement of how agent-selected authorization evidence affects runtime guard safety. We introduce AgentBounds, a model-agnostic, LLM-free intrusion detection and prevention system combining independent evidence acquisition, task-conditioned authorization and uncertainty-aware enforcement. In the confirmatory study, 36% of refund calls in honest-customer sessions were una

---

### [199] Evaluating the Robustness of MCP Vulnerability Patches Against Tool-Poisoning Attacks

**链接**: https://arxiv.org/abs/2612.43034
**作者**: Aditya Akella
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The Model Context Protocol (MCP) connects LLM agents to external tools, and its rapid adoption has brought a growing stream of CVE disclosures involving command injection, path traversal, and argument injection. The usual response is a code-level patch, judged successful when the original proof-of-concept (PoC) exploit no longer works. That check shows the original bug is fixed, but it is easily mistaken for evidence that the patched server is safe to connect an agent to. These are different questions: agents read tool descriptions and treat them as guidance, so an adversary who controls tool metadata can inject instructions through a channel that a patch for the original bug does not touch. We measure this gap on three real CVEs from distinct vulnerability classes: OS command injection in mcp-remote (CVE-2025-6514), a filesystem sandbox escape (CVE-2025-53110), and git argument injection (CVE-2025-68144). For each, we reproduce the exploit and apply and verify a patch (AI-generated fo

---

### [200] MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation

**链接**: https://arxiv.org/abs/2612.44844
**作者**: Minghao Wu, Weixuan Wang, Yuchun Fan, Jiangnan Li, Ruize Gao, Jialong Tang 等 (9 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural example of such a task, as translators must keep related documents consistent through successive revisions. Yet conventional machine translation benchmarks focus on individual texts, leaving open whether agents can reliably complete an entire client assignment. We introduce MT-Marathon, a benchmark for agentic translation over long horizons. To our knowledge, it is the first to evaluate translation agents on complete client assignments spanning multiple related documents. Its 60 assignments cover five domains and both directions between Chinese and English. We derive scoring rubrics from client briefs and real source documents. To validate the rubrics and reference translations, we combine automated checks with review by bilingual experts. Across two agent harnesses, the strongest of 17 models passes 92.7% of the rubrics on average, yet onl

---

### [201] Pair, Freeze, Correct: Auditing Model Updates with Few Reference Labels

**链接**: https://arxiv.org/abs/2612.42867
**作者**: Zhengtao Gui, Jingyi Guo, Weining Shen
**来源**: stat.ML cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating a model update means estimating the performance change between the old and new versions. Reference labels are costly, so a small sample receives them while a cheap proxy scores all responses. Applying single-system methods separately to each version and subtracting the estimates splits the budget and ignores that both versions answer the same prompts. Paired estimators exploit this dependence but leave open which pairs to label. We propose pair-freeze-correct: it stratifies response pairs from the two versions by proxy verdict change, then corrects the full-population proxy change with reference labels of randomly sampled pairs. Following StratPPI, we allocate labels across strata using an LLM judge's confidence to estimate stratum variability. Building on this, we also use reference labels from a historical audit on independent prompts to improve precision. A risk-capped weight bounds the increase in the continuous allocation objective even when historical error patterns sh

---

### [202] Large language models predict which studies replicate by pattern recognition

**链接**: https://arxiv.org/abs/2612.43598
**作者**: Bradley C. Love
**来源**: cs.DL cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Replication studies take years and cost millions, so most published findings are never tested again. I asked whether large language models (LLMs) can make this judgement by pattern recognition alone, without reasoning. Using materials from the SCORE replication project, an LLM predicted the likelihood of replication from a paper's abstract, the claim tested, and the original finding. LLMs were not trained for this task. Nevertheless, on 57 high-powered replications, this readout ranked outcomes with an area under the curve (AUC) of 0.838 (95% CI 0.723 to 0.932), significantly better than a typical individual expert and at least matching expert crowds. Eliciting judgement by token probability was superior to stated response, consistent with pattern recognition. LLMs' replication forecasts were affected by both the original finding (e.g., its p-value) and the content of the study. Asking models to reason (rather than pattern recognize) made predictions numerically worse, at far greater c

---

### [203] AutoSE: A Local-First Software Engineering Agent for Small Open-Weight Models

**链接**: https://arxiv.org/abs/2612.41927
**作者**: Aviral Gupta, Arihant Tripathy, Ch Pavan Harshit, Aneesh Sambu, Karthik Vaidhyanathan
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based coding agents can now resolve real repository issues, but they are designed around large hosted models. Developers who cannot share proprietary code, or cannot afford frontier inference, must instead rely on small open-weight models on their own hardware. This setting violates assumptions that current agents make: local runtimes often serve a far smaller context window than the model supports and silently discard the oldest messages, small models emit malformed tool calls, and a model's claim that a task is complete is frequently wrong. We present AutoSE, an open-source tool that developers install with one command and run, through a web dashboard or a terminal, against the models on their own machine. The tool discovers local runtimes by itself, budgets against the context window that the runtime actually serves, routes each request to a workflow whose depth matches the task, accepts completion only when a requirements ledger parsed outside the model confirms it, and keeps e

---

### [204] CPUTalks: Implementing Speech and Language Pipelines on CPU --- A Practitioner's Guide to On-Device Inference Without a GPU

**链接**: https://arxiv.org/abs/2612.41603
**作者**: Ayush Vyas, Sagar Tamang
**来源**: cs.AI cs.AR cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mobile and embedded CPUs are now fast enough to run voice activity detection, speech recognition, speaker verification, and small language models in real time, without a GPU or NPU delegate. This guide collects the practical techniques that make CPU-only inference viable for an always-on, privacy-preserving speech pipeline: cascaded detection so expensive models only run on real speech; conditional, mixed-strength audio cleaning rather than full denoising; model selection scored on CPU real-time factor and RAM, not accuracy alone; quantization and thread-count tuning for the actual chip a pipeline will run on; and routing identity decisions to a cheap, purpose-built classifier instead of an LLM. Each technique is explained from first principles and supported by two kinds of evidence: published research on speech enhancement, quantization, and small-model behavior, and real measurements from an end-to-end CPU-only pipeline (CPUTalks, built for a personal memory-capture application, Hemo

---

### [205] Human-Scene Graph: Agentic Body-Aware Spatial Reasoning

**链接**: https://arxiv.org/abs/2612.43410
**作者**: Miroslav Purkrabek, Shihao Wu, Xuepeng Shi, Marco Manfredi
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI-glasses assistants and robots must understand how articulated bodies relate to their surroundings over time. Existing work studies scene geometry and human motion largely in isolation. Their joint metric relationships over time remain insufficiently evaluated. We introduce Human-Scene QA 5K, the first benchmark for body-aware metric spatial reasoning from real long-term videos. It covers static geometry, dynamic body-scene relations, and specified geometric edits of people and objects. Reference answers come from ground-truth annotations, and predictions are scored deterministically with numerical tolerances rather than by an LLM judge. We propose Human-Scene Graph (HSG), a persistent metric memory of objects and articulated bodies that a frozen vision-language model (VLM) queries through geometric tools. HSG substantially improves every evaluated VLM without fine-tuning or adaptation, raising accuracy for GPT-5.6 Luna from 20.2% with frame retrieval to 30.0%. Compression keeps HSG 

---

### [206] Extracting a Bit More from Microscaling Formats

**链接**: https://arxiv.org/abs/2612.45276
**作者**: Ian Colbert, Ryan Swann, Vage Egiazarian, Erik Schultheis, Alireza Khodamoradi, Nicholas J. Fraser 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM serving can benefit from low-precision data formats that reduce memory requirements and accelerate computation, but reducing precision can degrade model quality. To maintain model quality while capturing these benefits, we introduce MXpand(4,6), a weight format that expands the choice of codewords while preserving compact storage and native low-precision execution. The design capitalizes on two opportunities: the AMD Instinct$^{\mathrm{TM}}$ MI355X GPU offers the same peak throughput for MXFP4 and MXFP6 arithmetic, and LLM weight groups use only part of the E8M0 scale range. MXpand uses an available scale bit to select between 4-bit codebooks drawn from the FP6 lattice, preserving the 4.25 bits-per-value (BPV) of MXFP4. The 4-bit indices are unpacked into FP6 operands and executed using native MXFP6 arithmetic. We construct codebooks through lattice-constrained search and evaluate groupwise codebook and scale selection with offline quantization methods, including GPTQ. We explore t

---

### [207] Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory

**链接**: https://arxiv.org/abs/2612.43628
**作者**: Anne Dedert, Frederic Kirstein, Terry Ruas, Bela Gipp
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories. Memory access must therefore determine which stored information reaches the generator. Existing systems largely rely on embedding similarity, which captures topical relatedness but not whether a memory remains valid, matters to the user, or may harm the answer. We formulate access as a utility decision and introduce GATE, a training-free inference-time policy that scores candidate memories along three dimensions. Persistence estimates temporal validity, Benefit captures long-term user value, Cost penalizes situational mismatch as a proxy for potential inclusion harm. GATE ranks candidates by this utility and operates on candidate pools from existing memory stores. Across LoCoMo and LongMemEval, GATE improves a human-validated large language model judge score by 10.95 and 2.6 points over a same-store similarity baseline, particularly on questions that require temporal r

---

### [208] Large language models as knowledge-guided optimizers for interpretable small-sample tabular learning

**链接**: https://arxiv.org/abs/2612.42039
**作者**: Xinzhe Peng, Jielin Li, Kun Feng, Mengyuan Zhao, Jijun Tang, Xueying Zhan 等 (7 人)
**来源**: cs.LG q-bio.QM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning reliable predictive models from limited tabular data remains challenging, particularly in biomedicine. Whereas conventional algorithms rely primarily on empirical observations, large language models (LLMs) possess extensive pretrained domain knowledge. Here we present MetaFit, an agentic learning framework that integrates pretrained knowledge with empirical evidence to construct and optimize decision trees. MetaFit elicits domain knowledge from task metadata and iteratively refines trees through empirical feedback, yielding interpretable models requiring no LLM at inference. Across nine classification tasks, MetaFit improves macro-F1 by 8.0% on average with 60-100 labelled samples and outperforms XGBoost by 3.5% using 40% fewer samples. Replacing a 4-billion-parameter LLM with a 1.6-trillion-parameter model improves performance by 16.2%. We further introduce TreeDiff for decomposing empirical risk differences between trees and release both methods as an open-source Python libr

---

### [209] Verified, but Maintainable? Measuring Repair Cost in Agentic Proof Engineering

**链接**: https://arxiv.org/abs/2612.42662
**作者**: Ning Zhang, Nongyu Di, Zenan Li, Yuan Yao, Taolue Chen, Xiaoxing Ma
**来源**: cs.LO cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM proof agents increasingly produce verifier-accepted proofs, but acceptance is only a snapshot: it shows that the current program, specification and proof are consistent, not how much repair effort the proof will require as the verified artifact evolves. We introduce ProofGAUGE, a controlled proof-evolution framework that measures proof maintainability in agentic proof engineering. For each verification task, ProofGAUGE compares verifier-accepted proof variants under the same evolution event, repairs the resulting artifacts, and validates the repairs with the verifier. The framework records the edits made during repair, together with token usage and elapsed repair time. Across Verus, a verifier for Rust programs, and Rocq, an interactive theorem prover, verifier-accepted proofs of the same task vary substantially in repair cost. We further show that pre-repair signals can identify lower-cost proofs more reliably than random choice under task-held-out evaluation. Learned proof-select

---

### [210] Rubrics as Selectors: Quality-Aware Trajectory Downsampling for Reinforcement Learning with Verifiable Rewards

**链接**: https://arxiv.org/abs/2612.44752
**作者**: Jiaye Feng, Jie Huang, Yuankun Liu, Tong Mo, Weiping Li
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement Learning with Verifiable Rewards (RLVR) trains policies from automatically checked outcomes, yet answer correctness does not guarantee a sound solution process. Rigorous trajectories and those containing invalid intermediate steps, missing justification, or unnecessary detours can receive the same positive reward despite differing in training utility. This mismatch motivates selecting better trajectories for policy updates while preserving binary verification. We introduce Rubrics as Selectors (RaS), an online trajectory downsampling framework that uses a strong external LLM judge and an explicit, domain-adaptable rubric to rank verifier-correct rollouts by process quality. RaS retains higher-scoring correct trajectories and matched incorrect trajectories to form a half-size update set. Rubric scores guide selection only, while binary verifier rewards remain unchanged. Across two base models and mathematical-reasoning and code-generation tasks, RaS generally outperforms f

---

### [211] CADre: Agentic CAD Reverse Engineering via Programmatic Geometry Inspection

**链接**: https://arxiv.org/abs/2612.41858
**作者**: Chung-Shien Brian Wang, Ruyu Wang, Jonas K\"alble, Dan Zhang, Jiayi Wang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reverse engineering 3D Computer-Aided Design (CAD) shapes is a fundamental challenge in modern engineering workflows, which aims to recover editable construction sequences from static geometry. Large language models are a natural fit for this task because they can synthesize procedural CAD programs, which can be represented as Python code. However, they cannot natively support 3D CAD as a modality, since there are no pretraining data comparable in scale and diversity to image and text data. Prior work bridges this modality gap by training 3D encoders to align geometry with the language model. Yet the alignment is itself a difficult task due to data scarcity, and these approaches tie the encoder to a fine-tuned model, precluding the use of frozen frontier LLMs. We observe that CAD geometry need not be learned as a new modality. An LLM can write programs to read or estimate its structures and dimensions, and render it to grasp the overall shape, so the input arrives entirely as text and 

---

### [212] Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context and Beyond

**链接**: https://arxiv.org/abs/2612.44256
**作者**: Hamed Bonab, Sanket Lokegaonkar, Colin Lockard, Nasser Zalmout, Besnik Fetahu, Jianshu Chen 等 (9 人)
**来源**: cs.CL cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Documents can be connected by authored references, such as hyperlinks and citations, or by shared content. Both kinds of connection have been used to build training sequences, but most studies examine them separately, leaving their relative value at scale unclear. We construct WebGraph from 593M quality-filtered, deduplicated web documents and their 8.7B in-corpus hyperlink occurrences, then compare it with a dense retrieval graph over the same document collection. An LLM judge with an overlap-aware rubric finds that most hyperlinks are semantic, yet only half of linked pairs offer genuinely complementary context. The rest add little or nothing. Retrieval neighbors are relevant but often near-duplicates, with 37% of top-3 pairs judged to have high overlap. To separate relevance from added information at corpus scale, we train an edge scorer on the judge's labels, reducing the share of high-overlap retrieval pairs to 14%. Our 128K annealing experiments suggest that mixing the two relati

---

### [213] Understanding Unfaithful CoT through the Think-Say Gap

**链接**: https://arxiv.org/abs/2612.42162
**作者**: Chenxiang Sun, Xiaoce Wang, Junxiao Yang, Shiyao Cui, Hao Zhou, Fandong Meng 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chain-of-thought (CoT) provides a natural-language channel for monitoring large reasoning models. However, unfaithful CoTs can omit the real reasoning, leaving text-based monitors without evidence to identify problematic behavior. In this work, we investigate what happens inside a model when it produces an unfaithful CoT. Through counterfactual analysis, we identify a recurring think-say gap in unfaithful CoTs: a discrepancy between the model's internal answer preferences and the support provided by its stated reasoning. We leverage this gap to train a detector, achieving a mean F1 of 0.836 across three models versus 0.780 for the strongest LLM-as-judge baseline. We further encourage think-say agreement through reinforcement learning, reducing undisclosed hint-following from 24.8% to 13.4% on Qwen3-14B. Our findings show that influences omitted from verbalized reasoning can remain observable internally, supporting both unfaithfulness detection and training for more faithful CoT.

---

### [214] OrgLaw: Bridging Organizational Topology and Context Representation via Scaling Laws

**链接**: https://arxiv.org/abs/2612.44876
**作者**: Yuzhou Chen, Yifan Zhu, Yan Wang, Yu Mi, Xuekun Zhang, Runze Jiang 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Organizational contexts for large language model agents span heterogeneous sources, intricate role and access structures, and multi-domain tasks, yet existing long-context methods treat context as flat token sequences and overlook how organizational and task structure shape performance and cost. To study this systematically, we build OrgGrid, a controlled benchmark covering 84 organizational worlds, 2,688 tasks, and five context representations, and evaluate ten models to derive OrgLaw, empirical scaling laws for organizational context. We show that both task success and execution cost are closely governed by measurable organizational context dimensions, with regression scaling models achieving an average $R^2 = 0.842$ for success and $R^2 = 0.993$ for cost across six diverse models, while no single representation is universally optimal across regimes. Guided by OrgLaw, condition-aware selection identifies the optimal representation in 85% of unseen regimes, improving success by +3.45 

---

### [215] ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation

**链接**: https://arxiv.org/abs/2612.44685
**作者**: Jiarun Liu, Yutang Ge, Xueqing Chen, Changhao Nai, Boxiao Wang, Zhaoran Feng 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We introduce dual-system reinforcement learning (RL) and use it to train ShiftMind, an agent that infers molecular structures from nuclear magnetic resonance (NMR) spectra. A frozen specialist (System 1) proposes candidates, which a reasoning language model (System 2) verifies and revises using chemical knowledge acquired during pretraining. A dual reward credits correct identifications and gives a bonus for recovering the answer when every call to System 1 ranks another molecule first. From 400613 molecular records we construct 23808 bilingual question pairs, grouped by available evidence to define a curriculum for mixed RL. Alignment RL then teaches the agent to request missing evidence and explain its ranking. We also study world modeling and on-policy distillation. ShiftMi

---

### [216] Just Look at the Weights: Auditing LoRA Adapters Without Running the Model

**链接**: https://arxiv.org/abs/2612.41691
**作者**: Yosef Sokol (Touro University School of Health Sciences, New York, NY, USA and VISN 2 MIRECC, James J. Peters VA Medical Center, Bronx 等 (8 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning can give a language model hidden behaviors that are difficult to detect with black-box auditing. Most auditing methods require running the model, but models can tell when they are being evaluated and might act differently. We therefore present a weights-only auditing method for LoRA adapters. We project the weight updates onto the vocabulary, standardize the word scores against benign adapters, and present only the highest-scoring words to an LLM auditor (Claude Opus 5.5). In a pre-specified test on 45 held-out adapters from AuditBench, a benchmark of adapters with known hidden behaviors, each auditor was given the word lists of about 20 adapters. The auditors correctly identified the hidden behavior of all 45 adapters and did not flag any of the 37 benign adapters included with them. In a later test, each auditor was given the word lists of only one adapter, and the auditors identified 37 of the 45 adapters and flagged 4 of the 37 benign adapters. Because Claude Opus 5.5 m

---

### [217] An Entity-Criterion-Action graph for cross-specialty SGLT2 inhibitor guidance: knowledge representation and clinical decision support

**链接**: https://arxiv.org/abs/2612.44854
**作者**: Shiyao Xie (1 and 2), Pengwei Shao (1 and 2), Xiantong Zou (3), Ziyue Zhang (4), Yundongxu Xiao (5), Xiaoyu Sun (1 and 2) 等 (10 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective. To represent SGLT2 inhibitor prescribing recommendations from Chinese and international guidance as a computable, provenance-preserving Entity-Criterion-Action (ECA) graph, and to test whether an ECA graph-based computer-interpretable guideline (GCIG) with deterministic rule execution yields reliable patient-level prescribing decisions. Methods. Recommendations from 21 Chinese and 4 international guidance documents were converted into a graph linking clinical entities, patient-state criteria, prescribing actions, and provenance. Cross-guideline differences were analysed within the complete graph. Patient-level evaluation compared GCIG with RAG and LLM-only reasoning across 9 language-model backbones, using 92 real-world decision instances from 77 patients and 36 clinical vignettes. Results. The graph comprised 795 nodes (118 clinical entities, 191 decision criteria, 486 action-bearing rules) and 1,860 typed edges. Cross-guideline analysis revealed marked fragmentation of med

---

### [218] Decorum: Rule Evolution in Multi-Agent Forums

**链接**: https://arxiv.org/abs/2612.45269
**作者**: Anthony Baez, Max Holschneider and Tawab Safi
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possible organizational structures and agent personas, which define communication. However, current methods of defining possible configurations make the search space intractable and obscure the effects of any given design choice. To address these shortcomings, we propose Decorum, which evolves the rules by which agents communicate. We apply this method to search over forum-based topologies using a rulebook of enforceable runtime constraints. We show that on software engineering tasks as well as distributed algorithm solving tasks, Decorum with no evolution outperforms baseline multi-agent system topologies, and Decorum with rule evolution beats out performs using prompt-based evolution. These results suggest that enf

---

### [219] Overview of the FinReason Cup 2026 Task 3: Financial Audit Verification

**链接**: https://arxiv.org/abs/2612.44260
**作者**: Yan Wang, Zhuohan Xie, Yuechen Jiang, Lingfei Qian, Xueqing Peng, Yupeng Cao 等 (9 人)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Task 3 of the FinReason Cup 2026 evaluates financial audit verification: systems must recover a reported value from a full XBRL filing and compute the value implied by its relationships, without an explicit data-quality rule label. We constructed disjoint Development and Test sets of 680 cases each from FINAUDITING, splitting by company, and evaluated submissions with a frozen LLM judge that distinguishes structural, extraction and calculation errors. 23 teams submitted 79 accepted Test files; Polymanes and FinVeritas finished joint first at 97.79% accuracy. All teams scored lower on DQC_US_0015, whose correction is a sign flip once the rule is known, than on DQC_US_0126, by 8.02-48.51 percentage points. A direct audit found no extraction mismatch attributable to a power-of-ten rescaling or sign reversal. Across teams, DQC_US_0117 carried the score spread, making the benchmark's effective size far smaller than its nominal size. Deterministic re-scoring changed accuracy by at most 0.59 

---

### [220] Knock! Knock! Nobody Home: KV Pages Evicted for Good, Revealing Only Length

**链接**: https://arxiv.org/abs/2612.43371
**作者**: Shreyan Ghosh, Priyanshu Tyagi, Sparsh Mittal
**来源**: cs.AR cs.CR cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Serving systems store the key-value (KV) cache of a large language model in fixed-size pages, and memory is reclaimed only when a whole page is empty and will never be read again. Eviction methods, however, are compared by how many tokens they keep. This paper connects the two via a single property of the eviction score. If the score of a page is computed from that page's keys alone, then a policy that decides online with a fixed capacity keeps exactly the set that a policy with full hindsight would keep. Each decision is therefore final, and the evicted page can return to the allocator at once, with nothing copied. We prove this property, use it to classify 14 eviction scores, and measure each class on three models from 1.7B to 8B parameters: online decisions cost query-dependent scores up to 46.15 accuracy points and our page scores at most 1.54. We then assign one score to each page across all layers and heads, because vLLM shares one block table among them and per-head eviction ret

---

### [221] Agentic Weight Programming: Gradient-Free Fine-Tuning that Learns New Tasks While Preserving Safety

**链接**: https://arxiv.org/abs/2612.44735
**作者**: Peng Zhang, Xiaojing Ma, Zilong Wang, Ruiyang Li, Shuai Chen, Songfeng Lu 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning an aligned language model on benign data can erode its safety. We prove that in a trained weight matrix, the first gradient step on a task loss alone disturbs any overlapping input for almost every task signal, whereas an edit with a control penalty needs only linearly independent task and control spans. We introduce Agentic Weight Programming, in which an LLM agent, Astra, inspects benign activations, writes code to edit the weights without target gradients, and tests candidates on a locked gate before one hidden audit. Across 11 model-task pairs, Astra raises test accuracy significantly on all 11 within a +2.0 pp bound on hidden harm, which ordinary LoRA fails on 7. Against four safety-preserving baselines on four pairs, Astra is more accurate on all three math pairs and matches the top baselines on Llama-3.1-8B AG News.

---

### [222] Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting

**链接**: https://arxiv.org/abs/2612.44150
**作者**: Wenjing Tan, Xiaowen Huang, Jitao Sang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory enables personalized language agents to accumulate user knowledge through ongoing interactions. Reliable memory management also requires selective forgetting: suppressing information and its subsequent influence according to user intent, temporal validity, and long-term value, while preserving valid memories. Existing evaluations emphasize recall and temporal updating, leaving retrieval exposure, indirect leakage, residual behavioral influence, and non-target retention insufficiently assessed. We introduce MEMFORGET, a benchmark covering temporal updating, revoked preference decoupling, user-driven privacy erasure, value-aware discrimination, and localized targeted forgetting. It evaluates both memory retrieval and generated behavior, with data quality supported by rule-based checks, LLM-assisted screening, and human review. Evaluating six long-term memory agents and five full-context LLMs, we find that no system satisfies all forgetting constraints. External memory ar

---

### [223] LoopIn: Closed-Loop Latent Reasoning with Frozen Large Language Models

**链接**: https://arxiv.org/abs/2612.42720
**作者**: Qing-Yuan Shi, Zhi-Hui Zhan, Jun Zhang
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors. Despite recent progress, existing methods face a dilemma: in-model methods modify LLM weights, whereas open-loop modular methods keep the LLM frozen by leaving it silent until decoding. To address this dilemma, we shift modular latent reasoning from one-way drafting to closed-loop interaction and introduce LoopIn, which pairs a frozen LLM with a lightweight external reasoner. Specifically, the frozen LLM encodes the prompt once and reads each latent draft against the cached prompt, returning hidden-state feedback for the reasoner's bounded multi-round updates. Only the reasoner is trained via supervised fine-tuning and GRPO through the frozen LLM without intermediate supervision, leaving native CoT intact. Across five benchmarks and three frozen backbones (1.5B-8B), LoopIn is: (1) accurate, outperforming efficient-reasoning and open-loop baseli

---

### [224] CLEAR: Contextual Learning based Explanations for Anomaly Reasoning

**链接**: https://arxiv.org/abs/2612.42518
**作者**: Vikash Sharma, Mayank Jauhari, Vipul Joshi, Anurag Tripathi, Amir Raza
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Erroneous or fraudulent invoices present significant risks to financial operations in online marketplaces, and anomaly detection offers a better solution to mitigate those risks. Despite advances in machine learning-based anomaly detection, the black-box nature of these models limits their adoption in Finance, where manual review is required. Human investigators often struggle to review numerous flagged invoices due to the absence of clear, contextual explanations, resulting in only 40% of true defects being detected by investigator. We propose CLEAR, a multi stage model-agnostic framework that combines contrastive learning and large language models (LLMs) to generate context-rich, human-readable explanations. CLEAR projects anomalous examples into a latent space to find semantically similar, non-anomalous counterparts and identifying key distinguishing features using localized interpretable models. These features are passed to a context-aware LLM fine-tuned with historical investigato

---

### [225] Aligning LLMs with Human Response Distributions via Energy Score Post-Training

**链接**: https://arxiv.org/abs/2612.44975
**作者**: Yu-Shiou Willy Lin, Kaizheng Wang, Yaqi Duan, Garud Iyengar
**来源**: cs.CL cs.AI stat.AP stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experiments. However, these LLM-based digital twins cannot reproduce the variation seen in human responses when the same prompt is repeated; instead their responses are concentrated on a few answers. We propose Energy Score POst-Training (ESPOT) to fine-tune LLMs to match the distribution of human responses to open-ended questions. The energy score balances the fidelity to human responses with diversity of responses so that LLM responses don't collapse into a narrow range. Moreover, the energy score uses only human reviews and LLM-generated samples and requires neither density estimation nor a separately trained reward model. By aligning subsets of responses (e.g. rating vs review) separately, ESPOT allows plentiful incomplete records to be used together with scarce complete responses to fine-tune the LLM response. To demonstrate its effectiv

---

### [226] Feedback Bench: Ranking Products by What Their Users Say in Public

**链接**: https://arxiv.org/abs/2612.43166
**作者**: Vivek Kaushal (Enterpret)
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Controlled tests and short expert reviews record little of what it is like to pay for a product and depend on it for months, and solicited ratings reach only the users who are asked. Users write about that in public, week after week. We present Feedback Bench, a method that ranks the products of a category from organic public feedback, and its first application: AI products, where controlled benchmarks dominate evaluation. The build reported here covers 16 weeks and holds 1.81 million post-product pairs about 15 coding agents and 13 personal agents from Reddit, X, YouTube, app stores and review sites. A large language model labels each post against a codebook of product mechanisms induced from the category's own posts; a second pass lets only stances from the author's own use count as ratings. The unit of analysis is the user-week. Each product gets two measures: popularity, the log share of recency-weighted distinct accounts that discuss it, and customer love, a shrunk log-odds lift o

---

### [227] Understanding and Improving the Reliability of Completion Claims in Agentic Program Repair

**链接**: https://arxiv.org/abs/2612.44815
**作者**: Xikai Yan, Chenxi Lin, Xiaolin Sun, Dong Sun, YanJun Ma, Jiawei He
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based coding agents are increasingly deployed for repository-level program repair, and developers act on their completion claims to decide whether to review a patch, schedule another attempt, or close the issue. However, a passing patch and a trustworthy completion claim are different outcomes: agents can report success after nearly every attempt, and evaluations that score only patch acceptance cannot reveal how much a success claim tells a developer. To address this limitation, we propose an evidence-carrying evaluation framework that treats each delivery as a patch paired with a claim and explicitly separates the reporting decision from patch generation and from the evidence supporting each recorded outcome. Holding submitted patches fixed, we replay reporting policies on 1,296 archived assignments, screen direct repairs with new issue-specific behavioral checks that the agents unseen, and audit patch and execution identity behind every label, thereby isolating what a check filt

---

### [228] Label-Efficient Semantic Annotation of Driving Behavior

**链接**: https://arxiv.org/abs/2612.44468
**作者**: Osho Osho, Suchetana Chakraborty
**来源**: cs.LG cs.IR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Annotating driving behavior in naturalistic settings is critical for road safety and driver monitoring systems, yet it is constrained by the scarcity of labeled data and the cost of manual annotation. Driving data record high-frequency, multivariate sensor streams rich in behavioral information, but turning them into interpretable labels requires expert annotation that does not scale. We introduce AutoLabel, a knowledge-guided framework that annotates driving behavior directly from raw sensor data without instance-level labels; human input is limited to a predefined behavior taxonomy and a small set of expert rules, specified once. AutoLabel formulates behavior discovery as a single objective over representations, clusters, and their temporal coherence. Semantic grounding is then performed by a large language model that reasons comparatively over interpretable descriptors under the expert rules, assigning each discovered behavior a label with an agreement-based confidence. On three rea

---

### [229] EffConf: Efficient Confidence Calibration for Large Language Models

**链接**: https://arxiv.org/abs/2612.43378
**作者**: Zihan Zhu, Qiongkai Xu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enabling large language models (LLMs) to accurately express confidence in their answers is essential for reliable decision-making, yet current LLMs often verbalize high confidence in incorrect answers. Confidence calibration aims to address this mismatch, but a practical calibrator should also be (1) efficient, adding negligible cost to every query, and (2) broadly applicable to both white-box and black-box LLMs, since many of the most capable models are accessible only through APIs. Existing calibration methods do not jointly satisfy these properties: they either probe or fine-tune the LLM, which requires white-box access, or rely on multiple inference passes per query. We propose EffConf, an efficient calibration framework that leverages signals extracted when the LLM generates its verbalized confidence token: the confidence logit vector or hidden state for white-box LLMs, and the confidence log-probability vector returned by APIs for black-box LLMs. These signals come from standard 

---

### [230] Adaptive Diversity-Based Allocation for Reasoning

**链接**: https://arxiv.org/abs/2612.43063
**作者**: Aniket Anil Wagde, Aadirupa Saha, Branislav Kveton
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chain of thought reasoning (CoT) and multi-chain reasoning (MCR) are advanced prompting techniques where the LLM responds conditioned on reasoning paths. More reasoning paths increase the quality of responses but also increase the computational cost, due to both generating and utilizing them. In this work, we study the problem of adaptive diversity-based allocation for reasoning. The objective is to adaptively allocate reasoning paths to prompts proportionally to the diversity of reasoning for that prompt. One challenge is that the diversity is unknown in advance. Another challenge is that while many diversity metrics for text exist, it is unclear how to adaptively optimize them. We address both challenges by making a connection to the multi-armed bandit literature and devising an adaptive solution based on Neyman allocation applied to reasoning embeddings. We evaluate our approach on $10$ reasoning problems and $2$ large language models, and show that our adaptive diversity-based allo

---

### [231] InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory

**链接**: https://arxiv.org/abs/2612.44183
**作者**: Suozhao Ji, Baodong Wu, Yuxuan Wu, Zehao Wang, Lei Xia, Zhenhua Zhu 等 (9 人)
**来源**: cs.AI cs.CL cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents increasingly work with screenshots, photos and documents, so long-term memory must carry visual evidence: images seen once, weeks earlier, that a later question depends on. Delivering the right evidence is the bottleneck. A fixed evidence budget can fill with near-duplicate frames of the right session before the image a question names is reached, and a delivered image may be too small for the asked detail to be read. We present InfiniSense, a long-term multimodal memory that treats stored images as addressable evidence. Its delivery is calibrated: retrieval keys index images without being delivered, each image is charged 1,024 tokens, and two of the twelve image slots are reserved for reranked session images. During evidence assembly, two subagents act as pointers: a Locator resolves each item a question names to at most one stored image and appends the ones not yet delivered, and a Zoomer boxes the region that holds the needed detail, to which the system appends an enlarged

---

### [232] Gibberish Detector: High-Accuracy Text Classification Model

**链接**: https://arxiv.org/abs/2612.44778
**作者**: Madhur Jindal
**来源**: cs.CL cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Before the generative AI era, Gibberish Detector was built to keep gibberish out of conversational chatbots. Its use has since grown far beyond anything it was built for. Meant to check what people type, this small classifier has over 12 million downloads and today judges what language models write. In red teaming, it steers attacking models towards readable prompts; in machine unlearning, it measures fluency after models are made to forget, often without being named. Neither role was expected. It has also become a standard: the default model of LLM Guard's Gibberish scanner, the only model of Guardrails AI's gibberish validator and the classifier behind OpenUnlearning's optional fluency metric. Yet conflicting rules can turn identical predictions into different scores or guardrail decisions. Re-scoring 90 public unlearning runs shows that how fluency is scored can change which of two methods scores higher. Naming the classifier is not enough. This paper traces it through 61 scholarly 

---

### [233] InkPulse: From Situated Observations to Scalable Analysis of Human-AI Co-writing

**链接**: https://arxiv.org/abs/2612.42395
**作者**: Ruizi Wang, Yuxin Chen, Peilin Li, Qian Yang, Qianwen Wang
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Effective human-AI collaborative writing depends not only on AI design choices but also on the interaction strategies people employ. However, studying these interactions at scale is difficult. Qualitative analysis preserves context but is labor-intensive, while automatic analyses obscure fine-grained patterns. We present InkPulse, a visual analytics system that helps analysts turn situated observations of individual writing sessions into inspectable, revisable, and reusable pattern specifications. Specifically, analysts identify a promising fine-grained pattern in the visualization of human-AI interactions, explain its significance in natural language, and iteratively refine its specification to retrieve similar patterns across sessions and datasets. Retrieved results can then reveal the relationship between co-writing outcomes and particular fine-grained patterns. Across 15 case-derived patterns, InkPulse shows higher retrieval precision than LLM-only pattern search. Case studies and 

---

### [234] CalIF: Semantic Steering for Prompt Injection Security with Probabilistic Guarantees

**链接**: https://arxiv.org/abs/2612.43636
**作者**: Zedian Shao, Jehad Hussein, Teodora Baluta
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When following user instructions, large language models (LLMs) often process data from untrusted sources. Such data may contain attacker-injected instructions that manipulate LLMs into following only the attacker's instructions.This threat, known as indirect prompt injection, is among the top security vulnerabilities for LLMs. Most existing defenses aim to distinguish injected instructions from benign data, but often struggle to generalize to unseen attacks or become overly restrictive with degraded utility on clean prompts. In this paper, we instead estimate how far the LLM deviates from following the user's instruction at each generation step. To this end, we reconstruct the semantics of the instruction the LLM is currently following from its internals. Specifically, we learn a mapping from the LLM's internal states to a low-dimensional semantic space of instructions. We then measure the distance between the reconstruction and the representation of the user's instruction. Our defense

---

### [235] Lightweight Detection of AI-Generated Text Across Domains: A Comparative Study of TF-IDF and Sentence Embedding Classifiers on the HC3 Benchmark

**链接**: https://arxiv.org/abs/2612.42461
**作者**: Kriti Faujdar, Spurthi Tallam and Smit Kadvani
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most detectors of text written by large language models (LLMs) use fine-tuned transformers or score text with a large language model, which needs a graphics processing unit (GPU). This paper compares five classifiers that run on a central processing unit (CPU): TF-IDF features with Logistic Regression, a Support Vector Machine (SVM), or XGBoost, and sentence embeddings with Logistic Regression or XGBoost. They are tested on five domains of the Human ChatGPT Comparison Corpus (HC3), with data split by question and forum templates removed from human Medicine answers. In-domain, TF-IDF+SVM has the highest mean F1-score (0.979 +/- 0.001 over five splits). When the test domain differs from the training domain, mean F1 of the TF-IDF models drops to 0.72 to 0.77, while mean AUC-ROC stays at 0.89 to 0.90. Re-tuning only the decision threshold on 20 labelled target-domain answers recovers 38% to 49% of the F1 gap, or 27% to 36% when the imbalanced Open QA test set is left out. Tuning the embedd

---

### [236] LLMs and Formal Grammar

**链接**: https://arxiv.org/abs/2612.42512
**作者**: Daisuke Bekki
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Do large language models (LLMs) genuinely understand language, or are they merely stochastic parrots? We take the position that this is a false dichotomy. Externally, the token-generation process of an LLM is faithfully described as a finite automaton; internally, we argue, the Transformer is best understood as implementing a bounded parser for context-free grammars (CFGs). We defend this position by drawing together four methodologically independent lines of evidence: complexity-theoretic bounds on Transformers with and without Chain-of-Thought, formal learning theory for CFGs and multiple CFGs, a mechanistic account of CFG parsing via Rotary Position Embedding, and behavioral results---although not conclusive---on the limited generalization of Transformers to MCFG-recognizable languages. We then sketch the research program that the hypothesis defines: each aspect on which it is deliberately silent---the semantic and pragmatic computation that would accompany such parsing, the empiric

---

### [237] PsyLib: A Formalized Library of Verifiable Psychological Findings for Large Language Models

**链接**: https://arxiv.org/abs/2612.44179
**作者**: Xianjun Sam Zheng, Shijie Peng, Liang Luo
**来源**: cs.HC cs.CL cs.DL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) talk fluently about psychology but seldom show which study supports a claim, whom it tested, or how large the effect was. We contribute a method for turning published articles into verifiable psychological findings, and PsyLib, a library built with it. LLMs record each finding as a card stating who was studied, what they did, what resulted, and what the authors claimed, with supporting passages copied from the article. Programs check passages and numbers against the full text, and the proof assistant Lean checks that the numbers are consistent. From 30,000 articles, the method produced 59,019 cards that passed the number checks. The checks caught nearly all altered passages and miscopied numbers, but not real numbers in the wrong place. Of the effect sizes AI found, 73% agreed with six published meta-analyses, close to the 74% reported for human recoders of other meta-analyses. With PsyLib, an LLM answered 200 questions more accurately than alone or with fu

---

### [238] Vibe-LCAO-DFT: Fast GPU hybrid DFT for metal-containing devices at thousand-atom scale, written by an AI agent

**链接**: https://arxiv.org/abs/2612.44744
**作者**: Atsushi Takigawa, Akihide Hayashi, Iori Kurata
**来源**: cond-mat.mtrl-sci cs.LG physics.comp-ph
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting metal-containing interfaces, such as high-$k$/metal-gate (HKMG) stacks, accurately requires HSE06 calculations at the scale of $\sim 10^3$ atoms. For this, the density matrix must be obtained at a lower cost than diagonalization (which grows as the cube of the number of atoms) by a method that also works for metals, and the HSE06 exchange matrix must be built with linear scaling. Using an agent based on a large language model, and without any human reading the code, we developed Vibe-LCAO-DFT, a density-functional-theory code based on a linear combination of atomic orbitals (LCAO), which satisfies these three conditions, from scratch in C++ and CUDA in about five weeks. It combines existing, well-established methods: the exchange matrix is obtained as the solution of local Poisson equations for each pair of orbitals, the density matrix is obtained by the pole expansion and selected inversion (PEXSI) method, and the calculation runs on GPUs. As one verification of the agent-g

---

### [239] Beyond Fraud Detection: Understanding Older Adult Financial Abuse and Consequences through Consumer Complaint Narratives

**链接**: https://arxiv.org/abs/2612.42340
**作者**: Protik Dey, Abhinaya Sai Tanmai Guduru, Tousif Ahmed, and Taslima Akter
**来源**: cs.HC cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Older adult financial abuse is a pervasive yet underexplored problem shaped not only by fraud, but also by social relationships, institutional procedures, and digital financial systems. We analyze complaint narratives submitted to the U.S. Consumer Financial Protection Bureau (CFPB) to examine how financial abuse involving older adults is reported and experienced. Using an LLM-assisted curation pipeline followed by human validation, we identified 3,832 relevant complaints and qualitatively analyzed 1,500. Our analysis develops a complaint-based taxonomy spanning delegated financial authority, public benefits, late-life needs, account disruptions, debt and lending exploitation, and fraud. Across these categories, institutional barriers, digital-first service models, fragile delegated access, and information asymmetries often enabled, compounded, or prolonged abuse. We show how older adult financial abuse emerges through interactions among social, technological, and institutional systems

---

### [240] Multi-Level Ensemble Learning with Large Language Models for Systematic Literature Screening in Non-Alcoholic Fatty Liver Disease: A Bagging and Meta-Learning Framework

**链接**: https://arxiv.org/abs/2612.41563
**作者**: Elmira Ahmadinedamani, Zhuqi Miao, Abdulaziz Ahmed, Ahmed Qasem, Jason T. Cheng, Jivan Lamichhane 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Background: Systematic literature screening is labor-intensive. Although large language models (LLMs) show potential for automating screening, ensemble strategies across multiple prompts and LLMs remain underexplored. Objective: To develop and evaluate a meta-learning- and bagging-enhanced LLM ensemble (MLBE-LLM) framework for literature screening using non-alcoholic fatty liver disease (NAFLD) as a case study. Materials and Methods: A benchmark of 999 records was constructed from a systematic review of serum ferritin and NAFLD, with 20 few-shot examples and 979 evaluation records. Four local LLMs were evaluated using self-verification and multi-prompt bagging. The framework incorporated hierarchical multi-LLM aggregation and eight meta-learning classifiers trained on 32 bag-level predictions and evaluated using nested cross-validation. Results: Multi-prompt bagging improved precision, specificity, F1-score, and F2-score across all LLMs, reducing workload by 68.9-77.5%. Multi-LLM aggre

---

### [241] QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement

**链接**: https://arxiv.org/abs/2612.44536
**作者**: Yang Wei, Haoyu Huang, Yisen Gao, Jiaxin Bai and Yangqiu Song
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance. Source-checking refiners do little for downstream use, while those that target downstream use depend on external queries, which are scarce, cover only part of the KB, and are seldom written to expose its defects. We study knowledge self-improvement, where a deployed KB improves using only itself and its corpus, and present QCover, which refines a KB with synthesized queries. QCover has three components: (1) a coverage-guaranteed partition that exploits the near-tree structure of LLM-extracted KBs to divide a KB into regions that fit one LLM call, with a two-sided bound on their coverage, (2) defect-oriented query synthesis that targets possibly missing or incorrect facts in each region, an

---

### [242] Agentic Glossing with Intuition and Lookup at the Field Matters 2027 Shared Task

**链接**: https://arxiv.org/abs/2612.43975
**作者**: Morris Alper, Samopriya Basu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To produce interlinear glossed text, a standard format in language documentation, linguists typically use both intuition for the language and lookups in existing documentation. Automatic glossing models, however, mostly rely on only one of these two sources of information. For the Field Matters 2027 shared task, we built an open-weight LLM agent that does both through tool use: it searches the training corpus with string matching and learned retrieval (lookup), and calls a fine-tuned sequence-to-sequence glosser (intuition). On the main track it reaches a test morpheme error rate of .201, third of twelve teams, and makes fewer errors than the sequence-to-sequence glosser alone on all five languages. For the other tracks, whose languages mostly lack training data, we use a single-prompt RAG system. Our analysis shows that corpus search mainly improves stem glosses while the fine-tuned sequence-to-sequence model improves grammatical labels. A linguist's analysis also shows that some gold

---

### [243] BIRD: On-Policy Reasoning Distillation for Efficient Embodied AI

**链接**: https://arxiv.org/abs/2612.42716
**作者**: Alessandro Sestini, Florian Fuchs Joakim Bergdahl, Amir Baghi, Jean-Philippe Barrette-LaPierre, Linus Gissl\'en
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have demonstrated strong reasoning capabilities that raise hopes for their use for embodied AI. However, their computational cost limits real-time, on-device deployment. Smaller models provide efficiency but fall short on reasoning-intensive tasks. We propose Behavioral Inference and Reasoning Distillation (BIRD), an on-policy online distillation framework that transfers reasoning from LLM teachers to efficient small language-action models. BIRD introduces a dual-head architecture comprising a non-autoregressive action head and an autoregressive reasoning head, jointly optimized through DAgger-style supervision. By distilling both action distributions and reasoning traces from the teacher and using the reasoning loss as a regularizer, we show that BIRD improves the decision-making ability of the single action head, enabling fast, single-step inference at test time. To improve robustness and generalization, we incorporate automatic task and prompt generation

---

### [244] Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone

**链接**: https://arxiv.org/abs/2612.43997
**作者**: Ahmed Bahloul, Sikuan Yan, Yilun Liu, Zhengxi Lu, Yuqicheng Zhu, Boliang Liu 等 (10 人)
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory is becoming a core capability of LLM agents: it enables LLM agents to record and recall past events and conversation details across many sessions that may span days, months, or years. Training models to manage such memory well remains a central challenge. Existing methods train with downstream question-answer (QA) pairs, which are typically annotated by humans or generated by a stronger teacher model, making them costly to scale. We introduce Memory Self-Play (MemSP), which instead trains a self-evolving memory agent from raw multi-session conversations alone. To learn from raw conversations, one language model plays three roles: the writer manages a token-budgeted memory, the proposer reads the conversation and poses questions about it, and the solver answers these questions using only the memory curated by the writer. The three roles are trained jointly with reinforcement learning and rewarded by their effect on one another, so they co-evolve and push the agent's own frontier 

---

### [245] NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?

**链接**: https://arxiv.org/abs/2612.44300
**作者**: Minki Hong
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings. We test a falsifiable proposition: numeric state convergence during multi-agent simulation is neither a sufficient proxy for interpersonal adaptation nor a guarantee that exported public transcripts improve a downstream learner over episodic memory alone. We introduce NormGenesis-Evo, an auditable longitudinal generation framework pairing an evidence-linked API engine with a 126-world multilingual GPU experiment (English, Chinese, Korean; Qwen3.5-4B and OLMo 3 7B) across five paired controls (full, memory-only, static, shuffled other-agent history, and no interaction). Auditing state trajectories, behavioral probes, 16 LoRA adapters, 28 order-swapped LLM-judge contrasts (1,152 predictions), and blinded 2x2 evaluation establishes four findings. First, internal acceptance rises from 0.375 to 0.698 (Qwen) and 0.901 (OLMo) in full worlds, yet rises comparably 

---

### [246] Programmatic Reasoning with Structural Schema: A Unified Framework for Multi-Table Inference

**链接**: https://arxiv.org/abs/2612.44086
**作者**: Jialin Chen, Brandon A. Mayer, Mikhail Galkin, Sami Abu-El-Haija, Rex Ying, Bryan Perozzi
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown strong performance in single-table reasoning but struggle to generalize to multi-table scenarios due to schema heterogeneity, long input contexts, and the lack of structural awareness. We introduce StrucTab-R1, a schema-centric reasoning framework that decouples relational reasoning from raw data exposure. Our approach encodes relational databases as heterogeneous schema graphs, where tables, columns, and foreign-key constraints form distinct node and edge types, and employs a heterogeneous graph encoder with question-conditioned cross-attention pooling to distill compact, semantically grounded schema tokens. Rather than serializing table rows into the context, the LLM plans over the schema representation and emits a Chain-of-Execution: an executable reasoning trace that first identifies the relevant schema subgraph and then performs a sequence of composable tool-function calls (e.g., filter, join, aggregate). These calls are executed externally,

---

### [247] Do News-Derived Sentiment Signals Improve Bitcoin Price Forecasting? Evidence from Large Language Models

**链接**: https://arxiv.org/abs/2612.42882
**作者**: Maryam Fakhari and Mehran Safayani
**来源**: cs.LG cs.AI cs.CE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cryptocurrency forecasting studies increasingly incorporate sentiment information, assuming that textual signals improve predictive performance. However, the independent predictive value of news-derived sentiment remains insufficiently understood. This study examines the predictive utility and limitations of LLM-derived news sentiment for Bitcoin price forecasting. We construct a large-scale cryptocurrency news corpus and use two independent large language models (LLMs), DeepSeek-R1 and a quantized LLaMA 3 8B Instruct model, to generate structured sentiment representations capturing directional impact, expected timeframe, and impact intensity. These representations support qualitative analysis, quantitative classification, source-level reliability assessment, and forecasting experiments. Processed datasets and implementation code are publicly released to support reproducibility. Results show weak predictive utility for short-term Bitcoin price direction. Across 1- to 24-hour horizons, 

---

### [248] Transition Affinity: A Unified Notion of Geometry for LLMs and Text Corpora

**链接**: https://arxiv.org/abs/2612.43441
**作者**: Maxime Meyer, Zongmin Li, Yannis Montreuil, Caroline Chaux, Vincent Y. F. Tan
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Transformer next-token predictions induce an argmax partition of the embedding space, where each cell consists of representations for which a given vocabulary token has maximal logit. We first argue that this representation is a useful way to interpret a transformer. We then show that the geometry of this partition is governed by a simple phenomenon: the size of the contact region between two cells is highly correlated to the probability of the two corresponding tokens following one another. This yields a common geometric representation, allowing us to compute correlations between two LLMs, two corpora, or an LLM and a corpus. Finally we conduct experiments on distillation detection to confirm the validity of the correlation metric, which we call transition affinity, and to highlight potential future applications.

---

### [249] Cost or Coverage: Agent Orchestration under Access Scopes

**链接**: https://arxiv.org/abs/2612.43082
**作者**: Ziruo Zhao, Zining Zhu
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM-based multi-agent systems grow more complex, orchestration increasingly requires coordinating specialized agents while controlling resource use. When agents have overlapping access to information sources and different engagement costs, this becomes a joint inference-and-allocation problem: the orchestrator must infer which sources contain the required evidence and select a low-cost agent set that covers them. Whether current LLMs can coordinate these decisions remains unclear. To quantify the orchestrators' coordination capabilities, we compile a benchmark containing 178 two-source queries, a fixed team of eight access-scoped agents, two retrieval-grounded engagement-cost schemes, and oracle retrieval that isolates orchestration from retriever error. Across eight model configurations, first-attempt behavior separates into narrow commitment, which limits cost but frequently misses required sources, and broad hedging, which achieves higher coverage through substantial over-engagem

---

### [250] AraGuard: Culturally-Aware Arabic Safety Alignment Dataset and Guard Model

**链接**: https://arxiv.org/abs/2612.43401
**作者**: Harethah Abu Shairah, Shahad Alghannam, Lama Alsaif, Zaid Alyafeai, Bernard Ghanem, Omar Knio 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM based Guard Models are increasingly becoming a standard component for content moderation and text safety classification. As the adoption and deployment of LLMs continue to grow, the importance of robust guard models also increases. However, support for the Arabic language remains limited, both in terms of safety-oriented datasets and guard models. To address this gap, we release an open-weight bilingual (Arabic-English) guard model built on Gemma-4-E4B. To facilitate the training of such models, we also introduce the first large-scale Arabic-focused, dialect-covering safety training dataset, consisting of over 180,000 categorical harmful prompt and refusal-response pairs. The dataset covers Modern Standard Arabic (MSA) as well as multiple widely used Arabic dialects. The dataset is generated using uncensored and jailbroken models and follows the MLCommons AI safety taxonomy. Furthermore, we extend our models by training them on an expanded set of harm categories and training exampl

---

### [251] Inheriting Generalizable Knowledge from LLMs to Diverse Vertical Tasks

**链接**: https://arxiv.org/abs/2612.42686
**作者**: Chang Liu, Boyu Shi, Xu Yang, Qiufeng Wang, Xin Geng
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have demonstrated remarkable generalization across diverse tasks, suggesting the existence of task-agnostic, generalizable knowledge encoded within them. However, how to systematically extract and evaluate this knowledge remains unexplored. In this work, we innovatively propose MASA (Matrix-level Alignment and Scalable Adaptation), a unified framework for extracting and transferring generalizable knowledge from LLMs. MASA first introduces a lightweight set of square matrices trained with a dual alignment strategy, combining output alignment and spectral alignment, to capture the generalizable knowledge encoded in the Feed-Forward Network (FFN) of LLM. It then employs scalable adaptation to flexibly reshape these matrices to match the parameter dimensions of lightweight dense models of various sizes, enabling direct initialization of their FFN layers. To evaluate the inherited knowledge, we measure the downstream performance of lightweight models initialized

---

### [252] Theory-Guided Encoding with Large Language Models for Fake Review Detection

**链接**: https://arxiv.org/abs/2612.43753
**作者**: Shiduo Wang, Lizheng Wang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained text encoders (e.g., BERT, RoBERTa) capture contextual information but often leave links to theoretically meaningful deception cues implicit. Large language models (LLMs) can make these links explicit, yet hallucinations and stochastic generation may introduce unsupported information and inconsistent coding. To address these challenges, we develop a theory-guided dual-encoding framework that integrates LLM-based semantic analysis with expert knowledge through two complementary mechanisms: theoretical alignment and verifiability. Drawing on information manipulation theory and interpersonal deception theory, we promote theoretical alignment through explicit construct boundaries, construct-guided reasoning, contrastive few-shot examples, and semantic verification. Verifiability anchors coding decisions to the original review through sentence-level assessment, verbatim evidence extraction, and source checks. The verified records are then transformed into theory-guided summaries 

---

### [253] AHA: Multi-agent Adversarial Hypothesis Audit for AI-Generated Text Detection

**链接**: https://arxiv.org/abs/2612.44501
**作者**: Kailin Huang, Junxi Wu, Bin Chen, Hao Wu, Shu-Tao Xia
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rapid development of large language models (LLMs) has raised widespread concerns about their potential misuse, making reliable discrimination between AI-generated and human-written text a pressing challenge. Existing methods output only a classification label, lacking user-friendly explanations and failing to leverage the reasoning capabilities of LLMs. LLM-as-a-Judge approaches deliver promising results, but they suffer from unstable reasoning and inherent model biases. To address these limitations, we propose the Adversarial Hypothesis Audit (AHA) framework, which formulates AI-generated text detection as a hypothesis audit process. Through a structured audit pipeline comprising the Initial Judge, the Challenger, the Defender, and the Auditor, AHA can uncover and mitigate biases in the initial judgment, achieving robust detection with both reasoning and interpretability. Extensive experiments demonstrate that AHA achieves state-of-the-art performance, with an average relative imp

---

### [254] Easy to Call, Hard to Use Effectively: Learning How and When to Use Visual Tools in Small MLLM Agents

**链接**: https://arxiv.org/abs/2612.44588
**作者**: Jiwan Kim, Kibum Kim, Byung-Kwan Lee, Chanyoung Park
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) trained with reinforcement learning with verifiable rewards on tool-using trajectories (Tool-RLVR) have become agents that call visual tools such as zooming and Python code. Small MLLM agents are in growing demand for on-device applications, but turning small MLLMs into such agents remains difficult, as they struggle to use tools effectively. They fail to turn tool results into correct answers and keep calling tools even when the question does not need them, revealing limitations in how and when to use tools. We show that these two limitations hinder Tool-RLVR from training small MLLMs into effective agents, for two reasons. First, Tool-RLVR penalizes a proper tool-call decision whenever a later stage of the trajectory fails, so small MLLM agents decide not to use tools. Second, it ignores whether the tool was necessary for the question, so the call rate moves as a whole rather than following necessity. To address them, we propose Agentic Necess

---

### [255] LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends

**链接**: https://arxiv.org/abs/2612.45128
**作者**: Grigor Grigoryan and Cesar O. Diaz and Jordi Sanchez-Riera
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teamfights are a central aspect of League of Legends (LoL), governing coordinated engagements between teams and often determining match outcomes. Although Multimodal Large Language Models (MLLMs) have achieved strong performance in general video understanding, they lack the domain-specific knowledge required to model the complex interactions underlying competitive gameplay, limiting their usefulness for tactical esports analysis. We propose LoL-GPT, a framework that injects structured LoL knowledge into MLLMs to enhance their reasoning over gameplay dynamics. The approach is trained in incremental steps: first, the model learns to detect key in-game entities; second, it is aligned with semantic supervision to ground the notion of teamfights using curated textual annotations. Building on this domain adaptation, we perform downstream analysis of detected teamfights, including outcome prediction. Furthermore, we incorporate spatial positional information to identify meaningful formations 

---

### [256] Go-MLLM-Bench: Perception, Decisions, and State Updates in $19\times 19$ Go

**链接**: https://arxiv.org/abs/2612.44651
**作者**: Jiaqing Xie, Ziheng Chi, Shifan Zhao
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal models are increasingly expected to act on what they see, but reading a scene, choosing an action from it and updating it after the action are different skills that one success rate mixes together. We introduce Go-MLLM-Bench, which pairs images, exact board matrices and move histories for 300 positions from distinct games of $19\times 19$ Go. We score board reading and move prediction on these positions and test board updates on separate games. We also release nested training cohorts from disjoint games with board, engine and mixed targets. Across three seeds, joint supervision improves board reconstruction without a consistent gain in move agreement over a token-matched control. On six tracking games, a fine-tuned model reads 65 of 66 images exactly but makes no exact updates in 60 attempts, even with the true previous board and a decoder that enforces valid output. Handing the update to a rule engine, starting from the model's own reading, recovers every state. Models can 

---

### [257] Fundus-R1: Training a Fundus-Reading MLLM on Public Data

**链接**: https://arxiv.org/abs/2604.08322
**作者**: Yuchuan Deng, Qijie Wei, Kaiheng Qian, Jiazhen Liu, Bangxiang Lan, Qingwei Shen 等 (9 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [258] TCAP: Tri-Component Attention Profiling for Unsupervised Backdoor Detection in MLLM Fine-Tuning

**链接**: https://arxiv.org/abs/2601.21692
**作者**: Mingzu Liu, Hao Fang, Runmin Cong
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [259] Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms

**链接**: https://arxiv.org/abs/2612.41901
**作者**: Rongpei Hong, Jian Lang, Fan Zhou
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personalizing general multimodal large language models (MLLMs) into assistants that are familiar with an individual's concepts, preferences, interaction histories, and experiences has emerged as a growing research frontier. However, existing analyses provide partial guidance: the only review on multimodal personalization examines the utilization of user information in individual downstream tasks without investigating assistant-level personalization, text-only reviews overlook multimodal challenges, and general MLLM overviews primarily focus on user-agnostic architectures and capabilities. To bridge this gap, we present a comprehensive analysis organized around three fundamental questions. First, what are the personalization targets of MLLMs? Second, what can personalized MLLMs do? Third, how is MLLM personalization achieved? Therefore, we consolidate fragmented literature and provide a structured foundation for developing the next generation of user-specific multimodal assistants.

---

### [260] Q-Dual: Decoupled Fast-Slow Visual Reinforcement Learning for Image Quality Assessment

**链接**: https://arxiv.org/abs/2612.43271
**作者**: Long Tang, Guoquan Zheng, Jie Hao, Yucheng Zhu, Huiyu Duan, Liang Yuan 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In recent years, blind image quality assessment (BIQA) based on multimodal large language models (MLLMs) has attracted increasing attention. However, existing MLLM-based BIQA paradigms face a trade-off between visual perception and explicit reasoning: forcing explicit reasoning before scoring can induce verbal overshadowing on natural images, whereas direct scoring lacks degradation grounding for out-of-distribution distortions. To address this problem, we propose \textbf{Q-Dual}, a decoupled fast-slow reinforcement learning framework for BIQA. Specifically, a fast pathway directly predicts a holistic quality score, while a slow pathway diagnoses the distortion type and severity, describes the visual evidence, and then gives its own score. The two pathways share the same vision-language backbone but are optimized independently, so that explicit reasoning can strengthen visual perception without interfering with intuitive scoring. Experimental results on five benchmarks show that, by fi

---

### [261] Multimodal large model-guided modular object detection for intelligent recognition of surface defects in concrete structures

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1093968726032937&hl=zh-CN&sa=X&d=18047077937719368003&ei=mWYza8XSJfTWieoPtvSoyQs&scisig=AC6f9ecFWg4bY6iz_ZjabZGT0OXb&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=1&folt=kw-top
**作者**: G Xu, Y Yang, S Wu, Q Yue, X Liu - Computer-Aided Civil and Infrastructure …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> large model ( MLLM )-guided modular defect recognition (MMDR) framework for concrete defect recognition. The MLLM performs global … MLLM -based semantic verification of candidate crack detections is also introduced to reduce false positives

---

### [262] Improving Audio Grounding in Referring Audio-Visual Segmentation via Counterfactual Audio-Text Intervention

**链接**: https://arxiv.org/abs/2612.44220
**作者**: Jun-Chuan Chiew, Ching-Chun Huang, Chien-Yi Wang, Yi-Hsuan Tsai, Wei-Chen Chiu
**来源**: cs.CV cs.AI cs.LG cs.SD
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Referring Audio-Visual Segmentation (Ref-AVS) aims to segment object described by natural-language expressions in audio-visual scenes. A central challenge is audio grounding: even when expressions require acoustic evidence (e.g., the loudest sounding object), models may ignore audio by simply exploiting spurious visual-text correlations. To mitigate shortcut learning in Ref-AVS, we propose CATI, a data-centric counterfactual augmentation pipeline that re-pairs acoustic states with matched expressions via Counterfactual Audio-Text Intervention with three functional stages: isolating sound sources, intervening on acoustic attributes (e.g., volume), and recombining them with matched expressions to form counterfactual training samples. This process is designed to reduce reliance on spurious visual-text shortcuts by generating intervention-inspired training samples. To learn from the intervened data without sacrificing performance on standard tasks, we propose MISA, an audio-video MLLM-base

---

### [263] Unlocking What MLLMs Already See for Hallucination Mitigation

**链接**: https://arxiv.org/abs/2612.42597
**作者**: Yifeng Yang, Jubo Feng, Zhaoyu Zeng, Xinbing Wang, Nanyang Ye
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hallucinations remain a critical challenge for Multimodal Large Language Models (MLLMs), which often generate statements inconsistent with the input image. In this work, we uncover a generation-verification gap: although an MLLM may hallucinate during generation, it can often recognize these hallucinations when its output is decomposed into atomic claims and each claim is independently verified against the image. Building on this observation, we propose a self-supervised framework called SVG-OPD (Self-Verification Guided On-Policy Distillation), which turns this self-verification capability into more reliable generation behavior. SVG-OPD first elicits complementary fact-oriented and probing responses, decomposes them into atomic claims, and self-verifies each claim to identify hallucinated and non-hallucinated content. These verified claims are then provided as privileged information to a frozen teacher, whose token-level distributions supervise student-generated trajectories through o

---

### [264] A Hierarchical Dual-System Vision-Language-Action Framework for Classroom Science Experiment Automation

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11839412/&hl=zh-CN&sa=X&d=16277280261277332820&ei=mWYza8XSJfTWieoPtvSoyQs&scisig=AC6f9ees4kLoAAdBUMcN9J8f_cqF&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=2&folt=kw-top
**作者**: S Yuan, T Zhang, B He, X Dong - … Conference on Intelligent Education and Intelligent …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> The Monitor is implemented using an MLLM and operates in three stages: 1) Experiment-type identification: The MLLM first analyzes the … 2) Structured-state parsing: Task-specific prompts guide the MLLM to extract physical variables relevant

---

### [265] NeuroTTT: Bridging Pretraining-Downstream Task Misalignment in EEG Foundation Models

**链接**: https://arxiv.org/abs/2509.26301
**作者**: Suli Wang, Yiqun Duan, Yangshen Deng, Zhenghua Bao, Jinzhao Zhou, Xinyu Zhan 等 (9 人)
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [266] Beyond Scaling: How Architecture, Training Dynamics, and Readout Shape EEG Foundation Models

**链接**: https://arxiv.org/abs/2612.42653
**作者**: Jeet Bandhu Lahiri, Durga Sankari S, Sandeep Singh, Siddharth Panwar
**来源**: cs.LG cs.AI
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models for electroencephalography (EEG) are growing quickly, yet it is still unclear which parts of their design make them useful. One model is expected to recognize sleep, detect seizures and decode movement, and these tasks depend on different properties of the signal: the state of the brain, the timing of brief events and location on the scalp. We followed these three kinds of information from the recording to the final decision, changing one design choice at a time across prediction targets, architectures, scale, optimizers, training schedules and readouts. The choices proved to be closely linked. The target decides what an encoder learns, scale helps once training is long enough to use it, and the readout decides how much of what was learned reaches the classifier. These findings led to Chiku, a family of compact encoders. We compared Chiku with three frontier EEG foundation models, AXON, PRATIBHA-2 and the released version of Meta's Universal Brain Model. With about a 

---

### [267] Session Identity Is Not Longitudinal Identity: Auditing and Calibrating EEG Foundation Models Across Years

**链接**: https://arxiv.org/abs/2612.43278
**作者**: Nishant Bhargava
**来源**: cs.LG eess.SP q-bio.NC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Frozen EEG foundation models can identify people almost perfectly when the gallery and probe come from the same recording, and this is often read as evidence of a stable personal signature. Windows from one recording, however, also share cap placement, electrode impedance, and session state. We test four foundation models (UBM, LaBraM, CBraMod, and REVE) on 307 adults from three public datasets who were recorded again one month to five years later. For UBM, the equal error rate rises from 0.3% within a recording to 12.2% after five years. Removing 20 directions of same-day variation, estimated from other people, lowers it to 5.8%, and averaging the scores with those of classical phase coherency lowers it to 3.7%. Six of eight hypotheses fixed in advance were confirmed on the third dataset. The models also share a before-versus-after direction: fitted in one laboratory, it orders the start and end of a session in 29 new people from another laboratory with 85.8% accuracy (chance 50%). Ac

---

### [268] Online 2D EEG Cursor Control via Sequential Wrist Motor Imagery: A Discrete-to-Continuous Approach

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11868076.pdf&hl=zh-CN&sa=X&d=15104500378697727194&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9efZUV3dzSyvt7Xz_bAiTrmF&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: A Faghfouri, V Shalchyan - IEEE Access, 2026
**匹配关键词**: EEG, Motor Imagery
**相关性评分**: 7.0
**数据来源**: Google Scholar

**摘要**:

> Continuous control remains a major challenge for non-invasive motor imagery )MI(-based brain computer interfaces (BCIs), particularly when continuous movement kinematics must be reconstructed directly from noisy scalp EEG . This study

---

### [269] Evaluating Large-Scale EEG Foundation Models: UBM, MIND-EEG, OmniEEG, and DenoLEM on the EEG-FM-Compass Benchmark

**链接**: https://arxiv.org/abs/2612.20103
**作者**: Dingkun Liu, Zhu Chen, Zelong Yu, Yuheng Chen, Qifeng Li, Yaozhi Wen 等 (8 人)
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [270] EEG-Council: Knowledge-Constrained and Audited Multi-Agent Systems for Trustworthy EEG Analysis

**链接**: https://arxiv.org/abs/2612.42760
**作者**: Wenjun Ma, Changde Du, Dinggang Shen, Huiguang He
**来源**: cs.AI
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG analysis has long relied on manual feature and model selection, while pretraining-based routes demand large-scale data and compute. We present EEG-Council, an end-to-end, traceable, low-cost agent team for EEG analysis: it writes human knowledge as testable rules and a candidate space, completes the full pipeline from data reading and preprocessing to analysis under frozen preprocessing and splits, audits every run with two in-loop and one release-time audit, and supports automatic approval by an authorized agent or approval by a human. On nine EEG datasets, EEG-Council performs no representation pretraining and relies on lightweight models with 382-3,992 parameters (or tens of thousands to about a hundred thousand tree nodes) on a single CPU. It ranks first or near the top on most tasks and is broadly comparable to large-scale pretrained foundation models, while gaps remain on rare events, cross-subject transfer, and tasks with strong patient heterogeneity. Each run records its ru

---

### [271] EMBER: Benchmarking EEG-to-Multimodal Retrieval and Reconstruction

**链接**: https://arxiv.org/abs/2612.43585
**作者**: Yingfan Wu, Zijie Yuan, Zhihong Jiang, Jiaxin Qi, Fuli Feng, Xinting Hu
**来源**: cs.LG cs.CV
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG-to-multimodal decoding aims to retrieve or reconstruct images, videos, and text from electroencephalography (EEG) signals. However, the transferability of pretrained EEG representations to these tasks remains unclear, while inconsistent evaluation protocols and strong generative priors complicate comparisons. We introduce EMBER, a unified benchmark covering six retrieval and reconstruction tasks across image, video, and text over 11 datasets and 468 hours of EEG recordings. EMBER evaluates 16 task-specific architectures and three EEG foundation models under standardized task splits and shared evaluation protocols. Retrieval uses a common alignment and ranking framework. Reconstruction pairs original system evaluations with unified pipelines that compare EEG encoders using a shared linear adapter and frozen generators, complemented by Gaussian-noise and input-independent dummy controls. Together, EMBER provides a standardized framework for characterizing pretrained and task-specific

---

### [272] A Sliced-Wasserstein Framework on Correlation Matrices for EEG Decoding

**链接**: https://arxiv.org/abs/2606.06104
**作者**: Chen Hu, Rui Wang, Jiale Zhou, Jingjun Yi, Shaocheng Jin, Yidong Song 等 (7 人)
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [273] EAPF-Net: EEG -anchored physiological fusion with feature-wise modulation for driver-state recognition across manual and automated driving

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0968090X26007230&hl=zh-CN&sa=X&d=13716624967869379994&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9ee7yixXyYaB85vG3XOO4uaU&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: Z Dong, G Qi, ST Zheng, R Jiang, W Guan, Z He - Transportation Research Part C … 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We investigate four-state recognition from electroencephalography ( EEG ), electrocardiography (ECG), and electromyography (EMG) … We introduce EAPF-Net, an EEG -Anchored Physiological Fusion Network. Its MST-GAD backbone converts

---

### [274] Tailrace: Severity-Conditioned Heavy-Tailed Flow Matching for Probabilistic Forecasting of Extreme Troughs in Sleep EEG

**链接**: https://arxiv.org/abs/2612.45194
**作者**: Jayabrata Bhaduri, Emre Yusuf, Soham Santra
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative forecasters for rare events are often given extra structure, such as a topological description of the event, on the assumption that structure helps where data are scarce. We describe Tailrace, a probabilistic forecaster that omits this structure. It draws the severity of the coming extreme from a regression with a generalised Pareto tail, rescales the signal by that severity, and generates the path by conditional flow matching from Student-t noise. It is the topology-aware forecaster PHINN-2 with its persistent-homology skeleton removed, and it entered a pre-registered study of sleep electroencephalography (EEG) as an ablation. On 38,314 one-second forecasts from 131 participants in six datasets not used for tuning, the registered hypothesis that the skeleton lowers the tail score was not supported: the full model scored 1.4% worse than Tailrace (95% interval 1.0% to 1.8%), with the same sign in all six datasets. In exploratory comparisons, Tailrace had a lower-tail score 5.

---

### [275] Reference-Conditioned Evaluation of Incremental EEG Utility in Music Emotion Recognition: A Paired Scalp and Ear- EEG Study

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2079-9292/16/1/104&hl=zh-CN&sa=X&d=11395316770319178535&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9edexiMgTPZiDC95Ua8LUUvH&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: H Park, H Lee, BJ Lee, D Shin - Electronics, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG to a reference that already contains every other eligible source; a contrast in which EEG and audio are added together is a multimodal gain and not evidence about the EEG … C is 32 for scalp EEG and 21 for cEEGrid; k, kernel size; d, dilation

---

### [276] Semantic Representations Across Imagery Conditions in EEG Decoding

**链接**: https://arxiv.org/abs/2612.21583
**作者**: Eunyeong Ko, Ha-Na Jo, Jung-Sun Lee
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [277] FreqGen: Online Continual EEG Decoding with Frequency Guided Generative Replay

**链接**: https://arxiv.org/abs/2612.43729
**作者**: Rahma Aroua, Leila Ben Othman, Zhongling Ji, Tiehang Duan
**来源**: eess.SP cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Brain computer interfaces based on motor-imagery EEG decoding require models to adapt continuously to new subjects without forgetting prior knowledge. Existing replay-based methods that store raw signal recordings raise data-retention concerns in clinical deployments and suffer from buffer dilution as the number of subjects grows. Generative-replay methods avoid storing raw samples but remain vulnerable to generator forgetting, i.e., the generative model itself forgets past subjects as new ones arrive. This paper introduces FreqGen, a framework for online continual EEG decoding that jointly addresses buffer dilution and generator forgetting. FreqGen encodes raw EEG trials into physiologically grounded band-covariance feature representations and synthesises replay data representative of past subjects using a class-conditional feature VAE, removing the need to store raw EEG recordings. A small buffer of real features complements the VAE. When no examples can be stored, self-replay limits

---

### [278] NeuroAction: Aligning EEG to Discrete Motion Primitives for Continuous Motion Decoding

**链接**: https://arxiv.org/abs/2611.30817
**作者**: Yi Liu, Qi Zhang, HaoLin Li, Lai Zhong Yuan, Lei Zhu, Heng Tao Shen
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [279] CARL: Learning Calibratable EEG Representations for Cross-Subject EEG-to-Image Retrieval

**链接**: https://arxiv.org/abs/2612.42712
**作者**: Lukun Wu, Ziqi Ren, Kaifan Zhang, Ruiyang Xia, Yan Gao, Jie Li
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Practical cross-subject EEG-to-image retrieval requires adapting to new subjects with little or no paired calibration data. Recent methods mainly focus on test-time calibration, leaving the role of source training in subsequent calibration underexplored. We propose Calibration-Aware Representation Learning (CARL), which jointly trains shared EEG encoders and subject-specific rotations. The rotations handle orientation differences across subjects, making encoder outputs easier to calibrate for new subjects. With paired calibration data from a new subject, we freeze the encoders and learn target rotations to adjust feature orientation. To improve label-free calibration, we introduce Progressive Soft Alignment (PSA), which alternates soft correspondence estimation and orthogonal fitting using test queries and candidate images. This transductive procedure also refines alignment after paired calibration. On THINGS-EEG2, CARL with PSA achieves 71.72% Top-1 accuracy in label-free 200-way retr

---

### [280] What does resting-state EEG add to age, sex and education? Demographic baselines, leakage control and external transfer in Alzheimer's disease classification

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0165027026002992&hl=zh-CN&sa=X&d=727232838408870649&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9eceqIfXAvnOuQ4PuwBmU0sd&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: EN Selçuk, E Gülsevinçler, MR Usal - Journal of Neuroscience Methods, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Background: EEG classifiers of Alzheimer’s disease (AD) and mild cognitive impairment (MCI) are usually evaluated against chance, although patients and controls often differ in age, sex and education, so a high AUC does not show what

---

### [281] MontageBridge: Test-Time Neural Response Harmonization for Cross-Dataset EEG-to-Image Retrieval

**链接**: https://arxiv.org/abs/2612.45107
**作者**: Yihang Zou, Junpeng Tan, Chunmei Qing, Ruixi Liang, Haichuan Wei, Gao Wu 等 (10 人)
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Differences across participants and electroencephalography (EEG) systems induce substantial cross-dataset distribution shifts, hindering EEG-to-image retrieval. The challenge is to reduce domain shifts shared across stimuli while retaining the neural cues that distinguish semantically related images from visually similar distractors. To address these challenges, we propose MontageBridge, a test-time neural response harmonization framework for cross-dataset EEG-to-image retrieval. Its plug-and-play waveform corrector estimates batch-shared temporal and channel-mixing coefficients from unlabeled target EEG to mitigate domain shifts before encoding. To preserve semantic discriminability, we introduce cross-image shared perturbation learning, which estimates corrections and supervises retrieval on disjoint image sets subjected to identical perturbations. This encourages the correction of shared domain shifts while preserving stimulus-specific neural representations, enabling test-time adap

---

### [282] Region-aware Spatiotemporal Modeling with Collaborative Domain Generalization for Cross-Subject EEG Emotion Recognition

**链接**: https://arxiv.org/abs/2601.15615
**作者**: Weiwei Wu, Yueyang Li, Yuhu Shi, Weiming Zeng, Lang Qin, Yang Yang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [283] Efficient Physiological Prior-Driven Label Refinement for Cross-Subject EEG Emotion Recognition

**链接**: https://arxiv.org/abs/2607.15566
**作者**: Hongyu Zhu, Lin Chen, Yuming Fu, Mounim A. El-Yacoubi, Mingsheng Shang
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [284] Lightweight Transformer framework for Classification of Depressive Disorders from EEG signal

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S092549272600291X&hl=zh-CN&sa=X&d=13531321958575932009&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9efnVUeroAHXBfQvcr2SM4Fv&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: M Ahmed - Psychiatry Research: Neuroimaging, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> illness, using EEG signals. The methodology includes pre-processing of EEG signals with a bandpass-myriAD filter and Z-score normalization to remove noise and artifacts. Then, the spectral power density and functional dynamic features are

---

### [285] Recovering Intention from Distorted Speech in Patients Using EEG

**链接**: https://arxiv.org/abs/2612.21568
**作者**: Ha-Na Jo, Eunyeong Ko, Jung-Sun Lee, Seong-Whan Lee
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [286] SSGNet: Evaluating Spectral–Spatial Graph Neural Networks for Subject-Independent EEG Classification of Neurodegenerative Diseases

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/1424-8220/27/1/130&hl=zh-CN&sa=X&d=2321396795869205252&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9ecolFD_TBaJDhduWr0PCWeK&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: N Hassan, MJ Abbas, T Suzuki, Y Okuyama, J Shin - Sensors, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) offers a non-invasive way to study neurodegenerative diseases, but subject-independent classification is difficult because EEG … We evaluated SSGNet, a graph neural network that uses ten

---

### [287] CPM-EA-Net: A CPM-Guided Edge Adapter Network for EEG -Based Depression Detection

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11868098/&hl=zh-CN&sa=X&d=3155974662229399133&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9ecTLvNyt6BWqK8_9I_XFxzV&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: L Zeng, H Liu, H Nishizaki, Y Peng, W Kong - IEEE Signal Processing Letters, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG has attracted increasing attention in depression detection due to its non-invasive … (CPM-EA-Net) for depression detection from EEG data. Specifically, positive and negative label-… Moreover, a multi-scale grouped Transformer is used to capture

---

### [288] An attentive multi-branch deep learning framework for EEG -based classification of Alzheimer's disease, frontotemporal dementia, and cognitively normal subjects with …

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S266652122600219X&hl=zh-CN&sa=X&d=14357638277614586894&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9ee5_g6O5WpRpsKdAP8v1bxH&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: SG Shoili, MF Hosen, S Datto, A Khatun, FNU Israfil… - Intelligence-Based Medicine, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Accurate and scalable EEG -based screening is clinically important because AD and FTD can show distinct neurophysiological alterations despite overlapping cognitive and behavioural symptoms. This study proposes an attentive multi-branch deep

---

### [289] BOLDFlow: Network-Level Recovery of fMRI Connectivity from EEG via Conditional Flow Matching

**链接**: https://arxiv.org/abs/2612.43488
**作者**: Andrea Protani, Riccardo Taiello, Paolo Cacace, Marc Molina Van Den Bosch, Miguel A. Gonzalez Ballester, Luigi Serio
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Functional connectivity (FC) analyses operate on correlations between regional blood-oxygen-level-dependent (BOLD) signals, but estimating them requires functional magnetic resonance imaging (fMRI). Inferring fMRI-like connectivity from scalp electroencephalography (EEG) could broaden access, yet per-region regressors and joint mean-squared-error decoders collapse toward the conditional mean, discarding the residual cross-region covariance. We present BOLDFlow, which models the conditional distribution of parcellated BOLD activity using conditional flow matching with a learned EEG-conditioned source. Sampled trajectories retain the model's residual cross-region covariance, while repeated draws provide input-conditional ensemble spread without a separate uncertainty head. In subject-disjoint evaluations on two simultaneous in-scanner EEG-fMRI datasets spanning rest and sleep, BOLDFlow improves measured-FC recovery (NeuroBOLT: 0.428 to 0.584; OpenNeuroSleep: 0.340 to 0.528) and temporal 

---

### [290] … Augmentation For Accuracy and Reliability in Epilepsy Reviews (SEAFARER): protocol for a prospective open-label multicentre intervention trial of a subscalp EEG …

**链接**: https://scholar.google.com/scholar_url?url=https://bmjopen.bmj.com/content/bmjopen/16/12/e125889.full.pdf&hl=zh-CN&sa=X&d=11235878427932525576&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9ecKdtMm0nfiEZXJCwb1SAhc&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: L Gillinder, P Hingston, Z Ademi, KJ Bulluss, Z Chen… - BMJ Open, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Subscalp EEG systems offer ultra-long-term continuous EEG monitoring and a potential … The aim of this study is to evaluate the clinical utility of adjunctive subscalp EEG in epilepsy … of a novel subscalp EEG device: the Minder

---

### [291] Intelligence, microstates, and EEG complexity: A preregistered study

**链接**: https://scholar.google.com/scholar_url?url=https://academic.oup.com/cercor/article/36/12/bhag200/9286318&hl=zh-CN&sa=X&d=11235542941026080577&ei=mWYza_XAGs_O6rQPldDNwQw&scisig=AC6f9efV8XLd9tbYD3oKbe-O1LwW&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: C Fruehlinger, K Paul, J Wacker - Cerebral Cortex, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Resting-state electroencephalogram ( EEG ) dynamics have been proposed as neural markers of individual cognitive abilities. Previous … considering the short-term stability of resting-state spatiotemporal EEG features. Partial least squares

---

### [292] From Predictive Information to Intervention Value in Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.44650
**作者**: Lilian Xu, Bertrand Hassani
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> If observing another time series helps a forecaster, should the model give it more weight? Even a redundant view can change accuracy, and the same recent signal can elicit different responses. We isolate the value of amplification by comparing two Gaussian tasks with equal optimal gains from companion series. On 18,432 matched pairs, doubling companion contributions in Chronos-2 reduced quantile loss by 2.75% without target recurrence and raised it by 1.83% with recurrence. Scaling the entire cross-series attention output in its original proportions reproduced 91.72% of the contrast in absolute savings. Can earlier observations guide the choice of intervention? In a separate study of 18,432 sets of histories, Chronos-2 always saw 2,048 observations. A learned rule seeing 1,024 beat the best fixed choice among four forecasts on a bounded criterion, yet saved only 0.04% of native loss before clipping. Earlier observations retained value for an ideal chooser. The learned rule showed no cl

---

### [293] Task-Driven Collaborative Inference for Remote Sensing Foundation Models in LEO Satellite Networks

**链接**: https://arxiv.org/abs/2612.44357
**作者**: Wenyu Liang, Zesong Fei, Xinyi Wang, Peng Liu, Zhong Zheng
**来源**: eess.SY cs.LG cs.SY
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Remote sensing foundation models offer new opportunities for intelligent Earth observation, yet their substantial computing and communication demands pose challenges to timely inference in low-Earth-orbit(LEO) satellite networks. In this article, we present a task-driven collaborative inference(TDCI) framework that exploits distributed computing resources across multiple satellites. By exploiting redundancy in intermediate representations, the framework adapts the degree of token merging to task-specific accuracy requirements, thereby reducing computational workloads and intermediate feature sizes. To leverage this flexibility, we further develop a distributed hierarchical reinforcement learning approach that jointly determines model partitioning and routing according to task-dependent resource demands and time-varying network conditions. A case study using SatMAE demonstrates that reducing the patch-token count by 50% incurs a classification accuracy loss of approximately one percenta

---

### [294] Beyond Attention: Interpreting Disease Classification in Microbiome Foundation Models with Signed Integrated Gradients

**链接**: https://arxiv.org/abs/2608.06486
**作者**: Oren Nelson
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [295] XR-Harness: Unified Embodiment Primitives for Physical Foundation Models

**链接**: https://arxiv.org/abs/2612.26417
**作者**: Heiro Lin, Vincent Chen, Haolin Zhuang, Alan Song, Niko Huang, Ebbo Xue 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [296] Rethinking Tabular Foundation Models On Data Streams

**链接**: https://arxiv.org/abs/2610.05352
**作者**: Nilesh Verma, Daniel Nowak-Assis, Afonso Louren\c{c}o, Albert Bifet, Bernhard Pfahringer, Maroua Bahri 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [297] Weight-Space Programming for Cross-Species Aging Clocks: Plato-Inspired Alignment and Pareto Trade-offs in Single-Cell Foundation Models

**链接**: https://arxiv.org/abs/2612.41682
**作者**: Mohammad Aman Ullah Al Amin, Hong Qin
**来源**: cs.LG q-bio.GN
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a human age classifier is adapted to another species, which human predictions should it retain? Restricting Geneformer to shared genes reduced human balanced accuracy from 90.70% to 53.37% before adaptation. We study weight-space programming in scGPT and Geneformer under simultaneous constraints on the native and shared human gene panels. Inspired by Plato's Key, we align paired representations of the same human cells and fold the resulting maps into model weights. We evaluate supervised edits by withholding whole animals or collection groups, using 58,236 cells and nuclei from 26 units across fly, mouse and worm. At the prespecified limit of 1.8 percentage points of loss on each human panel, aligning two age directions changed balanced accuracy by $+0.004$ to $+0.031$ points in scGPT and $-0.613$ to $-0.124$ points in Geneformer relative to centering and scaling. At zero permitted loss, Geneformer gained 1.149 to 11.845 points. A post hoc decomposition attributes most of these ga

---

### [298] Don't Forecast the Noise: Latent-Space Pretraining for Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2611.41588
**作者**: Jeremy Sylvain Cochoy
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [299] Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models

**链接**: https://arxiv.org/abs/2612.39485
**作者**: Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei, Davide Quaglia
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [300] Folding Pretrained Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.42556
**作者**: Abdoul Majid Ousseini Thiombiano, Abdelhak Bentaleb
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models now scale past a billion parameters, with nearly all weights concentrated in deep stacks of non-shared in-context learning (ICL) blocks. We ask whether these pretrained models can be compressed substantially post-training while preserving zero-shot accuracy and calibration, without training a smaller architecture from scratch. Weight-tied recurrence is a natural candidate, yet naively pruning or looping a pretrained stack collapses probability calibration even though adjacent core layers show gradual representational evolution under standard similarity metrics. Auditing five pretrained backbones points to a scale-mismatch mechanism in pre-norm ICL stacks: they develop a steep unnormalized norm ramp in their final layers that scale-invariant metrics miss, so feeding a low-norm looped state directly into the readout block overwhelms its residual branch and distorts predictions. Guided by this finding, we introduce Rondo, an adapter-free post-training folding fra

---

### [301] Atlas-Guided Anatomical Knowledge Integration for Representation Enhancement in Brain MRI Foundation Models

**链接**: https://arxiv.org/abs/2612.43938
**作者**: Qingxin Zhang, Yanteng Zhang, Yuxiang Wei, Dasen Dai, Hongjie Yu, Xinliang Zhou 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Brain foundation models provide a powerful starting point for transferring knowledge across neuroimaging tasks, yet learning from visual information alone may limit their ability to capture the rich semantic information underlying brain structure. In particular, representing brain MRI (magnetic resonance imaging) through generic image tokens overlooks the potential of anatomical structure as an organizing principle for representation learning. We introduce AnatoQ, an efficient anatomy-aware adaptation framework that converts generic foundation model features into region-specific representations using anatomical priors. At its center is an Atlas-Guided Q-Former (AGQ), which uses atlas-defined regions as queries to selectively aggregate informative features from pretrained image tokens. Rather than altering the architecture or retraining the foundation model, AnatoQ operates as a lightweight adaptation module, allowing anatomical structure to be incorporated while retaining the knowledge

---

### [302] Harnessing General Foundation Models as World Models

**链接**: https://arxiv.org/abs/2612.44233
**作者**: Zongtan Li, Peng Shu, Hanqi Jiang, Tianming Liu
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A foundation model can forecast the effects of an action, but repeated calls make it costly to compare many actions. We present a harness for physical prediction from structured observations. It uses past errors and task rules to choose a local program, a frozen foundation model or a blend. It can also expand its program library by testing new proposals on past interactions. Across five models on 36 simulated systems, the harness skipped 37 of 108 calls per model and used 23% to 34% fewer inference tokens than direct prediction. Mean scores rose for all five models. After revising the tools, we tested GPT-6.3 Astra on 36 new systems from the same families. The harness scored 76.39 against 73.08 for direct prediction and used 41% fewer tokens. In separate experiments, new programs offered little gain over reselecting existing programs for robot force prediction. Across eight synthetic dynamics families, expanding a small linear library raised the mean score from 70.28 to 96.26. This gai

---

### [303] Beyond Graph Vocabulary: Embedded Token Flow for Graph Foundation Models

**链接**: https://arxiv.org/abs/2612.19690
**作者**: Haonan Yuan, Qingyun Sun, Jingsheng Zhang, Xingcheng Fu, Tianyu Chen, Peng Cui 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [304] Feedforward Video Foundation Models Bind Objects but Do Not Maintain Them Under Occlusion

**链接**: https://arxiv.org/abs/2612.43294
**作者**: Jiachen Zhu, Yi-Wen Chao, Zhengyu Shao, Xiaolou Li, Xuan Liang
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an object disappears behind an occluder, do video models continue to represent it in their predictions? We distinguish object binding, measured by how selectively a model uses an object's past to predict its future, from maintenance, measured by what the model predicts at the object's hidden location. We remove one object's early tokens from the model's context and measure the resulting prediction errors for each object. Both V-JEPA2 and CogVideoX show strong binding. Yet in our pilot scenes, none of five video foundation models predicts features significantly more similar to the hidden object than to the occluder at the hidden location. In a larger evaluation, V-JEPA2-H shows a positive contrast, but the contrast is equally strong when we erase the object from the video. VideoSAUR, which maintains a recurrent state for each object, scores higher than V-JEPA2-L on 59 of 62 shared clips. Fine-tuning V-JEPA2 for occlusion completion improves occluded-object identification from 36.9%

---

### [305] CompactRaman: Efficient and Accurate Raman Prediction with Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.42847
**作者**: Charalampos Davalas, Georgios Levantinos, Anastasios Dimitriou, Nikolaos Papanikolaou, Georgios Th. Papadopoulos, and Dimitrios Michail
**来源**: cs.LG cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) predict from labelled examples without dataset-specific training, which makes them attractive for Raman spectroscopy. However, spectra contain many correlated channels, and the resulting wide tables increase GPU memory use, while compressing them may discard predictive information. We examine whether a single linear projection can provide a suitable input for a frozen TFM. We present CompactRaman, which combines principal component analysis (PCA) or partial least squares (PLS) with a frozen TabPFN predictor, and evaluate it on a diverse collection of Raman classification and regression datasets. Both variants require less peak GPU memory than raw spectra on every evaluated target. PCA also achieves the highest average classification accuracy and the lowest average regression error among the compared methods, while PLS is more accurate for bacterial identification. These results show that a simple linear projection can reduce the memory demands of frozen

---

### [306] Local Equilibrium Adaptation of Foundation Models for MRI Reconstruction

**链接**: https://arxiv.org/abs/2612.39993
**作者**: Valiyeh A. Nezhad, Tolga \c{C}ukur
**来源**: eess.IV cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [307] Limited Relative Precision in Time Series Foundation Models: A Diagnosis on Nearly Deterministic Series

**链接**: https://arxiv.org/abs/2612.44540
**作者**: Yusuf Talha Ba\c{s}ak (Istanbul Technical University, Istanbul, T\"urkiye), Yusuf Faruk G\"uldemir (Bo\u{g}azi\c{c}i University, Istanbul, T\"urkiye) 等 (10 人)
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The easiest series to forecast should be those that are almost completely determined by their past. We show that the neural forecasters we tested fail on exactly these series: on simulated autoregressive series of this kind, the avoidable error is larger than the noise itself in 50-95% of the forecasts of 18 public foundation models and in 24% of the forecasts of transformers that we trained on autoregressive processes, while Burg's classical method almost never fails. What these networks lack is precision: their error depends on the power of the input and falls far too slowly when the noise falls. To probe this limit without any training, we fit a short linear filter to the context, let the unchanged network forecast the residual, and invert the filter. This reduces the failures to 1-27% for the public models and to 0.1% for our transformers. The precision of a network, measured once on simulated series, also tells in advance for which recorded signals the filter improves the first st

---

### [308] Natural Image and Video Foundation Models Become Strong and Scalable 3D Medical Segmenters

**链接**: https://arxiv.org/abs/2612.42442
**作者**: Yuwen Chen, Guillaume Chabin, Sasa Grbic, Han Liu
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Volumetric medical image segmentation is commonly believed to benefit from large-scale 3D medical pretraining. However, such pretraining requires substantial medical data and computational resources, while its necessity remains insufficiently studied, especially as foundation models pretrained on natural images and videos already provide rich and generalizable representations. Meanwhile, existing state-of-the-art methods often require task-specific end-to-end finetuning of large pretrained models, limiting their scalability across diverse medical applications. To address these limitations, we introduce SNIP, a lightweight and Scalable framework that directly adapts frozen Natural Image and video Pretrained foundation models to 3D medical segmentation. Across diverse CT, MRI, and CBCT datasets, SNIP achieves performance comparable to or better than strong 3D medical-pretrained baselines, across multiple data regimes. SNIP also ranks first on the Touchstone benchmark, achieving an averag

---

### [309] Measuring molecular recoverability in pathology foundation models

**链接**: https://arxiv.org/abs/2612.43722
**作者**: Sagnik Bhadury, Reva Kulkarni, Arvind Rao
**来源**: q-bio.QM cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Benchmarks compare pathology foundation models by the performance of classifiers trained on their embeddings. We introduce PathMI, a sparsity-adaptive, marginal-likelihood-based framework for operational measurement of molecular recoverability in specified pathology representations. We distinguish represented, incremental and usable recoverability, reporting permutation calibration, numerical reproducibility, patient-level uncertainty and patient-held-out evaluation. Across 693 TCGA patients, three molecular states, four models and 192 configurations, measured recoverability varies with the analytical representation, and many model contrasts are small relative to measurement variability. Recoverability Records document the measurement protocol, evidence status and sampling sensitivity; nine of twelve meet the operational resolution criterion. Simulations show that positive pooled recoverability can coexist with absent information in a subgroup. For linear mean-pooled representations, t

---

### [310] Mixture of Earths: A Layer-Selection Framework for Fusing Geospatial Foundation Models

**链接**: https://arxiv.org/abs/2612.41252
**作者**: Georgios Athanasiou, Carmen Oliver Huidobro, Christian Lange, Choukouriyah Arinloye, Ioannis Papoutsis, Oscar J Pellicier 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [311] General-purpose tabular foundation models outperform domain specific-models for critical heat flux prediction across fluids and geometries

**链接**: https://arxiv.org/abs/2612.43112
**作者**: Doyeong Lim
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this study, general-purpose tabular foundation models were evaluated for critical heat flux (CHF) prediction and compared with CHF-PT, a foundation model trained on CHF data. The weights of the general-purpose models stay frozen, and the CHF data are supplied as context. Nine such models, CHF-PT and 14 tuned conventional and deep-learning models were tested on the CHF-PT database (32,271 points, seven fluids, 15 geometries). All nine general-purpose models had a lower mean absolute percentage error (MAPE) than CHF-PT over the 3,219 test points. The model selected on validation data, Nori 1.5, reduced the MAPE from 7.5% to 4.0% over all test points and from 19.6% to 9.0% averaged over 19 fluid-geometry domains, whereas the best tuned model, a Gaussian process, reached 5.6% and 10.4%, respectively. When complete water-tube data sets were withheld, Nori achieved a MAPE of 12.9%, compared with a published 15.4% for CHF-PT and 23-32% for six tuned models. Its 90% prediction intervals cov

---

### [312] Beyond Oracle Headroom: Evaluating Context Selection in Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.43553
**作者**: Hongyi Wu
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How much can a tabular foundation model gain by choosing a different context for each query? On five development datasets, an oracle with access to query labels reduced log loss by 0.318 nats on average by choosing among sixteen contexts, relative to the mean loss of three reference candidates. We tested what selectors could recover without query labels across four TabPFN and TabICL backbones. Before inference, a geometric selector improved on a fixed reference more often than random choice on ten held-out datasets but chose the same rule for 99.22% of queries. We found no clear gain over applying that rule to every query. A learned router's apparent gain from query-specific features did not replicate on twelve further datasets. After inference, selecting the most central prediction reduced mean loss relative to a single-context baseline, yet increased loss on 54.71% of queries in a supplementary analysis. Selection by centrality and averaging the same predictions were equivalent withi

---

### [313] Adapting Molecular Foundation Models for Macrocyclic Peptide Affinity Prediction via Robust Proxy Rehearsal

**链接**: https://arxiv.org/abs/2612.44769
**作者**: Loka Li, Kun Zhang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting a molecular foundation model to macrocyclic peptides should improve peptide affinity prediction without losing the small-molecule accuracy the model already has. We call keeping that accuracy retention. Retention is hard even to measure here, because the model's original affinity corpus is not released: it has to be estimated on a proxy built from public measurements, whose protein-family composition and coverage differ from the true pretraining mixture. We therefore ask which per-family quantity should be controlled when the proxy is imperfect. Minimising the largest absolute family risk is not enough, because the hardest family may be one that adaptation has already improved. Controlling each family's degradation relative to the pretrained model is enough: we show that the largest such degradation is exactly the worst-case retention over all family compositions of the source, and a conditional bound separates the effects of finite sampling, within-family mismatch and missing

---

### [314] Controllable Molecular Generative Foundation Models

**链接**: https://arxiv.org/abs/2605.15354
**作者**: Yihan Zhu, Yuhan Liu, Weijiang Li, Tengfei Luo, Meng Jiang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [315] Teaching Foundation Models to Read mmWave: Pose-Guided Kinematic Representation for Human Behavior Understanding

**链接**: https://arxiv.org/abs/2608.04127
**作者**: Duo Zhang, Zhehui Yin, Zhiyun Yao, Haotong Qin, Xusheng Zhang, Hongliu Yang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [316] FAME: Factorized Astronomical Multimodal Embeddings

**链接**: https://arxiv.org/abs/2612.44525
**作者**: Ilay Kamai, Hagai B. Perets, Alex M. Bronstein
**来源**: cs.LG astro-ph.IM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Stellar astrophysics observes the same stars through instruments with vastly different noise, resolution and coverage, and some key properties, like stellar age, are measured by none of them alone. We present FAME, a foundation model for stellar astrophysics that combines seven modalities from six large-scale surveys via pretrained modality-specific encoders and a small alignment module. Its latent space is factorized into a shared and a residual subspace, so that alignment preserves what each modality holds alone, and the shared subspace is trained with a joint-embedding objective extended by a graph-Laplacian penalty over catalogued physical coordinates. Under frozen linear probing, FAME outperforms unaligned features, is more label-efficient than a single-latent alignment baseline, and leads each of four existing astrophysics foundation models on at least five of seven targets. When the surveys that measure activity or $v\sin i$ are withheld, FAME still recovers them ($R^2=0.53$ and

---

### [317] Understanding Tabular Foundation Model via Operator Learning

**链接**: https://arxiv.org/abs/2612.44279
**作者**: Yuwen Wang, Junhui Wang
**来源**: cs.LG math.ST stat.TH
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We develop a unified statistical framework for tabular foundation models from the perspective of operator learning, accommodating heterogeneous regression and classification tasks with varying covariate dimensions, numbers of classes, and sample sizes. TabPFN pretraining is interpreted as learning a regularization of the generally discontinuous operator $A^*$ that maps the joint distribution of $(X,Y)$ to the conditional density of $Y$ given $X$. We construct a family of Transformers that retain the architecture of TabPFN-v2, induce continuous and statistically stable operators on probability measures, and approximate $A^*$ under a shared spectral structure across tasks. Convergence rates are established for the conditional Kullback--Leibler risk of the pretrained Transformer, explicitly characterizing its dependence on the number of pretraining tasks, the pretraining context length, and the target sample size. We also establish the joint minimax prediction rate and characterize when p

---

### [318] DSpine2: Scaling Speculative Decoding with Hybrid Linear-Sparse Context and Layer-Wise Propagation

**链接**: https://arxiv.org/abs/2612.42290
**作者**: Haohui Zhang, Keyu Chen, Bo Ke, Yuchen Shi, Jianfeng He, Dahu Feng 等 (10 人)
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parallel block speculative decoding. On the memory side, dedicated sliding-window attention (SWA) draft caches add serving overhead, complicate prefill-decode (PD) disaggregation, and degrade sharply on distant context-retrievable tokens, whereas drafters that share only target attention caches miss the query-resolved representations written into target linear states as the target processes the prompt. On the coordination side, parallel draft slots either lack intra-trunk interaction or pass post-FFN low-rank codes that blur token identity. We present DSpine2, a parallel block drafter built around Dual-Path Memory, which pairs shared target attention caches for direct prefix lookup with parallel continuation of target linear states carrying query-resolved context, and Token Spine, which passes sparse token expectations in native embedding spa

---

### [319] AtomBFM: A Humanoid Behavior Foundation Model with Composable and Extensible Control Atoms

**链接**: https://arxiv.org/abs/2612.42238
**作者**: Chao Yang, Yiqing Sun, Hao Huang, Chong Yu, Zhengquan Mao, Boyang Xing 等 (7 人)
**来源**: cs.RO cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Humanoid behavior foundation models (BFMs) learn diverse whole-body behaviors through motion tracking. However, these models remain limited in precisely controlling quantities such as wrist position and body orientation, composing their targets, and extending control to new quantities. We introduce AtomBFM, a humanoid BFM built on composable and extensible control atoms. Each atom represents a control quantity with an independently specifiable target value. Users can select, combine, and modify atom targets online, enabling tasks ranging from hand reaching to whole-body motion tracking. Inspired by the pretraining and post-training paradigm of large language models, AtomBFM combines partial commands with whole-body reference rewards during pretraining to learn a coordination prior. Reference-free post-training then improves target execution using static and dynamic targets constructed from the robot model and task rewards from online simulation. The same procedure extends control to ne

---

### [320] Reelvolve: Recursively Self-Evolving Code-Video Agents

**链接**: https://arxiv.org/abs/2612.45391
**作者**: Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a general strategy for deciding what code should explicitly control, to what extent, and how to convey these constraints to the video model. Thus, we propose Reelvolve, a framework for recursively self-evolving code-video agents. Reelvolve extends the role of code from expressing creative intent for individual scenes to supporting controlled experiments on video generation and encoding evolvable production strategies shared across tasks. This allows the division of control between code and the video model to evolve with experience. Within a hierarchical program evolution space, t

---

### [321] Seeing Is Not Knowing: Evaluating the Fidelity of Spatial Gene Expression Prediction from Histopathology Images

**链接**: https://arxiv.org/abs/2612.43174
**作者**: Amritpal Singh, Dharini Raghavan, Bhakti Baheti, Anant Madabhushi
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In computational pathology, deep learning methods, including multimodal foundation models, predict spatial gene expression from hematoxylin and eosin (H&E) histopathology images. However, the extent to which these cross-modal predictions preserve specimen-specific molecular variation and relationships among genes remains poorly characterized. We investigate this question through mathematical analysis and an empirical evaluation of SEAL and STPath across 24 melanoma Visium samples. We formalize image-based molecular recoverability through conditional prediction risk, separating uncertainty introduced by learned visual representations from uncertainty inherent in the image and acquisition setting. We analytically demonstrate that a predictor recovering only tissue-compartment means can achieve a Pearson correlation of 0.90 when compartment identity explains 81% of expression variance, despite recovering no within-compartment variation. We develop a multidimensional framework for evaluati

---

### [322] PhenoMap: Phenological Neural Fields for Ecological Mapping

**链接**: https://arxiv.org/abs/2612.42360
**作者**: Daniel Cher, Brian Wei, Srikumar Sastry, Eric Xing, Phoenix Jarosz, Rowan Sandvig and Nathan Jacobs
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models in scientific domains have predominantly organized representations around a single dominant axis of supervision. In biology, this axis has been species identity, typically captured via image-text contrastive pretraining or multimodal systems that use species as the binding modality. Yet for plants, visual appearance changes dynamically across developmental stages, a process known as phenology, making species an incomplete signature. Dedicated phenology models reduce this variability to narrow classification targets, while standard taxonomic foundation models encode species identity with bias to phenophases overrepresented in training distributions. To close this gap, we introduce PhenoMap, a multimodal model that leverages time, location, climate, and species to produce factorized species and phenology embeddings aligned with plant imagery. To train and benchmark our model, we curate Pheno3M, pairing citizen-science plant imagery and phenophase annotations with per-ob

---

### [323] Lightweight Audio Deepfake Detection with Robust Cross-Dataset Generalization

**链接**: https://arxiv.org/abs/2612.41698
**作者**: Wei-Chieh Peng, Ming-Feng Tsai, Chun-I Fan, Tomohiro Morikawa
**来源**: cs.SD cs.AI cs.CR
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Audio deepfake detectors achieve strong results on standard benchmarks such as ASVspoof 2019, yet degrade substantially on data from unseen sources, recording conditions, and generation methods. This cross-dataset generalization gap, together with the memory budgets of edge devices, remains a major obstacle to practical deployment. This paper presents a lightweight detection system that combines three architecturally complementary models (AASIST, Wav2Vec 2.0, and Whisper) in an equal-weight ensemble, and compresses them through structured pruning and quantization, shrinking the ensemble to a small fraction of its original footprint. Evaluated on four public datasets under a strict cross-dataset protocol in which all models are fine-tuned solely on ASVspoof 2019, the compressed ensemble attains the lowest average Equal Error Rate across the unseen corpora among all evaluated systems, surpassing GBscale foundation models. These results show that generalization and edge deployability are 

---

### [324] Curvature-Aware Federated Edge Fine-Tuning: An Adaptive Sparse Framework with Fisher Information for Wireless Embodied Agents

**链接**: https://arxiv.org/abs/2612.42494
**作者**: Lin Li, Lixin Li, Wensheng Lin, Yufeng Zheng, Zhu Han
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying large foundation models in embodied federated edge networks faces a dual bottleneck: the uplink volume of parameter-efficient fine-tuning exceeds the capacity of bandwidth-constrained wireless links; conventional magnitude-based compression ignores loss curvature and erroneously discards action-critical parameters, causing embodied task failures; and time-varying fading channels render static compression budgets either wasteful or deadline-violating. To address this, we propose CAFE (Curvature-Aware Federated Edge Fine-Tuning), a sparse uplink framework built on two complementary mechanisms. On the compression side, a Fisher-information-based selection rule scores each LoRA (Low-Rank Adaptation) update by curvature-weighted information density, preventing the convergence collapse caused by magnitude-based compression in embodied multi-agent federated learning. On the transmission side, a 3GPP-compliant channel-adaptive protocol dynamically translates instantaneous uplink capa

---

### [325] Deep Learning: A Case-Based Handbook

**链接**: https://arxiv.org/abs/2612.43566
**作者**: Zhuoran Zheng and Runci Bai
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This case-based handbook teaches deep learning problem-first, from a single training loop to agents, foundation models, and edge deployment. It spans thirteen parts and 159 chapters across two volumes. Volume I is the core path to building, training, and evaluating models: tensors, backbones, optimization, the training loop, losses, gradients, and supervision. Volume II groups advanced material by goal -- representation, metric, graph, and multimodal learning; generative, physical, and probabilistic models; efficient adaptation, compression, and serving; reinforcement learning, alignment, and foundation models; interpretability, robustness, and security; cloud-edge and federated deployment; causality, evaluation, and transfer; capstone cases; ethics and governance; and autonomous agents and self-improvement. Each chapter follows one shape: an opening scene, a one-sentence statement of the problem, why the method exists, how it works as mathematics plus minimal runnable PyTorch, explici

---

### [326] A Physiology-Aware Hierarchical Foundation Model for Long-Context Waveform Representation Learning

**链接**: https://arxiv.org/abs/2612.43871
**作者**: Minxiao Wang, Xiaoda Wang, Zhaoliang Chen, Md Sanzid Bin Hossain, Saurabh Kataria, Xintong Li 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Photoplethysmography (PPG) contains information at multiple timescales, from morphology within a cardiac cycle to changes across beats, minutes, and hours. Most existing PPG foundation models, however, divide signals into fixed-length patches and encode short windows of seconds to minutes independently. Consequently, their representation units may cut across meaningful cardiac structures, and their encoders cannot carry information from one window to the next. We introduce Physio-HNet, a causal hierarchical encoder that addresses both limitations and extends the context of PPG representation learning from seconds to hours. Waveform landmarks and cardiac-cycle structure guide variable-length sub-beat and beat-level chunking, replacing fixed-length patches with physiologically informed units. Hierarchical compression yields one embedding per cardiac cycle, and recurrent state carries these embeddings through hours of recording. Following self-supervised pretraining, continued pretraining

---

### [327] MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents

**链接**: https://arxiv.org/abs/2612.43021
**作者**: Hengyu Shi, Cuijie Xu, Yaqing Sheng, Junhao Su, Tianyang Han, Zheyan Wu 等 (10 人)
**来源**: cs.RO cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control. Yet general pre-training involves no physical robot interaction. Models are rarely trained to map visual observations into closed-loop 3D action trajectories or adapt to execution feedback, leaving a wide distribution gap before physical manipulation. Existing Vision-Language-Action (VLA) models and open-weight robot agents largely rely on teacher distillation or in-domain post-training coupled to target evaluation setups to cross this gap alone, limiting transfer across morphologies and unseen perturbations. We present MidRobo, an embodied mid-training framework that bridges general pre-training and downstream post-training. To turn heterogeneous robot logs into efficient closed-loop supervision, MidRobo compiles trajectories into boilerplate-free, loop-compacted executable Python with a switchable dual-mode reasoning interface.

---

### [328] OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents

**链接**: https://arxiv.org/abs/2612.45239
**作者**: Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yonghan Jiang, Ruilong Wu, Yusong Hu 等 (7 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal foundation models still operate in a stop-and-wait, half-duplex cycle, staying blind and deaf between requests. Chaining separate speech, vision, and planning models fragments shared context and compounds noisy transcription errors, whereas running every layer on every frame is too slow and grows key-value (KV) caches linearly. Unifying continuous monitoring, native speech interruption, and bounded memory inside one model causes three failures: unstable speech training from mismatched modality scales, incomplete KV caches when early exit skips upper layers, and falsely claiming unspoken words were said. We introduce OmniRUA, a unified hybrid vision-language model combining a vocabulary-anchored speech bridge with token-gated adapters that preserve non-audio outputs, mid-depth early exit with asynchronous KV backfill, and O(1) tiered memory with interruption rollback. Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on 

---

### [329] 3DPoV: Improving 3D understanding via Patch Ordering on Videos

**链接**: https://arxiv.org/abs/2612.43730
**作者**: Ioana Simion, Mohammadreza Salehi, Shashanka Venkataramanan, Cees G. M. Snoek, Yuki M Asano
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual foundation models have achieved remarkable progress in scale and versatility, yet understanding the 3D world remains a fundamental challenge. While 2D images contain cues about 3D structure that humans readily interpret, deep models often fail to exploit them, underperforming on tasks such as multiview semantic consistency--crucial for applications including robotics and autonomous driving. We propose a self-supervised approach to enhance the 3D understanding of vision foundation models by (i) introducing a temporal nearest-neighbor consistency loss that finds corresponding points across video frames and enforces consistency between their nearest neighbors, (ii) incorporating reference-guided ordering that requires patch-level features to be not only expressive but also consistently aligned, and (iii) constructing a mixture of video datasets tailored to these objectives, thereby leveraging rich 3D information. Our method, 3DPoV, achieves state-of-the-art performance in keypoint 

---

### [330] In Search of Lost Consistency in Dataset Distillation

**链接**: https://arxiv.org/abs/2612.43762
**作者**: Dingcheng Duan, Haoyang Liu, Weichen Zhou, Kaijie Zhu, Yilin Xia, Nuno Vasconcelos 等 (7 人)
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Dataset Distillation (DD) condenses large datasets into compact synthetic ones, promising comparable performance at a fraction of the training cost. This would make hyperparameter optimization and neural architecture search feasible even for increasingly large foundation models. Recent DD methods report impressive accuracy, but does dataset distillation truly deliver on its promises? We argue that accuracy alone is insufficient. Equally crucial is consistency, the extent to which distilled data rank hyperparameters or architectures as the full dataset does. To study this, we introduce the Dataset Distillation Testbed (DataDistillBed), which spans 13 DD methods, five datasets up to ImageNet-1K, and diverse hyperparameter configurations and convolutional architectures. Our results show that DD delivers on its promises only in part. At matched training budgets, distilled data do not yet replace the full dataset. As proxies for search, however, they rank training hyperparameters largely as

---

### [331] Inverse Propensity Weighting for In-Context Treatment Effect Estimation

**链接**: https://arxiv.org/abs/2612.41970
**作者**: Shaul Tolkowsky, Shon Mendelson, Bar Ezra Gafniel, Shai Ardazi, Ofir Ben Shoham, Sigalit Bechler
**来源**: stat.ML cs.LG stat.ME
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A tabular foundation model can estimate a treatment effect by predicting each outcome with and without treatment. In observational data, treatment assignment can reveal baseline risk. A model that uses treatment as a proxy for that risk can predict outcomes accurately while misestimating the effect. We introduce ITFM (Inverse Propensity Weighting for Tabular Foundation Models), a method for selecting examples under a fixed context budget. ITFM estimates treatment propensities on the available sample and uses inverse propensity weighting (IPW) to draw examples within each arm. This lets practitioners reuse an existing outcome model without retraining it. For a least-squares learner, we show that balancing the covariates across arms can remove bias even when the learner misestimates baseline risk. We first isolate the effect of reweighting by holding the frozen model and the number of examples per arm fixed. In simulations with strong confounding, IPW can restore the direction of the eff

---

### [332] CellGemma-E4B degrades its baseline input on cross-cell drug responses

**链接**: https://arxiv.org/abs/2612.44078
**作者**: Michele Ronco
**来源**: q-bio.QM cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Perturbation foundation models aim to predict how individual cellular states respond to targeted drugs, yet standard evaluation metrics such as Pearson {\Delta} conflate average drug effects across cell lines with cell-specific responses. Here we audit Google DeepMind's 4.5-billion-parameter CellGemma-E4B on external single-cell transcriptional (MIX-Seq) and drug-sensitivity (PRISM) benchmarks against matched baselines. Although CellGemma-E4B ranks drugs globally by average MAPK suppression, on drug-mean-subtracted cross-cell residual correlation its generated outputs degrade the model's own unperturbed baseline input 8.9x across 14 experiments, capture under 10% of the biological replicate ceiling zero-shot, and fall below chance on four of five PRISM sensitivity contrasts. Probing frozen internal representations reveals intact cellular biology that collapses 2.7x at the generation boundary once perturbation conditioning is introduced, driven by active-only fine-tuning curation, Pears

---

### [333] USCILab3D: A Large-scale, Long-term, Semantically Annotated Outdoor Dataset

**链接**: https://arxiv.org/abs/2612.42499
**作者**: Kiran Lekkala, Henghui Bao, Peixu Cai, Wei Zer Lim, Chen Liu, Laurent Itti
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this paper, we introduce the USCILab3D dataset, a large-scale, annotated outdoor dataset designed for versatile applications across multiple domains, including computer vision, robotics, and machine learning. The dataset was acquired using a mobile robot equipped with 5 cameras and a 32-beam, $360^{\circ}$ scanning LIDAR. The robot was teleoperated, over the course of a year and under a variety of weather and lighting conditions, through a rich variety of paths within the USC campus (229 acres = $\sim 92.7$ hectares). The raw data was annotated using state-of-the-art large foundation models, and processed to provide multi-view imagery, 3D reconstructions, semantically-annotated images and point clouds (267 semantic categories), and text descriptions of images and objects within. The dataset also offers a diverse array of complex analyses using pose-stamping and trajectory data. In sum, the dataset offers 1.4M point clouds and 10M images ($\sim 6$TB of data). Despite covering a narro

---

### [334] Pathology-Oriented Unified Parameter-Efficient Fine-Tuning for Cataract Classification

**链接**: https://arxiv.org/abs/2612.41752
**作者**: Zunjie Xiao, Tianhang Liu, Yinglin Zhang, Risa Higashita, Jiang Liu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cataract is a leading cause of blindness and vision impairment worldwide. Limited annotated data and high computational costs make it challenging to develop accurate and reliable models for automated cataract classification. Prompt learning and adapter learning offer parameter-efficient ways to adapt pre-trained vision foundation models to medical imaging. However, the computational cost of prompt learning increases with the number of visual prompts, and existing adapters may overlook cataract-specific pathological features. To address these limitations, we propose Pathology-Oriented Unified Parameter-Efficient Fine-Tuning (POU-PEFT) for cataract classification using anterior segment optical coherence tomography (AS-OCT) images. The Efficient Pathology-aware Prompt Injection Block enables pathology-aware prompts to interact with visual tokens outside the backbone's transformer blocks, reducing the computational cost of conventional prompt learning. We also introduce Pathology Represent

---

### [335] From Metals to Chips to Compute: Preregistered Tail Forecasts and Shock Cascades with a Topology-Conditioned Generative Model

**链接**: https://arxiv.org/abs/2612.41993
**作者**: Jayabrata Bhaduri, Emre Yusuf
**来源**: cs.LG cs.CE
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Price shocks in critical minerals, semiconductors and computing power are rare, heavy-tailed and possibly linked. We ask whether PHINN-2, a generative model that separates the size of a shock from its topological shape, forecasts them better than time-series foundation models and classical volatility models, and whether shocks in one asset class are followed by shocks in another. The hypotheses, data splits, scores and decision rules were registered before any model was fitted. We forecast 41 stocks, 10 commodities and 11 GPU spot-price indices 1, 5 and 20 trading days ahead and score 65,648 test forecasts with the threshold-weighted continuous ranked probability score. PHINN-2 scores lower (better) than TimesFM 3.0 in stocks (-1.84%, 95% interval -2.56 to -1.16) and commodities (-1.71%, -3.10 to -0.61). The GPU result is inconclusive (Holm-adjusted p = 0.061). The advantage is not specific to PHINN-2: GARCH, a heterogeneous autoregressive (HAR) model and an exponentially weighted vola

---

### [336] MoEAD: Efficient Heterogeneous Behavior Mixture-of-Experts for Real-Time End-to-End Diffusion Driving

**链接**: https://arxiv.org/abs/2612.43201
**作者**: Runxi Zhang, Hengke Chen, Wenlong Liao, Hui Xue, Wenhao Li, Bo Jin
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The computational and memory demands of billion-parameter vision-language-action (VLA) foundation models create a growing efficiency gap for real-time autonomous driving. We investigate how architectural specialization and shared computation can improve planning performance without scaling model size. We propose MoEAD, an efficient heterogeneous mixture-of-experts framework for end-to-end diffusion driving. With only 12.56M trainable parameters atop a frozen ResNet-34 backbone, MoEAD combines a shared diffusion base with four behavior-specific experts through per-trajectory Top-2 routing, generating diverse trajectory candidates in a single two-step denoising pass. To address gradient imbalance and directional conflicts during multi-branch training, we introduce AnchorGrad, an asymmetric gradient coordinator that imposes relative norm bounds and a primary-centered trust region. We establish a theoretical lower bound on primary-gradient alignment before optimizer preconditioning, with n

---

### [337] Low-Data Visual Adaptation with Strong Full Fine-Tuning and Ensembling Baselines

**链接**: https://arxiv.org/abs/2612.45329
**作者**: Hadi Alsibassi, Nawaf Ahmed, Hassan Ismail
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. This has been attributed to overfitting caused by tuning all parameters of a model on limited data, a problem thought to be avoided by PEFT's restriction on trainable parameters acting as an implicit regularizer. We revise the VTAB-1K FFT baselines of four published pipelines. Without restricting trainable parameters, our revisions overturn the method rankings in two pipelines and reduce PEFT's advantage from as much as 8.6 points to at most 1.3 points in the other two. Using our revised FFT baselines, we revisit ensembling and report ensembles spanning a range of inference budgets. By ensembling a single revised FFT baseline with small task-specific networks trained from scratch, we achieve a state-of-the-art mean accuracy with at most 2.8{\%} additional inference FLOPs per task. We recommen

---

### [338] OpenFuse: An Extensible, Zero-Retraining Framework for Pathology Foundation Model Fusion

**链接**: https://arxiv.org/abs/2612.43182
**作者**: Shiquan Ai, Jun Shi, Hexiang Mao, Wenhua Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models (PFMs) are evolv-ing rapidly, yet diverse pre-training paradigmsand datasets yield complementary representa-tions with no single model dominating all tasks-motivating extensible multi-PFM fusion. However, existing fusion frameworks rely on fixed,model-specific projections, requiring architec-tural changes and costly retraining to incorpo-rate emerging PFMs. Directly inserting unseenPFMs also degrades performance due to cross-space misalignment, while indiscriminately aggregating raw features compounds model-specific noise and artifacts. To address these challenges, we propose OpenFuse, a zero-retraining, plug-and-play multi-PFM fusion framework with three core components: (1) a weight-shared, dimension-agnostic SequenceEncoder that maps arbitrary-dimensional embeddings into a unified space; (2)a Translator that aligns unseen PFM features in to the base fusion space without retraining; and(3) a Common-Unique disentanglement mechanism that absorbs model-specif

---

### [339] Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction

**链接**: https://arxiv.org/abs/2612.44439
**作者**: Alexandros Benetatos, Ilya A. Petrov, Gerard Pons-Moll, G\"ul Varol
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Images of people interacting with objects are abundant, yet their 3D annotations are scarce and mostly limited to lab captures. Existing approaches to 3D human-object interaction reconstruction either train on these constrained datasets and fail to generalize, or rely on foundation models for initialization followed by typically costly per-image optimization. Our key idea is to trade clean labels and test-time optimization for large-scale noisy supervision. We automatically annotate 1.45M diverse in-the-wild interactions with off-the-shelf foundation models that reconstruct humans and objects independently, and align them through monocular depth estimates. Individually, these labels can be noisy; at scale, they enable training our model "Crumble", which jointly predicts whole-body human and object poses, along with an interaction distance field, from a single image. On the challenging Open3DHOI in-the-wild benchmark, it outperforms all optimization-based and initialization-free learnin

---

### [340] Beyond Invariance: Learning Typed Multiview Representations

**链接**: https://arxiv.org/abs/2612.45388
**作者**: Ashley Leung, Jerred Chen, Jacob Lin, Simon Weber, Ronald Clark
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models provide powerful representations for a wide range of visual tasks. Recent multiview approaches improve their cross-view consistency by enforcing feature invariance across viewpoints. However, this suppresses view-dependent geometric information. In this work, we propose typed multiview representations that explicitly separate invariant and equivariant features. Building on DINOv3, we learn scalar, vector, and tensor features that transform according to different representations of $\mathrm{SO}(3)$. Our training combines dense correspondence supervision for invariant features with Procrustes-based rotation supervision for equivariant features. We evaluate on point correspondence, semantic segmentation, surface normal prediction, and principal curvature anisotropy estimation. Experiments show that explicitly modelling geometric transformation properties improves 3D understanding while preserving multiview consistency.

---

### [341] Versal: Generalizable, Language-Steerable Control Across Every Robot

**链接**: https://arxiv.org/abs/2612.44211
**作者**: LatentVerse Team, Jianke Zhang, Gu Zhang, Ye Wang, Jinlong Wu, Zhen Wei 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural language has become a common interface between people and foundation models, allowing users to set goals, specify constraints, and correct a model's behavior as a task unfolds. As multimodal foundation models become increasingly capable of understanding physical environments and planning complex tasks, we investigate whether we can build a universal action interface between agents and the physical world. In this report, we present Versal, a generalist manipulation model that follows fine-grained language instructions and generalizes across robot embodiments. We use a hierarchical annotation pipeline to describe both task goals and the execution details of atomic actions. To align skills across embodiments, we represent fingertip motion in calibrated head and wrist camera frames, creating a shared action space. We pre-train Versal on 21,000 hours of demonstrations from public robot datasets. Without post-training, a single model controls previously unseen robots and lets users s

---

### [342] DexHarness: Harness Learning for Dexterous Manipulation

**链接**: https://arxiv.org/abs/2612.42300
**作者**: Dongjae Jeon, Hyunseung Kim, Kangwook Lee
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent frontier models have demonstrated the ability to control robots directly without a dedicated action model. However, recent studies have reported limited success on dexterous manipulation tasks that require fine coordination of multiple fingers. In this work, we investigate whether harness learning can improve the dexterous manipulation capabilities of frontier models without updating their weights. Inspired by the training paradigm of foundation models, we introduce DexHarness, an agent harness trained in two stages to support a wide range of dexterous manipulation tasks. During pre-training, a coding agent analyzes execution traces across tasks to develop shared manipulation principles and reusable tools. During post-training, the agent independently develops task-specific strategies in parallel, which are then integrated into a shared skill library. Across all 15 DexBench tasks, DexHarness improves the mean success rate of GPT-6.3 Astra from 44.7% to 76.3%, substantially outpe

---

### [343] S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control

**链接**: https://arxiv.org/abs/2612.45130
**作者**: Chujie Wang, Yuhao Pan, Sibo He, Zien Wang, Wenchao Xu, Xi Chen 等 (7 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously executes actions, S$^2$Ctrl employs an independent VLM for asynchronous lookahead reasoning and a lightweight Cross-Temporal Semantic Alignment (CTSA) module to selectively apply external steering signals based on the current execution state. With both foundation models frozen, S$^2$Ctrl trains only 1.71M parameters, enabling concurrent reasoning and execution without blocking the control loop. Across 10,000 paired episodes on LIBERO and LIBERO-Pro, S$^2$Ctrl improves the average success rate of $\pi_{0.5}$ by 3.31 percentage points across four generalization perturbations -- including an average gain of 7.15 percentage points under

---

### [344] CounterPhys: Benchmarking Physical Intuition in Multi-Mechanism Counterfactual Video Reasoning

**链接**: https://arxiv.org/abs/2612.43170
**作者**: Lijing Luo, Ruizhe Zhou, Kun Xiang, Quanlin Chen, Zijun Wang, Xi Chen 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating intuitive physics in multimodal foundation models is essential for assessing their readiness for embodied intelligence and world modeling. However, existing benchmarks often rely on simplified scenes, narrow physical rules, and coarse video-level judgments. We introduce CounterPhys, a counterfactual video benchmark comprising 1,000 instances (5,000 videos) across ten physical scenario categories in diverse everyday environments. CounterPhys evaluates two complementary dimensions of physical understanding: Intuitive Physical Causality, assessing whether models identify physically justified interaction outcomes, and Physical Process Consistency, examining whether they detect violations in spatiotemporal, rotational, and correspondence dynamics. Each instance pairs a shared pre-interaction clip with one physically valid continuation and four matched-state counterfactual distractors annotated with fine-grained physical mechanisms. Evaluating 22 vision-language, embodied, and wor

---
