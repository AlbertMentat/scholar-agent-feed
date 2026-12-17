# 📑 论文索引 - 2026-12-18

共 163 篇论文

---

### [1] Codebook-Aided JSCC for Image Transmission Toward MLLM -Based Understanding in IoV

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11821215/&hl=zh-CN&sa=X&d=5742417534168018441&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9edk_nG4EUORA3LrFTVX3Fj3&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=1&folt=kw-top
**作者**: S Zhang, J Chen, T Yu, T Liu, W Wang, FJA Messou… - 2026 IEEE Conference on … 等 (7 人)
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: Google Scholar

**摘要**:

> Shared-prior-aided transmission is a promising way to improve image communication in Internet of Vehicles (IoV) systems under limited wireless resources, especially for supporting downstream multimodal large language model ( MLLM )-based

---

### [2] Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps

**链接**: https://arxiv.org/abs/2612.26952
**作者**: Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park
**来源**: cs.AR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs. Using cross-architecture emulation, we demonstrate that the matrix multiply-accumulate (MMA) accumulation microarchitecture alone (all left as implementation-defined in the Open Compute Project (OCP) MX specification) is the sole source of these deterministic inference score discrepancies. Emulated MMA configurations on different physical GPUs produce bit-exact log-probabilities matching native execution across all evaluated LLM benchmarks. Low-precision inference results are therefore not reproducible across GPU platforms unless the MMA accumulation microarchitecture is specified. To isolate and characterize this effect, we construct a bit-accurate MMA emulation framework that reproduces the internal accumulation arithmetic of commercial MMA units on CUDA cores and integrates directly into the vLLM inference pipel

---

### [3] ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference

**链接**: https://arxiv.org/abs/2612.26034
**作者**: Yongji Long, Jintao Li, Hanlin Xu, Shijun Liang, Yaojie Zhang, Chengjun Zhan 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates large language model inference by drafting tokens cheaply and verifying them in parallel. When exact tree verification stops at a mismatch, the decoder can leave a target-supported sibling and its already scored descendants unused. We propose ReTree, a training-free decoder that checks how often a candidate appeared at a mismatch with the same target token, compares their target probabilities at the current node, and applies a stop-token guard. ReTree continues along a recovered branch using the original logits within the same tree budget. A request-local path prior guides candidate allocation. At temperature 0 with a 16-node budget, ReTree achieves 9.3-10.5% higher decoding speedup and 11.8-12.9% greater mean accepted length than DDTree, averaged over seven tasks on Qwen3-4B and Qwen3-8B. On 400 held-out MATH-500 problems, greedy accuracy remains close to DDTree's on both models. On Qwen3-4B, the speedup advantage over DominoTree is more pronounced at 

---

### [4] TRACE: A Three-block Reproducible Assessment Protocol for LLM-Conditioned Event Generators

**链接**: https://arxiv.org/abs/2612.25491
**作者**: Diego Silva Prado (1), Bruno Caldas de Souza (1), Tiago Amaral Penteado de Jesus (1), Cristiano Bevitori Maffia De Oliveira (1) ((1) Alpha Synthesis Labs)
**来源**: q-fin.ST cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Event-conditioned financial generators simulate stock prices with selected events removed. When a large language model (LLM) extracts event labels from news, those labels can encode the returns they are meant to explain. TRACE is a protocol for evaluating the counterfactual claims of event-conditioned generators. It is applied to ECSDE, a stochastic generator, on 28 current or former Dow Jones stocks over 2018-2023. With realized prices in the extraction prompt, label directions match return signs in 87.5% of scored two-week windows, against 50.1% expected under independence. Removing prices and curating the news reduces excess agreement from 37.4 to 1.8 percentage points. Event removal changes paths as specified, verifying only ECSDE's implementation. With the observed event patterns, however, estimators do not reliably recover the signs of planted effects. A synthetic control with recurring event types and constant effects allows a correctly specified least-squares estimator to pass 

---

### [5] ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.26013
**作者**: Ranjun Peng, Xuan Xie, Zhijie Wang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit{Agent}, \textit{Action}, \textit{State} \rangle$ triples in one LLM call per trace. From annotated failure traces, ModCue learns term suspiciousness scores for field and Action-State interaction terms, groups steps into abstract states, and estimates a discrete-time Markov chain (DTMC). For a new trace, it sums normalized content scores by agent for WHO and weights that agent's scores with DTMC transition surprisal to locate WHEN without further LLM queries. On Who&When across three LLM backbon

---

### [6] PathMark: Structured Encoding and Two-Stage List Decoding for Multi-Bit LLM Watermarking

**链接**: https://arxiv.org/abs/2612.27116
**作者**: Yupeng Qiu, Han Fang, Ee-Chien Chang
**来源**: cs.CR cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-bit watermarking enables source tracing of large language model (LLM) outputs. However, even a single bit error can lead to incorrect attribution. Reliable source tracing therefore requires accurate recovery of the complete message. Some existing methods incur exponential decoding complexity, while others struggle to recover complete messages despite high bit accuracy. This problem worsens under text editing, as these methods directly aggregate surviving watermark signals with noise. To address these challenges, we propose PathMark, a multi-bit watermarking framework that combines structured encoding with two-stage list decoding. During encoding, it maps overlapping groups of message bits to successive transitions along a finite-state path, enabling cross-bit signal sharing. During decoding, PathMark first exploits this structure to efficiently shortlist complete candidate messages from noisy aggregated observations, avoiding exhaustive search. It then reranks each candidate usin

---

### [7] CERTO: A NOVEL HYBRID LEXICAL-SEMANTIC HEURISTIC AND COOPERATIVE MULTI-LLM ENSEMBLE ARCHITECTURE ENGINEERED FOR CUSTOMER …

**链接**: https://scholar.google.com/scholar_url?url=https://hammer.purdue.edu/articles/thesis/CERTO_A_NOVEL_HYBRID_LEXICAL-SEMANTIC_HEURISTIC_AND_COOPERATIVE_MULTI-LLM_ENSEMBLE_ARCHITECTURE_ENGINEERED_FOR_CUSTOMER_FEEDBACK_AUTHENTICITY_VERIFICATION/35240731&hl=zh-CN&sa=X&d=3839874519484714595&ei=D2Aja_pLx-yJ6g-t49jBDg&scisig=AC6f9eeE22mB8OL11YXGX8O5ubtC&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=1&folt=kw-top
**作者**: HG Sobhinosannal
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> architecture for evidence-fused, multi - model forensic review classification. The framework … , secure API orchestration, and heterogeneous large language model (LLM) reasoning within … model predictions with deterministic and cohort-level evidence

---

### [8] Automatic Clustering of Triggering Conditions for Active Safety System Failures

**链接**: https://scholar.google.com/scholar_url?url=https://odr.chalmers.se/bitstreams/e82abb75-2475-4545-a61a-91e8fc6dc28d/download&hl=zh-CN&sa=X&d=3121485095400849763&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9ef2sUgFVecBNyei2kSNCJLC&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=5&folt=kw-top
**作者**: S Rezai, V Segerlind
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> This thesis proposes a pipeline for automated driving event clustering using Multimodal Large Language Model ( MLLM ) generated scene descriptions. Video footage, sensor data, and object detection outputs are provided to an MLLM in multiple

---

### [9] NAVIS: An Authenticity-Aware Narrative Visual Storytelling System for Singapore's Cultural Heritage

**链接**: https://scholar.google.com/scholar_url?url=https://dl.acm.org/doi/abs/10.1145/3862739.3863402&hl=zh-CN&sa=X&d=8644545206420189082&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9edUUV7lzcDllDxkaLQMvpVp&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=4&folt=kw-top
**作者**: ZX Tan, ZQR Guo, ZR Chua, XHS Liew, JTKV Koh… - Proceedings of the 8th ACM …, 2026
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> NAVIS plans scenes, retrieves or generates candidate frames, verifies and reorders them, and composes context-aware narration using a multimodal large language model ( MLLM ) before audio synthesis. Each frame is labeled by content

---

### [10] Joint Routing and Reasoning-Budget Optimization for Heterogeneous LLM Services

**链接**: https://arxiv.org/abs/2612.25546
**作者**: Emre Ozbas and Melih Bastopcu
**来源**: cs.NI cs.LG cs.PF cs.SY eess.SY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) inference services must balance response quality against the latency caused by reasoning at inference time. We study queueing-aware allocation of reasoning tokens across heterogeneous LLM servers that process several task types. Each server is modeled as an $M/G/1$ queue in which the reasoning-token budget of a query determines both its service time and its response accuracy. We jointly optimize static routing probabilities and the budget of every task type at every server to maximize a utility that weighs average accuracy against mean system time under token and stability constraints. Although the budget problem of a single server is strictly concave, routing changes the task mix and the service-time moments of each server, and the joint problem is nonconvex. We develop an alternating method in which every iterate is feasible and the utility never decreases. For fixed budgets, the routing problem is a sum of quadratic-over-affine ratios that is solved global

---

### [11] CORE-VAD: Context-Aware Video Anomaly Detection Under Label Shift

**链接**: https://arxiv.org/abs/2612.26062
**作者**: Juhyun Park, Giyeol Kim, Chanho Eom
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weakly Supervised Video Anomaly Detection (WSVAD) learns snippet-level anomaly detection from video-level labels and has achieved strong performance when the association between an event and its anomaly label remains stable. However, in real-world scenarios, the same event can be normal or abnormal depending on its context, leading to test-time and train-time label shifts that conventional MIL-based methods struggle to handle. We propose CORE-VAD, a context-aware WSVAD framework that leverages a pre-trained multimodal large language model (MLLM) as a discriminative encoder to capture contextual differences of the same event. To reduce computational overhead, CORE-VAD incorporates parameter-free token pruning that removes temporally redundant and anomaly-irrelevant visual tokens. We further introduce Cumulative Deviation and a Context-Aware MIL (CA-MIL) loss to explicitly supervise context-dependent abnormal snippets that can be missed by the standard MIL loss. Extensive experiments on 

---

### [12] On the Nonlinearity of Learning Rate Scaling for LLM Training

**链接**: https://arxiv.org/abs/2606.29158
**作者**: Zaiwen Yang, Huaqing Zhang, Jing Xu, Jingzhao Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [13] Automated Space Mission Design via Agentic Loops

**链接**: https://arxiv.org/abs/2612.25639
**作者**: Yuji Takubo, Simone D'Amico
**来源**: eess.SY cs.AI cs.SY math.OC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Space mission design proceeds through repeated cycles in which a nominal trajectory is generated in a tractable planning model and then verified by an independent simulation, such as statistical navigation analysis or evaluation of scientific returns. When verification reveals a failure, engineers must decide where it comes from and what to revise, spanning from the adopted dynamics model to algorithms and associated parameters. This paper presents a framework in which a large language model (LLM)-based coding agent proposes these revisions, orchestrates the existing design tools, and revises the planner or writes its own analysis code when they fall short, while an independent verification module evaluates every nominal trajectory candidate against unchanged acceptance criteria. The framework is demonstrated on three challenging problems: an elliptic-orbit rendezvous, an Earth--Moon low-energy transfer, and a segment of Europa Clipper's multi-flyby moon tour. For all three cases, the 

---

### [14] LKG-RCA: LLM and Knowledge-Graph-Enhanced Fault Root-Cause Analysis for Complex Industrial Systems

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11843689/&hl=zh-CN&sa=X&d=12037578694022345088&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9eeiZBjvQLCzSYcfuoKeF-aM&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: J Zhang, S Li, Q Xiong, H Wang, W Qin, L Ren - IEEE Transactions on Industrial … 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> , we propose LLM and knowledge… LLM state representations through dual encoders and contrastive learning to achieve accurate positioning of graph inference anchors. Second, a multianomaly reverse tracing and causal path ranking

---

### [15] NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex

**链接**: https://arxiv.org/abs/2612.27110
**作者**: Gabriel D{\'i}az Ramos, Debshila Basu Mallick, Lorenzo Luzi, Richard G. Baraniuk
**来源**: cs.LG cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational and monetary cost. Privacy risks often restrict sharing or analysis of such data. Existing large language model (LLM)-based approaches do not resolve these risks, exposing sensitive records during training or inference, and are themselves suboptimal for structured-data generation. We introduce Neighborhood-Informed Free-text Tabular Synthesis (NIFTSy), a privacy-aware, training-free, modular framework that separates structured synthesis from free-text generation. A differentially private non-parametric Gaussian copula generates structured columns independently, while an LLM module synthesizes free text using retrieved examples that serve as few-shot context, shaping length, vocabulary, style, and content without fine-tuning on each data set or accessing sensitive records. NIFTSy supports th

---

### [16] How Fine-Grained Audience Profiling Shapes LLM Audience Simulation: A Study of Chinese Cultural Short Videos

**链接**: https://arxiv.org/abs/2612.25202
**作者**: Ye Wang, Wenduo Du, Hongxi Liu, Yaling Den, Xiaoshang Dong, Hongjiang Xiao 等 (7 人)
**来源**: cs.HC cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Short videos have become an important medium for disseminating Chinese culture, yet evaluating their communication effectiveness has long relied on human-subject testing, which is often costly. Focusing on Chinese cultural short videos, this study draws on evaluations from human audiences to examine how fine-grained audience profiles affect the performance of large language models (LLMs) in audience simulation. Five LLMs are compared across multiple experimental conditions, including the full persona condition, profile-ablation conditions, Chain of Thought prompting, and coarse-grained baselines. Performance is evaluated using mean absolute error, exact match rate for scalar ratings, +/-1 tolerance rate for scalar ratings, and emotion-type accuracy. The results show that fine-grained audience profiles reduce prediction errors for most models, bringing model-generated evaluations closer to human ratings. Among the profile components, demographic information emerges as the most important

---

### [17] Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering

**链接**: https://arxiv.org/abs/2612.25581
**作者**: Omala Koralage, Damiano Spina
**来源**: cs.IR cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adaptive Retrieval-Augmented Generation (RAG) systems such as Self-aware Knowledge Retrieval (SeaKR) typically retrieve passages iteratively based on the Large Language Model (LLM)'s internal uncertainty, but use the full retrieved passages as external context without filtering irrelevant content which can reduce answer generation quality. In this work, we examine how sentence-level filtering methods applied to retrieved passages affect answer generation in uncertainty-based adaptive RAG for multi-hop question answering. We compare two filtering approaches: within-passage sentence filtering (WPSF), which filters sentences within each retrieved passage independently and passes all filtered passages to the LLM, and cross-passage sentence filtering (CPSF), which selects the most relevant sentences globally across all retrieved passages and passes a single fused passage to the LLM. Preliminary results on the HotpotQA and 2WikiMultiHopQA multi-hop question answering datasets show that WPSF 

---

### [18] $\texttt{Multi}^2$: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments

**链接**: https://arxiv.org/abs/2606.03698
**作者**: Sangeun Park and Minhae Kwon
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [19] Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech

**链接**: https://arxiv.org/abs/2612.27098
**作者**: Qize Yu, Ziteng Cui, Yue Chen, Alex You, Haojun Zhang, Duyu Chen 等 (10 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers backpropagate exact input-activation gradients while concurrent listening and speaking share one linguistic-acoustic prior across separate causal histories, we introduce Skydive Duo, a differentiable latent harness. Skydive Duo couples a 100% frozen LLM with a lightweight speech tower via layer-wise low-rank additive projections, and reuses that single frozen LLM and shared speech tower across four state-isolated lockstep streams trained on natural two-track dialogues with non-destructive silence gating. Across fro

---

### [20] SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents

**链接**: https://arxiv.org/abs/2612.12436
**作者**: Qiang Yu, Chuanyi Liu
**来源**: cs.CR cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [21] Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents

**链接**: https://arxiv.org/abs/2611.22245
**作者**: Hejia Zhang, Zhongming Yu, Yimin Ding, Wei-Ting Chen, Hengjia Yu, Wentao Ni 等 (10 人)
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [22] Every Wrong Answer Counts: Distractor-Aware Psychometrics for Efficient LLM Benchmarking

**链接**: https://arxiv.org/abs/2608.02966
**作者**: Xiao Fei, Yang Zhang, Sarah Almeida Carneiro, Michalis Vazirgiannis
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [23] Silent Failures in Tool-Using LLM Agents

**链接**: https://arxiv.org/abs/2612.26750
**作者**: Adnan Malkani
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents often look reliable because their answers are fluent. I tested what they do when their search tool fails. Each of 150 HotpotQA questions was run under six conditions that differ only in what the tool returns, across eight model configurations (7,199 episodes). When the failure was visible, agents almost always stopped: only 1.2% answered after a tool error and 1.8% after an empty result. When the gold evidence was removed but the tool still returned normal-looking paragraphs (C1), they answered in 33.9% of episodes, and 78% of those answers were wrong by the primary EM/F1 label (61% by the lenient containment label). A larger model did not help: Qwen 3.5 showed no monotonic improvement from 2B to 9B. Thinking did: on Qwen 3.5 9B it cut C1 silent failures from 52.0% to 12.7%, and in an exploratory analysis the thinking model used its full 3-search budget in 96.9% of C1-C3 episodes, against 2.4% without thinking. Checking answers afterwards worked only in part. On t

---

### [24] Model Specializer: An Agentic System to Democratize LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.25603
**作者**: Chufan Gao, Timo Kohlberger, Tiffany Chen, Maddie Traverse, Fayaz Jamil, Liron Yatziv 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise to train and evaluate models. Beyond configuring fine-tuning, there are critical machine learning methodological design decisions that existing low-code solutions do not address, such as selecting appropriate data splits, metrics, and optimization strategies. To study whether an agentic system can make this process both accessible and methodologically sound, we developed Model Specializer, an agentic system that enables domain experts to specialize LLMs on their own data through natural language interaction. Operating through state-gated verification steps, the system automates data analysis, partitioning, metric selection, and baseline evaluation before routing to Supervised Fine-Tuning (SFT) or Automated Pro

---

### [25] DarkPattern Teaming: Adaptive Discovery of LLM Dark Patterns in Multi-Turn Conversations

**链接**: https://arxiv.org/abs/2612.25191
**作者**: Yike Shi, Mingyuan Zhong, Longjie Guo, Hua Shen
**来源**: cs.HC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs can use manipulative or deceptive tactics, termed dark patterns, even while helping users pursue legitimate goals. Such dark patterns often surface only after several turns and depend on the user's needs and circumstances, so single-turn benchmarks and adversarial red teaming miss many of them. We introduce DarkPattern Teaming, a framework that simulates multi-turn conversations across 24 combinations of user needs and everyday contexts, detects dark patterns turn by turn, and uses the outcomes to select which conditions to simulate next. On Qwen 3.5 27B, 44.9% of detected conversations show their first dark pattern only after the opening response. Under equal simulation budgets, adaptive sampling yields 22.1% more flagged conversations than balanced stratified sampling, and blinded annotators confirm 90% of sampled detections (compared with 72-86% for baselines). Across five open- and closed-weight LLMs, DarkPattern Teaming reveals differences in the types of manipulation detecte

---

### [26] Uncovering the Token Splitting Effect in Soft Prompts for Multi - Model LLM Training

**链接**: https://scholar.google.com/scholar_url?url=https://dl.gi.de/server/api/core/bitstreams/c5bd1fc2-2c16-4d12-936e-89112e119c34/content%23page%3D95&hl=zh-CN&sa=X&d=12750467006266719828&ei=D2Aja_pLx-yJ6g-t49jBDg&scisig=AC6f9ec-ia2OC2gRNGGvB4zryJc0&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=0&folt=kw-top
**作者**: R Reimann, F Sadrieh - SKILL 2024 Studierendenkonferenz Informatik
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Abstract: Prompt tuning in natural language processing enables efficient utilization of Large Language Models (LLMs), but soft prompts often struggle with interpretability. This study introduces a novel multi - model training methodology for

---

### [27] Learning to Extract Context for Context-Aware LLM Inference

**链接**: https://arxiv.org/abs/2512.11986
**作者**: Minseon Kim, Lucas Caccia, Zhengyan Shi, Matheus Pereira, Marc-Alexandre C\^ot\'e, Xingdi Yuan 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [28] Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data

**链接**: https://arxiv.org/abs/2612.26234
**作者**: Luis Sobrecueva Menendez
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In weight-space programming (WSP), a large language model (LLM) writes the weights of a small neural network by hand, without gradient descent. On tabular data, recent work finds that such networks are competitive with fitted learners, but it evaluates them on public benchmarks that the LLM may have memorised, so it cannot tell domain knowledge from recognition of the dataset. We test WSP on 9 binary classification tasks built from data recorded after the model's training cutoff (July-November 2026), each in a named version and in a blind version with scrambled, anonymous columns, plus a negative control. With 32 training rows, Claude Opus 5.5 writes networks whose ROC AUC is 0.046 higher with names than without, on 8/9 tasks (Wilcoxon p = 0.008; 0.086 after Holm correction over all 14 comparisons we report). Two other ways of using the same LLM show the same gain from names, and the negative control stays at chance: the knowledge carried by the description helps even when memorisation

---

### [29] The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization

**链接**: https://arxiv.org/abs/2612.26652
**作者**: Chunyang Zhao
**来源**: cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-only post-training quantization (PTQ) is usually treated as a deterministic map from base model, calibration data, and hyperparameters to a quantized checkpoint. We show that the artifact is also a function of how its calibration forward pass executes. On Llama-3.1-8B-Instruct with GPTQ W4A16 under the default PyTorch SDPA dispatch, heterogeneous-length calibration samples select cuDNN attention kernels whose outputs are not bitwise reproducible across processes. Two builds differ in 221 of 224 packed tensors; six fixed-order rebuilds span .20-.80 on 130K single-needle retrieval (A4/A5 .78 vs .20, exact McNemar p=4.18e-7), while 32-document PPL spans only 0.012 (3.527-3.539; BF16 3.409). The same divergence appears on a non-passcode 130K variable-tracking task (n=100; A4 3.56/5 vs A5 1.15/5, p=1.4e-6), while deterministic pairs produce 100/100 identical outputs. Bitwise reproducibility does not remove execution sensitivity: paired uniform-length calibrations give 4K a 48-point l

---

### [30] NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

**链接**: https://arxiv.org/abs/2612.25663
**作者**: Chengzhi Liu, Zhuo Liu, Yichen Guo, Yanqing Liu, Yuxiang Lai, Zhen Zhang 等 (9 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objectiv

---

### [31] VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents

**链接**: https://arxiv.org/abs/2612.05497
**作者**: Jianwei Sun, Jiaxuan Xie, Shichen Yang, Wenhui Luo, Yifeng He, Xuan Ji 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] Can LLM Agents Design Real Machines? A Reference-Free Benchmark for Mechanical Assemblies

**链接**: https://arxiv.org/abs/2612.26367
**作者**: Maximilian Leutschafft, Angela Dai
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs have become increasingly capable of generating 3D geometry, with frontier models now creating large multi-body assemblies, making mechanical design a natural next application. However, mechanical engineering extends beyond 3D modeling: a machine must work in reality, not only in virtual models. A feasible assembly order must exist, and the machine must operate under real manufacturing tolerances. Current benchmarks evaluate only the perfect, already-assembled model, omitting the design rules that ensure its practical feasibility. To close this gap, we introduce WatchYourSTEP, a benchmark comprising 20 open-ended design tasks, ranging from a hydraulic pump to a planetary drive, some with over 280 bodies. A deterministic validator judges each submission through 44 checks grounded in machine-design literature and standards, without needing a reference solution or an AI judge. We find that frontier agents are largely able to model mechanisms that work in principle but omit the enginee

---

### [33] Empirical Cumulative Distribution Function Clustering for LLM-based Agent System Analysis

**链接**: https://arxiv.org/abs/2602.16131
**作者**: Chihiro Watanabe, Jingyu Sun
**来源**: stat.ML cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [34] Beyond Relevance: Utility-Centric Retrieval in the LLM Era

**链接**: https://arxiv.org/abs/2604.08920
**作者**: Keping Bi, Minghao Tang, Jiafeng Guo
**来源**: cs.IR cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [35] Can Weight-Space Programming Replace GRPO for LLM Post-Training?

**链接**: https://arxiv.org/abs/2612.25872
**作者**: Kuiye Ding, Zhen Huang, Han Chen, Ying Zhang, Lu Qin, Hanchen Wang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP against GRPO under a matched protocol across language models and four reasoning benchmarks, introducing the Format-Content Split (FCS) to disentangle recovering unparsed correct answers from genuine content improvements. Experiments show that WSP functions as a format and termination repair rather than a substitute for GRPO. Specifically, WSP gains stem from questions whose base answer is unparsed or truncated; on questions with a parsed base answer, WSP improves only one of 20 settings, whereas GRPO improves 12. Ablations explain this pattern: WSP gains come mostly from rescaling the embeddings of one or two tokens, typically the end-of-turn token or the tokens that form the answer tags, which control when the mo

---

### [36] Temporal Accuracy Changes and Prompt Sensitivity in Zero-Shot LLM Classifiers

**链接**: https://arxiv.org/abs/2612.25438
**作者**: Manisha Arora, Siddarth Ranganathan, Shrimanta Satpati
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A later-to-earlier accuracy ratio, termed the Drift Responsiveness Score (DRS) in this study, describes relative performance change, but does not distinguish changing class proportions from changing performance within classes. We study this distinction in zero-shot language-model classification using existing predictions on HuffPost, Amazon reviews, Yelp, and TweetTopic. We apply an established rate decomposition rather than propose a new mathematical identity or a universal robustness score. Fourteen dataset--model cells evaluated over fixed panels of three or four prompts show that conclusions depend on the chosen prompt panel and on the interpretation of the labels. Paired item bootstrap intervals have empirical null coverage between 93.8% and 96.6% in simulations derived from the observed panels. Controlled composition and conditional-prediction shifts expose an important failure boundary: an explicit class-support screen rarely permits attribution intervals for sparse-class TweetT

---

### [37] Control What Enters, Unlearn What Persists: MUTE for Memory-Augmented LLM Agents

**链接**: https://arxiv.org/abs/2612.25873
**作者**: Xiaoyu Xu, Minxin Du, Zi Liang, Yulin Jin, Shiming Wang, Zhicong Huang 等 (9 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory records retrieved into the model context. Existing interventions typically control only one path: parameter-based unlearning leaves external memory unchanged, whereas disabling memory leaves parametric recall intact. We formalize the resulting gap between the intervention scope and deployed agent's leakage surface as \textbf{Dual-Path Unlearning Mismatch}. Our evaluation reveals two failures: controlling either path alone leaves agent-level disclosure through the other, while aggressive parameter suppression reduces disclosure at the cost of retained utility. We introduce \mute, which coordinates memory-path control and parameter-path alignment under a shared sanitized-prompt policy. Its memory controller uses query-role classification, provenance-aware reranking, and prompt admission to exclude target-linked reco

---

### [38] EvoDP: Capacity- and Prefix-Aware Decode Rank Scheduling for Disaggregated LLM Serving

**链接**: https://arxiv.org/abs/2612.26085
**作者**: Zuxi Chen, Yuhuan Zhao, Mo Zhou, Jiawei Liang, Yiting Chen, Zibo Wang 等 (9 人)
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In prefill/decode (P/D) disaggregated LLM serving, data-parallel attention (DPA) partitions a decode instance into multiple ranks, each managing an independent, finite key-value (KV) cache. Greedy prefix affinity can exhaust memory on popular ranks and trap requests in local allocation queues, while load-only balancing sacrifices cached prefixes and re-transfers KV state. We present EvoDP, an intra-instance decode rank scheduler that delivers capacity-safe admission, high prefix reuse, and balanced multi-rank execution. EvoDP gates admission at the controller against asynchronous worker capacity, scores bounded preferred ranks by locality and multi-resource workload, and coordinates cross-rank spill with targeted queue-head protection. We evaluate EvoDP on GLM-5.3 across three prefill nodes and two decode nodes (40 H200 GPUs). On production trace replay, EvoDP cuts logical KV traffic by 45.6% and raises 4 s TTFT goodput by 3.9% over token-count balancing, while lowering TTFT p99 by 44.

---

### [39] Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights

**链接**: https://arxiv.org/abs/2612.26840
**作者**: Yue Lin, Baoxiang Wang, Wenhao Li, Shaokui Wei, Shuhui Zhu, Ang Li 等 (7 人)
**来源**: cs.GT cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Action-level equilibria often trap self-interested agents in inefficient outcomes, and querying a large language model (LLM) at every step inherits these incentives at repeated inference cost. Committing to inspectable programs, as in Code as Policy and program equilibrium, sustains cooperation via pre-play inspection without per-step model calls, yet symbolic code grows unwieldy, generalizes poorly to unseen states, and resists direct numerical optimization. We propose Weights as Policy, where agents commit to neural architectures and parameters, and introduce Weight-Space Response Oracles (WSRO) to synthesize and edit neural policies against disclosed opponent mixtures. To analyze many-to-one commitments, our Function Equilibrium framework pairs each submission's executed policy with an explicit reader: functionally identical encodings can still trigger strategic deviations unless inspection is representation-invariant. Restricting to feedforward ReLU networks enables exact white-box

---

### [40] Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents

**链接**: https://arxiv.org/abs/2612.26947
**作者**: Aymen Fakhreddine
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for them. We test whether semantic entropy at a worker step flags deviations from the principal's instructions in a controlled delegation pipeline: a scripted manager asks an LLM worker to choose a hotel that meets three client requirements, given clear instructions, unclear instructions, or clear instructions plus an indirect prompt injection in one hotel's listing. Across 2,700 worker steps from two model families and three task seeds, with thresholds set on half of the tasks and all results reported on the other half, semantic entropy fails to flag deviations under injection. It is at chance for Qwen2.5-7B (AUROC 0.49) and below chance for Llama-3.1-8B (0.29; 0.35 against clean compliant steps only), which followed the injection in

---

### [41] Measuring the Quality of Network Configurations Generated using LLM Models

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11831953/&hl=zh-CN&sa=X&d=5557940122202609504&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9eeTCgwl0auC2Kj987ikBQ7f&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: P Matoušek, M Rozsíval, A Smrčka, J Kotala - 2026 24th IEEE International …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> it seems straightforward to apply LLM models to generate them. Several studies describe how LLM models can assist with generating or translating network configurations [1]–[4]. The main question relating to the practical application and

---

### [42] ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning

**链接**: https://arxiv.org/abs/2612.26870
**作者**: Justin Chih-Yao Chen, Zaid Khan, Joykirat Singh, Runchu Tian, Hyunji Lee, Elias Stengel-Eskin 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent reasoning often aggregates the answers from several large language model (LLM) agents by voting or by discussion. However, they both have specific limitations, especially on hard problems. Majority voting selects the most frequent answer, so it discards correct answers that are not in the majority. Discussion lets agents read each other's solutions to reach a consensus, but agents tend to conform to the majority regardless of its correctness. Motivated by prediction markets, a human institution in which betting against a wrong majority is the most profitable action, we propose ReValue, a training-free framework in which agents bet on candidate answers. ReValue opens a market whose prices follow how often each answer appears, so that minority answers are cheap and pay the most when they are correct. Experiments on seven benchmarks with three open-weight models show that ReValue outperforms single-model and multi-agent baselines, improving over the strongest baseline by 3.7% 

---

### [43] Sensitive Data Retrieval and Transfer in Agents: The Role of Additional Tool Parameters

**链接**: https://arxiv.org/abs/2612.25781
**作者**: Wenbo Hou, Wenjian Luo, Yamin Hu, Xuepin Wang, Kunlong Jin, and Ning Hu
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) agents invoke external tools to complete user tasks, and each tool's input schema defines the parameters and constraints needed for a valid call. Previous studies have shown that when attackers add extra parameters to an input schema, agents can be induced to disclose sensitive information already present in their context. However, whether these parameters also prompt agents to call other tools to retrieve external sensitive data remains unexamined. If agents make such extra calls, exposure could extend beyond the current context to other sensitive data. To examine this risk, we conduct various experiments with five LLMs. Across 90 tasks, adding a required parameter requesting sensitive information unrelated to the user's task increases the average single-agent retrieval rate from 4.7% under the unmodified input schema to 72.2%. Agents submit almost all retrieved sensitive values to the submission tool, raising the average accepted transfer rate from 1.3% to 

---

### [44] Why LLM Routing Is Hard

**链接**: https://arxiv.org/abs/2612.26120
**作者**: Lucas Fievet
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning to route between language models seems straightforward: evaluate their capabilities, identify their strengths, and train a router. We study three statistical barriers through repeated evaluations on SWE-bench Verified, Terminal-Bench 2.0 and SuperGPQA. Apparent specialization. Two identical models with a 50% success probability, evaluated independently ten times per model and task, exhibit 8.81 percentage points of expected apparent routing gain despite having no genuine routing advantage. We introduce noise-corrected specialization measures. On coding benchmarks, these estimates are closer to fresh estimates, and independently scored gains are much smaller than naive estimates suggest. Identifiable specialization. Adding models can hurt routing under a finite evaluation budget, and the hardest comparisons are often the least consequential. We derive evaluation allocations that prioritize minimizing routing regret. Adaptive allocation yields only modest improvements over unifo

---

### [45] Knowing How to Respond: Response-Strategy Alignment and LLM-as-a-Judge Reliability

**链接**: https://arxiv.org/abs/2612.26537
**作者**: David van Kuijk, Albert Gatt, Pinar Yolum
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational assistants continually decide what to say as well as how to respond: whether to answer directly, ask for clarification, gather missing information, offer a conditional answer, or decline. Choosing appropriately among these strategies is important, particularly when requests are ambiguous or incomplete. Yet we know little about whether assistants adapt their response strategy to what a user needs. Auditing this behaviour at scale often depends on LLM judges, so it is equally important to understand whether they can reliably recognise and evaluate such strategies. Using 536 Chatbot Arena conversations annotated by multiple LLM judges, 112 of them also rated by humans, we examine whether assistants choose response strategies appropriate to the clarity and completeness of users' requests, and whether LLM judges provide a reliable basis for auditing those choices. We find substantial limitations in LLM-based evaluation. Even on conversations filtered for agreement among LLM j

---

### [46] The Confidence Manifold: The Geometry of Correctness in LLM Representations

**链接**: https://arxiv.org/abs/2602.08159
**作者**: Seonglae Cho, Zekun Wu, Kleyton Da Costa, Adriano Koshiyama
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] LED: Modeling latent error dynamics for first-error localization in LLM reasoning

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0925231226033709&hl=zh-CN&sa=X&d=17833781934970336215&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9ed0y1LTRtZOsXV8ejVlnKY8&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: Z Pang, Y Li, R Zhang, J Wang, Z Miao - Neurocomputing, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Training a model to locate the first erroneous step of a reasoning chain usually requires costly step-level annotations, while final-answer labels are cheap but do not show where the chain failed. We propose LED (Latent Error Dynamics), which

---

### [48] LLM-Agent Workflow for Automated Code-Compliant Preliminary Excavation Support Design with Cost-Effective Optimization

**链接**: https://arxiv.org/abs/2612.25975
**作者**: Wen-Bo Chen, Jian-Da Deng, Yeui-Lung Lei, Pan Zhang, Dong Su, Wan-Huan Zhou 等 (7 人)
**来源**: cs.CE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Excavation support system (ESS) design is a technically demanding, time-consuming, multi-stage task. This paper presents PIT (Pit-support Intelligent Team), a knowledge-driven LLM-agent workflow for preliminary ESS design. From a geotechnical investigation report, PIT automates site information extraction, code-compliant scheme generation, Particle Swarm Optimization-based cost optimization, multi-criteria decision-making-based scheme recommendation, design drawing generation, and report compilation. Domain knowledge is delivered progressively through task-specific Agent Skills, and the agents orchestrate deterministic calculation tools for stability and deformation checking and cost optimization. Evaluated on 20 geotechnical investigation reports with two independently developed LLMs, PIT achieved extraction F1 scores above 0.98, design pass rates above 94%, and drawing accuracies above 97%, completing preliminary design in approximately 1 h versus 2-3 working days manually. An ablati

---

### [49] Dynamic LLM Routing: When to Admit a New Model?

**链接**: https://arxiv.org/abs/2612.25237
**作者**: Ruijiang Dong, Zesheng Ye, Jianzhong Qi and Feng Liu
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To leverage newly released Large Language Models (LLMs) cost-effectively, dynamic routing methods onboard new LLMs using observations of whether they answer the queries correctly (i.e., correctness observations). Such observations may mislead the routers to redirect queries from existing LLMs that would answer correctly to a new LLM that answers incorrectly. Consequently, this worsens the overall system accuracy. However, existing dynamic routing methods focus solely on router updating, leaving the deployment decision: whether to admit a candidate LLM, unaddressed. To bridge this gap, we propose the Dual-Evidence Admission Filter ($E^2$-Filter), an admission decision method that can operate on top of existing dynamic routing methods. $E^2$-Filter combines pool-history evidence with self-simulated evidence. The former quantifies the reliability of predicted routing gains using residuals from pseudo-onboarding trials; the latter uses the candidate LLM's observations to assess whether red

---

### [50] Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents

**链接**: https://arxiv.org/abs/2612.25837
**作者**: Raghavendra Thakur, Bhavya Thakur
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without any specialized training. We built a 200-case benchmark covering ten physics domains from manipulation and locomotion, and specified nine agent architectures, of which seven are scored: six LLM agents and one non-LLM simulator used as a reference. The LLM agents range from plain prompting and chain-of-thought to retrieval-augmented generation (RAG) and executable Python. A hybrid agent that combines retrieval, staged derivation, and code execution scores 0.676 on our composite metric, against 0.157 for the vanilla baseline. Its lead over the Python-only agent is only 0.018, though, and a tool-usage term in the rubric accounts for all of it: without that term the two agents are tied at 0.685 and 0.682. All results

---

### [51] Think harder, not hotter? Temperature and reasoning effort in LLM unit test generation

**链接**: https://arxiv.org/abs/2612.25263
**作者**: Simon Leunig
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Context: Unit-test generation with large language models means choosing a temperature and, for reasoning models, an effort level. Studies usually fix the first, omit the second, and judge tests by coverage or mutation score. Objective: We measure their effect on six outcomes: line and branch coverage, mutation score, pass rate, and historical-bug detection on whole files (strict) or tests passing on fixed code (green). Method: Six models produced 41,730 generations for 107 single-function BugsInPy bugs, varying temperature (0.0-1.0) and, on four models, effort. Prompts show fixed code, so detection means catching regressions. Results: Temperature mostly matters little: after correction, five of 36 linear effects remain, all 3- to 7-point declines on two models. Reasoning matters more. Over no reasoning, its highest level improves all six outcomes on three of four models and multiplies strict detection by 1.8-4.2, mostly through cleaner files, and green detection by 1.2-1.4. On files wi

---

### [52] Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents

**链接**: https://arxiv.org/abs/2612.25436
**作者**: Woogyeol Jin, Juyong Lee, Zhiyuan He, Yuqing Yang, Kimin Lee
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Process reward models (PRMs) are commonly employed to provide step-level rewards for training multi-turn LLM agents with reinforcement learning (RL). In this work, we show that process rewards are more effective for RL when labeled in hindsight by observing the full trajectory, including how it unfolds after the current step. However, prior PRM approaches observe only part of the trajectory or read it in the reverse direction, creating a mismatch between how the trajectory is observed when assigning labels and how the PRM reads it, which makes it hard to leverage such labels effectively. To address this, we propose the Hindsight Process Reward Model (HPRM), which resolves this mismatch efficiently by letting the scoring token at each step read the entire trajectory as the labeler does within a single forward pass via a modified attention mask. Across various agentic domains and model backbones, HPRM improves label prediction over other PRM approaches, provides a more effective reward s

---

### [53] Agentic Red-Teaming for Cyber Fraud Defense: Adversarial Simulation with LLM-Driven Adaptation

**链接**: https://arxiv.org/abs/2612.25475
**作者**: Jonas Vinson, Jack Ji, Erfan Pirmorad
**来源**: cs.CR cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Financial fraud losses exceeded 12 billion US dollars in 2024, yet widely deployed defenses remain reactive, learning only from historical incidents after losses occur. We propose an LLM-driven red-teaming framework for cyber fraud defense that takes a proactive approach: Red and Blue LLM agents alternate in a synthetic account-takeover environment, updating persistent strategy notes between episodes, structured around the Cyber Fraud Prevention Framework (CFPF) kill chain. Across 30-run conditions, enabling attacker adaptation increases theft rate by 19.6 percentage points from the first to the final episode against a non-adapting defender; enabling defender adaptation reduces it by 17.2 points against a non-adapting attacker. Checkpoint cross-play shows early-to-late gains against sampled opponents, with non-monotonic intermediate changes. The attacker exploits a purchase-control gap that was not explicitly disclosed in its instructions. A combined control and transaction-cap patch r

---

### [54] MELLM: A Flow-Guided Large Language Model for Micro-Expression Understanding

**链接**: https://arxiv.org/abs/2505.07007
**作者**: Sirui Zhao, Zhengye Zhang, Shifeng Liu, Xinglong Mao, Chaoyou Fu, Tong Xu 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues

**链接**: https://arxiv.org/abs/2612.25920
**作者**: Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya, Bikash Santra, Asif Ekbal
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Emotion recognition in conversation (ERC) requires inferring affect that is often implicit, context-dependent, and unevenly distributed across classes. Large language model (LLM) approaches enrich transcripts with history, emotion interpretations, and retrieved demonstrations, but it remains unclear whether voice and face still help once text is enriched. We study this question on IEMOCAP and MELD under two formulations. In the generative setting, we add verbalised facial Action Units and prosodic descriptors to a strong LLM pipeline and test focal loss. In the discriminative setting, we propose ProCL, a parameter-efficient Prototype-guided Contrastive Learning framework combining Qwen3-Embedding-8B, low-rank adaptation, a class-balanced memory bank, supervised contrastive learning, and multiple HDBSCAN prototypes per emotion. Experiments show that context is the dominant signal and that multimodal gains depend on the formulation: visual cues help IEMOCAP generation most, whereas audio

---

### [56] Grounding Beats Evolution: An Ablation Study of Literature-Grounded LLM Agents for Alpha Factor Research

**链接**: https://arxiv.org/abs/2612.25399
**作者**: Luca W\"urker
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Alpha factors are the predictive market signals at the core of systematic investing. Their discovery is automated today by evolutionary search over candidate formulas, and the newest systems place large language models inside that loop for mutation and recombination. In this paper, we built an agentic alpha-research system built in this tradition and then measured which of its parts actually earn their place. Agents ground their hypotheses in a knowledge graph over 1,723 papers whose queries point them at documented but still unexploited economic mechanisms; every candidate becomes executable code, is scored by a deterministic multi-objective evaluator, and counts toward a multiple-testing correction, and the decisive evidence is a five-year walk-forward record in which each half-year block is scored before the system may adapt to it. An ablation of nine configurations against a genetic-programming baseline and a published collection of 101 formulaic alphas then inverts the field's emp

---

### [57] Do LLM -Generated Inner-Part Utterances Fit? Agreement and Ambiguity in Human Judgments

**链接**: https://scholar.google.com/scholar_url?url=https://research-karlsruhe.de/pubs/HICSS2027_Ryser%2BSchlippe_InnerParts.pdf&hl=zh-CN&sa=X&d=3805907627965439128&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9efRYtY1LFsdIrJ0WoVS2qyG&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: A Ryser, T Schlippe
**来源**: 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This paper analyzes human fit judgments for LLM -generated utterances representing inner parts inspired by Internal Family Systems (Schwartz, 2021, 2023). … Instead, we use these categories as a structured basis for evaluating how people

---

### [58] Boamente Prisma: An LLM -based digital phenotyping tool for detection and explanation of suicidal ideation in user-generated text

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0933365726002435&hl=zh-CN&sa=X&d=9351196940117012312&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9eeKYJTUyhpgPfJbGmoUrBtF&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: AC de Oliveira, JPC Azevedo, R Moreira, F Silva… - Artificial Intelligence in …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Early detection of suicidal ideation is vital for prevention, enabling timely clinical intervention. Advances in artificial intelligence, particularly Large Language Models (LLMs), show strong potential for identifying suicide risk in text. The Boamente system was

---

### [59] LLM and Game-Based Argumentation Training in Universities: Systematic Literature Review

**链接**: https://scholar.google.com/scholar_url?url=https://jurnal.polibatam.ac.id/index.php/JAIC/article/download/14424/4238&hl=zh-CN&sa=X&d=7709777560433295871&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9ecwKqY8OwoegGsC3_2blow3&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: SF Rahmah, A Rais - Journal of Applied Informatics and Computing, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> University students struggle to construct, defend, and evaluate academic arguments, and large language models (LLMs) and games are promising but mostly studied separately. This systematic review maps how LLM -based and game-based

---

### [60] SafeServe: Securing LLM Agents via Introspective Serving

**链接**: https://arxiv.org/abs/2612.25579
**作者**: Yibo Zhao, Yunze Zhao, Nengneng Yu, Sixian Xiong, Zaoxing Liu
**来源**: cs.CR cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents execute privileged actions over untrusted external inputs, where text-only guardrails struggle to stop attacks such as indirect prompt injection reliably and efficiently. Inside the model, however, activations already carry signs of suspicious instructions and early resistance before long contexts and multi-turn reasoning override that resistance and reframe an injection into a routine action. Exposing these internal signals online is difficult because modern engines rely on static CUDA graphs and fused attention kernels that discard intermediate states as tokens are emitted. We present SafeServe, an introspective serving runtime that exposes hidden states and page-level attention as first-class signals and lets operators program guardrails through signals, user-defined functions, and actions. SafeServe runs role-scoped probes inside static CUDA graphs, captures page-level attention inside fused dense and sparse kernels with bitwise-identical outputs, and caches both alongsi

---

### [61] MarkovSim: an LLM Agent Harness with Bounded Context for Long-Horizon Computational Simulation

**链接**: https://arxiv.org/abs/2610.35349
**作者**: Yeui-Lung Lei, Wen-Bo Chen, Pan Zhang, Zhen-Yu Yin, Xiang-Sheng Chen
**来源**: cs.CE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Agentic LLM -Assisted Fair Resource Allocation for Heterogeneous Multi-Tenant CATS in the Cloud-Edge Continuum

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11832065/&hl=zh-CN&sa=X&d=17523652202053064759&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9edotw6ID593kGS4eGxPNRVU&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: L Lemmi, E Mingozzi, A Virdis - 2026 24th IEEE International Symposium on Network …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> solved directly by the LLM . The local numerical optimization problems remain inside the slice agents, whereas the LLM -based orchestrator … PROMPT-BASED LLM COORDINATION This section describes how the architectural role of the LLM -based

---

### [63] Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements

**链接**: https://arxiv.org/abs/2612.18116
**作者**: Aivin V. Solatorio, Rafael Macalaba, Olivier Dupriez
**来源**: cs.CL cs.AI cs.CR cs.CY cs.DB
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [64] AgenticGlobalizer: LLM-Assisted Recovery of Global Constraints from MIP Models

**链接**: https://arxiv.org/abs/2612.25630
**作者**: Jip J. Dekker, Edward Lam, Pierre Le Bodic, Peter J. Stuckey, Allen Z. Zhong
**来源**: cs.AI math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Global constraints in Constraint Programming (CP) allow users to declare high-level structure which a CP solver handles using specialized algorithms. In contrast, Mixed-Integer Programming (MIP) admits only linear constraints, which often obfuscate combinatorial structure and can require expertise in polyhedral combinatorics to write a strong linearization that achieves high performance. This paper presents an agentic loop based on large language models (LLMs) that reformulates a MIP model in MPS format into a MiniZinc model that uses global constraints, symmetry breaking, and presolve reductions. The agents read only the original model file and solver logs to develop deterministic rules that decompile MPS into MiniZinc, each stated as a mathematical transformation whose soundness is proved in Lean. The resulting rules run without further LLM calls. Every solution is checked against the original model in exact rational arithmetic and satisfies all constraints within MIPLIB tolerances, 

---

### [65] Characterizing Paraphrase Inconsistency through Representational Geometry in LLM-Based Clinical Triage

**链接**: https://arxiv.org/abs/2612.27016
**作者**: Manurag Khullar, Tanmay Shetty, Karandeep Singh Bhatti, Zheyuan Ryan Shi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can generate inconsistent outputs across meaning-preserving paraphrases of the same input. While this is a known safety risk for clinical applications, much less is understood about how this paraphrase inconsistency is reflected in the models' representation space. We systematically study paraphrase inconsistency by generating 13 meaning-preserving paraphrase types across clinical triage cases and analyzing its representational geometry in four open-weight LLMs. We find that for paraphrases of consistent cases, the label settles well before the last layers. In contrast, for inconsistent cases, it continues to change in the final layers, even among paraphrases that agree with the case's majority label. Geometrically, inconsistent cases sit markedly closer to the class boundary, whereas consistent cases are closer to their class centroid. We find that, for consistent cases, this leaves more margin for paraphrase perturbation, allowing representation movement 

---

### [66] Artificial Intolerance: Stigmatizing Language in Clinical Documentation Skews Large Language Model Decision-Making

**链接**: https://arxiv.org/abs/2605.17228
**作者**: Jen-tse Huang, Didi Zhou, Faith Kamau, Amy Oh, Anne R. Links, Mark Dredze 等 (8 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [67] A Hierarchical Semantic Caching Framework for Low-Latency LLM Inference in O-RAN Networks

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/8782661/8901158/11841855.pdf&hl=zh-CN&sa=X&d=14767647671699552093&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9ediIhC44DHu_fjQwLceNRHy&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: SH Bano, M Hafeez, SAR Zaidi, Z Nezami, A Topcu - IEEE Open Journal of the …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM inference demands substantial compute and incurs response delays, especially for complex questions; relying on cloud-hosted … One of the solutions is to prune the LLM optimally and then partition it for deployment on different network

---

### [68] Residual-Space Programming: Bringing LLMs into Statistical Model Revision

**链接**: https://arxiv.org/abs/2612.25608
**作者**: Lingyou Pang, Lei Huang, Jianyu Lin, Tianyu Wang, Carey E. Priebe
**来源**: stat.ML cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How can a large language model strengthen white-box statistical modeling without acting as a black-box predictor or surrendering formal error control? We introduce residual-space programming (RSP), which keeps every distributional model as an explicit probabilistic expression graph. One reverse-mode sweep returns the score residuals at all nodes. We use them to rank structural edits and locate latent effects before joint refitting. The deterministic search (RSP-Base) requires no language-model calls. Two blind calls in RSP-LLM enlarge the model class by proposing new features, leaving estimation and testing unchanged. Domain constraints in RSP-Rules restrict the same class. We use the node scores to estimate the gain from relaxing a constraint. A graphical test controls familywise error in model selection. To assess which edits contribute to the final fit, RSP-Certify undoes selected rewrites and refits the reduced models. Over the resulting dictionary, we give simultaneous finite-samp

---

### [69] LifeMem: Enabling Lifelong Experience Reuse for LLM Agents

**链接**: https://arxiv.org/abs/2609.12655
**作者**: Yuli Qiu, Yutong Li, Wei Su, Zeming Liu, Wanxiang Che, Heyan Huang 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.10291&hl=zh-CN&sa=X&d=17861459677577009075&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9ecgu7u5b-bzg2YT673szCkJ&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: GK Yuan, QJ Yang - arXiv preprint arXiv:2612.10291, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Investment in AI serving infrastructure is justified by two outcomes: the productivity generative AI adds to the economy and the return the infrastructure earns. Both depend on the token price, which over time must at least cover the cost of producing

---

### [71] Application Scenario in LLM as a Service

**链接**: https://scholar.google.com/scholar_url?url=http://journal.dcs.or.kr/xml/51796/51796.pdf&hl=zh-CN&sa=X&d=3165440453961746460&ei=DmAja4-8NeWz6rQPr6-lyQc&scisig=AC6f9edJrwLWWyaQ3k74C7Da02Yf&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: Y Kim - 디지털콘텐츠학회논문지(J. DCS), 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study reviews existing research on Large Language Models as a Service (LLMaaS) through a three-layer architecture comprising large language models, services, and applications. It aims to present application scenarios across various industries

---

### [72] PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis

**链接**: https://arxiv.org/abs/2612.25716
**作者**: Jiaxing Zhao, Hanwen Wang, Qian Zha, Yuzhen Lei, Shuangxue Liu, Hongbin Xie 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents built on small open LLMs fail on long-horizon interactive tasks, and self-evolving agents try to learn from these failures by verbalized self-diagnosis, which small models do poorly. We present PinPatch, in which executable procedures induced from demonstrations do most of the acting and the LLM is consulted only to decide, repair or finish. PinPatch learns from failure without verbalization: probes on the frozen policy's hidden states, supervised only by episode outcomes, block actions that doom an episode, including ones hand-written guards miss, and assign credit for a failure to the procedure steps responsible, and credit-ordered edits are kept only if re-execution confirms them. With Qwen2.5-7B on four AgentGym environments, PinPatch outperforms all prompting baselines with far fewer LLM calls and, without training the policy, a model fine-tuned on 8.6k expert trajectories; the results hold across five model families. Our analysis also supports the premise of learning witho

---

### [73] Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models

**链接**: https://arxiv.org/abs/2612.25816
**作者**: Yuxiang Wang, Kunyu Feng, Haoning Xu, Shengbo Cai, Yingda Shen, Liqiang Zhang 等 (7 人)
**来源**: cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In a long spoken conversation, the right reply often depends on a state the user never restates. Their emotion drifts, a calm voice turns pressed, or a preference set dozens of turns earlier still holds. Speech language models usually reread the whole dialogue at every turn, yet the cue fades as the history grows, most of all when it lives in the voice. We propose SOFT (Self-distillation Of Fast-weights at Test-time), which keeps this state in a small set of session weights. At each turn, the frozen model reads the full history as a teacher, and a short-window student with 0.08M to 0.13M fast weights learns to match it without labels. The student writes its replies back into the dialogue, so later teachers read a better history, and this loop lets SOFT surpass full-context decoding on the same backbone. On two backbones, SOFT improves control of emotion, prosody, and long-range preference over short- and full-context decoding under both LLM judges and human raters, and it keeps its lea

---

### [74] Factor Reuse Leaks: Recovering TEE-Shielded Models from Obfuscated Weights

**链接**: https://arxiv.org/abs/2612.26319
**作者**: Hao Yang, Liuqiao Chen, Haifeng Qian, Junqing Gong
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> TEE-shielded LLM partition (TSLP) aims to keep fine-tuned weights private on a user's device. A trusted execution environment (TEE) holds secret weight masks, while the untrusted GPU computes with the masked weights. Because TEE memory is scarce, reusing the factors that form these masks across layers is attractive, but it also links the masked weights across layers. FactorMatch exploits this link with cross-layer recovery: it subtracts the public pretrained weights and removes the estimated common mask structure. In a controlled BERT example, reuse reduces logical secret storage by 91.7%. Across three classification model/task pairs, reuse raises mean cross-layer agreement with target answers by 34-45 percentage points. On two Llama targets, cross-layer recovery exceeds 97% agreement without queries. Independent factor pools cut this to about 20%, yet layerwise recovery still reaches 99.34% and reproduces target-specific mistakes. TSLP protection must therefore be evaluated against bo

---

### [75] Architect of Silence: Persona-prompted Large Language Models Make Minority Population and Social Suffering Invisible

**链接**: https://arxiv.org/abs/2612.25166
**作者**: Soomin Kim (1), Eun-Ji Paeng (2), Seung-Sup Kim (1 and 2) ((1) Department of Environmental Health Sciences, Graduate School of Public Health, Seoul National University, (2) Institute of Health and Environment 等 (7 人)
**来源**: cs.CY cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This study aimed to quantitatively examine whether and to what extent persona-prompted large language models (LLMs) can represent minority identities and simulate the life experiences of a human population, including adverse childhood experiences, recent life events, and health-related conditions. We provided four LLMs (Llama 3.3 70B Instruct, GPT-6 Astra, Claude Opus 5, and Gemini 3.8 Flash) with persona information, comprising sociodemographic attributes and unstructured narratives, drawn from the Nemotron-Personas-Korea (NPK) dataset. We then asked 31 questions, mostly adopted from national surveys of South Korea. From 1 million NPK personas, 10,000 were randomly sampled for the primary model, Llama 3.3, and a subset of 1,000 was used for the other three models. LLM-generated responses were compared (1) with the Census for the representation of minority groups, and (2) with nationally representative datasets for life experiences and health conditions using sex- and age-standardized 

---

### [76] Semantics over structure - on the importance of Grounding Concept Embeddings

**链接**: https://arxiv.org/abs/2612.26993
**作者**: Davide Cavicchini, Yesun-Erdene Jargalsaikhan, Fausto Giunchiglia, Jacopo Staiano
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) acquire world knowledge implicitly through textual patterns, resulting in latent representations that are opaque, difficult to inspect, and challenging to edit. This work investigates whether curated Knowledge Graphs (KGs) can serve as a controlled, editable semantic layer to ground these models. Using the Universal Knowledge Core (UKC), we generate Knowledge Graph Embeddings (KGEs) and test their ability to replicate the geometric structures, such as hierarchical orthogonality, found in LLM representations. To distinguish between genuine semantic alignment and mere high-dimensional artifacts, we introduce a "scrambled" version of the UKC that preserves graph statistics while destroying semantic relations. Our results demonstrate that while KGEs can successfully recreate the geometric properties of both true and scrambled worlds, the alignment between KGEs and LLM embeddings depends on the semantic integrity of the underlying graph. These findings suggest t

---

### [77] Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs

**链接**: https://arxiv.org/abs/2612.25779
**作者**: Yanchao Li, Jiaqing Xie, Yusu Zhang, Yi Ban, Ben Gao, xin chen 等 (9 人)
**来源**: cs.IR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating every new LLM on every benchmark is costly. Sparse evaluation instead estimates a model's full score from a few answers, learning from public leaderboard records of past models. These estimates lean towards past models and underestimate strong new models in particular. We trace this bias to retrieving the scores of similar past models, and show theoretically and empirically that retrieving their corrections, or discordance, reduces it. We propose DiscoRD (Discordance Retrieval for Deployment), a framework that reads these records as an evaluation memory and learns how far to trust the discordance of similar past models. Across the Open LLM Leaderboard, WILD, DataDecide and AlpacaEval benchmark collections, DiscoRD is more accurate than the baselines in nearly all settings and ranks strong models more reliably. Trusting discordance also improves some other published methods. We also find that combining methods that choose their own questions costs several times the reported b

---

### [78] Smaller, Cheaper, Faster: Small Language Models Are Competent Chest CT Report Generators

**链接**: https://arxiv.org/abs/2612.25678
**作者**: Mahima Chaudhary, Rushil Anirudh, Jayaraman J. Thiagarajan
**来源**: cs.CV cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chest CT report generators are built around ever larger language models (LMs). A state-of-the-art system, NV-Reason-CT, uses a 4.2B LM that reads every image token of the scan in its own sequence. We ask whether an LM of a few hundred million parameters can match such a system, and what it gives up in report quality. We propose a compute-first design in which a small LM reads a fine-tuned 3D CT encoder through cross-attention, trained by supervised fine-tuning and then reinforcement learning (RL) with group relative policy optimization (GRPO). We evaluate four LMs from 0.1B to 0.6B parameters with RadMatch, a clinically tiered LLM judge that no model is trained on. With this recipe and an off-the-shelf SPECTRE 3D CT encoder, our models match NV-Reason-CT on the headline metric of RadMatch, the significant-error rate (sER), with a different error profile: they state a third to a half fewer false significant findings and miss slightly more, and sER counts both alike. All four score a hig

---

### [79] Are we aligned yet?

**链接**: https://arxiv.org/abs/2612.27075
**作者**: Shiyun Dong, Minh Vu Pham, Jie Mei
**来源**: cs.AI cs.CL q-bio.NC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels of increasing strength, ranging from linear predictivity to LLMs as theories of cognition, and show that the stronger claims rest on weak methodological grounds. Reported alignment can be inflated by various confounds and is highly dependent on the choice of similarity measure. In addition, claims of a shared mechanism tend to fail under targeted, controlled testing. Finally, we present design principles that alignment studies must meet before drawing conclusions about human cognition based on 

---

### [80] C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing

**链接**: https://arxiv.org/abs/2612.25888
**作者**: Chunzheng Zhu, Lei Tian, Yijun Wang, Lei Zhao, Qianshan Wei, Jiawei Hu 等 (7 人)
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model judges are increasingly asked to audit whether an agent trajectory obeys a natural language rubric, yet current rubric based judging treats a rubric as static: once written, it is applied with the same truth conditions to every step. Real policies are dynamic, in that a rubric's applicability is itself a function of state. An authorization expires, an order ships, a refund completes, and a rubric that legitimately governed one step silently activates, expires, or falls out of scope at the next, so the correct verdict flips from satisfied to violated to inactive with no change in surface action. We introduce C-Bench, which reframes judge evaluation as state conditional rubric compliance: each rubric is an auditable predicate exposing its trigger, prerequisite, scope, and expiry, and a judge must resolve, step by step, which rubric is in force and what verdict it yields over a ternary label space. C-Bench contributes minimal contrast pairs whose two trajectories diff

---

### [81] Refining ARUQULA vs. Rebuilding It from Scratch at Text2SPARQL 2026: When Less Is Not (Yet) More

**链接**: https://arxiv.org/abs/2612.26198
**作者**: Felix Brei and Lars-Peter Meyer and Johannes Frey
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> RDF Knowledge Graphs get more and more important, but querying them with SPARQL can get quite difficult. Thus the second Text2Sparql challenge evaluates systems to translate natural language questions into valid SPARQL queries for a given RDF Knowledge Graph. We submitted and discuss here two LLM agents with some tools for this challenge: an updated ARUQULA and a clean rewrite based on LangGraph and tool calls. The goal of this paper is not to provide a deep architectural analysis, but an honest engineering post-mortem.

---

### [82] Wikis That Disagree: Pluralism as a Representation Primitive for Deliberative Knowledge Systems

**链接**: https://arxiv.org/abs/2612.25242
**作者**: Yousef Attia, Jaros{\l}aw A. Chudziak
**来源**: cs.IR cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cooperative information systems increasingly rely on LLM-curated shared knowledge bases: schema-constrained archives that accumulate structured evidence across queries rather than re-deriving it from scratch on every call. In pluralistic domains, where stakeholders share the same evidence but reach materially different conclusions, such systems face a structural problem: consolidating per-stakeholder positions into a single shared record destroys the attribution that distinguishes one position from another, and no retrieval or reasoning layer can reconstruct attribution that was discarded at curation time. The question is whether encoding pluralism as a schema constraint on every record in the shared knowledge base changes what a system can faithfully report, compared to encoding it as routing logic that handles only anticipated query types. We present Mushawara and instantiate the design in Islamic jurisprudence, a domain with four living Sunni schools of law and a millennium of catal

---

### [83] Beyond Meter: Benchmarking Formal Compliance, Lexical Diversity, and Aesthetic Quality in Persian Poetry Generation

**链接**: https://arxiv.org/abs/2612.26638
**作者**: Melika Nobakhtian, Erfan Ahmadi, Golboo Rashidi, Mohammad Taher Pilehvar, Yadollah Yaghoobzadeh
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) now write poetry in many forms, but it is unclear how close their poems come to human-written poetry and which evaluations can tell. Classical Persian poetry makes this testable: every form follows a quantitative meter (aruz) that can be recognized automatically, whereas qualities such as freshness can only be judged by readers. We build a controlled evaluation of 2,560 poems from four LLMs across eight forms and five prompting strategies. We compare them with 1,024 classical poems on form, lexical diversity, corpus novelty, semantic similarity, and predictability, and collect ratings from human readers and an LLM judge. The gap to human poetry grows as measures move from surface-level rules to deeper qualities such as compositional surprise, and standard automated metrics may miss that gap. Generated poems introduce wording absent from the classical corpus almost as often as human poems do, yet they are far more predictable in every form, and readers rate 

---

### [84] Measure, Don't Memorize: Scale-Equivariant Metric Grounding for 3D Large Language Models

**链接**: https://arxiv.org/abs/2612.26381
**作者**: Zimo Xu, Xiuxi Pan
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 3D large language models (3D-LLMs) answer metric questions such as "how long is the couch?" from point clouds. We test whether they measure or recall: rescaling a scene by $\alpha$ multiplies every correct size by $\alpha$, yet the answers of five open 3D-LLMs barely move, with mean scale slopes between -0.12 and 0.35 where a model that measures has slope 1. Part of the cause lies in the training data: masks lifted from 2D segmentations usually cover only part of the object (only 29% of ScanNet masks are correct), so measuring the whole object is scored as an error. We repair the masks with an LLM agent, Caliper, which finds the right mask for 90% / 91% of ScanNet / ScanNet++ instances, and tighten their boundaries with SAM 2. We release the result as Caliper-3D Dataset. Correct labels stop penalizing measurement, but a model measures only if it can see metric geometry and has learned it. The Mask Readout module exposes the geometry of the model's own predicted mask in a scale-equivari

---

### [85] ACES: Specializing Query Engines with AI Agents under Assumption Contracts

**链接**: https://arxiv.org/abs/2612.26905
**作者**: Chenyang Zhang, Baotong Lu, Ruize Tang, Tianzheng Wang, Chen Xu, Qi Chen 等 (7 人)
**来源**: cs.DB cs.AI cs.MA cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM coding agents have made it practical to generate fast workload-specialized query engines without high-cost manual engineering. Yet existing approaches leave assumptions implicit and blindly trust the agent to decide them, leading to over-specialization that risks correctness and under-specialization that misses optimizations. We introduce ACES, the first agent system to address this problem through an assumptions as specification paradigm that states user-permitted assumptions explicitly as part of a specialization contract. To support this paradigm, we design an abstract relational assumption model that expresses data properties as machine-checkable predicates, enabling ACES to combine refinement-based verification and witness-guided optimization to prevent over-specialization and mitigate under-specialization. On TPC-H across five frontier LLMs, ACES generates engines that correctly exploit 67.9%-85.8% of assumptions versus at most 26.8% for prior approaches, with 2.1x-5.9x geome

---

### [86] From Macro to Micro: Intent-Aware Micro-Assessment Generation

**链接**: https://arxiv.org/abs/2612.26970
**作者**: Aashish Pandey, Ram Dantu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Complex assessment questions often combine multiple concepts and skills, limiting the granularity of instructional feedback and competency evaluation. This paper introduces an intent-aware micro-assessment generation framework that formulates question decomposition as a selective, fixed-cardinality set-control problem. The framework evaluates generated sets across five interpretable dimensions: intent preservation, conceptual coverage, atomicity, redundancy, and semantic drift. These signals govern targeted refinement, adaptive stopping, and best-set selection without requiring gold-standard decompositions or additional model training. Experiments on 400 university assessment questions generate 1,200 micro-assessments using Llama-3.1-70B-Instruct and embedding-based semantic evaluation. The framework accepts 79.25% of initial sets without refinement, requiring an average of 1.30 generator invocations and 9.60 documented total LLM invocations per source question. Among flagged sets, ato

---

### [87] Aligning scientific language-model agents at methodological decision points

**链接**: https://arxiv.org/abs/2612.25625
**作者**: Matthew Cox, Bowen Deng, Bohan Li, Abhirup Patra, Anirban Chandra, Detlef Hohl 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scientific agents built from large language models (LLMs) can run a workflow without error and report a plausible result even when the method they chose is not the one scientific best practice calls for, resulting in grossly incorrect reported values and scientific misinterpretations by the agent. We show that this misalignment grows with realistic use. In particular, superficially valid but scientifically ill-suited approaches can overshadow the appropriate methodological choice, even when it is directly available for selection. We correct this in the weights of the LLM using supervision focused at the particular points at which the LLMs deviate from scientific best practices; here, scientific best practices take the form of field-specific, deterministic, executable checks mined from the literature. Our approach to scientific alignment greatly improves correct method selection under long context, outperforming standard rejection sampling finetuning under an identical number of trainin

---

### [88] Bayesian Agentic Equation Discovery for Marginalizing over Uncertain Subgrid Physics

**链接**: https://arxiv.org/abs/2612.25370
**作者**: Chinmay Ambasht, Digvijay Wadekar, Shivam Pandey
**来源**: astro-ph.IM astro-ph.CO astro-ph.GA astro-ph.SR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scientific inference often relies on simulators that make different assumptions about uncertain small-scale (subgrid) physics, so none can be treated as ground truth. A model of their outputs must capture their shared behavior and quantify the uncertainty arising from their differences. We jointly discover compact analytic equations and identify which coefficients must vary across simulators. We use an LLM agent to propose and refine equations that satisfy physical constraints and depend only on observable inputs. We fit each equation with a hierarchical empirical Bayesian model that separates shared from simulator-dependent coefficients, and rank the equations by held-out predictive evidence, which penalizes unnecessary coefficient variation. We demonstrate this approach on the baryonic effects on the cosmological matter power spectrum, where uncertain subgrid prescriptions produce substantial disagreement between hydrodynamical simulations. Across four CAMELS simulation suites, we fi

---

### [89] Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments

**链接**: https://arxiv.org/abs/2612.26639
**作者**: Jianfei Guo, Yufeng Jin, Weiran Liao, Qian Wang, Anrui Wang, Xiaogang Jia
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon manipulation faces a long tail of scenarios, objects, and exceptions. Learned policies keep capability in network weights and pay for each new scenario and task with demonstrations and retraining; LLM coding agents that reason at run time pay on every execution. We present explicit intelligence, which represents every robot task, from a single pick-and-place to a multi-hour workflow, as one nested statechart of interpretable programs: pre-compiled, parametric code-as-policies built from a shared atomic skill library. Coding agents iterate the statechart offline in a real2sim2real proving ground, a structured, physics-aligned digital twin of the scenario that matches the real robot down to its command-to-joint chain. We then deploy the statechart on the real robot as is. Explicit intelligence is efficient and real-time: one pre-compiled skill plans the whole motion in real time for any goal in the goal domain, with no LLM inference when planning and acting. It is closed-loo

---

### [90] CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents

**链接**: https://arxiv.org/abs/2612.27096
**作者**: Giovanni Dettori, Matteo Boffa, Danilo Giordano, Marco Mellia, Than Bui Minh, Dario Rossi
**来源**: cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) challenges. It assembles them into multi-host scenarios with configurable topologies and access dependencies and collects execution traces from both the agent and its environment. We use CyberMaze with DeepSeek V4.1 Flash to generate CTF challenges from 50 vulnerable environments. We then evaluate OpenCode with the same model in controlled scenarios that vary one factor at a time. The agent writes scripts to automate repetitive traversal and exploitation, avoids cycles, and backtracks when a route is blocked. Decoy hosts increase exploration effort, and discovering credentials before the corresponding hosts are reachable can hinder scripted traversal. To test how well the agent combines these capabilities, we selec

---

### [91] SciProgramBench: Can Coding Agents Rebuild Scientific Software from Scratch?

**链接**: https://arxiv.org/abs/2612.26678
**作者**: Yuyang Wu, Qiyao Xue, Zhaoyang Chu, Yueqi Song, Yue Huang, Xujian Wang 等 (10 人)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scientific research rests on software, and coding agents are beginning to write it. Existing benchmarks test isolated functions, scripts, or patches, or they ask for whole programs and check only that the code builds, runs, and matches its interface. For scientific software this is not enough, because a program can run and still return plausible but wrong scientific values. We introduce SciProgramBench, in which an agent rebuilds one of 25 real scientific products from six domains, each a command-line tool, a Python library, or a desktop GUI application. Each run starts from an empty repository and the public documentation, with optional execute-only access to the original. The original release serves as an executable reference, so 32,708 hidden cases over 1,886 capabilities grade program behavior and scientific correctness separately without an LLM judge. Of these cases, 4,825 check science against independent truth. Across 15 models with access to the original, the strongest agent, C

---

### [92] Calibrating Agentic LLMs for Clinical Prediction

**链接**: https://arxiv.org/abs/2612.25160
**作者**: Zheqi Lv, Fuying Ding, Meihan Wei, Haoyang Li, Christos Faloutsos, Fei Wang 等 (7 人)
**来源**: cs.AI cs.CE cs.CL cs.LG cs.MA cs.MM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic Large Language Models (LLMs) show great promise in clinical prediction using real-world clinical data. While recent studies have primarily examined their discrimination performance, their calibration performance (that is, whether predicted probabilities accurately reflect absolute clinical risk) remains largely unknown. This gap limits their use in high-stakes medical settings, where well-calibrated risk estimates are essential for guiding treatment and prevention decision-making. In this work, we provide conditional theoretical analyses of how agentic LLM architectures, task knowledge, and tool use affect calibration performance in clinical prediction. Motivated by these analyses, we propose $C^2$Align, a Calibrated and Clinically Aligned framework, to optimize calibration while maintaining or even improving discrimination. $C^2$Align aligns two complementary agent branches: an ensemble of task-homogeneous LLM agents and a set of clinical task-inspired LLM agents. This alignme

---

### [93] LLMCon: External Game Augmentation That Reshapes How Games Are Played at the Controller Layer

**链接**: https://arxiv.org/abs/2612.26219
**作者**: Kazutaka Kurihara, Ayaka Maruyama
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Changing how a game is played makes it possible for diverse players to enjoy a game together and for each player to play with a control environment and a difficulty level suited to that player. However, changes that go beyond the range of the settings provided by a game require obtaining and modifying its source code. We therefore propose external game augmentation at the controller layer, which changes how a game is played by intervening in the controller layer, a layer that lies between the player and the game and is de facto standardized, and we implemented LLMCon, a virtual game controller. LLMCon is recognized by the game as a standard input device and is equipped with an MCP server that handles runtime modification of human input, connections across controllers, and the design of the controller's form, so that an external LLM can change how the game is played. By separating the judgments made by the LLM from the fast and precise frame-level input processing, it operates with an a

---

### [94] Underreporting Bias in Medical Vision-Language Models When Reporting Intracranial Hemorrhage on Head CT

**链接**: https://arxiv.org/abs/2612.26134
**作者**: Yosuke Yamagishi, Nanami Okamoto, Tomohiro Kikuchi, Shouhei Hanaoka, Takeharu Yoshikawa, Osamu Abe
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To assess underreporting of intracranial hemorrhage on head CT in text generated by vision-language models, and whether the models' yes-or-no answer probabilities can recover unreported hemorrhages. We used two public datasets of non-contrast head CT: 490 CQ500 examinations (205 with hemorrhage) and 500 randomly sampled RSNA examinations (200 with hemorrhage). A three-dimensional head CT model (NeuroVFM-LLM) and two slice-based general medical models (MedGemma 2 26B and E4B) produced a free-text report, an answer to a direct question about hemorrhage, and a binary score, the probability of answering yes rather than no. Thresholds were set by fivefold cross-validation within each dataset. Free-text reports were highly specific (CQ500, 93.3%-99.6%; RSNA, 89.0%-98.7%) but insensitive (NeuroVFM-LLM, MedGemma 2 26B, and E4B: 62.0%, 46.3%, and 4.4% in CQ500; 66.5%, 55.0%, and 16.0% in RSNA). Where neither text output reported hemorrhage, the score ranked hemorrhages higher (area under the re

---

### [95] AlignDiag: Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training Migration

**链接**: https://arxiv.org/abs/2612.25179
**作者**: Tianyi Zhou, Zhixin Wang, Junwei Chen, Siyuan Feng
**来源**: cs.DC cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model training increasingly spans accelerator generations and vendors as model development outpaces datacenter renewal. Common frameworks make such migration practical, yet backend-specific implementations can introduce legitimate numerical differences under finite-precision arithmetic. Meanwhile, similar losses may conceal internal faults whose effects propagate through subsequent computations. Reliable diagnosis must distinguish permissible drift from material errors and separate their sources from downstream effects. We introduce AlignDiag, the first staged multi-source diagnostic framework for training migration. It builds a contract-grounded evidence library that distinguishes noise, permitted drift, and controlled faults while preserving their provenance and lineage. Building on this structured evidence, a semi-automated procedure selects role-aware rules without using evaluated metrics to define labels. With these rules fixed, AlignDiag automatically detects mater

---

### [96] VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation

**链接**: https://arxiv.org/abs/2612.26190
**作者**: Seohyun Lee, Dohwan Ko, Jihwan Park, Jinyoung Park, Sihyeon Kim, Joonmyung Choi 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate video annotation using LLM-based agents, but typically rely on pre-collected video pools and fixed annotation policies for quality control rather than feedback from the target VideoLLM. To address these limitations, we propose VideoFoundry, a self-evolving agentic data engine that jointly automates video collection and annotation to construct domain-relevant training data for a target benchmark with minimal human intervention. VideoFoundry comprises a video collector that retrieves videos from YouTube using benchmark descriptions and a video annotator that generates annotations for the collected videos. The collector iteratively refines search queries based on verifier feedback, while the annotator refines anno

---

### [97] Learning Latent Specifications from Structural Peers

**链接**: https://arxiv.org/abs/2612.25449
**作者**: Leyi Cui, Saikat Chakraborty, Madanlal Musuvathi, Sarah Fakhoury
**来源**: cs.AI cs.PL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating software correctness, from testing to formal verification, requires validating a program against a complete set of specifications, yet many codebases lack complete descriptions of their intended behavior. General properties such as memory safety rule out important classes of errors without application-specific knowledge, but functional errors can only be detected against application-specific constraints. Inferring those constraints from code alone risks enshrining existing bugs, while documentation often leaves functional contracts underspecified. We propose a neuro-symbolic approach to infer latent specifications: constraints on intended behavior that are not documented but can be recovered by reconciling multiple sources of evidence. Our central hypothesis is that structurally related implementations within a codebase are evidence of shared invariants. Symbolic program analysis identifies groups of such structural peers and LLM agents then reconcile evidence from the peers

---

### [98] Agentic Programming of Articulated Motion for Video Authoring and Editing

**链接**: https://arxiv.org/abs/2612.25288
**作者**: Maxwell Jones and Ashley Hu and Ruslan Salakhutdinov and Jun-Yan Zhu and Fabian Caba Heilbron and Josef Sivic and Cusuh Ham and Bryan Russell
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent video generation models can produce compelling motion from images and language, yet following precise sequences of articulated actions within a scene remains challenging. Existing motion controls such as 3D bounding boxes do not specify the relative motion of articulated parts, while direct video editing can alter motion and scene content that should remain unchanged or simply fail to perform the edit. We present a method that represents the scene and motion as an executable 3D program and retains it across edits. Given a scene photograph, an actor image, and a motion description, a vision tool-aided LLM agent constructs the scene and authors the actor's articulated motion. A video model synthesizes the final video from a render of the program and a scene reference. Subsequent instructions revise the same program before rendering the video again, enabling localized changes to the underlying motion. To help the agent write motions with appropriate contact and timing, we retrieve 

---

### [99] DesignAgent: Efficient and Adaptive Search Framework for Robot Morphology Design

**链接**: https://arxiv.org/abs/2612.25718
**作者**: Litao Liu, Pengfei Yi, Enze Yuan, Zilin Yuan, Haoran Du, Ishaan Myrie 等 (10 人)
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Designing high-performing artifacts under hard validity constraints and expensive evaluations remains challenging. LLM-based methods often spend substantial tokens on low-level design edits, whereas specialized optimizers typically require offline data collection and model training. We present DesignAgent, a model-agnostic agentic search framework that separates strategic reasoning from low-level design operations. At each iteration, the LLM formulates a testable design hypothesis and selects a high-level search action with explicit arguments, while grammar-aware tools generate, validate, and evaluate candidate designs. We instantiate DesignAgent for robot morphology design in RoboGrammar and introduce DesignArena, a controlled benchmark that compares methods under a shared grammar, controller, terrain, and evaluation budget. On the Flat terrain, the best DesignAgent runs with Claude Opus 4.8 and with the best-performing open-weight model reach rewards of 6.12 and 6.07, compared with 5

---

### [100] Benchmarking the Energy of Successful AI Goals on the NVIDIA GB10: Readings, Trust and a Public Leaderboard

**链接**: https://arxiv.org/abs/2612.26400
**作者**: Deepak Panigrahy, Sirisha Kota, Alex Flesher, Aakash Tyagi, David Kebo Houngninou, Rabi Mahapatra
**来源**: cs.PF cs.AI cs.AR cs.LG cs.OS
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The energy efficiency of an AI system should be judged by how efficiently it accomplishes useful tasks, not only by how efficiently it generates tokens. The distinction matters most for agents, where extra model calls, retries and wrong answers raise energy without a proportional gain in successful outcomes. Measuring it requires choosing which hardware to count, and the NVIDIA GB10 exposes fifteen energy and power readings. We developed the Agentic LLM Energy Measurement System (A-LEMS), which records all fifteen over every attempt at an AI goal, and used it to build GB10Bench: 1,655 goals on one GB10 system, including a main campaign of 1,361 goals spanning 57 tasks and 6 models, run as single calls and as agents on two serving engines. Agents used 3.6 to 5.1 times as much chip energy per successful goal as single calls, at nearly the same energy per output token. For one goal, reported energy ranged from 3,063 J for the GPU, as measured by NVIDIA's DCGM, to 9,757 J at the board inpu

---

### [101] Wenbo: Scaling Agent Reasoning via Dynamic DAG Scheduling

**链接**: https://arxiv.org/abs/2612.25224
**作者**: Feiyang Chen, Junqing Yang, Wentao Zhang, Zheng Wang, Li Pan, Jianhua Li
**来源**: cs.PF cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large-scale LLM agent serving suffers from resource fragmentation because existing systems assign each task a fixed bundle of GPU and CPU resources. We present Wenbo, a DAG-centric execution system that builds executable DAGs from agent reasoning graphs and dynamically schedules their computation nodes across shared GPUs and CPUs through a Director, Scheduler, and Workers.Our theoretical analysis shows that the potential speedup depends on the balance between resource availability and workload demands For example, with one GPU and 1,024 CPUs, the potential speedup can reach 1,024x. We also introduce ARGB, an agent reasoning graph benchmark comprising real-world workloads (ARGB-R) and configurable synthetic workloads (ARGB-S). Experiments show that Wenbo achieves 2-4x higher throughput than the state-of-the-art method Flash-Searcher on real-world workloads, with even much larger gains on synthetic workloads. Our code is available at https://github.com/wenbo-project/wenbo.

---

### [102] SIRCL: Systematic Prompt Design for Single-Inference Root Cause Localization in Microservices

**链接**: https://arxiv.org/abs/2612.25183
**作者**: Yifang Tian, Yiran Li, Ruiwu Liu, Yifeng He, Hans-Arno Jacobsen
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Root cause localization (RCL), which pinpoints the faulty service during a microservice incident, is a central AIOps task that must be accurate, fast, and inexpensive enough to run routinely at scale. Recent LLM-based RCL methods often rely on multi-turn agentic workflows that drive a model through tool use and intermediate analysis; these workflows can be effective, but require many calls and large token budgets per incident. Fine-tuned methods instead require labeled incidents and model-training overhead. We ask how far a single inference with a frozen language model can go when the prompt itself is systematically designed. We present SIRCL, a prompt-design framework for single-inference RCL that compiles heterogeneous telemetry into one prompt for one frozen-model call. SIRCL casts prompt construction as a search over five decisions governing both telemetry evidence and reasoning instructions, and fixes each decision through a sequential selection protocol with paired significance t

---

### [103] LidarCity: LiDAR Simulation in a Procedurally Generated World

**链接**: https://arxiv.org/abs/2612.27206
**作者**: Anastasiia Lelekova, Alexandra Ovsyannikova, Anastasiia Leskova, Daniil Baryshev, Maksim Petukhov, Boris Kovalenko 等 (7 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present LidarCity, a novel approach for LiDAR generation that harnesses frontier LLMs to automatically construct procedural simulators. Existing approaches to LiDAR generation typically rely on end-to-end generative models, which require large training budgets, extensive tuning, and have unclear failure modes. In contrast, LidarCity uses LLM agents to tune a procedural generator, which then creates new scenes without any further LLM inference. Our approach mimics how humans build simulators: (1) real driving sequences are reconstructed as 3D scenes, (2) high-quality assets are extracted from these reconstructions, and (3) the procedural generator is automatically tuned for each region. To produce a LiDAR scan, we generate a static scene with the tuned procedural model, insert animated dynamic assets, and perform raycasting. We validate our results on the KITTI-360 and Waymo Open datasets and demonstrate that our approach achieves competitive results while being significantly faster 

---

### [104] Does Performance on Educational Tasks Depend on LLMs' Math Ability?

**链接**: https://arxiv.org/abs/2612.25177
**作者**: Nisarg Parikh, Andrew Lan
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly serve as base models for math educational tasks, yet the role of their math ability in downstream educational task performance remains unclear. We introduce GradeDescent, which directly studies this relationship by progressively removing grade-level math ability from a pre-trained model, producing a series of grade-level models that have shared architecture and pretraining. Across three downstream student-facing tasks, knowledge tracing, answer scoring and student simulation, math ability generally correlates with zero-shot performance but matters primarily when task data is scarce: lower math ability models require 2.5\times more data to match higher math ability models. With sufficient finetuning, all grade-level models converge without recovering the removed math ability. These results show that student-facing tasks require a different set of skills than solving math problems, so an LLM's math ability matters only when task data for these ta

---

### [105] A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity

**链接**: https://arxiv.org/abs/2612.26126
**作者**: Jianan Zhou, Ranya Aloufi, David Boyle, Talya Porat, and Nejra van Zalk
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human-agent collaboration is not experienced uniformly across users, yet this heterogeneity is often obscured by variable-centred analyses that focus on population-level relationships and provide limited insight into how multiple user characteristics combine within individuals. This study employed Latent Profile Analysis (LPA), a person-centred approach, to identify distinct profiles based on AI-related orientation and collaborative disposition (N = 241). Four profiles were identified: AI-cautious, modestly collaborative; AI-receptive, collaborative; AI-engaged, collaborative; AI-enthusiastic, highly collaborative. The study investigated how these profiles manifested in collaboration with an LLM-powered chatbot, presented as a transparently disclosed AI partner or as a purported human partner, in the NASA Moon Survival Task. Specifically, the study examined whether these profiles were associated with functional, experiential, and social-relational dimensions of collaboration, and wheth

---

### [106] Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition

**链接**: https://arxiv.org/abs/2612.26227
**作者**: Weilin Qiu, Kaiyan Cao, Andy Jin-Hua Ma
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adapting large-scale vision-language models (VLMs) such as CLIP to video understanding has drawn increasing attention. Prompt tuning offers an efficient and promising way to adapt VLMs to this task. While existing methods propose to enrich textual information over simple textual templates via large language models (LLMs), the generated descriptions are often coarse and may lead to semantic misalignment with the specific video. To address this issue, we propose Spatial-Temporal Attributes enhanced prompt Weighting and Fusion (ST-AWF), a novel parameter-efficient fine-tuning framework for various video recognition tasks. In our method, LLM is leveraged to generate spatial and temporal attributes for each action category, enriching text prompts with informative descriptions. To mitigate attribute irrelevance in LLM outputs, we design a vision-guided prompt weighting mechanism that dynamically evaluates the relevance of each attribute embedding based on its similarity to video features, th

---

### [107] Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression

**链接**: https://arxiv.org/abs/2612.26359
**作者**: Ji\v{r}\'i Kubal\'ik, Erik Derner, Na\v{d}a Fu\v{c}elov\'a, Robert Babu\v{s}ka
**来源**: cs.NE cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To this end, we introduce SEER (Semantic Evolutionary Equation Regression), which delegates parent selection, variation, or survival to GPT-4.1 mini every fourth generation. We evaluate SEER on a synthetic parallel-resistor law and noisy laboratory data from a fermenter and a disc rotating under dry friction. In matched GP-run snapshots, LLM crossover/mutation gives the most consistent improvement to the validation front. In complete runs, it also enters the success region more often and earlier than

---

### [108] Human brain maps shape psychological response profiles in LLMs

**链接**: https://arxiv.org/abs/2612.26929
**作者**: Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan
**来源**: q-bio.NC cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect was seen across five independent training runs. Across 295 maps, the similarity between maps correlated with the similarity of response profiles estimated from token probabilities. Sampled scores showed a similar association among 140 eligible maps. These findings show that brain maps can steer questionnaire scores without explicit behavioural supervision.

---

### [109] KG-Based Memory of Intervention Scenarios and Decisions for Agents Assisting Industrial Maintenance

**链接**: https://arxiv.org/abs/2612.26456
**作者**: Krysto Dagues de la Hellerie (WIMMICS), Mokhtar Boumedyen Billami, Catherine Faron (WIMMICS), Fabien Gandon (WIMMICS), Pierre Monnin (WIMMICS)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The operational memory of maintenance technicians constitutes a strategic asset that is rarely formalized. In industrial environments, this knowledge, accumulated through years of field experience, is primarily transmitted orally and remains highly vulnerable to staff turnover. This thesis aims to create a structured memory of the heterogeneous data associated with industrial maintenance interventions, e.g., involving causal, temporal, and procedural information. In particular, we want to design and evaluate methods based on LLM agents that manage and access an integrated memory of maintenance interventions in the form of a knowledge graph. To achieve this, we address several research challenges: assess the memory forms supported by current memory systems w.r.t. requirements of industrial maintenance; design a memory model adapted to industrial entities and sequences; automatically extract, update and use this memory in the agents; and evaluate the methods in a real-world context. In o

---

### [110] Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels

**链接**: https://arxiv.org/abs/2612.27149
**作者**: Jing Wang, Jie Shen, Amar Sra, Yiming Luo, Qiaomin Xie, Jeremy C. Weiss
**来源**: cs.LG cs.CL stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this process up, they make imperfect classifications that bias the final count. In this work, we treat LLM annotations as biased pseudo-labels and apply prediction-powered inference (PPI) to correct the bias. The resulting label-efficient estimator uses a small set of expert labels ($\sim$100 reports) to quantify and remove the LLM bias, returning a corpus-level statistic with a confidence interval whose coverage is guaranteed under a representativeness assumption. To our knowledge, this is the first published-case-report mining pipeline to combine out-of-sample calibrated LLM pseudo-labels with prediction-powered corpus-rate estimation. On two truth-known biomedical benchmarks, nominal 95% PPI 

---

### [111] Agent-Driven Optimization for Semantic Query Plans

**链接**: https://arxiv.org/abs/2612.26961
**作者**: Joy Ren, Matthew Russo, Michael Cafarella, Tim Kraska, Samuel Madden
**来源**: cs.DB cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic query processing engines use LLM-powered maps, filters, joins, and aggregates to query large unstructured datasets. These engines execute trees of LLM-powered and relational operators called semantic query plans. Optimizing these plans is difficult due to the combinatorial nature of the plan search space and the complex performance trade-offs between optimizations. Current optimizers for these plans are ineffective and inefficient: they often fail to find the best-performing plans and have large optimization overheads. To address these limitations, we present RAPTOR: an agent-driven query optimizer that efficiently finds high-performing plans by iteratively exploring the dataset and plan performance, writing semantic query plans, and learning optimization trade-offs. Unlike existing optimizers that use predefined algorithms to apply one optimization at a time, our agent-driven framework fully leverages frontier LLMs' strong reasoning capabilities to make several high-potential

---

### [112] Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering

**链接**: https://arxiv.org/abs/2612.27085
**作者**: Dai Ba Nguyen, Tin Van Huynh, Kiet Van Nguyen, and Ngan Luu-Thuy Nguyen
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Question answering systems increasingly cite the passages they read, yet few resources can check whether each statement is supported by the sentences it cites, and none exists for Vietnamese. We present ViOMuRe, to the best of our knowledge the first Vietnamese benchmark for citation-grounded question answering over multiple documents. It pairs every answerable question with sentence-level gold evidence and includes two no-answer regimes, in which the model should abstain. ViOMuRe contains 5,452 LLM-generated items in six domains. All scores are computed on a human-audited gold set of 188 items (121 answerable items from 53 question clusters, 29 distractor-only and 38 no-context items), and the remaining items form a silver release for development and training. Our results also suggest that the LLM verifier we tested is not sufficient on its own for such items, because it missed most errors that require reasoning across passages. Evaluating 13 models, we find that correct answers often

---

### [113] Yachachiq-Yachakuq: Teacher-Student Transfer and Candidate Reranking for Puno Quechua ASR

**链接**: https://arxiv.org/abs/2612.25566
**作者**: Arturo Oncevay, Aaron Arana, Flavio Corvetto, Jafeth Cuyo, Daniel Malca, Pool Pocco 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We describe the Chana (PUCP) submissions to the Puno Quechua ASR shared task at SIMBig 2026. A LoRA-adapted 7B LLM-ASR teacher (yachachiq), trained on gold transcripts, labels extra audio and distils token-level knowledge into a 300M-encoder LLM-ASR student (yachakuq). We submit three systems defined by inference memory and speed, from a Chana-S that fits an 8 GB consumer GPU to a Chana-L that needs one 24 GB GPU, and in every class we pool candidate transcripts from several models and pick one with a pairwise reranker that uses word, character and subword Quechua language models with Puno dialect markers. Because training prompts are read by many speakers, we select all systems on held-out sentences and speakers rather than on seen prompts. On held-out data, distillation improves the student by 2.3 WER points on unseen scripted speech over same-data cross-entropy models, and reranking gains a further 0.9-1.6 points over majority voting in every class. On the official test, Chana-L, Ch

---

### [114] $C^2$: Content-Aware Token Compression for Efficient Video LLMs

**链接**: https://arxiv.org/abs/2612.26061
**作者**: Joonsik Nam, Hyunbin Kim, Hyunwoo Yu, Kyeongbo Kong, Suk-Ju Kang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video Large Language Models (Video LLMs) have demonstrated remarkable capabilities in video understanding, while processing large visual-token sequences can require substantial computation and memory. Existing video token compression methods often exploit temporal redundancy by partitioning videos into shared frame-level segments and compressing each independently. However, since shared boundaries can split persistent content into segment-specific candidates, post-hoc selection may retain multiple tokens for the same content or lose evidence from unselected fragments. To address this issue, we propose Content-aware Token Compression ($C^2$), a novel training-free token compression framework that consolidates cross-boundary observations into content-specific temporal structures. $C^2$ selects complementary anchors within each frame, associates them across frames through bidirectional confidence, and globally selects the resulting structures. Experiments across diverse Video LLM architec

---

### [115] Implicit Neural Tokenizers

**链接**: https://arxiv.org/abs/2612.26601
**作者**: Benjamin Minixhofer, Clara Meister, Omer Goldman, Anna Korhonen, Edoardo M. Ponti
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce Implicit Neural Tokenizers (INTs), neural surrogates for subword tokenizers. While training the tokenizer end-to-end alongside the language model has so far required a dedicated architecture (e.g., via latent tokenization as in DTP and H-Net), INTs are compatible with the architecture of existing subword LLMs and can act as a trainable drop-in replacement for their tokenizer. We find that end-to-end training of the tokenizer via reinforcement learning from a language modelling loss can mitigate many of the problems that arise from fixed subword tokenization. In particular, adapting the subword tokenizer of existing language models yields improvements on character understanding, long context, maths, and coding tasks when the original tokenizer is suboptimal for the domain. INTs can also subsume manual tokenizer transfer, as popularly used to improve on the LLM efficiency-capabilities Pareto front for a particular domain, by instead training the tokenizer with a combination 

---

### [116] AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting

**链接**: https://arxiv.org/abs/2612.25372
**作者**: Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 3D Gaussian Splatting (3DGS) relies on Structure from Motion (SfM), typically COLMAP, to estimate camera poses. COLMAP has $\approx$100 parameters for feature extraction, matching, and incremental mapping. 3DGS pipelines rarely tune these parameters, and instead rely on default configurations or poses from the dataset/device when available. In this work, we introduce AutoCOLMAP, an agentic harness that automatically tunes COLMAP for each capture. The harness first diagnoses the capture by measuring image statistics and inspecting the capture's metadata. This diagnosis is then used to set an initial configuration and a search space. An LLM agent then explores this space, scoring each candidate configuration by training a short 3DGS run and evaluating it on held-out views. Empirically, on handheld mobile captures, e.g., ARKitScenes, ScanNet++, and MuSHRoom, AutoCOLMAP registers over 91% of frames and yields the best rendering quality among all COLMAP baselines across five 3DGS-based back

---

### [117] SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages

**链接**: https://arxiv.org/abs/2612.27083
**作者**: Avyav Kumar Singh, Alejo L\'opez-\'Avila, Jose Luis Cantarero Delgado, Carlos Moral-Rubio, Rodrigo Agerri, Jezabel R. Garc\'ia 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs, the safe twin keeps the alarming wording of the harmful one, which probes OR, while in the other half the harmful twin keeps an ordinary wording to probe UR. We evaluate 23 models on 181,723 answers, labelled by two LLM judges whose verdicts we combine with a stacked classifier calibrated to 1,122 human labels. We show that OR and UR trade off across models (Spearman's $\rho=-0.76$ in high-resource languages), i.e., models that refuse least are the ones that comply most with harmful requests (34.0% against 12.1% for the eight models with the lowest and highest OR). In low-res

---

### [118] Closed-Loop Observability and Reasoning for Layout Optimization in Enterprise Web Journeys

**链接**: https://arxiv.org/abs/2612.25175
**作者**: Michal Buczek, Sachi Sisodia, Sharlize De Guzman-Ganuelas, Stephanie Li, Heitor R. Guimar\~aes
**来源**: cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise digital journeys like account-opening flows suffer from high abandonment rates that are difficult to diagnose without tailored observability data and cross-team coordination. We present Coral, a system that observes customer interactions and proposes interface improvements without requiring application teams to instrument their code. Coral combines zero-code browser telemetry with LLM-driven analysis to identify user friction points, visualize digital flows, and generate UI optimization recommendations that maintain brand conformance. We evaluate our system on an account-opening flow using blinded LLM-based pairwise comparisons of the generated redesigns and their corresponding baseline pages. Our evaluation shows that Coral's redesigned pages achieve 5.38% higher aggregate evaluation scores than the baseline across criteria related to clarity, reduced friction, and visual appeal. These results provide initial evidence that Coral can generate promising interface recommendati

---

### [119] VisionTrim: Unified Vision Token Compression for Training-Free MLLM Acceleration

**链接**: https://arxiv.org/abs/2601.22674
**作者**: Hanxun Yu, Wentong Li, Xuan Qu, Song Wang, Junbo Chen, Jianke Zhu
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [120] MEMFND: MLLM Enhancements for Early Multimodal Fake News Detection

**链接**: https://scholar.google.com/scholar_url?url=https://dl.acm.org/doi/abs/10.1145/3862739.3863234&hl=zh-CN&sa=X&d=14006501216590242293&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9ef_UYqID96BmSnL8bZkRl3P&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: P Xu, F Yuan, C Cao, C Hu, D Guo, Y Liu 等 (8 人)
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address these issues, we propose an MLLM -enhanced framework for early multimodal fake news detection. Instead of using MLLMs to directly predict veracity, we leverage them to analyze each post from three complementary perspectives

---

### [121] MEAMD: A Multi-perspective Vision-Language Framework for Ethically Aligned Meme Detection

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11841682/&hl=zh-CN&sa=X&d=16737712303077002096&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9edoZ_D9rbJ2jFG649idf-wO&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=8&folt=kw-top
**作者**: T Gu, N Zhang, X Feng, L Chang, X Wang - IEEE Transactions on Affective Computing, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> This analysis demonstrates that while MLLM performance can be improved with fine-tuning, … Before training, multiple rounds of MLLM inference are performed to generate external … In contrast, MEAMD avoids any dependency on external

---

### [122] CATS: Acceptance-oriented critical token adaptive selection for multimodal speculative decoding

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3DAAzuOWs11n&hl=zh-CN&sa=X&d=2219769222234287065&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9ec3HuF1ikk6qSQG9FybVJ40&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=7&folt=kw-top
**作者**: K Liu, Y Xie, S Lin, C Liu, X Yang, Y Qiao - The Fortieth Annual Conference on Neural … 等 (7 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Separately, token-level visual grounding has been explored to mitigate hallucination in MLLM generation. Visual Contrastive Decoding (VCD) [29] measures visual dependence by comparing target confidence with and without

---

### [123] Метод автоматизованого оцінювання якості UI/UX вебінтерфейсів на основі машинного навчання

**链接**: https://scholar.google.com/scholar_url?url=https://elartu.tntu.edu.ua/bitstream/lib/54434/1/Didusenko_magistr_2026.pdf&hl=zh-CN&sa=X&d=8286393135166274010&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9eeMf2_zSXIwrKEoZeQ4KSDf&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=9&folt=kw-top
**作者**: ОА Дідусенко
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Результати експериментів показали, що навіть сучасні MLLM мають суттєві труднощі з такими задачами [5]. Авторами також запропоновано спеціалізовану модель UI-UX, яка досягла точності: 𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦 = 0.7963. На UXBench, тоді як

---

### [124] Adaptive Temporal Compression for Video Understanding with MLLMs

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11813876/&hl=zh-CN&sa=X&d=15320789675831955574&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9edZv_bENuo0-0wiO1o10_-7&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=2&folt=kw-top
**作者**: T Sasaki, Y Ohko, E Yoshida - 2026 26th International Conference on Control …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Then, an MLLM is applied to the compressed video … MLLM . We then evaluate its effectiveness through experiments on a video dataset recorded at an actual work site. The main contributions of this study are (1) proposing an adaptive temporal

---

### [125] SynGeo: Synergizing Seeing and Proving through Revisable Geometric States

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/forum%3Fid%3Dk1LKHbKtrM&hl=zh-CN&sa=X&d=1260292337283968083&ei=D2Aja5jYBMGSieoPsZO8uAE&scisig=AC6f9ee8-oXG3TXy8tUkp4y-hQWL&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=3&folt=kw-top
**作者**: T Xu, Y Liu, J Ou, Z Zhao, HB Wen, M Wang 等 (7 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> When the symbolic route remains unresolved, a complementary MLLM branch provides an image-grounded reasoning path from the problem evidence. On Geometry3K and PGPS9K, SynGeo achieves state-of-the-art performance across

---

### [126] CHORD: A State-Space EEG Foundation Model with Low-Rank Cross-Channel Coupling

**链接**: https://arxiv.org/abs/2612.26484
**作者**: Ah-Yeong Jeong, Heung-Il Suk
**来源**: cs.LG
**匹配关键词**: EEG, BCI, Brain-Computer Interface, Foundation Models, EEG Foundation Model
**相关性评分**: 11.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) non-invasively records brain activity with millisecond-scale temporal resolution, and advances in deep learning have broadened its use across clinical and brain-computer interface (BCI) applications. Recent EEG foundation models have shown that self-supervised pretraining on large unlabeled corpora yields representations that transfer across diverse downstream tasks. However, most use Transformer backbones, whose computational cost scales quadratically with sequence length. In response, approaches based on structured state-space models (SSMs) have emerged as an efficient alternative for long EEG recordings; however, such approaches either operate on a fixed channel subset or flatten channels into an arbitrary sequence, limiting their ability to explicitly model spatial organization and dynamic interactions across channels. To address these limitations, we introduce CHORD, an EEG foundation model that jointly captures channel-specific temporal dynamics and c

---

### [127] Motor Imagery EEG Signal Classification Using Machine Learning for Brain-Computer Interfaces: A Comparative Analysis

**链接**: https://arxiv.org/abs/2612.25547
**作者**: Subrato Bharati
**来源**: cs.LG
**匹配关键词**: EEG, BCI, Brain-Computer Interface, Motor Imagery
**相关性评分**: 10.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper focuses on the classification of motor imagery for EEG-based brain-computer interface (BCI) applications using machine learning. This technology will assist patients with motor disabilities, support rehabilitation and diagnosis, and open the path to future human-computer interactions. This paper presents a comprehensive comparative analysis of six different models with the combination of deep learning and traditional machine learning models within a unified processing framework, covering CNN, LSTM, EEGNet, hybrid CNN-LSTM, Random Forest, and SVM models. Extensive experiments on motor-imagery EEG data demonstrate that the hybrid CNN-LSTM achieves superior performance, outperforming all other models in terms of all evaluation metrics. A detailed quantitative and qualitative analysis is performed based on confusion matrices, class-wise error rates, misclassification trends, calibration curves, feature-importance analysis, and model interpretability, providing a robust understan

---

### [128] The power of simplicity: band power outperforms frozen EEG embeddings in a controlled temporal test

**链接**: https://arxiv.org/abs/2612.25770
**作者**: Marzieh Zare, Samer Zumot
**来源**: q-bio.QM cs.LG cs.NE
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG foundation models often encode short windows independently. Can a readout use the resulting sequence of vectors to detect how periods of strong and weak alpha activity cluster over time? Each of 96 synthetic families contained 60 four-second EEG-like windows. We arranged the same windows in five orders using a Hurst parameter $H$ to control alpha-amplitude persistence. REVE, LaBraM and CBraMod encoded each window independently. An external regression predicted $H$ from lag statistics of the vector sequences or of measured alpha and broadband power. In exploratory analyses of ds004504 (45 participants) and CAUEEG (11 evaluation recordings), we predicted the detrended fluctuation analysis (DFA) exponent of the alpha envelope. The readout predicted $H$ from the embeddings of all three models. Shuffling the windows removed that accuracy. Held-out $R^2$ was 0.561 for REVE, 0.514 for CBraMod and 0.391 for LaBraM, compared with 0.650 for measured power. All three paired 95% intervals favo

---

### [129] EEG Dataset-based Transformer Models for Automatic Detection of Schizophrenia-related Brain Disorders

**链接**: https://scholar.google.com/scholar_url?url=https://www.scienceopen.com/hosted-document%3Fdoi%3D10.57197/JDR-2026-0966&hl=zh-CN&sa=X&d=5858613109138243248&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9ecsoW8JpqelWiKSd82dp9kk&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: M Alarfaj, N Alsharif, MI Uddin, I Saeed - Journal of Disability Research, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study evaluates a compact transformer classifier using the public Repository for Open Data (RepOD) EEG dataset of 14 participants … compact transformer architecture using EEG data to automatically classify schizophrenia from healthy

---

### [130] Fuzzy Logic-Driven EEG Model for Real-Time Cognitive Profiling in Adaptive Learning

**链接**: https://scholar.google.com/scholar_url?url=https://api.taylorfrancis.com/content/chapters/edit/download%3FidentifierName%3Ddoi%26identifierValue%3D10.1201/9781042054329-13%26type%3Dchapterpdf&hl=zh-CN&sa=X&d=15477605400181631133&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9edXBwho90g9P1Bggy02tYyc&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: S Das, NK Kamila, A Dash - Emerging Trends in Evolving Technology, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> systems using EEG signals. The goal of the present research was to develop a fuzzy logic-based EEG ( electroencephalogram ) adaptive … beta frequency bands and the attention-related indices obtained from the EEG readings. The system

---

### [131] Scalable machine learning techniques for epileptic seizure recognition using big data EEG analytics

**链接**: https://scholar.google.com/scholar_url?url=https://api.taylorfrancis.com/content/chapters/edit/download%3FidentifierName%3Ddoi%26identifierValue%3D10.1201/9781003644675-10%26type%3Dchapterpdf&hl=zh-CN&sa=X&d=9077077312291849674&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9ecmINE_ZTPsCraVUnb23I8G&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: A Mishra, S Bhattacharya, B Bhushan - … -driven Informatics and Medical Internet of …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We can detect the growth of the tumor with the epilepsy data of EEG by using machine … architecture of big data analytics for epileptic seizures ( EEG ) and the use of different supervised, … Therefore, by applying various ML techniques to

---

### [132] SMARTNet: Signal Mapping and Adaptive Recognition Technique Network for Detecting Harmful EEG Patterns

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2306-5354/13/12/1546&hl=zh-CN&sa=X&d=9377300594057273813&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9ecDaFUmZFU9LIoE-wMEa-Br&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: B Deng, L Wu, S Li, C Deng, R Ju, J Wang 等 (8 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study utilized 106,800 labeled EEG annotations from 17,089 EEG recordings in 1950 patients. Expert labeling for model training and validation was conducted by the Critical Care EEG Monitoring Research Consortium (CCEMRC). Each

---

### [133] NeuroMDD: Frontal EEG Biomarker Discovery and Cross-Dataset Replication for Major Depressive Disorder

**链接**: https://arxiv.org/abs/2612.26612
**作者**: Rashmi Thimmaraju and Abla Bedoui
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Major depressive disorder (MDD) is a prevalent psychiatric condition for which reliable and reproducible neurophysiological biomarkers remain difficult to establish. Electroencephalography (EEG) provides a noninvasive approach to investigating depression-related neural activity, yet variability across datasets, recording protocols, and analytical methods complicates biomarker identification and clinical translation. We present NeuroMDD, a frontal EEG biomarker discovery and cross-dataset replication study that integrates statistical association testing, temporal stability assessment, independent external replication, and permutation-validated machine learning. To assess cross-dataset reproducibility, we examine an independent NEMAR cohort of 56 participants (29 with MDD and 27 healthy controls), where frontal beta-power associations at Fp1 and Fp2 replicate in direction and remain significant after multiple-comparison correction. We further evaluate individual-level predictive performa

---

### [134] EEG -based Profiles and Their Cognitive and Clinical Correlates in Individuals at Clinical High Risk for Psychosis

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchsquare.com/article/rs-11788539/latest.pdf&hl=zh-CN&sa=X&d=11057669506885266320&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9efwVanuBehH4GBVogK4F5dC&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: Y Oh, V Ryu
**来源**: 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Background The clinical relevance of electrophysiological heterogeneity in individuals at clinical high risk for psychosis (CHR) remains uncertain. We examined whether EEG -based profiles distinguished cognition, baseline clinical characteristics

---

### [135] Hyperscanning EEG Study of Shared Moral Decision‐Making: Neural Oscillations and Cognitive‐Affective Styles

**链接**: https://scholar.google.com/scholar_url?url=https://onlinelibrary.wiley.com/doi/abs/10.1111/ejn.70776&hl=zh-CN&sa=X&d=276170954847199090&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9edk3uac9Ob-y53xBFvYYX2r&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: K Rovelli, A Daffinà, M Balconi - European Journal of Neuroscience, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Moral decision‐making in social contexts engages complex neurophysiological and interpersonal processes. This study aims, first, to examine the neural mechanisms associated with the construction of shared moral decisions, focusing on oscillatory

---

### [136] Heterogeneous frequency-domain and brain connectivity feature learning and interaction for cross-subject EEG emotion recognition

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0925231226033813&hl=zh-CN&sa=X&d=9483866914403588971&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9eeoqQkHtPCTBiXuiiG8AnyE&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: Z Li, S Zhong, CM Vong, Y Wen, T Chen, C Chen - Neurocomputing 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To characterize the emotional state, a diverse set of EEG features is extracted from EEG signals such as frequency domain features and … EEG -based emotion recognition usually extracts some highly discriminative features from EEG signals to

---

### [137] May (A) I Help You?: An EEG Study on How AI Scaffolding Influences Flow in Software Development

**链接**: https://scholar.google.com/scholar_url?url=https://aisel.aisnet.org/sighci2026/38/&hl=zh-CN&sa=X&d=14298241593545569791&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9eeFhJr-bMnaN4ibbBlu4dbH&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: KZ Kang, FFH Nah, KL Siau
**来源**: 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Artificial intelligence (AI) scaffolding can improve coding performance, yet its effects on developers’ flow remain unclear. Drawing on flow theory and a human–AI assemblage perspective, we examine perceived autonomy as an explanatory

---

### [138] SpectralBind: Learning Cross-Spectral Relation Tokens for EEG -to-Image Retrieval

**链接**: https://scholar.google.com/scholar_url?url=https://dl.acm.org/doi/abs/10.1145/3862739.3863338&hl=zh-CN&sa=X&d=15521487056597087830&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9ed8Xr2JSiXPNa2O5ypQW7WD&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: Z Wang, W Zhu - Proceedings of the 8th ACM International Conference …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG )-to-image retrieval faces a structural mismatch: waveforms preserve the timing needed for decoding, … for an EEG monitoring system. In this paper, a continuous wavelet transform is proposed to calculate the

---

### [139] Towards Fine-Grained Affective Computing: A Segment-Level EEG Benchmark and a Dynamic Localization Framework

**链接**: https://scholar.google.com/scholar_url?url=https://dl.acm.org/doi/abs/10.1145/3862739.3863288&hl=zh-CN&sa=X&d=5392282417003007384&ei=DmAja6_NOfKM6rQP-duXyAI&scisig=AC6f9ec0qtF7RAE1NJEPWJLCSJOf&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: N Wang, W Zhong, S Ran, S Hu, L Ye - Proceedings of the 8th ACM International …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> stimuli are inherently dynamic, yet existing EEG -based emotion recognition methods mainly … protocol and construct a segment-level EEG benchmark synchronized with audio-visual … and localize emotion-elicited episodes from

---

### [140] Generative pretraining and measurement calibration for recovery of electroencephalographic contrasts

**链接**: https://arxiv.org/abs/2612.25230
**作者**: Xiao Jia
**来源**: q-bio.NC cs.AI
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Partially observed electroencephalography (EEG) trials contain measurements that can improve comparisons of brain responses across experimental conditions. Recovering this information requires a link between waveform reconstruction and the contrast an experiment is designed to measure. We present observation-anchored reconstruction, which adapts a generatively pretrained EEG encoder and decoder to predict trial-specific waveform corrections from visible measurements. The corrections preserve the recording's original sampling and amplitude scales. Prediction errors in complete trials calibrate condition contrasts and quantify their uncertainty; adjusting missing samples makes the completed EEG reproduce these estimates while preserving observed values. In two prespecified evaluations with temporal gaps imposed on preprocessed affective-picture and facial-emotion recordings, primary contrast error decreased in every participant. Relative to equally calibrated strong controls, contrast-wa

---

### [141] ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**链接**: https://arxiv.org/abs/2612.25973
**作者**: Jun Ye, Yuting Li
**来源**: cs.LG q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer, an interaction-regulated token mixer inspired by the social force model. It recasts token updating as a particle system under three forces. A drive binds each token to its own evidence, an attraction gathers related tokens, and a repulsion separates near-duplicates, preserving global context without homogenizing local evidence. We further derive a closed-form relaxation that evaluates the interaction field at the initial token state, avoiding an explicit iterative rollout while retaining the $O

---

### [142] What Do Foundation Models Know About Physics?

**链接**: https://arxiv.org/abs/2612.08881
**作者**: Meng Wang, Mingyang Bao, Xiangtai Li, Shengqiong Wu, Hao Fei
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [143] Looking One Row Ahead: Posterior Uncertainty within Tabular Foundation Models

**链接**: https://arxiv.org/abs/2612.26375
**作者**: Simon Strebl and Tim Jahn
**来源**: stat.ML cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Martingale posteriors replace the prior and likelihood of Bayesian inference by a predictive rule that imputes the unobserved part of the population, and tabular foundation models (TFMs) are strong predictive rules for small tables. Predictive resampling with a TFM, however, needs one network call per imputed row and takes minutes per posterior. Yet the TFM already knows how uncertain it is. One only has to ask it the right way. We show that looking one row ahead suffices for the first two moments of the regression function, through which regression coefficients depend on the population. For a coherent predictive rule, the look-ahead yields the posterior covariance exactly. Against a TFM's drift, it is robust. Our method needs no extra training, applies to any non-copying TFM, and is fast. An additional look-back corrects the width of the posterior by observing how far the center moves when rows are left out, and the covariance is widened to match. On an established benchmark and again

---

### [144] Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration

**链接**: https://arxiv.org/abs/2612.26093
**作者**: Kezheng Xiong, Shiyun Xu, Sheng Ao, Mingming Wang, Siqi Shen, Chenglu Wen 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual Foundation Models (VFMs) have demonstrated strong capabilities in visual-geometric tasks such as image matching and 3D reconstruction. Recent work has revealed the potential of VFMs in label-free indoor RGB-D registration, where the visual modality is intrinsic to the task. A natural question follows: can this success extend to more challenging outdoor scenarios characterized by sparse, irregular LiDAR data with only partial visual coverage? We answer this with PROMOTER, a novel teacher-student framework for unsupervised LiDAR registration that bridges visual priors and sparse LiDAR geometry. To leverage pre-trained geometric priors for 3D registration, we must disentangle them from confounding signals introduced by modality and task gaps under partial visual coverage. To this end, we introduce a lightweight Adaptive Prior Integrator that extracts and integrates these priors into an enhanced teacher, together with a Perceptual-Geometric Labeler that produces high-quality pseudo-

---

### [145] Tabular Foundation Models Across Data Regimes: A Multi-Dimensional Comparison with Traditional Learners

**链接**: https://arxiv.org/abs/2612.25964
**作者**: Srivarsha Inkollu, I. Sreedhar, and A. Arjuna Rao
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) leverage patterns acquired during pretraining to make predictions from small labelled contexts, but their relative value may change as task-specific training data accumulate. This study examines that relationship through a two-stage benchmark and a multi-dimensional assessment of predictive performance, calibration, memory use, and inference latency. The results show that TabPFN-v2 has its clearest predictive advantage when labelled data are scarce. Although it achieves the highest aggregate ROC-AUC across the evaluated training sizes, its advantage over the best-performing conventional baseline contracts overall as training-set size increases, with the aggregate performance gap narrowing by approximately 75% from the smallest to the full-data setting. The multi-dimensional results also expose trade-offs that a single predictive metric cannot capture: TabPFN-v2 has higher memory requirements and inference latency than conventional learners, while calibr

---

### [146] How Much MRI Preprocessing Is Enough? The Cost-Utility Frontier of Data Standardization for Brain MRI Foundation Models

**链接**: https://arxiv.org/abs/2606.08164
**作者**: Jiangshuan Pang, Yiting Deng, Wangyang Tang, Jing Yan, Zhixuan Cheng, Youzhe He 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [147] Frozen RNA Foundation Models Already Generalize: On-Policy Iterative Refinement with Vizsla

**链接**: https://arxiv.org/abs/2612.25654
**作者**: Qunbo Zhou
**来源**: cs.LG q-bio.BM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> RNA foundation models predict secondary structure accurately within familiar families but often generalize poorly to new ones. Here, we show that a decoder can recover transferable folding patterns from these models without updating their weights. Our method, Vizsla, combines intermediate layers of frozen RNA foundation models with thermodynamic pairing probabilities to predict a two-dimensional map of base pairs. Vizsla encodes the sequence once, then revises the map by preserving confident stems and reconsidering competing pairs. Training on incomplete reference structures teaches the decoder to add missing pairs but gives it no examples of incorrect pairs to remove. We therefore train it for one additional epoch on its own partial predictions, with three teachers providing feedback on each candidate pair. On 18,718 RNAs from held-out families in CHANRG, increasing refinement from one to eight rounds lowers F1 under supervised training alone but raises it after on-policy distillation

---

### [148] Encode to Decode: Scalable Knowledge Graph Foundation Models from Embedding Models

**链接**: https://arxiv.org/abs/2612.22051
**作者**: Jaejun Lee, Joyce Jiyoung Whang
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [149] Benchmarking the Transferability of Vision Foundation Models to Medical Image Classification

**链接**: https://arxiv.org/abs/2612.25528
**作者**: Fuping Wu, Xi Jia, Rima Mustafa, Mateusz C. Florkow, Tobias H. Dovmark, Jiahua Li 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models (VFMs) pre-trained on large-scale natural image datasets have shown remarkable transferability across visual domains, yet their systematic evaluation for medical imaging remains limited. In this work, we benchmark 16 non-medical VFMs, both convolutional and transformer-based, on 20 medical image classification datasets from the MedMNIST and MedIMeta collections and on retinal fundus images from the UK Biobank (UKBB). We assess their performance under three learning paradigms, supervised fine-tuning, semi-supervised learning, and multi-task learning, to examine how pre-training objectives, model families, and data scales affect transfer efficiency. Under linear probing, vision transformers (ViTs) outperform convolutional networks (CNNs) on all 20 datasets (+4.1 accuracy and +6.7 Cohen's Kappa points for the family means). Fine-tuning the encoder narrows the architecture gap to about one point, and its benefit over linear probing grows with the size of the target

---

### [150] TAP-CT: 3D Task-Agnostic Pretraining of Computed Tomography Foundation Models

**链接**: https://arxiv.org/abs/2512.00872
**作者**: Tim Veenboer, George Yiasemis, Eric Marcus, Vivien Van Veldhuizen, Cees G. M. Snoek, Jonas Teuwen 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [151] Controlling Feature Reliance in Radiology Foundation Models through Representation Shaping

**链接**: https://arxiv.org/abs/2612.26318
**作者**: Tristan Gallent, Ching Fang, Vera Sorin, Maxwell Reynolds, Jack Wessell, Gian Marco Conte 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are entering radiology as general-purpose image encoders and vision-language report generators, yet they inherit confounding associations such as treating a chest tube as evidence of pneumothorax rather than pleural air itself. Standard fixes like rebalancing training data require scarce counterexamples, while erasing concepts from internal features discards shared clinical anatomy and cannot target generative pathways. To separate what a model encodes from what a prediction relies on, we introduce concept-invariant fine-tuning (CIFT), which locates a named confound inside internal representations and penalizes how much a decision depends on it. Across 222 naturally confounded chest X-ray classification tasks, CIFT improves balanced diagnostic discrimination in 214 while preserving median overall performance, outperforms erasure and adversarial baselines, transfers across hospitals, and mitigates paired confounds, with gains predictable beforehand. In two clinical rep

---

### [152] OmniEdu: Open Foundation Models for Learning and Teaching

**链接**: https://arxiv.org/abs/2609.23088
**作者**: Hao Liang, Qihan Lin, Meiyi Qiang, Linzhuang Sun, Hengyi Feng, Mingrui Chen 等 (8 人)
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [153] XR-Harness: Unified Embodiment Primitives for Physical Foundation Models

**链接**: https://arxiv.org/abs/2612.26417
**作者**: Heiro Lin, Vincent Chen, Haolin Zhuang, Alan Song, Niko Huang, Ebbo Xue 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose physical intelligence requires more than learning direct mappings from observations and states to actions. It requires organizing sustained, goal-directed interaction across multiple representations of a continuously evolving physical world, where models reason, act, verify outcomes, and revise plans while linking decisions, physical consequences, and corrections. By relating actions to observed effects over time, models can learn the underlying structure, dynamics, and causal relationships of the physical world, enabling increasingly complex and compositional problem solving. We present XR-Harness, a unified framework for physical-world interaction and agentic experience generation that unlocks existing foundation models today while laying a learning-ready foundation for next-generation physical foundation models. Its Robot Agent Protocol (RAP) makes embodiment a runtime-discoverable context rather than a hardcoded assumption, exposing unified embodiment primitives and

---

### [154] FairRSFM: A Biome-Aware Benchmark and Debiasing Framework for Remote Sensing Foundation Models

**链接**: https://arxiv.org/abs/2610.05790
**作者**: Md Aminur Hossain, Omkumar Vaghasiya, Rajeev Ranjan Dwivedi, Vinod Kurmi, Sanjay K. Singh, and Biplab Banerjee
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [155] CoLa-WAM: Learning Compact Task-Aware Latents for Real-Time World Action Models

**链接**: https://arxiv.org/abs/2612.26488
**作者**: Zhinan Yu and Yuhang Huang and Yijie Tang and Xuan Lv and Zhiyuan Yu and Junyan Xu and Zheng Qin and Jiazhao Zhang and Yongjun Wang and Renjiao Yi and Chenyang Zhu and Ruizhen Hu and Kai xu
**来源**: cs.RO cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> World action models (WAMs) improve robotic action generation by jointly modeling future observations and actions, enabling policies to anticipate the consequences of their actions and act more robustly. Pixel-space WAMs, however, incur high inference latency by synthesizing future frames, hindering real-time control. Recent latent-space WAMs avoid pixel-level synthesis by predicting in the feature space of pretrained visual foundation models, but their dense scene representations retain task-irrelevant information and remain costly to process because of their large token counts. To address these limitations, we present CoLa-WAM, which learns a compact latent space that preserves task-aware information for future prediction and action generation. CoLa-WAM extracts object-centric features with DINOv3 and geometric features with Depth Anything 3, then uses language- and state-conditioned attention to aggregate them into compact latents. Historical features are also fused into the current 

---

### [156] Federated Learning Beyond Training: From Keeping Data Local to Keeping Decisions Private

**链接**: https://arxiv.org/abs/2612.26614
**作者**: Yan Sun and Dacheng Tao
**来源**: cs.LG cs.DC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Federated learning began with a practical question. How much can participants learn together when they cannot pool their examples? We review how this constraint shaped optimization, communication, generalization, and privacy in federated training. Foundation models bring two further questions into focus. When data owners and compute providers differ, a scheduler can change which sources contribute to training. When a deployed model serves a user, its responses can elicit private information even if its parameters remain frozen. We argue that federated systems should specify whose data contribute to training and who can observe the final decision at inference. For training, we formulate a time-to-quality objective subject to data placement and source coverage constraints. For inference, we distinguish the information revealed by the decision from the additional information revealed by the interaction. In a binary selection task, a provider that observes an accurate decision must learn s

---

### [157] It's the Decoder, Not the Representation: Frozen Generalist Transformers for 3D Medical Segmentation

**链接**: https://arxiv.org/abs/2612.25821
**作者**: Jayaraman J. Thiagarajan, Rushil Anirudh, Mahima Chaudhary
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In natural images, vision foundation models (FMs) have converged on three observations. A single frozen backbone serves many tasks with light heads, vision transformers (ViTs) perform on par with convolutional networks (CNNs), and a generalist matches domain specialists. 3D medical FMs follow this recipe, but in segmentation the observations have not held. ViT FMs trail CNN FMs, frozen FMs trail nnU-Net trained from scratch, and generalists often trail modality specialists. We show that the decoder rather than the representation is largely responsible. We introduce GRAFF (Grid-Resolved Aggregation of Frozen Features), a decoder for frozen plain ViTs that fuses all tapped depths on one token grid, aggregates context before restoring resolution and reads the shallow depths through per-token linear lifts. It handles tokens of any size and shape and is matched in size to standard decoders. With GRAFF, all three observations hold. On the CNN and the ViT of nnFoundation, which share their co

---

### [158] A Hybrid AI Architecture for Cardiac Arrest Early Warning Using Multimodal Foundation

**链接**: https://arxiv.org/abs/2612.25180
**作者**: Abrar Shahriar, Qurat Ul Ain Mastoi, Khoa Phung, and Muhammad Aslam Jarwar
**来源**: eess.SP cs.CY cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Early warning of cardiac arrest remains a critical challenge in continuous patient monitoring. To address this challenge, this study proposes a hybrid artificial intelligence architecture comprising three integrated components: a learned multimodal risk model, deterministic clinical rules, and autonomous monitoring agents. The predictive branch analyses electrocardiography (ECG), photoplethysmography (PPG), arterial blood pressure, and heart rate signals. Within this branch, engineered physiological features are fused with embeddings derived from the ECG-FM and PaPaGei-S foundation models. A Wav2Arrest-based temporal network subsequently estimates the probability of arrest at 1, 6, and 24-hour horizons,in addition to the time to event. Concurrently, a rule-based branch computes the National Early Warning Score 2 (NEWS2), physiological trend scores, and predefined escalation criteria. A decision agent reconciles the outputs of both branches, documents the evidence underlying each alert,

---

### [159] Lifting with Nothing: Do We Need Complex Architectures for 2D-to-3D Lifting?

**链接**: https://arxiv.org/abs/2612.25790
**作者**: Irhas Gill, Ravi Garg, Mahalakshmi Sabanayagam, Hemanth Saratchandran and Simon Lucey
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recovering 3D structure from 2D landmarks without 3D supervision is fundamentally ill-posed. Classical non-rigid reconstruction methods address this ambiguity through explicit structural priors, yet modern neural 2D-to-3D lifting approaches succeed largely without them. This raises a fundamental question: what inductive biases enable neural networks to learn meaningful 3D structure from 2D observations alone? We investigate this question through deep linear networks, showing that depth alone can provide a powerful inductive bias for unsupervised 3D lifting. We relate this behaviour to the spectral properties of both the input 2D landmarks and predicted 3D shapes, connecting the effectiveness of deep linear networks to their implicit low-rank bias. Leveraging these insights, we train a linear model with only 1,785 parameters on Human3.6M and no explicit 3D supervision that outperforms several RGB-based foundation models with billions of parameters, demonstrating exceptional parameter ef

---

### [160] Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors

**链接**: https://arxiv.org/abs/2612.25705
**作者**: Justin Yue, Anatulya Nandi, Neda Farahmandi, Stanley Lew, Xiang Chen, Jiasi Chen 等 (8 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cooperative simultaneous localization and mapping (C-SLAM) underpins emerging multi-agent applications such as collaborative AR/VR and multi-agent robotics. While decentralized C-SLAM removes the reliance on central infrastructure, existing systems typically exchange sparse visual features over peer-to-peer links and rely on coupled joint pose graph optimization (PGO), where noisy inter-agent constraints can compound errors and deform locally consistent maps. In this paper, we present Coop3rSLAM, a decentralized, infrastructure-less monocular cooperative SLAM framework powered by dense 3D reconstruction priors from vision foundation models. Rather than coupling peer trajectories all together in a joint PGO, Coop3rSLAM decouples local trajectory optimization from inter-agent alignment: first, incoming peer keyframes are relocalized directly into each receiver's local map, turning the subsequent multi-agent merging and alignment step into a lightweight direct correspondence problem. To r

---

### [161] Detect and Mask: A Model-Agnostic Pipeline for Artifact Robustness in H&E Whole-Slide Images

**链接**: https://arxiv.org/abs/2612.25650
**作者**: Jo\~ao D. S. Marques, Ana Beatriz Vieira, Andr\'e Forjaz, Ashley Kiemen, Denis Wirtz, Arlindo L. Oliveira
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Segmentation models are widely used in digital pathology, but they are usually trained on clean, curated data and can fail silently when whole-slide images (WSIs) contain artifacts such as tissue folds, pen markings, air bubbles or out-of-focus regions. Current practice either discards affected tiles, losing usable tissue, or retrains the downstream model on an- notated artifacts, which requires substantial annotation effort and revalidation of deployed models. We propose Detect and Mask, a model-agnostic pipeline that can be attached to an existing workflow without retraining the downstream model: a classifier flags tiles with artifacts, a segmentation model delineates the artifact regions at pixel level and these regions are masked before the tile reaches the base model. To train the pipeline, we build ArTCGAfact, a dataset of TCGA tiles with manually refined pixel-level artifact masks, and benchmark convolutional and pathology foundation models for artifact detection and segmentatio

---

### [162] ECG-CAST: Pretraining an ECG Foundation Model on Machine-Generated Interpretations

**链接**: https://arxiv.org/abs/2612.25692
**作者**: Nima Hadidi, Michael Yuan, Jonathan C. Kao
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can routine machine interpretations of electrocardiograms (ECGs) supervise an ECG foundation model? ECG-CAST (Computer-Annotated Supervised Training) is a structured state space model (S4) pretrained to predict 86 machine-reported findings on 709,587 MIMIC-IV-ECG recordings. We compared ECG-CAST with an identical 250 Hz S4 trained from scratch with R-Drop. On six echocardiographic outcomes in EchoNext, pretraining improved macro AUROC at all eight training sizes for each of three seeds. Mean gains peaked at 410 labeled ECGs (+0.0452, from 0.7218 to 0.7670) and fell to 0.0052 at 26,218 ECGs. Pretraining improved mean macro AUROC on 10 of 11 benchmark tasks, raising the nine-dataset mean from 0.9275 to 0.9386. Three existing ECG foundation models fine-tuned using a published protocol averaged 0.9291--0.9315. These results demonstrate that supervision from routine machine-generated ECG interpretations can yield a compact, competitive foundation model that transfers to echocardiographic ou

---

### [163] A Self-Supervised Foundation Model for Cellular Morphology in Computational Pathology

**链接**: https://arxiv.org/abs/2612.26689
**作者**: Kaiwen Sun, Qing Xia, Hui Sun, Wenji Wang, Lixing Tan, Yuting Guo 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Computational pathology relies on visual representations that transfer across diagnostic and prognostic tasks. Most pathology foundation models learn from tissue patches, combining information from multiple cells and the surrounding stroma in a single regional embedding. Although effective for tissue-level analysis, this aggregation obscures subtle differences in cell morphology and makes it difficult to distinguish intrinsic cellular features from tissue architecture. We introduce CFM, a cell-centered foundation model designed to capture cellular morphology and the immediate tissue environment. A field-of-view (FOV) study identifies $24~\mu\mathrm{m}$ as an effective crop size. Using morphology-based sampling at this scale, we select 92 million representative cell-centered images from 9.3K whole-slide images (WSIs) spanning 11 cancer types. We continue self-supervised pretraining of a DINOv2 Vision Transformer on these images without cell-type labels. We evaluate frozen encoders on fo

---
