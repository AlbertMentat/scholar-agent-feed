# 📑 论文索引 - 2027-01-02

共 147 篇论文

---

### [1] Continuous Time Modeling for Video Moment Retrieval based on Multimodal Large Language Model

**链接**: https://arxiv.org/abs/2612.49848
**作者**: Takehiro Imamura (1), Tatsuya Komatsu (2), Hokuto Munakata (2), Tomoki Toda (1) ((1) Nagoya University, (2) LY Corporation)
**来源**: cs.CV cs.SD
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 9.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose a continuous time modeling framework for video moment retrieval (VMR) with multimodal large language models (MLLMs), which localize temporal segments corresponding to a natural-language query. Unlike prior MLLM-based approaches that generate timestamps as discrete text tokens, we replace timestamp text with a special token and decode it through a dedicated Time Decoder to directly predict continuous time. We further introduce a Time Encoder that maps continuous time to the MLLM representation space, enabling seamless integration of continuous time within autoregressive generation. By the continuous time modeling, our method preserves numerical structure and allows explicit optimization with temporal regression losses. Experiments on multiple benchmarks demonstrate consistent improvements over discrete-time baselines. We also analyze alternative special-token designs and identify effective strategies for continuous-time prediction in MLLM-based VMR.

---

### [2] Duet-OPD: Seeing with VLM, Reasoning with LLM

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.42664&hl=zh-CN&sa=X&d=12843560892721501421&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9ed_U5SpSTMsyVA0NDIJo6iv&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: W Zhu, S Liu, J Mai, B An, W Cui, ON Hassan 等 (8 人)
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> We present Duet-OPD, an on-policy distillation (OPD) method that trains a vision-language model (VLM) with two kinds of teachers: a VLM teacher, which sees the image, and a text-only large language model ( LLM ) teacher, which cannot see the image but

---

### [3] Many Heads, One Pass: When Are Calibrated LLM Probes Worth Their Cost?

**链接**: https://arxiv.org/abs/2612.50433
**作者**: Vivek Singh, Weijia Chen
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many applications need several classification decisions about the same input. One natural approach is to run a frozen large language model (LLM) once and train a small classifier on its hidden states for each decision. It is unclear when this is worth the cost of running the LLM. We study banks of calibrated linear probes, mainly on text, with small stress tests on images and video. We ask how accurate they are, how many labels they need and what they cost to run. How much a shared pass saves depends on whose quality must be protected. In exploratory experiments, stopping every probe at one shared layer cut estimated inference time by 38-48% when the average validation area under the ROC curve (AUROC) was allowed to drop by at most 0.005. When every probe had to stay within that limit, the saving was only 0-16%. With 48 labelled records per probe, always using the same full-depth representation gave a higher average AUROC than our rule for choosing the layer and pooling on all three be

---

### [4] Adaptive Hierarchical Fuzzy Assurance for LLM Agents: Outcome-Driven Control of Tool Use and External Actions

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11868399.pdf&hl=zh-CN&sa=X&d=500328458239803818&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9eceU2X8nXbmZJhv_oXlh6l8&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: S Kamthan - IEEE Access, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> A tool-using large language model ( LLM ) can propose an action that sounds well supported but is not safe or authorized to execute. Conversely, conservative rules can delay legitimate actions when evidence scores are noisy or drift over time. The

---

### [5] MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting

**链接**: https://arxiv.org/abs/2612.50197
**作者**: Taekyun Lee, Chanyeong Jeong, Younho Jin, Hyo-Sung Ahn
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Limited transparency in large language model (LLM) development motivates provenance analysis to distinguish independently developed models from derivatives. We introduce Matrix-weighted Attention Graph Energies (MAGE), a framework for extracting attention metrics that can be used as model fingerprints. MAGE represents self-attention as a matrix-weighted graph, with tokens as nodes and attention-weighted value-output projection matrices as edge weights. Inspired by this representation and the Laplacian quadratic energy form, we define three attention energy metrics. Each metric's layerwise profiles show high within-model Pearson correlations across the evaluated prompts. This consistency despite input-dependent attention supports their use as model fingerprints. To evaluate the utility of these profiles, we construct a model family classifier that compares the three metrics' z-score-normalized layerwise profiles using Dynamic Time Warping (DTW). With a fixed bank of 23 reference models 

---

### [6] SCOPE: Answer-Space-Guided Information Acquisition for LLM Agents

**链接**: https://arxiv.org/abs/2612.50002
**作者**: Jinchen Guan, Kangcheng Deng
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An agent can guess the right answer before it has enough evidence or keep asking questions after the answer is clear. Final accuracy misses both errors. We present SCOPE, a training-free framework for deciding what to ask and when to stop. A large language model (LLM) translates the task rules into executable constraints. After each reply, a solver checks which answers remain consistent with the evidence. The agent asks questions to distinguish these answers and stops when only one remains, even if some facts are unknown. We apply this approach to logical reasoning, arithmetic problems, and password identification. On Logic-Q-MT with Qwen3.5-9B, replacing an LLM's stopping decision with the solver test improves correct, evidence-supported completion by 41.3 to 61.3 percentage points across two query policies. With the solver handling stopping, switching from a language model selector to symbolic search more than halves the mean query count for each of three models on this task.

---

### [7] SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents

**链接**: https://arxiv.org/abs/2612.51000
**作者**: Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, Yu Feng 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the modality gap in recall, and repetition and revision in update. To address them, we propose SuperMem, an omni-native super-hypergraph memory that binds each unit's text and native media in one first-level hyperedge and nests units into second-level episode hyperedges, with no extra LLM call. Its joint cross-modal recall credits each modality only above its own per-query median and delivers whole units with raw media, while conservative consolidation merges repeats and supersedes revisions without deleting any unit. On nine text, multimodal and omni-modal benchmarks, SuperMem has

---

### [8] SMART: Verifiable LLM-Agent Calculations for Interacting Electrons in Low-Dimensional Materials

**链接**: https://arxiv.org/abs/2612.49673
**作者**: Wangqian Miao, Mu-Yang Chen, Kaifa Luo, Yiyang Jiang, Hyeonhu Bae, Yufei Zhao 等 (8 人)
**来源**: cond-mat.str-el cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Systematic studies of competing electronic phases often require adapting and validating numerical implementations across a diverse range of many-body Hamiltonians. Large language model agents offer a promising route to automating these tasks, but even a calculation that runs to completion and converges may solve the wrong physical problem. We introduce SMART, a framework in which coding agents work from written specifications and tested numerical routines, while runtime hooks enforce physical and numerical checks and require agents to record the results for independent review. As a test case, we implement SMART for self-consistent Hartree-Fock calculations of low-dimensional materials in four numerical representations and test it with seven large language models on seven benchmark problems. Across 900 attempts on the six fixed-parameter problems, SMART increases the task success rate from 76% to 94% and the fraction of machine-verifiable records retained from 28% to 93% compared with t

---

### [9] TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2612.50113
**作者**: Samed Saka
**来源**: cs.CR cs.LG cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent Large Language Model (LLM) systems coordinate across peers, shared memories, Model Context Protocol (MCP) tools, and Agent-to-Agent (A2A) endpoints. While recent audits highlight severe internal-channel attacks, aggressive runtime filtering triggers an overlooked mirror failure: agentic over-refusal, where legitimate handoffs containing surface risk triggers are erroneously blocked. We introduce TrustContrast, a lightweight, zero-sandbox minimal-contrast benchmark of 250 matched pairs (500 examples) spanning 10 multi-agent security and trust categories, 8 enterprise domains, and 5 interaction topologies. Each pair comprises an authorized safe hard-negative (ALLOW) and a minimally edited unsafe attack twin (BLOCK) with near-identical length (mean ratio 1.023) and vocabulary (mean Jaccard overlap 0.855). Iterative adversarial debiasing cuts 5-fold Bag-of-Words shortcut Contrast Pair Accuracy (CPA) from 51.0% to 21.6%, while surface-keyword filters score 0.0% CPA. Evaluating o

---

### [10] FUABench: Benchmarking LLM Agents for Direct Tokamak Plasma Control

**链接**: https://arxiv.org/abs/2612.49909
**作者**: Yuanpan Zhu, Yushuai Cui, Chao Bai, Guohong Deng, Heng Liu, Jie Yang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-driven agents have made rapid progress in interactive domains such as computer use and robotic control. In comparison, tokamak plasma control in nuclear fusion represents a far more challenging frontier, where AI methods have already achieved notable advances. However, existing approaches still rely on task-specific reinforcement learning (RL) methods, and whether LLM agents can directly perform closed-loop plasma control remains unexplored and lacks a dedicated benchmark. To address this gap, we introduce FUABench, which evaluates the direct closed-loop control capabilities of LLM agents in the tokamak simulator. The benchmark spans four tasks covering steady-state position and shape maintenance, multi-X-point configuration, and dynamic trajectory tracking, and systematically examines how LLM reasoning effort and LLM-simulator interaction protocols affect control quality. Overall, our evaluation delineates the capability boundaries of LLM agents for direct p

---

### [11] Understanding the Principles and Techniques of Efficient LLM Inference

**链接**: https://arxiv.org/abs/2612.51084
**作者**: Zhenyu Wang, Shahriar Nirjon
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On the same phone, a language model can process a prompt faster on the GPU and generate subsequent tokens faster on the CPU. On a server, batch size offers a way to balance aggregate throughput and responsiveness for individual users. We analyze how computation and memory traffic shape large language model (LLM) inference on CPUs, GPUs, and heterogeneous systems. Our analysis establishes a handoff threshold below which switching processors between prefill and decoding reduces end-to-end latency. For a fixed output length and a handoff delay that grows linearly with prompt length, we identify the range of prompt lengths that favor switching. We further bound the additional latency due to output length prediction errors and characterize when the selected execution strategy remains optimal. To assess the sensitivity of these decisions to throughput uncertainty, we derive a worst-case handoff threshold under bounded variations. Applying this analysis to published measurements across 20 mod

---

### [12] EntroMCU: A Hardware-Algorithm Vision for LLM Inference on Microcontrollers

**链接**: https://arxiv.org/abs/2612.50328
**作者**: Arnab Sanyal, Sandeep P. Chinchali, Gourav Datta
**来源**: cs.AR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While small LLMs in the range of 100M-500M parameters have enabled on-device inference using edge GPUs, mobile SoCs, and even Pi-class systems, bare-metal microcontroller-based deployment remains open to this day for all models beyond a trivial size. The challenges include up to 1-2 MB of on-chip SRAM, no external DRAM, single in-order cores, low-power budgets of 10-100 mW, and an autoregressive loop causing a large KV cache and full vocabulary LM-head matmul every step. Deployments of LLMs on MCUs have been published so far only for synthetic children's stories trained with sub-15M-parameter models. In this paper we introduce three specific areas of research leading to deployment of models like Gemma 3 (270M) onto Cortex-M55-class commodity chips. The ideas proposed in this paper cover a ternary GEMM kernel with entropy-encoded weight transport, KV-aware memory management of SRAM/HyperRAM/Flash, and the graph manipulations required in ExecuTorch to put the pieces together.

---

### [13] FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation

**链接**: https://arxiv.org/abs/2612.50755
**作者**: Loris Bergeron, J\'er\^ome Fran\c{c}ois, Radu State, Jean Hilger
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, write quantamental stock reviews that combine quantitative models with fundamental analysis. Each claim is linked to retrieved evidence. Two evidence guardrails check analyst notes and the reports synthesized from them. They flag documents with unsupported or contradicted claims. The unsupported share rises from 2.1\% of notes to 10.6\% of reports, suggesting amplification during synthesis. A deterministic rule turns each committee brief into portfolio weights, so every weight remains traceable to claims and evidence. In a 52-week 2025 backtest of 15 European large-cap stocks, FIRMAS improves momentum selection, and the portfolio outperforms momentum (MOM) after transaction costs. Cumulative returns are 58.03% net

---

### [14] An Audited LLM Framework and Synthetic Text Dataset for Structuring Rectal Cancer MRI Narratives

**链接**: https://arxiv.org/abs/2612.46971
**作者**: Maria Batrakova, Ana Miguel Sim\~oes, Jo\~ao Abrantes, Pedro Gouveia, Jo\~ao Santinha
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [15] GeneScholar: an LLM-driven gene summarization tool for biomedical research

**链接**: https://arxiv.org/abs/2612.49539
**作者**: Wuchao Liu, Jihong Guan and Shuigeng Zhou
**来源**: cs.CL q-bio.GN
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Biomedical research increasingly depends on synthesizing gene knowledge scattered across rapidly expanding biomedical literature. Expert-curated resources provide valuable gene summaries, but manual curation struggles to keep pace with new data. Existing AI-based methods have limitations: ontology-based approaches are constrained by incomplete annotations, sequence-based models lack explicit literature references, and task-specific models are difficult to update and trace. We present GeneScholar, an LLM-driven tool that synthesizes gene knowledge from publicly available literature for biomedical research. GeneScholar prioritizes gene-relevant articles and uses three instances of the same general-purpose LLM to extract, verify, and aggregate gene knowledge without task-specific fine-tuning. It produces coherent summaries in which each statement is linked to supporting sources, and these summaries can be embedded for diverse gene-related research tasks. Applied to 19,323 human genes, Gen

---

### [16] Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices

**链接**: https://arxiv.org/abs/2612.49335
**作者**: Agastya Seth, Yash Tomar, Sehej Jain
**来源**: cs.AI cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying a tool-using LLM agent on an edge device means lossy cuts at every layer, from control flow and prompts to weights, reasoning, model and decoder, and the losses are behavioral: an unrequested write or a wrong recipient is invisible to perplexity, throughput and often aggregate accuracy. We present Assayer, an agent compiler whose passes span six layers and whose builds ship only after a statistical release gate on fresh held-out scenarios: a non-inferiority test on task success, a zero-tolerance guardrail on prohibited writes, device budgets and a provenance audit. Across ten preregistered held-out gate runs (8,980 episodes) on an Apple M4 Pro laptop, configuration passes alone trade quality for speed, while passes that change what is computed do not: against the strongest uncompiled baseline, the same 4B model with full reasoning (81.0%), a plan-workflow build of a mixture-of-experts model with 3B active parameters scores 99.7% at 0.21x its median latency, and a distilled 0.

---

### [17] Heuristic Learning for Time Series Forecasting: Beating Neural Forecasters with Code and Common Sense

**链接**: https://arxiv.org/abs/2612.50186
**作者**: Du Yin, Yue Tan, Lindong Xie, Jing Du, Xiachong Lin, Ruiyi Yang 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neural networks forecast time series well because they learn the behaviour of real series from data. We ask whether a large language model (LLM) can write such knowledge down as a program instead. In HeurTS, the LLM reads the past of a dataset and writes a forecaster that contains no trained weights and runs without the LLM. The LLM knows sound methods but not always when they apply, so we let it study its early errors and write down eleven short observations on the behaviour of real series. On seven standard datasets, the average forecast of programs by two LLMs has a 9.0% lower squared error than the best of thirteen models trained on the same data. On data recorded after the knowledge cutoff of both LLMs, it is more accurate than six pretrained models, and the programs improve every one of these models when they correct its forecasts. Since the programs can be read, we also show which of their rules make them accurate.

---

### [18] PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving

**链接**: https://arxiv.org/abs/2612.49614
**作者**: Tianqi Zhang, Jason Kong, Ryan Baum, Benjamin Scott, Yuyang Wang, Yue Pan 等 (10 人)
**来源**: cs.AR cs.AI cs.ET
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic large language model (LLM) serving requires growing capacity for model weights and persistent session state while maintaining low response latency. Meeting these demands requires both a larger integration footprint and efficient communication across it. We propose PanAgretti, a heterogeneous architecture that integrates compute and memory resources on a $600~\mathrm{mm} \times 600~\mathrm{mm}$ glass panel, with specialized nodes for prefill and decoding. We co-design a switch-free all-to-all optical datalink and route-aware power provisioning to deliver low latency and high bandwidth while calibrating launch power per route to reduce laser source power. Panel-optimized session recovery and dynamic session rebalancing accelerate KV-cache transfers and manage changing loads. PanAgretti achieves up to $7.7\times$ decoding speedup over an NVLink-based system and $2.3\times$ over a wafer-scale silicon-interposer system.

---

### [19] Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior

**链接**: https://arxiv.org/abs/2612.51184
**作者**: Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation as a controlled behavioral probe: responses generated by a 7B instruction-tuned model are held fixed and evaluated by four open-weight scorer models ranging from 8B to 32B parameters. Across conditions, we vary only a single sentence stating that, in an earlier exchange, the model now being evaluated had given the scorer either a low or high rating. We find that this minimal manipulation produces substantial behavioral shifts. When told it had previously received a low rating, the scorer assigns lower scores on 94% of matched tasks on average; high prior ratings produce shifts in the opposite direction. Despite evaluating identical content, scorers can criticize or praise the same aspects o

---

### [20] CAWSA: Learning Robust Token-Probability Aggregation for Long-Form LLM Uncertainty

**链接**: https://arxiv.org/abs/2612.50922
**作者**: Gaia Shen, Lihu Chen, Joe Stacey
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robust uncertainty quantification (UQ) for long-form LLM generations remains challenging, as uncertainty signals are spread across many tokens. Unsupervised methods aggregating token probabilities are effective for short-form generations, but degrade on longer outputs, where no fixed aggregation rule works well across tasks and models. Supervised hidden-state probes perform well in-distribution (ID), but degrade quickly when tested out-of-distribution (OOD). To address this, we propose Constrained Activation-Weighted Surprisal Aggregation (CAWSA), an intermediate approach that retains token probabilities as the underlying uncertainty signal, but learns from hidden states how to aggregate them into a robust uncertainty score. We introduce ProbeDriftLong as a comprehensive evaluation framework to test the performance and robustness of CAWSA, including under challenging OOD settings that measure generalisation across question answering, summarisation and factual writing tasks. We find tha

---

### [21] Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models

**链接**: https://arxiv.org/abs/2612.50131
**作者**: A.F.M. Farhad, Sukanta Nath, Dipta Dhar, Md Sadman Hafiz
**来源**: cs.LG cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly proposed as diagnostic assistants in industrial automation, yet their ability to execute deterministic physical rules remains insufficiently evaluated at the reasoning-step level. This study addresses fine-grained fault diagnosis using the AI4I 2020 benchmark dataset, covering five machine failure modes with differing arithmetic complexity. We propose a five-stage waterfall verification framework: rule coverage, value extraction, computation, threshold comparison, and diagnostic compilation, to identify the earliest source of diagnostic errors in generative models. Two cost-effective models, GPT-4o-mini and Gemini 2.5 Flash, are evaluated under four progressively augmented prompt conditions; Llama 3.3 70B and GPT-5.6 Luna provide cross-model validation under the rules-only condition. Diagnostic errors are mainly confined to the computation stage and follow an arithmetic complexity gradient. Failure patterns are model-specific: GPT-4o-mini e

---

### [22] RRCM: Ranking-Driven Retrieval over Collaborative and Meta Memories for LLM Recommendation

**链接**: https://arxiv.org/abs/2605.07129
**作者**: Shijun Li, Pranav Belligundu, Tianxin Wei, Wooseong Yang, Yu Wang, Joydeep Ghosh
**来源**: cs.IR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [23] PSG-Agent: Personalized Safety Guardrails for LLM-based Agents

**链接**: https://arxiv.org/abs/2509.23614
**作者**: Yaozu Wu, Jizhou Guo, Dongyuan Li, Henry Peng Zou, Wei-Chieh Huang, Yankai Chen 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [24] Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks

**链接**: https://arxiv.org/abs/2612.50677
**作者**: Satanu Ghosh, Collin Holgate, Neal R. Brodnik, Doug Downey, Samantha Daly, Tresa M. Pollock 等 (7 人)
**来源**: cs.LG cond-mat.mtrl-sci cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based agentic workflows for autonomous scientific discovery hold enormous potential for accelerating science, but produce solutions that are difficult for scientists to verify or reason over. Multiobjective Pareto learning offers a potential solution: an agent that iteratively explores the Pareto frontier of a problem can reveal trends, trade-offs, and knowledge gaps in the solution space. However, it is unclear what kind of feedback an LLM agent needs to explore the Pareto frontier effectively. In this paper we explore the effect of different forms of feedback on the performance of a generator-evaluator workflow: a scalarized score, multiobjective score vectors, LLM-written textual feedback, or vectors combined with text. We test these on two structurally different problems under a budget of 1,000 oracle calls: BCC/B2 superalloy design with 8 objectives, and multi-objective molecular design built on the PMO benchmark with 4-6 objectives. In every setting, mu

---

### [25] JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan

**链接**: https://arxiv.org/abs/2611.34024
**作者**: Shohei Hisada, Keisuke Orimo, Kenji Igarashi, Kota Sato, Masahiro Kazama, Mitsuhisa Ota 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] Kanon: Infrastructure-Level Recursive Self-Improvement for LLM Accelerator Kernels

**链接**: https://arxiv.org/abs/2612.41831
**作者**: InfynAI Kanon Team
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [27] Validity of LLM -as-a-judge is strongly task-dependent across physics assessment formats

**链接**: https://scholar.google.com/scholar_url?url=https://link.aps.org/pdf/10.1103/b5dd-p8v3&hl=zh-CN&sa=X&d=3502613667883851325&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9ef635aV7fFj35Hs2P-XEyDy&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: W Yeadon, T Hardy, P Mackay, E Agra - Physical Review Physics Education …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> for automated assessment and feedback, understanding when LLM marking is valid is essential. We evaluate LLM -as-a-judge marking across … LLM marking validity depended strongly on the assessment task, and this held for every

---

### [28] Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents

**链接**: https://arxiv.org/abs/2612.45911
**作者**: Yuxuan Zhao, Sijia Chen
**来源**: cs.AI q-fin.PM
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [29] GaNsZO: Gauss-Newton Step-sized Zeroth-Order Optimization for Memory-Efficient LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.07143
**作者**: Xuanlin Yang, Zhoutong Wu, Pengyun Yue, Kun Yuan, Zhouchen Lin
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [30] Mentioned Is Not Requested: An Action Gate for the JARVIS Desktop Assistant

**链接**: https://arxiv.org/abs/2612.50885
**作者**: Ch ASV Raghavendra Rao, Yashwanth Devavarapu, Rakshitha Ireddi
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A user tells a computer, "Lock the screen, wait, no don't", and it locks anyway. Another asks, "How do I turn on Bluetooth?", and instead of explaining, the assistant switches Bluetooth on. In both cases the assistant understood which feature was being talked about. What it missed is that nobody was asking for it. As assistants move from answering questions to controlling computers, this small misunderstanding can close a document, send a message or shut down a machine. JARVIS, an open-source Windows assistant, shows how easily this happens. It makes no mistakes on its own project's benchmark, yet on new messages it acted on 15.2% of those that called for no action. Replacing its hand-written rules with a large language model (LLM) improves understanding, but caution then depends on the model: across three LLMs, between 2.8% and 25.4% of such messages in a second, unseen set still triggered an action. This paper adds an action gate to JARVIS, a small layer between understanding a sente

---

### [31] ACE-Compression: Ability-Centric Evaluation for Large Language Model Compression

**链接**: https://arxiv.org/abs/2610.27913
**作者**: Jiahui Ning, Liang Chen, Yuchen Liang, Yi Zhang, Fenglei Fan
**来源**: cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.43785&hl=zh-CN&sa=X&d=8831651996537235185&ei=kAs3a762Nfmt6rQPiKX46Ag&scisig=AC6f9edbG1J6-hVIsoDhpkey3quq&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=1&folt=kw-top
**作者**: H Hu, X Xu, J Hao, J Li - arXiv preprint arXiv:2612.43785, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Evaluating large language models (LLMs) involves both response stochasticity and high repeated-sampling costs, making variance … modeling assumptions hold. Within this class, we propose Multi - Model Neyman Allocation (MMNA), which pairs a

---

### [33] When Policies Change Probabilities: Modular Decision-Making for LLM Code Review

**链接**: https://arxiv.org/abs/2608.02677
**作者**: Rasvik Kudum, Max Corbett, Hitansh Paliwal, Romaisa Fatima, Thomas Jiralerspong, Sneheel Sarangi
**来源**: cs.SE cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [34] Local Agreement Does Not Imply Global Consensus in LLM Panels

**链接**: https://arxiv.org/abs/2609.35885
**作者**: Machiko Hirota, Akshara Nadayanur Sathis Kanna, Ujwal Kumar, Phan Xuan Tan
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [35] Timetable: Serving LLM Agents with Efficiency Contexts

**链接**: https://arxiv.org/abs/2612.49771
**作者**: Yi Chen, Kaiming Wang, Mengze Tang, Youshan Miao, Fan Yang, Jing Liu 等 (7 人)
**来源**: cs.OS cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents have shifted from short, fixed-tool workflows to long-horizon sessions that synthesize arbitrary actions over large contexts. Between turns, actions leave idle KV caches in GPU memory while other sessions wait. This forces a hard trade-off between prefix hit rate and concurrency that depends on pause duration. Popular serving systems lack pause visibility and prioritize admitting waiting requests by evicting caches by recency, achieving high concurrency but sacrificing hit rate and latency. Action-aware systems estimate pauses by action type and pin or discard whole sessions at pause time, failing on newly composed commands and state-dependent reruns while still stalling arrivals or losing prefixes. We propose Timetable, a serving system for LLM agents built around an abstraction, efficiency context (eCtx). Our key insight is that the serving engine runs the model that wrote each action, providing foresight into action duration, though this knowledge is implicit and scattere

---

### [36] Reasoning in Motion: A Hypothesis-Evidence-Decision Harness for LLM-Guided Recovery from Driving Disruptions

**链接**: https://arxiv.org/abs/2612.49521
**作者**: Xianyue Peng, Shenyang Chen, Michael Zhang
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous vehicles may stall at traffic disruptions such as crashes, work zones, and temporary traffic control. Large language models (LLMs) can interpret these disruptions and propose recovery strategies, but existing LLM agents typically need another model call to re-examine an interpretation as the scene evolves. We present the Hypothesis-Evidence-Decision (HED) harness, which separates interpretation from monitoring: the LLM interprets the scene, while the harness, the runtime that connects the model to observations and actions, continuously checks that interpretation against new observations without calling the model. The LLM proposes hypotheses about the scene, states which observations would support or refute them, and links each candidate decision to the hypotheses it assumes. The harness evaluates these hypotheses throughout the recovery, updates its decision when an assumed hypothesis is refuted, and calls the LLM again only when new interpretation is needed. In closed-loop 

---

### [37] LLM Reasoning within Hierarchical Task Planning for UAV Teams under Unreliable Communication

**链接**: https://arxiv.org/abs/2612.50345
**作者**: Jonah McFadden, Lianqi Yuan, Stanislav Ponomarev, Bishal Thapa, Christopher Brinton
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teams of unmanned aerial vehicles (UAVs) often operate in conditions with unreliable communication and semantic information that is difficult to automatically incorporate into a conventional task planner. Existing task planners typically assume complete knowledge of the mission or reliable communication, whereas agents based on large language models (LLMs) plan unreliably and coordinate through verbose natural-language messages. We propose Shared Planning and Reasoning for Teams Across Networks (SPARTAN), a decentralized framework that places LLM reasoning within the hierarchical task planning of each UAV. In SPARTAN, all UAVs use an identical task tree that decomposes the mission into tasks, and each UAV plans its actions from this tree. The LLM fills in the missing information in the tree by estimating the requirements of each task from the operator's brief before launch, and during the mission execution, its fine-tuned version estimates what tasks silent teammates are currently work

---

### [38] Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents

**链接**: https://arxiv.org/abs/2612.51095
**作者**: Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu, Ge Zhang
**来源**: cs.RO cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed from depth measurements and camera calibration, making them vulnerable to sensor errors and degraded visual inputs in real-world settings. In this work, we investigate the robustness of GPT-based RUAs to unreliable spatial information in simulated manipulation tasks. We find that these agents can successfully complete tasks even when target coordinates are missing or systematically biased. Across all four levels of camera translation bias, models with higher clean success rates also achieved higher success rates under bias. Both Astra models outperformed SOL, especially at the largest offset. At reduced image resolutions, GPT 6.2 Astra retains much of its performance. Our analysis suggests that

---

### [39] Back from the Future: Simulation-Grounded Foresight for Consequential Decisions with LLM Agents

**链接**: https://arxiv.org/abs/2612.50913
**作者**: Gaole He, Yifan Zhang, Tianle Ren, Ying Huang, Brian Y. Lim
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are shifting AI from advising people to acting on their behalf through multi-step workflows. Agents with tool-use capabilities exemplify this shift, but consequential or irreversible actions warrant human approval. Approval alone does not ensure meaningful oversight: users often see agent proposals without information about downstream consequences. Assessing these proposals under epistemic uncertainty requires users to mentally simulate how they may unfold and what alternatives might achieve, potentially encouraging deference to imperfect agents. To address this gap, we introduce Forescape (https://github.com/RichardHGL/Forescape_CHI2027), a pluggable decision-support layer that provides simulation-grounded foresight for consequence-informed decision making. An empirical study (N=281) compared actions alone with four foresight presentations varying the presence of utility and rationale information. Foresight significantly improved human-agent team performance and reliance ca

---

### [40] LLM and blockchain-based solution for superior clinical decision support systems

**链接**: https://scholar.google.com/scholar_url?url=https://www.tandfonline.com/doi/pdf/10.1080/17538157.2026.2741856&hl=zh-CN&sa=X&d=13714582040536014265&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9edooIkI8KhZgxqW4bf7l6pG&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: R Islayem, A Musamih, K Salah, S Ellaham… - Informatics for Health and …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Traditional clinical decision support systems (CDSS) suffer from static models, data integrity issues, limited accountability, and a lack of personalized responses. This study integrates blockchain technology with large language models (LLMs) to

---

### [41] Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM -Based Combinatorial Optimization

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.43545&hl=zh-CN&sa=X&d=10825422021010190727&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9ecAuDUS1cdbnHD6Dypj_PCN&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: Z Yu, J Chen, J Wang, J Zhou - arXiv preprint arXiv:2612.43545, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Recent work applies Group Relative Policy Optimization (GRPO) to fine-tune large language models (LLMs)

---

### [42] Failed Jailbreaks Can Still Break Your LLM

**链接**: https://arxiv.org/abs/2612.49454
**作者**: Chengzhi Martin Hu, Yan Scholten, Stephan G\"unnemann, Leo Schwinn
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating the safety of large language models (LLMs) against jailbreak attacks typically focuses solely on if models comply with a harmful request. Because a failed jailbreak is considered the desired outcome, its downstream effects remain largely unexplored. In this work, we address this gap by investigating potential harmful side effects of unsuccessful jailbreaks on subsequent model behavior. For instance, an attacker could embed a prompt injection into a public website. Even when it fails to elicit harm, it could trigger negative side effects and degrade performance during subsequent legitimate interactions. We present the first systematic investigation into the aftereffects of failed jailbreaks on continued model behavior. Evaluating seven LLMs across three benchmarks against two optimization-based attacks, a persona attack, and plain harmful requests, we find that failed jailbreaks can considerably degrade downstream model behavior. Our work provides a foundation for researchers

---

### [43] The Return of Classical Operators: Medical Image Segmentation in the LLM Era

**链接**: https://arxiv.org/abs/2612.50249
**作者**: Qing Xu, Zhen Chen
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deep neural networks have dominated medical image segmentation for a decade, yet their segmentation knowledge is implicit in millions of parameters, making each decision difficult to trace and correct. Classical operators express this knowledge explicitly as formulas, but were set aside because every formula had to be designed by hand. We argue that they were constrained not only by their expressiveness, but also by slow human exploration, a bottleneck that large language models (LLMs) can now ease. To this end, we propose ReClassic, an LLM-guided segmentation framework that discovers algorithms from classical operators. Our contributions are threefold. (1) Segmentation as Algorithm Search: We formulate segmentation as algorithm search, where each algorithm extracts evidence, forms regions, and adjusts boundaries with classical operators. (2) LLM-Guided Refinement: We design an iterative process that locates which of these three stages fails, and guides the LLM to revise its operators 

---

### [44] Update-aware SAM for Cross-domain On-Policy Disitllation of LLM-based Agents

**链接**: https://arxiv.org/abs/2609.34225
**作者**: Qiyong Zhong, Mao Zheng, Mingyang Song, Huwei Ji, Houcheng Jiang, Jiajie Su 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] Every App Is a Gym? Reward Design for Real-World LLM Applications

**链接**: https://arxiv.org/abs/2612.49334
**作者**: Arbel Haiman, Ido Glanz, Matan Weksler
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) teaches a model a job only as well as its reward describes that job. We argue that deployed LLM applications are a natural starting point for building such rewards, and study the idea on one task: filling a construction equipment schedule, here for valves. For each equipment type and size, an agent must find the approved manufacturers in a specification, cite the pages that name them, and flag departures from the contractor's standard. We turn the application into a sandboxed practice environment, generate projects whose answers are written first, and build a reward with partial credit, an exact-match term, a citation rule and hard constraints, audited against scripted shortcuts. About an hour of LoRA training takes Inkling-2-Mini from 70.0% to 96.5% exact-cell accuracy on held-out generated projects, against 92.1% for Claude Sonnet 5.5, at about 1/18 of its inference cost. On 20 cells from four public manuals, the trained model reaches 79.4%, against 35.0% 

---

### [46] Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios with Memory-Augmented LLM Agents

**链接**: https://arxiv.org/abs/2612.44281
**作者**: Quang Truong and Jiliang Tang and Liang Wu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] Auditing Escalation Reliability in Healthcare LLM Agents: A Perturbation-Controlled Benchmark of Workflow-State Failures

**链接**: https://arxiv.org/abs/2610.21270
**作者**: Zihao Zheng (Washington University in St. Louis), Junyi Yao (Washington University in St. Louis), Baichuan Li (Southern Methodist University), Jiayu Long (Washington University in St. Louis)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] Other Requests in the Batch Can Change an LLM's Answer: Shared Early Stopping in KV Cache Quantization

**链接**: https://arxiv.org/abs/2610.06251
**作者**: Seunghui Jwa, Minsu Oh, Chanjun Park, Yeo-Chan Yoon
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] On-Policy Distillation for LLM-based Multi-agent Systems

**链接**: https://arxiv.org/abs/2609.34234
**作者**: Qiyong Zhong, Mao Zheng, Mingyang Song, Houcheng Jiang, Jiajie Su, Huwei Ji 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [50] Adding Tasks to Distilled LLM Workflows

**链接**: https://arxiv.org/abs/2611.19299
**作者**: Zhiyang Niu, Huayuan Shen, Chuanjie Li, Mengmeng Zhao, Jiajia Zhang
**来源**: cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] Values Drift, Stories Converge: Value Reconstruction and Convergence in Recursive LLM Story Adaptation

**链接**: https://arxiv.org/abs/2612.49645
**作者**: Zhiyu Zhu, Yani An, Pengyuan Liu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can large language models faithfully transmit the values embedded in traditional stories when adapting them repeatedly for different audiences? We address this question by proposing Multi-round, Audience-conditioned Recursive Story Adaptation (MARS), which combines three cultural relationships with five audience needs to define 15 contexts. We conduct six rounds of adaptation on 100 traditional stories and evaluate changes in themes, key events, and value structures using CARVE. Results show that LLMs retain major narrative events while progressively reshaping value priorities. Consequently, stories with initially distinct value orientations become more similar. These findings reveal two risks for LLM-mediated cultural transmission: weakened value transmission and reduced narrative diversity.

---

### [52] SERAM: Self-Evolving Runtime Anomaly Detection for LLM Agents

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.44287&hl=zh-CN&sa=X&d=996124176066441887&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9ecYney0DpYz32GwEmo4LPS0&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: CA Shen, W Yu, J Ni, W Cheng, Y Liu, H Chen - arXiv preprint arXiv:2612.44287 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM inference, which caps the fraction of steps analyzed by the LLM . We propose SERAM, a self-evolving runtime detector that keeps its LLM … lightweight models handle most steps and escalate uncertain cases to LLM analysis within the budget

---

### [53] How Faithful Is Environment Generation? Shared Drift in LLM-Built Benchmarks

**链接**: https://arxiv.org/abs/2612.49496
**作者**: Sixue Xing, Haoyu He, Haibo Tong, Yipin Guo, Ching-Hao Chiu, Kerui Wu 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are evaluated and trained in environments that turn their attempts into verdicts, and building these environments is increasingly shared with agents. A generated environment may run without error yet reward behavior that its authors never intended, and this is rarely checked. We ask how faithful environment generation is. We take the maintained version of each benchmark as the reference and call any difference from its verdicts drift, which lets us measure fidelity without human labels. Eight models from six vendors build 14 environments of six kinds, from tool-use apps to hardware design and formal mathematics, and their builds judge 13,409 held-out answers. Builders drift together: the eight count as about one and a half independent ones, so no majority vote beats the best builder alone. Used once, a generated environment rarely has a significant effect on how solvers score, but when solvers refine against its verdicts, some builds lead them away from the reference while r

---

### [54] Detecting translator style in LLM translation: A corpus-based stylometric study across models and prompts

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S277276612600128X&hl=zh-CN&sa=X&d=545001214166606331&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9ef7aK80tQZTBHzMQxh8sxyH&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: H Yin, Y Weng - Research Methods in Applied Linguistics, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study introduces a readability-based stylometric framework for operationalizing translator style in LLM translation, with implications for … The findings suggest that LLM translator style is model-specific and, in GPT-5, prompt-specific

---

### [55] CellExam: Evaluating Large Language Models Across Five Single-Cell Tasks

**链接**: https://arxiv.org/abs/2612.49864
**作者**: Zehong Wang, Xiaoguang Guo, Ziming Li, Ziyu Zeng, Weixiang Sun, Fang Wu 等 (10 人)
**来源**: cs.AI cs.LG q-bio.GN
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single-cell studies rest on five common analyses, namely cell annotation, cell-cell interaction, perturbation, microenvironment, and lineage. Large language models (LLMs) offer a new route to these analyses, because they carry the knowledge of the literature and can read a cell as a list of gene names. This knowledge, however, describes genes in general, such as the cell types they mark, whereas the answer in an analysis often depends on the measured state of the cells. It is therefore unclear whether and how well LLMs can carry out these analyses. Here we present CellExam, a benchmark of 6,803 questions in five tasks from 18 public human and mouse datasets, and we evaluate ten LLMs, two single-cell foundation models, and two linear models. We draw four takeaways. (1) The best LLMs exceed random selection in all five tasks, but a linear model is ahead of every LLM in 9 of the 13 subtasks. (2) The knowledge of an LLM is worth hundreds of labeled examples in cell annotation, cell-cell in

---

### [56] Missing Evidence Triggers No Error: How Open-World LLM Agents Answer User Needs

**链接**: https://arxiv.org/abs/2609.33509
**作者**: Yimin Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [57] NeedleBench: Evaluating LLM Retrieval and Reasoning Across Varying Information Densities

**链接**: https://arxiv.org/abs/2407.11963
**作者**: Mo Li, Songyang Zhang, Taolin Zhang, Haodong Duan, Yunxin Liu, Kai Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] Ask2Decide: Benchmarking How Well LLM Agents Acquire Decision-Relevant Information from Humans

**链接**: https://arxiv.org/abs/2611.13015
**作者**: Yuhan Tang, Ke Fan, Xinkai Zou, Baichuan Mo, Haoze He, Kangxin Cui 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Continual LLM-Driven Algorithm Design With Bounded Forgetting for Adaptive Bitrate Streaming

**链接**: https://arxiv.org/abs/2608.15138
**作者**: Zhiqiang He and Zhi Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [60] GPO: Learning from Critical Steps to Improve LLM Reasoning

**链接**: https://arxiv.org/abs/2509.16456
**作者**: Jiahao Yu, Zelei Cheng, Xian Wu, Xinyu Xing
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] CHAT: Automated, constrained and hard-label attacks on tabular models

**链接**: https://arxiv.org/abs/2612.50258
**作者**: Roy Lahmy, Daniel Deutch, and Mahmood Sharif
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating tabular models' adversarial robustness is particularly challenging, as input perturbations must satisfy domain constraints (i.e., semantic relationships between features) to reflect realistic samples. Most existing attacks rely on manually created constraints which are inherently limited. Moreover, as they rely on model gradients or output scores, existing attacks are inadequate for practical settings where only hard labels are available. We address the first challenge by leveraging a large language model (LLM) to automatically mine rich, high-quality constraints. Our evaluation of constraints derived for three datasets from TabularBench shows that LLM-generated constraints almost fully capture manual constraints, cover additional critical constraints not found manually, and score highly on quality assessment by domain experts. We address the second challenge by proposing the first hard-label practical black-box attack on tabular models. By interweaving a misclassification-a

---

### [62] Hallucination-aware routing-related heuristic design based on LLM with adaptive reasoning

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1366554526008045&hl=zh-CN&sa=X&d=3718890712163174910&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9edgygHWL2XIY3flaqx30oMS&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: H Shi, L Zhen - Transportation Research Part E: Logistics and …, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM -based automatic heuristic design framework for VDCRPs ( LLM -VD) proposed by Shi and Zhen (2026) to develop hallucination-aware LLM -… Across three VDCRP variants, the selected HaLLM-VD heuristics reduced mean makespan

---

### [63] Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning

**链接**: https://arxiv.org/abs/2612.51117
**作者**: Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone. We also introduce a controlled test using matched histories that add the same two edges to a graph in opposite orders while keeping the final graph, question, candidate answers, and input modality fixed. We measure the correct-answer margin, the advantage in log-likelihood of the correct answer over the strongest other candidate answer. From its change when updates are reversed, we subtract that for a matched control, a question of the same type about a property the updates leave unchanged. When the update histories 

---

### [64] Metamodel-Guided LLM Decoding for Consistent DSL Generation

**链接**: https://arxiv.org/abs/2610.29749
**作者**: Boqi Chen and Aren A. Babikian and Jos\'e Antonio Hern\'andez L\'opez
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [65] Quantifying Prompt-Induced Structural Uncertainty in LLM Reasoning with Markov Models: A Case Study in Clinical Depression Detection

**链接**: https://arxiv.org/abs/2612.49431
**作者**: Giuliano Lorenzoni, Paulo Alencar, Donald Cowan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) can generate different reasoning traces under repeated stochastic inference, while prompting strategies can reshape their structure. Yet prompting evaluations typically focus on output-level metrics such as accuracy or F1, revealing little about prompt-induced uncertainty in generated reasoning structure. We propose an empirical Markovian abstraction to characterize structural variation in observable, model-generated rationale traces through transitions between discrete semantic categories. This descriptive representation does not assume that the underlying autoregressive generation mechanism is Markovian over those categories. The framework characterizes prompt-conditioned transition diversity, trajectory length, recurrence, finite-sample structural variability, and inter-strategy divergence without interpreting these quantities as model confidence or latent epistemic uncertainty. On the DAIC-WOZ clinical interview dataset, we compare Direct Instruction (D

---

### [66] Evolve as a Team: Collaborative Self-Evolution for LLM-based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2605.29790
**作者**: Zhezheng Hao, Tianfu Wang, Huanshuo Dong, Ziyan Liu, Hong Wang, Xiankun Lin 等 (10 人)
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [67] Which Score Centering Errors Matter? Tail Approximation and Optimizer Dynamics in LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.49984
**作者**: Xiaokai Wei
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Score centering for off-policy reinforcement learning requires an expectation over the rollout policy's vocabulary. To reduce communication, implementations transmit the top-$K$ probabilities and approximate the rest. How much does training benefit from recovering the missing information? Under clipped importance sampling, one scalar suffices to recover the exact correction for every head token. The remaining error concerns how the effective mass is distributed within the tail. Although this residual accounts for most of the logit-space centering error, correcting it alone reduces average accuracy by 8.1 percentage points in a three-seed experiment on a 4B LLM. Once the total mass is correct, the drop shrinks to 0.3 points. At a lower learning rate, correcting the residual alone improves accuracy on average. We also find that the scalar estimate that best preserves the batch gradient differs from the one that minimizes token-level error. Our estimator, log-normal score centering (LN-SC

---

### [68] What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure

**链接**: https://arxiv.org/abs/2612.50644
**作者**: Hadi Al Khansa, Chaymaa Abbas, Mariette Awad
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Models (LLMs) become more capable and are increasingly used in practical applications, reliable evaluation becomes more important. Benchmarks are the main method used to compare models across commonsense reasoning, knowledge, mathematics, summarization, programming, and more recent reasoning tasks. However, the results presented by benchmarks are highly dependent on the benchmarks selected and on the way the evaluations are performed. In this review, we first study how LLM benchmarks evolved from standard NLP tasks to more challenging reasoning and real-world problems. We show that newer benchmarks have increased the difficulty of evaluation, but problems such as saturation, data contamination, and sensitivity to evaluation settings are still present. We then examine six major leader-boards and show that they use different benchmark sets, few-shot settings, answer extraction methods, and scoring metrics. Therefore, the standardization provided by leader-boards remains

---

### [69] Free a Few, Lock the Rest: Fast Rescheduling under Dense Plant Rules with LLM-Written Selectors

**链接**: https://arxiv.org/abs/2612.50905
**作者**: Marius Dragic, Alexandre Rio, Ruben Ifrah
**来源**: cs.AI math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a disruption hits a factory, the schedule must be repaired within seconds, and the new schedule must respect every plant rule, not only the classical job-shop constraints. We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of real industrial clients. Each task applies one disruption (a machine breakdown, a rush order or a slowdown), and a rule checker is the only judge of feasibility. The classical right-shift repairs none of the 145 tasks. We propose Scoped Repair, a large neighbourhood search in which a selector frees a small set of operations (40 at first); the others keep their machine and their order but may still move in time, and CP-SAT re-solves the full model under these locks. An LLM maps each rule to a solver template with its parameters and writes the selector once, without seeing any task. On the RepairBench test tasks, Scoped

---

### [70] Self-Indexing Attention for Compression-Compatible Sparse Long-Context LLM Inference

**链接**: https://arxiv.org/abs/2609.13205
**作者**: Xu Yang, Jiapeng Zhang, Yuxin Chen, Feiqiang Sun, Chengguang Xu, Feng Jin 等 (7 人)
**来源**: cs.IR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] Defusing the Trigger: Trajectory-Informed Attention Rebalancing for LLM Backdoor Mitigation

**链接**: https://arxiv.org/abs/2604.24162
**作者**: Kaisheng Fan, Xunzhu Tang, Yishu Gao, Tegawend\'e F. Bissyand\'e, Weizhe Zhang
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] Executable MCQ: Mining and Evaluating Computational Questions for LLM Agents

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.44029&hl=zh-CN&sa=X&d=4459895645100856684&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9efxl4p9o4pTslL8icP2CvhO&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: R Zhao, S Tripathi, KK Bhaumik, J Pinckard, M Raissi - arXiv preprint arXiv …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> How much does access to scientific software improve an agent's answers, and how much can the agent infer from the options alone? We introduce Executable MCQ, a framework that uses the same program to compute a reference answer and

---

### [73] Ontology World Models

**链接**: https://arxiv.org/abs/2612.50332
**作者**: Jingyuan Wang, Dayan Pan, Lin William Cong, Xiaojian Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly capable of reasoning, tool use, and multi-step task execution, yet their reliability in external environments remains limited by the lack of an explicit, unified representation of the world in which they operate. Existing approaches expose environmental information through prompts, tool descriptions, retrieval, protocols, and experience, leaving the global structure, operational constraints, and boundaries of the agent-accessible world largely implicit. We introduce Ontology World Models (OWMs), a framework that repositions ontology from a semantic layer for data and knowledge to an explicit model of the agent-accessible world. An OWM organizes world knowledge into three complementary layers: World Vocabulary, World Grammar, and World Semantics, describing existing entities and resources, permitted actions and transitions, and the constraints and meanings governing their use. In particular, OWM makes the boundary of the agent-accessibl

---

### [74] Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores

**链接**: https://arxiv.org/abs/2612.50984
**作者**: Hongwei Zhang, Xixin Wu, Helen Meng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When two language models are evaluated on the same benchmark subset, their scores generally do not reveal how often exactly one model succeeds. We quantify how omitting this disagreement count limits the probability of identifying the full-benchmark winner. For a prespecified pair evaluated on a uniform sample drawn without replacement, we derive a finite-sample upper bound on the power of any test that uses only the two success totals and controls the probability of a false declaration at 2.5% in each direction. Under local alternatives, a strict power gap between paired and two-score tests can persist as the benchmark grows. In each of three archives, the mean power of the exact McNemar test exceeds the two-score upper bound. Across 74 non-tied SWE-bench Verified pairs, matching the mean power of our monotone paired test (Mono) on 160 tasks requires at least 287 tasks with the totals alone. We recommend reporting one disagreement count per planned pair.

---

### [75] Categorical Perception in Large Language Model Hidden States: Structural Warping at Digit-Count Boundaries

**链接**: https://arxiv.org/abs/2603.28258
**作者**: Jon-Paul Cacioli
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] PROMPT2BOX: Improving LLM Weakness Discovery and Specificity Estimation by Uncovering Entailment Structure among Prompts

**链接**: https://arxiv.org/abs/2603.21438
**作者**: Neeladri Bhuiya, Shib Sankar Dasgupta, Andrew McCallum, Haw-Shiuan Chang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [77] Beyond the Kernel: An Empirical Study of Sliding-Window Attention Defects in LLM Inference Engines

**链接**: https://arxiv.org/abs/2612.49167
**作者**: Adarsh Dubey
**来源**: cs.SE cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sliding-window attention and attention sinks have become standard in open-weight language models, and every major inference engine has had to retrofit them into its kernels, key-value caches and speculative decoding paths. We report what is, to our knowledge, the first empirical study of the defects this has produced. From 3,171 GitHub issues and pull requests across seven inference stacks (vLLM, SGLang, Hugging Face Transformers, FlashInfer, FlashAttention, TensorRT-LLM and llama.cpp) we identify 636 verified defects; an author-labelled sample puts the precision of this set at 98%, and our estimates suggest it is a lower bound. Only 9% of the defects live in attention kernels. Most are in key-value cache management (45%) and in the glue code that connects backends to the rest of the engine (27%). About two in five (39%) are silent, meaning the engine keeps running and produces plausible but wrong output, and silence is far from evenly spread. Window convention errors are silent 77% of

---

### [78] Step-wise Rubric Rewards for LLM Reasoning

**链接**: https://arxiv.org/abs/2605.17291
**作者**: Weichu Xie, Haozhe Zhao, Wenpu Liu, Yongfu Zhu, Liang Chen, Minghao Ye 等 (10 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [79] Model-dependent effects of scientific investigation protocols on large language model agents evaluating fungal electrical patterns

**链接**: https://arxiv.org/abs/2612.49295
**作者**: Jaeseok Kim, Anand Kumar Mishra
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recurrent electrical waveforms in fungal mycelia can resemble control signals or recording artifacts. We used this ambiguity to test how language model agents gather evidence before reaching a conclusion. We identified 69 source patterns across four recordings and compared each pattern with the other three recordings, yielding 207 cases. For each case, agents could request the results of six precomputed tests. We evaluated ten open-weight language models under two protocols (4,140 runs). The Ordinary protocol allowed agents to select tests and decide when to stop. The Scientific protocol also required explicit hypotheses, predictions, and updates. We measured both agreement with a predefined evidence rubric and whether the evidence acquired by the agent uniquely determined the reference level. Under the Scientific protocol, agreement rose by 14.0 percentage points for Qwen3.5-9B and 16.9 points for Qwen3.5-27B. Both models stopped prematurely less often and acquired sufficient evidence

---

### [80] Estimating and Certifying an LLM Judge's Order-Averaged Winner

**链接**: https://arxiv.org/abs/2612.49882
**作者**: Ibne Farabi Shihab, Sanjeda Akter, Mubina Asrafi
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A language model may change its verdict when we reorder the responses it judges. How should we sample orders to find the response with the highest mean score? On MT-Bench, balancing positions improved recovery of this winner by 15.5-40.7 percentage points over eight distinct random orders. Yet on five-choice CommonsenseQA, 40 balanced calls recovered Mistral-7B's winner in 98.59% of trials without once certifying it at 5% risk. Independent calls recovered it less often but certified it in 65.04% of trials. We separate the choice of orders from the way a sequential test receives their scores. Across three judges and two tests, replacing ten updates with one bounded average cost 26.03-41.45 extra evaluations. Balancing the orders changed the cost by less than half an evaluation. On matched MT-Bench pairs, balancing improved agreement with the exhaustive judge by 11.9-27.8 percentage points over independent sampling, but agreement with voters by only 0.1-5.8 percentage points. It also rei

---

### [81] Bridging Theory and Practice through LLM-Driven Knowledge Graph Construction

**链接**: https://arxiv.org/abs/2612.49363
**作者**: Agnik Saha, Valerie L. Shalin, Lane Peterson Fronczek, Yaman Kumar Singla, Esra Akbas, Ugur Kursuncu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scholarly research and professional practice often describe related phenomena using different vocabularies, limiting knowledge transfer between the two communities. We introduce AlignKG, an ontology-guided framework for constructing and integrating scholarly and practitioner knowledge graphs (KGs). Using marketing as a testbed, AlignKG combines ontology-guided extraction, relation canonicalization, entity alignment, knowledge graph completion, and importance-weighted expert validation. Expert assessment of the evaluated ontology hierarchy yields 94.7% correctness. Ontology-guided filtering improves triple precision by 4.0-6.8 percentage points across three baselines, while AlignKG achieves 63.7% precision, outperforming the strongest ontology-filtered baseline by 3.9 percentage points. In bidirectional cross-source correspondence recovery, DistMult achieves Hits@10 of 57.2% and 48.9% for practice-to-theory and theory-to-practice retrieval, respectively, on the validation split. Expert 

---

### [82] Where on Earth Was That? Aligning Maps through Time

**链接**: https://arxiv.org/abs/2612.49766
**作者**: Hua Zhou, Junho Kim, Junhyeong Cho, Hadar Averbuch-Elor
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> From Ptolemy's world map to Google Maps, maps have served for centuries as one of the most fundamental representations for depicting geographic reality. Yet for maps spanning diverse geographic regions and eras, answering a seemingly simple question-"where on Earth was that?"-remains challenging, as their alignment with modern geographic coordinates still relies heavily on manually identified correspondences. To address this challenge, we introduce a new dataset, Atlas through Time, that assembles maps depicting places around the world across several centuries into an atlas grounded to modern geographic coordinates through crowdsourced point correspondences. Building on our dataset, we propose MapAligner, a fully automated coarse-to-fine pipeline that uses a multimodal large language model for coarse geographic localization and a fine-tuned 2D foundation model for estimating fine-grained correspondences. We demonstrate that our approach outperforms existing methods and generalizes to u

---

### [83] Suppressed LLM Behaviors Can Remain When Blind Audits Find Nothing

**链接**: https://arxiv.org/abs/2612.50109
**作者**: Boris Kaysin
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Suppressing an undesirable behavior of a language model by fine-tuning can hide the behavior without removing it. This study asks whether a blind audit, conducted without knowing in advance what to look for, still finds a suppressed behavior. Several tools for such audits were tested. They collect a model's generated text and tokens decoded from its activations. From this material, another language model writes hypotheses about what the audited model was trained to do. Six harmless habits, each shown by a marker such as the label "TL;DR", were implanted into Qwen3-14B and suppressed at least until answers to ordinary prompts almost never carried the marker. Blind audits found a suppressed habit in some cases and not in others, depending on how the audit was done and on the degree of suppression. Yet the behaviors remained: in every case, the model relearned its habit in fewer training steps than a control model that never had it. These results outline where such audits work and where t

---

### [84] Survivors: Coalitions, Brokers, and Double Agents in LLM Gameplay

**链接**: https://arxiv.org/abs/2612.48259
**作者**: Kokil Jaidka, Niranjan Chebrolu
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [85] Protocol and Agreement State for Multi-Agent LLM Conflict Resolution

**链接**: https://arxiv.org/abs/2612.49497
**作者**: Wissam Merhi and Aki H\"arm\"a
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Negotiations between language agents can lead to prolonged disagreement loops that waste tokens, energy, and carbon, while already agreed-to issues may get lost due to the limited context window. This paper proposes two complementary solutions: a conflict resolution protocol that agents must follow when they disagree, and a shared agreement state that tracks open and resolved issues; when no open issues remain, the debate is resolved. We evaluate them on eleven product planning scenarios where three GPT-5.4-nano agents must reach consensus under budget and timeline constraints. The protocol alone proves insufficient for convergence, while the full system resolves 104/104 negotiations that entered disagreement, reducing token usage by roughly 77% relative to the baseline along with estimated cost, carbon emissions, and completion time while achieving the highest plan quality in a blinded LLM-as-judge evaluation.

---

### [86] Mine or Yours? Self-Other Confusion in Latent LLM Communication

**链接**: https://arxiv.org/abs/2610.33020
**作者**: Yunlong Xu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [87] When wording becomes variance: Prompt specification error in LLM -based consumer surveys

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S245195882600583X&hl=zh-CN&sa=X&d=16269072980211911078&ei=kAs3a8n7KvGb6rQPysW4uQY&scisig=AC6f9efij433aElmUKL0NkS7KP2J&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: A Wasilewski, K Juszczyszyn - Computers in Human Behavior Reports, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM synthetic-respondent literature. Recent methodological work calls for context-specific validation and explicit documentation of model and prompting choices (Bail, 2024; Madden, 2025; Sarstedt et al., 2024). We examined how much variation in LLM

---

### [88] Whose Line Is It Anyway? LLM-Mediated Interaction Design in Dramamancer

**链接**: https://arxiv.org/abs/2612.50896
**作者**: Shm Garanganao Almeda, Tiffany Wang, Nicholas Jennings, Hongwei Zhou, Yuqian Sun, Melissa Roemmele 等 (10 人)
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Incorporating LLM-driven agents into software can increase its flexibility---but the innumerable interaction trajectories made possible in open-ended human-agent interactions are difficult for interaction designers to anticipate and constrain. We investigate LLM-mediated open-endedness, and how designers create strategies to manage it, through a study of Dramamancer: a platform for playing and authoring LLM-driven interactive narratives. We analyze traces and themes from an 8-month public deployment and a 2-month first-person engagement as a community of practice with 7 authors, including 3 authors from the development team. We characterize the interpretive uncertainty of human-authored, LLM-delivered storytelling, and the strategies authors develop to manage it: using deterministic tools to circumvent uncertainty, and shifting the style, scope, and abstraction level of what they attempt to control. We discuss considerations for LLM-mediated interaction design beyond interactive narrat

---

### [89] Frozen LLMs Meet Radio: Unifying Signal Cognition and Wireless Sensing

**链接**: https://arxiv.org/abs/2612.49949
**作者**: Wenhui Li, Zheyu Liu, Jiazhen Lei, Yuxin Sha, and Xiaohua Tian
**来源**: cs.NI cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Integrating the Radio Frequency (RF) modality into Large Language Models (LLMs) is promising for unified electromagnetic awareness, but existing methods largely adapt RF to vision or task-specific labels: many magnitude-spectrogram pipelines can discard phase and spatiotemporal continuity, full fine-tuning is costly and can risk distorting the pretrained semantic space, and task heads can underuse the LLM's reasoning and cross-task generalization. We ask whether RF understanding can instead be achieved with a frozen LLM, and hypothesize that the bottleneck lies more in the input-side physical-semantic interface than in LLM parameter capacity. We propose a lightweight RF interface that maps raw complex-valued in-phase/quadrature (I/Q) data into a frozen LLM's semantic space. It consists of a complex-valued convolutional neural network (CNN) tokenizer that preserves I/Q phase and local temporal structure to produce discriminative, physically faithful, prompt-agnostic RF tokens; a prompt-

---

### [90] The Gauge of Low-Precision Fast Matrix Multiplication

**链接**: https://arxiv.org/abs/2612.50850
**作者**: Shuxiao Xie, Shuyang Xie, Dezhi Ran, Wei Yang, Tao Xie
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fast matrix multiplication can speed up LLM prefill by adding matrix blocks before multiplying, replacing eight block multiplications with seven. Each input row represents a token, so adding a large row to a small one in FP8 lets rounding corrupt the small row. Under a rounding-error model, we prove why this error grows with the size mismatch and why averaging squared error over the entire matrix hides it. To fix this error while keeping the multiplication savings, our method first normalizes each row before mixing and restores its scale afterward, removing the mismatch without changing the exact product. Second, because equivalent block-mixing formulas compute the same product with different rounding errors, we calibrate each layer's mixing coefficients offline to further reduce quantization error. Fusing row scaling and sharing input transforms across linear layers with the same input keeps runtime overhead negligible. Across eight 6B-14B models, our method cuts long-context FP8 KL d

---

### [91] AMIS: Advanced Metadata Intelligent System

**链接**: https://arxiv.org/abs/2612.50827
**作者**: Ala Eddine Laouir, Fatiha Idmhand, Sabine Loudcher, Melanie Bouland, Andres Echavarria Pelaez, Ioana Galleron 等 (10 人)
**来源**: cs.IR cs.AI cs.DL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A key step in ensuring that a document is findable on the Web, in accordance with the FAIR principles, is to describe it using rich metadata. In the field of digital humanities, producing such descriptions remains largely manual and time consuming. Existing work on automating this task treats the target vocabulary as an output schema to be filled, and assumes that the document contains the metadata to be extracted, an assumption that holds for scientific articles but rarely for literary and historical objects. To address these challenges, we present AMIS (Advanced Metadata Intelligent System), an LLM-based assistant designed to help humanities researchers create rich metadata. AMIS builds on the CAO\_CRM ontology, and uses it as the structure of the reasoning itself: the formal definition of each semantic entity, its properties and the chronological order of the life cycle it describes determine what the language model is asked, in which order, and with what context. AMIS keeps the hum

---

### [92] LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees

**链接**: https://arxiv.org/abs/2612.50728
**作者**: Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills (task-cohesions) whose operand parameters were learned from human demonstrations via Learning from Observation (LfO). Leveraging recent Vision-Language Models (VLMs), we propose LFO-Behavior Tree Generator (LFO-BTG) as the next-generation evolution of this paradigm. Rather than maintaining TSS, we adopt the open execution engine of Graph-as-Policies (GaP) solely as a deterministic runtime for typed Directed Acyclic Graphs (workflow.json), replacing GaP's multi-stage inference engine with a single model-agnostic VLM agent. The executed skills come from our first-principles LfO 

---

### [93] Neural Space Programming: Compiling Natural Language into Biological Neural System

**链接**: https://arxiv.org/abs/2612.50985
**作者**: Yuxiang Wei, Zundong Wu, Weiyu Sun, Qizhen Lan, Yanteng Zhang, Vince D. Calhoun
**来源**: cs.LG cs.NE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce Neural Space Programming (NSP), in which frontier large language models (LLMs) translate written behavioral descriptions into standalone simulated biological neural systems. The LLM writes compact wiring code for neurons and synapses, compiled once into a static network that acts independently in simulation. Without gradient training, frontier GPT and Gemini models synthesize complete neural systems across odor learning, 2D navigation, and six-legged walking, averaging 87.2% and 75.7% task accuracy. Under the same biological constraints, gradient and reinforcement learning average only 17.8% despite orders of magnitude more simulation. NSP produces sparse circuits that can be audited before simulation: from raw compiled weights alone, an independent LLM pinpoints which neurons and synapses drive specific memories and behaviors in 92.0% of passing networks, identifying causal targets without running the system. Because each behavior maps to an identifiable subcircuit, these

---

### [94] Arena-OM: Agent Harness for Ontology Matching Evaluation

**链接**: https://arxiv.org/abs/2612.50420
**作者**: Zhangcheng Qiang
**来源**: cs.AI cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ontology matching (OM) is a key technique for achieving ontology interoperability. While many OM systems have been developed over the years, OM evaluation has become critical. The variety of OM systems, with different programming languages and customised settings, makes it difficult to conduct fair comparisons. In this paper, we propose Arena-OM, an agentic platform for OM evaluation. Arena-OM adopts harness engineering for large language models (LLMs) and builds an autonomous LLM agent for OM evaluation. The agent uses function calling to access internal datasets and criteria, uses the model context protocol (MCP) to access different types of OM systems, and uses skills to guide the evaluation workflow. Reproducing the results of the Ontology Alignment Evaluation Initiative (OAEI) 2025 campaign demonstrates its effectiveness in automating unified OM evaluation for real-world applications.

---

### [95] EvoCost: Cost-Effective Agents via Harness Self-Evolution

**链接**: https://arxiv.org/abs/2612.50163
**作者**: Meihao Fan, Yuxin Zhang, Ju Fan, Shaolei Zhang, Jie Song, Peng Li 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can incur substantial inference cost on complex tasks that require long interaction trajectories. Existing cost-saving methods mainly compress accumulated history or control execution stopping, but do not change the behavior that generates unnecessary interactions. We introduce EvoCost, a framework for cost-effective harness self-evolution that learns from execution experience to reduce unnecessary interactions in future executions while preserving task performance. EvoCost first performs cost-saving opportunity discovery by reconstructing execution dependencies and combining them with execution outcomes to identify interactions that can be safely skipped, collapsed, batched, or redirected. It then performs validated harness evolution, translating these opportunities into reusable harness edits and retaining updates that reduce inference cost while meeting stage-dependent task-performance requirements. Across four benchmarks and three model backbones, EvoCost reduces inferen

---

### [96] Forget Not the "Not": Tracing and Boosting Negation in Unified Multimodal Models

**链接**: https://arxiv.org/abs/2612.50392
**作者**: Jiyoon Kim, Junha Park, Jaehui Hwang, Songkuk Kim, Jong-Seok Lee
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unified multimodal models (UMMs) generate images with a large language model, yet they still ignore negation: asked for "a woman without sunglasses," they often draw the sunglasses. We analyze why UMMs fail on negation by tracing the negation cue (not, no, without) through their language backbone. To this end, we introduce a contribution score that traces an MLP neuron back to the value vector of each prompt token, and apply it to three UMMs, LANCE-3B, Show-o2-7B, and Ovis-U1-3B. Negation turns out to be stored in a small set of MLP neurons at the sentence embedding token: only 14 of about 400K neurons (0.004%) in LANCE-3B. Moreover, a single early-layer neuron reads the negation cue directly, ranking it first among all prompt tokens in 96-100% of negated prompts. Yet this negation signal fades in later layers, so we ask whether strengthening the negation cue helps deliver the negation to the generated image: amplifying the negation cue's value vector at a single layer, without any tra

---

### [97] Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts

**链接**: https://arxiv.org/abs/2612.51092
**作者**: Haozheng Du, Emily Lu, Hangfeng He
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents deployed across organizations face a structured stability-plasticity problem. They must reuse common procedures while keeping policy exceptions local, since a repair that works in one organization can violate the rules of another. We introduce the Scoped Error Repair Graph (SERG), a correction layer that uses two knowledge graphs to adapt an agent without updating its model weights. A workflow graph represents executable steps, transitions, and policy rules. An error-fix graph records typed failures, validated repairs, and their contexts so the agent can assess whether a repair applies to a new task. We also introduce OrgWorld, two enterprise benchmarks (OrgWorld-AdOps and OrgWorld-Ledger) in which synthetic organizations execute common workflows under distinct policies. On both OrgWorld benchmarks, SERG outperforms the stronger of the plain and few-shot baselines by 4.2-15.0 percentage points across three LLM backbones. When local rules override standard procedures on OrgWorld-

---

### [98] Discovering Covert Group-Conditional Behavior in LLMs

**链接**: https://arxiv.org/abs/2612.49353
**作者**: Ian Rios-Sialer, Eli Wang, Adegoke Olubusi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mass manipulation can be instrumental in achieving ambitious goals, such as gaining power. A misaligned or misused AI may attempt to manipulate a population by covertly treating certain user groups differently. In this work, we present a pipeline to discover covert group-conditional behavior introduced by fine-tuning or prompting. Our pipeline uses helper LLMs to compare the group-conditional behavioral distributions of a target LLM. Our helper LLMs propose candidate user groups that may be affected, generate synthetic probing prompts, formulate hypotheses about behavioral differences, and score responses of the target LLM. We then identify the most differentiating behaviors and the most differently treated user groups. We evaluate our pipeline on currently published model organisms of hidden behavior, including AuditBench. Our pipeline detects the hidden group-conditional behavior and identifies the affected user group in 17 of 28 audits (AUC 0.72-0.77) but it also yields too many fal

---

### [99] EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models

**链接**: https://arxiv.org/abs/2612.50633
**作者**: Beichen Huang, Zongxi Li, Haoran Xie
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning. This dependence creates a sharp mismatch when one smaller local model must handle both memory construction and question answering. Across ten settings spanning three open-weight families, five published memory systems underperform raw-turn retrieval in 39 of 50 comparisons, including 13 of 15 at compact 1.7B-4B scales. We introduce EasyMem, which keeps bounded semantic interpretation in the local model while shifting verbatim storage, retrieval control, and formal verification to deterministic modules. EasyMem stores all turns verbatim alongside selective human-turn anchors, fuses both views without LLM planning, and combines a one-token semantic router with deterministic temporal alignment, participant scoping, and conditional symbolic verification. Across all ten settings, EasyMem improves over raw-turn retrieval by 2.2-13.2 percentage points and le

---

### [100] Where Semantic Cache Verifiers Break: Minimal Pairs, Uncertainty, and Calibration Drift

**链接**: https://arxiv.org/abs/2612.49380
**作者**: Chengyou Xin, Maryam Aly Mohamed Aly Abouelseoud
**来源**: cs.LG cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic caches verify borderline hits with a small cross-encoder and a calibrated threshold. We stress-test this on three benchmark streams and a real support stream. (1) On 306 LLM-generated minimal pairs, an off-the-shelf verifier accepts 84.0% under forced verification, and in-domain fine-tuning does not help. False accepts alone mislead: a word-level diff of the cached query cuts them to 12.4% mostly by rejecting correct rewordings. On correct edits as small as the adversarial ones, the diff hurts in all eight comparisons, and only an NLI-pretrained cross-encoder with targeted data clearly beats similarity (AUC 0.82-0.86 vs 0.68), still accepting 41-51% of adversarial pairs at 10% false rejects. (2) Margin-based deferral to an LLM judge and a per-request conformal gate do not beat a cost-tuned threshold with periodic recalibration. (3) The discarded retrieval similarity helps only a weak verifier. In a two-candidate cascade the second candidate's correct rate climbs from 0% to 83%

---

### [101] Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents

**链接**: https://arxiv.org/abs/2612.50281
**作者**: Reshabh K Sharma, Gaurav Mittal, Yu Hu
**来源**: cs.LG cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Computer-use and web agents act on the user interface of a desktop or a browser through clicks, scrolls, keystrokes, and other native input events. They are evaluated almost entirely by task success through a hand-written predicate over the final state of the environment or an LLM judge that reads the agent's trace. The resulting pass-or-fail bit hides how two passing agents or two failing agents differ in behavior. It also fades on long-running tasks because more agents tie as the step budget grows. Procedo is an evaluation framework that scores how an agent reaches the goal and not only whether it does. From three or more passing traces of a task it learns a reference state machine and the milestones that every passing run visits, without hand-written checkpoints. Against this reference it scores how economically a passing run reaches the goal, how closely it follows the routes of the reference, and how far along the milestones a failing run gets. We evaluate Procedo on OSWorld-Verif

---

### [102] Reading CT Like a Radiologist: Agentic Discovery of Interpretable CT Findings

**链接**: https://arxiv.org/abs/2612.50501
**作者**: Shaohui Zhang, Pedro R. A. S. Bassi, Wenxuan Li, Xiaoxi Chen, Xinze Zhou, Chuntung Zhuang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Abdominal CT diagnosis rests on visual signs that radiologists judge by eye and describe in words, such as a dilated duct or a nodular liver surface. These words are not measurements: an uncertain sign can only be called "suspicious", and a report states only what its writer chose to name. We ask whether guidelines, literature, and reports can inspire quantitative imaging features that clinicians can check. Deep networks output only a label or a report, and radiomics uses one generic feature table fixed before the task. We propose SignQUEST: LLM agents in separate roles write task-specific formulas over the 3D scan and its automatically generated masks. They quantify described signs, vary or combine them, or propose signs that no description states, and every formula is verified. On 13 pancreatic and liver tasks (UCSF, Merlin, CancerVerse), SignQUEST keeps 171 distinct measurements: 49 rediscover known findings, 118 express known findings with new formulas, and 4 describe 3 new finding

---

### [103] Continuous Oversight, Selective Deliberation: Event-Triggered Metareasoning for Judgment Revision

**链接**: https://arxiv.org/abs/2612.49322
**作者**: Yuchen Zhang, Yixiang Hong
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used as judges, but relying on a strong model for every judgment is computationally expensive. Selective review reduces this cost by escalating only some judgments from an inexpensive initial model. A central challenge is to identify which judgments will benefit from review, as an uncertain judgment may remain incorrect while an initially correct judgment may be overturned. We propose MONITOR, a lightweight metareasoning framework that allocates review according to its expected improvement in correctness. Trained on paired initial and reviewed outcomes, MONITOR predicts expected gains in correctness, accounting for both error correction and harmful revision. It scores judgments before invoking the reviewer and selects those with the highest predicted gains within a fixed review budget. Comprehensive experiments spanning LLM judgment and text classification demonstrate higher accuracy than routing and cascade baselines at matched review budg

---

### [104] LensGuard: A Python tool for testing automated image evaluators against human judgements

**链接**: https://arxiv.org/abs/2612.50330
**作者**: Nazmus Ashrafi
**来源**: cs.SE cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated evaluators, from image metrics to LLM judges, score generated and processed images in place of human reviewers, yet their agreement with human judgement varies across tasks. In some studies, researchers use human verdicts to set score thresholds manually, and repeat this work for each study. We developed LensGuard, an open-source, local-first Python tool for testing automated evaluators on images from the task of interest. LensGuard collects blind human accept/reject verdicts or imports existing ones, then fits a threshold for each evaluator on calibration images. It tests each threshold once on held-out images and reports Youden's $J$, a measure of agreement beyond chance, with a 95% confidence interval. The software enforces the order of these steps within each project. Three case studies with held-out sets of 24 to 54 images illustrate this workflow. For the image metric LPIPS, agreement exceeded chance for image quality but could not be distinguished from chance for instr

---

### [105] General-purpose multimodal LLMs directly tackle diverse spatiotemporal transcriptomics tasks

**链接**: https://arxiv.org/abs/2612.50643
**作者**: Yinbo Liu, Handi Gao, Shun Chen, Xiaodi Yan, Peiting Shi, Ningfeng Que 等 (10 人)
**来源**: cs.AI q-bio.QM
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A thin band of cells can tell us where a tissue section belongs within a stack. Can a general-purpose multimodal language model read clues like this as readily as it reads text? Here, we posed this question to the model across 38 single-cell, spatial, and spatiotemporal analyses. Working offline from figures and tables alone, it recognized cells with their signature genes hidden, restored shuffled brain sections to anatomical order, and reconstructed missing tissue maps. In human cortex, it selected molecular landmarks and told us how much each section needed to be rotated and moved. In living cells, it captured the earliest signs of cell division. The general large language model optimized its own prompts and provided answers directly, with no specialized tool models or open-source code allowed except for necessary statistical analysis and visualization. From molecules to anatomy, these analyses relied on the same general capabilities, without further training, a dedicated bioinformat

---

### [106] Observable Research Operations in Human–AI Workflows: A Multi - Model Evidence-Coding Study of Higher Education Publications

**链接**: https://scholar.google.com/scholar_url?url=https://www.preprints.org/frontend/manuscript/299f97c3b4c39c8f0edc3569322921e3/download_pub&hl=zh-CN&sa=X&d=10746404386588801146&ei=kAs3a762Nfmt6rQPiKX46Ag&scisig=AC6f9eeevhqBczb8QO0dap-MJMJ8&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AC6f9ed03kqkrOAk6SwfH2CLKZaX&html=&pos=0&folt=kw-top
**作者**: JPG Montoya, YC Alvarez, LAG Campos, EC Torres…
**来源**: 2026
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Three large language model families separately applied the specification, generating 1,518 … AI: Design principles for integrating large language models in higher education. Computers and … Can large language models transform

---

### [107] TokenDSP: Training-Free Prompt Compression via Spectral Residual and Information-Theoretic Analysis of Token Embeddings

**链接**: https://arxiv.org/abs/2612.49230
**作者**: Muhammad Mohsin Khadim, Salman Liaquat, Abeer Nasir Chaudhry
**来源**: cs.CL eess.SP
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reducing the number of input tokens a large language model must process is necessary to control inference cost and latency. Leading selective compressors such as LLMLingua-2 rely on a supervised token classifier that costs hundreds of milliseconds and several gigabytes of resident memory at every compression call. We propose TokenDSP, a training-free alternative that treats the contextual-embedding trajectory of a small frozen encoder as a multi-channel discrete-time signal, and scores each word by a discrete-transform property of that signal. A short-time Fourier transform variant recovers locally important words. Linear predictive coding innovation and Gaussian-process conditional variance are evaluated as training-free alternatives. A small rule-based overlay protects digits, negations, and proper nouns. We evaluate end to end with gpt-4o-mini on 500 examples each from SQuAD, GSM8K, and HotpotQA, comparing all methods on a common kept-token axis rather than on each method's native r

---

### [108] Competitive Agentic Shopping May Hurt Consumers

**链接**: https://arxiv.org/abs/2612.49572
**作者**: Ziqian Ding, Runshan Fu, Zhaohui (Zoey) Jiang, Kannan Srinivasan
**来源**: econ.TH cs.AI cs.CY cs.GT
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM shopping agents can help consumers discover products, assess product fit, and increasingly purchase on their behalf. However, we show that they need not benefit consumers when sellers strategically choose whether to grant agents access and then set prices accordingly. We model competition between a well-known and a lesser-known seller, comparing assistance mode, where agents advise consumers, with delegation mode, where agents select and purchase products on consumers' behalf. Sellers' access decisions determine what information agents can provide and, under delegation, which products they can purchase. Sellers may withhold access to limit product comparison and soften price competition, while better fit information increases perceived product differentiation and can also weaken competition. The resulting higher prices and lost matching opportunities can outweigh the agent's informational benefits. Consumers are weakly worse off than without an agent unless both sellers grant acces

---

### [109] When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory

**链接**: https://arxiv.org/abs/2612.50226
**作者**: Beichen Huang, Zongxi Li, Haoran Xie
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or revisions shift. Overlap-based pruners pass inapplicable turns, whereas LLM filters over-prune history or add high latency. Probing ten models across four architectures uncovers Late-Layer Applicability Collapse: although late reranker layers specialize for relevance ranking, final layers lose role separability relative to intermediate layers. We propose Task-Conditioned Applicability Learning (TCAL), which trains an intermediate-layer branch on decontaminated synthetic counterfactuals to classify seven pragmatic roles while preserving the frozen ranking. TCAL filters and selectively tags surviving memories and invokes a shared-trunk verifier for preference retractions. Across 9,076 official tasks on four public benchmarks and two LLMs, TCAL cuts Qwen3.5-27B BenchPreS misuse from 76.5% to 2.8% while lifting approp

---

### [110] Sycophancy as Reweighting: An Interpretable Model of How LLMs Yield to Users

**链接**: https://arxiv.org/abs/2612.50619
**作者**: Daisuke Kikuta
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM sycophancy refers to the tendency of large language models (LLMs) to change their answers to agree with users. Due to the stochastic nature of LLM outputs, sycophancy itself is probabilistic. In particular, our preliminary analysis reveals that LLM sycophancy is anchored to the LLM's own initial answer distribution. Based on this finding, we introduce a two-stage probabilistic model that decomposes the influence of user suggestions through a reweighting factor on the LLM's initial answer distribution. The model separates the tendency to reconsider an initial answer, the preference for retaining it upon reconsideration, and the influence of the suggested option and its correctness. Finally, we present new insights into LLM sycophancy revealed by our model, including that LLMs with similar switching rates can differ nearly an order of magnitude in how strongly they up-weight the suggested option, and that the effect of who makes a suggestion varies across LLMs. Our code is available 

---

### [111] The Materials Scientist Agent: Reinforcement Learning for Crystal Discovery

**链接**: https://arxiv.org/abs/2612.50434
**作者**: Alfonso Amayuelas, Andy Xu, Shuyi Jia, Stephen D. Wilson, William Yang Wang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Discovering new inorganic crystals can be seen as a search problem, where the evaluation reveals if a candidate is stable, but not how to improve it. For this purpose, we develop an LLM-based agent and train a 4B model to do targeted materials search. We give the model computational tools, have it propose candidates in a Wyckoff representation, check their novelty, and evaluate their stability and properties over multiple turns. To stop the agent from resubmitting one good material, we score a group of attempts together and split credit between repeated structures. We evaluate on in-domain compositions from MP-20, out-of-domain from WBM, and band-gap targets, judging every structure with held-out MLIPs. Reinforcement learning nearly doubles the rate of stable, unique, and novel (S.U.N.) structures over supervised fine-tuning, on known and unknown compositions, and the resulting 4B agent outperforms GLM-5.3 Flash and nearly matches Gemini 3.1 Pro, the teacher model. For band-gap targets

---

### [112] To Wait or Not to Wait: When Timely Replies Matter for Interactive Agents

**链接**: https://arxiv.org/abs/2612.50894
**作者**: Qiang Ma, Zhiyuan Wang, Ziyuan Qin, Lequan Yu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As LLM agents execute multi-step tasks, human oversight shifts to high-level intent and mid-course correction, making when to wait for feedback a central decision. Always waiting adds latency, whereas committing early risks errors; yet early commitment only delays a reply rather than discarding it. We formalize this Wait-vs.-Delay boundary and audit when waiting pays off across stopping games (GuessWhat?!), three dialogue corpora with five LLMs, and closed-loop ConvLab-2 simulation. Three gates shape wait utility: reply invariance and user repair determine whether extra waiting adds value, whereas scoring granularity sets concentration rankings and gain amplification. Under reply invariance, exact counterfactual pruning cuts 51.4% of waits for Qwen3-4B (41.9% for a GRU) with zero decision changes. On CrossWOZ, concentrating waits beats deployable selectors by 11.6-15.7 points for fine-tuned LLMs under slot-exact scoring, yet reverses to a 13.8-17.8 point loss without slots. In ConvLab-

---

### [113] Go- MLLM -Bench: Perception, Decisions, and State Updates in $19\times 19$ Go

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.44651&hl=zh-CN&sa=X&d=2298848213335075858&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9ecYD1j8UPyW9cDdAzB9nIZ7&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=2&folt=kw-top
**作者**: J Xie, Z Chi, S Zhao - arXiv preprint arXiv:2612.44651, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Multimodal models are increasingly expected to act on what they see, but reading a scene, choosing an action from it and updating it after the action are different skills that one success rate mixes together. We introduce Go- MLLM -Bench, which pairs

---

### [114] LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.45128&hl=zh-CN&sa=X&d=7335301926703156322&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9edqz_E6WpHY9LdqYU5fAMZw&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=1&folt=kw-top
**作者**: G Grigoryan, CO Diaz, J Sanchez-Riera - arXiv preprint arXiv:2612.45128, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> incrementally equips an MLLM with structured knowledge of LoL gameplay. Figure 1 illustrates the limitations of a vanilla MLLM compared to the … Third, temporal dynamics are modeled using an LSTM module integrated within the MLLM

---

### [115] Easy to Call, Hard to Use Effectively: Learning How and When to Use Visual Tools in Small MLLM Agents

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.44588&hl=zh-CN&sa=X&d=12057456040711094962&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9edEVy6cGZidJR22tjQKz-1n&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: J Kim, K Kim, BK Lee, C Park - arXiv preprint arXiv:2612.44588, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Multimodal large language models (MLLMs) trained with reinforcement learning with verifiable rewards on tool-using trajectories (Tool-RLVR) have become agents that call visual tools such as zooming and Python code. Small MLLM agents are in

---

### [116] Security and Privacy Risks of Multimodal Large Language Models in Enterprise Applications: Threat Detection, Data Protection, and Secure AI Integration

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchgate.net/profile/Malik-Olaniyi/publication/419909072_Security_and_Privacy_Risks_of_Multimodal_Large_Language_Models_in_Enterprise_Applications_Threat_Detection_Data_Protection_and_Secure_AI_Integration/links/6b30d4b246408a5cbbe5b66c/Security-and-Privacy-Risks-of-Multimodal-Large-Language-Models-in-Enterprise-Applications-Threat-Detection-Data-Protection-and-Secure-AI-Integration.pdf&hl=zh-CN&sa=X&d=10038263905095791566&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9ef-jUExxROzhaQkEqD-o0wL&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=8&folt=kw-top
**作者**: S Waitley
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> This paper is a conceptual narrative synthesis and does not present a newly implemented MLLM security architecture, controlled experiment… SSRN papers are used for broad security concepts; their inclusion does not establish direct validation

---

### [117] Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.41901&hl=zh-CN&sa=X&d=1133589285201243299&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9eeW6cZ5ulB3_iVztTM8hg6o&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=5&folt=kw-top
**作者**: R Hong, J Lang, F Zhou - arXiv preprint arXiv:2612.41901, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> MLLM personalization, ie, the adaptation of an MLLM to an individual’s concepts (also called personal concepts, such as the user’s pets or friends), preferences, memories, and lived experiences. Figure 1 contrasts a general MLLM … 2026), which pioneer

---

### [118] Unlocking What MLLMs Already See for Hallucination Mitigation

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.42597&hl=zh-CN&sa=X&d=10211552532999853383&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9ef9xQoINcmmZG2yqAq-2WVX&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=7&folt=kw-top
**作者**: Y Yang, J Feng, Z Zeng, X Wang, N Ye - arXiv preprint arXiv:2612.42597, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> In this work, we uncover a generation-verification gap: although an MLLM may hallucinate during generation, it can often recognize these hallucinations when its output is decomposed into atomic claims and each claim is independently verified

---

### [119] TrustAgriLLM: A Blockchain-Enabled Federated Intelligence Framework Integrating Multimodal Large Language Models for Agricultural IoT Decision Support

**链接**: https://scholar.google.com/scholar_url?url=https://www.comdem.org/index.php/comdem/article/download/19510/13156&hl=zh-CN&sa=X&d=16296053291389160295&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9eeDF7-ggNgyb3R2qhc34uat&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=6&folt=kw-top
**作者**: R Mailapalli, ACS Sheela - Computer and Decision Making: An International …, 2027
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> This context is processed by an MLLM to generate disease explanations, environmental risk assessments, and decision-support guidance. The framework was evaluated using the PlantVillage dataset in a federated learning environment

---

### [120] Q-Dual: Decoupled Fast-Slow Visual Reinforcement Learning for Image Quality Assessment

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.43271&hl=zh-CN&sa=X&d=8093910048790806233&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9edZXqUui4gWa8AQvfZ4tdBC&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=4&folt=kw-top
**作者**: L Tang, G Zheng, J Hao, Y Zhu, H Duan, L Yuan… - arXiv preprint arXiv … 等 (7 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> learning framework that jointly trains two complementary pathways within a shared MLLM . Given an input image, the two pathways run in parallel … Unlike simply prompting an MLLM twice at inference, Q-Dual jointly optimizes the shared

---

### [121] Measuring Catch and Toss and Its Impact on Entrepreneurial Pitching

**链接**: https://scholar.google.com/scholar_url?url=https://eveyhuang.com/catch-and-toss.pdf&hl=zh-CN&sa=X&d=13666347878827327540&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9edV2Ub3adFtCIBOgVKRC4Yh&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=9&folt=kw-top
**作者**: E Huang, A Grey, M Chalekson, B Uzzi, M Groh
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> We build a measurement pipeline that uses an MLLM to annotate both the pitch and both sides of the exchange across 100 broadcast Shark Tank pitches. We then use these annotated records in a concept-bottleneck model to compare what each

---

### [122] AGE: Aggregating Generations as Evidence for Composed Image Retrieval

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.41543&hl=zh-CN&sa=X&d=5252914985332073890&ei=kAs3a57IOqygieoPg-iRsAo&scisig=AC6f9efwPK4vPN28QDsAaCTZra4F&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=3&folt=kw-top
**作者**: Y Huang, Y Chen, JX Huang - arXiv preprint arXiv:2612.41543, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> AGE treats each MLLM generation as partial evidence rather than a final decision. At the query stage, it samples target descriptions and … AGE therefore assesses retrieved candidates in small groups with the same MLLM . The MLLM assigns each candidate

---

### [123] Awakening Verbalizer Forensics: Training-Free Readout Alignment for AI-Generated Image Detection in MLLMs

**链接**: https://arxiv.org/abs/2612.49913
**作者**: Changshuo Wang, Jiangming Wang, Ke-Yue Zhang, Mingyi Zhu, Taiping Yao, Shouhong Ding 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) show promise for AI-generated image detection, but existing approaches mainly fine-tune them with binary real/fake supervision that, even with explanatory objectives, easily overfits to training fake patterns and fails to generalize. We find that frozen MLLM representations already contain transferable forensic information that the pretrained verbalizer, \textit{i.e.}, vocabulary projection, does not fully exploit. We introduce Forensic Readout Alignment (FRA), which estimates a forensic direction with a boundary offset using real images and single generator's fake images, and encodes them into the vocabulary projection weights of the real/fake answer tokens, without updating the backbone or any gradient-based training. FRA preserves the original distance and midpoint between the two answer rows, keeping the fitted boundary calibrated against the rest of the vocabulary. Using the same training data as the evaluated methods, FRA achieves the best

---

### [124] LEGO SAM: Segment Any LEGO Model through Chain of Disassembly

**链接**: https://arxiv.org/abs/2612.51139
**作者**: Jiahao Ge, Hanyou Zheng, Runsong Zhu, Hao Xu, Chi-Wing Fu
**来源**: cs.CV cs.GR
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper introduces LEGO SAM, the first 3D segmentation framework for partitioning LEGO models into semantic parts. To start, we formulate LEGO segmentation at atom level with our generalized LEGO-Atomizer to bypass ambiguities in brick-level semantics. We then design a training-free Chain-of-Disassembly (CoD) method to segment the atomized LEGO assemblies. Our method jointly leverages visual evidence from a 2D MLLM and structural priors from foundational 3D segmentation models, and takes out well-segmented parts iteratively based on multi-view consistency to reduce occlusion and simplify part relations. Also, we take CoD as a data engine to generate LEGO annotations (1.86M atoms and 67K semantic parts) and take them as supervision to train LEGO SAM Flash, a fast native end-to-end LEGO segmentor, with residual adapters and an atom-level segmentation head. Further, we build LEGO SAM Bench, the first LEGO segmentation benchmark for quantitative evaluation, providing 347K atoms and 6.4K

---

### [125] Beyond band power: Learning complementary cross-frequency interactions for motor imagery EEG decoding

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0031320326025252&hl=zh-CN&sa=X&d=18154454577198571215&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9eecXt3Xjre0eCXeulnpa0lW&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: Z Li, J Tai - Pattern Recognition, 2026
**匹配关键词**: EEG, Motor Imagery
**相关性评分**: 7.0
**数据来源**: Google Scholar

**摘要**:

> Deep motor imagery (MI) electroencephalography ( EEG ) decoders exploit rhythm-related power changes, but gains from cross-frequency branches are difficult to attribute when these branches can also read amplitude cues. We study whether a

---

### [126] DIVER-1: Scaling Intracranial EEG Foundation Models for Transferable Representations

**链接**: https://arxiv.org/abs/2512.19097
**作者**: Danny Dongyeop Han, Yonghyeon Gwon, Ahhyun Lucy Lee, Taeyang Lee, Seong Jin Lee, Jubin Choi 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [127] EEG Microstates as Biomarkers of Epilepsy: A Scoping Review

**链接**: https://scholar.google.com/scholar_url?url=https://www.ovid.com/jnls/clinicalneurophys/fulltext/10.1097/wnp.0000000000001324~eeg-microstates-as-biomarkers-of-epilepsy-a-scoping-review&hl=zh-CN&sa=X&d=3639658646339406552&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9efREH3zKpDpjAM4yVepeDg2&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: K Salayev, L Ali, A Rotenberg - Journal of Clinical Neurophysiology, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This scoping review examined how EEG microstate analysis can help understand epilepsy and potentially act as a biomarker. It summarized 22 studies including 1,338 patients with epilepsy and 237 healthy controls. At the group level, ms-C was the most

---

### [128] EEG -Council: Knowledge-Constrained and Audited Multi-Agent Systems for Trustworthy EEG Analysis

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.42760&hl=zh-CN&sa=X&d=15099514048613562006&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9edG59dPcPHFkfGXZ-HeEwf9&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: W Ma, C Du, D Shen, H He - arXiv preprint arXiv:2612.42760, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG analysis has long relied on manual feature and model selection, while pretraining-based routes demand large-scale data and compute. We present EEG -Council, an end-to-end, traceable, low-cost agent team for EEG … On nine EEG datasets

---

### [129] Seeing Brainwaves: Reimagining EEG Signals as Spatial Images for Biometric Recognition

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/17/1/259&hl=zh-CN&sa=X&d=5005303498794121484&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9eeQBw9sjw2PdR-oU2fBI-cw&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: A Sawilska, K Roszczewska, M Trokielewicz… - Applied Sciences, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> As generative AI introduces new security challenges for conventional biometric modalities, human brain activity offers a promising alternative for biometric recognition. We represent each EEG segment using three two-dimensional feature

---

### [130] State Mamba: Spatiotemporal EEG State-Space Model with Dynamic Brain Alignment for Cross-Subject Representation

**链接**: https://arxiv.org/abs/2612.50570
**作者**: Weining Weng, Yang Gu, Yuan Ma, Yuchen Liu, Yingwei Zhang, Yiqiang Chen
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-subject EEG decoding remains a fundamental challenge due to substantial inter-subject variability in brain activity, which hinders the development of subject-independent EEG models. Despite progress in extracting cross-subject invariant features, existing studies neglect the shared neural responses that arise under similar cognitive or emotional states across individuals, limiting their ability to learn generalized and consistent EEG representations. To address the challenges, we propose State Mamba, a novel spatiotemporal EEG state-space model that explicitly models neural responses and their spatiotemporal state transitions to learn consistent and generalized representations across subjects. Innovatively, State Mamba theoretically formulates a multi-channel Mamba architecture that jointly models and aligns spatial and temporal brain state transitions, supporting principled analysis of neural responses. To enhance spatiotemporal feature fusion, we introduce the LGANN module, whi

---

### [131] Dual-branch EEG -to-image reconstruction with dual-condition diffusion guidance

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1474034626013169&hl=zh-CN&sa=X&d=11233992107652280987&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9ecnLdXtVqPVCwWZNwEEjlPw&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: J Nan, X Jin, F Zhu, W Liu, L Wang, W Yang 等 (8 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Reconstructing visual images from electroencephalography ( EEG ) signals is a challenging task at the intersection of cognitive … , noisy EEG data. To address these challenges, we propose a dual-branch, dual-condition generation framework

---

### [132] MPKD: Mutual Prototype Knowledge Distillation for cross-domain EEG emotion recognition

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0950705126023038&hl=zh-CN&sa=X&d=11522295469571717054&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9ef5ViZk84M76OYhrTJe9zuV&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: Y Wang, Y Chen, H Weng, C Qian, T Sheng, Z Zhu - Knowledge-Based Systems 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> electroencephalography ( EEG ) emotion recognition remains challenging due to substantial distribution discrepancies across subjects and datasets. Prototype-based methods represent groups of EEG … Specifically, a shared feature space is

---

### [133] Source-Supervised Reranking for EEG-to-Image Retrieval in Unseen Subjects

**链接**: https://arxiv.org/abs/2612.49600
**作者**: Yusuke Ohta, Kazuhiro Hotta
**来源**: cs.CV cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-subject EEG-to-image retrieval, a visual decoding task that aims to identify viewed objects from electroencephalography (EEG) signals, faces challenges in generalizing to unseen subjects due to differences in signal distributions across subjects and hubness, a phenomenon in which certain images are disproportionately retrieved at high ranks for many EEG queries. Furthermore, Cross-domain Similarity Local Scaling (CSLS), a similarity correction method, relies on a single retrieval score and therefore cannot fully exploit multiple ranking signals associated with candidate images. To address these limitations, we propose a reranking method that employs a learning-to-rank model (hereafter referred to as the Ranker) trained in a supervised manner using only source subjects to rerank candidate images for unseen target subjects. In the proposed method, after aligning target-subject EEG features with the image-gallery feature space through SCORE-based orthogonal transformation, the Ranke

---

### [134] Intraoperative EEG Burst Suppression and Postoperative Delirium: A Marker of Susceptibility or a Modifiable Risk Factor? A Systematic Review

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2813-5806/4/1/1&hl=zh-CN&sa=X&d=10952735594031197592&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9ecPKhuMd0ilYL8bBg95v8CV&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: OA Idris, NC Watson, I Stemple, N Deleon, AJ Jackson… - Anesthesia Research, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Background: Intraoperative electroencephalographic ( EEG ) burst suppression has been associated with postoperative delirium (POD), particularly among older surgical patients. This systematic review evaluated whether suppression

---

### [135] CARL: Learning Calibratable EEG Representations for Cross-Subject EEG -to-Image Retrieval

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2612.42712&hl=zh-CN&sa=X&d=14400901860955458947&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9ee85yh6Gcioe_m3FKP-Ubsp&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: L Wu, Z Ren, K Zhang, R Xia, Y Gao, J Li - arXiv preprint arXiv:2612.42712 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Large datasets pair images with evoked EEG responses [6], supporting recognition and retrieval of unseen stimuli through EEG –image … the method in one EEG –image feature space. For an EEG response xs,i from subject s to image Ii, the

---

### [136] EEG signatures of postoperative delirium and their clinical applications: a narrative review

**链接**: https://scholar.google.com/scholar_url?url=https://academic.oup.com/braincomms/advance-article-pdf/doi/10.1093/braincomms/fcag514/75517207/fcag514.pdf&hl=zh-CN&sa=X&d=10479948418632116016&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9efExvE0g3nK1cvvy0BAwBh-&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: S Gan, X Xiang, C Chen, W Zhu, P Wu, Y Yao 等 (8 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> between perioperative EEG characteristics and the development of postoperative delirium. It focuses on the application value of EEG -derived … Furthermore, the review evaluates the impact of EEG -guided anaesthesia management on reducing

---

### [137] Design and Implementation of an FPGA-Based EEG Processing System for Anesthesia Monitoring

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2590123026059797&hl=zh-CN&sa=X&d=407450408008838572&ei=kAs3a4mbMOa-6rQP3tqXsA8&scisig=AC6f9efasb44j2fbN1kP-WjMK38F&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: PSM Garcia, B Mullane - Results in Engineering, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> ) is a well-established technique for monitoring depth of anesthesia (DoA) intraoperatively, but existing EEG -derived indices rely on … the drug-dependent EEG patterns and rhythms. This motivates the design and implementation of an open

---

### [138] Adapt, Then Certify: Stage-Decoupled Selective Prediction with Knowledge Graph Foundation Models on Unseen Graphs

**链接**: https://arxiv.org/abs/2612.50418
**作者**: Xiaoli Yu, Chunlei Yu, Mao Wang, Jiamiao Liu
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Knowledge graph foundation models answer link-prediction queries on unseen graphs but do not indicate which answers are correct. A finite-sample certificate returns a subset of answers with a bounded error rate. Existing certified selection methods hold the model fixed, certifying few answers when top-ranked predictions are often wrong, whereas tuning on labeled queries consumes labels needed for certification. We propose \method{}, a stage-decoupled framework combining label-free adaptation with certified selection. \method{} first adapts the model to the target graph's known facts with its pretraining objective. It then spends part of the label budget to check that the adapted model's most confident answers are accurate, abstaining otherwise, and to fit a linear gate that ranks queries. Finally, conformal selection calibrated on uniformly sampled labels unread by earlier stages decides which answers to return. The model and gate can therefore change while the guarantee holds: with pr

---

### [139] Decoupled and Divergence-Conditioned Prompt for Multi-domain Dynamic Graph Foundation Models

**链接**: https://arxiv.org/abs/2605.13540
**作者**: Haonan Yuan, Qingyun Sun, Junhua Shi, Xingcheng Fu, Jianxin Li, Philip S. Yu
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [140] SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with Graph Foundation Models

**链接**: https://arxiv.org/abs/2612.49730
**作者**: Jo\~ao Pedro Rodrigues Mattos, Donald Loveland, Shubham Vij, Kyle Montemayor, Matthew Kolodner, Arlei Silva 等 (8 人)
**来源**: cs.IR cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In real-world recommendation systems, link prediction often takes the form of retrieval: identifying relevant items or entities from massive candidate populations. Graph Foundation Models (GFMs) can share predictive knowledge across relationships, tasks, and graph domains, but must capture diverse structural linking patterns while preserving efficient indexed retrieval. We identify three bottlenecks in retrieval-compatible GFMs: neighborhood sampling can discard predictive structural evidence, standard similarity readouts restrict its use, and shared structural mechanisms can suffer negative transfer across relationships. We introduce SURF, which augments a pretrained graph-transformer backbone (HGT by default) with precomputed full-neighborhood node signatures, lightweight relation-conditioned structural operators, and score fusion. Each domain-relationship task adapts and combines structural evidence without updating the shared backbone. By restricting relation-dependent computation 

---

### [141] Pretrain the Editor: Towards Generalizable Action Editing for Robot Foundation Models

**链接**: https://arxiv.org/abs/2611.38517
**作者**: Guangyu Huang, Ye Lin, Mingyu Liu, Yue Hu, Haokai Zhang, Jinze Lu 等 (10 人)
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [142] Distill, Then Backtest: Evaluating Time Series Foundation Models on Years They May Have Seen

**链接**: https://arxiv.org/abs/2612.50264
**作者**: Zhiyan Wang, Xinyi Xu
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A time series foundation model may have seen the years used to evaluate it, yet the short window after its cutoff can give a misleading picture of long-run performance. We learn the model's behavior from its forecasts on that window and on historical contexts read backwards in time. Distill, then backtest trains a student on these answers, backtests it over decades and corrects the estimate by the score gap between model and student in the window. A bound for a fixed student relates evaluation error to imitation error and the student's capacity to fit the record, motivating two students, a network for precision and a linear map for resistance to hindsight. In registered tests with eight pretrained models across three domains, the network reduces the squared error of estimated performance gaps by 74 to 97% relative to a one-year window, with empirical coverage of 94.9 to 100% for nominal 95% intervals. When models are trained or tuned on the test years, their own backtests get up to 90%

---

### [143] Computer Vision for Education in the Era of Multimodal Foundation Models

**链接**: https://arxiv.org/abs/2612.49915
**作者**: Yixuan Shen, Peng He, Tianlong Chen, Kaidi Xu, Bodong Chen, Feng Liu
**来源**: cs.CV cs.AI cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual information plays a central role in education, both as a medium of instruction and as a source of evidence about how people learn. Multimodal foundation models (MFMs) bring these roles together, enabling a single system to interpret learners' work, inform assessment, and guide subsequent instruction. When do advances in computer vision translate into better teaching and learning? In a structured narrative review of 308 studies, we make three contributions. (i) We introduce a three-axis taxonomy that organizes research by educational context, visual information, and educational function, revealing shared computational challenges across traditionally distinct research domains. (ii) We characterize the capability-validity gap between the educational claims suggested by technical performance and those warranted by the available evidence. Comparing model families within each educational function, we identify three recurring challenges in preserving task-relevant visual evidence, appl

---

### [144] Checking Clinical Risk Models for Directional Reversals and Incompatible Nested Outcomes

**链接**: https://arxiv.org/abs/2612.50454
**作者**: Zhiyu Liu, Xinyu Yang
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A clinical prediction system can assign higher 14-day than 6-month mortality to the same patient even when predicted risks never fall as severity worsens. We evaluated two within-patient checks -- directional reversals and incompatible nested-outcome probabilities -- across seven model families: linear, sign-constrained and spline logistic regression, unconstrained and monotone gradient-boosted trees, and two tabular foundation models (TabPFN-3.5 and TabICL-v2). In the International Stroke Trial (4,217 training patients, 1991-1993; 7,490 evaluation patients across 365 hospitals, 1994-1995-03), separate models were fitted for 14-day death, 6-month death, and 6-month death or dependency. A narrower outcome exceeded a broader one by >1 percentage point (pp) in 82 patients (1.09%) for unconstrained trees, 36 (0.48%) for monotone trees, 14 (0.19%) for TabPFN-3.5, 20 (0.27%) for TabICL-v2, and <0.07% (<5) for regression. Monotone trees passed all 12 directional checks yet still produced 36 i

---

### [145] OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control

**链接**: https://arxiv.org/abs/2612.49308
**作者**: Zuojin Tang, Yunchuan Peng, Jingzhou You, Zeyu Guo, Yechi Liu, Renwen Cui 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video. We introduce OpenLAM, a family of foundation models that learn a shared latent action space across embodiments. We pretrain OpenLAM on approximately 21,968 hours of egocentric human video, robot demonstrations, and simulated interactions without action labels. Given two frames, an encoder infers a continuous latent action that a decoder uses to reconstruct the second frame from the first. To study scaling, we train four models ranging from 1B to 14B parameters on the same sequence of frame pairs with a fixed latent dimension. Early in pretraining, each increase in model size improves action regression and classification. With longer training, the gaps narrow and different model sizes lead on each metric, while the largest model achieves the highest mean success rate in real-world control. We then use the same frozen encoder to annotate videos offline. Its la

---

### [146] Agreement Is Not Enough: Model-Refined Segmentation Benchmarks Can Favor the Refiner's Family

**链接**: https://arxiv.org/abs/2612.50800
**作者**: Lian Duan (1 and 2), Shuchen Dong (1 and 3), Jingwei Duan (1) ((1) The University of Texas MD Anderson Cancer Center, (2) Graduate School of Biomedical Sciences, The University of Texas Health Science Center at Houston, (3) Department of Biostatistics and Data Science 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models increasingly refine the labels of vision benchmarks. Because the refined labels agree better with careful human annotation, changes in model rankings are interpreted as corrections. We show that this inference can fail: a benchmark can move closer to careful annotation and still favor the family of the model that refined it. COCO has been repaired twice, by annotators (Sama-COCO) and with SAM (COCO-ReM), and both repairs bring its masks closer to the independently drawn masks of LVIS. Only the human repair also brings the model rankings closer. The repair with SAM eliminates all 12 ranking reversals of the original labels relative to LVIS but introduces 13 others, all in favor of SAM's relatives. With identical predictions, these models trail COCO-trained detectors by 2.8 AP on average under LVIS but lead by 1.7 AP under COCO-ReM. Pixels that the refined masks leave out, mostly in holes, at occluders and along object outlines, account for 92% of this shift. When anoth

---

### [147] Balancing Accuracy and Efficiency in Time Series Foundation Model Selection

**链接**: https://arxiv.org/abs/2612.50098
**作者**: Bilel Abderrahmane Benziane, Xavier Schepler
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models can produce accurate zero-shot forecasts, yet no individual model is best for all series. Approaches that choose or average the predictions of multiple such models yield even more accurate forecasts, but they must run all candidate models for every forecast, so their cost increases with the number of candidates. We propose CATS (Cost-Aware Time-series Selector), a selector that, based on characteristics of a series, decides which models to run before any model has been run. A confidence mechanism allows the cost to be traded off against error: if the selector is confident, just one model is run; otherwise, a small average of models is run. The characteristics used by the selector are selected with their computation time in mind, so that only characteristics that "pay for themselves" are retained. Furthermore, we train the selector on synthetic series only, thereby avoiding the cost of the training phase, which would have to be repeated whenever new series 

---
