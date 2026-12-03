# 📑 论文索引 - 2026-12-04

共 161 篇论文

---

### [1] Initial Controlled Studies of Weight Space Programming in Biological Foundation Models

**链接**: https://arxiv.org/abs/2612.02470
**作者**: Daanish Qureshi, Aakash Patel, Syed Asad Rizvi, David van Dijk
**来源**: q-bio.GN cs.AI cs.LG q-bio.QM
**匹配关键词**: Foundation Models, LLM, Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-space programming asks a large language model (LLM) to change a network by writing its weights, with no gradients or training. Unlike traditional weight updates through optimizers and stochastic gradient descent, weight-space programming provides the potential to make directed edits to neural network weights that achieve targeted objectives such as improved performance or steerable generation. Biological domains such as transcriptomics are prime examples of where controllable generation can benefit model behavior and performance, controlling class predictions or improving performance by editing weight dependence on certain inputs. In this work, we conduct an initial study of the ability of the LLM GPT-6 Astra to perform weight-space edits on transcriptomic foundation models, specifically Cell2Sentence (C2S). Natural killer (NK), B and dendritic cells were held out of the fine-tuning of a small 14M C2S model, whose base model had seen their expression but never their names, and i

---

### [2] The Value of the CT in the Scores: A Text-Only Baseline and a Multimodal LLM CT Reader on CT-SpatialVQA

**链接**: https://arxiv.org/abs/2612.03972
**作者**: Burak Kilicarslan
**来源**: eess.IV cs.AI cs.CV
**匹配关键词**: LLM, Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> CT-SpatialVQA showed that eight 3D medical vision-language models (VLMs) answer at most 44% of 9,077 spatial questions about chest CT. We ask how much of such a score needs information from the CT itself, rather than general medical knowledge. We ran a general-purpose multimodal large language model (LLM), Claude Opus 5.5, in two ways: Opus blind, which sees only the question text, and the Opus reader, which opens each volume through a small viewer. On 2,270 questions from 405 volumes, one three-model jury judged both, together with the released VLM predictions, without knowing which system wrote an answer. Opus blind scores 60.9%; CT-CHAT, the best published VLM, scores 49.7% under the same jury. The Opus reader scores 68.4%: access to the CT viewer raises jury-scored accuracy by 7.4 percentage points (95% CI 5.6-9.3) over Opus blind. The gain is largest for findings that are not in their usual location. Opus blind names the correct side for 33% of left-sided findings and the Opus rea

---

### [3] An Approach to the External Auditing of Query Fan-Out: Derived Queries, Sources, and Observability in Web-Search-Enabled LLM APIs

**链接**: https://arxiv.org/abs/2612.03698
**作者**: Kizzy Terra, Diogo Cortiz
**来源**: cs.IR cs.CL cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model (LLM) with web search answers a question, it usually does not search for what the user wrote: it decides whether to search, writes its own queries (derived queries), and synthesizes an answer from the sources it selects, a process known as query fan-out. We propose an approach for the external audit of query fan-out through providers' public APIs, organized around seven principles: literalness, observability as data, noise floor, self-comparison, calibration, pre-commitment, and traceability. We apply it to GPT-5.6 Luna, Claude Sonnet 5.5, Gemini 3.6 Flash, and DeepSeek V4 Flash in a paired design: 12 topics from Google's 2025 Year in Search for Brazil, prompts in Brazilian Portuguese and English, simulated user origin in Brazil and the United States, and five identical executions per combination (960 API calls). Only 9% of 2,015 derived queries match the literal query, and none do in OpenAI's system; only 13% reappear verbatim across identical executions, a

---

### [4] Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.35875&hl=zh-CN&sa=X&d=17214143818152382378&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv5pK2VhTq-HkYw9mJMIp5ys&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=4&folt=kw-top
**作者**: E Apostolidis, D Kaltsios, V Mezaris - arXiv preprint arXiv:2611.35875, 2026
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> the MLLM next to its native image tokens, so that a new detector can be plugged in by training only the adapter and performing low-rank adaptation of the MLLM … Whether the MLLM fully exploits this evidence is an empirical question, which we

---

### [5] How Far Should Unlearning Go? Reference-Calibrated LLM Unlearning with Retain-Only Proxies

**链接**: https://arxiv.org/abs/2612.03711
**作者**: Ran Chen, Xinyang Deng, Qianli Zhou, Wen Jiang, Yubo Huang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model unlearning aims to remove the influence of specific training data while preserving model utility, yet continued optimization can drive target preferences below the retain-only model's level, causing distributional overshoot. We propose Reference-Calibrated Unlearning, decoupling target-behavior estimation from training regulation. Specifically, LoRA Reference Construction (LRC) fine-tunes the base model on the retain set via LoRA to build a low-cost retain-only proxy reference model; Reference-Guided Early Stopping (RGES) selects checkpoints and stops training based on behavioral gaps between unlearning checkpoints and the reference model, while Reference-Guided Distillation (RGD) supervises updates directly with the reference model's output distributions. Preliminary experiments on TOFU and MUSE support our framework for reference construction and unlearning calibration.

---

### [6] CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation

**链接**: https://arxiv.org/abs/2612.03051
**作者**: Haoyu He, Fengqing Jiang, Radha Poovendran, Zhen Xiang
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downstream agent is more likely to select an attacker-specified target action at a prescribed trigger state, without accessing or modifying the agent's inputs, action proposer, or state evaluator. We address this challenge through contrastive manipulation (CONMAN) of the WM's training data. Rather than manipulating the next-state labels for the target action alone, CONMAN contrastively reshapes the predicted next states of both target and competing actions: target-action promotion assigns the target a

---

### [7] DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring

**链接**: https://arxiv.org/abs/2612.03206
**作者**: Hyunjun Jeon, Dongha Lim, Kunwoong Kim, Daewon Choi, Jinwoo Shin
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fundamentally fails to capture the complex logical dependencies, branching paths, error propagation, and tool interactions inherent in agentic reasoning. To address this, we introduce DAG of Grounds (DoG), a novel method for agent confidence estimation via post-hoc trajectory restructuring. By transforming linear trajectories into Directed Acyclic Graphs (DAGs), DoG explicitly maps the grounding of an agent's final answer to its intermediate reasoning steps and tool outputs. We evaluate DoG on three benchmarks (GAIA, GPQA, and HLE), which involve long-horizon reasoning and iterative tool use. DoG outperforms existing calibration methods designed for general LLM outputs, performs comparably to or better than methods

---

### [8] MoMa-MO: LLM -Guided Mobile Manipulation Among Movable Obstacles with Attribute-Grounded Obstacle Memory

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.36101&hl=zh-CN&sa=X&d=10347607828384478900&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv5JQxTrlry8G2KP88SvvxDD&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=5&folt=kw-top
**作者**: Q Song, W Bai - arXiv preprint arXiv:2611.36101, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> To address this challenge, we introduce a large language model ( LLM )-guided framework for Mobile Manipulation among Movable … By combining these records with current task and route context, the LLM plans navigation, obstacle pushing, and

---

### [9] MergePipe: A Budget-Aware Data Management System for Scalable LLM Merging

**链接**: https://arxiv.org/abs/2612.04074
**作者**: Yuanyi Wang, Guanghao Zhu, Yanggan Gu, Su Lu, Yifan Yang, Xijun Xiang 等 (10 人)
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) merging has become a key technique in modern LLM development pipelines, enabling the integration of multiple task- or domain-specific expert models without retraining. However, as the number of experts grows, existing merging implementations treat model parameters as unstructured files and execute merges in a stateless, one-shot manner, leading to excessive I/O, redundant parameter scans, and poor scalability. In this paper, we present MergePipe, a data management system for scalable LLM merging. MergePipe is the first system that treats LLM merging as a data management and execution problem, and introduces a catalog-driven abstraction over model parameters, merge plans, and execution lineage. At its core, MergePipe employs a cost-aware planner that explicitly models expert parameter I/O and enforces user-specified I/O budgets, followed by an execution engine that materializes complete merged checkpoints with replayable manifests. Our key insight is that whil

---

### [10] See to Believe: Aligning Multimodal Chain-of-Thought Reasoning with Visual Evidence

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/forum%3Fid%3D277zFbS8lU&hl=zh-CN&sa=X&d=8410101686209605280&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv6djKRGznabWTdk9MK8QLfq&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=3&folt=kw-top
**作者**: C Wen, Y Wang, Z Peng, Y Huang, Y Wang, X Yang… - The Fortieth Annual Conference …
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Existing methods either rely on a multimodal large language model ( MLLM ) to reason implicitly within hidden representations, or produce … The dataset is constructed by leveraging a strong MLLM to generate reasoning traces, followed by

---

### [11] MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.36732&hl=zh-CN&sa=X&d=4385076312078235548&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv771nXJ5z-H1zPX2Rn-CHAq&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=1&folt=kw-top
**作者**: S Nasiriboukani, S Atito, U Marikkar, I Farooq, J Wu… - arXiv preprint arXiv …, 2026
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Reinforcement learning (RL) with rewards from LLM judges is increasingly used to improve medical multimodal large language models (MLLMs), yet the reliability and reproducibility of these pipelines remain insufficiently examined. We identify four

---

### [12] Bridging the knowledge utilization gap in LLM -based professional health dialogue: Hierarchical knowledge compilation and adaptive knowledge deployment

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1532046426001553&hl=zh-CN&sa=X&d=17668043505997076535&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv7D3KrFAVqQY6-kwERIfbHC&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=9&folt=kw-top
**作者**: J Lin, L Huang, M Chen, X Xing, X Xu - Journal of Biomedical Informatics, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Methods: We propose a framework that combines hierarchical knowledge compilation with adaptive knowledge deployment for LLM -based … We evaluate the framework on the CBT Deliberate Practice (CBT-DP) task with multiple LLM

---

### [13] JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

**链接**: https://arxiv.org/abs/2612.04116
**作者**: Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the uniform supervision problem. To address it, we introduce JudgeJEPA, a framework that enables latent world models to learn from semantic judgments of their own predictions. A conditional flow-matching decoder generates diverse trajectory hypotheses from JEPA-predicted representations, which are rendered into interpretable visual outcomes for a multimodal large language model to assess their physical plausibility and task relevance. To transform these evaluative, potentially miscalibrated judgment

---

### [14] SarcasmReasoner: An LLM Post-Training Framework for Multimodal Sarcasm Reasoning

**链接**: https://arxiv.org/abs/2603.05275
**作者**: Zhu Li, Yongjian Chen, Huiyuan Lai, Xiyuan Gao, Shekhar Nayak, Matt Coler
**来源**: cs.MM cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [15] Capable Agents, Sticky Tools: Tool-Diffusion Experiments with LLM Agents Inspired by a South Korean Public-Sector AI Champion Program

**链接**: https://arxiv.org/abs/2612.02884
**作者**: Wooyoung Kim, Jui Park, Hosang Shin
**来源**: cs.CY cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Organizations train "AI champions" expecting their tools to spread across routine work, yet uptake stalls. We ask where spread stalls from tool creation to colleague execution, and what bounds such experiments. In AI-Champ-MAS -- an LLM simulation inspired by a South Korean public-sector AI champion program, with no real-program data or policy evaluation -- employees in three agencies and two external alumni handle verified tasks. Each agent chooses whether to work manually, write and test Python tools, publish to catalogues, message peers, or adopt peer code, unrewarded. Because agents already code as novices, training's skill gains lie outside the model. Across an exploratory study and two prespecified high-workload tests (the second giving alumni queues and adding a workshop, hub-leader role, and metadata exchanges without protected diffusion time or incentives), spread stalled upstream at building own-agency tools and direct handover, not refusal -- a hypothesis about human organiz

---

### [16] AutoCache: Agentic Search for LLM Prefix Cache Compression

**链接**: https://arxiv.org/abs/2612.03651
**作者**: Chi-Chih Chang, Chien-Yu Lin, Yahya Emara, Ziang Song, Zihao Lin, Xilai Dai 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Storing and reusing computed states allows LLM serving systems to avoid redundant prefill computation for shared prefixes, reducing time to first token. As context lengths and the number of reusable prefixes grow, however, limited cache capacity forces evictions and expensive recomputation, making storage efficiency critical. This challenge is further complicated by modern hybrid architectures that maintain recurrent and sliding-window states in addition to KV caches, requiring compression strategies that account for model architecture, workload characteristics, and reconstruction cost. We present AutoCache, an agent-driven framework that automatically discovers compression and reconstruction programs for prefix caches. Given a model, dataset, and accuracy target, AutoCache explores a large combinatorial space of compression techniques to compose effective cache-compression recipes, refine existing methods, and discover data- and model-architecture-specific compression opportunities. O

---

### [17] PG- LLM : Pattern-Guided LLM -Enhanced Heterogeneous Graph Learning for Malicious Account Detection on Ethereum

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0957417426042156&hl=zh-CN&sa=X&d=13410711785511882050&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv6l41h-p_RtYwQVbiykAYVc&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=1&folt=kw-top
**作者**: M Ye, D Han, M Tang, W Chen, X Feng - Expert Systems with Applications, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address these limitations, we propose PG- LLM , a novel pattern-guided LLM -enhanced heterogeneous graph learning framework for … Experimental results demonstrate that PG- LLM achieves competitive overall performance, with particularly strong

---

### [18] CUMath: A Benchmark for Evaluating LLM Step-by-Step Reasoning in Undergraduate Mathematics

**链接**: https://arxiv.org/abs/2612.02761
**作者**: Quyen Tran, Hieu Tran, Sutthirut Charoenphon, Brian T. Howard
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mathematical reasoning has been playing a crucial role in assessing the capabilities of Large Language Models (LLMs). Recent findings show that LLMs perform well in deriving the correct answers from inaccurate reasoning steps. This suggests that solution annotations in existing datasets are limited, while hinting at the overly simple or excessively difficult nature of these benchmarks. To address this, we introduce CUMath, a benchmark of 2,100 real problems from undergraduate courses with step-by-step solutions to enable evaluation of both final answers and intermediate reasoning. Moreover, current evaluations treat accuracy and reasoning separately, overlooking their joint role in problem-solving. We therefore evaluate 15 LLMs across various prompting strategies under a step-aware evaluation framework. Our results show that even advanced models often misuse symbolic methods and rely on shortcuts, leading to polished but flawed solutions. These findings highlight persistent inconsisten

---

### [19] StreamDLM: Streaming Video Understanding with Diffusion Large Language Model

**链接**: https://arxiv.org/abs/2611.38688
**作者**: Zifeng Wang, Jiangtao Wu, Junkun Chen, Jiacong Fang, Jingyi Liu, Haojie Zheng 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [20] LLM-Compiled Wiki versus RAG for Classroom Question Answering

**链接**: https://arxiv.org/abs/2612.02851
**作者**: Brian Wright
**来源**: cs.AI cs.ET
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are increasingly deployed as course-specific tutors, but their usefulness depends on grounding in vetted course materials that change during the semester. Our prior work built a multimodal retrieval-augmented generation, or RAG, system for a machine learning course, DS3001 Foundations of Machine Learning, and found that retrieval improved grounding but that fixed retrieval strategies were suboptimal, since performance depended on question specificity and context composition. That result motivates a different question: whether how a corpus is structured at ingest time matters more than how much is retrieved at query time. We compare two knowledge representations over the full DS3001 course and its companion online text, 81 documents and about 235k tokens: vector RAG, configured as in our prior study, and an LLM-compiled wiki, following Karpathy's proposal, whose linked concept pages cite their sources and are navigated at question time. Five conditions separate representation from 

---

### [21] Remember Me: Enhancing Long-term Character Persistence in LLM-Generated Stories using Knowledge Graphs

**链接**: https://arxiv.org/abs/2612.02922
**作者**: Alvin Tan, Jay Campanell, Richa Misra, Naina Panjwani, Jessica Fu, Rida Faraz 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite advances in the instruction-following capabilities of LLMs, long-form content generated by state-of-the-art models still lacks coherence and consistency. Previous work in Question Answering and factual text generation has leveraged knowledge graphs (KG)' representation capabilities, but there have been limited efforts to incorporate KGs in creative tasks. To improve LLMs' zero-shot performance in narrative generation, we propose a multi-agent story generation pipeline with knowledge graphs as long-term context storage to improve character and relationship consistency in long fiction. To this end, we designed and tested a pipeline that can generate long narratives chapter by chapter with LLM agents responsible for generation planning, knowledge graph extraction, and next chapter generation. We also created a comprehensive list of starting prompts to evaluate the pipeline's performance across genres. In order to evaluate the pipeline quantitatively, we devised a novel retention-b

---

### [22] RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval

**链接**: https://arxiv.org/abs/2612.03359
**作者**: Ziwei Guan, Shivani Modi, Buyun Zhang, Liang Luo, Zhengyu Zhang, Jingjing Zhang 等 (10 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement and turns them into a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, we post-train an LLM generator with on-policy rollouts scored by the frozen production encoder and serving-time candidate index, rewarding profiles that rank feedback targets ahead of hard-negative competitors. Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered

---

### [23] Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs

**链接**: https://arxiv.org/abs/2612.03034
**作者**: Xavier Thomas, Shraman Pramanick, Hoang Nguyen, Subhashini Venugopalan, Makarand Tapaswi, Deepti Ghadiyaram
**来源**: cs.CV
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Shown two videos with the same content but different temporal structure, Multimodal LLMs (MLLMs) struggle to tell them apart. Motivated by the Platonic Representation Hypothesis, we ask: is the temporal information captured by the vision encoder preserved throughout all layers of the language decoder? To this end, we measure the alignment between the visual representations from the MLLM's vision encoder and its language decoder and find that alignment is weak, especially in the LLM decoder's middle layers. Building on this, we test if increasing this alignment improves temporal reasoning, and propose ReGAIN, a self-supervised fine-tuning method that requires no architectural changes. Across six MLLMs, our method yields gains of up to +7.2% on the TimeBlind benchmark and an average gain of +4.4% across five benchmarks on Molmo2-4B. Notably, without using any labels, our method nearly doubles the gains of supervised fine-tuning on the same videos, and further improves on post-trained mod

---

### [24] Strassen-Winograd Matrix Multiplies and Apple Silicon: Two Fast Things That Go Fast Together

**链接**: https://arxiv.org/abs/2612.03052
**作者**: David G. Andersen
**来源**: cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Matrix multiplication accounts for 84--94% of prompt-processing (prefill) runtime in local large language model (LLM) serving on Apple Silicon. Unified-memory Apple M1--M4 systems are designed with a relatively balanced compute/memory bandwidth ratio that makes using Strassen-Winograd-style sub-cubic matrix multiplication algorithms worthwhile: These algorithms reduce total computation at the expense of extra memory traffic. DropKS is a lightweight wrapper around system GEMM libraries that speeds large (roughly 2,048 x 2,048 and larger) matrix multiplies. It combines an optimized Strassen-Winograd implementation with LLM-specific folding of dequantization into adjacent operators, and corrects an important source of numerical error to which SW algorithms are vulnerable at low precision by selectively peeling rows with large values (<bos> peeling). End to end in mlx-lm, DropKS reduces time-to-first token, or TTFT, in Llama-3 by 5.5--12.3%. On 4-bit and 8-bit quantized 8B (Llama-3) and 27

---

### [25] Revisiting the Adam-SGD Gap in LLM Pre-Training: The Role of Large Effective Learning Rates

**链接**: https://arxiv.org/abs/2605.17787
**作者**: Athanasios Glentis, Dawei Li, Chung-Yiu Yau, Mingyi Hong
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] Financial News and Next-Day Equity Returns: A Controlled Study of Text Representations, Automatic News Selection, and LLM Forecasts

**链接**: https://arxiv.org/abs/2612.03979
**作者**: Oleg Kharitonov and Aleksandr Algazinov
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We develop and evaluate an end-to-end pipeline for measuring the contribution of financial news to next-day equity forecasts. Using 86,048 article-stock observations for 43 US companies, we compare four text representations under a common chronological protocol. We also build an automatic news-selection system that combines two large language models (LLMs) with local classifiers, and compare direct LLM forecasts on the same 600 stock-days. Across the main classification grid, 16 of 32 text configurations outperform their matched models without text embeddings after multiple-testing correction. Shuffled-text tests, feature removal and repeated runs reveal three practical obstacles: scores depend strongly on the temporal split, fitted models may ignore their text inputs, and filtering gains reverse across runs with different model capacity. The study connects these findings to concrete evaluation checks for news-based forecasting: verify that models use content, compare against strong ba

---

### [27] Cadence: Regulating the Speculation Externality in LLM Serving

**链接**: https://arxiv.org/abs/2612.04294
**作者**: Swapnil Gandhi, Christos Kozyrakis
**来源**: cs.DC cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding (SD) speeds up LLM inference: a small model drafts several tokens, which the target model verifies in one pass. Speculating for mean throughput hides a cost: every request in a batch waits through the same decode step, so one request's draft tokens can lengthen the step for all, while only requests whose draft tokens are accepted are repaid. We call this shared cost the speculation externality: the step's latency beyond one autoregressive (AR) step, which generates one token per request. Acceptance varies across requests and over time, and requests with too few accepted draft tokens regress, running slower than under AR decoding. In one step with 112 requests, SGLang's default SD (SGL-SD) raises throughput 13% over AR decoding while 26% of requests regress. We introduce Cadence, a per-step controller that caps each request's delay, the time it loses compared with AR steps. Every step generates at least one token per request, so the most a step can add to any reques

---

### [28] How Selection Shapes Diversity in LLM Ecosystems

**链接**: https://arxiv.org/abs/2612.03445
**作者**: Maya Okawa
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are becoming actors within broader ecosystems where they compete for attention and use. In daily use, we choose LLMs, versions, and configurations (e.g., reasoning effort) depending on the task. In model-routing systems, an LLM that performs well on routed queries gains a larger share, while on AI character platforms, a persona that attracts more user engagement is deployed more often. Such selection is repeated across interactions, shaping the future deployment of LLMs and personas. Although such mechanisms are now common, how repeated selection shapes the distribution of LLM populations remains an open question. Does repeated selection drive the population toward concentration, and under what conditions can diversity be maintained? To answer this question, we propose an analytical framework that builds on evolutionary dynamics to study the evolution of trait distributions in an LLM population under repeated selection. With our framework, we identify three regimes: coexistence, s

---

### [29] Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models

**链接**: https://arxiv.org/abs/2612.03186
**作者**: Takumi Majima and Takayuki Nishio
**来源**: cs.RO cs.LG cs.NI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-Language-Action (VLA) models are too large to run continuously on a mobile robot, which makes split inference attractive: the robot keeps the vision encoder and offloads the large language model (LLM) and action head to an edge server. In this split, the vision tokens produced on the robot must be transmitted at every inference, and this traffic hinders split inference. This paper addresses this problem by selecting, before transmission, only the vision tokens relevant to the language instruction the robot already holds, without additional training of the policy. The instruction names the object to manipulate and the target location, so the vision tokens needed for action generation are mainly those of the corresponding regions. We therefore propose a relevance score defined as the cosine similarity between each vision token and the language tokens in the query/key projection space of the first LLM layer, where the LLM relates the instruction to the vision tokens. To reduce the 

---

### [30] Test-Time Calibration for Parallel Sampling in LLM Reasoning

**链接**: https://arxiv.org/abs/2510.15674
**作者**: Yung-Chen Tang, Pin-Yu Chen, Andrea Cavallaro
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [31] ChiProgramBench: Can LLM Agents Rebuild Efficient Circuits from Pin-Level Experiments?

**链接**: https://arxiv.org/abs/2611.31082
**作者**: Tianrun Gou, Qingyao Yang, Wendong Xu, Liang Chen, Kuan Li, Ngai Wong
**来源**: cs.AI cs.AR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] Trading Delay for Discounts: Joint Contract and Energy Management for AI Data Centers

**链接**: https://arxiv.org/abs/2612.02729
**作者**: Zijun Zhan, Yaxian Dong, Daniel Mawunyo Doe, Yuqing Hu, Shaohua Cao, and Zhu Han
**来源**: cs.GT cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Service discounts can incentivize large language model (LLM) users to give AI data centers more flexibility in how they execute workloads. This flexibility lets data centers lower energy costs, reduce peak power demand, and ease grid stress while meeting workload requirements. However, the current flat discount plan offers a 50% service discount for 24 hours of execution flexibility without accounting for users heterogeneous and private effective delay sensitivities. In this paper, we jointly design multiple maximum-deferral-discount contracts for different users effective delay sensitivities and optimize energy-aware LLM workload scheduling, so as to maximize AI data center profit and satisfy users private needs. To improve computational tractability, we analytically eliminate the discount variables and derive an equivalent cumulative scheduling formulation for LLM tasks. We then reformulate the joint optimization problem as a compact mixed-integer linear program and apply Benders dec

---

### [33] AutoCache: Agent-Designed Caching for Image and Video Generation

**链接**: https://arxiv.org/abs/2612.03856
**作者**: Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Diffusion sampling is expensive because it repeatedly evaluates a large backbone. Caching accelerates it by reusing computations across steps. Existing methods use hand-designed signals and decision rules to determine when reuse is appropriate. These choices require expertise to develop. We introduce AutoCache, a training-free framework that uses a large language model (LLM) search agent to automatically discover caching policies for image and video generation. Each policy extracts signals from the sampling state and decides whether to compute the full backbone or reuse its cached residual. AutoCache searches these policies through repeated proposal and evaluation. The selected policies run directly during sampling without additional LLM calls. Across Qwen-Image-2.1, FLUX3-Image-Klein-Base, and Wan2.1-T2V-1.3B, one selected policy per backbone achieves 1.99--3.14$\times$ speedups over uncached inference while improving reference fidelity over the evaluated caching baselines. Our code w

---

### [34] Exploratory Decoding: Navigating Continuous Behavioral Spaces for Diverse Open-Ended LLM Generation

**链接**: https://arxiv.org/abs/2612.03587
**作者**: Kaihua Tang, Ziqing Xia, Ruijie Rao, Jinggang Zhuo, Xindong Ding, Ling Fan 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) often generate homogeneous outputs for open-ended tasks, limiting their ability to support idea exploration. In this paper, we observe that simply increasing model scale fails to improve the diversity of LLM outputs, suggesting that creativity represents a distinct capability dimension beyond the traditional LLM scaling laws. Existing approaches either introduce unstructured randomness at the token level through high temperature or rely on discrete textual concept prompts sampled from the model itself, which fail to explore novel behaviors beyond the model's dominant generation modes. Therefore, we introduce Exploratory Decoding, a framework that improves diverse generation by exploring a continuous behavioral concept space rather than discrete prompt space. Our key idea is to distill the model's concept-conditioned behaviors into soft-prompt prototypes and synthesize novel behavioral directions through the corresponding vector space extrapolation. For prop

---

### [35] Beyond LoRA vs. Full Fine-Tuning: Gradient-Guided Optimizer Routing for LLM Adaptation

**链接**: https://arxiv.org/abs/2605.07111
**作者**: Haozhan Tang, Xiuqi Zhu, Xinyin Zhang, Boxun Li, Virginia Smith, Kevin Kuo
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [36] AMTFV: Agentic Mathematical Tool-Flow Verification for LLM Self-Correction

**链接**: https://arxiv.org/abs/2607.29549
**作者**: Rui Zou, Yutao Zhu, Mengqi Wei, Ji-Rong Wen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries

**链接**: https://arxiv.org/abs/2611.34612
**作者**: Lin Yao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [38] From Prompt to Variable: How Acceptance, Section, and Label Rules Shape LLM -Extracted Financial Disclosures

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.37293&hl=zh-CN&sa=X&d=14143204398910101609&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv6D4wtQkCL6UEyzkOSZiz69&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=3&folt=kw-top
**作者**: AO Gun - arXiv preprint arXiv:2611.37293, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM judges, not validated against human coders, find no detectable loss in strict validity among recovered or added records, but consistently lower validity for residual labels. I provide a dataset release checklist and show why reproducible LLM

---

### [39] Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents

**链接**: https://arxiv.org/abs/2611.40686
**作者**: Jungin Kim
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [40] LLM Benchmark Compression via Maximum Independent Set Prompt Selection on Proximity Graphs

**链接**: https://arxiv.org/abs/2606.01400
**作者**: Denica Kjorvezir, Marko Djukanovi\'c, Ana Gjorgjevikj, Gjorgjina Cenikj, Kiril Gashteovski, Tome Eftimov
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] Superlog Photon 1.0: Matching Frontier LLM Accuracy in Log Anomaly Detection at 65,000x Lower Latency on CPU

**链接**: https://arxiv.org/abs/2612.04258
**作者**: Arseniy Shishaev, Nicol\`o Magnante
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI-assisted development accelerates code churn, log templates and failure modes evolve too quickly for supervised anomaly detectors, which break down on unseen systems. 7B-8B LLM-based detectors transfer better but are too slow and expensive to run on GPUs over high-volume log streams, and existing cross-system methods rely on offline warm-up splits rather than adapting live. Meanwhile, LLM agents can now act as automated alert investigators that return triage feedback online, letting a fast CPU first-stage model catch novel faults from day one while keeping investigator calls low. We present Superlog Photon 1.0 (Photon), a CPU-first log anomaly detection model built for this two-stage triage loop on unseen systems with no offline warm-up. Photon pairs a compact 33.4M-parameter text encoder for zero-shot scoring with lightweight online adaptation from investigator feedback and simple window-level signals. Evaluated online from the first log line across 29.7 million log lines from fo

---

### [42] MoBack: End-to-End Video Background Replacement with Versatile Guidance

**链接**: https://arxiv.org/abs/2612.03507
**作者**: Dingbao Shao, Bojun Xiong, Shuai Huang, Jiawei Lu, Jun Liang, Ying Tai 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video background replacement is an important part of video post-processing and editing, and plays a crucial role in the film and animation industries. Most existing methods are designed around one type of guidance, such as textual instructions, background images, or a reference first frame, and their results often fall short of practical requirements. In this paper, we propose MoBack, a unified video background replacement model that accepts versatile guidance, including textual instructions, background images as well as reference frames, and generates the edited video in an end-to-end manner while preserving the foreground performance. Inspired by general video editing methods, we adopt a Multi-modal Large Language Model (MLLM) to understand the source video as well as versatile conditions and guide the generation process of text-to-video Diffusion Transformer (DiT). To improve the controllability of reference image guidance, we further add two learnable embeddings to the reference im

---

### [43] EvoMoSkill: Evolving a Mixture-of-Skills for LLM Agents

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.35621&hl=zh-CN&sa=X&d=5323695446665886956&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv6p_AZXA6AAb3DMvUFZyhqv&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=7&folt=kw-top
**作者**: K Feng, Y Tang, Q Zhang, K Ding, H Chen - arXiv preprint arXiv:2611.35621, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> language model ( LLM ) agents to … LLM -agent skill optimization using existing benchmarks. We did not recruit human participants or collect sensitive personal data. We are not aware of ethical concerns specific to this study beyond the general risks

---

### [44] EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents

**链接**: https://arxiv.org/abs/2612.02477
**作者**: Ni Zhang, Kuan Xu, Zhiguang Cao
**来源**: cs.NE cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown promise in designing heuristics for combinatorial optimization, but most existing approaches focus on modifying individual functions within relatively simple solvers, where substantial improvements are easier to achieve. Whether LLM agents can further improve state-of-the-art solvers refined by experts over many years remains an open question. To this end, we formulate solver improvement as an evolutionary search over complete solver implementations. We propose EpicCO, a multi-agent framework in which one lead and two scout islands explore diverse source-code modifications, with migration integrating improvements into the lead solver and paired statistical tests guiding reliable selection. We evaluate EpicCO on eight state-of-the-art solvers covering four classical combinatorial optimization problems (capacitated vehicle routing, job-shop scheduling, two-dimensional bin packing, and weighted vertex coloring) and four problems involving real-world

---

### [45] K-Bench: A Benchmark for LLM Unlearning in Agentic Deployments

**链接**: https://arxiv.org/abs/2609.12808
**作者**: Guangsheng Yu and Yanna Jiang and Qin Wang and Baihe Ma and Xu Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] Write, Return, Reserve: KV Memory for Multi-User CPU LLM Servers under a Memory Budget

**链接**: https://arxiv.org/abs/2612.02487
**作者**: Hariraam Kethisvarasuthan, Suresh Michael Peiris
**来源**: cs.OS cs.DC cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory limits how many requests a CPU language-model server can handle at once. llama.cpp commits its entire key-value (KV) cache before requests use it. Our kernel measurements identify start-up zero-filling and cache clearing as the cause. We adapt its multi-user server to commit pages on first write, return each finished request's pages to the kernel, and admit requests through an external proxy. The proxy reserves each request's maximum KV requirement, calculated from the model configuration, within a memory budget. In our tests, greedy output and perplexity match unmodified llama.cpp. For Qwen2.5-1.5B on identical requests with 16k context per slot and prompt caching disabled, unmodified llama.cpp uses 12.3 times as much peak memory. Across three sessions, we find no statistically detectable throughput difference (modified/unmodified ratio 0.996, 95% CI 0.92-1.08). Against unmodified llama.cpp running only the slots that fit and queueing other users, extra concurrency raises throu

---

### [47] Seen but Overruled: Why Multimodal LLM Judges Miss Visual Errors and What Repairs Them

**链接**: https://arxiv.org/abs/2612.03224
**作者**: Shuyang Hou, Xuan Qi, Ting Ye, Simon Shaolei Du
**来源**: cs.CV cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal LLM judges score model outputs and supply training rewards, yet they often reward fluent responses that contradict the image. Is such a judge blind to the contradiction, or does it see it and rule against it anyway? We answer in three steps. Measure: CrossExam, 5,713 quadruples, crosses two paired images with two responses, each true of exactly one image, so that a correct verdict must follow the image and a judge's scores split into visual evidence and a preference for one response; eleven open judges and four closed judges behind APIs each misjudge 37-84% of the quadruples, and in most of these the evidence has the right sign but a preference matches or outweighs it. Explain: in every open judge a linear read-out of the hidden state ranks the quadruples correctly more often than the judge's own verdict, by 6 to 41 points, and activation patching traces the image to the verdict: the claim tokens read it at mid-depth, ten attention heads carry it on, and late MLPs write it i

---

### [48] PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks

**链接**: https://arxiv.org/abs/2612.02938
**作者**: Masayuki Shimoda
**来源**: cs.LG cs.NI physics.optics
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose PolicyPolish, in which an LLM improves a trained reinforcement-learning RMSA policy by editing its weights, guided by a few simulation runs. On NSFNET and JPN48, it reduces the blocking probability of Graph Transformer policies by up to 43% without retraining.

---

### [49] Multi-Signal Internal-State Online Quality Monitoring for LLM Serving

**链接**: https://arxiv.org/abs/2612.03021
**作者**: Yibo Zhao, Nengneng Yu, Sixian Xiong, Yunze Zhao, Zaoxing Liu
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet serving engines replay CUDA graphs over continuously batched requests, leaving no clean way to reach activations: host hooks give up graph replay, in-graph probe kernels slow every decoding step, and data-collection layers copy fixed layers whether or not any monitor needs them. We present MISO (\emph{Multi-Signal Internal-State Online} monitoring), a system for LLM serving built on one idea: integrate monitoring per \emph{observation}, one request's activation at one layer and step, rather than per probe. Because probe demand is sparse and overlapping, MISO compiles all active monitors into a per-step capture plan, captures each planned observation once inside an unchanged CUDA graph, and shares it across monit

---

### [50] What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA

**链接**: https://arxiv.org/abs/2612.04322
**作者**: Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh, Jack Ji, Jithin Pradeep
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financial QA items whose reference answers can be verified by executing their calculations, together with constructed wrong answers. Five LLM judges score answer support and question determinacy. We find that what a judge sees can change the construct it measures. When the stated answer is visible, a question intended to measure whether the context determines a unique answer also discriminates correct from wrong answers; for the larger tested judges, its normalized wrong-answer discrimination reaches 94-99% of the support question's. Rewording the instruction reduces this effect little, whereas hiding the answer eliminates pairwise discrimination by construction while preserving substantial variation in determinacy scores. We then examine unanimous model-reference disagreements, which agreement-

---

### [51] Steering Vectors as a Training Signal in LLM Post-Training

**链接**: https://arxiv.org/abs/2610.40998
**作者**: Tiejin Chen, Maunil Vyas, Huaiyuan Yao, Hua Wei
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [52] Benchmarking Membership Privacy Risks in Preference-Based LLM Post-Training

**链接**: https://arxiv.org/abs/2612.02551
**作者**: Lorenzo Rossi, Kaif Shaikh, Franziska Boenisch, Adam Dziedzic
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern language models are commonly adapted after pretraining to follow instructions, align with user preferences, and improve deployment behavior. Such post-training often relies on preference data from users, annotators, or model interactions, which may contain sensitive prompts, private responses, proprietary tasks, or confidential judgments. Understanding the privacy implications of this data is therefore essential. Membership inference attacks (MIAs), which test whether a record was used for training, are the de facto standard for empirical privacy auditing in machine learning. However, preference-based post-training changes the unit of membership: a training record contains a prompt, a preferred response, and a dispreferred response, rather than a single input-output sequence. Audits that ignore this structure can under-report leakage. We therefore introduce a benchmark protocol that adapts strong reference-model MIAs to complete preference records. Our protocol asks whether memb

---

### [53] Towards Autonomous Mobile Testing with LLM-Guided Non-Invasive Interaction

**链接**: https://arxiv.org/abs/2612.02517
**作者**: Davi Freitas, Breno Miranda, Juliano Iyoda
**来源**: cs.SE cs.AI cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This work explores the use of Large Language Models (LLMs) as autonomous agents for mobile task execution through a non-invasive visual perception-based approach. To achieve this, we employ the RFNIT robotic framework, which is responsible for identifying graphical interface elements and executing interactions on the device, while the LLMs act as task-oriented decision-making agents. Unlike traditional approaches based on predefined scripts and internal application instrumentation, our proposal enables high-level tasks to be dynamically translated into actions over real graphical interfaces. To investigate the potential of this approach, we defined a benchmark composed of 30 mobile tasks with different complexity levels and evaluated multiple LLMs in real interaction scenarios. Initial results indicate that LLMs show promising capabilities for goal-oriented mobile automation, being able to perform navigation, contextual adaptation, and iterative interaction with graphical interfaces. A

---

### [54] InferScale: GPU-Native KV Injection for Personalized LLM Serving

**链接**: https://arxiv.org/abs/2607.27090
**作者**: Peter Li and Prashant Pandey
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs

**链接**: https://arxiv.org/abs/2612.03065
**作者**: Zechao Chen, Sijie Wang, Zheng Bian, Xiang Li, Runping Chen, Dabiao Huang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce a task construction method for evaluating coding agents on full-lifecycle LLM infrastructure engineering. Each task fixes the model workload, required computation, state transitions, and performance objectives while leaving implementation choices open. Using this method, we construct AscendInfraBench: 24 tasks on Ascend NPUs across Pre-Training, Reinforcement Learning (RL) Training, and Serving, spanning 4 engineering scopes---Implementation Optimization, Joint Optimization, Model Adaptation, and Open Build. We evaluate 9 agents in 216 runs under a 2-hour development budget per task, analyzing correctness and performance improvement. Our study yields 3 findings: (1) Agents can already optimize supplied implementations, integrate new models, and independently build complete infrastructure, yet these scopes test distinct engineering capabilities---agents show different strengths in correct delivery and speedup across Pre-Training, RL Training, and Serving. (2) Development tr

---

### [56] WildTrace: Evaluating Training Data Detection in Realistic Large-Scale LLM Post-Training

**链接**: https://arxiv.org/abs/2610.16152
**作者**: Hengxiang Zhang, Junxian Liu, Hongxin Wei
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [57] DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale

**链接**: https://arxiv.org/abs/2612.04162
**作者**: Sam Mady, Mohak Bhardwaj, Asif Rana, Nicholas Blauch, Jessica Yin, Jayjun Lee 等 (10 人)
**来源**: cs.RO cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training a single high-frequency motor control policy that captures many skills with reinforcement learning (RL) increasingly requires many GPUs working together. Yet today's pipelines run simulation, data storage, and policy optimization as one tightly coupled job, making training at this scale both fragile and rigid: a single failed GPU or process brings down the entire job; every environment must be designed and tuned in advance; curricula are fixed before training starts; and correcting an environment error means restarting the entire job from its last checkpoint. We present DexScale, a framework that turns RL training from a fixed job into a persistent, live-editable process directed by researchers and large language model (LLM) agents. DexScale splits training into separate components (simulators that produce training data, a shared GPU buffer that stores it, and learners that update the policy) so that any of them can be updated, replaced, or scaled without stopping the job. Eac

---

### [58] Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation

**链接**: https://arxiv.org/abs/2612.03187
**作者**: Pengpeng Qiao, Hao Du, Bo Yan, Yang Cao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personalizing large language models (LLMs) requires adapting them to the tasks, domains, and preferences of different users and institutions. Federated learning enables collaborative adaptation without pooling local training data, but a shared solution may not meet these different requirements. This survey examines how collaborative knowledge is incorporated into client-specific adaptations. We first review parameter-based fine-tuning under homogeneous and heterogeneous model settings, then extend the analysis to non-parametric agent adaptation through prompts, memory, and skills. Across these routes, we compare what is shared, what remains local, and how local information guides the use of collaborative knowledge. We distinguish transfer compatibility from personalization benefits, examining how shared knowledge is made useful within each client's model and execution environment. We also discuss datasets, evaluation settings, and baselines for assessing collaboration and personalizati

---

### [59] LLM-Assisted Exploration of Equally Good Concept Bottleneck Models

**链接**: https://arxiv.org/abs/2612.03059
**作者**: Haosen Shi, Sichao Li, Sai Ma, Chudi Zhong
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Interpretability is essential for high-stakes scenarios as it allows users to verify models' decision making process. Concept bottleneck models (CBMs) provide such interpretability by making predictions from intermediate, human-understandable concepts. Recent methods use large language models (LLMs) to automatically construct concept vocabularies and build CBMs with scalability and transparency. However, they typically produce a single model through a deterministic pipeline, overlooking the diversity and complementary information available within large concept spaces. In this work, we introduce PluralCBM, a diversity-regularized joint-training framework for discovering semantically distinct yet comparably accurate CBMs within LLM-generated concept spaces. We evaluate the coverage and validity of the resulting concept spaces across two text classification tasks. Empirically, our method exhibits more semantically distinct decision-making rationales than existing baselines across four pra

---

### [60] Is Decentralized LLM Agent RL Robust to Heterogeneity? An Asymmetric Tale

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3DSsF2kYJfYC&hl=zh-CN&sa=X&d=3093415400064304576&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv4mh1dlaB3fKEC6nludnlJW&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=8&folt=kw-top
**作者**: C Chen, K Zhu, Z Chen, Z Zhou, S Diao, Y Lu 等 (9 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Training AI agents powered by Large Language Models (LLMs) requires large volumes of user data. Privacy concerns limit *centralized* collection, and an individual user may have insufficient data. We explore **FedAgent (Federated Agent

---

### [61] ReviewGuard: Aligning LLM-Assisted Peer Review with Long-Term Scientific Impact

**链接**: https://arxiv.org/abs/2606.24892
**作者**: Abdur Rasool, Xiaohui Huang, Yanqing Hu, Linyi Yang
**来源**: cs.DL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Learn Less, Evolve More: Data Selection for Self-Improving LLM Agents

**链接**: https://arxiv.org/abs/2604.26170
**作者**: Ting-Wei Li, Sirui Chen, Jiaru Zou, Yingbing Huang, Tianxin Wei, Jingrui He 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] Knowing when to continue: Step-boundary continuation estimation for LLM quality control

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0031320326023848&hl=zh-CN&sa=X&d=3679309179158462844&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv6cW5rUbfei78pbQAaBY48x&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=4&folt=kw-top
**作者**: Y Liu, J Tang, X Li, Q Yang, Z Li, J Liu 等 (8 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Long-form reasoning improves performance on complex tasks but makes inference-time control harder: intermediate errors can stay hidden while generation continues to consume compute. We introduce the Continuation Outcome Reliability Estimator (CORE)

---

### [64] Sequential Stopping Rules for LLM Reasoning

**链接**: https://arxiv.org/abs/2612.04034
**作者**: Terence D. Agbeyegbe, Toneukarin G. Agbeyegbe
**来源**: stat.ME cs.CL cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context reasoning in large language models (LLMs) is sequential evidence accumulation: each added sample, token, or step contributes information, and when computation is costly, deciding when to stop is a statistical problem. Existing heuristics (fixed budgets, confidence thresholds, entropy-based early exit) lack formal guarantees. We develop a framework grounded in classical sequential analysis, testing whether accumulated evidence has positive drift, with Type I error controlled at any data-dependent stopping time via Ville's inequality. We study two test supermartingales: a Beta-mixture e-process, with an $O(\sqrt{n \log n})$ boundary, and a Robbins-stitched betting e-process, attaining the law-of-the-iterated-logarithm rate $O(\sqrt{n \log \log n})$. Both give exact finite-sample control; the latter is rate-optimal (not constant-optimal), the lower bound imported from Wald (1945), Farrell (1964), and Lai (1976). We instantiate two settings: self-consistency certification (an 

---

### [65] Stabilizing off-policy LLM optimization with prefix importance ratio

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3DmN7OOSKVlg&hl=zh-CN&sa=X&d=10217971663353525675&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv6IICNtMyFq07s8dbom6SbM&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=0&folt=kw-top
**作者**: S Lei, Z Cheng, D Tao, BD BandAI - Advances in Neural Information Processing …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> , we revisit LLM policy optimization under off-policy conditions and show that the exact correction for the prefix-marginal policy gradient is the cumulative prefix importance ratio. Token-level weighting does not explicitly correct for this prefix

---

### [66] LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2612.03355
**作者**: Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and speedups, these gains are difficult to interpret, primarily because the evaluations lack consistent reference baselines, unified cost accounting, and causal attribution of message content. In this study, we introduce \textbf{LatentCommBench}, an evaluation benchmark with targeted mechanism analyses that compares seven representative training-free and learned latent communication methods. Experiments are conducted in two distinct settings: \textbf{shared-input collaboration} and \textbf{private-evidence transfer}. Specifically, we report task performance together with end-to-end latency and communication payload, thereby placing accuracy and efficiency under a unified accounting. Under these controlled comparisons,

---

### [67] Calibration Is Not Control: Intervention Value for LLM -Agent Oversight

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3DqeqOwa6tud&hl=zh-CN&sa=X&d=7779357549988058274&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv5JvSaN3FBNoDIPeCUXhNYQ&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=2&folt=kw-top
**作者**: C Zhang, Z Wan, X Yu, J Wu, Q Wen, P Zhou 等 (8 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Runtime oversight often intervenes when an LLM agent’s calibrated failure score crosses a threshold. Yet states with the same failure risk can differ in whether intervention helps. Strictly increasing recalibration preserves the threshold policy

---

### [68] Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface

**链接**: https://arxiv.org/abs/2612.04309
**作者**: Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon, Alaena Jayden Flores, Mark Tehranipoor, Farimah Farahmandi
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These studies generally bind each malicious prompt to a fixed attack surface. In this paper, we systematically study how the attack surface affects success by delivering the same attack through different surfaces of an agent. We further study whether a chat LLM is vulnerable to such agentic-style multi-surface attacks when provided with a synthetic agentic context payload. Finally, we study what happens when an agent or LLM is attacked through multiple surfaces simultaneously. We evaluate nine common agent attack surfaces across five large language models and four existing benchmarks. Our extensive experiments show that routing the same malicious prompts through a more vulnerable surface can increase the attack success r

---

### [69] From Dependency to Compositionality: A Neurosymbolic Lifting of LLM Outputs via Combinatory Categorial Grammar

**链接**: https://arxiv.org/abs/2607.18961
**作者**: Remo Pareschi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] CoEvo-Mem: Co-Evolving Retrieval Policy and Memory Bank for LLM Agents

**链接**: https://arxiv.org/abs/2608.01739
**作者**: Bowen Ye, Yongchao Xu, Zhijian Li, Xiang Yin, Junkai Ma and Wenzhao Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls

**链接**: https://arxiv.org/abs/2612.03312
**作者**: Sanghyeok Park, Hyekyo Jeong, Seungchan Baek, Kanghoun Lee, Eunchan Hwang, Namkug Kim
**来源**: eess.IV cs.CV cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Free-text radiology reports offer cheap supervision for imaging models, and LLMs make extraction easy to scale. We retrospectively audit whether stronger or more elaborate report labelers improve image models in the RSNA 2026 Knee Abnormality Detection challenge (4,407 knee MRI studies, 12 findings, 58 image-adjudicated studies [GT58], no test reports), plus prospective prompt-ablation, teacher-control and multi-fold replications. Because GT58 is small, reused and participates in V4 validation epoch selection, and records span three pipelines (DINOv2, RadImageNet, CoAtNet) without an unseen holdout, we report bounded evidence rather than a general law. First, six GT-blind LLM configurations reached 82.2% to 83.8% accuracy (binary macro AUC 0.800 to 0.825) on GT58, with 92/696 cells (13.2%) wrong for all six; local 4-bit Qwen3.8-27B matched proprietary models, and verifier/agentic wrappers did not cut errors (McNemar p > 0.6). Semantic-status logs and a three-arm prompt ablation (DeepSe

---

### [72] Molecular Strings for LLM Reasoning: Unit-Query Alignment and Representational Locality as Design Principles

**链接**: https://arxiv.org/abs/2611.40429
**作者**: Gunwook Nam, Gaeun Sun, Yousung Jung
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] Learning to Probe LLM-Generated Controllers Online with Conformally Regularized Data Sampling

**链接**: https://arxiv.org/abs/2611.40112
**作者**: Sihang Wei and Melkior Ornik and Hiroyasu Tsukamoto
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection

**链接**: https://arxiv.org/abs/2612.04010
**作者**: Henri Fr\"ohlich, Marinus Holitschke, Matej-David Minar, Paula Wimmer, Tibah Hussein
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Detecting harmful content in social media is crucial for maintaining safe online spaces but remains challenging due to the nuanced nature of abusive language. This paper describes our submission to the GermEval 2026 Shared Task on Harmful Content Detection in Social Media, addressing all four subtasks. We explore and compare three approaches: classical machine learning classifiers, the modern transformer-based model ModernGBERT-134M, and a large language model approach using Qwen2.5-14B in a few-shot prompting setup. Additionally, we evaluate an ensemble utilizing a majority vote of all three methods. Our results show that the fine-tuned ModernGBERT appears to consistently perform better than the other standalone approaches, achieving the highest macro f1 scores in C2A ($0.8436$), DBO ($0.5975$) and DEF ($0.7467$). While the few-shot large language model (LLM) approach lags behind, the majority vote ensemble successfully improves robustness on the most challenging subtask, Violence Det

---

### [75] Neuro-Symbolic Verification and Refinement for LLM-Based Optimisation Modelling

**链接**: https://arxiv.org/abs/2612.02965
**作者**: Pivithuru Thejan Amarasinghe, Su Nguyen, Yuan Sun, Damminda Alahakoon
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Optimisation supports decision-making across diverse domains, yet translating real-world problems into mathematical models remains expertise-intensive. Large language models (LLMs) offer opportunities to automate this process, but verifying model correctness remains challenging. Manually verifying an entire mathematical model requires significant optimisation expertise, while automated verification often relies on ground-truth models or optimal objective values, which are typically unavailable for real-world problems. Here we propose a neuro-symbolic framework for verifying and refining LLM-generated mathematical models. Problem-specific requirements are extracted as simple textual rules that a human can easily verify, and then transformed into symbolic rules. Each symbolic rule is then checked against the mathematical model using a satisfiability solver. When a rule is violated, the solver identifies the semantic inconsistency and returns a counterexample, which guides the LLM in refi

---

### [76] AutoRankCS: Automatic Ranking of Clustering Systems through LLM Judges

**链接**: https://arxiv.org/abs/2612.04124
**作者**: Monica Leone, Alberto Gasparin, Sebastian Steindl, Laura Aina, Nikos Voskarides
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating text clustering typically requires gold labels, which are expensive to obtain at scale. We present AutoRankCS, a reference-free framework that decomposes clustering quality as two prompt-based judgement tasks: precision (are a cluster's items mutually coherent?) and recall (were equivalent items wrongly split apart?). Together, these reveal whether a system over-merges unrelated items or over-splits coherent ones, with item-level judgements that illustrate each failure. Given competing clustering systems over the same corpus, AutoRankCS samples a small subset of items, obtains binary LLM judgements on each axis, and ranks systems by the fraction of items judged error-free. This reference-free ranking reproduces the gold B3 metric ordering at Kendall tau=0.76 for precision and tau=0.57 for recall across six dataset families (where tau=0 indicates no association and tau=1 perfect agreement). Importantly, judging roughly 5-10% of a corpus already suffices to preserve the full s

---

### [77] Uncertainty-Aware Semantic Decoding for LLM-Based Sequential Recommendation

**链接**: https://arxiv.org/abs/2508.07210
**作者**: Chenke Yin, Li Fan, Jia Wang, Dongxiao Hu, Haichao Zhang, Chong Zhang 等 (7 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models have been widely applied to sequential recommendation tasks, yet during inference, they continue to rely on decoding strategies developed for natural language processing. This creates a mismatch between text-generation objectives and recommendation next item selection objectives. This paper addresses this limitation by proposing an Uncertainty-aware Semantic Decoding (USD) framework that combines logit-based clustering with adaptive scoring to improve next-item predictions. Our approach clusters items with similar logit vectors into semantic equivalence groups, then redistributes probability mass within these clusters and computes entropy across them to control item scoring and sampling temperature during recommendation inference. Experiments on Amazon Product datasets (six domains) gains of 18.5\% in HR@3, 11.9\% in NDCG@3, and 10.8\% in MRR@3 compared to state-of-the-art baselines. Hyperparameter analysis confirms the optimal parameters among various settings, a

---

### [78] When Multi- LLM Agreement Misses Shared Errors: Evidence from Debt Covenants in 10-K Filings

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.37296&hl=zh-CN&sa=X&d=934457059114391384&ei=nD0Ra4C2EpWuieoPhtTi4QQ&scisig=AIL1Nv5rCZH91ZJxAD7G1LKaJ4V1&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=6&folt=kw-top
**作者**: AO Gun - arXiv preprint arXiv:2611.37296, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To what degree does the convergence of two different LLMs on the same output signal accuracy? Multi- LLM consensus is widely used to automate data annotation and extraction tasks. This usually rests on the silent assumption that the models are

---

### [79] VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses

**链接**: https://arxiv.org/abs/2612.03227
**作者**: Ming Zhang, Changhao Jiang, Yifei Cao, Yujiong Shen, Shunhua Zhao, Yuhui Wang 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Value benchmarks measure outputs but rarely connect them to pretraining evidence. We introduce VALIGN, a framework that estimates question-conditioned corpus stance through full-corpus lexical counting, reservoir sampling, stance judgment, and multilingual pooling. Pairing six BLOOM checkpoints with ROOTS, we show that measured corpus stance predicts model response distributions beyond question text, raising cross-fitted $R^2$ from 0.389 to 0.619, and beyond a consensus prior elicited from three LLMs, adding $\Delta R^2=0.079$ over both. The pooled corpus-response correlation also rises from 0.602 to 0.688 with scale. A controlled Pythia-410M intervention yields a 2.378 log-odds matched difference-in-differences, and reverse balancers flip as predicted. Human, cross-provider, and question-rewrite audits preserve the association. Crossed corpora, however, predict nearly as well as matched corpora, and the two corpora already agree at 0.742, so this pair cannot test source specificity. C

---

### [80] Multimodal AI Detection In Two Words

**链接**: https://arxiv.org/abs/2612.02621
**作者**: Daniel Fein, Arpita Singhal, Maneesh Agrawala, Maty Bohacek
**来源**: cs.AI
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI-generated text, images, audio, and video are now ubiquitous and difficult for humans to reliably identify, making automated detection a practical necessity. Existing detectors are, however, largely unimodal and their predictions are not faithfully explainable. We propose a unified method that addresses both of these issues by extending neologism learning from steering of text generation to multimodal classification. We add two tokens $\lt\mathtt{REAL}\gt$ and $\lt\mathtt{AIGEN}\gt$, to the vocabulary of an otherwise-frozen multimodal LLM (MLLM) and train only their embedding rows (less than 0.001% of the backbone), making the model's next-token distribution encode the real vs. AI-generated prediction. Because all modalities exist in a shared input embedding space, the same token pair may apply across text, image, audio, and video without the need for modality-specific heads. We show that configurations trained on only some of these modalities do, in fact, transfer to held-out modali

---

### [81] Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue

**链接**: https://arxiv.org/abs/2612.02814
**作者**: Fatemeh Fardno, Vishesh Prasad, Arindam Banerjee
**来源**: cs.CL cs.AI cs.LG cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> RLHF-trained language models are typically optimized during training for the quality of individual responses and deployed with fixed parameters, without explicitly optimizing for how each response shapes subsequent user behavior. Yet dialogue is inherently sequential: a response that appears preferable in isolation, such as a confident answer to an ambiguous request, may lead to a worse conversational outcome than a seemingly less helpful response, such as a clarifying question. We propose imagined-conversation planning, an inference-time method that couples a preference oracle, an LLM-based user simulator, and a conversation-level value function. For each candidate response, the model imagines how the conversation would unfold over $H$ assistant-user exchanges, evaluates the resulting trajectories using turn-level preference rewards, a terminal conversation score, or their combination, and selects the candidate with the highest estimated objective, inspired by the principles of model 

---

### [82] Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls

**链接**: https://arxiv.org/abs/2612.03586
**作者**: Ridwan Amure and Precious Sanni
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. Model Context Protocol (MCP) authorization does not prevent this, because it decides at token issuance which tools a client may call and never sees the task the user asked for. We bind each call to that task. A trusted issuer signs a per-task passport listing the permitted tools and resources; SemFW, an MCP proxy, rejects any call outside the passport, asks a local model, the inspector, whether the remaining calls serve the task, and sends flagged high-risk calls to an authenticated human. On a fixed corpus, the passport checks stopped every tested scope and resource escalation, and the inspector cut attack success on in-scope misuse from 100% to at most 4.2% while passing 85.3-88.2% of benign calls. Two prior defenses were either too strict or too permissive. In multi-step sessions from the AgentDojo benchmark, the Gemma inspector's false alarms fell from 32.4% to 6.9% once the p

---

### [83] RACE: Rule-evolving Agentic Context Engineering

**链接**: https://arxiv.org/abs/2612.03366
**作者**: Zihao Chen, Xiangyue Zhao, Peilin Zhao
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external prompts or playbooks based on past executions. However, existing methods often either rewrite monolithic playbooks, which risks eroding domain knowledge, or accumulate new guidance in an append-only manner, which inflates context length and dilutes relevant guidance. We introduce \textsc{RACE} (Rule-evolving Agentic Context Engineering), a framework that reconceptualizes playbook maintenance as rule-level evolutionary optimization: each rule is treated as an individual with empirically estimated utility, and the playbook evolves through principled variation, evaluation, and selection. Concretely, tree-structured rollouts expose contrastive behavioral evidence across execution branches for extracting reusable rul

---

### [84] EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents

**链接**: https://arxiv.org/abs/2612.02770
**作者**: Pierre-Luc Bacon, Vincent Taboga, Jean-Maxime Larouche
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic discovery systems choose experiments and revise hypotheses, making it difficult to tell whether a claim was tested on evidence that influenced its formulation. While e-processes allow sequential testing, optional stopping, replication, and online claims, their guarantees require each test and error level to be fixed before its outcome is revealed, an order not enforced in agent workflows. We introduce EvidenceTree, an auditable confirmation harness based on e-values that supplies this control through typed Model Context Protocol (MCP) tools: the LLM may explore freely, but credentials and held-out outcomes stay behind a host-side provider interface until a claim is registered. Its compiler, a deterministic schema-checked routine, lowers typed claim, provider, and host-policy records into versioned intermediate representations and rejects incompatible plans. The ledger service then binds the plan to a resource and error level, retains every result, and replays its history exactl

---

### [85] Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable

**链接**: https://arxiv.org/abs/2612.03395
**作者**: Pranav Dhiran, Venkatesan Nadimuthu, Vedant Maheshwari, Raviteja Bommireddy, Mitanshu Khandal, Archy Das 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agricultural decisions such as variety selection, fertilizer dosing, and scheme eligibility directly affect farmers' yields and livelihoods. Farmers increasingly turn to LLM-based assistants for these high-stakes decisions. However, these systems are stochastic, prone to hallucinations, and provide no claim-level provenance for their outputs. Retrieval augmentation grounds answers in documents but does not enforce structured constraints on eligibility, location, or source validity. We present India-Agri-KG, a nationwide knowledge-graph construction system based on the Navigate, Don't Generate paradigm. Ontology-guided LLM agents navigate heterogeneous government portals, APIs, and PDFs and propose candidate triples. A deterministic verification layer then checks each candidate for source registration, schema conformance, referential integrity, location anchoring, and provenance before permitting graph mutation. Applying the system across 784 Indian districts, the resulting graph contai

---

### [86] Agent Workflows: Architecture, Frameworks, and Optimization

**链接**: https://arxiv.org/abs/2612.03811
**作者**: Yuyang Cheng, Yijin Wang, Changwei Peng, Jindong Li, Chenwei Xu, Shang Sun 等 (10 人)
**来源**: cs.MA
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration, and runtime coordination. The survey compares the documented capabilities of 32 frameworks and platforms against 30 criteria. The analysis links application requirements to workflow design, framework selection, and evaluation. Optimization methods are examined in terms of their objectives, targets, applicability, and costs. The synthesis identifies open challenges and future research directions in long-horizon reliability, scalable multi-agent collaboration, and execution across system boundaries.

---

### [87] Jev Digital Twin: Accurate, Cheap Twins of Individuals for Millions, via Theory of Mind Learned from Choices

**链接**: https://arxiv.org/abs/2612.03130
**作者**: Wanghao Ye, Sihan Chen, Bowei Tian, Yiting Wang, Shwai He, Guoheng Sun 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Market and financial researchers, policymakers and platforms need digital twins that know each person, say how sure they are and run affordably for millions. Prompted LLM twins vary too little across people and are often poorly calibrated: on held-out purchases, a released GPT-4.1 twin reaches 85% of human retest agreement, below 86% when ignoring the person. Bayesian observers infer preferences well but need hand-built models and per-person fitting. To make individual choice prediction accurate, calibrated and affordable at scale, we introduce Jev Digital Twin, a 4B model that learns individual theory of mind from choices with one shared adapter. A profile and past choices yield calibrated choice probabilities; new people need a few lines of text, no training. It achieves state-of-the-art individual choice prediction: on 397 held-out people it reaches 92% of human retest agreement and tells people apart better than the Bayesian observer in a preregistered test. In development, it lead

---

### [88] ImpliCue: A Benchmark for Implicit Personal Attribute Inference from Conversational Cues

**链接**: https://arxiv.org/abs/2612.04019
**作者**: Chaerin Lee, Sohee Park, Minseo Park, Wonho Lee, Seunghee Ryu, Daeseon Choi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based assistants can infer personal attributes from indirect conversational cues, even when users do not explicitly disclose them. Evaluating this privacy risk requires distinguishing correct predictions from those supported by conversational evidence. We introduce ImpliCue, a controlled benchmark for implicit personal attribute inference comprising 1,036 synthetic conversations across three conversational settings, grounded in 700 synthetic profiles covering 18 general and sensitive attributes. Each conversation-speaker-attribute instance links profile ground truth (GT) with annotated inferable values, evidence spans, and evidence levels (STRONG, WEAK, and NO\_EVIDENCE), enabling evaluation of both value accuracy and evidential support. We evaluate six reasoning-oriented LLMs and one non-reasoning baseline under Target-aware and Target-free inference settings. On 2,235 STRONG and WEAK instances, the highest Target-aware strict value accuracy is 26.1%. Under Target-free inference, 

---

### [89] ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems

**链接**: https://arxiv.org/abs/2612.02952
**作者**: Jan Stiefel, Arthur Alleaume, Jonathan Allen, Qi Wu, Brendan Tidd, Jiajun Liu
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. When controlling a physical robot that works alongside people, however, they are slow to react and hard to extend: a capable model needs seconds per decision, so a robot told to stop keeps walking until the model finishes its turn, and every new behavior still requires new code or training data. We present ReSOAR, a transferable framework that makes agentic robots responsive and adaptive. It reaches the robot only through a tool interface, so it is not tied to particular hardware, and it keeps the LLM out of the control loop wherever possible. A planner self-organizes each task once, at run time, as a semi-formal task graph: steps in natural language, joined by formal rules for when each starts and stops, with priorities and signals. While it runs, background reflexes driven by a fast decision model and an operating-system-style interrupt hierarchy ha

---

### [90] What Survives Preregistered Testing in Multi-Agent Handoffs?

**链接**: https://arxiv.org/abs/2612.04274
**作者**: Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested which handoff designs keep such requirements in seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no LLM judge. We varied whether subagents see the full request or a brief, whether they return summaries or structured records, and whether the merger rereads the request. No interface effect held up across task sets. Rereading at merge helped Qwen3-8B on the original tasks (+5.6 points, Holm p = 0.028) but not on fresh tasks (+2.4, p = 0.44). Visibility and handoff-form effects varied across three task sets (I^2 = 86% and 87%). Two early effects came from the instrument: empty summaries and an orchestrator that answered instead of delegating. A replication on five new models,

---

### [91] Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?

**链接**: https://arxiv.org/abs/2612.04093
**作者**: Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, Xiuying Chen
**来源**: cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Domain-specific models often make repeated prediction errors on certain inputs -- mistakes that are hard to fix when data and technical support are limited. Can large language models (LLMs) repair these models by editing their weights directly? To test this, we introduce Bench-DoReMi, a benchmark of 65 faulty models across seven domains and three modalities. By varying tool access and information disclosure, we check whether LLM edits can fix targeted errors without hurting performance on other inputs. Across seven leading open and closed LLMs, only the strongest closed models succeed in most trials, especially when they can use code to analyze weights and run the target model. When the fault is known and the model can be run, LLMs succeed in 62% of trials. However, when given only the weights, they often miss errors that lack obvious outliers, and success drops sharply to 4%. Overall, while LLMs can repair some models with enough context and tools, reliable repair under tight resource

---

### [92] ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments

**链接**: https://arxiv.org/abs/2612.02599
**作者**: Nicol\'as Ugrinovic, Xiaoxuan Ma, Takaaki Shiratori, Kris Kitani
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reconstructing an outdoor driving scene requires assembling partially observed buildings, vehicles, and street objects into a coherent 3D world. We propose ARC3D, in which an LLM agent reconstructs such scenes from multi-view video and LiDAR as scene models that are complete, with geometry extending beyond the visible surfaces, and decomposable into separate object instances. Our key contribution is an agentic harness (i.e. a controller) that runs an LLM agent in a build-audit-fix loop, using a toolkit of predefined tools and a parametric scene representation, in which each object is described by a specification: a short list of values that determine its shape and placement. To build the scene, the agent measures each object with these tools (e.g. a vehicle's height from LiDAR) and writes the values into its specification, which a deterministic builder converts into a separate mesh. Because each mesh is generated in full from these values rather than fitted to the visible surfaces, it 

---

### [93] Prediction Can Benefit Understanding: Visual Prediction as Complementary Supervision for Video LLMs

**链接**: https://arxiv.org/abs/2612.02876
**作者**: Haoyu Wang, Xiannan Li, Liuyang Bian, Zitong Zheng, Ruiyang Huang, Fan Wang 等 (9 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning to predict visual content that is not observed is a powerful source of self-supervision, yielding strong video representations. Video large language models (video LLMs), however, are trained almost entirely with language supervision; in the standard recipe, the video serves only as input and is never itself predicted. Prior work has unified visual generation and understanding in single models, yet whether such a visual prediction objective benefits understanding has not been systematically reported. In this work, we systematically investigate how visual prediction and understanding interact within a video LLM, asking whether visual prediction improves understanding. During model training, we remove a segment from a video and train the model to predict the visual features of that segment from the rest of the video and a description of the segment. A counterpart trained on the same data with language supervision alone serves as the control. At all three scales, from 0.8B to 4B, 

---

### [94] From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents

**链接**: https://arxiv.org/abs/2612.02980
**作者**: Jinqian Zhang, Haojun Xia, Shujiang Wu, Chen Li, Jingkun Yue, and Bibo Tu
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI coding agents now choose infrastructure libraries, APIs, and deployment backends while they generate code. An agent can answer a vendor-neutral programming request with a provider-specific recurring-cost commitment before organizational review. Current coding-agent evaluation scores functional correctness, security bugs, and policy refusal, and leaves this procurement-neutrality property unchecked. We call the protected property procurement integrity and formalize Implicit Systemic Denial-of-Wallet (ISDOW) across both passive prior drift and active tool-metadata manipulation. We design ISDOW-Bench (30 cloud-infrastructure tasks across 6 categories) and evaluate 8 LLM coding agents across 4 prompt variants and 2 temperatures (8,091 analyzable responses). All eight models exhibit non-zero neutral commercial exposure (task-equalized PPR 0.190-0.253), with AWS leading across models including Azure-affiliated GPT variants. Prompt constraints reduce exposure unevenly across models, and ne

---

### [95] Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge

**链接**: https://arxiv.org/abs/2612.03541
**作者**: Jiajun Zhu, Kai Zhang, Meikai Bao, Ye Liu, Yalong He, Renyu Zhu 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term conversational agents require memory systems that continuously acquire and maintain user-specific knowledge from unstructured dialogue histories. Existing LLM memory solutions often rely on flat text storage or coarse summaries, which suffer from redundancy and weak factual grounding, making it difficult to reason over evolving information in long-term interactions. To address this issue, we propose \textit{Schema-Mem}, a structured and evolving memory framework inspired by Schema Theory in cognitive psychology, which represents conversational knowledge as fact-level schema units. Schema-Mem incrementally builds a connected memory graph by extracting key facts from each dialogue turn, linking related historical units through hybrid lexical-semantic search, and refining memory via LLM-based verification to resolve conflicts and incorporate new details. For response generation, it performs multi-source retrieval to provide grounded evidence for reliable answers. Extensive exper

---

### [96] SHEMA: Learning to Listen with Temporal-Depth Prefixes for Frozen SpeechLLMs

**链接**: https://arxiv.org/abs/2612.03229
**作者**: Yunsu Kim, Eunil Park
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing SpeechLLM adaptation methods primarily focus on improving language model reasoning, while largely overlooking how incoming speech is represented during streaming. We propose SHEMA, a listening-centric framework that steers intermediate speech representations through temporal-depth-conditioned prefixes. A lightweight prefix generator is trained solely with downstream response supervision, keeping both the speech encoder and LLM decoder frozen. Across two SpeechLLM backbones and three tasks, SHEMA consistently outperforms parameter-matched encoder LoRA, while achieving competitive performance with LLM-side LoRA in several settings. Representation analyses reveal multidimensional perturbations that remain distinguishable through the frozen LLM decoder. Inference-time interventions further confirm their functional importance, highlighting the effectiveness of steering how SpeechLLMs listen rather than modifying how they reason.

---

### [97] ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?

**链接**: https://arxiv.org/abs/2612.03381
**作者**: Suping Sun, Yelin Chen, Fanjin Zhang, Shu Zhao, Jie Tang, Juanzi Li
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result validity under resource constraints. We introduce ReproBoundary, a benchmark of 47 paper-reproduction tasks from seven AI conferences, constructed through a human-LLM-assisted pipeline that fixes execution requirements, resource budgets, and evaluation protocols. We verify required stages from execution traces and independently recompute metrics from submitted outputs using frozen evaluators. Our evaluation covers execution success, performance gap, runtime, token usage, and safety, complemented by a pilot-informed taxonomy for diagnosing failures across workflow stages. Across 423 long-horizon runs spanning nine model-agent configurations and five base models, only 23.9% meet our execution success criteria, with execution emerging as the primary bottleneck and safety violations confirmed in 16.9% of assessable ru

---

### [98] AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship

**链接**: https://arxiv.org/abs/2612.03028
**作者**: Minghan Wang, Ye Bai, Kirsty Sim, Philip Rawson-Harris, Yasmeen George, Iain Abbott
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Review of positive blood cultures for treatment advice and antimicrobial stewardship (AMS) requires clinicians to combine microbiology findings with longitudinal patient records and clinical guidance. Existing clinical LLM applications often address individual questions rather than the complete review workflow. We present AMSAgent, an end-to-end framework that adapts heterogeneous clinical data and supports blood-culture review through either task-level LLM Reasoning or tool-using Agentic Reasoning. Both modes follow a shared 24-task specification and produce a structured Clinical Review Report. A clinician-facing interface allows reviewers to inspect patient evidence and Clinical Knowledge citations, record task-level clinical assessments, and examine execution diagnostics. We evaluate AMSAgent on 100 retrospective cases: 50 from MIMIC-IV and 50 from Alfred data. Both modes achieved high patient-evidence factuality and task completeness. In a preliminary clinician assessment of the Al

---

### [99] Answer-Only Accuracy Measures the Wrong Construct: An Anti-Guessing Verification-Gap Protocol for Trustworthy Olympiad-Math Evaluation

**链接**: https://arxiv.org/abs/2612.02543
**作者**: Santiago Rivadeneira Quintero, Denys Pushkin, Emmanuel Abbe
**来源**: cs.AI cs.CL cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Answer-only accuracy is the default protocol for LLM math evaluation, but on olympiad problems it measures the wrong construct: a model can produce the correct final answer without any valid derivation, so answer-match scores reasoning it never performed. We make this measurement failure explicit through the per-problem verification gap (answer-only accuracy minus graded solution correctness) and introduce a simple, low-cost multi-stage filtering pipeline that, applied to any candidate pool of olympiad-style problems, removes problems susceptible to answer-only guessing and retains only those for which it is hard to guess the answer without completing the full proof. Applying our pipeline to 4,000 NuminaMath-1.5 olympiad problems across two disjoint runs (1,000 and 3,000 candidates), we create Numina-HARD-guess, a benchmark of N=881 problems. We adopt the relative verification gap as the headline metric: the per-problem answer-only accuracy minus solution-correctness accuracy (the mean

---

### [100] ChartAlign: Decoder-Free Visual Adaptation for Pictorial Chart Understanding in Large MLLMs

**链接**: https://arxiv.org/abs/2612.03124
**作者**: Jing Xu, Lutao Yan, Zhihao Shuai, Yiyun Chen, Weikai Yang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite significant advances in Multimodal Large Language Models (MLLMs) for standard chart understanding, existing models experience substantial performance degradation when presented with semantically equivalent variants of the standard chart, such as standard charts without numerical data labels or pictorial charts with complex visual elements. This suggests that existing MLLMs rely heavily on textual cues and standard shapes, motivating adaptation of their visual representations. To address this issue, we first introduce ChartPairs, a novel dataset consisting of pairs of standard charts and their visually diverse yet semantically equivalent variants. Leveraging this dataset, we propose ChartAlign, a lightweight instance-level alignment method that adapts the vision tower and projector without loading or fine-tuning the LLM backbone. Unlike QA-supervised fine-tuning, ChartAlign requires only paired images. It aligns spatial features between equivalent standard and pictorial charts, 

---

### [101] LIM-Fuse: Automatic Lexical Hate Speech Detection through Anchor Identification and Multi-Source Fusion

**链接**: https://arxiv.org/abs/2612.02832
**作者**: Breno M. M. U. Cavalcanti, Camila B. Vieira, George D. C. Cavalcanti, Rafael M. O. Cruz
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Lexical hate speech detection requires identifying offensive target terms and combining complementary semantic signals, such as dictionary and LLM-generated definitions, to assess contextual toxicity. Existing methods, however, depend on manually annotated anchors and small generative models. We extend this framework through: (i) a Lexicon Identification Module (LIM) that extracts target terms directly from raw text; (ii) context-aware definitions generated by stronger LLMs; (iii) a comparison of fusion strategies, including concatenation, Stacking, and Cross-Attention; and (iv) an analysis of evaluation protocols. Replacing annotated anchors with LIM predictions preserves or improves classification performance, while stronger LLM definitions provide a stable complementary signal, especially with automatically predicted anchors. Multi-source models outperform the best single-source configuration across all encoders and protocols, with Stacking achieving the strongest generalization per

---

### [102] Remembering What Matters: Balanced Memory for Ultra-Long Streaming Videos

**链接**: https://arxiv.org/abs/2612.02863
**作者**: Shehreen Azad, Mo Zhou, Shan Lu, Wei Wang, Noranart Vesdapunt, Sowndarya Sundar 等 (8 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal Large Language Models (MLLMs) for streaming videos compress an unbounded stream of past frames into a fixed-size memory to stay within a limited LLM context budget. However, existing methods often produce unbalanced memory representations: heuristic writes induce a {recency bias} that coarsens older content, while attention-based writes concentrate on a few dominant events; both losing distant evidence as streams grow longer. Thus, we reformulate streaming memory compression as a balanced temporal coverage problem and propose StreamBalance, whose fixed-size memory is fully learnable and trained end-to-end through two mechanisms. A state-aware, entropy-regularized optimal transport formulation that routes tokens to their best-fit memory slots under a capacity constraint that keeps utilization even on write, and adaptive decay-rate-aware retention mechanism in which each slot learn its own persistence: fast slots merging recurring redundancy, and slow slots preserving rare eve

---

### [103] Inverse VFX: Recovering Executable Effect Trees from Text and Video

**链接**: https://arxiv.org/abs/2612.03822
**作者**: Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film remain challenging. Video generators output pixels that cannot be edited, and large language models (LLMs) that write engine code face a vast interface in which errors often pass silently. To make effect generation executable and learnable, we cast it as an inverse problem: given a text description and, optionally, frames sampled from a reference video, recover an effect tree, a closed-vocabulary program that a deterministic executor compiles into a native effect in Unreal Engine, Unity, or Godot. Because the tree is a supervised target, a render-in-the-loop data engine can recombine a small set of tutorial effects into a large corpus of paired trees, videos, and descriptions, on which we fine-tune an open LLM to write trees under a grammar constraint. We further introduce VFX-Bench, a benchmark that judges only the rendered video against per-prompt 

---

### [104] Generative Curriculum Learning

**链接**: https://arxiv.org/abs/2612.04319
**作者**: Animesh Jha, Karthik Mohan, Haakon Mongstad, Maximilian B\"other, Ties Robroek, Ari S. Morcos 等 (9 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Curriculum learning, training on data in a defined order rather than at random, has been frustratingly inconsistent for LLM pretraining despite its intuitive appeal, success in reinforcement learning, and ubiquity in human and animal learning environments. We start by implementing representative curriculum methods to confirm the inconsistency. We find, for example, that a method that helps by 6 percentage points (pp) on one corpus hurts by the same amount on another, and only uniform sampling is robust to the choice of corpus. This leads us to identify a shortcoming of existing curriculum methods: they take the corpus as given and impose an order over it. We argue that this puts the cart before the horse. An arbitrary corpus that was never designed to be progressive may not contain the material a model needs at each stage or the signals required to create a curriculum. We sidestep this problem by turning to synthetic data, which allows us to write the curriculum directly into the data.

---

### [105] Critical Sequence Length: A Note on How Document Structure Bounds Gradient-Noise Reduction

**链接**: https://arxiv.org/abs/2612.03183
**作者**: Sunny Guha
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM pre-training commonly treats every token in a training sequence as an independent sample of the gradient. Under this assumption, gradient noise scales as 1/(BS) for batch size B and sequence length S, so B is halved whenever S is doubled. We show that this rule breaks down beyond a certain length, and that the point where it breaks down can be measured. Guided by a simple model of how gradient noise arises in next-token training, we split the noise into two parts: a per-token term that averages away as 1/S, and a floor, caused by correlations between tokens of the same document, that does not. The two meet at a critical sequence length S*. Below it, longer sequences reduce gradient noise; above it, they add context but barely reduce the noise. We test this picture on GPT models from 125M to 1B parameters, trained on short web documents (FineWeb-Edu) and on whole books (Project Gutenberg), and find that it fits well, with informative exceptions on books and on artificially chopped d

---

### [106] Search-Based Context Engineering for AI Agents: Optimizing Token Usage and Task Performance

**链接**: https://arxiv.org/abs/2612.02484
**作者**: Alina Geiger, Lukas Twist, Giusy Annunziata, Ruizhen Gu, Franz Rothlauf, Dominik Sobania
**来源**: cs.NE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents rely on tools to retrieve the information needed to solve complex tasks. However, every retrieved token enlarges the context, increasing cost and energy consumption. Context engineering addresses this trade-off, yet its design space is too large to explore manually, and existing search-based approaches optimize only isolated aspects of an agent rather than its entire context. To fill this gap, we approach context engineering as a multi-objective search problem and use NSGA-II with accuracy and token usage as objectives to simultaneously optimize an agent's system prompt, its tool-call budget, and the parameters controlling how much content its tools return. We evaluate our approach with two open-weight LLMs on fact verification and question-answering benchmarks against the baseline configuration. On fact verification, NSGA-II finds configurations that reduce token usage by 8%-27% without any significant loss in accuracy. On question answering, token usage is reduced by

---

### [107] Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement

**链接**: https://arxiv.org/abs/2612.03233
**作者**: Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Articulating a static 3D Gaussian Splatting (3DGS) asset enables controllable interaction with visual reconstructions, supporting interactive digital twins and virtual environments. LLM agents offer a promising route by combining semantic priors of object functionality with programmatic execution. However, plausible reasoning can yield structurally inconsistent edits, and repeated trial and error does not automatically become reusable construction expertise. Skills can turn successful repairs into reusable expertise, but their transferability across objects must be validated. Effective skill selection also requires considering the current structural state and expected recovery benefit. We introduce ARISE-GS (Articulation via Replay-based policy Improvement and Skill Evolution for Gaussian Splatting), skill-evolving agents that transform static Gaussian assets into Parameterized 3DGS of a Part-Joint-Motion Gaussian representation. Evaluator-Guided Gaussian Parameterization combines a Na

---

### [108] Language as a First-Class Citizen in Multimodal Representation Learning

**链接**: https://arxiv.org/abs/2612.02712
**作者**: Yipeng Sun, Andreas Maier
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) have become the default framework for connecting perception to language, yet perception remains tied to the language model it was trained with. Most systems, from adapter-based models to natively multimodal ones, still train their encoders jointly with one specific LLM, forcing retraining whenever a new language backbone arrives and breaking down for data-scarce modalities. Projecting frozen off-the-shelf encoders into unseen LLMs also falls short, because semantic and modality-specific information remain entangled. We study how to train perceptual encoders that arbitrary unseen LLMs can read directly, without compressing perception into words; we call the resulting representations Language-Native. To our knowledge, this is the first framework to optimize the language-shared variance fraction $\eta$ during training rather than diagnose it afterward. By orthogonally splitting each feature into a language-shared subspace and a private complement, 

---

### [109] MATSIM-AGENTS: A Scalable Agentic AI Framework for Atomistic Materials Investigation

**链接**: https://arxiv.org/abs/2612.03341
**作者**: Massimiliano Lupo Pasini, Zekun Chen, Anubhav Jain
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present MATSIM-AGENTS, an open-source agentic AI framework for atomistic materials investigation on leadership-class HPC systems. The framework integrates LLM, MLIP, and first-principles simulations to automate scientific hypothesis generation, numerical investigation, evidence assessment, and adaptive exploration. We illustrate the framework performance across six representative material systems through evaluations of scientific reasoning, evidence-based decisions, iterative structural exploration, and computational scalability. MATSIM-AGENTS advances scalability through distributed HPC execution, portability across heterogeneous computing environments, deployment flexibility through locally hosted or remotely accessed LLMs, and backend flexibility through interchangeable simulation methods. Together, these capabilities will enable scalable, evidence-driven atomistic materials investigations by integrating scientific reasoning, numerical simulations, and adaptive computational deci

---

### [110] PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval

**链接**: https://arxiv.org/abs/2612.03618
**作者**: Kun Wang, Yongkang Wong, Zongyao Li, Satoshi Yamazaki, Jianquan Liu, Mohan Kankanhalli
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query. While recent multimodal large language models (MLLMs) generate intermediate reasoning steps prior to answering, their training objectives primarily reward the final predicted moment, leaving the reasoning indirectly supervised, hard to control, and weakly coupled to the prediction. To supervise it directly, we turn to learning using privileged information (LUPI), which suggests an ideal teacher: the world model behind the video, which knows why each answer is right and how it would change. In practice, however, real videos rarely support this ideal, as their events are neither precisely observable nor controllable at will. We therefore propose Privileged-Information Learning Over Textual Simulation (PILOT), which trains MLLMs on simulated textual videos rendered from LLM-generated event timelines. Each timeline provides two forms of supervision: (1) knowled

---

### [111] Axolotl: Generation of Area Forecast Discussions From AI Weather Models

**链接**: https://arxiv.org/abs/2612.03043
**作者**: Aristeidis Panos, John Bronskill, Rupert Menneer, Cristiana Diaconu, Aliaksandra Shysheya, Katherine Collins 等 (10 人)
**来源**: cs.LG cs.CE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI weather models produce increasingly high-dimensional forecasts spanning many variables, atmospheric levels, locations, and lead times. For downstream use, these numerical forecasts often need to be interpreted and transformed into concise, application-relevant information such as area forecast discussions (AFDs). Large language models (LLMs) provide a natural mechanism for this transformation, but require an effective means to connect to the rich forecast state produced by the weather model. We introduce Axolotl, a parameter-efficient framework that connects an AI weather model to an LLM through the weather model's internal latent state. Latent forecast embeddings for the region of interest are projected into the LLM's input embedding space and processed alongside the text prompt. Both model backbones remain frozen, with only lightweight projection and adaptation parameters learned. We compare this latent interface with alternatives based on text summaries of selected variables and 

---

### [112] SelectIAD: An Expert-Inspired Agent for Task-Adaptive Model Selection in Industrial Anomaly Detection

**链接**: https://arxiv.org/abs/2612.03071
**作者**: Tanglong Feng, Yuling Huang, Pengfei Wang, Jiahao Dong, Jiayi Lyu, Chengbin Hou 等 (8 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The most effective detectors for industrial anomaly detection (IAD) often vary heavily based on the specific task. Unlike models that rely on known results to recommend algorithms, large language models (LLMs) offer new opportunities for generating and evaluating detection strategies. However, current LLM-based IAD agents are not yet able to efficiently and adaptively identify the optimal candidate algorithms for these tasks. To better use existing detectors, we propose SelectIAD, an agent-based framework designed for task-adaptive detector selection. This framework is expert-inspired and leverages a domain-specific algorithm knowledge base to compile a pool of detectors with complementary capabilities, while excluding methods that do not align with task requirements. It uses historical performance and conditional selection experience to prioritize candidates without testing every detector on the target task. SelectIAD then runs the selected detector and independently evaluates its pre

---

### [113] Generating Assignments for Domain-Specific Programming Languages with Retrieval-Augmented Generation

**链接**: https://arxiv.org/abs/2612.02668
**作者**: Rahad Arman Nabid, Jeni Sorathiya, Stephen MacNeil
**来源**: cs.IR cs.AI cs.HC cs.PL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can help instructors quickly draft programming assignments, but it can be challenging to ensure that these assignments are fully aligned with course goals, course-specific software, and programming patterns. This is especially true when instructors use pedagogical libraries or teaspoon languages. We investigate the use of retrieval-augmented generation (RAG) to generate assignments based on BRIDGES, a research toolkit and API designed to support the visualization of data structures. Results show that RAG reduces both the iterations needed to produce functional assignments and the hallucination rate, although some hallucinations persist. These preliminary results suggest that RAG may help streamline assignment creation for libraries and languages that are not well represented in LLM training data.

---

### [114] Efficient multimodal foundation models for industrial inspection via hierarchical dynamic mixture-of-experts routing

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0950705126021787&hl=zh-CN&sa=X&d=5505813795501797997&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv47PNPXmHtND_dqyWitJAw8&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=5&folt=kw-top
**作者**: J Qu, J Liu, M Chen, J Wang, ES Chng - Knowledge-Based Systems, 2026
**匹配关键词**: Foundation Models, MLLM
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> This paper presents MrE, a mixture-of-routing-experts framework that renders the computational depth and width of an MLLM input-dependent. MrE employs a two-tier routing scheme: a question-conditioned layer router determines whether each

---

### [115] UniMap-Verify: One-Class Map-Image Consistency Verification with MLLM -Guided Semantic Hard Negatives

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.37133&hl=zh-CN&sa=X&d=14458088647621808602&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv7KY5JYFma2glpEsu4czNXH&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=0&folt=kw-top
**作者**: B Yang, L Mou, Y Yan, Q Li - arXiv preprint arXiv:2611.37133, 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Model ( MLLM )-guided semantic hard negative mining. Specifically, we use structured semantic descriptors generated by an MLLM to … 47k triplets of aerial images, maps, and corresponding MLLM -generated semantic descriptions spanning

---

### [116] MAB-Sparse: Accelerating MLLM Prefill via Modality-Aware Balanced N:M Activation Sparsity

**链接**: https://arxiv.org/abs/2612.03406
**作者**: Yaoxin Yang, Peng Ye, Maosen Zhao, Chenyu Huang, Xudong Tan, Jia Hao 等 (7 人)
**来源**: cs.AI cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) process many visual and text tokens during prefill, making decoder linear layers a major inference bottleneck. N:M activation sparsity can reduce this cost, but existing methods overlook multimodal activation characteristics. Our work presents the first systematic study of N:M activation sparsity for MLLM prefill and identifies two key challenges: visual and text tokens rely on different important channels, and important channels compete for a fixed retention budget within local groups. To this end, we propose MAB-Sparse, a Modality-Aware Balanced N:M Activation Sparsity framework. First, Modality-aware Channel Reordering (MCR) combines modality-specific activation statistics with weight sensitivity to distribute important channels across local groups at three activation sites. Second, Head-aware Balanced Grouping (HBG) exploits head-level importance to construct stratified cross-head groups at shared within-head dimensions. Third, a fused CUDA 

---

### [117] GeoPlanEdit: MLLM -Planned Multi-Keyframe 3D Gaussian Editing via Geometry-Aware Propagation

**链接**: https://scholar.google.com/scholar_url?url=https://diglib.eg.org/bitstreams/b8ec475b-b5dc-460a-95fc-99689e2f9a43/download&hl=zh-CN&sa=X&d=8813185509090901559&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv5A8Xcc4L13W4UTa5oY5pU2&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=2&folt=kw-top
**作者**: B Feng
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> , an MLLM -planned multi-keyframe framework for controllable 3D Gaussian editing. Given a source 3DGS and an instruction, an MLLM … To address these limitations, we propose GeoPlanEdit, an MLLM -planned multi-keyframe framework

---

### [118] Words to Masks: Pixel Grounding by Reading Out Pretrained MLLM Representations

**链接**: https://arxiv.org/abs/2612.02971
**作者**: Yejie Guo, Haobo Yuan, Haotao Wang, Chung-Chi Tsai, Lee Hsin-Ying, Ming-Hsuan Yang
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pixel-level grounding enables multimodal large language models (MLLMs) to translate visual understanding into precise interactions for AI assistants and embodied agents. However, existing methods rely on costly specialist segmenters or segmentation-specific adaptations, increasing computation and risking degradation of general vision-language capabilities. Our key insight is that pretrained multimodal representations already contain substantial segmentation-relevant information, and the main challenge is accessing it effectively. We introduce Words to Masks (W2M), a lightweight interface where native visual features retrieve target cues from contextualized text states via spatially adaptive cross-attention, without external segmenters, dedicated SEG embeddings, or attention modifications. Remarkably, training only the decoder with a frozen MLLM achieves 70\% cIoU on referring segmentation, rising to 80\% with full adaptation. Controlled experiments confirm that text-state guidance outp

---

### [119] Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons

**链接**: https://arxiv.org/abs/2611.39456
**作者**: Pengfei Wei, Sirui Chen, Kei Yiu Kong, Liang Xu, Benfeng Wang, Chao Huang
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [120] Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding

**链接**: https://arxiv.org/abs/2612.04349
**作者**: Woojeong Jin, Ho-Deok Jang, Inwoong Lee, Taeoh Kim, Dongyoon Wee, Minho Shim 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Understanding motion and evolving spatial relationships in 3D remains challenging for multimodal large language models (MLLMs). 3D trajectories provide explicit motion evidence for such 4D understanding, but from whose motion and which perspective should MLLMs see? Our controlled study shows that providing world coordinate trajectories yields only limited gains in 4D question answering (QA). Expressing the same motion from the perspective aligned with the question, however, substantially improves the performance. This finding motivates Quartet4D, a framework that constructs and learns to use question-aligned relative trajectories for 4D QA. Its grounding module identifies the target and required perspective for trajectory construction, while Trajectory-QA MLLM uses the resulting motion evidence to answer questions. Experiments on DSI-Bench and VLM4D demonstrate consistent improvements over geometry-enhanced models. These gains show that expressing motion directly from the question's pe

---

### [121] RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.36109&hl=zh-CN&sa=X&d=17777376810802882542&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv5ZOoYL-wZirdahPW4C_ooP&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=7&folt=kw-top
**作者**: A Hamdi, C Hinojosa - arXiv preprint arXiv:2611.36109, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> We present RadContour, a training-free pipeline that turns a frozen MLLM into a text-prompted 3D segmenter of CT, MRI, and PET … We present RadContour (Figure 1), a training-free pipeline that turns a frozen MLLM into a text-prompted 3D

---

### [122] Enabling Precise Event Detection Without Domain-Specific Model Training: A Case Study of Soccer Game Videos

**链接**: https://scholar.google.com/scholar_url?url=https://www-di.inf.puc-rio.br/~casanova/Publications/Papers/2026-Papers/2026-CENTERIS-VTT.pdf&hl=zh-CN&sa=X&d=14599678639967788307&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv5m9G5ViivDCmpi64rjTerG&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=9&folt=kw-top
**作者**: R Riosa, MA Casanovaa
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Using pre-filtering heuristics, these approaches decouple long, monolithic video streams into discrete segments to mitigate severe MLLM … optimization to free substantial context-window capacity, allowing the MLLM to dedicate its primary

---

### [123] Grasp Any Region v2: Generalist Multimodal Region Experts at Scale

**链接**: https://arxiv.org/abs/2612.03255
**作者**: Yuhao Wang, Haobo Yuan, Haochen Wang, Yueyi Sun, Yunhai Tong, Lu Qi 等 (9 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) describe whole images well but remain unreliable about specific regions, especially in cluttered scenes or across interacting objects. Our conference work, Grasp Any Region (GAR), enables region-level captioning and reasoning via RoI-aligned feature replay. However, its training data contains noisy captions, while the model requires custom vision modules and suffers from catastrophic forgetting of general skills. In this paper, we address these limitations in two steps. First, we present GAR-v2, a dedicated expert for mask-based region understanding. We train it on a 2M regional dataset built by filtering mislabeled or out-of-mask captions and expanding multi-region reasoning data. Then, to avoid custom vision modules and catastrophic forgetting, we distill GAR-v2 into an original general-purpose MLLM, GAR-Lite, via privileged dual-teacher on-policy distillation. GAR-Lite generates responses from boxes and optional crops alone. Frozen GAR-v2 sup

---

### [124] Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchgate.net/profile/Rohith-Peddi-3/publication/418467933_Dreaming_in_Distribution_Understanding_the_Out-of-Distribution_Capabilities_of_Video_Generation_Models/links/6b0a5279c468bc47a79b7a4e/Dreaming-in-Distribution-Understanding-the-Out-of-Distribution-Capabilities-of-Video-Generation-Models.pdf&hl=zh-CN&sa=X&d=4761484180348593804&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv5AVVGxrdiXEf-MqLRAs-P9&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=6&folt=kw-top
**作者**: R Peddi, S Shanmugam, L Pallapothula, A Shrivastava…
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Conversely, we find that temporally aligned hierarchical MLLM semantic guidance serves as the primary lever for generating unintentional… (c) Future Work: Although our selected base agentic MLLM judge has shown some alignment with

---

### [125] MapSelect: Mapping Preservation and Adapter Selection for Continual Multimodal Instruction Tuning

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.35519&hl=zh-CN&sa=X&d=11945641125935201855&ei=nD0Ra5SdIKG16rQPtKSk-QI&scisig=AIL1Nv5sTi_itxlm_sLN5q0LOrHe&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=8&folt=kw-top
**作者**: Q Feng, X Du, Z Chen, C Zhang, P Zhang, H Qian - arXiv preprint arXiv:2611.35519 等 (7 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> through controlled interventions on UCIT and MLLM -DCL. As illustrated in the left panels of Figure 2, restoring a historical projector while … We adapt a pretrained MLLM with task-wise LoRA adapters in the visual projector and language model

---

### [126] HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation

**链接**: https://arxiv.org/abs/2612.02732
**作者**: Yifan Li, Zheda Mai, Yu Kong
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficient audio-visual perception is essential for real-time multimodal understanding in resource-constrained applications. To this end, audio-visual adaptation offers a lightweight solution, yet they typically learn cross-modal interactions separately for each task. Meanwhile, multimodal large language models (MLLMs) offer rich priors but are costly to deploy. We propose Heterogeneous Audio-Visual Spatial-Temporal distillation (HAViST), which distills a frozen MLLM's spatial-temporal and semantic knowledge into lightweight adapters and LoRA on frozen unimodal encoders. Direct distillation is difficult because teacher and student tokens differ in context and granularity. We place one bottleneck adapter per encoder stage to model cross-modal spatial interactions and temporal dependencies. Learnable resamplers reconcile token granularity, while spatial, temporal, and fusion losses align token features, inter-segment relations, and joint clip representations. After distillation, the same 

---

### [127] An Empirical Comparison of Pretraining Objectives for EEG Foundation Models

**链接**: https://arxiv.org/abs/2612.04233
**作者**: Jiansheng Niu, Maurice Abou Jaoude, Aravind Ravi, Taha Morshedzadeh, Nicolas Florez Torres, David Marcel Baum 等 (7 人)
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretraining objectives are a central design choice for EEG foundation models, yet their effects are difficult to isolate because existing models also differ in data, architecture, and evaluation. We compare masked autoencoding (MAE), autoregressive prediction (AR), and subject-level contrastive learning (SLCL) using a shared tokenizer and backbone pretrained on 50,894 hours of consumer EEG, and evaluate them on eight downstream tasks. The objective shapes both downstream strengths and their distribution across layers. MAE learns the most broadly useful representations, with performance peaking at intermediate layers. AR and SLCL specialize in temporal prediction and subject-specific information, respectively. However, specialization can reduce downstream usefulness: SLCL falls below an untrained network on two tasks. To investigate these differences, we remove linear associations with six classical EEG feature families at every layer. Each task uses a different combination of classical

---

### [128] Global Response Normalization in a Convolutional Transformer Network for Cross-Session Motor Imagery EEG

**链接**: https://arxiv.org/abs/2611.39636
**作者**: Chi-Sheng Chen and Yun-Wen Chen
**来源**: q-bio.NC cs.AI
**匹配关键词**: EEG, Motor Imagery
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [129] Promises & Perils of EEG Foundation Models: On the Role of Pretraining

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.37346&hl=zh-CN&sa=X&d=3938349796992826623&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv5vdvOpTojpGCbunwrIEwMr&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=4&folt=kw-top
**作者**: T Maye-Lasserre, VT Nguyen, N Simidjievski - arXiv preprint arXiv:2611.37346, 2026
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: Google Scholar

**摘要**:

> masked EEG signal may require some properties of a recording without requiring all the structure relevant to its labels. Consequently, success at masked prediction need not imply equally useful representations for every EEG … In this paper, we

---

### [130] Strong EEG Decoding without EEG-Specific Pretraining: A Simple Reversible Interface for Vision Backbones

**链接**: https://arxiv.org/abs/2612.03068
**作者**: Zi Liang, Haibo He, Peng Hu, Lian Li, Yisu Dong, Zebang Cheng 等 (9 人)
**来源**: cs.LG cs.CV eess.SP
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG foundation models have shown strong transfer performance, but the added value of EEG-specific pretraining relative to readily available cross-modal pretrained models remains insufficiently characterized. We ask whether a structured visual expression of EEG can enable strong decoding without EEG-specific pretraining. We introduce exactly invertible phase-interleaved temporal folding, a parameter-free interface that rearranges a channel-time EEG segment into a two-dimensional tensor without discarding samples. Temporal morphology becomes visible as local amplitude contrasts and repeated bands, with an explicit mapping from visual neighborhoods to temporal offsets. Across 12 downstream benchmarks, ImageNet- and DINOv3-initialized EfficientNet-B0, ConvNeXt-Tiny, and ViT-Small models provide a strong full-fine-tuning baseline without EEG-specific pretraining. The same ConvNeXt-Tiny architecture, fine-tuned separately for each task, exceeds the strongest available published EEG foundatio

---

### [131] BrainCARVE: Visual-Semantic Knowledge-Grounded Multimodal Relational Learning for Unpaired Brain Decoding

**链接**: https://arxiv.org/abs/2612.03320
**作者**: Wenjie Cai, Yuezhe Yang, Zhaowen Liu
**来源**: cs.CV
**匹配关键词**: EEG, Brain Decoding
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoding visual information from brain activity is a fundamental challenge at the intersection of neuroscience and artificial intelligence. Although electroencephalography (EEG), magnetoencephalography (MEG), and functional magnetic resonance imaging (fMRI) offer complementary perspectives on visual processing, their heterogeneous signals and lack of cross-modal sample correspondence hinder joint learning of visually aligned representations and shared semantics. To address this challenge, we propose BrainCARVE, a unified brain visual decoding framework that bridges shared visual-semantic knowledge and modality-specific neural evidence. BrainCARVE integrates modality-specific brain-visual alignment with shared semantic knowledge derived from visual and linguistic concept relationships. Guided by this knowledge, Knowledge-Guided Neural Attention (KNA) employs global and sample-adaptive semantic queries to extract concept-level neural evidence. A Relational Semantic Transformer (RST) furt

---

### [132] FSRO-PSO Guided Multimodal Deep Learning for Bipolar Disorder Subtype Classification Using EEG and MR

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0925492726002702&hl=zh-CN&sa=X&d=16055759733570733949&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv4acYTrUYlQ3zWOOzpN-tKz&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=6&folt=kw-top
**作者**: CR Madhuri, G Anuradha, G Madhavi - Psychiatry Research: Neuroimaging, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Bipolar disorder (BD) is an intricate mental health condition defined by alternating periods of extreme emotional states, encompassing mania, hypomania, and depression, making accurate subtype classification challenging. The study presents

---

### [133] A comparative study of time irreversibility tests in EEG : Sensitivity, robustness, and pitfalls

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0960077926017297&hl=zh-CN&sa=X&d=14640288288409822330&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv65dSle8eN20YiSmo4CL3tT&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=3&folt=kw-top
**作者**: M Zanin, D Papo - Chaos, Solitons & Fractals, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Synthesis of the EEG data sets considered in this study. Columns, from left to right, report: the official name; the acronym used in this study; relevant references; whether they include eyes open and/or closed resting states; the pathology of the

---

### [134] Functional correlates of aperiodic EEG activity in mild cognitive impairment

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1388245726009855&hl=zh-CN&sa=X&d=13860238452500339128&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv7tpAN3sQqdUcG2h8XGV6Zs&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=2&folt=kw-top
**作者**: GZ Steiner-Lim, A Astudillo, JS Fogarty… - Clinical Neurophysiology, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Methods Eyes open and eyes closed resting EEG was recorded from 73 participants (MCI = 54… plasma Aβ40, no between-group EEG differences were identified across conditions or spectra. … Conclusions Aperiodic EEG carries

---

### [135] EEGSynthesizer: A Stochastic Framework for Large-Scale Multichannel Synthetic Electroencephalogram ( EEG ) Generation and Cross-Domain Transfer Evaluation

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/1999-4893/19/12/1058/pdf&hl=zh-CN&sa=X&d=11323413677133078625&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv4U27RS2hVBynR5aWO_yRpM&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=5&folt=kw-top
**作者**: EF Meneses-Torres, EF Ordóñez-Morales, MK Huerta… - Algorithms, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalogram ( EEG ) recordings are essential for studying epilepsy, but clinical data are limited, variable, and difficult to share. We present EEGSynthesizer, a reproducible framework that creates synthetic multichannel EEG signals with

---

### [136] EEG in immune effector cell-associated neurotoxicity syndrome after CAR T-cell therapy: Risk stratification and clinical applications

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2467981X26001125&hl=zh-CN&sa=X&d=2488872721342607729&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv4Q36FCJXOJvgnH1AGGNLnp&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=0&folt=kw-top
**作者**: L Giulia, A Giovanni, L Maria, C Ilaria, DL Vincenzo… - Clinical Neurophysiology …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> of EEG in ICANS, focusing on five key domains: (1) pre-infusion standard EEG as a potential predictive biomarker; (2) visual EEG findings … ) the applications of continuous EEG (cEEG) monitoring in ICANS management; (4) recent advances in

---

### [137] What Should EEG Be Aligned To? Brain-Grounded Visual Targets for EEG -to-Image Retrieval

**链接**: https://scholar.google.com/scholar_url?url=https://arxiv.org/pdf/2611.36960&hl=zh-CN&sa=X&d=10747731326674746527&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv64DRLIox9uohAd3UWUxRTb&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=9&folt=kw-top
**作者**: J Chai, Z Cui, D Wu - arXiv preprint arXiv:2611.36960, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> strong EEG decoding. Building on these observations, we propose ReTarget, a dualbranch framework that combines explicit visual priors … EEG -guided visual adaptation. The explicit branch aligns EEG with handcrafted descriptors, while the

---

### [138] A miniaturized and low-power EEG analog front-end IC featuring a gain-enhanced embedded current-reuse inverter-based instrumentation amplifier

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41598-026-81536-4_reference.pdf&hl=zh-CN&sa=X&d=13577066031383018097&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv7ELpNZGAdsUlU-e1HQMi3X&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=7&folt=kw-top
**作者**: A Parhizgar, E Abiri, K Hassanli - Scientific Reports, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This paper presents an ultra-low-power analog front-end (AFE) chip for accurate electroencephalography ( EEG ) recording applications. The proposed AFE consists of a chopper-stabilized capacitively coupled instrumentation amplifier (CCIA), a

---

### [139] ResTCN: A Residual–Temporal Convolutional Network with Multi-Head Attention for EEG Seizure Detection

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3425/16/12/1326/pdf&hl=zh-CN&sa=X&d=12023867838057966446&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv44I2_fZiM-SFL2HOGp1MKK&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=1&folt=kw-top
**作者**: M Hu, W Zhao, X Zou, Y Zhang, J Huang - Brain Sciences, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG dataset [39], which comprises five sets (A–E) of single-channel EEG recordings band-pass filtered at 0.53–40 Hz. Sets A and B contain scalp EEG … Sets C and D contain intracranial EEG from five epilepsy patients during interictal

---

### [140] EEG microstate temporal and transition dynamics in frontotemporal dementia and Alzheimer's disease

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41598-026-82836-5_reference.pdf&hl=zh-CN&sa=X&d=18428753325069389523&ei=nD0Ra4j9Fq2v6rQPvIb30A8&scisig=AIL1Nv7QnprYD_DKqevMZaybzdfh&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=8&folt=kw-top
**作者**: K Kim, YM Lee, E Moon - Scientific Reports, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Converging evidence from simultaneous EEG – fMRI and source-localization studies has … EEG microstate features have also been explored in combination with machine-learning … an archetype-based EEG microstate framework to resting-state

---

### [141] FM4SAR-Bench 1.0: Towards A Fair Benchmark for Evaluating Foundation Models for SAR Image Interpretation

**链接**: https://arxiv.org/abs/2611.27158
**作者**: Mingyao Chen, Yongxiang Liu, Tianpeng Liu, Yuchen Yong, Jie Zhou, Zhenhao Yang 等 (10 人)
**来源**: eess.IV cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [142] Decision-Aligned Reinforcement Learning for Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.03928
**作者**: Yifan Bao, Jun Hao Liew, Yihao Ang, Anthony K. H. Tung, Xu Liu, Taha Aksu 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Operational systems use time-series foundation models (TSFMs) to plan staffing, compute, and energy, yet forecasts with similar accuracy can induce decisions with very different costs. We introduce DARL (Decision-Aligned Reinforcement Learning), which post-trains quantile-output TSFMs directly on the costs of the decisions their forecasts induce, querying the existing decision system as a black box. To turn quantile outputs into a trainable sampling policy, we propose quantile-guided exploration (QGE): the trainable model sets where to sample, while a frozen pretrained copy sets how widely to explore on each side, yielding complete forecast paths with differentiable log densities. Across call-center staffing, cloud allocation, and generator commitment with Moirai 2.0 and Chronos-2, DARL outperforms predictive fine-tuning in all six settings, reducing decision cost by 25.8% on average relative to the pretrained model, compared with 7.0% for fine-tuning.

---

### [143] Cross-modal Image Recommendation for News Articles by Multimodal Foundation Models-based Retrieval-Reranking

**链接**: https://arxiv.org/abs/2612.03476
**作者**: Damianos Galanopoulos, Andreas Goulas, Vasileios Mezaris
**来源**: cs.CV cs.IR
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieving relevant images for a given news article is challenging and can be considered a special version of the cross-modal retrieval problem. This notebook paper presents our solution for the MediaEval NewsImages 2025 benchmarking task. We propose a retrieval-reranking solution based on multimodal foundation models such as VLMs and multimodal LLMs, and utilizing multiple levels of textual granularity. We report the official results of our submitted runs and additional experiments we conducted internally to evaluate our runs.

---

### [144] Leveraging Ecological Context in Biological Foundation Models at Scale

**链接**: https://arxiv.org/abs/2612.03568
**作者**: Ross J. Gardiner, Benno I. Simmons and Sareh Rowlands
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Expert species identification is informed not only by an organism's appearance but also by its geographical location and the time at which it is observed. Yet biological foundation models are trained predominantly from images and text, without exploiting readily available ecological context. We introduce a framework that incorporates geographic location and time of day and year directly into the semantic space of biological vision--language models. Using a novel dataset of more than 50 million multimodal observations, we train an ecological context encoder aligned to the BioCLIP~2 embedding space and an adaptive fusion mechanism combining ecological and visual evidence learned per-observation. Unlike conventional geographic-prior approaches that rely on fixed species-specific classification heads, our method preserves the flexible text-based retrieval interface of CLIP-based models, representing candidate taxa through their text embeddings. Across held-out species-recognition benchmark

---

### [145] Analemma $\infty$: A Temporal Benchmark for Geospatial Foundation Models

**链接**: https://arxiv.org/abs/2611.34240
**作者**: Alex L\'opez-Cifuentes, Laura Mart\'inez-Ferrer, Juan Ignacio Bravo P\'erez-Villar (Xoople)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [146] Cross-Platform Evaluation of Reasoning Capabilities in Foundation Models

**链接**: https://arxiv.org/abs/2510.26732
**作者**: J. de Curt\`o and I. de Zarz\`a and Pablo Garc\'ia and Jordi Cabot
**来源**: cs.AI cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [147] CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry

**链接**: https://arxiv.org/abs/2612.01347
**作者**: Minghao Kong, Rui Zeng, Zirong Liu, Zinan Xiong, Haofei Wang, Jianxin Wu 等 (8 人)
**来源**: cs.CV cs.CE cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [148] Federated Foundation Models over Vehicular Networks

**链接**: https://arxiv.org/abs/2606.06786
**作者**: Kasra Borazjani, Fardis Nadimi, Payam Abdisarabshali, Owen Palinski, Allan Salihovic, Dinh Nguyen 等 (8 人)
**来源**: cs.LG cs.NI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [149] Towards Trustworthy Biological Alignment in TabPFN-Probed Pathology Foundation Models

**链接**: https://arxiv.org/abs/2609.29523
**作者**: Ushashi Bhattacharjee, Alloy Das, Saria Hannan, Tirtho Roy, Koushik Howlader, Soumik Sarkar
**来源**: cs.MA q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] CORO-V: Consistent Orientations of Multiple Objects in Video

**链接**: https://arxiv.org/abs/2612.04204
**作者**: Taha Koleilat, Alborz Rezazadeh Sereshkeh, Srinivas Parthasarathy, Sowndarya Sundar, Bryan A. Plummer, Kah Kuen Fu 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The orientations of objects in a video are not independent: the surrounding scene and the other objects provide cues about an object's orientation, and the way it changes over time provides another. Current orientation foundation models use neither cue: they estimate each object from a crop and relate at most two of its views. We introduce CORO-V (Consistent ORientations of Objects in Video), a model for multi-object orientation estimation in video that exploits both cues. Given object boxes and tracks, CORO-V decodes all objects of a frame from one shared encoding and learns to infer each object from the rest of the scene. It also predicts how each object rotates between frames, supervised by aligning its 3D points. It then selects, along each track, the orientations that agree with these rotations. To train CORO-V, we build CORO-58K, which brings existing datasets and new synthetic multi-object videos under one semantic convention, with 33.3M annotations over 58.3K videos and 862 cla

---

### [151] How, Not What: Attributing Downstream Predictions to Named Concepts in Geospatial Foundation Model Embeddings

**链接**: https://arxiv.org/abs/2612.03331
**作者**: Yuya Kawakami, Kwan-Liu Ma
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geospatial foundation models (GFMs) are increasingly used as frozen representations for downstream prediction, but their embedding dimensions lack direct physical meaning, making standard feature attribution difficult to interpret. We introduce Geospatial Concept Attribution (GCA), a method for explaining not what GFM embeddings encode, but how trained models use them to make predictions. GCA re-expresses expected gradients along Geospatial Concept Vectors (GCVs), directions fitted from labeled geospatial covariates. To obtain compact, additive explanations, we greedily select a subset of concepts and orthonormalize their directions using symmetric L\"owdin orthonormalization. This yields concept-level contributions that sum to the model attribution within the selected span, while explicitly accounting for the unexplained residual. GCA provides local explanations at individual locations, global explanation across the trained region, and attribution regimes, groups of locations that sha

---

### [152] SciOVS: Benchmarking Open-Vocabulary Segmentation for Scientific Applications in Earth Observation

**链接**: https://arxiv.org/abs/2612.03538
**作者**: Zaiyan Zhang, Yu Wan, Junwei Luo, Ruizhong Liu, Xinyu Tong, Wenke Huang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scientific applications use Earth observation (EO) imagery to inventory facilities, monitor environments, and assess disasters. Costly expert pixel annotations make open-vocabulary segmentation (OVS) valuable for obtaining target masks from pretrained models through text queries. Existing remote sensing benchmarks expand dataset scale and category diversity, but lack systematic coverage and evaluation for scientific applications. We introduce SciOVS, a benchmark linking zero-shot evaluation, failure diagnosis and few-shot adaptation across six scientific application domains, 24 datasets, 30 tasks and 7,072 queries. Across 30 models, zero-shot mIoU peaks at only 33.97%, while high positive-query success can accompany substantial target-absent false positives. Broadly pretrained foundation models transfer better than narrow EO specialists. Query formulation tests reveal persistent region confusion, while response tracing identifies a key bottleneck in spatial mask formation: localized ta

---

### [153] Efficient Multi-View 3D Perception by Dynamic Layer Selection (DLS3D)

**链接**: https://arxiv.org/abs/2612.03469
**作者**: Danish Nazir, Muhammad Haris Bin Amir, Lucas G\"ornhardt, Jan Piewek, Thorsten Bagdonat, Tim Fingscheidt
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-view three-dimensional (3D) perception plays a central role in robotics and automated driving. In automated driving systems, it includes core 3D tasks such as 3D object detection and bird's-eye-view (BEV) semantic segmentation. Recent multi-view 3D perception methods increasingly adopt large-scale pre-trained vision transformer (ViT)-based foundation models as backbones for image feature extraction, but their high computational complexity limits deployment. To address this problem, state-of-the-art (SOTA) methods for efficient 3D perception employ various token selection strategies during training and inference to reduce the input sequence length for the ViT backbone layers. However, these strategies provide limited efficiency gains, as all layers of the ViT backbone are retained during inference. To further improve efficiency, we look beyond token-level reduction and analyze the learned feature representations across ViT backbone layers, revealing substantial layer-wise redundan

---

### [154] HealthRouter: Routing Each Image to the Right Collection of Expert Models

**链接**: https://arxiv.org/abs/2612.03678
**作者**: Hamza Jasim, Zangir Iklassov, Yutong Xie, Ian Reid
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical imaging offers dozens of generic, biomedical and specialist foundation models, and no single one is best on every modality, task or image. Existing routers pick one model per domain, or mix every expert through one fixed gate. We introduce HealthRouter, a router that decides for each image which collection of models to run and how to weight them, without task or modality labels at test time. HealthRouter scores candidate collections by their estimated likelihood on similar training images. A confidence-gated harness then calls models in score order and stops once the prediction is confident, so easy images use one model and hard images use several. We contribute (i) per-sample routing over model collections rather than single models or domains, (ii) the harness, which turns accuracy against compute into one dial, and (iii) a routing benchmark on one frozen pool of ten generic, biomedical and in-domain encoders. The benchmark compares HealthRouter with soft and sparse mixture-of

---

### [155] HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation

**链接**: https://arxiv.org/abs/2612.03257
**作者**: Jin Sun, Xue Wang, Chao Niu, Renjie Ji, Xikang Yue, Jingyi Feng 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Earth observation (EO) data span multiple modalities and exhibit substantial heterogeneity in spatial resolution, spectral characteristics, and temporal coverage, making it challenging for existing foundation models to capture both shared cross-modal patterns and modality-specific characteristics. To address this challenge, this work introduces HeteroST-100M, a large-scale spatiotemporal pretraining dataset comprising approximately 100 million image patches. It integrates spatially aligned observations from eight distinct EO data sources across seven spatial resolution levels, ranging from 0.5 to 30 m, with diverse temporal sampling patterns and product types. Building on this dataset, HeteroMix is proposed as a metadata-conditioned mixture-of-experts framework that leverages physical observation descriptors to dynamically adapt tokenization and expert routing within a shared encoder. This design facilitates cross-modal knowledge sharing while preserving modality-specific characteristi

---

### [156] Pale Blue Dot on a Dime: Compute-Efficient Foundation Model Pretraining for Remote Sensing

**链接**: https://arxiv.org/abs/2612.03025
**作者**: Charith Wickrema, Eliza Mace, Heidys Cabrera, Shivangi Sarkar, Sravya Kotamraju, Eric Hughes 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rapid proliferation of Earth observation platforms has produced an unprecedented volume of unlabeled satellite imagery, creating new opportunities for self-supervised pretraining of remote sensing foundation models. In practice, however, training is increasingly constrained by compute rather than data availability. Ground sample distance and the uneven distribution of visual structure across the Earth's surface make training-content selection an important part of compute allocation. We present a compute-aware framework for remote sensing foundation model pretraining that combines scaling studies, dataset mixing, and interest-guided sampling to improve representation quality under constrained computational budgets. Our sampling approach precomputes lightweight interest sidecars for large raster scenes using GPU-based image statistics and uses offline epoch plans to prioritize structurally informative chips throughout training while remaining fully compatible with existing masked aut

---

### [157] SliceHeads: A Python Package for Benchmarking Classification Heads on Frozen 2D Vision Foundation Model Embeddings for Volumetric Medical Imaging

**链接**: https://arxiv.org/abs/2612.03422
**作者**: Moshe Amitay, Efrat Lifshitz, and Talia Yeshua
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Frozen two-dimensional (2D) vision foundation models such as DINO make it practical to represent a three-dimensional (3D) computed tomography (CT) or magnetic resonance imaging (MRI) scan as a variable-length sequence of slice embeddings rather than a voxel volume, avoiding end-to-end training of a fully 3D encoder. However, comparing diverse aggregation strategies under a unified, reproducible pipeline remains challenging. We present SliceHeads, an open-source Python framework for benchmarking heterogeneous classification heads on frozen slice-level embeddings within a common training, optimization, evaluation, and interpretation workflow. The framework includes ten classification heads across six aggregation families, a self-describing HDF5 embedding store, declarative hyperparameter search, and model-agnostic slice-level attribution using leave-one-slice-out ablation. We demonstrate SliceHeads on 1,063 chest CT studies from MosMedData using nested cross-validation for binary classif

---

### [158] CELESTE: Grounding Concept-Based Explanations in What the Classifier Sees

**链接**: https://arxiv.org/abs/2612.03950
**作者**: Eleonora Poeta, Lorenzo Vaiani, Eliana Pastor, Tania Cerquitelli, Luca Cagliero, Elena Baralis
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Concept-based models explain image classifiers in human-understandable terms, but most of them reduce each concept to a scalar score computed from the whole image, so the classifier never sees the visual evidence behind it. To address this, we introduce CELESTE, a concept-based classifier in which each concept is discovered, named, localized at the pixel level, and passed to the classifier as a visual token, with no concept annotations, predefined vocabulary, or fine-tuning of foundation models. A frozen vision-language model names the concepts in an image, a text-promptable segmenter grounds them, and each is encoded as a spotlight token that keeps its local context. A lightweight Transformer classifies from these tokens, so each prediction is traced to named image regions. On five scene, food, and multi-label benchmarks, CELESTE outperforms a concept bottleneck model built on the same concepts and approaches a black-box CLIP classifier. In a user study, participants recovered the mod

---

### [159] Predicting falls and near falls with wearable IMU and ECG in parkinson

**链接**: https://arxiv.org/abs/2612.03135
**作者**: Muqing Jian, Wenbo Ding, Xusheng Zhu, Nahid Olfati, Fahimeh Akhoundi, Enqiao Lu 等 (9 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Falls are a major cause of injury in people with Parkinson disease(PwP), yet nowadays wearable systems mostly detect falls when they happen or estimate long-term risk of falls in Parkinson. This brings out the application of real time predictive fall alert equipments and algorithm. In this paper, we use shoe-mounted inertial measurement units (IMUs) and chest-worn electrocardiography (ECG) signals to achieve proactive fall warning several seconds in advance for Parkinson's disease patients, and evaluate the contribution of each modality. We use the frozen-weight foundation models NormWear and ECGFounder to extract risk scores for the two modalities respectively, combine them through fixed or ECG-quality-adaptive weighting, and evaluate using leave-one-participant-out validation. At a longer lead time (25 s), using foot kinematic features alone achieves the best discrimination (AUROC 0.748); whereas at a shorter lead time (5 s) paired with a longer history window (30 s), ECG autonomic c

---

### [160] SmartX: an open vision-language foundation model for real-world multi-anatomy X-ray interpretation

**链接**: https://arxiv.org/abs/2612.03177
**作者**: Zhixuan Chen, Weihong Huang, Moo Hyun Son, Sunan He, Yequan Bie, Haibo Jin 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Routine radiographic interpretation spans diverse anatomical regions, yet existing foundation models have largely focused on chest imaging with limited clinical evidence elsewhere. Here we present SmartX, an open vision-language foundation model pretrained on 2.7 million radiographs with paired reports spanning 10 anatomical regions. Across 78 tasks covering classification, detection, report generation and image-text retrieval, SmartX outperformed comparators in each task category. In internal validation, SmartX achieved the highest abnormality-classification AUROCs (85.0-94.7%) in all 10 regions while identifying coexisting abnormalities more completely with fewer false positives. Across 14 external centers, SmartX achieved a mean AUROC gain of 8.72 percentage points (95% CI, 7.49-9.84) over the strongest comparator. In a prospective study of 7,557 examinations, SmartX sustained AUROC gains of 6.16 percentage points (95% CI, 4.49-7.83) at 1 internal center and a mean of 8.45 percentag

---

### [161] Beyond Pixel-wise Supervision: Local Structure Regularization for Semantic Segmentation

**链接**: https://arxiv.org/abs/2612.04084
**作者**: Wei Huang, Chenying Liu, Yilei Shi, Zhitong Xiong, Xiao Xiang Zhu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual foundation models (VFMs) provide strong region-level representations for semantic segmentation, substantially improving high-level semantic understanding. However, accurate boundary recovery remains challenging, especially for fine structures and semantic transitions. A key reason is that conventional pixel-level supervision largely treats pixels independently and lacks explicit modeling of local structure and neighboring-pixel relationships. To address this issue, we propose a Local Structure (LS) regularization framework that constrains the second-order local organization of semantic transition regions. Unlike existing boundary losses that mainly supervise contour location, distance, overlap, or topology, LS models boundary neighborhoods through a structure-tensor representation of semantic probability fields. It decomposes local boundary structure into two complementary cues: Local Structure Magnitude (LSM), which measures the strength of anisotropic class transitions, and Lo

---
