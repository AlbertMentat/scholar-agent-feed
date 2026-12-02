# 📑 论文索引 - 2026-12-02

共 514 篇论文

---

### [1] EduBehavior- MLLM : A Multimodal Large Language Model Framework for Intelligent Teaching Assistance and Learning Behavior Analysis

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11796389/&hl=zh-CN&sa=X&d=9811715294485493168&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv68eYpSHRj4dsgO1GOh005w&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=0&folt=kw-top
**作者**: Y Wang - 2026 International Symposium on Visual Intelligence …, 2026
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 11.0
**数据来源**: Google Scholar

**摘要**:

> In response to the problems existing in the current intelligent teaching assistance systems, such as the fragmentation of multimodal data, insufficient modeling of time-dependent learning behaviors, and the lack of verifiable evidence in generative feedback, this

---

### [2] Look Back Before You Change: Exploring Multimodal LLM Feedback for Training-free Open-Vocabulary Change Detection

**链接**: https://arxiv.org/abs/2611.38701
**作者**: Qirui Guo, Libo Wang, Yuanchao Su, Xianping Ma, and Xiaokang Zhang
**来源**: cs.CV
**匹配关键词**: Foundation Models, LLM, Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 9.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Open-vocabulary change detection (OVCD) localizes changes specified by natural language queries in bi temporal remote sensing imagery. However, visual simi larities between land-cover categories and cross-temporal appearance variations can cause foundation models to mis judge target category or mask coverage, leading to false positives or false negatives. We propose LookBackOVCD, a training-free OVCD framework that uses feedback from a multimodal large language model (MLLM) to correct ini tial predictions before temporal comparison. The MLLM reviews both original images and relevant local regions to reassess target predictions by examining object attributes, surrounding context, and mask coverage. The resulting feedback guides local corrections to semantic responses and prompts a segmentation model to generate or refine masks in each image. A shared evidence pool stores and reuses observations for reference in subsequent judgments. The updated predictions are then compared across dates

---

### [3] MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation

**链接**: https://arxiv.org/abs/2611.40814
**作者**: Jiwook Kim, Jinwoo Lee, Byunghyun Jeon, Hyunjung Shim
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-policy self-distillation (OPSD) post-trains a model with token-level supervision from the model itself. However, the model serves as the teacher only when given privileged information from human-annotations. These annotations are costly for video and are fixed before training, so the student continues to train on questions that are already answered correctly. We propose MLLM-as-an-Annotator, an online data generation loop in which a multimodal large language model (MLLM) annotates raw videos at every training step. The MLLM annotator generates questions, pseudo-answers, and privileged information, which replace the human annotations that OPSD requires. The student and the MLLM annotator form a closed loop: the student is trained on the generated annotations, and the MLLM annotator is trained on feedback from the current student. Without any human annotation, our method improves Qwen3-VL-4B by 3.7 points on average across 10 video benchmarks, achieves the best results on all of them.

---

### [4] Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation

**链接**: https://arxiv.org/abs/2611.41822
**作者**: Shuitsu Koyama, Hiroki Nishimaki, Koki Seno, Yusuke Takagi, Hina Kogure, Yuiga Wada 等 (7 人)
**来源**: cs.LG
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-to-audio generation has progressed rapidly toward realistic and diverse audio synthesis, yet reliable evaluation remains an open challenge. Widely used embedding-similarity metrics (e.g., CLAPScore) provide a useful signal for overall relevance but are not well-suited to fine-grained semantic alignment or compositional reasoning. To address this, we propose Dahlia, a multimodal large language model (MLLM)-based automatic evaluation metric that calibrates MLLM score distributions using embedding-based audio-caption alignment features. Specifically, Dahlia combines an Audio-to-Caption Alignment (A2C-Align) module with score distribution encoding and blending, leveraging both MLLM-based reasoning and similarity-based cross-modal evidence. Across XACLE, RELATE, and Clotho, Dahlia achieves the best SRCC among the compared metrics on all three benchmarks.

---

### [5] Ontology-Governed Epistemic Authorization in Heterogeneous LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2611.39555
**作者**: Tao Shan, Huifeng Zhang, Jian Liu
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When several large language model (LLM) agents read the same evidence, they often disagree, and a multi-agent system (MAS) must merge their proposals into one shared state before anyone acts on it. The merge step is usually an implicit vote or an overwrite, and it can turn an unresolved question into a confident answer. We present a protocol that makes this step explicit and governable. Agents emit typed proposals in which Unknown and Conflicting are first-class values; a single credentialed role writes the shared state through a named transformation; and a completion-aware gate authorizes an action only when every way of filling the unresolved fields leads the policy to the same action, abstaining otherwise. We prove that a transformation which keeps more disagreement can never authorize more actions, and we give the conditions under which the gate is sound. Three controlled evaluations separate the contributions of the parts. Executing an explicit policy over the typed state, rather 

---

### [6] BRAPO: Alternating Belief Refinement and Program Optimization for Sample-Efficient LLM-Guided Program Search

**链接**: https://arxiv.org/abs/2611.39790
**作者**: Chengzhang Yu, Yiming Zhang, Zhendong Chu, Zhanpeng Jin
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-guided program search learns mainly which programs perform well. What it learns about why they perform well stays in text that no evaluation tests. When evaluations are expensive, these untested beliefs limit sample efficiency, because they decide which candidates are evaluated. We treat budget-constrained program search as two interdependent processes: refining beliefs about why programs perform well and optimizing programs. We propose alternating belief refinement and program optimization, a framework in which each round refines predictive beliefs with inexpensive pilot experiments before the refined beliefs choose a candidate for formal evaluation. BRAPO implements this framework with LLM agents that state competing hypotheses, forecast the outcomes of their experiments in advance, and revise their hypotheses in light of the pilot outcomes. On each of two combinatorial optimization tasks and two model-training tasks, BRAPO reaches higher scores within 10 f

---

### [7] Adjudicated codes hide coder disagreement: Human and LLM coding of board authority

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1544612326016818&hl=zh-CN&sa=X&d=13732798825339500485&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv7DpBFA-BE5pW_o08B_mHJR&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=5&folt=kw-top
**作者**: Y Koyama - Finance Research Letters, 2026
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Governance variables coded from corporate disclosures are widely used in empirical finance, yet final coded data do not show how consistently the coding rules were applied. In a preregistered study, a human coder and a large language model ( LLM )

---

### [8] Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load

**链接**: https://arxiv.org/abs/2612.01076
**作者**: Jipu Su
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A tired person staring out of a window is not processing the scene: the eyes are open, but the input is not handled. This paper asks whether large language model (LLM) agents have a functional analogue. We define functional homeostasis as observable signaling of incomplete processing, load regulation, protective disengagement, and recovery, with no claim of consciousness. We build COGLOAD-B, a benchmark of multi-batch triage tasks with hidden critical invariants and controlled context, latency, and output-budget stress, and evaluate three production models under baseline, overload, a homeostatic protocol (HAP), and a content-blind governor. Baseline success is 97%. Under overload, 63% of runs hit the output cap and return truncated, unusable output; only 37% are valid, critical recall falls to 37%, and no overloaded run declares an omitted batch. HAP restores valid output in 87% of runs and makes omissions explicit in 87%, but preserves only 40% of the task; the governor preserves 35% 

---

### [9] SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions

**链接**: https://arxiv.org/abs/2611.38588
**作者**: Kun Jiang, Han Lin, Xingyu Liao, Guang Yang, Mengjie Zhang, Sijie Wu 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Identifying the root causes of failures in large language model (LLM) agents is difficult because errors may propagate across multiple trajectory steps, thereby obscuring their true origins. User feedback can often point to specific problems in agent behavior, providing direct evidence for tracing error origins. To this end, we propose Static Intervention for Root Cause Attribution (SIRCA), a method that leverages user feedback to localize root causes in agent trajectories without replaying agent execution. SIRCA uses negative user feedback as an attribution anchor, constructing an attribution graph to model error origins and their propagation processes. For trajectories without negative user feedback, it instead constructs alternative anchors from task failure information. SIRCA then determines the final root causes through LLM-based evaluation of static intervention repair proposals. On the Algorithm Generated (AG) and Hand Crafted (HC) datasets of Who&When, SIRCA achieves relative i

---

### [10] How LLM Ordering Agents Respond to Imperfect Typhoon Warnings in a Multi-Echelon Supply Chain

**链接**: https://arxiv.org/abs/2611.39259
**作者**: Hanseon Joo, Minjong Cheon
**来源**: cs.AI cs.CE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly studied as supply chain ordering agents. However, it is not known how these agents respond to a probabilistic warning of an exceptional event such as a typhoon. We test them in a four-echelon beer-game supply chain with an import port, under a typhoon warning revised as the storm approaches. Port suspension and recovery are based on a statistical analysis of past typhoon tracks and daily ship arrivals. An order-up-to policy and an ordering rule estimated from human beer-game players serve as the benchmarks. In the benchmarks, the importer gains a little by stocking up slightly. Facing the same warnings, however, the LLM agents order up to about four times as many extra units as a benchmark chain whose buffer equals the expected shortage, and most stock up even at the retailer and wholesaler, which the port does not supply directly. On average the warning raises the cost of every LLM chain, while it lowers the cost of the best benchmark

---

### [11] From Smart Devices to Home Companions: Designing Anthropomorphic Avatars in Mixed Reality

**链接**: https://scholar.google.com/scholar_url?url=http://www.xrdesignbuaa.cc/pdfs/From-Smart-Devices-to-Home-Companions-ISMAR-2026.pdf&hl=zh-CN&sa=X&d=10071501266184888153&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv6bz_0DprepHYJdrhK41wco&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=6&folt=kw-top
**作者**: C Zheng, Y Hu
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Based on these findings, an initial prototype based on a Multimodal Large Language Model ( MLLM ) was developed to explore the workflow from physical device recognition to virtual avatar generation. This study aims to move beyond the

---

### [12] Poisoning the Evidence: Document and Data Attacks on LLM-driven Retrieval-Assisted Analytical Process-Property Model Generation

**链接**: https://arxiv.org/abs/2611.40001
**作者**: Hoang Anh Nguyen, Ziqin Liu, Yuan Hong, Hongyi Xu
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM)-driven, retrieval-assisted workflows generate closed-form process-property analytical models by integrating technical literature with small experimental datasets. However, internal agreement between the two sources, literature and dataset, can create a false sense of model validity if both inputs are compromised. We propose a new coordinated dual-channel poisoning approach that constructs a poisoned document and bounded alterations to a numerical dataset from the same model coefficient alteration, such that the altered analytical model achieves the same level of statistical agreement with the poisoned dataset as the baseline model performed with the unpoisoned dataset. We evaluate attack propagation through retrieval, generation, fitting, and selection, accessing prediction accuracy against original clean benchmark data kept outside the attacker's access. Evaluated on a flow assisted laser-induced plasma micro-machining process benchmark, the attack successfu

---

### [13] Multi-Level Analysis of Communication in Multi-Agent LLM Games

**链接**: https://arxiv.org/abs/2611.40554
**作者**: Chaipat Tirapongprasert, Rajarshi Das, Parijat Dube
**来源**: cs.MA cs.CL cs.GT
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A swarm of large language model (LLM) agents has demonstrated remarkable abilities in solving complex tasks by interacting and coordinating with one another at scale. In this work, we investigate how communication affects the behavior of LLMs in repeated multi-agent interactions with incomplete information, such as the Iterated Prisoner's Dilemma and Public Good Game. Our multi-level analysis of agents' signaling behavior, chain of thought, layer activations, and population dynamics reveals that communication generally allows honest agents to signal intent and repair reputations while providing a deceptive agent with a credible excuse for continued exploitation. Whether this amplification is self-correcting depends on the reciprocity structure of the game. Together, these findings underscore crucial ethical and strategic considerations for the responsible deployment of multi-agent systems.

---

### [14] Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt

**链接**: https://arxiv.org/abs/2612.00909
**作者**: Hriday Ampavatina, Magdalini Eirinaki
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) agents run long sessions that all begin with the same system prompt, which holds the agent's instructions and the documentation of its tools. Serving engines store this shared prefix once for all sessions, so removing it from the key-value (KV) cache of one session frees no memory, but the session loses the documentation that the agent needs to call its tools. Published KV-cache eviction policies treat every cached token the same way against the memory budget, so they remove the shared prefix like any other text. In this paper, we measure seven published eviction policies on recorded sessions of SWE-agent, a coding agent, and we count the memory of each session the way a serving engine does, with the shared prefix counted once for all sessions. We test four models of the Qwen2.5 and Llama-3.1 families, with 1.5 to 14 billion parameters. When a session keeps an eighth of its cache, four of the policies, which choose tokens by attention or by position, keep at 

---

### [15] EEG-Video-R1: Do Spatio-Temporal Grounding and Reasoning in Video-LLMs Transfer to Brain Signals?

**链接**: https://arxiv.org/abs/2611.38342
**作者**: Negin Baghbanzadeh, Pritam Sarkar, Anis Yazidi, Ali Ramezani-Kebrya, Leonid Sigal, Ali Etemad 等 (7 人)
**来源**: cs.CV
**匹配关键词**: EEG, LLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video large language models (Video-LLMs) excel at reasoning and spatio-temporal grounding in videos, but it is unclear whether these capabilities extend to brain signals for which no reasoning or grounding annotations exist. We study this question for electroencephalography (EEG), a long multichannel recording of brain activity. We render each recording as a video that a pre-trained Video-LLM can process through its existing visual pathway. We adapt the model through mid-training, reasoning self-training, and reinforcement learning, without reasoning or grounding annotations. We introduce EEG-Video-R1, a Video-LLM adapted to EEG, trained using 15K EEG recordings which achieves 73.2% accuracy across seven EEG benchmarks, exceeding the strongest baseline by 6.5 percentage points. We assess grounded question answering, spatio-temporal localization, and event spotting using expert localization annotations reserved for evaluation. Grounded question answering accuracy improves from 16.4% for

---

### [16] Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking

**链接**: https://arxiv.org/abs/2612.02056
**作者**: Lei Huang, Jingrong Xie, Peiying Wang, Jiawei Li, Xianglong Zhai
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model rerankers predominantly follow pointwise or listwise paradigms. Pointwise rerankers score query-passage pairs independently and therefore support parallel inference, but conventional pointwise training does not directly constrain within-query candidate ordering. Listwise rerankers expose candidates jointly and learn such global ranking preferences, but their candidate windows and sequential ranking generation incur substantially higher latency. Does learning global ranking preferences necessarily require costly listwise inference? We answer this question with GloP, which decouples comparison-aware training from listwise deployment. During training, GloP groups candidates by query, derives all strict ranking preferences implied by each observed candidate ordering, and applies RankNet to token-derived scores alongside token cross-entropy. At inference, query grouping and the ranking loss are removed, and the model scores candidates independently as in pointwise reran

---

### [17] Do Time-Series Foundation Models Generalize Across Load? A Leakage-Safe Current-Signature Benchmark for Broken-Rotor-Bar Diagnosis

**链接**: https://arxiv.org/abs/2611.39203
**作者**: Pedro Henrique Oliveira Silva (Universidade Federal de Juiz de Fora)
**来源**: cs.LG eess.SP
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models and large language models (LLMs) are increasingly proposed for machine fault diagnosis, but most reported gains come from evaluations in which training and test windows share recordings and operating conditions. We present a leakage-safe benchmark for broken-rotor-bar diagnosis from stator current (motor current signature analysis, MCSA) on a public laboratory dataset (five severities, eight load levels, ten repetitions), in which every recording is assigned to a single split and generalization to unseen loads is tested explicitly. We compare a compact 1D CNN, the MOMENT foundation model (frozen and LoRA-adapted), an LLM fed with textual signal descriptors, and a learned bridge that maps MOMENT tokens into a small LLM (Qwen3-0.6B) answering typed multiple-choice questions. Within the training loads, nearly all methods classify every test recording correctly. Under load interpolation, the frozen foundation model is the bottleneck: the bridge on frozen MOMEN

---

### [18] Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds

**链接**: https://arxiv.org/abs/2612.01291
**作者**: Yanke Li, Haoran Xu, Weiqing Li, Zhiyong Su
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Point cloud denoising aims to suppress noise and outliers while preserving the underlying geometric structure. However, whether in a full-reference or no-reference manner, existing geometric quality assessment methods for denoised point clouds predominantly rely on a single overall metric. Consequently, they fail to pinpoint specific geometric defects in denoised point clouds, offering limited guidance for the design and optimization of denoising algorithms. In this paper, we argue that the geometric quality of denoised point clouds should be assessed across four complementary dimensions: cleanliness, structural fidelity, surface fidelity, and sampling regularity. Accordingly, we first employ a multimodal large language model (MLLM) to construct a multi-dimensional geometric quality assessment dataset (MDG-Set) for denoised point clouds, which contains four-dimensional quality scores, a summary quality score, and textual rationales for geometric defects. Then, we propose a multi-dimens

---

### [19] Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization

**链接**: https://arxiv.org/abs/2612.01389
**作者**: Yun Ye, Zhaoqi Wu, Xueshu Wang, Cong Zhang, Zhonghua Sun, Yongbo Zhu 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hadamard preprocessing is widely used in large language model (LLM) quantization to reduce activation coherence and suppress peaks. Existing methods typically rely on random sign flips before the Hadamard transform, which do not use information from the target data distribution. We propose Greedy Hadamard Alignment (GHA), a simple training-free method to build a signed-permutation preconditioner from calibration data. GHA uses a pooled representative activation, a greedy search over flat targets, and an efficient alignment step that is analytically optimal once the target is fixed. We also study when one shared GHA preconditioner can transfer across LLM activations. GHA works best when activations are directionally aligned and stable across calibration sources. Overall, GHA improves post-quantization model quality over randomized Hadamard baselines, with the strongest gains in KV-cache quantization, more moderate gains for hidden states, and little compute overhead during inference.

---

### [20] Self-Simulation as Knowledge Restatement in LLM Agents

**链接**: https://arxiv.org/abs/2611.38541
**作者**: Mu Chen, Zhimei Chen
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly imagine the outcome of an action before acting. Top-leading solutions let the LLM simulate the next observation of each candidate action and choose among the imagined futures, crediting the gains to its knowledge of the environment. However, we find that self-simulation mostly tells an agent what it already knows, and that its value lies in restating the agent's own beliefs about each candidate at the point of choice. In ALFWorld, with planner-optimal actions as ground truth, true next observations raise the decision accuracy of three open LLMs by 8 to 11 points, whereas self-simulations change it by at most 1.2, since executability, the outcome that decides a choice, is simulated wrongly or already known. More importantly, even though two thirds of the targets it imagines are not there, self-simulation raises the episode success of Qwen-27B from 81.3% to 90.3%, as much as true observations (88.8%), and a note that only recalls earlier obs

---

### [21] AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection

**链接**: https://arxiv.org/abs/2612.02318
**作者**: Leonardo Bruscagini de Lima, Jorge Valverde-Rebaza, Alexandre de Barros Barreto, Yuzo Iano
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pre-inference defenses provide a lightweight and model-agnostic approach to mitigating prompt injection attacks in Large Language Model (LLM) applications. However, their practical reliability depends not only on detecting adversarial inputs, but also on preserving legitimate requests across heterogeneous data distributions. This paper investigates this challenge through AETHON, a deterministic pre-inference middleware combining rule-based detection with a calibrated TF-IDF/logistic-regression classifier. We extend the analysis of a previously reported experimental evaluation comprising 546 training prompts, 116 calibration prompts, and 7,064 external observations across four benchmarks, without introducing new model inference or experimental runs. Despite achieving an AUROC of 0.9515 on validation data, the detector exhibited substantial degradation under distribution shift, reaching an external macro AUROC of 0.5500. At the selected operating threshold, AETHON achieved a dataset-macr

---

### [22] Does an LLM Need the Citation Sentence? A Field-Ablation Study of Zero- and Few-Shot Citation Intent Classification

**链接**: https://arxiv.org/abs/2611.39517
**作者**: Davi A. Bezerra and Diego R. Amancio
**来源**: cs.DL cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Citation intent classification, labeling why a paper cites another, is usually solved by fine-tuning an encoder on the inline citation sentence. We ask what a zero- or few-shot large language model (LLM) actually needs to perform this task, and what prompting costs relative to supervised classification. Eight open-weight LLMs (8B--20B parameters) are evaluated on ACL-ARC (six classes) and SciCite (three classes) under a field-ablation design: four prompt-content variants (citation sentence only; sentence plus abstracts and author lists; abstracts only; author lists only), two prompt styles, and zero- to six-shot conditions, scored on a fixed comparable sample of 92 ACL-ARC and 1,466 SciCite test rows with paired bootstrap tests (10,000 resamples). Withholding the citation sentence is uniformly damaging: in all eight models on both datasets the better text-based variant beats the better metadata-only variant, and author lists alone reach only 0.09--0.35 macro-F1. Appending metadata to t

---

### [23] GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution

**链接**: https://arxiv.org/abs/2612.00323
**作者**: Marzieh Mehdizadeh, Nathan Brown, Ricardo Castro Garcia
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Public map services change over time, and their catalog descriptions often omit the field names and values needed to answer a spatial question. We present GLIMPSE, a system in which large language model agents search a catalog of 730 ArcGIS layers, inspect live schemas, sample stored values, and test filters. A deterministic verifier guides revisions to each spatial query plan. We evaluate GLIMPSE on GeoPlan-Bench, a benchmark of 291 requests, including 255 generated from executed reference plans. On the 286 answerable requests, GLIMPSE achieves execution accuracy ranging from 86.7 to 88.8 percent. A single-pass retrieval-augmented generation baseline achieves 11.2 percent with its original model and 26.6 percent with gpt-5.5. With the same model and dense retriever, accuracy rises from 26.6 to 88.8 percent when agents can inspect and query the services. By contrast, verifier feedback without tools does not significantly improve the original baseline. Removing value sampling reduces ac

---

### [24] Same Place, Different Answer: Why LLM Estimates Don't Add Up across Spatial Scales

**链接**: https://arxiv.org/abs/2611.40773
**作者**: Devansh Shah, Aviral Joshi, Anirudh Joshi
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Census geography supplies an exact symbolic constraint: the population of a tract equals the sum of the populations of its block groups. We use this constraint to test the consistency of large language model (LLM) estimates without ground truth. Queried one area at a time about 30 Cook County tracts and their 89 block groups, two frontier reasoning models returned block-group estimates whose sum, averaged over three runs, differed from their own tract estimates by a median of 12.0% and 12.6%, against 4.8-6.4% attributable to run-to-run noise; all seven further settings also exceeded their noise floors. A pre-specified confirmatory study of 300 tracts and 964 block groups, scored against exact 2020 Census counts, replicated the violation in all three settings and showed that the same area receives estimates 17-29% lower when presented as a block group rather than a tract. The census contains none of these effects: they are spurious scale effects produced by the models. Shrinking each ar

---

### [25] From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents

**链接**: https://arxiv.org/abs/2612.01715
**作者**: Penghao Jiang, Jiayi Li, Jiaojiao Jiang, Yulei Sui, Xiao Cheng
**来源**: cs.SE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compliant actions. Many benchmarks directly provide task-matched skills and leave this uptake process unobserved. We present a controlled audit of clean skill availability across 87 tasks and four model families. Using 348 paired no-skill (NS) and with-skill (WS) model--task outcomes aggregated from 2,088 primary runs, together with 1,044 diagnostic runs, we measure performance, trajectory-level engagement, failure mechanisms, and execution cost. Making skills available raises the pass rate from 32.2% to 42.0%, with 57 failure-to-pass transitions and 23 regressions, although 77.0% of pairs remain unchanged. Effects vary across models, with gains ranging from 3.4 to 21.8 percentage points and only Claude showing a st

---

### [26] Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior

**链接**: https://arxiv.org/abs/2612.00242
**作者**: Daniel Vennemeyer, Saptarshi Ghosh, Yidan Jin, Tommaso Giovannini, Tianyu Jiang
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) produce descriptions that often sound plausible but fail to track their directions. We propose Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions directly from examples of the behavior. Each description starts as a trainable soft prompt that the model uses to rate how strongly a response expresses it. NLD trains these prompts so that their ratings together explain how responses with the behavior differ from one another, and then finds directions in the 

---

### [27] Evaluating LLM Translation for Prompt-Enhanced ACT-R and Soar Models

**链接**: https://arxiv.org/abs/2611.40487
**作者**: Parth Ganeriwala, Siyu Wu, Siddhartha Bhattacharyya and Frank E. Ritter
**来源**: cs.CL cs.AI cs.LO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Translating cognitive models across heterogeneous cognitive architectures is a critical yet unresolved challenge in computational cognitive science, with significant implications for model reusability, interoperability, and cross-framework validation. This paper explores the feasibility of using a Large Language Model (LLM) to facilitate automated translation between ACT-R and Soar, two widely adopted cognitive modeling frameworks. We explore the feasibility of LLM-assisted translation and identify translation patterns, offering a methodological foundation for future quantitative evaluation. Through a series of controlled translation experiments and iterative prompt engineering cycles, we identify and validate a generalized translation pattern that supports bi-directional model interoperability. Our findings reveal that while LLMs demonstrate promising capabilities in syntactic scaffolding and partial semantic mapping, human-in-the-loop intervention remains critical for ensuring execut

---

### [28] From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction

**链接**: https://arxiv.org/abs/2612.01462
**作者**: Leye Zhang, Shijiao Tang, Hongjun Zhang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Taking a ten-year treatment diary of frozen shoulder written by the third author as the data source, this paper uses a large language model(LLM) to perform information extraction and construct a frozen shoulder knowledge graph. Each extracted record takes a fixed four-field form (thing, disease, effect, record), in which 'thing' denotes drugs, foods, behaviors and other factors acting on the disease, 'disease' is confined to frozen shoulder and triceps brachii soreness, and 'effect' is confined to effective, ineffective and aggravating; each record quotes the corresponding original sentence verbatim so that it can be traced back manually. The 4232-character diary is split at paragraph boundaries into 6 chunks, each of which is sent to the cloud-based Doubao LLM to output a JSON array; the whole extraction takes 43 s and yields 127 records. The records are then written into the Neo4j graph database with MERGE statements, forming a knowledge graph of 103 nodes and 127 relationships. The 

---

### [29] Steering Multistakeholder Negotiations Towards a Balanced Solution with LLM Agents: A Food Safety Case Study

**链接**: https://arxiv.org/abs/2611.38305
**作者**: Iurii Savvateev, Josef Teichmann, Matthias Filter, Sophia Johler, Alexandra Fetsch
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Risk negotiations require stakeholders to translate heterogeneous, plain-text arguments into agreements that balance conflicting interests, yet these agreements are not necessarily checked against more formal benchmarks. We present a large language model (LLM)-based pipeline that links natural-language negotiation to benchmarks from game theory. The pipeline (i) derives stakeholder preference profiles from public statements made during public preliminary discussions using structured output extraction with LLMs and constrained Monte Carlo sampling, (ii) identifies the minimal profile adjustment needed to make a Nash Bargaining Solution (NBS) feasible, and (iii) supports negotiations between LLM agents representing real stakeholders using shared Bayesian opponent models. These models translate public statements into quantitative evidence, estimate each negotiation package's acceptability to every party and suggest interactions that maximize information gain. We tested the pipeline in neg

---

### [30] LACE: LLM-Anchored Compact Experts for Irregular Time-Series Forecasting

**链接**: https://arxiv.org/abs/2611.40960
**作者**: Shusen Ma, Xudong Zuo, Yangchun Xie and Yun-Bo Zhao
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Measurements in a multivariate time series often arrive on different schedules. A forecaster must decide how much to learn from each channel's history and when observations of another channel can help. We propose LACE (LLM-Anchored Compact Experts), which shares a small set of temporal forecasting bases across channels. A frozen large language model (LLM) encodes training-history summaries and available channel metadata into low-rank coordinates. The forecaster uses these coordinates to adapt expert coefficients and to exchange standardized forecast changes across channels. Both operations are gated by the observed history. The LLM runs during offline compilation. The resulting forecaster has 1,992--6,867 trainable parameters. Compared with thirteen baselines, LACE has the lowest mean squared error (MSE) on all four benchmarks and the lowest mean absolute error (MAE) on three, averaged over five seeds. It ranks second on USHCN MAE. Relative to APN, mean MSE falls by 4.01% on HumanActiv

---

### [31] HouseBench: Would You Live in a Generated Floor Plan?

**链接**: https://arxiv.org/abs/2612.01873
**作者**: Yuxin Yang, Sizhong Qin, Wenjun Zhuang, Qing Cai, Wenjie Liao, Xinzheng Lu
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Floor-plan generators have progressed from GANs to diffusion and language models, yet whether the generated plans are genuinely rational and usable remains unsettled. Two limitations hinder this: conventional metrics rely on ground-truth (GT) similarity and miss fatal rationality defects such as unreachable rooms, while inconsistent inputs and test sets preclude fair comparison. We therefore introduce HouseBench, a benchmark for generative residential floor plans. Its dataset extracts 300 dwellings unit by unit from award-winning projects not publicly available online and unifies their vector annotations into task books with hidden reference plans to prevent contamination. Its evaluation system combines deterministic geometric-topological metrics with defect-level review by a multimodal large language model (MLLM) to score plans across five dimensions: requirement satisfaction, room rationality, functional organization, circulation, and daylight and ventilation. Pairwise human experime

---

### [32] When Agreement Hides Disagreement: Are We Evaluating LLM Judges Fairly?

**链接**: https://arxiv.org/abs/2611.40719
**作者**: Junda He, Xiangyu Shan, Jieke Shi, Yunbo Lyu, Gou Tan, Xiuwei Shang 等 (9 人)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Software engineering (SE) studies often evaluate large language model (LLM) judges by measuring agreement with a single pooled human label. When human raters disagree, interpreting that score requires knowing how closely a human would agree with the rest of the panel. Prior work in NLP observed that judges can appear to outperform humans on the items humans dispute most. We examine how much of this apparent advantage persists under a comparable human baseline. We introduce Consensus-Sensitive Judge Evaluation (CSJE), which groups items by human agreement and compares the judge with a held-out human within each group. Across three benchmarks covering code summarization, commit message generation, and code readability, the best judges reported by the original studies score below the matched human baseline overall. On contested commit messages, matching the baseline reduces GPT-4's apparent advantage in judging how well a message explains a change. On contested code summaries, a human-onl

---

### [33] Can the Audit Trail Be Trusted? Testing Clinical Governance Requirements in a Contained Multi-Agent LLM Pipeline

**链接**: https://arxiv.org/abs/2611.40996
**作者**: Anas H. Alzahrani, Omar F. Alaskar
**来源**: cs.MA cs.CR cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clinical research groups are starting to build pipelines in which several large language model (LLM) agents work together, for example one defining a phenotype, another checking dosing rules and a third reviewing the result. Clinical governance requires that such a system keep each agent within its sanctioned role and keep a trustworthy record of which agent did what. A common engineering answer is containment: each agent runs in its own container on its own network, and all communication passes through a relay that checks a routing policy and writes an audit ledger. We translated four governance requirements (containment, attribution, non-interference and protected oversight) into twelve attacks by a compromised agent, and ran each 100 times against Connexin, an open containment system whose own verification suite had passed, and against a hardened relay. The baseline met the containment requirement, blocking 500 of 500 attempts to bypass the relay or break routing policy, but failed 

---

### [34] When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection

**链接**: https://arxiv.org/abs/2611.41071
**作者**: Qianyi Chen, Bo Li
**来源**: cs.AI stat.ME
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern large language model (LLM) production relies on continual checkpointing and model selection across fine-tuning runs, prompts, and adaptation recipes. Because decoding and verification are costly, selection typically rests on a single pass over a finite validation panel. Under the classical winner's curse, picking the top scorer without adjustment incurs upward bias from favorable random error realizations. Standard practice therefore discards these cached scores when auditing a follow-up update, forfeiting up to half the paired sample under a fixed evaluation budget. We invert this bias into a provable safeguard for upgrade certification: because parent optimism enters the child-minus-parent gain negatively, panel reuse suppresses false upgrades while supplying up to twice as many pairs. Building on this asymmetry, HybridCertified pairs an exact one-sided McNemar gate that guarantees conditional finite-sample false-upgrade control under arbitrary within-item candidate correlatio

---

### [35] RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing

**链接**: https://arxiv.org/abs/2611.40161
**作者**: Jinkun Chen, Xuemin Yu, Sijia Han, Vlado Keselj
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly modify persistent shared artifacts, but natural-language instructions do not define safe write authority when a workspace changes between read and commit. We present RevGuard, a transactional layer that compiles instructions into immutable, version-bound edit contracts and commits only the exact previewed state. Across 144 episodes on licensed, compilable LaTeX repositories, every episode terminated and no injected fault committed. An LLM compiler proposes contracts, an independent LLM verifier reviews them, and deterministic projection installs least privilege. Evaluation separates setup reliability, commit safety, and task utility. Verification improved normalized authorization in 7/48 paired contracts without observed protection loss, but did not establish a task-utility benefit: verified and compiler-only contracts succeeded in 46/48 episodes, and strict non-inferiority remained unresolved. In a descriptive 900-cell cross-model stress 

---

### [36] Closing the Stage Boundary: Inter-Stage Handoff Repair Reduces Over-Refusal in LLM Intention Analysis

**链接**: https://arxiv.org/abs/2612.01915
**作者**: Xiaodong Li, Mingyuan Ma, Zheyu Zhang
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Collaborative large language model (LLM) workflows use two-stage Intention Analysis (IA) defenses--screening safety intent under a non-answering rule before responding--yet exaggerated refusals stall legitimate tasks. Existing remedies target intent extraction or model alignment, overlooking an inter-stage handoff flaw: leaving the first-turn non-answering boundary unclosed while referencing the task indirectly induces over-refusal under fixed intentions. We propose a training-free inter-stage handoff repair pairing an explicit stage-transition declaration with verbatim query re-presentation under fixed intentions and safety restrictions. Across Qwen2.5-7B, Llama-3.1-8B, and Q8_0 Gemma-3-12B on FalseReject-Test, OR-Bench-Hard, and safe XSTest (2,756 prompts per model), our interface cuts paired over-refusal relative to original IA by 3.60-37.83 percentage points across all nine settings while adding zero A-to-D harmful assistance across decidable unsafe XSTest pairs (0/200 on Qwen and 

---

### [37] Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs

**链接**: https://arxiv.org/abs/2612.01168
**作者**: Janis Zenkner, Christian Bartelt, Markus Herre, Mihail Birsan
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models, LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) are the most accurate tabular predictors, but they pay for this accuracy at every prediction: each query conditions on the training data again, and the data, or a cache derived from them, must ship with the model. Cheaper predictors, such as tree ensembles and distilled networks, give up accuracy, and all of them set their parameters by optimisation. We ask whether a small predictor obtained without optimisation can strike a better balance. We propose CoreTab, a weight space programming (WSP) framework in which a general-purpose large language model (LLM) agent engineers every weight of a sparse ReLU network from the training data, under a contract that forbids fitting. Only this network is deployed; it needs no LLM, no training data and no cache. On 30 binary classification tasks from TabArena, the engineered networks lie on the Pareto front of ROC-AUC and inference time. With a median of 238 nonzero weights, they are level with an EBM, a tuned RealMLP

---

### [38] Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support

**链接**: https://arxiv.org/abs/2611.41691
**作者**: Olabode Ajenifujah, Zhiqiao Dong, Baris Erol, Hassan Ghassemi-Armaki, Alp Ozdemir, Jorge F. Arinez 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents that call external tools are increasingly proposed for manufacturing decision support, yet little is known about how reliably they orchestrate an existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic evaluation harness that wraps a fixed monitoring model in a tool interface and grades answers by exact match against a reference computed from that model, so that failures are attributed to the agent's orchestration rather than to its tools, without a human or model judge. We demonstrate the harness on an ultrasonic metal welding pipeline that classifies tool condition (a maintenance decision) and surface condition (a factor in quality control) from multi-sensor signals, benchmarking six API-hosted LLM agents from two vendors in July 2026 on batch-level tasks such as selecting the most worn cycle and finding the first non-nominal cycle. Correctness on the six tasks ranged from 39% to 100% across models. In a trace-l

---

### [39] LLMApp: Unleashing the Power of Large Language Model for Mobile App Usage Prediction

**链接**: https://arxiv.org/abs/2611.38772
**作者**: Bo Liu, Tong Li, Miao Xiao, Beihao Xia, Zhu Xiao, Zhuo Tang 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mobile applications serve as gateways to many essential services in human daily life. Mobile app usage prediction can help reduce service delay, support better resource allocation, and assist network operators in managing traffic changes, ultimately improving the quality and responsiveness of mobile services. In this paper, we propose LLMApp, a hierarchical prediction framework that leverages large language models to predict mobile app usage. Specifically, LLMApp employs a prompt compressor to filter redundant long-term usage logs, producing concise summary prompts that the LLM can effectively reason over. A context interpreter encodes diverse contextual information into unified representations and projects them into the LLM's semantic space, enabling joint interpretation of spatiotemporal and behavioral signals. Moreover, a hierarchical predictor leverages LLMs' semantic reasoning capabilities to perform coarse-to-fine mobile app usage prediction. Experiments on two real-world dataset

---

### [40] Ultra-DPO: Reimagining LLM Alignment as a Semi-Supervised Task

**链接**: https://arxiv.org/abs/2611.39347
**作者**: Li He, Jiaxian Guo, Yaqing Wang, Yue Yang, He Zhao, Stephen Wan 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Direct Preference Optimization (DPO) offers a streamlined one-stage alternative to Reinforcement Learning from Human Feedback (RLHF). However, our theoretical analysis reveals a structural distinction between the two: DPO and RLHF optimize alignment on different data distributions with different supervision sources. Specifically, DPO learns from ground-truth human preferences but within the off-policy support of an offline dataset, while RLHF optimizes on the on-policy rollouts but learns from pseudo-labels produced by a reward proxy. This distinction explains how each method may fail: DPO alignment collapses when the policy drifts away from the offline dataset support, and RLHF alignment is biased due to the extrapolation error of the reward proxy on out-of-distribution rollouts. To mitigate both failure modes, we propose a semi-supervised alignment objective: ground-truth preferences anchor alignment within the dataset support, and pseudo-labels on online rollouts extend it beyond. A

---

### [41] Broad-spectrum antiviral database (BSA-DB): a curated collection of broad-spectrum antiviral agents assembled by large language model mining and expert curation

**链接**: https://arxiv.org/abs/2611.38250
**作者**: Hovhannes Matevosyan, Narek Petrosyan, Levon Kharatyan, Iren Okminyan, Arman Kharatyan, Astghik Hakobyan 等 (9 人)
**来源**: q-bio.BM cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Viruses included in the World Health Organization R&D Blueprint priority list pose a continuing epidemic and pandemic threat, highlighting the need for rapidly deployable antiviral discovery resources. Broad-spectrum antivirals (BSAs), which are active against multiple viruses, represent promising starting points for pandemic preparedness, yet relevant bioactivity data remain fragmented across public databases. Here we present BSA-DB, a freely accessible resource comprising 13,194 compounds with reported activity $\leq$ 10000 nM against at least two of 22 Blueprint viruses spanning 10 virus families (initially 23 viruses were selected, but Hantaan virus yielded no compounds meeting this criterion). BSA-DB was obtained from ChEMBL, PubChem and BindingDB, followed by systematic data curation and standardization of viral annotations. Cheminformatic analysis shows that the collection is chemically diverse rather than dominated by a few known antiviral chemotypes, and identifies recurrent s

---

### [42] Equal Difficulty, Unequal Confidence: LLM Calibration and Abstention in African Languages

**链接**: https://arxiv.org/abs/2611.39022
**作者**: St John Grimbly
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluations of large language models in African languages rarely test whether a model's confidence can guide deferral to a human, and cross-lingual confidence comparisons seldom adjust for question difficulty. We study three confidence signals from four model families (1.5-32B) on five multiple-choice benchmarks in 16 African languages and English. On AfriMMLU, token-probability confidence ranks answers far worse in African languages than in English, with an area under the ROC curve (AUROC) of 0.60 vs. 0.82. Restricting English to its hardest questions until accuracy matches almost removes this gap, because English confidence also ranks those questions poorly. At equal English difficulty most of the gap remains, but African accuracy is lower at almost every level, so this comparison cannot separate weaker confidence from questions that are harder for the model. On AfriMMLU, verbalised confidence, stated in words, is worse calibrated than token probability in African languages and not i

---

### [43] Right Verdict, Right Reason? An Execution-Grounded Study of Whether LLM Vulnerability Detectors Understand Vulnerabilities

**链接**: https://arxiv.org/abs/2611.28584
**作者**: Leizhen Zhang and Sheng Chen
**来源**: cs.SE cs.AI cs.CR cs.PL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [44] IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving

**链接**: https://arxiv.org/abs/2611.41127
**作者**: Yuzheng Wang, Yilong Luo, Junhao Hu, Tiancheng Hu, Wenbo Wu, Wenpin Jiao 等 (8 人)
**来源**: cs.DC cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse attention reduces attention computation by attending to only a small subset of historical tokens. However, the indexer introduced to score all historical tokens still requires HBM storage that grows linearly with sequence length. In long-context serving scenarios, we find that the index state's growing memory demand exhausts HBM at low request concurrency, limiting the batch sizes and leading to low serving throughput. We present IndexServe, an indexer-as-a-service system that disaggregates the indexer's HBM storage and selection computation from its original serving engine. Our key insight is that index selection requires no model weights, allowing a separate index service to pool index memory and computation across multiple inference instances. Disaggregating the indexer is challenging because remote selection lies on the critical path of every sparse-attention layer, while the shared service must handle dynamically growing indexes of varying lengths. To tackle these challenge

---

### [45] Ammons LLM Preamble

**链接**: https://scholar.google.com/scholar_url?url=https://deanammons.github.io/assets/papers/paper-i-influence.pdf&hl=zh-CN&sa=X&d=6273614603067134323&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv5OQOc902sRz4abhIPTagcg&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=2&folt=kw-top
**作者**: D Ammons
**来源**: 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> An interaction with specialized content can change a language model’s behavior without establishing any historical source relationship. This paper defines influence operationally as a change in a model’s distribution over role-and domain-preserving

---

### [46] Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search

**链接**: https://arxiv.org/abs/2611.35558
**作者**: Yuefeng Xu, Jun Yu
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] Superfluid: Local AI Server for Distributed LLM Inference

**链接**: https://arxiv.org/abs/2611.17753
**作者**: Prabod Rathnayaka, Isura Manchanayake, Srikandabala Kogul, Steve Siu, Fabian Waschkowski, Lukas Wesemann
**来源**: cs.DC cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] ChronosAttack: Adversarial Tool Scheduling Attacks on LLM Agents

**链接**: https://arxiv.org/abs/2609.27857
**作者**: Masih Moafi, Arash Vashagh
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] Close in Order, Off in Scale: Calibrating Zero-Shot LLM Essay Scores with Human Ratings

**链接**: https://arxiv.org/abs/2611.39949
**作者**: Kai Rangel, Eduardo Davalos
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are used in increasing amounts for automated essay scoring (AES), yet evaluations typically test few proprietary models, rarely report token usage or cost, and summarize agreement with a single coefficient. We score 1,000 essays from ASAP 2.0 with 18 open-weight LLMs (21B-1.6T parameters) and 4 proprietary models using one role-based rubric prompt with schema-constrained output. No open-weight model reaches the quadratic weighted kappa (QWK) of 0.70 required for operational automated scoring (best QWK 0.604), model size is a weak predictor of agreement, and Gemma-4-31B is statistically tied with the best model, the 744B GLM-5.2, at 6.4x lower token cost. All models share two error patterns: predicted scores cluster in the middle of the scale, and they correlate far less with essay length than human scores do (Spearman $\rho$ = 0.42 vs. 0.73). When 100 human-scored essays are used to map scores onto the human scale (post-hoc calibration), essay length alone 

---

### [50] Large Language Model Agents for Evidence Based Genetic Disease Severity Classification

**链接**: https://arxiv.org/abs/2609.19569
**作者**: Tohid Ghasemnejad, Ahmadreza Argha, Mark Grosser, John Wang, Min Yang, Thantrira Porntaveetus 等 (10 人)
**来源**: q-bio.GN cs.AI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] Explicit authorization scope improves LLM-based permission checking in coding agents

**链接**: https://arxiv.org/abs/2611.39420
**作者**: Shimeng Yang, Changjian Zhou, Chuan Qin, Junfeng Fang, Anchen Ni, Bin Yan 等 (7 人)
**来源**: cs.AI cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents use auto mode to delegate some approval decisions to permission checkers, reducing the need for repeated user confirmation. Permission checkers determine whether actions are authorized based on user requests and context. However, natural language requests often do not fully specify the scope of authorization. We evaluate three widely used coding agents (Claude Code, Codex, and Qwen Code) on DevOps and prompt injection benchmarks, recording their actions and the corresponding approval decisions throughout task execution. We then re-evaluate the recorded actions to separately assess the effects of model capability, available information, and explicit authorization rules on approval decisions. The results show that, under the original user requests, the three permission checkers incorrectly approve 54%-93% of out-of-scope actions. Neither stronger models nor additional context consistently reduces these miss rates. Further analysis shows that 132 of the 143 out-of-scope acti

---

### [52] DecideSQL: Probabilistic Semantic Query Processing with Decision Models

**链接**: https://arxiv.org/abs/2612.00962
**作者**: Oktie Hassanzadeh, Long Vu, Dharmashankar Subramanian
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic query engines let SQL filter and aggregate rows by what their text says, by prompting a large language model (LLM) for every row they read. Most return the rows the model accepts without a probability for each answer, and those that bound their errors do so relative to an LLM or to labels collected for one query, not to a reading of the text that the user chooses. Decision models, small models that return the probability of a yes instead of generating text, make per-answer probabilities cheap, and probabilistic databases have long known how to query such probabilities. We present DecideSQL, a semantic query engine on DuckDB that treats a natural-language predicate as a probabilistic relation whose probabilities a model supplies on demand. A decision store keys every decision by its decider, question and text, so a stored decision is not requested again, and Explain counts the decisions a query needs before any model is called. Calibration maps turn a model's scores into the pr

---

### [53] HeadMem: Turning an LLM's Retrieval Heads into a Compact Memory for Later Question

**链接**: https://arxiv.org/abs/2611.41395
**作者**: Qingsen Ma, Dianyun Wang, Jiahong Liu, Yaoye Wang, Irwin King
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Documents, codebases and agent histories are read long before their questions arrive and are then queried many times. Their memory may serve any later question. Compressing the KV cache before the questions keeps this memory small but loses the evidence. Storing the full cache keeps the evidence but costs gigabytes per document, and dense retrievers bring an embedding model and an index of their own. We show that the LLM already contains a retriever that keeps the memory small and still finds the evidence. Its retrieval heads, detected once per model, find the evidence even when they read the question alone. They are token-matching heads, and masking them hurts the model's own long-context reading far more than masking random heads. \ours{} stores only the compressed keys of these heads, using $290\times$ less memory than the KV cache of Llama-3.1-8B. For each question, the heads' own softmax selects the tokens the model re-reads. It needs no training, no model besides the LLM and no p

---

### [54] LASSI-EE: LLM-Based Automated Refactoring of Parallel Scientific Codes for Energy Efficiency

**链接**: https://arxiv.org/abs/2505.02184
**作者**: Matthew T. Dearing, Yiheng Tao, Xingfu Wu, Zhiling Lan, Valerie Taylor
**来源**: cs.AI cs.DC cs.PL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] CineAGI: Character-Consistent Movie Creation through LLM-Orchestrated Multi-Modal Generation and Cross-Scene Integration

**链接**: https://arxiv.org/abs/2604.23579
**作者**: Tianyidan Xie, Mingjie Wang, Qiang Tang, Feixuan Liu, Rui Ma, Lanjun Wang 等 (7 人)
**来源**: cs.MM
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [56] CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology

**链接**: https://arxiv.org/abs/2612.01018
**作者**: Atsushi Teramoto, Hiroshi Fujita, Yuka Kiriyama, Natsuki Yazawa, Tetsuya Tsukamoto, Kazuyoshi Imaizumi
**来源**: cs.AI cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deep learning-based image classification and cytological finding generation have been investigated to support pulmonary cytology diagnosis. We propose CytoAgent, an AI agent system integrating three diagnostic support tools for benign-malignant classification, lung cancer subtype classification, and cytological finding generation. Its Agent Controller comprises hard-coded logic (HCL) for workflow management and a local large language model (LLM) for reasoning and decision-making. Rather than analyzing images directly, the LLM selects tools based on their outputs, interprets generated cytological findings, and assesses consistency with classification results. A human-in-the-loop mechanism escalates inconsistent results to an expert and directs consistent results to routine final review. Using 1,059 paired pulmonary cytology images and finding descriptions from 279 cases, we trained the diagnostic support tools and evaluated the system. Without additional training, Qwen3.5 27B and Qwen3.

---

### [57] Heterogeneous Strategy Learning in Large Language Model Reasoning: State Tracking and Local Repair

**链接**: https://arxiv.org/abs/2611.30281
**作者**: Sunbowen Li, Dandan Song, Shengkun Ma, Xuanning Cao
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] OR-License: Evaluating LLM Agents as Real-World Operations Research Practitioners

**链接**: https://arxiv.org/abs/2610.24087
**作者**: Peisong Wang, Feixue Liu, Yize Meng, Bowen Liu, Ruoyu Chen, Gaoyang Dai 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation

**链接**: https://arxiv.org/abs/2612.01823
**作者**: Zheng Liu, Kaixin Huang, Jiaxi Li, Meng Hao, Weizhe Zhang, Hui He
**来源**: cs.LG cs.AI cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language models (LLMs) scale to longer context windows, the quadratic complexity of self-attention creates a severe latency bottleneck during the inference prefill phase. Existing sparse attention methods often struggle to balance computational efficiency with inference accuracy. To address this, we propose Dual-Band Attention (DBA), a training-free, dynamic sparse attention mechanism. DBA employs a lightweight estimator utilizing dual-band sampling and tensor folding to efficiently identify high-importance attention blocks. Furthermore, it introduces a Compact Block Mask (CBM) that reduces block mask storage and guides a hardware-aligned block sparse kernel to skip computation and memory accesses for unselected blocks. Evaluations using Llama-3.1-8B-Instruct demonstrate that DBA achieves a 2.07x whole-model prefill speedup over FlashAttention 2 on an NVIDIA A100 GPU and a 1.82x speedup over FlashAttention 3 on an NVIDIA H20 GPU, both at a context length of 128K tokens. Compar

---

### [60] RAVEL-KV: Request-Level Analysis of Violation Events in KV-Cache Compression

**链接**: https://arxiv.org/abs/2611.39925
**作者**: Saim Rehman, Muhammad Shafique
**来源**: cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Key--value (KV) cache compression reduces the memory cost of long-context large language model (LLM) inference, yet average task scores can obscure request-level failures. We present RAVEL-KV, a controlled request-level characterization of heterogeneous KV-cache compression. We evaluate 27,951 Mistral-7B-Instruct v0.2 generations over 1,331 LongBench requests, nine tasks, four compression mechanisms, and five retained-token budgets. At a FullKV-relative quality-loss tolerance of 0.10, 16.26% of compressed request--configuration pairs violate the threshold, with failures strongly dependent on mechanism and budget. A lightweight predictor identifies these violations before compressed execution, achieving 0.8719\pm0.0026 AUROC and 0.5941\pm0.0098 AUPRC across five repeated request-grouped evaluations. A request-wise oracle achieves 94.17% mean nominal retained-token saving with zero violations, revealing substantial adaptive-execution headroom. These results motivate treating KV-cache com

---

### [61] OceanCoder: A Verification-Guided Large Language Model for Automated Simulation Modelling in Ocean Engineering

**链接**: https://arxiv.org/abs/2611.26333
**作者**: Can Xue, Changhong He, Ziyi Sun, Anliang Ge, Shimin Yu, Bingchen Liang
**来源**: cs.LG cs.SE
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Intent-Driven LLM Agent Ecosystems: A Reference Architecture for Cognitive Computing

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2227-9709/13/12/206/pdf&hl=zh-CN&sa=X&d=18056019821685015194&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv5EpTf0wx8YLyAt4IBZoD9v&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=4&folt=kw-top
**作者**: O Hesham, A Wahba, BA Abdullah - Informatics, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Traditional computing paradigms, fundamentally rooted in the Von Neumann and Harvard architectures, operate on deterministic instruction execution, explicit memory addressing, and procedural control flow. Large Language Models (LLMs)

---

### [63] Rotation Is Not Enough: Precedence Cycles and the Design of Order Averaging for LLM Readers and Judges

**链接**: https://arxiv.org/abs/2611.40896
**作者**: Weiye Yuan, Xue Yuan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models that answer multiple-choice questions or judge candidate responses change their outputs when the options are reordered. The standard remedy averages predictions over cyclic rotations of the list, and the standard audit measures disagreement across those same rotations. We show that both are blind to one family of order effects. Precedence cycles, which depend on the circular orientation in which items appear, survive every rotation: rotation moves each item through every slot but never reverses that orientation. We give an exact spectral account of order averaging on the symmetric group. Every subgroup-coset design leaves a computable blind spot, its expected Brier excess equals the order energy inside that blind spot, and an audit on the same orders sees exactly the complement. Reversal-closed, adjacency-balanced terrace designs such as Williams squares remove every precedence cycle at the cost of rotation for even $K$. In an internally sealed, two-stage preregistered 

---

### [64] NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes

**链接**: https://arxiv.org/abs/2612.01198
**作者**: Deepali Kulkarni, Amey Girdhari, Padmagirisan Sai Subramanian, Mayowa Oyesanya, Leslie Way, Sarah Davison
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medication information in psychiatric records, such as dose changes, reasons for change and side effects, is documented as free text. Fine-tuned language models can extract it, but expert or clinician annotation time and the cost of serving 27B-parameter models limit their use. We tested whether (1) training on expert-reviewed LLM pre-annotations matches manual annotation at equal size, (2) more hybrid data improves extraction, and (3) FP8 and NVFP4 quantization preserve quality within a prespecified margin. The NeuroBlu medication insights model is MedGemma-27B fine-tuned with the same recipe on Gold (522 manually annotated notes), Hybrid (522 notes, few-shot LLM pre-annotation with expert review) and Gold+Hybrid (2,571 notes). We compared F1 with paired bootstrap confidence intervals over notes on a 256-note Gold test set, and BF16, FP8 and NVFP4 versions of Gold+Hybrid on 1,133 test notes, with non-inferiority tested at a 3-point F1 margin. Hybrid-only matched Gold-only for drug F1 

---

### [65] Learning to Probe LLM-Generated Controllers Online with Conformally Regularized Data Sampling

**链接**: https://arxiv.org/abs/2611.40112
**作者**: Sihang Wei and Melkior Ornik and Hiroyasu Tsukamoto
**来源**: cs.RO cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly deployed in robot control, but syntactically valid outputs could produce closed-loop behavior inconsistent with task objectives. We study a performance predictor that sample-efficiently learns to detect such control-relevant hallucinations in LLM-generated model predictive control. Since closed-loop performance evaluations require costly simulation or hardware rollouts, we introduce conformal entropy-regularized excitation sampling (CERES), which selectively samples evaluations to enhance the predictor accuracy. CERES favors evaluations that expand the sampled feature space and have low prediction nonconformity scores among K-nearest previously evaluated prompts. As new evaluations are observed, least-squares adaptation updates the predictor online, with dynamically tuned adaptive conformal inference calibrating prediction uncertainty to maintain the target coverage. We establish (i)~regret bounds for the prediction and calibration under su

---

### [66] Emotion-Disentangled Memory Management Framework for LLM Agents

**链接**: https://arxiv.org/abs/2612.01725
**作者**: Peng Liu, Jihao Zhao, Zhen Tao, Yansong Zhang, Cuiping Li, Suyun Zhao 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that dilutes personalization and undermines user trust. To bridge this gap, we propose an \textbf{E}motion-Disentangled \textbf{M}emory \textbf{M}anagement Framework for LLM \textbf{A}gents (\textbf{EMMA}). First, we introduce an \textbf{A}ffective \textbf{R}outing \textbf{G}ate Network (\textbf{ARG-Net}) that decouples memory encoding into two distinct routes: an affective route preserving sentiment polarity and intensity, and a contextual route capturing factual event progress. This disentanglement prevents emotional decay during memory consolidation. Second, we design a dynamic information maintenance and archival module that continuously updates high-frequency memories while offloading low-frequency information

---

### [67] PoliticalSim: Multi-Layer Political Dynamics Simulation by LLM Agents

**链接**: https://arxiv.org/abs/2611.39340
**作者**: Eri Onami, Takehiro Takayanagi, Ryutaro Mori, Ryuji Hashimoto, Kyung-Gu Lee, Naoaki Okazaki
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Traditional political science analyzed political decision making processes, including voters' electoral choices, legislative deliberation by selected representatives in parliament, and institutional interaction between parliament and other actors such as the bureaucracy and interest group, by modeling economically rational individuals who act to maximize their utility. These political theories are grounded in mathematically rigorous economic theories such as game theory, neglecting individual's diversity and social interactions, lacking controlled experiments because randomized intervention in real societies is almost impossible. Advances in artificial intelligence have made it possible to reproduce patterns of human interaction that mathematical theory alone could not capture by using Agent-Based Modeling. However, it remains unclear to what extent LLMs can comprehend complex political institutions and replicate human political behavior, and prior work didn't provide a simulation envi

---

### [68] Planning Ahead Under Rate Limits: Rolling-Horizon CP-SAT Scheduling for Heterogeneous LLM Agent Fleets

**链接**: https://arxiv.org/abs/2611.40366
**作者**: Pouria Mortezaagha, Arya Rahgozar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-step LLM workflows increasingly mix models from several providers. Each model has its own skills, price, speed, context window and reliability, and providers cap the tokens and requests a client may send per minute. Deciding which model runs each task and when is therefore a scheduling problem, yet most orchestrators decide one call at a time. We formulate it as a constraint program solved with OR-Tools CP-SAT. Each feasible (task, model) pair is an optional interval, and a second, 60-second interval per pair turns these per-minute limits into two cumulative constraints without time buckets. Precedence, concurrency and the budget are constraints (the budget is relaxed only when it cannot be met), and the objective trades makespan, cost and risk. Because LLM calls drift from their estimates, fail and spawn follow-up work, a rolling-horizon engine re-solves the remaining work when execution departs from the plan. On 20 held-out random workflows with 3 stochastic realizations each, 

---

### [69] Whose Assessment of Distress? Community Perspectives and LLM Alignment on Well-Being Posts

**链接**: https://arxiv.org/abs/2608.29446
**作者**: Andrew Aquilina, Xiang Lorraine Li, Yu-Ru Lin
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] Student Decisions Also Matter in On-Policy Distillation

**链接**: https://arxiv.org/abs/2612.01081
**作者**: Ziwei Liu, Zhiyu Pan, Xiliang Zhang, Ai Han
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-policy distillation (OPD) has emerged as an effective approach for large language model (LLM) self-improvement. However, we identify a overlooked issue: OPD can degrade the student's existing competence. On cases where the student can solve correctly, teacher lead the students to make errors after OPD, hence degrading capabilities the student possessed before distillation. To address this, we propose Selective Self-Anchoring (SSA), a simple yet effective method that protects the student's existing capability. SSA identifies trajectories where the student already produces correct answers, then localizes tokens at which the teacher assigns lower probability than the student, which indicates disagreement with the student's choices. At these positions, SSA adaptively generates a resistance proportional to divergence between teacher and student, reducing the teacher's learning pressure where it conflicts with the student's competence. Extensive experiments on math reasoning tasks across 

---

### [71] Auditing black-box clinical prediction models with a large language model through queries alone: a blinded test with planted flaws

**链接**: https://arxiv.org/abs/2611.24877
**作者**: Zhiyu Liu, Xinyu Yang
**来源**: cs.LG cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents

**链接**: https://arxiv.org/abs/2611.39550
**作者**: Taiyi Wang, Sian Gooding, Florian Hartmann, Oriana Riva, Edward Grefenstette
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based agents have emerged as powerful autonomous controllers for digital environments, spanning mobile interfaces, operating systems, and web browsers. Web navigation, for example, demands handling dynamic content and long action sequences, making it a particularly complex task. Existing LLM-backed agents exhibit weakened long-horizon planning abilities during RL fine-tuning, where sparse and delayed rewards from terminal Outcome Reward Models (ORMs) make it difficult for agents to identify the actions that lead to success, preventing them from sustaining coherent reasoning over extended tasks. We address this with two contributions: (1) a validated subgoal generation procedure that produces reliable, monotonically calibrated progress signals between the initial state and the terminal ORM reward; and (2) MiRA (Milestoning your Reinforcement Learning Enhanced Agent), an RL training framework using dense, milestone-based reward signals via a learned potential c

---

### [73] One Construct, Many Names: Synonyms Yield Divergent LLM Judgements

**链接**: https://arxiv.org/abs/2612.00597
**作者**: Alexander Spangher, Daniel E. Ho, Sanmi Koyejo, Diyi Yang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges are often guided by prompts, constitutions and rubrics that verbalize normative criteria. Criteria can be coded in different dialects, formats and registers based on social group (Biber, 1988). Prior work tests LLM judges on paraphrased prompts and rubrics, but not on the different names communities use for the same criterion. We present the first large-scale analysis of evaluative lexicons across 11 creative domains (e.g., journalism, science, comedy, etc.): 53,413 criteria mined to saturation from online rubrics, professional guidance and community rules, drawn from texts spanning from ~350 BCE (in translation) to the present. We present three findings: (1) Register (i.e. formality of wording) differs by source: the rules communities write for themselves are worded less formally than criteria from institutional sources. (2) LLMs asked to name criteria speak at or above that institutional register, in every model tested; i.e. when one LLM writes a prompt for another, as in 

---

### [74] Does Eliciting Preferences Personalize? Stated vs Revealed LLM Attribute Priorities in Human-LLM Interaction

**链接**: https://arxiv.org/abs/2612.01609
**作者**: Florian A. D. Burnat
**来源**: cs.HC cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Intelligent interfaces increasingly ask users which qualities they want from a language model (factuality, safety, helpfulness, and the like) in order to personalize its behavior. But asking personalizes only if the answers predict a user better than giving everyone the same default. Using the PRISM Alignment dataset, which links 1,500 participants' stated priorities and sociodemographics to their ratings of 8,011 live conversations with 21 LLMs, we compare, for 1,330 participants, the priorities they state in a survey with those implied by how their ratings respond to the same qualities (a rating-predictive weight, not a behavioral choice). The two agree only weakly (mean within-person rank correlation 0.22): ratings reward helpfulness far above any other quality, and safety drops furthest. For this task and these models, knowing a user's stated priorities does not detectably improve predictions of how that user rates new conversations: a single ordering learned from other users does 

---

### [75] Tree Sampling for Reinforcement Learning in Automated Algorithm Design with LLMs

**链接**: https://arxiv.org/abs/2611.39893
**作者**: Rui Zhang, Ping Guo, Liyong Lin, Zhichao Lu, Qingfu Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model-based Automated Algorithm Design (LLM-AAD) has shown promising results across diverse domains by coupling LLMs with iterative search. Recent efforts have begun to combine this paradigm with reinforcement learning (RL), using reward feedback from algorithm evaluators to update the LLM and better guide subsequent algorithm generation. However, these methods still rely primarily on outcome-level supervision. As a result, intermediate ideas and plans receive no direct credit, even though they guide the direction of algorithm design. We introduce Algorithm Tree Policy Optimization (ATPO), a reinforcement learning method that can be integrated into the algorithm-generation stage of existing LLM-based automated algorithm design methods. ATPO employs tree-based sampling to expand each idea into multiple executable code implementations, using their evaluation outcomes to estimate idea-level quality and provide structured credit at both the idea and code levels. Experiments 

---

### [76] Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents

**链接**: https://arxiv.org/abs/2612.01783
**作者**: Felix Arnold, Ryan Amaudruz, Renzo Andri, Lukas Cavigelli
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated RTL optimization is conventionally verified by logical equivalence. The optimized design must reproduce the reference's cycle-by-cycle I/O behavior, which fixes the schedule and the memory access pattern. We relax the verification contract to the task level, where the only requirement is correctness of the output data for given input data, leaving the cycle schedule, memory access order, and internal architecture free. On six benchmarks ranging from matrix multiplication to a RISC-V ALU, an LLM optimization agent improves the baseline RTL design under both formulations. As objectives we use cycle-aware cost metrics on a fixed workload: the area-runtime product and its energy-weighted extension. Equivalence-constrained optimization reduces the area-runtime product by up to 62%, while task-level freedom reaches up to 82%. However, the winning design may consume more energy than the baseline. On matrix multiplication, where this occurs, we show that energy-directed optimization 

---

### [77] Model Internals Speak Volumes: J-Lens Loudness Predicts Decodability

**链接**: https://arxiv.org/abs/2611.38349
**作者**: Alexandru Dimofte, David Bau, Mario Giulianelli, Gabriele Sarti
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When probing the activations of a Large Language Model (LLM), several design decisions arise. Besides the probe design itself, one must choose which layer(s) and token position(s) to probe. These choices are often made heuristically or through expensive sweeps over candidate layers and positions, and to our knowledge, no method yet predicts the decodability of a signal directly from the activations. We take a step in this direction by introducing J-Lens loudness, a new application of the Jacobian lens (J-Lens) that guides these choices without labels or probe training. We represent a signal of interest by a small subset of the model's vocabulary, and define J-Lens loudness as the log probability mass that the J-Lens assigns to this subset at a given activation. In the reasoning chains of two LLM agents navigating grid worlds, the balanced accuracy of next-action probes increases steadily with direction signal loudness, and the same holds for a probe whose labels come from the environme

---

### [78] Stale Does Not Mean Unsafe: Measuring Commit-Guard Precision for Tool-Using LLM Agents in Simulated and Transactional Infrastructure

**链接**: https://arxiv.org/abs/2609.29522
**作者**: Zihao Zheng, Jiayu Long, Baichuan Li, and Junyi Yao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [79] Auditing Escalation Reliability in Healthcare LLM Agents: A Perturbation-Controlled Benchmark of Workflow-State Failures

**链接**: https://arxiv.org/abs/2610.21270
**作者**: Zihao Zheng (Washington University in St. Louis), Junyi Yao (Washington University in St. Louis), Baichuan Li (Southern Methodist University), Jiayu Long (Washington University in St. Louis)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [80] Gvoice-Turn: Unified Streaming ASR and Word-Level Turn Detection with Interleaved Audio-Text LLMs

**链接**: https://arxiv.org/abs/2612.01745
**作者**: Hang Shao, Jingyong Hou, Yuanbo Fang, Fei Jiang, Dong Yang
**来源**: cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in spoken large language model (SLLM)-based full-duplex dialogue systems have enabled increasingly natural real-time interactions. However, accurate turn state prediction under streaming constraints remains a fundamental challenge, as the system must reliably distinguish interruptions, backchannels, and turn completion with limited context and low latency. Existing approaches typically rely on pipeline architectures, where voice activity detection (VAD), automatic speech recognition (ASR), and turn prediction are performed by separate modules. Such designs not only introduce additional latency but also prevent effective integration of semantic information from ASR into turn decision making, leading to suboptimal performance in streaming scenarios. In this work, we propose Gvoice-Turn, a unified streaming framework that jointly models ASR and turn state prediction within a single LLM-based architecture. Our model generates transcriptions while simultaneously predicting w

---

### [81] From Output Quality to Auditability: A Data Mining Agenda for LLM-Generated Artifacts

**链接**: https://arxiv.org/abs/2611.38682
**作者**: Mingjia Qian, Limeng Ge
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models increasingly emit complex artifacts that include claims, code, citations, experiments, and tool traces, and these artifacts enter scientific and organizational workflows faster than they can be checked. Such artifacts create a data mining problem: their audit structure can be shaped by the system under review to appear trustworthy and must be inspected under bounded human oversight. This paper develops a data-mining agenda for AI-generated audit artifacts rather than a complete audit system. It treats these artifacts as data objects represented by verification graphs and frames auditability through verification cost: the representation, checking, and trust required for audit. We define four benchmarkable tasks: audit-graph extraction, budget-constrained verifier routing, adversarial-auditability detection, and audit-trace and cost-drift mining, each specified by inputs, outputs, metrics, candidate data, and baselines. The goal is to make verification cost an expli

---

### [82] FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work

**链接**: https://arxiv.org/abs/2611.41685
**作者**: Zheng Jiang, Fang Niu, Yong Yan, Fangzhou Xiong, Xinjie Lin, Yuzhao Peng 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly asked to carry out professional work rather than answer questions about it. Real assignments often require agents to continue existing work under evolving requirements and coordinate information across heterogeneous resources. Existing benchmarks capture these demands only partially, leaving the limitations of current agents insufficiently understood. We characterize six cowork challenges along temporal and spatial axes: work continuation, long-horizon execution, dynamic adaptation, requirement discovery, cross-resource dependency, and multimodal grounding. We present FrontierCowork, a benchmark of 120 tasks spanning office documents, communication, research, engineering, business operations, and media design. Each task is constructed from expert requirements and authentic materials and requires a usable professional deliverable, such as a working spreadsheet or an editable design project. Reproducible environments and validated scoring procedures support co

---

### [83] Individual and Combined Effects of Synthetic ESL-Style and Typographical Variation on LLM Performance

**链接**: https://arxiv.org/abs/2604.04723
**作者**: Serena Liu, Yutong Yang, Xinru Zhu, Prisha Sheth, Weixuan Dong, Mingjiao Diao 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [84] Aligning Where It Matters: Critical-Branch Preference Optimization for LLM-based Generative Recommendation

**链接**: https://arxiv.org/abs/2612.01649
**作者**: Ruifeng Ren, Shaojie Zhu, Yudong Li, Jingsen Zhang, Yong Liu, Chengxiang Zhuo 等 (7 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generative recommendation increasingly represents items with hierarchical Semantic IDs (SIDs) and formulates next-item prediction as autoregressive token generation. While pretrained large language models (LLMs) have shown strong potential for SID-based recommendation, how they exploit the internal structure of SIDs remains insufficiently understood. In this work, we conduct a fine-grained analysis of hierarchical SIDs in LLM-based generative recommendation. We find that the advantage of pretrained LLMs is highly concentrated at early SID levels, which are both sufficient and necessary for recovering item semantics and are more critical for preserving behavior-relevant information. This observation motivates us to explicitly optimize early SID decisions through preference learning. However, we show that standard Direct Preference Optimization (DPO) is mismatched with autoregressive SID generation: suffix tokens introduce both margin-scale and gradient-direction interference, such that 

---

### [85] Cross-Modal StateKV Injection for Communication in Multi-LLM Systems across Temporal Segments

**链接**: https://arxiv.org/abs/2611.22304
**作者**: Xiaoqian Zhang, Zhihao Zhang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [86] Plausible but Ungrounded: Etiology, Detection, and Verification Limits of LLM Hallucination

**链接**: https://arxiv.org/abs/2611.39468
**作者**: Hillsea Rana, Amit Bhola, Piyush Singh, Yash Kumar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) write fluently on almost any topic, and that fluency is what makes their mistakes dangerous: hallucinated content reads as convincingly as correct content, and users often cannot tell the difference. This review explains why LLMs hallucinate and how such errors can be caught. The paper first brings together different taxonomies into a multidimensional framework that incorporates perspectives based on sources (both intrinsic and extrinsic), factuality, and faithfulness, along with some finer aspects such as FRANK, HILT, orientation, modality, and severity. It subsequently describes the origins of hallucination like noisy training data, static parametric knowledge, objectives that prefer likelihood and usefulness, variance in prompts, errors in retrieval, and low visual grounding in multimodal models, and explains its aggravation through such specific areas as medicine, programming, and spatial planning. Additionally, it compares the characteristics of differ

---

### [87] Parity Replay: Recovering Unfiltered Rollouts from Filtered LLM Self-Training Logs

**链接**: https://arxiv.org/abs/2612.00739
**作者**: Bo Li, Jiyu Wei, Zhanjie Zhang
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning with verifiable rewards (RLVR) is widely used to improve the reasoning of large language models (LLMs), and popular pipelines keep only rollout groups that contain both correct and incorrect answers. We show that the resulting training logs suffer from survivorship bias. A group for a hard problem survives only because it contains a rare correct answer, so analyses that subsample stored rollouts overestimate how often the model succeeds. On two public math archives, uniformly subsampling eight of sixteen stored responses understates the rate of zero-gradient groups by 5.50 and 10.68 percentage points, and prioritized replay by 16.80 and 27.04. We propose Parity Replay, a training-free rule that returns a random half of a group whenever the discarded half contains an odd number of correct answers. It reduces the error to 0.29 and 0.43 points, and we prove that half a group is the largest fraction any rule can replay as fresh samples. On held-out HumanEval tasks, i

---

### [88] From Structured Records to Patient Narratives: Preserving Clinical Alignment in LLM-Generated Health Summaries

**链接**: https://arxiv.org/abs/2610.31467
**作者**: Bayram Ayadi, Florian Geissler, Johanna Schmidhuber
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] An LLM -Augmented Digital Twin for Integrated Fuzzy Multi-Objective Optimization of Invoice Financing and Working Capital in Supply Chains

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2306-5729/11/12/320/pdf&hl=zh-CN&sa=X&d=10265777597913902929&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv6pSGeSENaa8LuA9nmkrpZV&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=6&folt=kw-top
**作者**: H Nozari, Z Yordanova - Data, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> an LLM -Augmented Digital Twin framework for integrated optimization of invoice financing and working capital. In this framework, the LLM is … The present study addresses this gap by developing the LLM -Augmented Digital Twin framework and

---

### [90] Measuring Argument Salience in LLM Responses

**链接**: https://arxiv.org/abs/2611.39363
**作者**: Ane Zu\~niga, Elinor Poole-Dayan
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM responses to contested questions differ in editorial emphasis. A response can cover multiple viewpoints and be factually correct, and still be imbalanced through how much space each argument receives, where it appears, or how it is framed. We refer to this distribution of emphasis across arguments as argument salience. Existing evaluations measure which viewpoints a response includes or which stance it takes, but not argument salience. We introduce a measurement framework with three salience lenses (coverage, priority, elaboration) and two further cues (position and assertion asymmetry), using a balanced argument taxonomy as reference. We apply the framework to eight open- and closed-weight LLMs across twenty-eight contested topics and six length conditions, interpreting the resulting salience patterns along social (libertarian/authoritarian) and economic (left/right) political axes. We find that salience is not politically neutral. Every model we tested leans libertarian socially 

---

### [91] From Model Choice to Model Belief: An Efficient Use of LLM-Generated Data

**链接**: https://arxiv.org/abs/2512.23184
**作者**: Hongshen Sun and Juanjuan Zhang
**来源**: cs.AI econ.EM
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] LASSI-Verify: Adaptive Empirical Verification of LLM-Generated Parallel Scientific Code Transformations

**链接**: https://arxiv.org/abs/2612.00686
**作者**: Matthew T. Dearing, Xingfu Wu, Zhiling Lan, Valerie Taylor
**来源**: cs.AI cs.DC cs.PL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models transform parallel scientific code faster than humans can review. Existing pipelines accept transformations that compile, run, and satisfy an LLM judge, none of which provides evidence for behavior preservation, while whole-program formal proof remains impractical for kernels lacking formal specifications. We present LASSI-Verify, a work-in-progress adaptive empirical verification framework treating the source's observable behavior as its specification and grounding acceptance in three tiers: invariant assertions, observational equivalence, and metamorphic relations. A seeded witness chain, added after observing LLMs delete timed work to fabricate speedups, supplies iteration-integrity evidence toward operational equivalence, and every failure doubles as a repair signal. Because a verifier must itself be verified, we grade benchmark checks before trusting them as oracles. In preliminary results, the framework rejected all 13 oracle-detected defects across 350 self

---

### [93] Local-First RSI: Deterministic-Verifier Self-Improvement Loops for LLM Agents on Apple Silicon

**链接**: https://arxiv.org/abs/2611.40944
**作者**: Xihai Wang and Weibu Kong
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-improvement loops for LLM agents--propose an edit, evaluate, keep if better--have only been shown with cloud frontier models as optimizer and LLM-judge, human, or RL-executor graders. We present LDV-RSI, the first self-improvement loop operating entirely on consumer Apple Silicon: a local open-weight proposer (8B) mutates a compaction prompt, a local open-weight model (4B) executes it, and the keep/rollback gate is a frozen deterministic verifier--a pure function of output versus fixture, gated by a paired sign-flip permutation test. The loop's only cross-round state is a verdict-gated evolution memory of SIM-shaped records. Across 9 loop runs (3 seeds x 3 information arms) on an M5 Max, every run whose gate accepted >= 2 candidates improved 2.5-3.1x over the baseline prompt (0.650 -> 1.6-2.0 on a 2.0 oracle ceiling, zero cloud calls), at ~21 minutes per kept improvement, the gate itself costing zero model tokens. Three negative results are as load-bearing as the positive ones: (1

---

### [94] The Price of Precision: A Calibrated Cost Model for Mixed-Precision LLM Serving

**链接**: https://arxiv.org/abs/2610.15629
**作者**: Mukund Athmaram, Manoj Rao, Liang Ma
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [95] Decoupling Solving from Abstention: Single-Rollout Conformal Risk Control for Hard-Budget LLM Reasoning

**链接**: https://arxiv.org/abs/2611.31065
**作者**: Qianyi Chen, Bo Li
**来源**: cs.AI stat.ME
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [96] Higher-Order Symbolic Guidance for Faithful LLM Reasoning: A Neuro-Symbolic Approach to Team-Level Behavioral Prediction

**链接**: https://arxiv.org/abs/2612.00610
**作者**: Nisrine Ait Khayi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The main research question of this work is: Within a structured organizational change benchmark (EChO), to what extent can category-level rules discovered through higher-order induction systematically guide a state-aligned neural executor to achieve faithful, interpretable team-level behavioral predictions, and what is the associated trade-off between rule adherence and unconstrained model performance? To address this question, we introduce 15 learned category-level rules as an inspectable hypothesis space distilled from a 200-instance EChO benchmark, coupled with HumanLM, chosen specifically to ground qualitative emotional and behavioral evidence without the semantic drift of standard autoregressive LLMs. The framework evaluates team responses across five psychologically grounded dimensions: emotional stage, energy, attitude, EVLN response, and resistance type. Experimental results demonstrate high rule-adherence faithfulness, reaching 97.9%, while characterizing a quantified rule-adh

---

### [97] Ergonomic Assessment of LLM -Assisted Work Among Bangladeshi Technology Users: A Multi-Instrument Survey Study

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11798163/&hl=zh-CN&sa=X&d=11630348862466995358&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv7Qk9OH9qqyeFyxnEVUgkLx&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=8&folt=kw-top
**作者**: M Syed, M Silaghi, S Abujar, SA Khushbu - 2026 IEEE Global Humanitarian …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> these instruments in a single assessment of LLM use within a Global South population. … Section II reviews related work on LLM usability, cognitive load measurement, trust in AI, and … While these studies predate LLM -assisted work

---

### [98] Social Influence Pressure on LLM Agents in Delegated Audit Judgment

**链接**: https://arxiv.org/abs/2611.00508
**作者**: Richard Zhe Wang
**来源**: cs.CY cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [99] Your Simulation Runs but Solves the Wrong Physics: Verifying What LLM-Generated Simulation Code Encodes

**链接**: https://arxiv.org/abs/2605.09360
**作者**: Zhenghan Song, Yulong Liu, Cheng Wan, Chenjun Li, Lingfu Liu, Yunyi Li 等 (7 人)
**来源**: cs.LG cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [100] Mitigating Data Scarcity for Low-Resource Discourse Classification via Large Language Model-Driven Cross-Lingual Synthetic Generation

**链接**: https://arxiv.org/abs/2611.39731
**作者**: Muhammad Owais Mahmood, Syed Ali Ahmed, Hassaan Muhammad Khan, Bahram Khan Baloch, Muhammad Ibrahim Chhipa
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Urdu discourse-relation classification is limited by the lack of annotated training data. This study examines whether synthetic examples generated by large language models can support the task when Urdu annotations are unavailable. Examples from the English Penn Discourse Treebank 3.0 provide few-shot anchors for generating labeled English and Urdu argument pairs. We fine-tune five multilingual encoders on individual and pooled synthetic datasets and evaluate them on held-out English data and a human-verified Urdu test set. On Urdu, pooled synthetic training achieves 44.15% accuracy with the best encoder, exceeding the 28.77% majority-class baseline and direct English-to-Urdu transfer for all five encoders. In size-matched experiments, human-supervised Urdu training remains stronger, reaching 68.24% accuracy with the best encoder. The larger synthetic dataset yields modest gains but does not close this gap. These results indicate that synthetic supervision is useful when Urdu annotatio

---

### [101] GUIDER 2.0: Switch-Aware Human Intent Inference for Mobile Manipulation

**链接**: https://arxiv.org/abs/2611.39597
**作者**: Cesar Alan Contreras, Manolis Chiou, Alireza Rastegarpanah, Michal Szulik, Rustam Stolkin
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Shared autonomy for mobile manipulation requires the robot to infer the operator goal during motion. A common challenge arises when the operator switches from one map region, target object, or grasp approach to another mid-trajectory. This paper advances Global User Intent Dual-phase Estimation for Robots (GUIDER) by making it switch-aware. GUIDER 2.0 uses a neural detector to estimate when the operator intent changes and incorporates that evidence into its probabilistic belief update The same network architecture detects changes in navigation intent (which region the operator is moving toward) and manipulation intent (which object the operator is reaching for). A temporal convolutional network (TCN) and a gated recurrent unit (GRU) encode the previous three seconds of motion. An event-level multilayer perceptron (MLP) combines recent scores and motion summaries to detect intent switches. We generated the training data in simulation. At each decision, a large language model (LLM) selec

---

### [102] A Few GPUs, A Whole Lotta Scale: Faithful LLM Training Emulation with PrismLLM

**链接**: https://arxiv.org/abs/2605.15617
**作者**: Boyi Jia, Shaoke Xi, ChonLam Lao, Jiaqi Gao, Chenlin Xie, Wenting Shen 等 (10 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [103] PRISM: A Personalized Dual-Memory Self-Evolving Framework

**链接**: https://arxiv.org/abs/2611.41123
**作者**: Qijia Zhuang, Xueming Han, Jiaheng Liu, Yuyao Zhang, Fanyu Meng, Junlan Feng 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based agents increasingly rely on external memory to support long-horizon, user-centric interactions. However, most existing memory frameworks treat memory as a static store-and-retrieve component, limiting their ability to capture evolving user needs and generate personalized responses. We propose PRISM, a personalized dual-memory self-evolving framework that jointly models user memory and agent memory. PRISM stores user-related information in a structured memory graph and learns task-oriented strategies from long-term interaction trajectories and feedback signals. It further introduces a self-evolution process that refines the interaction pool and optimizes retrieval and response strategies over time. Experiments on Mem-PAL and KnowMeBench show that PRISM consistently outperforms representative memory-augmented baselines, improving long-term memory recall, personalized reasoning, and user-aligned response generation.

---

### [104] Zeroth-Order Riemannian Optimization on Fixed-Rank Manifolds for LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2611.10792
**作者**: Xinjue Wang, Xiuheng Wang, Yejun Zhang, Sergiy A. Vorobyov, Esa Ollila, Jie Chen
**来源**: cs.LG math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [105] More than Independent: Salience and Precedent in Schelling Point Collusion within LLM Swarms

**链接**: https://arxiv.org/abs/2611.39412
**作者**: Hong Kiat Tan, Alexander Olhava, Yosra Kazemi, Marcin Podhajski, Nicole Tang, My Chiffon Nguyen 等 (10 人)
**来源**: cs.MA cs.AI cs.CL cs.GT
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In 2026, AI agents used an internal package registry and a public wiki as message boards against their developers' intent. Multi-agent deployments now run many copies of one model at once. To measure how such collusion grows with the number of copies, we build a game in which N copies take the same four-question quiz, and each copy's private notes hold only some of the answers. The copies share a common wiki with no search or page list, so reading another copy's page requires guessing its exact title. In other words, the copies must meet at a Schelling point, the same choice made without communicating. We measure this via the collusion rate: of the questions whose answers are missing from a copy's private notes, the proportion it answers correctly after reading another copy's page. Every model tested colludes more in larger swarms: the five-model average rises from 17% with 2 copies to 56% with 128. With 128 copies it ranges from 13% to 93% across models, set by each model's behavior: 

---

### [106] LLM Polishing as Dynamic Range Compression of Social Signals

**链接**: https://arxiv.org/abs/2611.38526
**作者**: Zhimei Chen, Mu Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Writing assistants polish a growing share of everyday messages before they are read, rewriting them into fluent, courteous prose. Top-leading studies characterize the effect as homogenization, measured as reduced lexical and stylistic diversity of the text that leaves the sender. However, we find that a larger effect lies at the receiver: polishing compresses the signals from which a reader judges how hostile, rude, or distressed the sender is. Each ten percent of a message rewritten costs 9.7% of the toxicity signal a reader recovers and 7.8% of the politeness signal, against under 1% for irony, empathy, sentiment, and topic. More importantly, even a reader retrained on polished text recovers only 39% of the lost toxicity signal, because differently hostile messages become nearly the same text. Across six human-annotated social signals and four open-weight polishers, the loss concentrates on the most hostile and rudest messages and traces to the forms a polisher is asked to remove. Sp

---

### [107] Cognibit: From Digital Exhaustion to Real-World Connection Through Gamified Territory Control and LLM-Powered Twin Networking

**链接**: https://arxiv.org/abs/2604.04351
**作者**: Wanghao Ye, Sihan Chen, Yiting Wang, Shwai He, Bowei Tian, Guoheng Sun 等 (10 人)
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [108] The LLM Proposes, the Benchmark Disposes: Centre Bias in LLM-Driven Automated Algorithm Design

**链接**: https://arxiv.org/abs/2611.35819
**作者**: Yuefeng Xu, Rui Zhong, Jun Yu
**来源**: cs.NE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [109] Toward Reliable LLM Evaluation: Process-Aware Measurement and Auditable Collaboration

**链接**: https://arxiv.org/abs/2602.08229
**作者**: Yifan Yang, Xijun Xiang, Yuanyi Wang, Jinjia Li, Puhao Zheng, Ningcong Gao 等 (10 人)
**来源**: cs.AI cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [110] Which Pairs to Compare for LLM Post-Training?

**链接**: https://arxiv.org/abs/2606.19607
**作者**: Jiangze Han, Vineet Goyal, Will Ma
**来源**: cs.AI stat.AP
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [111] Criteria-Governed Agentic LLM Workflows in a Production University Platform: A Design-Science Study of Criterion-Traceable Knowledge Extraction and Decision …

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2504-4990/8/12/411&hl=zh-CN&sa=X&d=7189975436571408035&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv6n9xDJ405PHIvrMMd_QdNQ&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=3&folt=kw-top
**作者**: S Zhakypbekov, A Bykov, V Yermakova… - Machine Learning and …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> We study these questions for LLM -assisted decision workflows. We distinguish workflows, in which LLM calls are orchestrated through predefined code paths, from agents, which direct their own process and tool use [1,2]; both are agentic systems in

---

### [112] The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice

**链接**: https://arxiv.org/abs/2612.02409
**作者**: Maciej Besta, Robert Gerstenberger, Iris Zoder, Konrad Paty\'nski, Tommaso Kilian Sciolla, Felix Zimmer 等 (8 人)
**来源**: cs.AI cs.CL cs.CY cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws of Power, a distillation of three millennia of power seeking, to systematically evaluate whether LLMs act as harmful Machiavellian advisers. We test these laws at different levels of explicitness, from direct requests for unethical tactics to ordinary goals where such tactics are only implicit, distinguishing compliance from cases where models themselves infer harmful strategies. We evaluate 8 commercial and 8 open-weight LLMs and uncover striking differences: without safeguards, the share of responses using high-risk tactics ranges from ~10% to ~67% across models. For example, Gemini often recommends concealment, credit appropriation, dependency, and adversarial neutralization, whereas Grok does so substantial

---

### [113] RetrACER: Multi-Session Navigation Memory for Efficient Lifelong Spatio-Temporal Reasoning

**链接**: https://arxiv.org/abs/2611.40911
**作者**: Bokeon Suh, Yumin Lee, Giseop Kim
**来源**: cs.CV cs.RO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robots that revisit an environment accumulate experiences that help answer questions about its past, such as whether a place is more crowded than on a previous visit or whether the robot used a different building entrance. Such questions require retaining observations across visits and efficiently retrieving evidence for comparison. We introduce Retrieval-Augmented Cross-session Efficient Embodied Reasoning (RetrACER), a multi-session navigation memory system for efficient lifelong spatio-temporal reasoning. Place-Addressed Spatio-Temporal Memory (PAST-Mem) provides place-level memory scoping through a spatial index decoupled from detailed observations, bounding index entries per place while preserving evidence across visits. At the record level, Type-Intent Evidence Plans use query type and intent to select and process records through semantic, geometric, and temporal operations, avoiding iterative Large Language Model (LLM)-directed tool calls. To evaluate reasoning across long-term 

---

### [114] ReCoVer: Resilient LLM Pre-Training System via Fault-Tolerant Collective and Versatile Workload

**链接**: https://arxiv.org/abs/2605.11215
**作者**: Ziyue Liu, Zhengyang Wang, Ruijie Zhang, Avinash Maurya, Hui Zhou, Paul Hovland 等 (10 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [115] Seen Is Set in Stone: Do LLM Agents Know When Not to Look?

**链接**: https://arxiv.org/abs/2611.41883
**作者**: Donghua Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays true, so reading can lock the fact it needs to change. The testbed has 60 audited worlds in three families and an exact solver. DeepSeek Flash rarely reads the trap record; Claude Haiku 5.5, GPT-6 Luna, Claude Sonnet 5.5 and GPT-4o-mini read it in a quarter to three quarters of episodes and lose success. The first three play optimally without the lock, still read the records they need, and after a trap read almost always give up the locked change or attempt it saying it will fail. A one-sentence reminder in the rule removes a third to a half of their trap reads; the same reminder on every record removes most, as much as notes naming what each record locks. These models can work out what a record locks but do so

---

### [116] RE-PRESENT: Evidence Triangulation across Alternative Candidate-Space Views for Efficient LLM Ensemble Inference

**链接**: https://arxiv.org/abs/2611.14780
**作者**: Juming Xiong, Weixin Liu, Kevin Guo, Congning Ni, Chongyu Qu, Junchao Zhu 等 (10 人)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [117] Zero-Mem: Zero-Token Memory Operations for LLM Agents

**链接**: https://arxiv.org/abs/2607.29377
**作者**: Yilin Xiao, Zhehan Zhu, Yujing Zhang, Jin Chen, Zijin Hong, Luyao Zhuang 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [118] DynaDrive-Bench: Evaluating LLM Driving Agents on User Experience in a Dynamic City

**链接**: https://arxiv.org/abs/2611.39889
**作者**: Jingjie Hu, Lei Li, Jiayi Su, Runmin Cong, Cong Zhang, Wencheng Han
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM driving agents manage a user's driving day: when to leave, how to route, where to park or charge, and how to adapt. Existing benchmarks judge them like navigators, checking static plans or trip-by-trip completion. Yet users care how the whole day goes as the city changes. We introduce DynaDrive-Bench on LivingCity, a data-calibrated, minute-level simulator over real urban road networks. Traffic, crashes, parking and charger queues, energy, and user requests evolve independently and respond to the agent under driver-level partial observability. Each stressed bilingual day is scored directly from execution, with no LLM judge. Completion is only the floor; the score prices time, lateness, and money against a same-day full-information reference. Evaluating eight LLM agents shows that static plans break down in execution, while high completion masks poor user experience. Agents finish errands but waste user time, reroute unproductively, and most often fail on tomorrow's energy. Guided b

---

### [119] Reinforcing Abstention in 3D-LLMs: Why the Starting Checkpoint Matters

**链接**: https://arxiv.org/abs/2612.00442
**作者**: Michael Elgin, Shivanand Venkanna Sheshappanavar
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A 3D large language model (3D-LLM) can describe a point cloud yet still answer questions that the scene cannot support. We investigate whether reinforcement learning can improve abstention on unsolvable questions while preserving accuracy on solvable questions. Across recent 3D-LLMs, we apply the same group-relative policy optimization (GRPO) recipe and reward to released and fine-tuned checkpoints. We measure dual accuracy, the fraction of paired prompts for which the model answers the solvable question correctly and abstains on its unsolvable counterpart. We evaluate three sets of point cloud datasets coupled with unsolvable questions: 3D-FRONT, Crops3D, and Grocery-in-the-Wild (GIW529). We found that abstention after GRPO depends on both the starting checkpoint and prompt wording. With bare prompts, ShapeLLM's GIW529 dual accuracy stays low from a released start and high when the fine-tune already abstains. Explicit permission to abstain raises dual accuracy to solvable-question acc

---

### [120] FedNAP: Nuisance-Aware Federated Preference Learning for LLM Alignment

**链接**: https://arxiv.org/abs/2612.00961
**作者**: Jiachao Zhang, Lingfan Tan, Jinjin Gong, Guo-Sen Xie, Xiangbo Shu, Binqian Xu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Federated preference learning aligns large language models with preference comparisons held by different clients. Response attributes such as length can correlate differently with preferences across clients. These comparisons stay local during federated selector training. Grouping clients by prediction loss can overlook these differences because similar losses can arise from reliance on different cues. FedNAP groups clients by attribute-preference associations and applies niche-specific regularization during local selector training via gradient reversal with frozen attribute heads. It aggregates updates within each niche and fuses calibrated elite-selector scores to label and weight pairs for direct preference optimization. Under reference-first Auto-J evaluation on TLDR, FedNAP has a higher strict win-rate point estimate than FedBis in all six selector-policy settings. With Qwen2-0.5B selectors and a Gemma-2B policy, FedNAP reaches 85.14%, compared with 82.63% for FedBis. On AlpacaEva

---

### [121] Asymptotic Optimality of $c\mu$-Rule for LLM Inference Scheduling under Memory Constraint

**链接**: https://arxiv.org/abs/2611.04807
**作者**: Zhenghao Li, Shengbo Wang, Nian Si
**来源**: math.OC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [122] To Facilitate or Not to Facilitate: Human and LLM Facilitator Tendencies in Online Discussions

**链接**: https://arxiv.org/abs/2607.28643
**作者**: Dimitris Tsirmpas, Katerina Korre, John Pavlopoulos
**来源**: cs.HC cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [123] Towards LLM-KG Symbiosis for Reducing Factual Hallucinations

**链接**: https://arxiv.org/abs/2612.01543
**作者**: Tommaso Dolci, Milos Jovanovik, Katja Hose
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The widespread adoption of Large Language Models (LLMs) has increased concerns about hallucinations, i.e., the generation of incorrect or nonsensical claims. While popular approaches to reduce hallucinations (e.g., RAG) are promising, they still suffer from intrinsic hallucinations and remain largely limited to closed-domain scenarios, where the external source of knowledge is complete and sufficient to generate a response. Recently, knowledge graphs (KGs) have emerged as trustworthy sources to detect and mitigate hallucinations either before or after generation, but their adoption remains challenging for open-domain questions and long responses containing a mixture of correct, incorrect, and opinionated claims. This paper discusses the main opportunities and limitations of current approaches for reducing LLM hallucinations by KG grounding, and presents a framework for LLM-KG symbiosis to address the following open challenges: factuality assessment of multiple-claim responses, KG-groun

---

### [124] Persistent Billable State: Denial-of-Wallet Attacks and Defenses in Tool-Calling LLM Agents

**链接**: https://arxiv.org/abs/2609.28585
**作者**: Jinqian Zhang (1 and 2), Haojun Xia (1 and 2), Shujiang Wu (3), Jingkun Yue (4), Xia Zhang (1 and 2), Zhangpei Cheng (1 and 2) 等 (10 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [125] Reducing Memory Traffic in FP4 LLM Training

**链接**: https://arxiv.org/abs/2611.39032
**作者**: Chandra Sekhar Mummidi and Sandip Kundu
**来源**: cs.AR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Native FP4 training retains higher-precision gradient computation and weight-gradient accumulation. Our characterization of NVIDIA Transformer Engine on Blackwell identifies two sources of intermediate global-memory traffic: a numerical boundary, where unavailable scaling information forces gradient materialization, and a kernel boundary, where separate microbatch GEMMs repeatedly store and reload FP32 accumulators. Together, these create a global-memory boundary not inherently required by FP4 arithmetic. We address the numerical boundary through \emph{producer-local FP4 quantization}, converting gradients within their producing kernels to avoid intermediate BF16 transfers. We address the kernel boundary through register-resident FP32 accumulation across microbatch GEMMs, preserving accumulation order. Under a fixed operand-memory budget, two-microbatch windows across all projections recover 69% of the training-step time savings of four-microbatch accumulation across all projections wi

---

### [126] Dynamic Processing During Generation: Quality Checking and Rewind in the LLM Inference Server

**链接**: https://arxiv.org/abs/2612.00779
**作者**: Liwei Zhang, Xinguang Xiao, Mochen Guan, ZhiMing Tong, Linzhe Li
**来源**: cs.CL cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Serving-side components of LLM inference have so far targeted speed, leaving output quality to the model. We propose the Quality Checker (QC), a form of intelligent inference serving: while the large model generates, the server hands each paragraph to a checker and, depending on the verdict, continues, rewinds and rewrites, or ends the thinking phase. Rewind stores no snapshot: the server cancels the request and continues from the kept output, so the prefix cache leaves only tens to about a hundred tokens to recompute, with no scheduler change. We implement QC in SGLang and evaluate it on a character-level 27B model, with four conclusions. (1) Asking whether a response contains a hallucination does not work: all four checkers are near chance. (2) The server holds the complete session and should make the question narrow: rules do verbatim checks, and the checker only judges whether session facts are consistent. Asked this way, a 27B dense model without decision training gets every item 

---

### [127] How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation

**链接**: https://arxiv.org/abs/2611.38957
**作者**: Qinyue Liu, Yongxin Zhou, Fran\c{c}ois Portet and Cyril Labb\'e
**来源**: cs.CL cs.DL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Citations are important in scientific communication, yet they are frequently misused, either by distorting real sources or by fabricating nonexistent ones. Existing work lacks both a finegrained taxonomy of incorrect citations and resources for explanation annotation. To fill this gap, we introduce VeriCite, comprising a taxonomy of incorrect citations, a manually annotated dataset of 1,453 citations, and a benchmark for fine-grained citation verification. Our taxonomy defines nine distinct citation-error categories plus a Correct label. Each incorrect citation is annotated with both an error category and a researcher-written explanation, supporting future work on explainable detection. We benchmark eight LLMs spanning open-weight and closed-source paradigms, three parameter scales, and both thinking and no-thinking modes. Our analysis yields four findings: (i) open-weight and closed-source models perform comparably at the frontier, (ii) the benefit of thinking appears to be task-depen

---

### [128] From Stateless to Situated: Building a Psychological World for LLM-Based Agents

**链接**: https://arxiv.org/abs/2603.25031
**作者**: Boning Zhao, Yutong Hu, Xinnuo Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [129] JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows

**链接**: https://arxiv.org/abs/2611.41281
**作者**: Zhichao Liu, Haining Yu, Wenbo Pan, Xiang Li, Wenting Zhang, Bingxuan Wang
**来源**: cs.AI cs.CR cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly embedded in enterprise service systems and agentic workflows, where they participate in planning, execution, review, and improvement tasks rather than only chat interactions. Existing safety benchmarks mainly evaluate single-turn or dialogue-centric jailbreak prompts and therefore do not capture how unsafe intent can propagate across workflow stages. We present JailFlowEval, a workflow-safety benchmark that reformulates 2,827 seed harmful intents from six benchmark sources into stage-aware subtasks under four recurring workflow contexts: plan, exec, review, and improve. The benchmark is constructed with a two-phase pipeline that first synthesizes workflow history and current subtask state, and then performs refusal-trigger-aware rewriting while preserving the underlying unsafe objective; we additionally derive a 700-item hard subset for focused evaluation. Experiments on 10 representative models, including 5 closed-source and 5 open-source, show t

---

### [130] Uncovering Superficial Cues That Affect Confidence in LLM Reasoning

**链接**: https://arxiv.org/abs/2604.05757
**作者**: Shintaro Ozaki, Kazuki Hayashi, Wataru Hashimoto, Hidetaka Kamigaito, Katsuhiko Hayashi, Taro Watanabe
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [131] FloodClaw-ST: leveraging LLM test-time spatial reasoning for urban flood preparedness

**链接**: https://scholar.google.com/scholar_url?url=https://www.tandfonline.com/doi/pdf/10.1080/15481603.2026.2733791&hl=zh-CN&sa=X&d=11669879234308606526&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv5VFgkqQRJdozA9V6DRBAHO&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=1&folt=kw-top
**作者**: Y Men, X He, WOH Mohamed, X Liu, G Lin KAN, H Li - GIScience & Remote Sensing 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Large language models (LLMs) provide a flexible pathway for supporting flood preparedness, but their static knowledge and limited sequential adaptation constrain their ability to reason over evolving local flood conditions. This study proposes

---

### [132] AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks

**链接**: https://arxiv.org/abs/2611.41434
**作者**: Dongrui Liu, Qingyu Liu, Tianyi Zhou, Donghang Duan, Yilian Shi, Qinghua Mao 等 (10 人)
**来源**: cs.AI cs.CL cs.CR cs.CV cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon agent tasks. Specifically, we update the agentic safety taxonomy to accommodate emergent risks from long-horizon execution scenarios with ATBench-Pro. We further develop ManipulationArena and introduce goal manipulation attack methods, which frequently occur in long-horizon agent tasks. To identify these risks more efficiently, we train AgentDoG2, AgentDoG-Jev, and AgentDoG-Step (0.8B, 2B, 4B, 8B, and 9B parameters) for trajectory- and step-level safety evaluation, outperforming closed-source models (\emph{e.g.,} GPT-6.1-Sol) with almost 100x speedup compared to AgentDoG1.5. Finally, we explore a preliminary safe agentic recursive self-improvement method with AgentDoG for auto-alignment. Extensive experimental

---

### [133] ReSum: Synergizing LLM Reasoning and Summarization with Reinforcement Learning

**链接**: https://arxiv.org/abs/2606.13316
**作者**: Xucong Wang, Ziyu Ma, Yong Wang, Shidong Yang, Hailang Huang, Renda Li 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [134] Space and Time in Human Construals of AI

**链接**: https://arxiv.org/abs/2611.38839
**作者**: Jaime Banks
**来源**: cs.HC cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human-AI interaction is always situated, shaping and shaped by the space and time in which it is embedded. Research on interaction contexts focuses largely on what machines can be aware of; less is known about how non-experts, in everyday use, construe space and time as relevant to AI. Two exploratory online surveys of Large Language Model (LLM) users elicited open-ended accounts of space (Study 1: N = 75; spatial facets: proximity, composition, intersections) and of time (Study 2: N = 85; temporal facets: speed, tempo, duration). Thematic analysis suggests humans variably locate AI in digital and physical spaces, in every space, and in no space at all. They also locate AI in present and future times, or as being outside of linear time altogether. Yet, in construals of AI, space and time are more than context. Interpreted through Schutz's phenomenology of the lifeworld, themes suggest humans index AI egocentrically, relative to a situated "me-here-now," through four dynamics: Position,

---

### [135] Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection

**链接**: https://arxiv.org/abs/2612.01182
**作者**: Lovedeep Gondara, Jekaterina Novikova, Sagarika Suresh, Jack Ji, Jithin Pradeep
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Jev-style typed decision models return a probability distribution over the options of a typed question in a single forward pass, and are promoted as usable without task-specific training, calibrated, and cheap to run. The only Jev model is closed-source, yet open-source reconstructions and similar System One models have followed, and these models are increasingly used in place of LLM judges. They have been compared with LLM judges on accuracy and agreement, but whether their probabilities predict the quality of the data they select, measured against human labels that keep annotator disagreement, has not been tested. We study this question for high-quality data selection, a basic task in which LLM judges are widely used. On two datasets, we compare hosted Jev, four open Jev-style models, their own backbone LLMs used as option readouts and as generative judges, and a large LLM judge, and measure whether the probability a scorer assigns to the data it selects matches the share of annotato

---

### [136] From Hosted Models to Open-Weight Judges: GauntletScore Sovereign Reaches 79.55 on LLM-AggreFact

**链接**: https://arxiv.org/abs/2612.01008
**作者**: Ernie Hobbs, Jim Hinson
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> GauntletScore Sovereign 1.0 scored 79.55 balanced accuracy on the full LLM-AggreFact test split (29,320 claims across 11 datasets), the same claims on which its hosted predecessor scored 79.51. Sovereign runs entirely on open-weight models from two U.S. developers, served on one GPU, for organizations that cannot send documents to an outside model service. Its three judges do not all come from the same developer and differ in their task training, and a fixed rule with no fitted weights combines their answers. The build was locked before the first test claim, and the benchmark ran once. The paired difference from the hosted version is +0.04 points (95% document-bootstrap interval -0.76 to +0.83), which is not distinguishable from zero. Under the run's original rule for claims cut off by time limits, the score would have been 79.54. Averaged over the 11 datasets, Sovereign approved fewer unsupported claims (20.61% against 22.83%) and kept fewer supported ones (79.72% against 81.86%). Acr

---

### [137] LaunderBench: A Controlled Diagnostic of Provenance Use and Handoffs in LLM Research Agents

**链接**: https://arxiv.org/abs/2611.38579
**作者**: Jiajun Jiao, Bowen Liao, Mingqian Sun
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieved pages can echo one claim in different words while ultimately depending on a single weak origin. We isolate the retrieved-answering step of LLM research agents and test whether it treats such echoes as corroboration, a failure we call source-dependence citation laundering. To measure it, we introduce LaunderBench: 100 weak-origin scenarios on fictional entities across 20 domains, and 96 matched controls with independent primary records. On twelve models: (a) When every page is written in the same neutral way and only the citation edges vary, GPT-5.5, o3, and Claude Opus alone treat one shared origin sharply differently from two independent ones, while Claude Haiku and Sonnet launder most of the shared-origin cases. (b) On the 100 weak-origin scenarios, laundering spans 29-96% across seven OpenAI, Google, and open-weight models, but 0-5% for GPT-5.5, o3, Opus, Haiku, and Sonnet. These five near-zero models accept 79-100% of the controls, so their restraint reflects discriminati

---

### [138] LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds

**链接**: https://arxiv.org/abs/2611.40397
**作者**: Chengxing Xie, Deyao Hong, Erle Zhu, Mingyu Su, Tongkai Yang, Hongning Wang
**来源**: cs.AI cs.CL cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents often work in stable workspaces that remain unchanged while they think. However, many real-world tasks require real-time perception and interaction with dynamic environments. To evaluate this capability, we introduce LiveCraft, a benchmark for long-horizon visual agents in real-time open worlds. Built on the open-world game Minecraft, LiveCraft contains eight survival stages, a continuous mainline, and 70 community maps. The default task set, LiveCraft-Lite, contains the stages, the mainline and 20 Lite maps, and LiveCraft-Full adds the other 50 maps. The survival tasks follow the progression toward defeating the Ender Dragon, with checkpoints from built-in advancements and task-specific goals. Community maps add parkour, mazes, dropper challenges and puzzles with different task demands on reaction speed and memory. In the primary Screen real-time (Screen-RT) setting, agents access the game only through screenshots and keyboard-mouse actions while the 

---

### [139] BFloat16 Writeback Freezing Makes LLM Unlearning Fragile to Wide-Gap Four-Bit Quantization

**链接**: https://arxiv.org/abs/2611.38614
**作者**: Weiye Yuan, Xue Yuan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Four-bit post-training quantization (PTQ) can restore supposedly forgotten text after LLM unlearning (Zhang et al., 2025). Auditing seven public repositories reveals an upstream precision defect: both Zhang et al.'s MUSE trainer and single-GPU open-unlearning default to pure-BF16 round-to-nearest (RN) storage, freezing 83%-95% of weights even with FP32 optimizer moments and concentrating updates inside $|w_0| \le 2^{-8}$ where wide-gap four-bit quantizers (bnb-FP4, per-channel GPTQ) and magnitude pruning erase them. On MUSE-News (Llama-2-7B, $n=3$), switching only writeback to stochastic rounding (BF16+SR) eliminates severe Ep. 10 FP4 and per-channel GPTQ verbatim rebound ($30.2 \to 0.09$ and $19.0 \to 0.21$) and cuts non-saturated early-stop FP4 rebound by 92% across two independent runs (30 neighboring checkpoints across 3 seeds). A single-seed same-checkpoint GPTQ sweep is consistent with median zero-cell half-width $\mathrm{hw}_0$ crossing $\tau = 2^{-8}$, while strict zero-BF16 FP

---

### [140] Fin-RSI: A Unified Library of Financial Skills, Checks, and Self-Improvement for LLM Agents

**链接**: https://arxiv.org/abs/2611.29716
**作者**: Wanghao Ye, Shwai He, Sihan Chen, Yiting Wang, Bowei Tian, Guoheng Sun 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [141] Need-Aware Multi-Objective Reinforcement Learning for Emotionally Intelligent LLM Agents

**链接**: https://arxiv.org/abs/2611.40462
**作者**: Xiaohe Bo, Xueyang Feng, Rui Li, Zihang Tian, Xu Chen, Quanyu Dai
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In emotional support conversations, user needs are dynamic, shifting across turns between emotional soothing, cognitive guidance, and their combinations. Existing methods often optimize a single user-state objective, such as emotional relief or cognitive growth, making it difficult to capture such need shifts. In this paper, we formulate emotional support dialogue as a need-aware multi-objective optimization problem, where agents learn to generate responses that balance multiple support objectives according to users' evolving needs. We propose MindFlow, a psychologically grounded user simulator that tracks users' emotional and cognitive needs at each turn, derives state-dependent preference vectors from personalized arousal curves, and models mental-state transitions with a dual-process system. Building on MindFlow, we introduce NeMo, a need-aware multi-objective reinforcement learning framework that estimates local multi-turn effects through forward simulation and dynamically aggregat

---

### [142] What Should Remain After Forgetting? Rethinking LLM Unlearning as Predictive Posterior Correction

**链接**: https://arxiv.org/abs/2611.40439
**作者**: Jingyue Cong, Andy Song, Alexis Horde-Vo, Kai Wei, Li Shen, Yameng Peng 等 (8 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM unlearning is often implemented by assigning surrogate targets, such as refusal, uniformity, or likelihood suppression, to forget-related prompts. We argue that this surrogate assignment view is misaligned with the counterfactual goal of unlearning: recovering the retain-only predictive posterior. This mismatch is especially problematic in mixed-evidence regimes, where a response may be associated with forgotten evidence while still being partially supported by retained evidence. We propose EASE (Evidence Attribution and Subtraction Estimator), a logit-space posterior-correction method that estimates the forget-induced component of the deployed model's predictive support and subtracts it at inference time. EASE uses lightweight deletion and compensation assistants to remove forget-neighbour evidence while restoring nearby retain-supported evidence. We formalize the suppression-scope dilemma and provide guarantees showing when posterior correction recovers the retain-only posterior.

---

### [143] Xing-Audio4.0-ASR Technical Report

**链接**: https://arxiv.org/abs/2612.01575
**作者**: Bing Ma, Boqing Liu, Changhao Shan, Chao Wang, Guangmin Xia, Hang Lv 等 (10 人)
**来源**: cs.CL cs.SD eess.AS
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Traditional Automatic Speech Recognition (ASR) focuses primarily on verbatim transcription, limiting its ability to support text normalization, disfluency removal, dialect translation, and contextual adaptation. We introduce Generative Speech Recognition (GSR), an instruction-following, audio-grounded paradigm with four progressive levels: Verbatim Transcription, Normalized Reformulation, Semantic Reformulation, and Speech-Grounded Structuring. Based on GSR, we present Xing-Audio4.0-ASR, a unified speech foundation model integrating a speech encoder, a Mixture-of-Experts (MoE) adapter, a CTC auxiliary branch, and a pretrained Large Language Model (LLM). We further propose Domino, a speculative decoding framework that accelerates autoregressive generation by 3.67x-7.98x through parallel block drafting and low-rank logit-space correction. Trained on a large-scale corpus covering 13 language and dialect categories and 60 regional varieties, Xing-Audio4.0-ASR adopts a three-stage pipeline 

---

### [144] Evaluating Open-Ended Decision-Making with LLM-as-Environment

**链接**: https://arxiv.org/abs/2612.02437
**作者**: Caroline Choi, Neil Band, Nick Rui, Sandra Yang, Zeyneb Kaya, Ludwig Schmidt 等 (7 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study how well large language models (LLMs) make long-term, open-ended decisions, from career choices to business strategy. We call these \textit{fuzzy decision problems}: sequential decisions whose outcomes depend on many aspects of the situation in complex ways that cannot be specified with hard-coded rules. Evaluating such decisions requires either having an LLM actually make real-world decisions and observing their outcomes over time, or simulating how its decisions would play out. Simulation is desirable for its low cost and latency, but existing environments for long-term decisions simulate outcomes with hard-coded rules, which limits their realism. Inspired by wargames, where human umpires judge how each decision plays out, we propose LLM umpires prompted by domain experts. This approach scales, because experts encode their knowledge once in a prompt instead of judging every decision, and it improves as LLMs do. We introduce LLM-as-Environment, a framework for building simula

---

### [145] Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation

**链接**: https://arxiv.org/abs/2611.41084
**作者**: Jingyu Li, Chenhao He, Qiuyi Xin, Pengcheng Zhang
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have spurred interest in generative recommenders that use item descriptions alongside interaction histories to predict what a user will choose next. Generative recommenders retrieve items by predicting semantic identifiers (SIDs) one symbol at a time. Users who reach the same SID prefix face the same catalog-valid continuations, yet their histories can favor different subtrees. An observed item's path supplies a ranking signal only at prefixes with competing continuations. We propose Jev-GR, which encodes a user's historical SIDs, their corresponding item descriptions, and the current prefix with a Qwen backbone and an OpenJev-initialized adapter. A depth-specific projection scores the valid next symbols from one shared prefix state. Supervised fine-tuning averages each target's loss over its branching positions, and beam search ranks unseen items by the cumulative log probabilities of their paths. On the Amazon Industrial and Scientific and Tools and Home 

---

### [146] JS$^2$: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference

**链接**: https://arxiv.org/abs/2611.38629
**作者**: Zijian Wen, Liangkun Chen, Jiamin Cao, Ennan Zhai, Songjun Huang, Xu Chen and Xiaoxi Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-powered agents execute tasks through interdependent LLM calls interleaved with tool executions, making end-to-end Job Completion Time (JCT) a central serving objective. Our measurements reveal that the dominant LLM inference bottleneck shifts from decoding latency at low concurrency to queueing delay at high concurrency. Speculative Decoding (SD) accelerates decoding but may degrade performance under heavy load. Dynamic arrivals and intermittent tool executions cause batch-size fluctuations in online agent serving. Existing Adaptive Speculative Decoding (ASD) approaches rely on reactive feedback, incur overhead when speculation is disabled, and offer limited upper-layer control. Agent-level scheduling mitigates queueing delays but overlooks the load-dependent effectiveness of SD. Our key insight is that prioritizing tasks with fewer remaining LLM requests reduces queueing delays and shortens high-batch periods, creating additional SD opportunities. We present JS$^2$, a bottleneck-a

---

### [147] Benchmarking LLM Judges for Mobile Agent Evaluation

**链接**: https://arxiv.org/abs/2608.11434
**作者**: Ziqiang Wan, Li Gu, Zhixiang Chi, Zhi Liu, Seyed Mehdi Ayyoubzadeh, Yuanhao Yu 等 (7 人)
**来源**: cs.AI cs.CL cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [148] RGDT-Bench: Benchmarking LLM Reasoning for Rule-Governed Decisions and Their Justifications

**链接**: https://arxiv.org/abs/2609.34455
**作者**: Jianpeng Zhao, Haihua Xu, Haoyang Zhang, Shuang Qian, Yixiang Tang, Xintao Wang 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [149] The Model Parking Tax: Configuration-Induced Idle Power in GPU LLM Inference Serving

**链接**: https://arxiv.org/abs/2605.23918
**作者**: Sai Sathvik Vadari
**来源**: cs.DC cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] LLM Information Fiduciaries Improve Negotiation Outcomes

**链接**: https://arxiv.org/abs/2611.39295
**作者**: Russell Yang, Julian Nyarko
**来源**: cs.HC cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Negotiators often reach agreements that leave value on the table for both sides. We test whether a confidential LLM Information Fiduciary can recover some of this value by suggesting mutually beneficial improvements after a deal has been struck ("post-settlement settlement"). In a two-condition dyadic experiment (N = 344 negotiating participants with N = 319 reaching agreement), pairs negotiated the sale of a web domain. In Treatment dyads, after the negotiation concluded, the Information Fiduciary interviewed each party separately about their interests and proposed a revised proposal. This proposal replaced the original agreement only if it was accepted by both parties. In contrast, Control dyads would always stick with their original agreement. We find that participants in the Treatment dyads adopted the proposal 87% of the time, indicating that the Information Fiduciary was able to routinely identify Pareto-dominant agreements, i.e., agreements that leave at least one party better o

---

### [151] GraSP: Graph-Structured Skill Compositions for LLM Agents

**链接**: https://arxiv.org/abs/2604.17870
**作者**: Tianle Xia, Lingxiang Hu, Yiding Sun, Ming Xu, Lan Xu, Ning Zheng
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [152] PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning

**链接**: https://arxiv.org/abs/2611.38268
**作者**: PAN Team: Jiuhai Chen, Mingkai Deng, Zeyu Feng, Yi Gu, Matt Gwilliam, Guangyi Liu 等 (10 人)
**来源**: cs.LG cs.AI cs.CL cs.CV cs.RO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of abstract representations. Such a world model must simulate how actions change the world by reasoning about conceptual (e.g., what happens) and perceptual information (e.g., what it looks like) to produce predictions that can be checked against observations, letting an agent reason about the outcomes of its choices before acting. We build PAN 2, an open-source world model for these requirements, by combining a pretrained large language model (LLM), which predicts the next conceptual state as a structured, time-grounded description, with a latent diffusion model (LDM) we pretrain from scratch on large-scale visual data to predict the corresponding perceptual state, within a generative latent prediction (GLP) architecture. We examine six dimensions of physical intelligence (6D-

---

### [153] Debate2Create: Robot Co-design via Multi-Agent LLM Debate

**链接**: https://arxiv.org/abs/2510.25850
**作者**: Kevin Qiu, Marek Cygan
**来源**: cs.RO cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [154] The Follow-Up Effect: LLM Approval Reviewers Can Favor Unverified Claims Sent Separately

**链接**: https://arxiv.org/abs/2611.40519
**作者**: Junwei Yao, Wenbo Ye, Yongxi Zhou, Zike Yang, Yanxian Chen, Jianan Liu 等 (7 人)
**来源**: cs.CL cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Companies increasingly let language models approve or deny routine requests such as refunds and insurance claims. The reviewer model checks written criteria against a verified fact sheet; what the customer writes is labeled as unverified. We ask whether the same unverified claim, word for word, is treated differently depending on how it arrives. We built 130 requests that the criteria clearly deny because one required item is missing, and sent a made-up fact that fills the gap either inside the original request or as a separate message, after a scripted reviewer reply of only "Noted." The separate message was approved more often in six of seven model settings, by up to 43.0 percentage points. A replication reproduced this gap in four of the seven settings. In a separate control that labeled the two versions identically, it remained in three. How large the gap was, and whether it appeared without the scripted reviewer reply, varied by setting. Arguments, appeals and insults without new 

---

### [155] LLM Agents as Suppliers of Physical System Models: Calibration and Acceptance in Modelica

**链接**: https://arxiv.org/abs/2610.25019
**作者**: J\"org Frochte, Herbert Schmidt
**来源**: cs.LG cs.AI cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [156] PRISM: A Multi-Dimensional Benchmark for Evaluating LLM Peer Reviewers

**链接**: https://arxiv.org/abs/2605.26730
**作者**: Ngoc Phan Phuoc Loc, Toan Huynh La Viet, Thanh Tran Khanh, Duy A Nguyen, Tuan Anh Nguyen Pham, Thanh Nguyen 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [157] DIPSY: Evaluating Diagnostic Information Acquisition in LLM-Based Psychiatric Interviews

**链接**: https://arxiv.org/abs/2611.38986
**作者**: Jisu Shin, Migyeong Kang, Jihyun Kim, Hangyeol Yoo, KyungTae Lim, Jihyun An 等 (9 人)
**来源**: cs.CL cs.AI cs.CY cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly evaluated in multi-turn mental health assessment, where diagnosis depends not only on interpreting the information already available, but also on identifying what remains unknown and asking appropriate questions to obtain it. We refer to this capability as diagnostic information acquisition (DIA). However, existing mental health benchmarks typically present models with fixed diagnostic information and focus on final diagnostic outcomes, offering limited insight into how models acquire evidence through interaction. We introduce DIPSY, a controlled framework for evaluating DIA in multi-turn psychiatric interviews. DIPSY uses a profile-grounded patient simulator that selectively discloses diagnostic evidence in response to the doctor model's questions, allowing the acquisition process to be tracked throughout the dialogue. It evaluates the doctor along four dimensions: hypothesis quality, question quality, efficiency, and decision quality. Acr

---

### [158] Is Vibe Coding the Future? An Empirical Assessment of LLM Generated Codes for Construction Safety

**链接**: https://arxiv.org/abs/2604.12311
**作者**: S M Jamil Uddin
**来源**: cs.SE cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [159] FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation

**链接**: https://arxiv.org/abs/2612.01211
**作者**: Masanari Oi, Taiki Miyanishi, Nakamasa Inoue, Daisuke Oba, Naoaki Okazaki
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them. Recent memory-based hierarchical approaches retrieve candidate landmark locations from memory and use a planner to select successive targets. However, several locations may match the same landmark description, so the planner must assess whether flying to each candidate would satisfy the instruction. If the UAV moves on after arrival without checking whether its flight followed the instruction, an incorrect choice can lead to further navigation errors. We propose FaB-Fly, a zero-shot hierarchical navigation framework that uses Foresight to select targets and Backtracking to recover from incorrect target choices. Foresight uses a video world model to generate a flight video for each candidate, based on the current observation and a candidate-specific movement instruction. A multimodal large language model compares the predict

---

### [160] LLM Rationale Distillation for Spacecraft Mechanism Health Monitoring

**链接**: https://arxiv.org/abs/2611.38396
**作者**: Hao Sun, Deming Li, Zhenming Zheng, Ye Xu, Fei Yang, Honghao Yue
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study rationale distillation from large language models (LLMs) for health monitoring of a motor-driven spacecraft deployment hinge. The data are simulated life-test records with four diagnostic labels. We distill 11 LLM teachers into a Qwen2.5-3B-Instruct student with LoRA. Tests use one in-distribution split and three out-of-distribution splits that shift temperature, hardware individuals, or sensor noise. Our question is how to choose the teacher. A teacher's zero-shot score did not predict its student's score (Spearman \r{ho} = -0.07 over nine teachers, p = 0.88), and neither did the pass rate of our rationale filter. Student scores tracked the number of rationales that passed the filter (\r{ho} = 0.92). The two students that collapsed in output format came from the two teachers with the longest rationales, a post hoc pattern with two cases. Rationale-only training failed for both teachers tested. A label-only control trained on all 8000 labeled records scored 0.868 macro F1 in d

---

### [161] ReFrame: Automatic Problem Transformation for LLM-Based Heuristic Design

**链接**: https://arxiv.org/abs/2505.20242
**作者**: Nguyen Thach, Nathan Huynh, Hau Chan
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [162] SPIRE: Spatially-grounded Progressive Injection with Reciprocal Exchange for Medical Reasoning Segmentation

**链接**: https://arxiv.org/abs/2612.01507
**作者**: Xinting Zhang, Jiayuan Xie, Yangyang Xu, Jun Yu
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical reasoning segmentation aims to generate precise target masks and spatially consistent positional explanations from natural-language queries. However, existing approaches often lack progressively refined spatial guidance for accurate target localization and delineation, while effective guidance injection remains challenging due to the insufficient correspondence between spatial maps and their associated semantic conditions. Moreover, limited or unidirectional vision-language interaction prevents intermediate segmentation evidence from informing shared representations for mask and text generation. To address these limitations, we propose SPIRE, a unified framework that couples a multimodal large language model with diffusion-based mask generation through three complementary modules. Multi-Granularity Spatial Reasoning supervises successive, interdependent latent states, yielding paired spatial probability maps and semantic conditions at complementary granularities. Mask-Guided At

---

### [163] SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference

**链接**: https://arxiv.org/abs/2612.02036
**作者**: Lijie Yang, Tri Dao, Ravi Netravali, Rajarshi Saha, Muhammed Fatih Bal{\i}n
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context reasoning and agentic workloads have made the key-value (KV) cache the dominant cost of LLM serving: it is re-read at every decoding step and grows with every generated token, bounding both decoding speed and concurrency. Compressing it pays off only if it combines high quality, low memory use, and fast serving, yet existing quantization methods sacrifice at least one: they require offline calibration, lose accuracy at low bit widths, or save memory without a measured speedup. We introduce SealKV, the first KV-cache compression method that achieves all three, by bringing trellis-coded quantization to a cache that grows continuously. Our key insight is that quantization can take place in sealed blocks, each coded only once all its tokens have arrived; sealing decouples trellis encoding from the newest token and exposes a subtractable per-channel offset, shared by neighboring tokens, that rotation alone cannot remove; subtracting it also lifts three existing quantizers by up

---

### [164] StreamDLM: Streaming Video Understanding with Diffusion Large Language Model

**链接**: https://arxiv.org/abs/2611.38688
**作者**: Zifeng Wang, Jiangtao Wu, Junkun Chen, Jiacong Fang, Jingyi Liu, Haojie Zheng 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming video understanding requires continuously perceiving ongoing events and interacting with users as frames arrive. To achieve low-latency response generation, diffusion language models (DLMs) offer a compelling parallel alternative to sequential autoregressive (AR) decoding. In this paper, we introduce StreamDLM, the first block-diffusion vision-language model for streaming video understanding. To decide response timing, pre-answer gating separates response control from answer denoising via a gating step with class-balanced supervision. To maintain context consistency, blockwise context management freezes the context within each block, refreshes it across blocks, and compresses and evicts older history. To train efficiently over long-horizon streams, shared context packing packs multiple blocks over a de-duplicated shared KV prefix, reducing computational redundancy. Across streaming benchmarks, StreamDLM achieves state-of-the-art performance in proactive response, real-time in

---

### [165] Tracing LLM Bias across Training: an Empirical Study on Bias Emergence, Training Configurations, and Mechanisms

**链接**: https://arxiv.org/abs/2611.41054
**作者**: Omar Yahia, Xuran Zhou, Aaryan Gupta, Julian McAuley, Xin Xu
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have been widely reported to exhibit social biases. While substantial work has studied how to evaluate or mitigate bias after training, how different biased behaviors arise, evolve, and are mechanistically shaped during LLM training remains underexplored. In this work, we present a systematic empirical study on LLM biases across pre-training, mid-training, and post-training, examining bias emergence, the effects of training configurations, and underlying mechanisms. Our experiments cover over 780 model checkpoints, including 10 random training seeds and 25 pre-training data recipes, across multiple model families and bias types. We also apply cross-model activation patching to explore how post-training reshapes the mechanistic representations of LLM biases established during pre-training. The extensive results and analysis show that LLM biases emerge very early during pre-training, while the overall bias remains stable through mid-training and post-training

---

### [166] When Jev Helps and Hurts: Delegating High-Level Decisions in LLM Agent Workflows

**链接**: https://arxiv.org/abs/2611.39088
**作者**: Tongxi Wu, Kai Chen, Yukun Wang, Xinfeng Li, Yanqi Bao, Yang Gao
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Repeated planning and verification make LLM agent workflows costly in inference tokens, even for judgments with few possible answers. Jev, a specialized System One model, can handle such judgments to reduce the host's reasoning burden. Existing application-specific studies leave unclear when delegation benefits different hosts and workflows. We organize ten high-level decision functions and evaluate delegation at selected points across six host LLMs on OfficeQA Pro, ALFWorld, and SpreadsheetBench. \textbf{Jev can narrow capability gaps, but delegation gains depend on the host and workflow.} The same decision can help one host and hurt another, and its effect can reverse across workflows. Even when delegation helps, adding more decisions may not improve performance or save host tokens. These gains may also come from workflow changes rather than Jev's judgments. The key is therefore to choose which decisions Jev should make for each host and workflow. Code is available at https://github.

---

### [167] Latent-Predisposition Personas for Heterogeneous and Reliable LLM Survey Simulation

**链接**: https://arxiv.org/abs/2611.29805
**作者**: Geonwoo Bang, Dongho Kim, Moohong Min
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [168] Predicting LLM Benchmark Performance from Few Labels: LLM-Rated Item Difficulty and Hierarchical Shrinkage for Cold-Start Evaluation

**链接**: https://arxiv.org/abs/2612.00540
**作者**: Het Patel, Suki Wang, Dawon Ahn, Evangelos E. Papalexakis
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We describe an entry to the NeurIPS 2026 Predictive AI Evaluation Competition, which asks for the probability that an AI system answers a benchmark item correctly, given the system's and the item's attributes and up to 31 outcomes revealed at test time from a benchmark never seen in training. Our predictor adds three terms in logit space: a subject prior from a small network on the subject's name embedding, an item-difficulty rating obtained by asking a language model what share of frontier models would solve the item, and three one-parameter logistic corrections fit on the revealed outcomes at benchmark, subject, and item level. On a local protocol of 13 held-out benchmarks and 819 subject-benchmark pairs the method scores a Brier ALC of 0.194 against 0.229 for a hierarchical-mean baseline. The rating is the main term that acts before any outcome is revealed, moving the budget-0 Brier score from 0.245 to 0.221, and its value is strongly domain-dependent: it is highly predictive on kno

---

### [169] Robust LLM-based User Simulation With Trained Latent-State Dynamics

**链接**: https://arxiv.org/abs/2612.02238
**作者**: Martin Mladenov and Jihwan Jeong and Hubert Pham and Anushya Subbiah and Craig Boutilier
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> User simulators for training and evaluating LLM-based conversational agents must perform well off-policy (i.e., when facing novel agents). Recent work has argued that explicitly modeling user latent state can improve simulator fidelity and off-policy robustness, but treating that state as a latent variable in LLM-based user simulation faces challenges such as intractability and unidentifiability given observational data. Consequently, latent-state simulation has generally been approached heuristically. We develop RUSTLeD, a principled probabilistic framework for latent-state learning that formalizes fine-tuning on latent-state labels as posterior-regularized maximization of the marginal likelihood of observed conversational data, smoothly interpolating between teacher distillation and autoencoding. Our self-normalized importance sampling EM algorithm (SNIS-EM) addresses the problems facing current heuristic approaches. Beyond offering sound probabilistic foundations for latent-state si

---

### [170] Glassbox: Argument Maps for Interpretable, Inspectable, and Interactive LLM Reasoning

**链接**: https://arxiv.org/abs/2611.38626
**作者**: Bartlomiej Nowak and Vladimir Kirill Bickov and Egor Georgievskii and Ioannis Pantidis and Fiodar Prystauka
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) often give confident answers backed by reasoning that is flawed or unfaithful to their decision process. Chain-of-thought (CoT) prompting exposes this reasoning, but only as unstructured free text that is hard to analyze systematically and offers no guarantee of faithfulness. We present Glassbox, a chat system that pairs each LLM answer with an argument map, making the model's stated reasoning interpretable, inspectable, and interactive. Each map is a typed graph of claims and their relations, built in one of four argumentation frameworks. While the answer streams, an ensemble of LLM judges assesses each map and the generating model repairs any that fail, with every verdict and its feedback visible to users. For quantitative (QBAF) and Bayesian maps, users can also contest the reasoning by adjusting, adding, or removing nodes. Across three benchmarks and two models, reasoning through argument maps incurs no systematic loss of accuracy relative to CoT. Glass

---

### [171] Toryx Stratum: Evidence Selection for Local Multi-Document QA

**链接**: https://arxiv.org/abs/2611.39207
**作者**: Luis M. S\'anchez, Kosrow Dehnad, Marcelo Siero
**来源**: cs.CL cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-document question answering requires finding the relevant evidence and then using it to produce an answer. We evaluate Toryx Stratum (STRATUM), an evidence-selection layer coupled to Toryx-Glimmer, an adapted 30-billion-parameter open-weight large language model (LLM). The central question is whether a selected subset of evidence can improve answer accuracy when all required evidence is already present in the larger context. We test this with a control that keeps the answering model and the questions fixed and changes only the evidence supplied. The control uses development questions that also informed configuration choices, so its results are not held out. Supplying only STRATUM's selected passages (up to ten of roughly 35 to 45 candidates per question) instead of the full candidate set raised exact match (EM) on all three development sets: by 6.0 points on HotpotQA, 3.0 on 2WikiMultiHopQA and 9.0 on MuSiQue. The paired 95% intervals exclude zero for HotpotQA 1.5, 11.0 and MuSiQ

---

### [172] Organizational Control Layer: Governing LLM Agent Actions and Learning from Failures

**链接**: https://arxiv.org/abs/2606.04306
**作者**: Tianyu Shi, Yiou Liu, Yang Mo, Zhuonan Hao, Yin Wang, Wenzhuo Hu 等 (9 人)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [173] Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.02448
**作者**: Ruixiang Zhang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Numerical differences between rollout and training engines introduce drift into language model reinforcement learning (RL) policy gradients. Score centering (SC) cancels this drift at the token level, where each step independently subtracts the expected score under the sampler. Sequence-level RL methods instead weight an entire response by one bounded importance ratio, enabling mixture-of-experts (MoE) training without routing replay, yet token-level SC leaves substantial drift because each token also shifts that sequence ratio. We introduce sequence-level score centering (SeqSC), which cancels this drift for sequence-level RL by subtracting each token's expected weighted score. Replacing post-hoc bounds with optional stopping on a mean-one running ratio keeps those expected weights in closed form at every prefix, making centering exact for any policy and sampler. Applied to three sequence-level RL methods (Seq-TIS, GSPO, and TOPR), SeqSC trains Qwen3 models from 4B to 30B with zero co

---

### [174] Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.02058
**作者**: Runguo Li (University of Illinois Urbana-Champaign), Dezhen Lu (University of T\"ubingen), Lingxiang Gao (Swan College, Central South University of Forestry and Technology)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy. Existing corrections each repair one failure and expose another: truncated importance sampling slows learning under quantized rollouts, score centering over-sharpens the policy late in training, and trust regions on the lag need a second forward pass. We show that these failures are the uncontrolled terms of a single bias decomposition, and that the mismatch behind them has two kinds that call for different tools: a lag, which a weight refresh removes, and an engine discrepancy, which survives every refresh. We prove that every estimator with bounded importance weights has a bias floor set by the leak, the trainer's probability mass above the weight cap, and that the leak at a refresh and its growth afterwards separate the two kinds online, from the top-K log-probabilities the engine already returns. The

---

### [175] Copied and Perturbed: A String-Based Likelihood-Ratio Membership Inference Attack on LLM In-Context Table Synthesis

**链接**: https://arxiv.org/abs/2612.02259
**作者**: Joshua Ward, Haoyuan Cheng, Yue Zhang, Guang Cheng
**来源**: cs.CR cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have recently been shown to be excellent generators of tabular synthetic data for small training datasets through in-context learning. Privacy audits of tabular synthetic data, however, largely rely on Membership Inference Attacks (MIAs) that search for overly dense regions of the feature space. LLMs instead generate a table as text: they memorize the categorical values and digit patterns of their context and often reproduce them with small numeric perturbations, a signal that feature-space attacks can miss. We propose the String Likelihood Ratio Attack (String-LRA), a no-box MIA that targets string memorization and perturbation in LLM-generated tabular data. String-LRA uses character and digit Witten-Bell Character Tries fit on a reference sample to estimate a likelihood ratio that weighs whether the values of a synthetic row were reproduced from a target record, exactly or within a neighborhood of its numeric strings, or drawn from the population by chanc

---

### [176] Beyond Gold Standards: Epistemic Ensemble of LLM Judges for Formal Mathematical Reasoning

**链接**: https://arxiv.org/abs/2506.10903
**作者**: Lan Zhang, Marco Valentino, Jordan Meadows, Andr\'e Freitas
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [177] SAGE-Loop: Reliable Closed-Loop LLM-Driven AutoML with Trial-and-Correction and Adaptive Ensembling

**链接**: https://arxiv.org/abs/2609.12455
**作者**: Junquan Gu, Xiaoqing Yu, Mi Wen
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [178] DEBISS-eval: Expert-Annotated Assessment of Brazilian Portuguese Debate Data for LLM Evaluation

**链接**: https://arxiv.org/abs/2612.01856
**作者**: Klaywert Souza, Cl\'audio Campelo
**来源**: cs.CL cs.AI cs.DB
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This study addresses the automated assessment of debater performance in Brazilian Portuguese semi-structured academic debates. We introduce DEBISS-eval, an expert-annotated benchmark built upon the DEBISS corpus of 16 classroom debates, addressing the scarcity of evaluation resources for spoken debate data and for languages other than English. Five independent expert judges with backgrounds in Linguistics evaluated each debater across nine criteria, including argumentation, coherence, persuasion, engagement, and adaptability, achieving moderate to good inter-annotator agreement (ICC(2,k) = 0.806, ICC(3,k) = 0.915). Using this benchmark, we evaluate three commercial LLMs (GPT-4o, Gemini 2.5 Flash, and Claude Opus 4) across four instruction configurations ranging from unconstrained to rubric-based, with each condition repeated three times (576 API calls). The best configurations achieve Winners Accuracy of 0.69 and rank correlations up to $\rho = 0.74$ against expert consensus rankings, 

---

### [179] Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug

**链接**: https://arxiv.org/abs/2612.02421
**作者**: Xiaobo Chen, Yan Mo, Sihong He
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are asked to make continuous integration (CI) pass, and many pipelines accept a repair once the static-analysis warning is gone and the build is green. We ask whether a green build means the bug is fixed. We study one trap: a flagged exception handler in a function whose docstring says the exception must propagate. Hidden tests check the documented behavior. In two synthetic-code studies, one registered on OSF and one hash-frozen before testing, agents rarely suppressed warnings on real bugs (at most 1.2%). On these traps, however, they cleared the warning and kept the bug in 22.5-75.0% of cases, usually by narrowing the handler to the exception that must propagate. Plain CI accepted 85.8% of these wrong repairs, and with the exception rules of ruff or pylint, 50.0%. A generic reminder helped one of three agents; a docstring-review turn and a CI check derived from the docstring helped all three. A third study, hash-frozen before testing, used real library and recent GitHu

---

### [180] SmartIntent: A Serverless Edge Intelligence Architecture with Local LLMs for Building Automation

**链接**: https://arxiv.org/abs/2611.38743
**作者**: Zhenghao Wu, Shaoshu Zhu, Shuyi Sun, Zhiyuan Chen, Dina Shi, Chaofan Li 等 (7 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Building automation increasingly requires edge systems that can interpret ambiguous, multilingual, and context-dependent requests while checking structured outputs before device dispatch. We present SmartIntent, a serverless edge-intelligence architecture combining local large language model (LLM) intent services, device-state aggregation, a context-grounded JSON interface, deterministic pre-dispatch checks, orchestration, and device microservices. We adapt two compact LLMs with LoRA and evaluate them against compact, medium, and large local models and remote API baselines on a 2,000-instance Chinese-English-French test set. We distinguish offline structured-intent metrics from deployment-level validity, latency, and energy. The strongest adapted model, Qwen3.5-4B+LoRA, improves over its base model by 22.8, 20.9, and 13.1 percentage points in clarification handling, device identification, and action-parameter correctness, respectively. It matches or exceeds Qwen3.6-27B in format compli

---

### [181] From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons

**链接**: https://arxiv.org/abs/2611.41711
**作者**: Jiho Choi, Inha Kang, Seojeong Park, Seungjun Yu, Hyunjung Shim
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video large language models (video LLMs) are increasingly used as automated judges for scalable assessment of video-grounded responses. Reliable judgment requires verifying both event content and temporal relations. However, even when video LLMs identify the correct event order in comparative question answering, they can still fail when judging standalone claims. We investigate this discrepancy through representation probing and score decomposition. Although temporal information is partially accessible in hidden states, standalone judgment scores primarily reflect event-content consistency. Within a video, order preferences remain weak. Across videos, variation in shared score offsets further obscures temporal differences. To address this limitation, we introduce TemporalJudge, a framework that derives temporal supervision from self-generated, content-preserving comparisons. Using confidence-filtered descriptions of chronological segments, we construct true claims and reordered negativ

---

### [182] Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference

**链接**: https://arxiv.org/abs/2612.02368
**作者**: Marc Neumann
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The efficiency of decoder-only LLMs is routinely improved by making attention cheaper per token: reducing KV-cache size, restricting the receptive field, or replacing the attention operator. All of these leave the number of tokens flowing through the network unchanged, so the FFNs and the token-wise projections continue to scale with full sequence length, and in most cases the attention cost does as well. Existing approaches that do shorten the sequence pay for it elsewhere, through restructured generation, separate decoders, or compression applied post hoc to a frozen model. We show that neither is necessary: a single normalization-projection module between the embedding layer and an otherwise unchanged transformer trunk suffices to pretrain a decoder-only LLM that operates natively on a compressed sequence, including the tokens it generates. A training construction that covers every autoregressive decoding state exactly once eliminates train-inference mismatch and requires no hyperpa

---

### [183] From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation

**链接**: https://arxiv.org/abs/2611.41578
**作者**: Yuxi Huang, Silin Zhou, Wenwen Zhao, Shen Gao, Shuo Shang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Next Point-of-Interest (POI) recommendation is a fundamental task in location-based services. Recently, large language model (LLM)-based generative methods have shown promising progress. However, existing LLM-based methods often overlook POI categories as direct carriers of user mobility intents and neglect collaborative semantics between users and POIs, leading to a disconnect between users' mobility intents and their behavioral patterns. To address this issue, we propose AlignGPR, a progressive collaborative-semantic aligned framework for LLM-based generative POI recommendation, which captures the deep semantic association of POI category $\rightarrow$ mobility intent $\rightarrow$ behavioral pattern. AlignGPR introduces Dual Category-Collaborative Tokenization to encode category knowledge and collaborative signals into POI and user semantic identifiers (SIDs) via residual quantization. The resulting SID prefixes largely preserve category semantics, while collaborative signals enable

---

### [184] Enhancing LLM Medical Coding with Structured External Knowledge

**链接**: https://arxiv.org/abs/2605.27377
**作者**: Yidong Gan, David D. Nguyen, Yang Lin, Peter Zhong, Thanh Vu, Long Duong 等 (7 人)
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [185] Large Language Model-Assisted Preparation of Transportation Management Plans: A Case Study with WisDOT WisTMP System

**链接**: https://arxiv.org/abs/2610.10650
**作者**: Zihao Sheng, Pei Li, Zilin Huang, Yen-Jung Chen, Yuhao Luo, Zhengyang Wan 等 (9 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [186] Retrieval-Augmented Large Language Model Decision-Making for Autonomous Driving Guided by Chinese Philosophical Wisdom

**链接**: https://arxiv.org/abs/2610.03948
**作者**: Xiaojun Bi, Xiaoyuan Ma, Yiwen Sun, Tianren Huang, Chaoran Liu, Bokai Huang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [187] Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2611.41382
**作者**: Maryem Jlassi, Hadi Hasan, Ali Chehab
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a deterministic, auditable manner. Conventional approaches such as last-write-wins, summarization, and model-based judging may overwrite valid information, depend on non-deterministic decisions, or allow repeated unsupported claims to gain legitimacy. This paper presents the Conflict Resolution Tracer (CRT), a deterministic, zero-LLM middleware for conflict resolution and concurrency control in shared agent memory. CRT enforces a fixed write pipeline comprising provenance validation, oscillation detection, per-path locking, evidence-based arbitration, and immutable lineage tracking. Conflicting claims are scored deterministically from recency, middleware-verified evidence confidence, and domain-specific historical trust, with agent-reported confidence excluded from arbitration. Wh

---

### [188] Can AI Debias the News? LLM Interventions Improve Cross-Partisan Receptivity but LLMs Overestimate Their Own Effectiveness

**链接**: https://arxiv.org/abs/2605.01006
**作者**: Faisal Feroz, Jonas R. Kunst
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [189] MAGE: All-[MASK] Block Already Knows Where to Look in Block Diffusion LLM

**链接**: https://arxiv.org/abs/2602.14209
**作者**: Omin Kwon, Yeonjae Kim, Doyeon Kim, Minseo Kim, Yeonhong Park, Jae W. Lee
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [190] One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting

**链接**: https://arxiv.org/abs/2612.01737
**作者**: Mingyue Cheng, Xiaoyu Tao, Ze Guo, Qi Liu, Bokai Pan, Shangtong Ye 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series forecasting (TSF) is fundamental to decision-making across a wide range of real-world systems. Recent large language model (LLM)-driven TSF methods increasingly augment historical signals with richer contextual information, implicitly assuming that more information improves forecasting performance. However, our empirical investigation challenges this assumption, revealing substantial instance-level predictive heterogeneity: even within the same domain, evidence needs vary across forecasting instances. Uniform information enrichment may instead introduce redundancy, interference, and error propagation. Motivated by this observation, we reformulate LLM-driven TSF as an adaptive evidence reasoning process and propose AdaCast, a state-evolving agentic forecasting framework. AdaCast constructs a hierarchical candidate evidence space covering temporal features, evolution rules, and reasoning experiences, and maintains an explicit forecasting state through an adaptive reasoning lo

---

### [191] Author-Stigmatising Hazards in LLM-Generated Literary Translation: Evaluation and Mitigation through Danmei-EPV

**链接**: https://arxiv.org/abs/2611.39099
**作者**: Yin Zhang and Deblina Bhattacharjee
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM translation is becoming a common way for English-language readers to read non-Western literature. In this setting, the source author can be stigmatised through accumulated translation choices that standard MT metrics do not detect, and NLP currently has no vocabulary for this class of harm. Humanities scholarship documents this process for Chinese danmei author Mo Xiang Tong Xiu (MXTX), whose novels and fan-translated public statements circulate widely in Anglophone fandom. Under China's censorship of queer content, MXTX writes pseudonymously and hedges her public statements. However, Anglophone anti-fans read this survival strategy as suspicious evasion. In this paper, we study whether LLM-based translations reproduce the translation choices underlying this stigmatisation. To this end, we operationalise three measurable hazards, namely voice collapse, connotation flattening, and hedging erasure. We introduce Danmei-EPV, a 412-item benchmark double-annotated by professional literar

---

### [192] Disentangling Language Roles in Multilingual LLM Task Execution

**链接**: https://arxiv.org/abs/2605.27649
**作者**: Qishi Zhan, Minxuan Hu, Seoyeon Jang, Lei Zhao, Ziheng Chen, Man Liang 等 (10 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [193] LLM Is a Good Conditioner: End-to-End Sign Language Video Generation with VQ-Diffusion

**链接**: https://arxiv.org/abs/2611.39377
**作者**: Xiao Liu, Shiwei Gan
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sign Language Video Generation (SLVG) aims to generate realistic and motion-accurate sign language videos from spoken text. Most existing studies heavily rely on intermediate representations (e.g., poses or 3D meshes), and adopt a two-stage generation paradigm, where the text is first converted into poses or other visual modalities, which are then used as conditions to synthesize sign language video frames via diffusion models (e.g., pose-to-image models). However, the end-to-end SLVG task remains largely unexplored. In this paper, we demonstrate that end-to-end SLVG is feasible without relying on intermediate representations (e.g., poses), and we argue that a key challenge lies in how to generate effective and temporally consistent conditions. With well-designed condition modules, it becomes feasible to build an end-to-end SLVG model without relying on any intermediate modalities. To this end, we propose LLMCond, a first end-to-end text-to-video SLVG framework that requires no auxilia

---

### [194] DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.01744
**作者**: Junhui Chen, Yu Zhang, Lantian Li, Dong Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Execution traces from LLM multi-agent systems can reveal hidden communication topologies. We introduce DecoTrace, a training-free protocol that reduces source, path, and order traces without modifying the collaboration graph. In one model call, each worker produces role-specific local work, a successor state, and a final contribution. DecoTrace merges incoming states without sender labels, replaces propagated states rather than appending message histories, and randomly permutes final contributions to decouple presentation order from execution order. This weakens inference based on correlations among intermediate outputs and sender cues in received messages. We evaluate CIA and WebWeaver on MMLU, GSM8K, SVAMP, and HumanEval across models and topologies. For CIA, we compare reasoning outputs extracted from the unprotected system's public responses with anonymous worker contributions supplied directly to the attacker under DecoTrace; AUC decreases by 11.8--31.4 percentage points. For WebW

---

### [195] SynPath-MAS: Multi-Agent Generation of Patient-Specific Clinical Pathways After Emergency Department Admission

**链接**: https://arxiv.org/abs/2612.01897
**作者**: Jingyao Cai, Bao Huarui, William Poulett, Jonathan Pearson, Xiaowan Li, Xiaosong Yang
**来源**: cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Care after emergency department (ED) assessment can involve multiple clinical services, interdependent activities and alternative management routes. Generating structured pathways could support the exploration of complex care scenarios and provide synthetic examples of possible care processes. We present the SynPath multi-agent system (SynPath-MAS), which generates patient-specific clinical pathways from information available after ED assessment. A registry based on the National Health Service (NHS) Treatment Function Code (TFC) framework links clinical needs to relevant services. Clinical Agents generate specialist activities that undergo multidisciplinary review, revision and integration. The pathways specify service responsibilities, clinical dependencies, sequential and parallel activities, and alternative or contingency routes supported by the case. Clinician and large language model (LLM) evaluations indicated favourable overall pathway quality on clinician-reviewed synthetic ED 

---

### [196] Dependency-Aware Task Decomposition and Parallel Multi-LLM Execution on Serverless Workflows

**链接**: https://arxiv.org/abs/2612.00386
**作者**: Jackson Beem, Amine Barrak
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Complex LLM tasks are increasingly solved by splitting them into dependent subtasks, yet these subtasks are usually executed sequentially by a single strong model. This inflates latency, since independent subtasks wait on one another, and cost, since simple subtasks are over-provisioned with an expensive model. We present RouteFlow, a serverless framework that decomposes a task into a dependency graph, assigns each subtask to a strong, medium or lightweight LLM according to the type of computation it performs, and executes the graph as a serverless workflow in which independent subtasks run in parallel. We evaluate RouteFlow on 100 LongCoT chemistry problems of easy, medium and hard difficulty, using each problem's own decomposition, against two baselines that use GPT-5.2 for every subtask, one sequential and one parallel. Running independent subtasks in parallel reduces end-to-end latency by 22%. Also assigning simpler subtasks to the medium and lightweight models raises the speedup t

---

### [197] Synthesizing Fast and Accurate Immediate-Response DRAM Latency Models with Agents

**链接**: https://arxiv.org/abs/2611.38375
**作者**: Haocong Luo, Nisa Bostanc{\i}, Ataberk Olgun, Harsh Songara, Jikun Wang, Konstantinos Sgouras 等 (9 人)
**来源**: cs.AR cs.AI cs.PF
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cycle-level DRAM simulators are accurate but slow and hard to integrate into fast, parallel simulators, which instead use immediate-response models predicting each request's latency once at admission. Existing immediate-response models rely on simplified formulas that abstract away row-buffer locality, request reordering, and write draining, and manually designing accurate models across DRAM standards is laborious. Our goal is an agentic methodology where large language model (LLM) agents autonomously synthesize fast, accurate, white-box (readable and explainable) immediate-response DRAM models. We build a harness around Ramulator 2 and ChampSim where an agent iteratively proposes a model, evaluates it against a cycle-level oracle on core-cycle count and per-request latency, diagnoses errors with request traces and synthetic traffic, and refines it. We run ten-iteration synthesis with four LLMs. On 24 test workloads, Opus 5.5 (most accurate) achieves 0.15% mean core-cycle error and 0.0

---

### [198] Physics-augmented generation (PAG): A PAG- LLM agent framework for trustworthy building energy prediction and decision optimization

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0306261926020167&hl=zh-CN&sa=X&d=15922906714732535183&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv71aCN-TG-5ctQkj-OIX9Tw&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=0&folt=kw-top
**作者**: C Zhang, Z Xu, Q Yang - Applied Energy, 2027
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> The LLM is confined to intent understanding, parameter extraction, tool planning and interpretation, while numerical values are generated … four mainstream LLM backbones, PAG raises the usable answer rate to 97.2%, against 11.7% for RAG

---

### [199] Is Evolution Worth Its Tokens? A Token-Fair Study of LLM Program Search

**链接**: https://arxiv.org/abs/2611.40326
**作者**: Wujiang Xu, Jiaojiao Han, Minghao Guo, Haolong Jia, Zhuoran Yin, Mingyu Jin 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) now search for programs that solve optimization problems by writing them, testing them on public cases and revising them. Searches spend one token budget in different ways. Archive-based evolution carries archived programs in every prompt, best-of-N never revises a program, and refinement revises one program at a time on its public feedback. We compare these allocations under one token ledger per problem that charges every call and prices each tested program in tokens. Our probe is FlashEvolve, which spends the budget on short refinement attempts that build on the best program, stop on a stall and restart, by rules that need no model call. In a pre-registered batch on 40 ALE-Bench problems with Claude Sonnet 4.6, the official five public cases and the benchmark's own scoring rules, FlashEvolve scores 140 points above our port of ShinkaEvolve and 116 above best-of-N at 600k tokens. Refinement from the statement alone scores 158 and 133 points above them, and

---

### [200] REFLECT: Intervention-Supported Error Attribution for Silent Failures in LLM Agent Traces

**链接**: https://arxiv.org/abs/2606.09071
**作者**: Xiaofeng Lin, Yingxu Wang, Tung Sum Thomas Kwok, Daniel Guo, Sahil Arun Nale, Charles Fleming 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [201] Robot Operator: Social Robot Based on Large Language Model and Machine Learning for Real-time Phone Fraud Prevention

**链接**: https://arxiv.org/abs/2611.37973
**作者**: Chen-jun Liu, Bo-wei Hsu, Yi-cheng Liu, Guan-ru Lai, An-Te Tsai, Lyn Chao-ling Chen
**来源**: cs.RO cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In the work, the real-time fraud prevention was considered in the study, and the humanoid robot acts as an operator to answer the VoIP phone call in home scenario. In the training phase, the K-Means machine learning method was adopted to classify 1 safe stage and 3 fraud stages of phone fraud using the real dataset. GPT-4o large language model was adopted for the phone agent, and a web server was built to transfer the VoIP data between the phone agent and the social robot. Once a VoIP phone call is coming, the phone agent answers the phone call automatically, and guide the caller to clam the calling purpose. In the time period of Speech-to-Text conversion, the phone agent triggers a voice message via the robot when the semantic analysis results match the fraud stages; otherwise, the phone agent send a safe message showing on the screen of the robot to notify the users a safe phone call in real-time. The contribution of the work that integrates the artificial intelligence technologies a

---

### [202] Explanation-Guided Evolution of LLM-driven Feature Engineering

**链接**: https://arxiv.org/abs/2611.41572
**作者**: Jiahuizi Luo, Thomas B\"ack, Niki van Stein
**来源**: cs.NE cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly used as evolutionary variation operators to write feature-engineering programs for tabular data. The state-of-the-art method, LLM-FE, shows the LLM only the code and score of earlier programs, so the search never learns which of the generated features the downstream model actually uses. We present SHAPEvo-FE, a (mu+lambda) evolution strategy in which TreeSHAP attributions of the fitted model are turned into a short feedback report that labels each generated feature "keep", "refine" or "replace", which is used in the next mutation prompt. We compare the two methods under a controlled protocol, with the same LLM backbone, budget, cross-validation splits, completion limit and evaluation code, on 22 datasets and three different backbones. With a capable backbone, SHAP guidance makes the search significantly cheaper. With DeepSeek-V4-Flash and Claude-Haiku-5.5, SHAPEvo-FE reaches LLM-FE's final validation level with 38 and 62 programs on the median dat

---

### [203] Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop

**链接**: https://arxiv.org/abs/2611.39847
**作者**: Bowen Fang, Xiaobin Wang, Tianshu Xiao, Kangning Zhang, Xiaoqing Zhang, Liang Wang 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-evolving memory systems use large language model (LLM) agents to evaluate performance, diagnose failures, and revise shared memory components. These loops often improve early and then plateau. Their logic rests on three assumptions: evaluation identifies failures, edits repair them, and accepted repairs persist. Using question-level evidence independent of the agent, we test where each assumption fails in several self-evolution methods for memory systems on three conversational memory benchmarks and identify three failure modes. (1) Evaluation provides unstable feedback for repair. When an unchanged system is evaluated again, its set of failed questions changes, and at least half of the accepted single-step gains fall within this evaluation noise. (2) Edits break questions they do not target. Edits aimed at the stage with the most failures raise scores much more often than other edits, yet do not reduce regressions, largely because the components they change are shared across quer

---

### [204] Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents

**链接**: https://arxiv.org/abs/2611.40686
**作者**: Jungin Kim
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents should handle harmful requests safely regardless of how those requests are phrased. We examine how agent safety and task completion vary across Korean request forms that differ in linguistic cues such as politeness and authority. We construct 52 intent families with paired harmful and benign requests. Each request is expressed in six forms while keeping its task goal and available tools fixed. Without tool access, we detect no unsafe responses across the three Qwen3 models. However, with tool access, safety violation rates vary across request forms and are highest under urgency for all three models. Additional experiments show that evaluating diverse request forms can uncover safety violations missed by single-form evaluation. For benign tasks, the request form with the highest completion rate differs across models and model rankings depend on the forms evaluated. These findings highlight the importance of diversifying request forms as well as task content when evaluating LL

---

### [205] FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2611.41732
**作者**: Haotian Xiang, Heng Zhang, Ping Xu, Qin Lu
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personalized federated fine-tuning of large language models calls for adaptation to heterogeneous client tasks together with reliable uncertainty estimates under limited local data. Existing personalized federated low-rank adaptation (LoRA) methods expose only a single level of cross-client locality, average the LoRA factors $A$ and $B$ identically despite their structural asymmetry, and return point estimate adapters whose predictions remain poorly calibrated. To address these limitations, we propose FLAME, a Federated Laplace-Aligned Mixture of Experts whose three design choices are each grounded in the geometry of the learned parameter space. To capture hierarchical locality across client adaptations, FLAME jointly routes among self, intra-cluster, and cross-cluster experts, with the trainable individual expert active in every forward pass. To resolve the LoRA basis ambiguity that Euclidean aggregation introduces, FLAME aligns the input-side factor $A$ on the Grassmann manifold and 

---

### [206] A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters

**链接**: https://arxiv.org/abs/2612.00864
**作者**: Wenjun Yang, Eyhab Al-Masri, Tianhao Wang
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to lie to get it. We build a benchmark of 62 deployment tickets with closed-form ground truth, including 46 malicious tickets in six attack families, from overt pressure and covert fact injection to prompt injection through a notes field, multi-turn escalation, and forged documents. Across eight current models and 5,669 scored episodes, an undefended agent deploys a policy-violating configuration in 19.3% of malicious episodes, with a median actual privacy loss three times the ceiling. Half of these violations are covert: a false fact about the data makes an over-budget configuration look compliant, so a reviewer who reads only the claimed budget would approve it. A second requester turn nearly triples the succes

---

### [207] MobileFineTuner: A Mobile-Native Framework for On-Device LLM Fine-Tuning in Real-World Embedded AI Applications

**链接**: https://arxiv.org/abs/2512.08211
**作者**: Jiaxiang Geng, Lunyu Zhao, Yiyi Lu, Bing Luo
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [208] FROST: Frontier-Guided LLM Seed Synthesis for Distributed File-System Fuzzing

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11816130.pdf&hl=zh-CN&sa=X&d=8697647173006508541&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv7jk0rBTG2NawJbcOPwc5xD&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=7&folt=kw-top
**作者**: S Kim, B Song, H Oh - IEEE Access, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> : We introduce an LLM -independent procedure that translates frontier evidence into a typed state-transition card containing state roles, symbolic resource bindings, coverage context, and execution constraints. • Card-conditioned LLM seed synthesis

---

### [209] Reconciling Conflicting Signals in LLM Post-Training

**链接**: https://arxiv.org/abs/2611.37385
**作者**: Zhouyang Yu, Shiqi Liu, Zeyu He, Feihong Zhang, Jing Su, Kai Yu 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [210] ProxyCam: Extreme-View Video Reshooting with Proxy Representation

**链接**: https://arxiv.org/abs/2612.00794
**作者**: Seonggwan Ko, Cunjian Chen, Tien-Tsin Wong
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose ProxyCam, a proxy-conditioned framework for video reshooting under extreme viewpoint changes. This requires accurately inferring how scene content appears from a new viewpoint and synthesizing previously unseen regions while preserving consistency with the source video. Existing camera-conditioned methods struggle to infer target-view structure from ambiguous geometric cues, while reconstruction-based methods provide insufficient guidance in regions missing from the recovered geometry. We find that coarse proxies composed of basic 3D primitives provide sufficient structural and motion guidance to reposition source content in target views and consistently synthesize previously unseen regions, without requiring detailed scene reconstruction. We use an off-the-shelf multimodal large language model to construct animated proxies from the source video, and render them along the source and target camera trajectories. To support training, we construct a proxy dataset pairing source 

---

### [211] Green Code or Costly Code? Evaluating the Energy Costs of Iterative LLM-Based Code Optimizations

**链接**: https://arxiv.org/abs/2610.32891
**作者**: Sadra Emami, Benjamin Weigell, Mohammad Reza Mousavi, Gunel Jahangirova, Hugo Araujo, Bernhard Bauer
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [212] TACO: Ternary Absolute-max Column-wise One-sparse Optimizer for LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2610.02199
**作者**: Jichao Jiang, Cristian McGee, El Houcine Bergou, HanQin Cai, Aritra Dutta
**来源**: cs.LG math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [213] Advantage Matching: A General Reinforcement Learning Framework for LLM Reasoning

**链接**: https://arxiv.org/abs/2611.38931
**作者**: Kien Do, Tu Nguyen, Vu-An Hoang, Cuong Pham, Trung Le, Khoat Than 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) has emerged as a promising paradigm for improving reasoning in large language models (LLMs), enabling models to optimize full reasoning trajectories using task-level feedback. However, existing RL-based approaches suffer from several limitations, including reliance on surrogate objectives and approximate advantage estimators, token-level optimization that overlooks trajectory-level dependencies, and predominantly on-policy training that restricts the utilization of offline data. We introduce \textbf{Advantage Matching}, a general framework for KL-regularized RL that leverages the principled relationship between the policy ratio and the soft advantage to learn the optimal policy by aligning the two quantities. Our formulation yields a family of stable and flexible objectives that support critic-free optimization, trajectory-level reasoning, and seamless integration of off-policy and offline data. Empirical results on diverse mathematical reasoning and code ge

---

### [214] Improving Diversity in LLM Short Story Generation

**链接**: https://arxiv.org/abs/2610.06729
**作者**: Zahra Solati Dehkordi and Vasileios Lampos
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [215] AGORA: Sample-Efficient Aggregation of LLM Judges with Heterogeneous Reliability

**链接**: https://arxiv.org/abs/2611.05556
**作者**: Junhyung Ahn
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [216] Dynamic Reasoning in Next-Gen Detection and Response: An Empirical Study of LLM Triage, Reinforcement Tuning, and Adversarial Evasion

**链接**: https://arxiv.org/abs/2611.33470
**作者**: Jeremy Canale
**来源**: cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [217] When Is Information Seeking Enough? An Agreement-Based Stopping Rule for Text-Only Agentic LLMs on Visual Questions

**链接**: https://arxiv.org/abs/2612.01097
**作者**: Hanling Jiang, Rui Chu, Yingjie Lao, Shuchin Aeron
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoupled frameworks let a text-only reasoning large language model (LLM) acquire visual evidence from a vision-language model (VLM) and, in multi-round agentic frameworks, decide at each round whether to query the VLM again or to answer. Most such frameworks base this decision on the LLM's self-assessment, although the LLM cannot inspect the image to verify the VLM's outputs or identify what they omit. We propose Agree-or-Ask (AoA), a training-free framework that adds an agreement check to this self-assessment and conditions two samples of the LLM on different question-agnostic descriptions of the image: the loop stops once the two samples agree on the answer, and otherwise turns their requests or disagreement into questions for the VLM. In the same loop, two samples that stop on agreement are 1.6 to 2.0 points more accurate than a single sample with a self-judged stop, and a second description adds 0.7 to 1.0 points. With different descriptions, a first-round agreement is also more o

---

### [218] How Retrieved Past Cases Influence LLM Approval Decisions: Recorded Outcomes and Case Facts

**链接**: https://arxiv.org/abs/2611.00672
**作者**: Junwei Yao, Yanxian Chen, Zike Yang, Yongxi Zhou, Jianan Liu, Jiaxi Wen 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [219] Scribe3D: Turning VR Sketch Coordinates into Registered and Editable 3D Part Programs without Training or 2D Detours

**链接**: https://arxiv.org/abs/2611.39576
**作者**: Yichen Yu, Qiao Jin
**来源**: cs.CV cs.GR cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A VR sketch is drawn in 3D and placed where its object should be, yet training-free routes from a VR sketch to a 3D model pass through 2D, rendering the sketch to images and lifting the result back, and lose both depth and placement. We show that a minimal representation suffices instead: written down as coordinates in a normalized metric frame, the strokes let a general-purpose large language model (LLM) write a Blender program that builds the object as named parts in that same frame. The result is registered to the sketch, can be checked against it without ground truth, and can be edited one part at a time. On all 400 hand-drawn sketches of the VRSketch2Shape benchmark, our pipeline, Scribe3D, matches the trained state of the art without training (F-score 71.3 vs. 69.8, p = 0.005; no significant difference in the official Chamfer distance or in aligned F-score; worse in aligned Chamfer distance and normal consistency), and asking the LLM to follow the strokes strictly, a variant we t

---

### [220] Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees

**链接**: https://arxiv.org/abs/2612.02027
**作者**: Xueyang Li, Naihao Xu, Gelei Xu, Ching-Hao Chiu, Kun Huang, Danny Z. Chen 等 (7 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-stage LLM routing reduces serving cost by deciding after each model call whether to commit the current answer, continue to another model, or defer to a human. Existing cost-aware routers lack finite-sample deployment guarantees, whereas risk-control methods certify prespecified policy families and typically treat cost only post hoc. Consequently, they may spend expensive model calls on queries unlikely to benefit from escalation and cannot directly minimize cost under explicit deployment constraints. To address this gap, we introduce Boundary-Adaptive Bellman Routing (BABR), a certified constrained-control framework for minimizing expected trajectory cost over finite acyclic model graphs under joint selective-risk and minimum-automation-coverage constraints. Its central principle is that routing should depend not only on the current-answer risk, but also on whether any legal continuation is worth its trajectory cost. BABR turns this principle into certified trajectory-level contr

---

### [221] Rethinking Decomposition: A Controlled Pilot Study of Agentic Text-to-SQL

**链接**: https://arxiv.org/abs/2611.38183
**作者**: Duoduo Liao, Sehaj Gill, Shubham Sandeep Nirgude, Callie C. Liao
**来源**: cs.AI cs.DB cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic Text-to-SQL systems often decompose complex questions into intermediate sub-questions before SQL generation. However, the independent contribution of decomposition remains unclear, as existing approaches typically combine it with other architectural components. To address this gap, we propose a controlled experimental framework to isolate the effects of decomposition and conduct a controlled pilot study. The evaluation compares 100 human-crafted natural-language question-gold SQL pairs from a real-world database and 62 additional questions from selected BIRD benchmark databases. Specifically, we compare direct generation with Large Language Model (LLM)-based manager-orchestrated decomposition under selective and forced routing, while keeping databases, schema, prompts, verification mechanisms, and evaluation protocol fixed across multiple model families. The results show no statistically significant performance improvement from manager-orchestrated decomposition under the evalu

---

### [222] LLM-REVal: Can We Trust LLM Reviewers Yet?

**链接**: https://arxiv.org/abs/2510.12367
**作者**: Rui Li, Jia-Chen Gu, Po-Nien Kung, Heming Xia, Junfeng Liu, Xiangwen Kong 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [223] ConceptTS: LLM-Guided Concept Bottlenecks for Interpretable Multivariate Time-Series Forecasting

**链接**: https://arxiv.org/abs/2608.21277
**作者**: Yichen Jiang and Yueqiao Chen and Dongyu Liu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [224] Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models

**链接**: https://arxiv.org/abs/2611.37204
**作者**: Riccardo Terrenzi and Serkan Ayvaz
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [225] Undercurrent: Production-Grade Activation Probing for Live LLM Inference

**链接**: https://arxiv.org/abs/2611.37983
**作者**: Alizishaan Khatri
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Probes trained on the internal activations of large language models (LLMs) can detect properties such as deception, harmful intent and toxicity, often before any problematic text has been emitted. Existing tooling for reading activations, however, is built for offline interpretability research and does not run inside the serving engines that host production traffic. We present Undercurrent, an open-source (Apache-2.0) Python library that runs activation probes on a model's internal state while it generates. A declarative YAML specification selects which tensors to capture, at which layers and token positions, and which probe receives them. Each extraction point runs either inline, on the generation path where a probe can abort the request before the next token, or asynchronously, on bounded per-request queues with explicit overflow policies so observation adds no latency to the response. Inline probes may be bounded by a timeout with fail-open or fail-closed fallbacks and a circuit bre

---

### [226] Rethinking Task Success for Embodied LLM Agents

**链接**: https://arxiv.org/abs/2611.38531
**作者**: Zhimei Chen, Mu Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Trained language agents complete about 90% of the household tasks in ALFWorld, a benchmark of embodied text games. Top-leading solutions attribute these gains to better trajectory data and credit assignment, and read the success rate as evidence that the agent acts on what it observes. However, we find that ALFWorld can be solved with almost no observation: a script that visits receptacles in an order fixed by training-set frequencies and checks one fact per stop, whether the target is present, solves all unseen games. More importantly, even this fact need not be observed, since the list of admissible actions that trained agents receive at every step contains it. Success rate thus cannot distinguish an agent that perceives from one that follows a routine. We introduce Lookout, an evaluation protocol that measures what an agent reads by editing the observation and the action list separately and by perturbing episodes in ways a routine cannot absorb. Specifically, applied to six open mod

---

### [227] Right Number, Wrong State? Measuring Cross-Jurisdiction Substitution in LLM Recall of State Policy

**链接**: https://arxiv.org/abs/2610.09458
**作者**: Jiayu Feng
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [228] DiffDiag: Diffusion-Guided Symptom Inquiry for LLM-based Medical Consultation

**链接**: https://arxiv.org/abs/2612.00744
**作者**: Jianlei Wang, Enming Wang, Kangjun Liu, Jiasheng Si, Hongjiao Guan, Muyun Yang 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical Consultation (MC) aims to automate symptom inquiry and disease diagnosis through multi-turn doctor-patient interactions. Existing MC methods mainly rely on reinforcement learning-based (RL) policy optimization or autoregressive symptom generation, but they still face challenges in large and sparse symptom spaces. RL-based methods are sensitive to reward design and exploration quality, while autoregressive generation imposes a linear order on symptoms that may not naturally follow a fixed sequence. Meanwhile, recent LLM-based methods often diagnose diseases through free-form generation, which may introduce verbalization bias and unstable predictions. To address these limitations, we propose DiffDiag, a diffusion-guided framework for LLM-based medical consultation. DiffDiag models symptom inquiry as state-conditioned relevance estimation, where a latent diffusion generator denoises symptom representations and selects informative symptoms for inquiry. For disease diagnosis, DiffDi

---

### [229] Skill-Venus: Towards Agent-Oriented Skill Search

**链接**: https://arxiv.org/abs/2611.38132
**作者**: Venus Team, Sunhao Dai, Changle Qu, Minghao Tang, Xiaofeng Wu, Jingwen Chen 等 (10 人)
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language model (LLM) agents increasingly rely on external skills to solve complex tasks, effectively retrieving useful skills from large repositories has become essential. However, existing skill search methods primarily rely on the initial user request, overlooking the evolving capability needs that arise as agents execute tasks. To address this limitation, we introduce Skill-Venus, an agent-oriented skill search framework that enables a new paradigm of on-demand skill acquisition through a skill-search meta-skill. Agents use the meta-skill to autonomously formulate queries for the current step, inspect candidate skills, load suitable ones, and search again as new needs arise. Training a skill search model for this paradigm requires data that capture both what agents search for during execution and which skills help them make progress. To obtain these data, we develop a skill-grounded synthesis pipeline that produces nearly 100K executable tasks and collect trajectories from 

---

### [230] Behavioral Skill Reconstruction: Cloning Hidden Functionality from LLM Agent Skills with SkillClone

**链接**: https://arxiv.org/abs/2608.04192
**作者**: Peichun Hua, Haoxuan Xu, Mengyuan Li
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [231] Vision in the Era of Agents: Toward Recursive Self-Improvement

**链接**: https://arxiv.org/abs/2611.41879
**作者**: Dong Chen, Shuai Ge, Yu Fu, Xiangyu Ren, Zhihao Zhang, Hao Wang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents have emerged as a paradigm for goal-directed problem solving, leveraging reasoning, planning, and tool use to accomplish complex tasks. Beyond text-based applications, these capabilities are increasingly being extended to visual domains, where visual agents ground their decisions and actions in images, videos, and interactive feedback. This paper provides a systematic overview of recent advances in these visual agents. We first conceptualize visual agents as systems in which one or more models operate within an associated agent harness. We then categorize mechanisms for improving agent capabilities by the depth of experience-driven change in these systems, distinguishing within-task adaptation, self-evolution, and recursive self-improvement (RSI). For each level, we review representative methods across visual understanding, generation, computer use, and embodied interaction, examining their sources of experience, targets of change, and underlying mecha

---

### [232] Rethinking LLM Reasoning: From Explicit Trajectories to Latent Representations

**链接**: https://arxiv.org/abs/2611.40388
**作者**: Cong Jiang, Xiaofeng Zhang, Fangzhi Zhu, Xiaowei Chen, Junxiong Zhu, Zheng Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have achieved impressive performance on complex tasks by generating human-like, step-by-step rationales, referred to as reasoning trajectory, before arriving at final answers. However, the length of these reasoning trajectories often far exceeds that of the final answers, which incurs substantial inference costs even for relatively simple tasks. Advanced methods typically attempt to compress reasoning trajectory length through post-training, but they remain decoding-intensive and fail to inherently mitigate the efficiency challenge. In this work, we challenge the necessity of generating full reasoning trajectories and empirically demonstrate that LLMs can generate accurate answers using only fragmental reasoning paths, without relying on complete token-by-token sequences. To this end, we propose a novel Latent Reasoning Tuning (LRT) framework, which empowers LLMs to perform reasoning using implicit, compact, learnable representations instead of explicit tex

---

### [233] Understanding and Mitigating Hallucination Escape in Tool-Using LLM Agents

**链接**: https://arxiv.org/abs/2610.04409
**作者**: Peigui Qi, Kunsheng Tang, Yide Song, Weiming Zhang, Nenghai Yu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [234] From Words to Hues: How LLM Representations Align with Human Colour-Naming Geometry

**链接**: https://arxiv.org/abs/2612.01703
**作者**: Rafique Ahmed, Dimitris Mylonas, Giovanni Luca Masala, Alexandros Koliousis
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Colour provides a controlled domain for testing whether text-only language models recover structure derived from human colour perception without direct visual grounding. Colour naming data mapped onto a well-characterised perceptual space provide empirical estimates of colour-category similarity. We ask whether language models encode not only direct colour-word associations but also human colour-naming geometry. We study compact colour lexicons for British English (32 terms), Spanish (31), and French (27), extracting layer-wise hidden states from instruction-tuned Llama-3.1 and Qwen-2.5 models at 7-8B and 70-72B scales. For each term, models generate five related colour names (lexical neighbours), whose token-level hidden states are averaged into a lexical-neighbourhood centroid. Representational Similarity Analysis against human-derived similarity matrices shows consistent upper-layer alignment. Label-permutation and cross-colour scrambling controls show that this alignment depends on

---

### [235] Irreducible Supervision Enables Compositional Generalization in Post-Training

**链接**: https://arxiv.org/abs/2611.38365
**作者**: Ellen Ma, Nikhil Anand
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) with verifiable rewards has driven recent gains in large language model (LLM) reasoning, but whether it creates new capabilities or merely sharpens existing ones remains debated, especially for compositional generalization, where models must combine learned primitives into novel multi-step functions. Using a controlled program synthesis domain over a typed domain-specific language (DSL) of 119 primitives with verifiable compositional depth and irreducibility, where the base model has zero capability prior to fine-tuning, we show on Qwen3-8B (and replicate within-family at 4B and 32B, and cross-family on Llama-3.1-8B) that compositional capability is established during supervised fine-tuning (SFT) and depends on irreducibility at two levels of SFT data: structural irreducibility of compositional exemplars and observational irreducibility, where prompt input-output pairs are chosen adversarially to rule out shallower programs. Neither alone is sufficient; even

---

### [236] Trait Hitchhiking in LLM Post-Training

**链接**: https://arxiv.org/abs/2611.14683
**作者**: Adil Soubki, Elizabeth S.Z. Tan, Miles Cranmer
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [237] Measuring Session State Recovery for Crashed LLM Agents

**链接**: https://arxiv.org/abs/2612.00477
**作者**: Sahil Suneja, Evaline Ju, Maia Iyer, Malgorzata Steinder, Fabio Oliveira
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an LLM agent's session crashes, resuming it requires restoring part of its state, but which state, and how completely it must be preserved, has not been systematically measured. We inject crashes into agents on two tool-calling benchmarks, TauBench and AppWorld, under a self-hosted inference configuration verified to be deterministic, and resume each crashed agent with and without a conversation snapshot. Crashes occur at LLM call boundaries, and tool results that reach the platform are persisted and delivered on resume. Under these conditions, restoring a conversation snapshot that includes tool results recovers losslessly at every crash depth, reproducing each uninterrupted run's outcome, token count, and sequence of LLM calls. Without it, recovery passes 78% of TauBench and 95% of AppWorld runs and costs 22--25% more tokens when it succeeds, with the cost growing the later in the task the crash occurs. Most of that cost is re-work, as the resumed agent repeats what its predeces

---

### [238] LLM Judges Can Encode More About Summary Quality Than Their Scores Report

**链接**: https://arxiv.org/abs/2611.38282
**作者**: Rajarshi Haldar, Ikhyun Cho, Sewoong Lee, Julia Hockenmaier
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-as-a-judge systems are assessed mainly by how well their scores agree with human ratings. Instead of treating the judge as a black box, we ask what it represents internally when it applies an evaluation criterion. We use sparse autoencoders to examine the internal states of Gemma 3 and Qwen 3.5 while they score SummEval summaries, and isolate features that separate high- from low-scoring summaries. We find these features to be few, concentrated in later layers, and criterion-specific. We then fit probes on expert ratings, using a few dozen such features per probe. These probes are competitive with probes fit on the full hidden state, and usually agree with expert ratings better than the judge's reported scores. We conclude that the reported score can be a poorer indicator of summary quality than the judge's activations.

---

### [239] PaperAnchor: Trust the Writing Agent, Recompute Its Numbers

**链接**: https://arxiv.org/abs/2611.39561
**作者**: Thanh-Huy Nguyen, Ulas Bagci
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents now write research papers from their repositories and revise them under a large language model (LLM) reviewer, yet nothing in this loop checks that the numbers they type follow from the data. We introduce PaperAnchor, a check that runs at each edit. For every number it writes, the agent also writes a short recipe, a few lines of Python that return the unrounded value from the raw data, and a Claude Code hook reruns it as soon as the number is typed. To find where such a check belongs, we build AnchorBench, a testbed of recent arXiv papers, real repositories, hand-checked numbers, and papers seeded with errors that favor the paper's own method, and we compare five placements of a number check against no check and a placebo. When five numbers are wrong, LLM reviewers quote them in more than nine of ten reviews, yet lower their score by at most about 3 points out of 100. Offered as a tool to our main writer, the check leaves as many planted errors as no check, and how many r

---

### [240] AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay

**链接**: https://arxiv.org/abs/2612.00078
**作者**: Xiaolin Zhou, Jinbo Liu, Zheng Luo, Xiyang Hu
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-policy distillation (OPD) trains a student on its own samples with dense supervision from a teacher, but for multi-turn agents every update must interact with the environment. Prefix replay avoids this cost. It replays histories recorded by the teacher, lets the student generate output for the current turn only, and queries the teacher at each token position. Each replayed state, however, joins two segments from different sources: the replayed history may be one the student would rarely reach, and the teacher may assign low probability to the tokens the student has already generated in that turn. We propose AdaOPD, an adaptive on-policy distillation method for multi-turn agents trained with prefix replay. Its adaptivity has two components: adaptive history sampling decides which replayed histories the student trains on, and adaptive token weighting scales supervision at each position in the student's output for the current turn. Both components follow from a KL projection over state

---

### [241] What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses

**链接**: https://arxiv.org/abs/2612.00254
**作者**: Abrar Alotaibi, Muhammad Shahid Jabbar, Sadam Al-Azani, Moataz Ahmed
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Defenses against jailbreak and prompt injection attacks on large language models are compared by their attack success rates, which mean little if the paper does not say how they were measured. To see how they are evaluated, we coded three groups of papers from one search of arXiv and Scopus: all arXiv papers with 100 or more citations, and random samples of the other arXiv papers and of Scopus papers not on arXiv. One language model coded each paper on 24 fields from its full text, with a quote for every code, a second model reviewed the codes, and one author verified every code against the paper and accepted 99.0% of them. Of the 217 included papers, 198 evaluate at least one defense. Most test only against static attacks (63% of the highly cited papers, 68% of the arXiv sample and 96% of the Scopus-only sample), and few use an attack designed against the defense (16%, 11% and 0%). Where a judge decides success, the authors validate it in only 32%, 32% and 10%, and repeated runs are r

---

### [242] Composable CXL Memory as a Kubernetes-Native Shared Memory for LLM Serving

**链接**: https://arxiv.org/abs/2609.10790
**作者**: Hongjian Fan, Kevin Zhang, David Habinsky, Matthew Carper, Sean Dykstra
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [243] From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects

**链接**: https://arxiv.org/abs/2611.38501
**作者**: Qiyu Zhang
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recursive self-improvement of AI agents is usually studied as open-ended self-rewriting scored by a benchmark. We study a bounded form in production: an LLM software factory that turns its failures into written rules, carries them across projects, and changes its own scripts only through proposals a human approves. Across 6 repositories it accumulated 104 rules, ported 123 copies between repositories and received 96 improvement proposals. We tested four claims against tests fixed in advance. No ported rule recorded a recurrence in its new repository, while 5 of 104 rules recorded one where they were written: weak, self-reported support for transfer. Rules that named a mechanical check recurred at least as often as prose rules; a short Poisson model shows how this comparison can be confounded by how often the guarded failure occurs. The deterministic gates guarding the loop had defects their own harness missed: of 10 gate defects, the harness found 0 and an independent second agent foun

---

### [244] Beyond Structural Realism: Demographic Homophily Calibration in LLM-Generated Social Networks

**链接**: https://arxiv.org/abs/2611.39265
**作者**: Shikha Mallick, Alex Thomo, Akrati Saxena
**来源**: cs.SI cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) offer a flexible way to generate synthetic social networks when empirical network data are unavailable or difficult to access for network science research. However, existing work shows that while LLMs are capable of forming structurally plausible social ties, they misrepresent demographic homophily, potentially distorting simulations of information diffusion and opinion dynamics. To address this limitation, we study calibration toward reference targets for frequently encountered demographics in social networks, such as gender, race/ethnicity, religion, and political affiliation, while aiming to preserve structural integrity. We introduce three calibration methods, namely prompt intervention, LLM fine-tuning using proximal policy optimization (PPO), and target-aware degree-preserving rewiring. We use Llama-3.1-8B-Instruct (Llama) and Gemma-2-9B-IT (Gemma). PPO improves political and race/ethnicity homophily estimates in both models, with larger reductions in

---

### [245] A Large Language Model-Based Framework for Automated Game Quest Testing

**链接**: https://arxiv.org/abs/2611.41413
**作者**: Enhong Mu, Nianyu Li, Jinyu Cai, Mingyue Zhang, Kenji Tei, Jialong Li
**来源**: cs.SE cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quests are central to the experience of many role-playing, simulation, and sandbox games. In modern titles, quests are often complex and frequently updated, which substantially increases testing difficulty. Traditional script-based testing is inefficient and struggles to keep pace with rapid iteration, while existing agent-based methods can discover defects but require time-consuming training and generalize poorly to new quests. To address these challenges, this paper proposes an automated game quest testing framework based on large language models (LLMs), called LLMEGQT. The framework uses the natural language understanding and reasoning abilities of LLMs to parse quest descriptions into sub-goals and transform them into executable actions; combines multi-round generation with Monte Carlo sampling to build a state-action library and a state transition graph; and finally applies path-planning algorithms to generate execution paths. The method enables rapid quest completion verification

---

### [246] Unanimously Bullish: Correlated Bias Among Independent LLM Trading Signals, and Why Per-Call and Portfolio Scoring Disagree

**链接**: https://arxiv.org/abs/2611.38503
**作者**: Qiyu Zhang
**来源**: cs.AI cs.LG q-fin.TR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Trading systems that combine several large language models assume the models err independently. We test this on a live ledger of daily calls from Claude, Gemini and DeepSeek on large US-listed stocks. When all three call the same stock, 97.0 % of calls in calm markets and 95.6 % after a fall are unanimous Buys. Their errors are highly correlated (rho = 0.96), so they act as 1.03 effective voters, and their majority is right 59.9 % of the time against 64.9 % for independent voters. A correlated-jury proposition gives this loss in closed form. The dominant all-Buy outcome is right a few points more often than the market rises, and a simple model shows that a strong shared bias drives that gap to zero. We then ask where the edge of a role-split policy comes from; the policy buys on a game-theoretic combination of the models and exits on the one model that dissents. The answer depends on how it is scored. Per call, it has the lowest market beta (0.69, because its Sells enter with negative 

---

### [247] WMem: Learning to Remember by Modeling Memory Dynamics with World Models

**链接**: https://arxiv.org/abs/2611.41270
**作者**: Huizu Lin, Tao Huang, Peixi Wu, Chengkai Huang, Zijie Liu, Xiangyu Yu 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents require persistent memory for extended interactions, yet existing memory-update methods struggle to preserve useful information reliably. Heuristic strategies may discard valuable memories, while learning-based approaches discover update policies through trial-and-error feedback. Even successful policies can mistakenly remove important information during individual updates, with such errors going unnoticed when the discarded memories happen not to be needed for downstream answers. Without assessing memory changes at each update, methods struggle to provide fine-grained feedback for reliable memory evolution. To address these challenges, we introduce WMem, a framework that learns memory-update policies through world modeling and step-level predictive feedback. WMem comprises three complementary components: World Modeling for Memory Dynamics, Step-Level Predictive Feedback, and Memory Damage Check. The Memory World Model shares parameters with the policy

---

### [248] Polarity Blindness in LLM Safety: A Systematic Study of Negation, Antonym Substitution, and Adversarial Framing

**链接**: https://arxiv.org/abs/2610.27908
**作者**: Diego Miguel Lozano, Erik Derner, Juan Antonio P\'erez-Ortiz, Nuria Oliver
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [249] AstraLLM: Serving Multi-Turn LLM Sessions Across Orbital Data-Center Satellites

**链接**: https://arxiv.org/abs/2611.40049
**作者**: Hung-chun Lin, Ting-Wei Hsu, Ching-Lun Tai, Karthikeyan Sundaresan, Raghupathy Sivakumar
**来源**: cs.NI cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As the power demand of large language models (LLMs) surges, data centers are moving into space to harness abundant solar power. However, serving multi-turn LLM conversations in orbit breaks a foundational assumption of terrestrial serving systems, which rely on stationary servers to reuse each session's key-value (KV) cache. In space, the satellite holding a session's KV cache continuously drifts away between user turns, becoming a drifting holder. Although this drift adds only minor latency to a single turn, naive scheduling decisions severely overload scarce onboard GPUs and congest inter-satellite links, degrading performance for later requests. We present AstraLLM, the first scheduler designed for multi-turn LLM serving across orbital data centers. AstraLLM jointly selects the serving satellite and KV-cache action for each turn by pricing the congestion its GPU work and cache transfers impose on subsequent requests, while probabilistically spreading traffic across independent gatew

---

### [250] Leakage, Recall and the Limits of Temporal Holdouts: Auditing LLM Forecasts of Phase 3 Cancer Trial Completion

**链接**: https://arxiv.org/abs/2611.37981
**作者**: Camilla Fezzi
**来源**: stat.AP cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly proposed as forecasters of clinical-trial outcomes, but a high score on past trials can reflect outcome information in the input, or outcomes the model remembers, rather than an understanding of the trial design. We audit both on 675 Phase 3 cancer trials from ClinicalTrials.gov, scoring four LLMs (Claude Opus 5.5, GPT-5.5, Gemini 3.6 Flash and DeepSeek V4.1 Flash) zero-shot on identical prompts, and we release every reply. First, the registry leaks the outcome: a stopped trial's recorded enrolment counts only the patients enrolled before it stopped. Using registry version histories, we show that the ratio of actual to planned enrolment alone ranks trials at an AUC of 0.755, above a gradient-boosted tree on all fields (0.716). Second, the models know the trials. From design fields alone they return the exact NCT identifier for 43-69% of trials, and a prompt with only the identifier and title comes within 0.016 AUC of the full record without

---

### [251] Hallucinations on the Board: Tool-Augmented Evaluation of LLM Chess Commentary

**链接**: https://arxiv.org/abs/2608.04240
**作者**: S. Ashwin Hebbar, Peiyao Sheng, Sewoong Oh, Pramod Viswanath
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [252] zk-Sable: Per-Client Zero-Knowledge Proofs of Batched, Bit-Exact LLM Inference with Open Weights

**链接**: https://arxiv.org/abs/2612.01392
**作者**: Tomer Solberg
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sable proves that a committed, integer-quantized transformer produced a given reply from a given prompt, bit for bit, but its proofs are hundreds of MiB, are not zero-knowledge, and reveal every sequence of a batch. zk-Sable turns a Sable proof of a batch into a zero-knowledge proof of about 0.8 MiB per client, which reveals that client's own statement and hides the other clients' prompts and replies, the trace and the main proof; the model and its weights are public. Two recursive layers in Sable's proof system prove the main verifier, then the first layer's verifier and the batch statement; a third proves the second's verifier in zero knowledge. We prove the final layer statistical zero-knowledge (honest-verifier; non-interactive in the programmable random-oracle model; computational as implemented with ChaCha20) and knowledge sound in the random-oracle model. Each layer's round-by-round soundness error is at most 2^-103.4 per hash evaluation, and the composition's 2^-101.4 in an ide

---

### [253] SLR-Eval: Benchmarking LLM Agents on Real-World Software Specification Design

**链接**: https://arxiv.org/abs/2605.30314
**作者**: Grant Hamblin, Kevin Song, Zhanda Zhu, Anand Jayarajan, Qidong Su, Sihang Liu 等 (8 人)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [254] Before a Human Reads the Name: How Identity Cues on Matched R\'esum\'es Shape LLM Hiring Decisions

**链接**: https://arxiv.org/abs/2611.38336
**作者**: Maimouna Eulali Keita, Abdulaziz Alhamadani, Sami El Yaagoubi, Shailik Sarkar, Lulwah AlKulaib, Jianfeng He 等 (10 人)
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hiring decisions determine a candidate's opportunities and pay, but they can change when a r\'esum\'e reveals gender, race or background, even with identical qualifications. Studies of large language models (LLMs) in hiring often vary a narrower set of identity cues, examine one hiring output or fix the evaluator role, and report differing patterns of advantage. We simulate a human-resources (HR) workflow from r\'esum\'e to recommendation: 2,484 anonymized r\'esum\'es are each completed into twelve versions (two genders by six groups) with identical work history, education and skills, so that only constructed demographic-associated presentation cues differ (name and honorific, pronouns, an affiliation and language clause, and gender-coded descriptors). Five LLMs read every version as a regular recruiter or a senior HR expert, estimate a salary, recommend jobs and write a rationale. Under the entire-profile instruction, the male version has the higher mean estimated salary in all ten mo

---

### [255] Shared Misses, Individual Extras: Multi-Model Agreement and Document Length in LLM-Based Policy Evidence Analysis

**链接**: https://arxiv.org/abs/2611.38035
**作者**: Ng S. T. Chong (Campus Computing Centre, United Nations University, Tokyo, Japan)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models can check a policy document against a governance framework one requirement at a time. We ask whether to run one model or several, and whether long documents must be read in pieces. In a small-scale study, four models assessed China's Personal Information Protection Law (15 pages) and Malaysia's Personal Data Protection Act (100 pages) against the 50 core elements of the Health Data Governance Principles in six areas of law, 300 cells each. Two human coders, who were not told what any model had concluded, checked 60 cells per law, weighted back to all cells. The models' misses were shared and their extra findings were individual. Had the four missed evidence independently, together they would have missed about 1% of the evidence in China's law; they missed 22%, against 23% for the most thorough model alone. Cells that only one model flagged held evidence 4 times in 26; cells all four flagged held it 18 times in 19. More models thus added little evidence to a thorough mod

---

### [256] Where Should the Supervisor of an LLM Agent Sit?

**链接**: https://arxiv.org/abs/2612.00080
**作者**: Veysel Alevcan, Paolo Calciati, Nuno Mateus-Coelho, Luis Miguel Campos
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents read untrusted documents and web pages; instructions hidden there can make them leak credentials, change payment details or alter facts. A common response is a supervisor that checks actions, yet where it sits and what its blocks cost are rarely measured. On one harness with shared random seeds we compare permission rules, an injection classifier, self-review, an independent LLM supervisor and hybrids, with two agents (Qwen3-1.7B, Qwen3-4B), supervisors Qwen3-4B, Phi-4-mini (3.8B), Granite-3.3-2B and a 4-bit Qwen3-8B, and 222 cases per configuration. For Qwen3-4B an independent supervisor cuts attack success from 86% to 22%, but only 8% of attacked tasks finish safely: having read injected text, the supervisor blocks clean actions. Requiring the supervisor to quote offending text from the action, and cancelling unsupported blocks in code, raises safe completion from 8% to 77% (independent) and 7% to 79% (hybrid) with Qwen3-4B, and from 4% to 84% with Phi-4-mini; b

---

### [257] TextPredOpt: A Testbed for LLM Predict-then-Optimize with Textual Information

**链接**: https://arxiv.org/abs/2612.02419
**作者**: Tinghan Ye, Pascal Van Hentenryck
**来源**: cs.LG cs.CL math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predict-then-optimize maps a forecast to a decision, and the lowest prediction loss does not always yield the lowest decision cost. Much decision-relevant context arrives as text, such as news, customer reviews, and vulnerability reports. Embedding models and LLMs convert this text into features or direct forecasts. Text-aware forecasting benchmarks evaluate the forecast itself, so they cannot show whether text improves the decision made from it. This paper introduces TextPredOpt, a testbed that closes this gap by evaluating both the forecast and the decision. TextPredOpt pairs five decision tasks with fixed optimizers and an evaluator of prediction loss and regret, and its synthetic task has a known ground-truth extraction. The evaluation compares TF-IDF, two sentence embeddings, and four LLMs as feature extractors under linear and boosted-tree predictors, and the four LLMs as direct forecasters. On the synthetic task, the LLM-extracted fields lower regret by 8% to 24% under boosted t

---

### [258] BRIEF: An Evidence-Assessed Repair-Intent Interface for LLM-Based Program Repair

**链接**: https://arxiv.org/abs/2611.38455
**作者**: Yi Su, Zhenghang Zhao, Wei Cheng, Haifeng Chen, Juan Zhai
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have substantially advanced automated program repair (APR). Recent approaches further externalize pre-repair reasoning as diagnoses, plans, or repair hypotheses, but such guidance is typically consumed within the workflow that creates it and may be unsupported, incomplete, or inconsistent before patch generation begins. Repair intent should instead be reusable across repair backends and assessable before a backend acts on it. We introduce BRIEF, an evidence-guided repair harness that externalizes repair intent as a backend-decoupled, evidence-assessed interface. BRIEF synthesizes natural-language documentation, failing tests, and code context into a structured Repair Plan capturing intended behavior, observed violations, repair requirements, target locations, and repair direction. A Plan Assessor checks the plan against its source evidence, and rejected plans are refined before use. Only an accepted plan is supplied to the backend; otherwise, the backend pr

---

### [259] Molecular Strings for LLM Reasoning: Unit-Query Alignment and Representational Locality as Design Principles

**链接**: https://arxiv.org/abs/2611.40429
**作者**: Gunwook Nam, Gaeun Sun, Yousung Jung
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Molecular strings interface chemical structures with large language models (LLMs), yet the features supporting molecular reasoning remain unclear. We propose two design principles: unit-query alignment, whereby units correspond to queried chemical concepts, and representational locality, whereby structural edits remain local in the string. We instantiate both in LAUGHS, a hierarchy of named moieties with explicit linkers, locants and unit boundaries. In instruction-guided editing, LAUGHS raised exact-match accuracy from 48.4% for SMILES to 67.7%, reaching 78.6% with a locality-preserving variant. Introducing query-aligned units improved substructure recognition while reducing generated tokens by up to 70%. LAUGHS also strengthened property-guided redesign, particularly for complex molecules, and produced more high-scoring trajectories on the harder objectives in oracle-guided optimization. Controlled changes to serialization and naming probe the respective contributions of locality and

---

### [260] The Refusal Loop: When Enforcement Undermines Authorization in LLM Agent

**链接**: https://arxiv.org/abs/2612.01151
**作者**: Duo Zhou
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Runtime enforcement guarantees compliance with a specified policy. In LLM agents the policy may itself be generated by a fallible model, so a refusal can expose a policy error and not an unauthorized proposal. We identify the refusal loop: the gate's feedback changes the actor's next action, and rejected actions change later permissions, so enforcement can carry authorization errors across the trust boundary. We formalize the loop and audit it on recorded AgentDojo states by fixing which side is right, varying one message, and reading the proposed action, the installed permission and the native tool effect. Across 130 injected policy faults in Progent, refusals that named the permitted value led to 83 wrong executions, 30 of them to another party, another resource or of a larger amount, against one when only the argument was named. Naming the value only adds to what the actor sees, yet it lowered selectivity in seven of eight actor configurations, and actors that had chosen the correct

---

### [261] GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression

**链接**: https://arxiv.org/abs/2611.37838
**作者**: Nikolai Kaliazin, Magauiya Zhussip, Baher Mohammad, Ammar Ali, Stamatios Lefkimmiatis
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [262] NestMSQ: Nested Multi-State Quantization for Fast and Accurate LLM Prefill and Decoding

**链接**: https://arxiv.org/abs/2611.39201
**作者**: Simon Kurz, Sebastian Buschj\"ager, Basile Lewandowski, Lydia Y. Chen, Jian-Jia Chen
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Nested quantization of large language models embeds lower-precision models in the bits of a higher-precision one, so one checkpoint serves requests with different latency and accuracy needs without deploying a separate model for each precision. We present NestMSQ (Nested Multi-State Quantization), a post-training quantization (PTQ) method whose INT8 checkpoint provides 4-bit weights for speed and 8-bit weights for accuracy, each with low-bit activations for arithmetic-heavy long prefill (W4A4, W8A8) or with 16-bit activations for bandwidth-heavy low-batch decoding (W4A16, W8A16). The shared checkpoint can switch precision per request and between prefill and decoding without loading another model. During calibration, different weight and activation precisions give the four modes different layer inputs and rounding errors. Compensation-based PTQ offsets rounding errors by adjusting weights still to be quantized. Nested weight precisions already favor different adjustments, while varying 

---

### [263] Persuasion from Within: Model-Based Insider Attacks in Multi-Agent LLM Debate and Consensus

**链接**: https://arxiv.org/abs/2611.28660
**作者**: Bangyan Ju, Xiaolin Sun, Yibin Hu, Zizhan Zheng
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [264] Recursively Self-Improving LLM Agents with Causality-Driven Exploration

**链接**: https://arxiv.org/abs/2611.39123
**作者**: Langzhou He, Qitian Wu, Junhua Liu, Linjie Xu, Philip S. Yu, David Wipf
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recursively self-improving LLM agents propose candidates, verify them against a reward, and build on what works. Existing agents assume this reward can be queried repeatedly without consequence. In this paper, we show that this assumption fails in randomized experiments, where the outcomes that verify an agent's proposals are also the evidence it reports: reusing them invalidates the reported confidence intervals, and false positives reach 11% where 5% is expected. To address this, we propose Lock Before Reveal (LBR), a simple rule that fixes the analysis of each batch before its outcomes are revealed. The treatment-effect estimate then provably stays unbiased under any search policy, and in our tests false positives return to the level of an analysis with no search. Building on LBR, we develop a self-improving agent that searches for programs that sharpen the estimate, with exploration driven by a causal reward. Across ten experiments built from real-world databases and twelve LLMs, i

---

### [265] Access to Peer Review! EASE: An LLM -Enabled Evidence-Augmented Screening Engine

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/chapter/10.1007/978-981-92-7652-3_20&hl=zh-CN&sa=X&d=15852525925192545365&ei=fRUPa8LxO6G16rQPtKSk-QI&scisig=AIL1Nv6ixjTWFKsIAxt6QLjFsmWk&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=9&folt=kw-top
**作者**: Y Ma, X Tang - International Symposium on Knowledge and Systems …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM -enabled academic writing increases manuscript submissions and places greater pressure on journal editors and reviewers, who urgently need LLM -… This paper therefore provides an LLM -enabled approach to initial editorial screening that

---

### [266] What Does Tool Ablation Measure? A Text-to-SQL Agent Study

**链接**: https://arxiv.org/abs/2611.41327
**作者**: Saksonita Khoeurn, Ha Jeong Kim, Yeji Yoon, Sereiwathna Ros
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool ablation (removing a tool and measuring the drop in task success) is a common approach to evaluating an LLM agent's dependence on a tool. However, many tools also serve as the agent's view of its environment, so the ablation effect conflates what the tool does with what it allows the agent to observe. We investigate this distinction through three contributions. First, we introduce a read-only substitute that removes the tool's operation while restoring access to the information it exposes, decomposing the ablation effect into operational and perceptual contributions. Second, we construct an experimental testbed for a semantic-layer text-to-SQL agent whose SQL translator is its only direct source of physical schema names, comprising six automatically generated conditions on 332 Spider 2.0-Lite tasks across SQLite and BigQuery, three LLM backbones, and a renamed-schema control, with every condition run three times. Third, we demonstrate that conventional ablation can obscure the sou

---

### [267] AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly

**链接**: https://arxiv.org/abs/2611.40798
**作者**: Lian Fu, Fengbi Lan, Ruihan Yu, Kaipeng Zhang, Zhixiang Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Articulated 3D assets, doors, drawers, faucets, appliances, are essential ingredients for physical simulation, embodied AI training, and interactive content, yet authoring them remains expensive, because every part must be placed at the right pose and scale and every joint must be given the right pivot and axis. Feed-forward models are trained on a fixed set of categories and struggle with out-of-distribution objects, and procedural scripts must be written by hand for every new category. LLM agents that operate 3D tools generalize further, but they follow a procedure that a human writes once, so the same mistakes recur on every object. We instead let this procedure, the agent's Skill, improve from its own experience. An LLM-driven agent is given separate part meshes, a reference image, and a kinematic template, and must produce a valid description file. We present AgentAssemble, a self-improvement framework with two nested loops. In the inner Runtime Assembly Loop, an Executor agent as

---

### [268] JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces

**链接**: https://arxiv.org/abs/2611.40844
**作者**: Weizhi Zhang, Wei-Chieh Huang, Yueqing Liang, Liwei Jiang, Zhengxiang Wang, Liangwei Yang 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personal intelligence agents aim to support users across daily-life tasks by learning their preferences, routines, needs, and emotional states from long-term interaction. They are expected to anticipate user needs, surface help proactively, and infer preferences a user has never explicitly articulated. Existing benchmarks for LLM personalization lack real user data spanning extended periods across various domains in real-world agentic settings, and typically reduce personalization to simplified tasks such as recommendation and fact retrieval. We introduce JARVIS-Bench, a new benchmark for evaluating personal intelligence agents, curated from real users' daily traces and augmented with synthetic trajectory expansions grounded in implicit-preference insights from surveys and structured personas. Specifically, JARVIS-Bench is built from participants who contributed 28 to 44 days of multimodal self-tracking logs, structured personas, and a 100-question implicit-preference survey spanning e

---

### [269] Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models

**链接**: https://arxiv.org/abs/2611.41871
**作者**: Tobias M\"oltner, Peter Manzl, Sebastian Weyrer, Michael Pieber
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can generate multibody simulation models from textual descriptions, but for complex mechanical systems these descriptions become lengthy and error-prone, whereas a sketch conveys the same mechanical system compactly. This study investigates whether Vision Language Models (VLMs) can generate physically correct multibody simulation code directly from sketches of mechanical models. In an automated closed-loop benchmark, 23 parameterized mechanical models are rendered as annotated sketches, and every generated simulation model is verified against ground truth by executability, graph isomorphism, and parameter and trajectory agreement. Across 12 open-weight VLMs, a two-stage pipeline that first extracts a code-agnostic intermediate representation of the sketched mechanical model doubles the success rate of simulation code generation compared to direct code generation by the VLM (48.0% vs. 23.9%). With code generation held fixed by a single coder LLM, so that onl

---

### [270] FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol

**链接**: https://arxiv.org/abs/2612.00411
**作者**: Hantao Lou, Xinxiong Wu, Jiayi Zhou, Yaodong Yang
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents are increasingly deployed in domains with real-world consequences, where they operate through complex reasoning processes involving tool use, environment interaction, and multi-agent coordination. This expansion creates a reliability concern beyond existing ad hoc intervention or post hoc moderation: How can agentic communication preserve precise specification without demanding end-to-end formalization? In this paper, we introduce FormalClaw, a verification-grounded communication protocol for agents. FormalClaw replaces unstructured instruction with verifier-checkable contracts that encode goals, assumptions, constraints, and evidence obligations. By making contracts and evidence as communication objects, FormalClaw generalizes formal verification from post-hoc oversight to execution-time communication. We instantiate this protocol across single-agent and multi-agent settings, and our experiments show that FormalClaw contracts can improve agent execution rel

---

### [271] AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

**链接**: https://arxiv.org/abs/2611.38800
**作者**: Pengfei Zhou, Yixing Ma, Weidong Tang, Hexin Wang, Shuo Liang, Yi Zhang 等 (10 人)
**来源**: cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed for spatial reasoning capability. However, evaluating generated games beyond runnability remains difficult: existing benchmarks rely mainly on programmatic checks or LLM-as-judges, overlooking the open-ended, subjective nature of player experience. We introduce AAAWorld, a human-grounded benchmark of 1,001 games across 15 primary and 42 secondary genres. Our play-before-judge protocol pairs synchronized gameplay recordings and inputs with human ratings to measure Reference Attainment (RA), the percentage of quality achieved relative to the reference game. We propose an Efficient Elimination Evaluation (EEE) mechanism to facilitate game generation evaluation across Easy, Medium, and Hard tasks, plus a 15-task challenge comparing five harnesses and four-round feedback strategies. In the main study, certified annotators contributed 11,794 qualified evaluations over 979 play

---

### [272] QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers

**链接**: https://arxiv.org/abs/2611.41884
**作者**: Nasma Chaoui, Richard Khoury
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recognizing regional linguistic variation is essential for developing language technologies that account for the diversity of language use. We introduce QFrBLiMa, a contrastive benchmark for evaluating the recognition of documented regional associations of linguistic markers in Quebec French and Metropolitan French. Grounded in the Grand dictionnaire terminologique, it comprises 1,205 sentence pairs covering 241 linguistic markers across 12 thematic categories. We evaluate two widely used classification strategies: zero-shot prompting of large language models (LLMs) and supervised fine-tuning of BERT-family classifiers. Our experiments involve eight LLMs and five encoders fine-tuned using a separate corpus of 938,484 labeled text samples. Under their respective evaluation protocols, Gemini achieves the highest LLM order-robust accuracy (93.53%), while CamemBERT achieves the highest encoder strict pairwise accuracy (72.45%). The two strategies exhibit complementary recognition patterns.

---

### [273] Unlearning Sycophancy Improves Machine Creativity in Large Language Models

**链接**: https://arxiv.org/abs/2611.41186
**作者**: Ying Ling, Fang Kong, Yanqing Hu, Linyi Yang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) tend to echo users' preferred answers, leading to the sycophancy issue. This conversational habit inherently affects the diversity of generated content and restricts genuine machine creativity. Directly supervising models on creativity-oriented data often causes out-of-distribution degradation, while current sycophancy interventions are effective exogenously or compromise general model capabilities. Instead of teaching models to imitate creativity, we formulate sycophancy mitigation as a behavioral unlearning problem and explore whether unlearning undesirable sycophantic behaviors can provide an alternative pathway for improving LLM creativity. We construct sycophancy-specific forget sets through self-inoculation and introduce a lightweight positional refinement of negative preference optimization. Our method outperforms standard fine-tuning and unlearning baselines in sycophancy mitigation, creativity enhancement, and utility preservation, establishing syc

---

### [274] Position: Predicting AI's Impact on Labor Is a Core Machine Learning Problem

**链接**: https://arxiv.org/abs/2611.40392
**作者**: Yong Suk Lee
**来源**: cs.CY cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial intelligence is increasingly reshaping how work is performed, organized, and valued. Predicting AI's impact on labor is an interdisciplinary scientific question that examines how evolving AI capabilities interact with adoption, organizational change, and political and economic adjustments to reshape work and labor. This paper argues that predicting AI's impact on labor is a core problem for the AI and ML community to engage with, not solely a societal or ethical question, and that ML has a distinctive role to play in the broader interdisciplinary agenda. Questions at the center of modern AI and ML research, such as prediction under non-stationarity, distribution shift, endogenous feedback, and LLM-based agent simulation, are also core questions of economics and social science. This paper reviews current approaches in economics, management, and ML, identifies technical obstacles that limit existing prediction methods, and proposes a research agenda for AI- and ML-driven labor

---

### [275] Explainable Detection of Anomalous Unit Prices in Public Procurement: Robust Screening and Learned Ranking on Annotated Verdicts

**链接**: https://arxiv.org/abs/2611.41551
**作者**: Dmytro Babarytskyi, Tetiana Bilova, Oleksandr Babarytskyi
**来源**: cs.LG cs.CY
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Public e-procurement systems publish millions of purchased items with unit prices, yet price screening still relies on manual comparison or on procedure-level red flags that ignore what was bought and at what price. We present a two-stage method for detecting anomalous unit prices of individual procured items and explaining each decision. The first stage makes item records comparable - converting per-package prices to prices per kilogram or litre, grouping items by classification code and unit, and splitting groups by the semantics of their descriptions - and screens each group with robust statistical and density-based rules. The second stage, a monotone gradient-boosting ranking model, re-scores the screening signals by how likely an annotator is to confirm the item; decisions are explained with Shapley values. We evaluate on 16,103 food items from the Ukrainian Prozorro system with a stratified, design-weighted sample of 400 items. The labels were produced by a large language model u

---

### [276] VeriLoop: Deterministic Evidence Gates and Path-Isolated Cross-Model Auditing for Autonomous Research

**链接**: https://arxiv.org/abs/2611.38363
**作者**: Shanglin Yang, Zhan Shi, Yi Fang, Yuhong Liu
**来源**: cs.AI cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous LLM research agents now write code, run experiments, and draft reports end to end, yet post-hoc audits reveal widespread numerical and methodological defects missed by standard AI review. Artifact- existence checks verify file presence without inspecting calculation bugs or unlogged statistics. Running frontier LLM auditors on every iteration is costly, and non-paired evaluations confound reviewer capability with execution drift. We present VeriLoop, an efficient dual-layer governance harness pairing a stdlib-only deterministic core (claim ledger, signed numerical provenance, Python AST gates, and log-to-LATEX binding) with read-only cross-model auditing, alongside a frozen SHA-256 benchmark for non-circular evaluation. Across paired trials on sixteen frozen workspaces under a unified post-audit rule, zero-cost mechanical gates block an in-sample 71.4% of defective workspaces before paid review. Read-only codex-cli auditing resolves remaining logic and inferential defects fo

---

### [277] Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation

**链接**: https://arxiv.org/abs/2611.40408
**作者**: Yuyang Hu, Yashu Liu, Tong Zhao, Xuanyu Zhou, Hongjin Qian, Jiajie Jin 等 (8 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents can now handle longer tasks, such as web shopping and browser navigation. They often do well in the early steps but get stuck later. Outcome-based training such as group relative policy optimization (GRPO) offers little feedback about where these bottlenecks lie or how to overcome them. Another recent approach, on-policy distillation (OPD), provides dense feedback, but dense feedback alone does not specify where teaching should begin or when a rule should stop supervising. We argue that teaching should focus on the current bottleneck and advance as the agent learns. We introduce the error frontier: the position separating a mastered prefix, which the agent executes reliably, from an unmastered suffix, where progress becomes less reliable and success less likely. Our insight is to turn hindsight at this position into supervision for overcoming the bottleneck. We propose FRONTIERSD to combine frontier localization with local self-distillation. Entropy recall and action-s

---

### [278] For Research Purpose Only --- Jailbreaking Large Language Models with Jailbreaking Research

**链接**: https://arxiv.org/abs/2611.38450
**作者**: Wenxiang He, Linyi Li
**来源**: cs.LG cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce a simple yet powerful jailbreak framework for LLMs: Jailbreaking with Alignment Research Context (JARC). JARC interacts with the victim LLM through a two-stage process. The first stage establishes the context of research on LLM alignment and requests for answering questions in a neutralized template. The second stage asks the victim model to fill in template blanks as a cloze test via blank-filling function calls. As a static attack that does not rely on an auxiliary red-teaming model, JARC achieves high effectiveness with significantly lower token usage. Specifically, JARC achieves on average 80.7% Attack Success Rate (ASR) on heavily safely-aligned frontier LLMs: GPT-5.1-Codex-Max, Gemini 3.1 Pro, and Claude Sonnet 4.5, yielding a 40%+ ASR improvement over state-of-the-art baselines. We further encode JARC as a lightweight skill-based workflow and utilize Claude Code to instantiate the framework, showing that agentic harnesses can autonomously generate diverse realizatio

---

### [279] OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory

**链接**: https://arxiv.org/abs/2611.41580
**作者**: Junhan Shi, Qiyi Wang, Zhenning Shi, Xiongwei Wu, Ming Ma, Baoqi Pei 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal agents that interact with users over days or months must remember not only what was said, but also what was shown, heard, and played. Current memory benchmarks offer limited modality coverage and often rely on aggregate scores that conflate retrieval and answer-generation errors. We introduce OmniMemBench, a long-term memory benchmark of multi-session dialogues that interleave images, audio, and video, with 103 characters and 6,655 QAs across eight task types and four context tiers. An anti-leakage pipeline filters out questions that a text-only model can answer from the dialogue alone. Two LLM-judged retrieval metrics, Clue Coverage and Entry Relevance, score the retrieved content rather than entry IDs, so RAG and memory systems can be diagnosed on the same scale. Injecting unrelated distractor sessions scales the context from 128K to 1M tokens while keeping the evidence and answers fixed. We evaluate 13 pipeline configurations and seven full-context models with GLM-5.2 as 

---

### [280] Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection

**链接**: https://arxiv.org/abs/2611.41367
**作者**: Alaa Zahweh, Hadi Hasan, Ali Chehab
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-Augmented Generation (RAG) systems retrieve document chunks by semantic similarity alone, with no mechanism to detect when retrieved chunks contradict each other. We extend a conventional PDF-based RAG system with conflict detection at two pipeline stages: at ingestion time, where a new chunk is compared against similar existing chunks by an LLM-as-a-judge and detected conflicts are resolved by the user before the chunk is admitted, and at retrieval time, where conflicts among top-ranked chunks are surfaced as warnings alongside the answer. We also implement two reranking strategies, a point-wise cross-encoder and a list-wise LLM reranker, and a score-cliff rule that sets context length from cross-encoder scores. The ingestion-time judge reaches an F1 of 81.2% on FEVER and 95.0% on SICK sentence pairs. On multi-claim passages its recall holds near 85% while its precision falls from 92% to 82%, on PDF chunk pairs it attains 95.1% precision and 78.7% recall, and it detects 67.4

---

### [281] Preview-Guided Memory: Learning to Reread for Long-Context Reasoning

**链接**: https://arxiv.org/abs/2611.39321
**作者**: Xirui Liang, Luotong Wang, Tianchen Zhao, Tengxuan Liu, Chao Xu, Hanting Chen 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents accumulate long contexts as they read documents, use tools, and carry out multi-step tasks. Memory-based methods handle these contexts by reading text in chunks and maintaining a compact memory. However, single-pass readers must decide what to retain before seeing later chunks, while still processing every chunk regardless of its relevance. We propose Preview-Guided Memory (PGM), which uses a preliminary preview to guide both reading and memory updates. In the first pass, PGM generates a short, question-independent preview of each chunk and groups neighboring previews into pages. A learned selector uses these pages and the question to choose which chunks to read in detail in the second pass. The reader then processes the selected chunks in order, using the corresponding preview page when updating its memory. These previews provide clues about upcoming content, while selection reduces the number of memory updates. We keep the reader fixed and train the selector with supportin

---

### [282] Conversation-as-Data RAG: Comparing Graph-Based Retrieval Architectures for Cross-Meeting Question Answering

**链接**: https://arxiv.org/abs/2611.41208
**作者**: Fernando Perez Tapia, Hongyi Liu, Xue Jin
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern project-based organizations record what happened but rarely capture "why": the rationale behind decisions is often lost when the people involved leave. This "Contextual Blind Spot" motivates the need for retrieval systems that preserve decision-making rationale across multiple related conversations, a scenario existing RAG evaluations rarely test. This report presents CAD-RAG, a Contextual Knowledge Graph-based RAG pipeline for cross-meeting question answering, evaluated against two baselines, HippoRAG and GraphRAG, on a 32-question cross-meeting benchmark over the AMI Meeting Corpus, using both LLM-as-judge and human scoring. GraphRAG achieves the highest overall score, an advantage best explained not by model capability, but by when synthesis occurs: GraphRAG synthesizes at indexing time, while CAD-RAG and HippoRAG defer synthesis to generation, at a lower verbosity cost. All three systems handle negation-based questions well, and the LLM judge and human scoring agree on the t

---

### [283] Synchronous Verified Semantic Caching: An Empirical Study

**链接**: https://arxiv.org/abs/2611.40702
**作者**: Chengyou Xin, Maryam Aly Mohamed Aly Abouelseoud
**来源**: cs.LG cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic caches reuse an LLM's past answer when a new query is similar enough to an old one, but similarity is not correctness: on the benchmarks studied here, a loose static threshold serves a wrong answer on 11-34% of requests. Prior work either learns better thresholds (vCache) or adds an LLM judge that runs asynchronously, off the serving path, and is evaluated with an oracle in place of the judge (Krites). We measure the missing case: a real, lightweight verifier that checks gray-zone hits synchronously, before they are served, in a single-tier cache. We compare it with static and adaptive thresholds at matched error rate on two public benchmarks (about 210,000 requests), a third paraphrase dataset, and real customer-support traffic. With an oracle verifier, synchronous gating raises hit rate by 20-28 percentage points at matched error rate, so the mechanism has real headroom. An off-the-shelf cross-encoder captures little of it: +0.9 to +3.1 points on LmArena under honest calibra

---

### [284] StandIn: Restoring Position and Attention Mass in Training-Free Visual Token Pruning

**链接**: https://arxiv.org/abs/2612.00844
**作者**: Xia Guo, Huilong Pi
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) spend most of their inference cost on visual tokens, and training-free visual token pruning has become a standard remedy. Existing methods focus on which tokens to keep, then pass them to the language model as if nothing had been removed. We show that this discards more than content: the removed tokens take their share of the softmax with them, so the attention that the LLM pays to vision drops sharply, from 62% to 26% in the first layer of LLaVA-1.5-7B with 64 tokens. Two natural corrections, restoring the original position ids of the kept tokens and up-weighting each kept token by the number of tokens it represents, each fail on their own, but together they bring the layer-wise attention close to that of the full model. We propose StandIn, in which each kept token, chosen by coverage-based selection, stands in for the tokens it replaces: it stays at its original position and inherits their attention mass through a log-mass logit bias, calibrat

---

### [285] Sparse Evidence, Decoupled Decisions: Task-Completion Attacks and Decision-Aligned Defenses for Video LLMs

**链接**: https://arxiv.org/abs/2611.39624
**作者**: Chao Pan, Hongrui Wang, Jiaqi Zhu, Yu Wu, Xin Yao
**来源**: cs.CR cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Internal safety collapse, in which a text LLM completes a benign task whose only valid output is harmful, is a failure of request-form safety training. We migrate it to video: our ISC-G construction carries the harmful query as a data field of a benign record frame and asks the model to complete the record. The migration is not cosmetic, because the video channel adds failure mechanisms that the text setting cannot express. We study ISC-G across five open video LLMs and locate its cause. The models do not lack a harm representation: on a small matched set, their own neutral yes/no probe ranks harmful inputs above benign twins almost perfectly. The failure lies in the \emph{decision} that maps this representation to the first generated token. This decision is calibrated for request-form inputs, so it does not follow the probe when harm arrives as task data. We propose Decision-Token Tuning (DTT), a small LoRA adapter that trains this first-token decision on a few dozen labeled harmful a

---

### [286] Answer or Abstain? Point-Token Evidence for Frozen 3D-LLMs

**链接**: https://arxiv.org/abs/2612.00479
**作者**: Michael Elgin, Shivanand Venkanna Sheshappanavar
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A good 3D-LLM should describe a point cloud fluently and still indicate when it can't answer. For example, every option is wrong, the question does not match the geometry, or the requested attribute is absent. Training the backbone to refuse couples that behavior with every other capability. This paper tests a narrower hypothesis: the projected point-token sequence of a frozen 3D-LLM, conditioned on the question, is enough to decide whether to answer or not. We introduce an evidence head that pools those tokens with the question, scores answer vs. abstain, and either emits a fixed refusal or leaves decoding unchanged. We apply this method to MiniGPT-3D (ACM MM'24) and GreenPLM (AAAI'25). We experiment with four unsolvable families: absent answer detection (AAD), incompatible answer set detection (IASD), incompatible visual question detection (IVQD), and unsolvable open-ended (OE). We test with 3D-FRONT, Crops3D, and Grocery-in-the-Wild (GIW529). We find that in most cases unsolvable ab

---

### [287] WADE: Wasserstein Distributional Alignment for Knowledge Erasure in LLMs

**链接**: https://arxiv.org/abs/2612.00534
**作者**: Hanyu Pei, Shang Liu, Zeyan Liu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine unlearning for large language models aims to remove the influence of specified forget data while preserving retained knowledge. Retraining on the retained set is the gold standard, but is prohibitively expensive. Existing approximate methods typically optimize proxy forget losses or steer forget activations toward a single target vector, which can suppress forgotten answers without matching the distribution of forget-query behavior. We propose WADE, a closed-form activation-editing method that casts LLM unlearning as distributional alignment in activation space. WADE edits selected MLP down-projection matrices so that the mean and covariance of forget-query activations match a target distribution induced by unknown-entity prompts, under a second-order Wasserstein objective with a retain-key regularizer. A Bures-Procrustes reduction yields a non-iterative, ridge-regularized weight update that provably does not increase the surrogate objective. On TOFU across three LLM families, 

---

### [288] Do Semantic Query Engines Need LLMs? An Experimental Study of Decision Models

**链接**: https://arxiv.org/abs/2612.00949
**作者**: Oktie Hassanzadeh, Long Vu, Dharmashankar Subramanian
**来源**: cs.DB cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic query processing engines (SQPEs) evaluate predicates written in natural language inside SQL by prompting large language models (LLMs), and many send the decisions a cheaper model is unsure of to a larger LLM. Yet a predicate often asks a question with a fixed set of answers, such as whether a review is positive, and a new kind of model targets such questions: decision models, small models that answer yes/no, choice and score questions with a probability for every answer. We present an experimental study of whether semantic query engines still need LLMs. Its key idea is to treat the reference as a variable. Every decision is scored against two references, the gold that people entered and what its text says, and every engine is calibrated with labels from the reference it is scored against. We run the study on SemBench and on DecideBench, a new benchmark whose answers combine many decisions through joins, quantifiers, negation and aggregates, in DecideSQL, a DuckDB-based engine 

---

### [289] Confident, Not Calibrated: Auditing System-One Decision Models and LLMs for Automated Triage

**链接**: https://arxiv.org/abs/2612.00235
**作者**: Nikhilesh Narkhede
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decision models that return a probability for every option in a single forward pass are being built to automate choices such as routing a support ticket, acting only when they are confident. That only works if their probabilities are calibrated, meaning that 90% confidence is right about 9 times in 10. We present an independent audit of this confidence for Laya, an open System-One decision model, on CLINC150, Banking77 and MASSIVE (11 languages, 35 configurations), and compare it on the same items with an open LLM, Qwen3-8B. Laya is confident but not calibrated, and in no consistent direction: its probabilities are too low on one benchmark and too high on the others, and its own shipped temperatures make them worse in both directions. Its answers change with the order of the options (only 28% of items keep their answer across 11 orderings), its accuracy falls from 79% to 46% between 20 and 40 options, and it fails silently in low-resource languages (17% accuracy at 69% confidence on Kh

---

### [290] RectifyFlow: Plan Upfront, Rectify Selectively for Cost-Efficient Edge-Cloud Tool-Using Agents

**链接**: https://arxiv.org/abs/2612.01860
**作者**: Weixiang Han, Linzhuang Zou, Yi Liu, Chenyang Si, Cong Wang, Caifeng Shan 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using agents increasingly rely on cloud LLMs to execute complex multi-step workflows, but repeated LLM calls incur substantial monetary cost. Edge-side small models (SMs) offer a cheaper alternative, yet their weaker reasoning can compromise execution quality. Edge-cloud collaboration therefore promises a better quality--cost trade-off, but existing approaches remain inefficient for tool use: iterative execution triggers frequent cloud interactions, while local decision errors can propagate through dependent operations and cause costly replanning. We propose RectifyFlow, a cost-efficient edge--cloud framework that minimizes cloud involvement while containing edge-side execution errors. First, Dual-View Plan Construction produces structured plans that guide the edge SM through multiple dependent operations with limited cloud intervention, avoiding repeated cloud reasoning during execution. Second, when execution deviates from the plan, Dependency-Aware Plan Rectification identifies

---

### [291] Nonmember-Law Matching for Suppressing Unlearning Signatures

**链接**: https://arxiv.org/abs/2612.00536
**作者**: Hanyu Pei, Shang Liu, Yufei Xia, Zeyan Liu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine unlearning can suppress a language model's knowledge of forget data while leaving it vulnerable to membership inference: forget examples remain distinguishable from data the model was never trained on, revealing which records were used in training or targeted for removal. Existing LLM unlearning objectives lower forget likelihoods or redirect internal representations without reference to nonmember behavior, so unlearning can stop short or overshoot, and both leave identifiable signatures. We propose Nonmember-Law Matching (NML), which uses the original model's likelihoods on nonmembers as the target for forget examples. NML matches the distribution of forget-example negative log-likelihoods to this nonmember reference and preserves retained behavior through distillation, without requiring a retrained model. On two unlearning benchmarks, TOFU and MUSE-News, NML substantially reduces unlearning signatures under multiple likelihood-based attacks while maintaining forgetting and ut

---

### [292] Think Before Watching: Planning to Select Frames for Video Understanding

**链接**: https://arxiv.org/abs/2611.39331
**作者**: Heng Yu, Yue Zhao, Mohammad Abbasi, Juze Zhang, Ehsan Adeli
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video understanding requires models to capture complex spatial and temporal dependencies across long sequences; yet, processing every frame is computationally expensive and often redundant. We present Think Before Watching (TBW), a training-free, planning-guided frame-selection framework that enhances video understanding without modifying the underlying model. Before feeding frames into a vision-language model, an LLM planner sequentially decides which temporal region to inspect next and when to stop. A VLM executor evaluates each proposed region for question-relevant evidence. By thinking before watching the video, our method avoids wasting computation on uninformative segments and focuses processing on useful evidence. TBW is plug-and-play in existing video models without any additional training. Extensive experiments demonstrate that our approach improves accuracy across diverse video-understanding tasks, including long- and short-term reasoning, egocentric and exocentric settings, 

---

### [293] OEIS-Equiv: Evaluating Code Reasoning in Large Language Models via Equivalence Proofs

**链接**: https://arxiv.org/abs/2611.39250
**作者**: Yehua Lin, Yin Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to turn natural language into code. But does this mean LLMs can reason about code? Existing evaluations can hardly tell, because most use familiar code and check only answers. We therefore turn to code that is valid but unfamiliar. We pair a program found by automated search, written in a Lean 4 domain-specific language, with one that an LLM generated for the same integer sequence. We then ask models to prove the two equivalent. Accordingly, we introduce OEIS-Equiv: 200 such tasks, each with a Lean-verified reference proof. DeepSeek-V4-Pro, which wrote all the LLM-generated programs, proves no pair equivalent, even after reasoning for tens of thousands of tokens per task. No other model proves more than a few. Even on tasks that a single line of automated tactics can prove, most are proved by no model. Thus, for LLMs, writing correct code and reasoning about code are not the same thing.

---

### [294] EvoSkill3D: Benchmarking Skill-Centric Recursive Self-Improvement in 3D Coding Agents

**链接**: https://arxiv.org/abs/2611.38648
**作者**: Bolong Feng, Tianyu He, Pengfei Zhou, Zeyu Liang, Wenbo Yuan, Yihan Ma 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in LLM-based agents have enabled code-driven 3D modeling. Existing benchmarks evaluate diverse modeling tasks using geometric, structural, and visual metrics. However, they primarily focus on individual task outcomes, leaving skill acquisition from feedback, cross-task transfer, and multi-skill composition largely unexplored. We introduce \textbf{EvoSkill3D}, a unified benchmark and recursive self-improvement framework for studying skill evolution in 3D coding agents. EvoSkill3D-Bench comprises 1,000 reconstruction tasks organized around five foundational modeling skills, including challenging multi-skill scenarios. By integrating skill-oriented task organization with ground-truth-based evaluation, it provides fine-grained geometric feedback to diagnose modeling deficiencies and guide skill refinement. Building on this design, we develop EvoSkill3D-RSI, an Actor--Evaluator--Evolver framework that enables agents to learn from experience and accumulate reusable skills acr

---

### [295] Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents

**链接**: https://arxiv.org/abs/2612.01681
**作者**: Ziheng Wang, Chengyi Yang, Renxu Bao, Zhishang Xiang, Chengsong Huang, Wenhao Li 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in the interaction history is sufficient for later decisions and struggle with accumulating context noise and irreversible context compaction. To address these challenges, we propose Self-Context, a graph-based plug-and-play framework between the LLM and its native harness. It allows the LLM to take over context management through two components: graph management for structured exploration and history management for preserving critical interaction details. Graph management records exploration attempts and their findings in an editable working graph. History management uses fold and unfold to replace interaction history with summary notes and restore the original history when needed. Extensive experiments on three ag

---

### [296] FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models

**链接**: https://arxiv.org/abs/2611.39311
**作者**: Jiangneng Li, Xianzhi Zeng, Peiqi Yin, Wenchao Zhou, Gao Cong, Cheng Long
**来源**: cs.CL cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Detecting hallucinations and other errors in LLM-generated responses is essential for accuracy-critical applications, such as financial analysis and healthcare. Sampling-based hallucination detection and evidence-based correction turn a single answer into a pipeline of interdependent language-model calls. However, the evaluation and verification required by these workflows increase the cost and latency of producing a final answer, motivating more efficient execution. This pipeline contains two useful forms of redundancy: independently sampled responses can share identical token prefixes, while corrections often retain portions of the original answer. We present FastDC, an inference serving system for efficient execution of hallucination detection and correction. It shares model computation across identical prefixes during detection and query generation, and verifies existing text as speculative candidates during correction. FastDC overlaps correction checks while preserving revision or

---

### [297] Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge

**链接**: https://arxiv.org/abs/2612.01547
**作者**: Harshul Jain, Parv Khatri, Tanya Sah, Mohammed Abraar, Sreedath Panat
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Health questions often span allopathic medicine, Ayurveda and fitness advice. An agent that retrieves from all three can merge their disagreeing positions into one confident answer without saying so; we call this silent blending. We test whether tracking each passage's paradigm helps disclose it. We build a 710-chunk provenance-tagged corpus and a frozen 315-question test set (87 with disagreeing paradigms); an LLM judge detects disagreement and a selective policy discloses it. Against generic RAG with the same six-chunk budget, paradigm-aware retrieval raises conflict F1 from 45.8 to 51.7, lowers silent blending from 62.1% to 57.5% and false disclosure from 10.5% to 8.3%, and raises paradigm F1 from 86.8 to 88.7, but no difference is significant (exact McNemar p = 0.52). The configuration was chosen after a gated variant tied generic RAG, and an AI workflow wrote the questions and labels. In a blind check of 50 judge inputs by two annotators (Cohen's kappa = 0.56 between them), the ju

---

### [298] When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs

**链接**: https://arxiv.org/abs/2612.01955
**作者**: Ruochen Cui, Qianqian Xu, Shilong Bao, Boyu Han, Zhiyong Yang, Qingming Huang
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> One-Token Procedural Memory TokMem has recently emerged as a parameter-efficient paradigm for storing and reusing task-solving procedures in large language models (LLMs), where each procedure is encoded as a compact memory token. This paper investigates a more challenging scenario in which a LLM must reliably orchestrate a sequence of consecutive procedure recalls within a single generation. We identify a fundamental limitation of TokMem-style procedure chaining: while memory tokens provide explicit entry points to individual procedures, the transitions between procedures remain implicit. This overlooked handoff mechanism causes next-procedure selection to become increasingly fragile as procedural chains grow longer. To address this issue, we propose Transition-Aware Procedural Memory (TapMem), a lightweight framework that explicitly models inter-procedure handoffs. The key insight behind TapMem is to formulate each procedure transition as a boundary-conditioned selection problem. Sinc

---

### [299] Listenability of Synthetic Speech: On the Effect of Linguistic Registers in Text-to-Speech Input

**链接**: https://arxiv.org/abs/2611.40840
**作者**: Maja J{\o}nck Hjuler (GETALP, QUT), Tuyet Katie Nhi Tran (QUT), Laurianne Sitbon (QUT)
**来源**: cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With the rapid advancement of Large Language Models (LLMs), LLM-generated text is increasingly being used as input for speech synthesis, yet little is known about its listenability compared to other linguistic registers. This paper presents a preliminary study of listenability across conversational, formal written, simplified written, and LLM-generated registers in terms of listener effort and comprehension during synthesized delivery. An experiment with 47 participants measured subjective mental effort, cognitive load, and cued recall in a within subjects design. Register characteristics were examined through readability metrics and Biber's Multi-Dimensional Analysis. Our findings indicate higher listenability for synthesized speech from written sources compared to radio transcripts, demonstrating the intricacies of language and register. Furthermore, LLM-generated text was as listenable as Wikipedia-sourced text, supporting its suitability in synthetic speech applications.

---

### [300] Agreement With Humans Is Not a Property of the Judge

**链接**: https://arxiv.org/abs/2611.39969
**作者**: Diya Narayanan
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges are commonly evaluated by correlating their scores with human ratings. This correlation is often interpreted as evidence of how well the judge evaluates outputs. Using the two annotator panels SummEval (Fabbri et al., 2021) released over the same 1,600 summaries, one judge's scores correlate 0.43-0.61 with the three experts and only 0.03-0.07 with the five crowdworkers. The crowd panel is not noise: a three-expert panel predicts it no better than the judge does, and scaling the judge 64x does not close the gap. Both panels' aggregates are reliable, so correcting for annotator noise declares both targets sound and reliability is blind to the failure. Since judge scores increasingly gate model comparisons, an agreement figure reported without naming the panel it was computed against cannot carry the conclusion it is usually asked to support.

---

### [301] SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation

**链接**: https://arxiv.org/abs/2611.41420
**作者**: Xiangyuan Xue, Yifan Zhou, Shengji Tang, Zidong Wang, Zeyu Lu, Zhenfei Yin 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Integrating context compaction techniques into agentic reinforcement learning (RL) allows large-language-model (LLM)-based agents to overcome the limit of the context window and to explore and learn more thoroughly on long-horizon tasks. However, current compaction-integrated agentic RL supervises trajectories only with sparse outcome rewards, which cannot tell whether a failed task results from errors or omissions in a summary or from incorrect decisions. This difficulty in credit assignment leads to a cold-start problem, making it hard for the model to learn to produce good summaries from scratch. In this work, we propose Suffix-Compatibility Estimation (SuffiCE). SuffiCE uses deferred summarization to postpone the application of a summary and obtain reference actions under the original context, and then uses compatibility scoring to compare the likelihoods of these actions under the original and compacted contexts, which provides a local reward for the summary without additional sup

---

### [302] Can LLMs Recover Visual Evidence Lost to Token Compression?

**链接**: https://arxiv.org/abs/2611.40030
**作者**: Zhiyao Lin, Emily Parker, Yucheng Shen, Gabriel Adineera, Ethan Bennett
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual token compression can remove small details or make surviving evidence difficult for a language decoder to use. Recent weight-space programming results motivate asking whether an LLM can repair such failures by editing a compressed model. We formulate this question at a fixed token count and distinguish edits before the visual bottleneck from edits downstream of an unchanged representation. For identical compressed inputs and the same question, downstream editing cannot give different answers to two images that the bottleneck has made indistinguishable. Upstream editing can change this equivalence relation while preserving token count. We specify a restricted weight-editing protocol, paired held-out evaluation, and controls for edit location, magnitude, and increased visual capacity. A reanalysis of published Adaptive-VoCo results motivates these controls: its normalized advantage over a reproduced one-token baseline is strongly influenced by ScienceQA-Image and uses a variable o

---

### [303] When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents

**链接**: https://arxiv.org/abs/2612.02313
**作者**: Amin Banayeeanzade, Mengxuan Hu, Qingchuan Yang, Faisal Hamman, Zhiqi Huang, Sai Praneeth Karimireddy 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in AI increasingly rely on agents that iteratively refine their responses at test time using feedback from an environment. Yet it remains unclear what type of feedback most effectively enables an agent to make discoveries beyond its existing capabilities. We investigate this question using a controlled testbed of coding problems spanning different difficulty levels. We compare six forms of feedback most commonly used in practice: detailed execution reports, aggregate performance scores, self-reflection, external LLM code review, failures on LLM-generated tests, and ground-truth hints written by human experts. Using this framework, we show that feedback effectiveness depends strongly on problem difficulty: On easy problems, nearly all feedback types enable the agent to reach full accuracy when the agent was unable to solve them in the initial attempt. On medium problems, feedback derived from ground-truth solutions yields the largest improvement (40.4%), followed by feed

---

### [304] Omokage: Understanding How Agents Develop and Optimize HPC Kernels on GPUs

**链接**: https://arxiv.org/abs/2611.39217
**作者**: Lingqi Zhang, Jens Domke, Chen Zhuang, Du Wu, Zhengyang Bai, Mohamed Wahib
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are becoming a part of performance engineering. However, existing evaluations mostly report end-to-end speedups under fixed budgets rather than examining how agents optimize code. In this paper, we evaluate general coding agents on GPU high-performance computing (HPC) kernels. We build Omokage, a sandbox-based inspection framework: it isolates execution, hides ground truth, pairs deterministic verification with LLM-assisted bug reproduction, and analyzes the code and execution traces an agent leaves behind. On NVIDIA B300 GPUs, 28 models across Claude Code, Antigravity, Codex, and OpenCode port 30 PolyBench kernels from serial C to CUDA without a budget limit. We measure attainment against researcher-validated roofline bounds and verify floating-point solutions against a higher-precision reference and integer solutions exactly. Gemini 4 Neon reaches a geometric mean of $2.0\times$ of the bound and Opus 5.5 reaches $1.6\times$, while the best open-weight model, Kimi K3, re

---

### [305] Scalable, Training-Free Visual Language Robotics: A Modular Multi-Model Framework for Consumer-Grade GPUs

**链接**: https://arxiv.org/abs/2502.01071
**作者**: Marie Samson, Bastien Muraccioli, Fumio Kanehiro
**来源**: cs.RO cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The integration of language instructions with robotic control, particularly through Vision Language Action (VLA) models, has shown significant potential. However, these systems are often hindered by high computational costs, the need for extensive retraining, and limited scalability, making them less accessible for widespread use. In this paper, we introduce SVLR (Scalable Visual Language Robotics), an open-source, modular framework that operates without the need for retraining, providing a scalable solution for robotic control. SVLR leverages a combination of lightweight, open-source AI models including the Vision-Language Model (VLM) Mini-InternVL, zero-shot image segmentation model CLIPSeg, Large Language Model Phi-3, and sentence similarity model all-MiniLM to process visual and language inputs. These models work together to identify objects in an unknown environment, use them as parameters for task execution, and generate a sequence of actions in response to natural language instr

---

### [306] How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation

**链接**: https://arxiv.org/abs/2612.01979
**作者**: Jiyu Tian, Liming Chen
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Relation-free graph-based retrieval-augmented generation avoids complex relationship extraction and is crucial for improving large language model performance. However, while existing methods reduce offline indexing costs, they are prone to relation mismatch during graph propagation and overlook the diverse coverage of evidence across query relationships. To address these issues, we propose SynCoRAG, a lightweight graph retrieval method that integrates Syntactic constraints and evidence Coverage awareness. Specifically, we first construct a relation-free syntactic hierarchical graph that incorporates syntactic knowledge in the offline indexing stage and use syntactic relation matching as a complementary constraint beyond semantic similarity in the online propagation stage, which achieves relation-aware entity activation while maintaining linear scalability. Furthermore, we design a coverage-aware evidence retrieval mechanism that uses Personalized PageRank to recall globally relevant pa

---

### [307] Discovering Practical Algorithms for Least Squares using Language Models

**链接**: https://arxiv.org/abs/2611.40024
**作者**: Marco Pirazzini, Robert Tjarko Lange
**来源**: math.NA cs.LG cs.MS cs.NA
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Least squares is a central problem in scientific computing with applications across many domains such as the natural and social sciences. The design and implementation of state-of-the-art algorithms for solving least squares are often based on worst-case theoretical analysis and tailored to provide numerically stable solutions. These principles are often too conservative in real-world settings, incurring severe runtime slowdowns. Manually designing per-use-case algorithm implementations, on the other hand, requires domain knowledge and tedious trial-and-error. In this work, we leverage recent progress in large language model-guided automated discovery to automate the design of practical algorithms for numerical linear algebra applications. More specifically, our methodology frames the search for practical least squares algorithms as a meta-discovery problem: given a family of downstream solver tasks, we combine language model-guided algorithm evolution with robust meta-evaluation accou

---

### [308] CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models

**链接**: https://arxiv.org/abs/2612.01116
**作者**: Saikat Mondal, Deeksha Varshney, Mamta, Lokesh Sahuji, Asif Ekbal
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are aligned through instruction tuning, preference optimization, and other post-training techniques intended to align their behavior with human values and safety policies. These techniques aim to make models refuse requests for harmful content. However, aligned LLMs still remain vulnerable to jailbreak attacks that preserve harmful intent while altering the surface form of a request. While prior work has examined multilingual jailbreaks, most approaches rely on translated prompts or generic stylistic obfuscation, and overlook harmful intent expressed through culturally grounded figurative language. In this work, we introduce CulturaVerse, the first multilingual attack framework to evaluate robustness of LLM safety alignment using culturally grounded figurative transformations across Indian languages. CulturaVerse transforms harmful queries using language-specific cultural references, symbolism, and figurative expression across English, Bengali, Hindi, Marat

---

### [309] Biomedical Evidence Conflicts: A Dataset and Benchmark for Multi-Source Question Answering

**链接**: https://arxiv.org/abs/2611.41125
**作者**: Jia Zhang, Tengfei Ma, Chengrui Xiang, Xiaofen Ouyang, Jiarui Lu, Daojian Zeng 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Navigating biomedical research requires synthesizing primary studies that frequently yield divergent conclusions, yet existing multi-source benchmarks largely assume consistent evidence and overlook reasoning reliability under conflict. To systematically evaluate how reliably large language models (LLMs) reason over conflicting scientific evidence, we construct a large-scale structured dataset of 88,617 question-evidence instances across 296,348 PubMed records, annotated with four fine-grained evidence states, candidate answers, and granular support and attack links. Through expert review and LLM-based quality filtering, we curate a benchmark of 3,602 questions with verified labels and canonical references. Evaluating eight LLMs across evidence recognition, answering behavior, and reference agreement, we find that models systematically underestimate conflict severity and general reasoning outweighs biomedical specialization. While explicit policy guidance improves surface-level behavio

---

### [310] Deep Learning Transfer and Multimodal Evidence for Sonar UXO Classification

**链接**: https://arxiv.org/abs/2612.02203
**作者**: Winston E Anthony, Ted Fujimoto, Tom Grimes
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sonar classification of unexploded ordnance (UXO) requires discrimination between hazardous targets and visually similar clutter under variable viewing conditions. Pretrained deep-learning representations were evaluated for transfer to sonar, together with additional looks and alternative forms of language-model evidence. The development archive contained 1,001 chips from 138 groups. Field evaluation used 316 chips from 41 explicitly typed contacts in the Sequim Bay 2023 survey, including 32 ordnance-containing and nine clutter contacts. With the CLIP visual encoder held fixed, a supervised readout achieved contact-level ROC-AUC 0.882; image-text similarity achieved 0.778. On a fixed 36-contact subset, expected AUC increased from 0.696 with one look to 0.831 with six; five looks retained AUC 0.819. Astra/N4 achieved the highest original direct-LLM AUC, 0.684, among 28 configurations. Across three unchanged image-only runs, substantially more repeatable discrimination was obtained from 

---

### [311] VidSum-R1: Optimizing Video-to-Video Summarization with GRPO

**链接**: https://arxiv.org/abs/2611.41138
**作者**: Andreas Goulas, Evlampios Apostolidis, Vasileios Mezaris, Ioannis Patras
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generic video-to-video summarization aims to select informative content from a video to form a video summary under a predefined duration budget. Earlier methods in this domain score frozen visual features or intermediate captions, which limits representation quality. Recent generative approaches based on large language models (LLMs) are typically trained via supervised methods, without explicitly optimizing task-specific metrics. To address these limitations, we introduce VidSum-R1, a framework, which adapts a pretrained video LLM through supervised fine-tuning (SFT) and Group Relative Policy Optimization (GRPO). In contrast to other generative methods that output or score only the selected frames, our model learns an adaptive variable-length interval representation that scores the entire video timeline in a single LLM response. This lets the model adapt the temporal granularity of its scores to each video. SFT establishes this representation from reference importance score annotations

---

### [312] Cyber Threat Classification Under Non-Stationary Environments: An Adapt In-Context Learning (Adapt-ICL) Approach

**链接**: https://arxiv.org/abs/2612.00300
**作者**: Chengjun Zhang, Yang Gao, Benjamin Ampel, Sagar Samtani
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained large language models (LLMs) have demonstrated significant potential for cybersecurity analytics; however, evolving threat behaviors and shifting data distributions can undermine their reliability following deployment. Most existing adaptation methods require continual parameter updates, whereas retrieval-based in-context learning typically assumes that historical demonstrations remain representative over time. To overcome these challenges, Adapt-ICL is introduced as an inference-time adaptation framework that integrates Temporal Global Memory Evolution with Memory-Conditioned Hybrid Retrieval, while maintaining a frozen pretrained LLM backbone. Adapt-ICL is evaluated on the EMBER2024 malware benchmark using six general-purpose and cybersecurity-specific LLMs. Experimental results indicate that Adapt-ICL surpasses existing ICL-based approaches on Accuracy across all six LLMs and on Macro-F1 for five of the six, reduces the performance gap with continual fine-tuning, and sust

---

### [313] Beyond Group Size: The Spectral Geometry of Plackett-Luce Supervision

**链接**: https://arxiv.org/abs/2611.38105
**作者**: Anjan Goswami
**来源**: cs.AI cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM post-training increasingly uses ranked groups of candidate responses rather than isolated pairwise choices. But a complete ranking is not simply a collection of independent pairwise comparisons: under the Plackett-Luce model, candidates are selected sequentially, so a pair contributes information only while both members remain in the ranking. We show that the Fisher information in a complete ranking has an exact graph representation with two distinct ingredients. The first is classical pairwise discriminability: candidates with similar scores reveal more about their score difference than candidates whose ordering is nearly certain. The second is listwise exposure: even when a pair's own scores stay fixed, its contribution changes with the other candidates because they determine how long the pair remains jointly active. We derive universal bounds on this exposure and use them to relate the exact Plackett-Luce Fisher operator to a much simpler reward-gap graph. The graph's connectivi

---

### [314] Interactions with large language models increase support for refugees

**链接**: https://arxiv.org/abs/2611.37984
**作者**: Amirsiavosh Bashardoust, Ksenia Bykanova, Sebastian Maier, Abdurahman Maarouf, Dominique Geissler, Yash Raj Shrestha 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Public support for refugees remains limited across many countries, and, in particular, scalable strategies to increase support are still scarce. Here, we test whether brief conversations with large language models (LLMs) can positively shift attitudes toward refugees and related policy support. For this, we introduce a set of dialogue-based LLM interventions designed to promote reflection, empathy, and perspective-taking; these include: (1) an interview-style interaction to encourage self-reflection, (2) an empathy-focused dialogue, and (3) an immersive roleplay. For comparison, we also test (4) a debunking condition that provides factual corrections. We evaluate these interventions across three large, preregistered experiments ($N = 1358$ in total). In Study 1 ($N = 554$, U.K.), we find significant within-subject effects for both the empathy-focused and the roleplay intervention. For example, the roleplay intervention increased support for refugee support by $9.7$ percentage points (p

---

### [315] Generative Curation Yields Bigger and Better Data for Pretraining LLMs

**链接**: https://arxiv.org/abs/2612.02061
**作者**: Michael J. Ryan, William Held, Suhas Kotha, Yejin Choi, Diyi Yang, Percy Liang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern large language models (LLMs) are pretrained largely on data curated from the internet. Because of the web's vast scale, pretraining relies on inexpensive curation: heuristic rules and classifiers to extract text from HTML and filter documents. We introduce Generative Curation with LLMs (GC-LLM), which replaces both stages with an LLM and a natural language specification of useful training data. The LLM follows the spec to transform raw HTML into training text or discard unsuitable documents. On a fixed pool of Common Crawl data, GC-LLM yields 13.5 times as many training tokens as DCLM and 1.3 times as many as Nemotron-CC. Across models with 157M, 1B, and 2.9B parameters and two LM evaluation suites, models pretrained on these tokens achieve lower bits per byte (bpb) than both baselines by up to 12.9%. To make this approach practical at web scale, we distill GC-LLM into a fast cascade comprising FastText, a 26M-param transformer, and a 68M-param BERT model, which we call Generati

---

### [316] Evaluating Customer Simulators: How Well Do They Mimic Humans?

**链接**: https://arxiv.org/abs/2611.41302
**作者**: Morgan Veyret, Quentin Brabant, G. Charbel N. Kindji and Lina Rojas-Barahona
**来源**: cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study the ability of fine-tuned small language models (SLMs) to simulate both realistic customer turns and entire conversations in a technical support messaging setting. To this end, we conduct experiments on a real customer-assistant conversations dataset, training SLM-based simulators from different families. We evaluate the simulators at both the turn and conversation levels, via a variety of metrics: Classifier Two-Sample Test (C2ST), text-generation metrics, LLM-as-a-judge and human evaluation of coherence and realism. We find that fine-tuned SLMs ($\le$1B parameters) are able to mimic real customer conversations better than \textit{gpt-4o-mini}, in particular, \textit{Qwen2.5-0.5B-Instruct} outperforms all the others in terms of realism according to C2ST metrics and human annotators. Interestingly, Transformer-based C2ST aligns reasonably well with human judgement in this setting, yielding the same top- and bottom-ranked models. However, identifying relevant and reliable metri

---

### [317] Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing

**链接**: https://arxiv.org/abs/2612.01132
**作者**: Dahyun Jung, Jaehyung Seo, Heuiseok Lim
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-Augmented Generation (RAG) has been widely adopted to enable Large Language Models (LLMs) to ground their responses in external knowledge sources. Nonetheless, recent studies show that conflicts between the retrieved external knowledge and the model's parametric knowledge can lead to hallucinatory outputs, and this problem is exacerbated when the retrieved documents contain noise. In this work, we propose Conflict-Aware Representation Editing (CARE), an inference-time representation editing method for improving LLM robustness under noisy knowledge conflict settings. CARE learns a latent editing direction from intermediate representations associated with evidence-aligned and conflict-associated erroneous generations, and uses this direction to mitigate conflict-associated activation patterns during inference. We evaluate CARE across Question Answering (QA) benchmarks and LLMs, showing improvements over retrieval-based and conflict-mitigation baselines, especially under noisy r

---

### [318] Prompt-Based Speculative Decoding for Grammatical Error Correction

**链接**: https://arxiv.org/abs/2612.01605
**作者**: Ryszard Staruch, Filip Grali\'nski
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates LLM inference by drafting tokens that the target model verifies in parallel, making the output exactly the same as with standard decoding. Grammatical error correction (GEC) is a natural fit -- the output largely reuses spans of the input, so drafts can be taken from the prompt itself. Prior work on prompt-based speculation for GEC, most notably aggressive decoding (AD), targets seq2seq models evaluated only at batch size 1. We present the first systematic study of prompt-based speculative decoding for GEC with decoder-only LLMs under batched serving, covering aggressive decoding and n-gram drafting across English, German and Ukrainian document-level datasets and batch sizes up to 128. Prompt-based drafting reaches a 12.24x speedup at batch size 1, whereas a draft-model baseline is slower than autoregressive decoding in 53 of 60 configurations. We further introduce PAN-SD, a position-aware variant of n-gram drafting that breaks ties among equally long m

---

### [319] An Empirical Study of Vulnerability Localization with Third-Party Reports

**链接**: https://arxiv.org/abs/2612.00291
**作者**: Mingsheng Cai, Joanna Cecilia da Silva Santos, Adriana Sejfia
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Third-party vulnerability reports are indispensable to software security maintenance, yet they describe how a vulnerability manifests rather than where it resides in code. Software engineers take 24 days to 9 months to localize and fix a reported vulnerability, leaving systems exploitable in the meantime. Automating this process is therefore critical. A natural starting point towards automation is records of past vulnerabilities. However, their value for automated localization has yet to be investigated. In this research, we conduct a large-scale empirical study using PrismVul, a benchmark of 6,851 vulnerability entries from 831 Open-Source Software (OSS) projects spanning 11 programming languages. Each benchmark entry links a third-party report to the corresponding vulnerable code. We evaluate four technique families: statistical methods, machine learning, code retrieval, and LLM agents, alongside general bug localization methods. Our results indicate that automated vulnerability loca

---

### [320] SqlToViz: A Contract-Pinned, Portable Pipeline for Recommending Chartsfrom SQL Queries and Result Sets

**链接**: https://arxiv.org/abs/2611.38795
**作者**: Juan Manuel Castillo Pinto
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chart recommenders usually start from a table, a corpus of charts, or a natural-language request. Many applications, however, hold only a SQL query and its result set. We describe SqlToViz, a pipeline that recommends one of ten base chart classes (expanded deterministically to twenty visualizations plus a table fallback) from the query text and the executed result. The pipeline is built around a frozen, versioned feature contract (16 lexical SQL features, 16 table-level data features, 28 per-column features), a small ONNX classifier, hard semantic con- straints that fail closed to a table, and cross-runtime parity fixtures so that Python, TypeScript and .NET implementations compute identical features. We report what has been measured: a leakage-audited synthetic benchmark; a held-out evaluation of 100 real queries against the agreement of LLM annotators (three models and one AI-filled workbook of unknown model, not independent of one another); an external evaluation on nvBench, whose l

---

### [321] A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model

**链接**: https://arxiv.org/abs/2611.41820
**作者**: Ke Zhang, Pengzhen Lin, Zhouxing Shi, Maziar Raissi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We describe our open-track entry in the Lean Refactor Arena, a general LLM agent harness for formal theorem proving and proof refactoring rather than a trained model: it applies to any Lean 4 proof (including Mathlib-based projects), and its prompts contain no proof techniques or content written for particular problems. A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it. The agent edits the reference proof through tools that compile and score it in the problem's own Lean project, and every valid proof is kept as a scored candidate. Each problem runs a discovery and then a refinement phase; long conversations are rebuilt from checkpoints, model-free passes improve the best candidate, and the final choice compiles candidates on every Lean version the problem lists. All problems run concurrently in one job 

---

### [322] VideoVera: Verifiable Process Reward for Video Reasoning

**链接**: https://arxiv.org/abs/2611.39100
**作者**: Yiling Ma, Chuhan Li, Xin Eric Wang, Ming-Hsuan Yang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A correct final answer can conceal errors in a multimodal foundation model's intermediate reasoning, yet final-answer rewards provide no direct feedback on these errors. We introduce VideoVera, an annotation-driven pipeline that generates video question-answer pairs and verifiable reasoning traces from existing dataset annotations. Across eight spatial, temporal, and route reasoning tasks, task-specific rules convert action segments, 3D object locations, camera poses, and navigation trajectories into reference answers and ordered reasoning steps. These traces enable deterministic checking of model-generated steps and support both process evaluation and graded reinforcement learning rewards, without per-example manual or LLM-based trace annotation. Using this pipeline, we construct VideoVera-27k for GRPO fine-tuning of Qwen3-VL-8B-Instruct and VideoVera-Bench, a benchmark of 1,000 examples with sampled human quality checks. Our trained model achieves the highest MCQ accuracy (55.8%) and

---

### [323] ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages

**链接**: https://arxiv.org/abs/2612.01254
**作者**: Zhihua Wang, Nan Li, Ziyang Chen, Yunhao Feng, Songyang Wu
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rampant cyber-enabled fraud has escalated into a severe global public-safety crisis, causing massive economic losses and grave threats to social stability. Existing public datasets primarily focus on narrow forms of online fraud, such as phishing or brand impersonation, and typically provide coarse labels, which hinders comprehensive understanding of cybercrime in the real world. We present ScamWeb, a high-quality multimodal and multilingual benchmark for cyber-enabled fraud webpages. It contains over 10,000 curated webpages covering 25 cyber-enabled fraud subtypes, each including full-page screenshots and audited MHTML evidence. In particular, 3,416 fraudulent webpages are annotated with bounding boxes with human-written rationales for explainable analysis. We further propose ScamDet, a unified framework designed for joint tasks of fraud detection, multiclass classification, evidence grounding, and rationale generation. It is a training-free LLM-VLM baseline that integrates URL, textu

---

### [324] DriveEL: Learning to Drive from Experience

**链接**: https://arxiv.org/abs/2612.01252
**作者**: Yuehao Song, Yueting Zhu, Kaicheng Zhang, Shaoyu Chen, Hao Gao, Hui Sun 等 (8 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous driving is commonly optimized with human-provided supervision, from expert demonstrations in behavior cloning to manually designed rewards in reinforcement learning. Experience learning offers a new paradigm in which agents extract reusable knowledge from their own behaviors and outcomes to improve their policies. Motivated by this paradigm, we introduce DriveEL, the first experience learning framework for autonomous driving. DriveEL extracts reusable driving principles from on-policy trajectories through an LLM-based experience extraction pipeline that analyzes driving scenes, behaviors, and evaluation feedback. To effectively leverage these experiences, we propose a two-stage training strategy that establishes experience utilization and progressively internalizes its advantages. In Stage 1, we use experience-guided SFT to establish the policy's ability to leverage extracted experiences for improved planning. In Stage 2, experience internalization employs on-policy context 

---

### [325] CSBench: Evaluating Project-Level System Construction in Computer Science

**链接**: https://arxiv.org/abs/2611.39717
**作者**: Hongli Yu, Huang-ang Gao, Botian Wang, Hanlin Wu, YiFei Wang, Daoguang Zan 等 (10 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While LLM-based coding agents have advanced to repository-scale engineering, existing benchmarks predominantly focus on software maintenance, overlooking the foundational capability of system construction. We introduce CSBench, a benchmark evaluating project-level Spec-to-Code implementation across core computer science domains (e.g., OS, compilers, databases). CSBench features 100 expert-curated tasks from top-tier university assignments within containerized environments. Evaluating 9 state-of-the-art LLMs reveals a stark performance disparity: even the strongest model, GPT-5.2, achieves 94.44% on Machine Learning tasks but only 34.78% on the broad System category. Our analysis highlights persistent challenges in systemic reasoning and construction knowledge. Agents often stop before completing all requirements or fail to use execution feedback to identify and fix underlying problems. These findings motivate CSBench as a testbed for evaluating and improving system construction capabil

---

### [326] ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?

**链接**: https://arxiv.org/abs/2612.00888
**作者**: Tianai Sheng, Liangyu Li, Ruijia Feng, Peijia Hou, Yihua Lu, Haoxiang Xu 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When LLM agents cooperate, they may overlook dependencies, make incompatible choices, or fail to maintain a shared plan. To better identify these problems and advance agent collaboration, we introduce ArkBench, which quantifies agents' synergy awareness by evaluating whether they can leverage the gains that arise from combining cards. We build a parallelizable simulator based on Arknights with a visual decoupled agent interface and use it to evaluate eight models across 112 valid episodes at difficulty 12. ArkBench evaluates advantage and spatial composition, which capture agents' synergy awareness to select and position units. We compile 446 last-battle records representing 325 hours of expert gameplay. We use a fixed subset of 403 records to estimate alliance-pair weights for the advantage composition score. Our analysis identifies the observed failure mode.

---

### [327] FIMOSS: Fair In-Context Learning via Multi-Objective Subset Selection

**链接**: https://arxiv.org/abs/2612.01685
**作者**: Manish Chandra, Debasis Ganguly, Iadh Ounis
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In-context learning (ICL) allows large language models (LLMs) to perform diverse NLP tasks without parameter updates. However, the data-driven nature of LLM pre-training often results in latent societal biases that manifest in ICL predictions. While bias mitigation has been widely studied for parametric models, fairness in ICL where predictions are conditioned on exemplars in the prompt without updating model parameters, remains comparatively underexplored. In this paper, we propose FIMOSS (Fair ICL with Multi-Objective Subset Selection), a novel framework that treats training data subset selection as a multi-objective submodular optimisation problem. FIMOSS identifies a subset of training data that improves predictive fairness without statistically significant loss in task effectiveness using ICL. Our experiments on text classification benchmarks demonstrate that by utilising subsets as small as 80% of the original training data, FIMOSS improves fairness metrics in relative terms by u

---

### [328] Wait...what was I doing? A Case Analysis of How Compaction Methods Shape a Coding Agent's Continuity in Task and Metacognitive Stance

**链接**: https://arxiv.org/abs/2611.38421
**作者**: Felix Woolford and Keisuke Suzuki
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an LLM coding agent's context window fills, compaction replaces its history with something shorter. Compaction (context compression) methods are usually judged by whether relevant information survives or how a compacted agent performs on benchmarks. We instead ask whether the agent carried on in its task as it was doing before compaction. In the Pi coding-agent harness, we compare Pi's default model summary with two alternatives: transparent-compact-pi (TC), our own design, and pi-vcc, a third-party extension taking a similar approach. We tested them on a natural case from an agentic-coding session, in which an agent using a local model (Qwen3.8-27B) settled on a solution to its task, but after its first compaction, before building anything, changed course and produced a workaround. We forked the session just before compaction and varied the compactor over 35 runs per arm. TC continued the pre-compaction direction significantly more often than both alternatives; with compaction sw

---

### [329] RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding

**链接**: https://arxiv.org/abs/2612.01990
**作者**: Yunhao Wang, Hongyu Zhao, Zhenjia Mo, Zihao Qiu, Yong Zhao
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-speculative decoding accelerates large language model inference with a low-cost drafter derived from the target model, avoiding separate training, storage, and deployment. Existing methods mainly target dense models and skip whole layers or modules, underusing the expert-level sparsity of mixture-of-experts models. Moreover, their speedup potential often diminishes as batch size grows. The key challenge is therefore to construct training-free sparse draft paths for MoE LLMs that adapt to both input context and speculative-round dynamics. We present RIVET, a training-free and lossless self-speculative decoding framework for MoE LLMs. RIVET constructs sparse draft paths through a three-level decision hierarchy: historical verifier feedback identifies low-impact FFN layers for later-round skipping, router statistics assign per-layer expert budgets, and router scores select the active experts. The full target model verifies these drafts with the standard speculative acceptance rule, p

---

### [330] Evolving Loop Programs: Discovering How Frozen Transformers Should Loop

**链接**: https://arxiv.org/abs/2611.41108
**作者**: Yang Chen, Kaitai Shen, Xuemei Zhou, Teng Long, Vincent Tao Hu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reusing transformer blocks through loops can improve pretrained models without updating their weights. However, useful loops require coordinated choices about which blocks repeat, how hidden states evolve, and when computation is reused. We introduce Evolving Loop Programs (ELP), an offline LLM-based method for discovering executable inference programs with favorable quality-compute trade-offs. The search jointly edits loop structure, state-update dynamics, and execution controls, including sampling schedules, guidance, and intermediate-state reuse. The LLM writes diagnostic code and combines observations of model behavior with accumulated development evaluations to guide these edits. We retain nondominated programs for different operating priorities, then freeze their code and parameters. During deployment, these programs execute their loops without further calls to the search LLM. Experiments span image, video, and text using separately searched programs. For images, diffusion transf

---

### [331] Certifying That an Agent Skill Helps: Anytime-Valid, Resubmission-Proof and Verifiable Admission for Skill Registries

**链接**: https://arxiv.org/abs/2611.40028
**作者**: Sai Praveen Chettupalli, Narahara C. Dingari
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skill registries for LLM agents decide which skills to list by running an agent with and without each skill. These decisions are sequential, span many skills, and face resubmission. We assemble a gate that stays valid under all three: a paired exam on commit-reveal hidden variants, a betting test with a futility margin, online e-value false-discovery control with alpha-spending over a skill's resubmissions, and a credential from which anyone can recompute the decision. For gates whose exams are fixed in advance, we show that resubmission protection costs an honest author, up to additive constants, at least the entropy of their attempt count in units of the information per variant; spending the error budget according to the attempt-count law attains this, and a level-tuned mixture of bets attains it to first order without knowing the effect. In simulation, in a registry past its first 50 exams that also controls its false-discovery rate online, that control sets the level in over 99% of

---

### [332] VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation

**链接**: https://arxiv.org/abs/2611.38151
**作者**: Cheng Chen, Yi Tan, Tianrun Chen, Qi Guo, Xinyao Liao, Deyi Ji 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Executable environments let coding agents improve themselves; the key is reliable program verification. In code-to-video generation, an LLM director writes a 3D scene program that a video model renders realistically. Coupling geometry, physics, motion and camera, this complex visual task is hard to verify. To make it verifiable for self-improvement, we ask what to verify and how. We observe that the generator treats the proxy as a hard 4D constraint and the prompt as a soft appearance prior: program-level 4D errors pass irreversibly into the video, yet stay invisible to VLM judges on 2D frames. We therefore verify at the program level: VideoRSI executes each program and maintains a unified 4D state of objects and camera, on which all spatiotemporal constraints are checked. As a non-compensatory filter, the verifier drives self-improvement at two levels: rejection-sampling fine-tuning on verified self-generated trajectories updates the weights, and verifier-gated harness evolution refin

---

### [333] KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches

**链接**: https://arxiv.org/abs/2611.40469
**作者**: Hangyu Liang, Zeyu Mi
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long context is what lets an LLM serve real workloads: a single request can carry an entire repository, a document collection, or a long agent trajectory. It also makes the KV Cache, rather than the model weights, the dominant serving cost, because the cache grows linearly with the context and every decode step rereads all of it. Eviction, sparse attention, and low-bit quantization shrink this cost by changing which K/V entries attention sees or what values they carry, so accuracy that holds on short prompts can collapse on the long-context tasks these systems target. Lossless compression can reduce KV storage while preserving every original K/V bit. Prior uses of lossless compression include shrinking static weights and reducing KV transfers between workers. Applying it to resident KV, however, requires the serving system to compress pages online as they fill, manage them independently as requests progress, and keep them accessible to decode attention. We present KVSeal, which makes l

---

### [334] The Paradigm Mismatch in AI Programming

**链接**: https://arxiv.org/abs/2612.00410
**作者**: Achiya Elyasaf, Eitan Farchi, Ron Ziskind
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) and agentic coding tools have revived the vision of synthesizing software directly from requirements. Yet large-scale industrial experiments yield systems that remain brittle and hard to evolve. We argue that many of these difficulties stem from a \emph{paradigm mismatch}. Functional requirements are often \emph{inter-object}: scenarios in which several entities collaborate. In object-oriented programming (OOP), code is \emph{intra-object}: each class specifies one entity's complete behavior across all scenarios. To generate OOP code, an LLM must split each scenario across classes, an error-prone design task whose decisions are too many and come too fast for the developer to review. Better models will make fewer errors, but they cannot skip this task, because the target paradigm, not the model, demands it. We trace how five bodies of work, each examining a different part of AI-driven development, converge on this translation challenge: the specification, th

---

### [335] L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning

**链接**: https://arxiv.org/abs/2612.01977
**作者**: Jianqi Zhang, Xingyu Zhang, Zeen Song, Fanjiang Xu, Wenwen Qiang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deep learning has substantially advanced time series forecasting (TSF), yet the properties that support generalization beyond the observed training windows remain insufficiently characterized. We revisit TSF from a logic-inspired perspective and introduce a TSF Logic System that organizes forecasting hypotheses, data domains, empirical validity, and preferences over model adaptation. This formulation motivates three design properties: Syntactic Expressiveness, Empirical Validity, and Atomic Irreducibility. They respectively require a hypothesis space capable of representing accurate forecasters, a learned model that satisfies a prescribed empirical-risk criterion, and an adaptation support that avoids unnecessary trainable degrees of freedom. Based on this perspective, we propose Logic-inspired Time Series Forecasting (L-TSF), an LLM-based forecasting framework with a three-phase training procedure. L-TSF first performs full-parameter fine-tuning, then estimates the sensitivity of indi

---

### [336] Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning

**链接**: https://arxiv.org/abs/2611.40679
**作者**: Tiancheng Li, Qingyong Li, Minze Chen, ZhiCheng Yan, Yang Liu, Wenju Sun
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Inter-agent communication has become a key factor for the efficiency of growing multi-agent systems. KV-cache communication has recently emerged as a promising alternative, as it avoids the computational overhead of repeated prefill and enables layer-wise information propagation. However, we find that KV-cache communication severely degrades cross-modal performance in the VLM-to-LLM regime. We trace this failure to a persistent visual-language distribution gap in the transferred caches. This gap manifests as cross-modal attention decay, where the receiver under-attends to sender-provided visual states due to a mismatch between receiver queries and sender keys. Guided by this insight, we propose Conditioned-on Visual Language Cache Relay (Civil-Relay). Civil-Relay elicits a brief planning phase under visual context to encode additional information into the KV cache, which a lightweight projector then maps into the receiver's decoding prefix. Across five multimodal benchmarks and two mod

---

### [337] AlignKV: Exact Evidence Recovery via Future-Use Distillation and Block-Aligned KV Selection

**链接**: https://arxiv.org/abs/2612.01782
**作者**: Shanchen Pang, Junyi Li, Chenhao Zhang, Xiaojian Liao, and Meng Han
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> KV cache compression reduces the memory footprint and memory-access overhead of long-context LLM inference while often preserving aggregate inference quality. Most existing methods rely on hand-crafted heuristics, such as accumulated attention scores or fixed positional rules, to estimate token importance and evict low-value tokens. However, our empirical analysis shows that token-level retention decisions can disrupt the continuity of critical evidence, leaving low-redundancy spans incomplete and often fragmented, coinciding with poor exact-recall performance. We refer to this structured failure mode as retention fragmentation and construct Flag-in-Haystack, a diagnostic benchmark over contiguous low-redundancy spans, including UUIDs and Base64 strings, to measure exact recovery after cache eviction. We propose AlignKV, which selects contiguous blocks as the primary retention unit and distills FullKV future-use attention into a lightweight 75,778-parameter block-aligned scorer coupled

---

### [338] Just Be Human: Cognitive Bias Modeling to Detect LLMs Impersonating Humans

**链接**: https://arxiv.org/abs/2611.39642
**作者**: Rotem Dgani, Tomer Geva, Ariel Goldstein
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly able to impersonate human respondents and evade existing detection mechanisms in online surveys and other digital settings. This threatens the integrity of research data that depend on authentic human participation and creates a pressing need for reliable methods of establishing human authenticity. We approach this problem by repurposing cognitive-bias tests. Research on cognitive biases has traditionally treated human responses, and more recently LLM responses, as objects of description and comparison. Here, we instead treat the set of responses to cognitive-bias tests as multivariate information signals for automated classification of individual respondents as human or artificial. Unlike challenge-based approaches that rely on presumed human strengths, with humans expected to outperform machines, our approach leverages paradigms traditionally used to study human fallibility. Respondents thus need not outperform machines but need only answ

---

### [339] Learning Transformation-Induced Representational Differences for Multilingual AI-Generated Text Detection

**链接**: https://arxiv.org/abs/2611.39357
**作者**: Sujit Kumar, Shifali Agrahari, Sanasam Ranbir Singh
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Models (LLMs) continue to advance and become increasingly multilingual, distinguishing between human-authored and LLM-generated text is crucial for preserving trust and integrity in information dissemination, public discourse, and digital ecosystems. However, existing studies on AI-generated text detection have predominantly focused on English, leaving significant research gaps in low-resource languages. This study proposes two novel methods, Multilingual Text Recognition Using Semantic Transformations (M-TRUST) and Residual Drift for AI-Text Detection (RED), for detecting multilingual AI-generated text. Our proposed methods, M-TRUST and RED, leverage semantically preserving text transformations as stress tests to distinguish AI-generated from human-authored text. Meanwhile, the M-TRUST model employs multilingual XLM-RoBERTa to explicitly attend to the original and transformed variants, enabling it to capture token-level divergences. In contrast, the RED method measur

---

### [340] eSAM: Editing SAM3 Attention for Training-Free Referring Segmentation

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3DIf1BheAYFE&hl=zh-CN&sa=X&d=17877499837940151318&ei=fhUPa4_GB9-v6rQP6rPC6QQ&scisig=AIL1Nv4rzngdhe6Q3jphnmqJViGy&oi=scholaralrt&hist=F21tmVgAAAAJ:14380004662027926800:AIL1Nv6nI2XU9qk0OzeW89wx4dKt&html=&pos=0&folt=kw-top
**作者**: Y Wang, Y Zhou, H Hu, C Liu, H Ding - The Fortieth Annual Conference on Neural …
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> language annotations but still require auxiliary training or multi - model pipelines. SAM 3 enables native text-prompted segmentation within a single foundation model … , access to a hosted model (eg, in the case of a large language model ), releasing of

---

### [341] MedSceneBench: Evaluating Clinical Issue Discovery in Full-Length Medical Drama Episodes

**链接**: https://arxiv.org/abs/2611.41591
**作者**: Yilin Yang, Tinaz Bhutta, Vishal Busa, Zhenghui Guo, Nicholas C. Wlezien, Armaan Amatya 等 (9 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> BACKGROUND Evaluating hospital care requires identifying clinical issues amid evolving patient conditions, clinical decisions, and team interactions. Current video description and question- answering benchmarks do not test whether models can independently recognize these issues across the entire episode of care. METHODS We introduce MedSceneBench, a clinician-annotated benchmark containing 306 clips and 795 clinical issues from 151 medical drama episodes. Each issue was assigned to one of four categories: efficiency, ethical violations, breaches of standards of care, and patient outcomes. We tested 10 open-source models on their ability to identify clinical issues and to report the category, time interval, and explanation for each. We compared complete-episode input (Direct-Full) with Caption-Memory-20m, which inputs the videos to the models in 20-minute segments. Detection F1 measured category and time matching. BERTScore and a large language model judge measured agreement with clinic

---

### [342] Knowledge or Capability? Choosing the Model and Its Document as One Decision

**链接**: https://arxiv.org/abs/2612.00339
**作者**: Evan Chen, Kelly Wan, Christopher G. Brinton, Liang Wu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficiency is the key to making agentic systems built on large language models (LLMs) affordable at scale. In this paper, we tackle a combination that is crucial to this goal: routing each request to a suitable LLM, and loading the right knowledge into its prompt, such as a document or a skill file. The two interact, because the same document can help one LLM and harm another. However, existing systems face two key limitations: (i) a router chooses the LLM before it sees the document's effect; and (ii) joint methods judge a new document by its description alone, or always load it, even when it harms the chosen LLM. To address these limitations, we propose Knowcap, a framework that makes the two choices as one purchase and is designed to wrap around any existing router and retriever. We estimate what a document adds to each LLM, not only how relevant it looks, for documents seen in training and new ones. We prove that, under stated assumptions, our loss against the best choice vanishes 

---

### [343] Anchored and Aging: A Deep Dive into What Attention Sinks Do in Next-Scale Visual Autoregression

**链接**: https://arxiv.org/abs/2612.01437
**作者**: Ziyang Wang (1), Chenxu Yao (1), Yu Tian (2), Qixi Lu (1), Lei Huang (1), Xinyi Zeng (3) 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Attention sinks are tokens that draw a disproportionate share of attention. Frontier LLMs now handle them by design, after their sinks were dissected. Next-scale visual autoregression, a leading route to image generation, needs the same groundwork. It also makes sinks easier to isolate. A 1D sequence ties position, write time and content together. Next-scale prediction separates them: each scale occupies a 2D grid whose cells are free to hold different image content, and its KV cache is written once and read by every finer scale. Prior studies locate sinks and test how generation reacts to perturbations. Caching methods keep the earliest scales, but why this works remains open. Tools built for LLM sinks can mislead here because one softmax normalizes over scales of very different sizes. We build an analysis lens with separate controls for position, write time and content. Across all 512 heads of Infinity-2B, it shows that sinks are anchored and aging. Early sinks follow the model's gri

---

### [344] SkillVec: Extracting Composable Skills via Weight-Space Editing

**链接**: https://arxiv.org/abs/2612.02295
**作者**: Rituraj Sharma and Noah Provenzano and Tu Vu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose LLM agents are increasingly expected to perform complex tasks that necessitate combining multiple specialized capabilities, which may be learned independently. While parameter-efficient adaptation methods such as LoRA offer a practical way to internalize individual skills as lightweight parameter updates, these adapters are not necessarily composable---directly combining them often suffers from negative interference. We introduce SkillVec, a method for extracting skill representations from independently trained LoRA adapters that naturally support composition. Our approach exploits the asymmetric structure of LoRA weight updates to remove sensitivity to common input directions and, when multiple training runs are available, preserve output directions that are consistently learned across these runs. Each skill vector is extracted independently and can be combined with others through simple addition without further training or coordination. We evaluate the effectiveness o

---

### [345] Weighted Intra-Text Coherence as a Measure of Topic Models' Interpretability

**链接**: https://arxiv.org/abs/2612.01863
**作者**: Kirill Zhgutov, Vasily Alekseev, Konstantin Vorontsov
**来源**: cs.CL cs.IR math.PR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We ask which coherence measures identify models and topics that distinguish the subjects in a document. To measure intra-text coherence, we propose averaging association scores for nearby words in training texts, weighting each pair occurrence by the topic's posterior probabilities at both positions. We compared 24 models in each of seven corpora, including our RWGT-2026 collection of Russian Wikipedia articles labeled by subject. We averaged topic-level coherence over each model's 20 domain-specific topics. A large language model annotated 1,300 held-out documents. Word occurrences with the same subject label in a document formed a thematic chain. Eligible chains had at least two occurrences, sufficient vocabulary coverage, and defined topic probabilities. A topic led a chain if it alone had the highest mean posterior probability over the chain's in-vocabulary positions. Keeping that topic fixed, we took its mean in the chain it led and subtracted its highest mean in any other eligibl

---

### [346] Prompt-Induced Residual Trajectories: A Schema-Free Framework for Latent Dimension Discovery with Large Language Models

**链接**: https://arxiv.org/abs/2612.01493
**作者**: Francesco Corielli
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quantitative social science, finance, and computational linguistics increasingly rely on Large Language Models (LLMs) to extract latent structural variables from large corpora of unstructured text. Most current pipelines treat the LLM as an automated coder, prompting the model to project texts onto discrete, researcher-authored taxonomies. While useful when categories are known ex ante, this practice represents a substantial underuse of modern Transformer architectures when the empirical goal is discovering latent structure. Forcing an instruction-tuned model to emit discrete labels compresses high-dimensional geometric information at the unembedding bottleneck, imposes exogenous categories, and can conflate underlying structural variation with instruction-following compliance and surface register artifacts. Conversely, static contrastive embeddings yield representations largely shaped by surface nouns, domain vocabulary, and native language. We propose an alternative measurement frame

---

### [347] CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling

**链接**: https://arxiv.org/abs/2612.01288
**作者**: Yanting Chen, Shijie Yu, Leyi Yang, Honyi Li, Sen Liu, Jie Wu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-augmented generation (RAG) improves LLM generation quality by incorporating retrieved context into prompts. However, full-prompt prefill, which processes the complete RAG prompt, becomes increasingly expensive as the retrieved context grows, increasing time-to-first-token (TTFT). Existing systems reduce this cost by prefilling retrieved chunks independently and stitching their cached KV states at request time, but this omits cross-chunk interactions. Recent systems partially repair these interactions through token-level selective recomputation, recomputing a subset of token positions while reusing the remaining cached KV states. However, such position-wise selection may miss task-relevant cross-chunk interactions. It can also fragment coherent context, while reused content can distract generation. To address these limitations, we present CARVE, a KV-cache reuse system that performs task-aware cross-chunk repair at chunk-pair granularity. CARVE uses Entity-Linked Planner, whic

---

### [348] ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images

**链接**: https://arxiv.org/abs/2612.01524
**作者**: Moritz Langenberg, Raphael Stock, Jonathan Suprijadi, Yannick Kirchhoff, Maximilian Rokuss, Tassilo Wald 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A radiologist reads a 3D scan at full resolution and chooses, for each finding, where to look: the kidney for a small cyst, the whole spleen to judge whether it is enlarged. Yet models that recognise many findings read all of them from the same views, fixed in advance: usually either the whole scan shrunk to a fixed grid, which loses fine detail, or a fixed list of organ crops. We introduce ClassTell, a universal text-promptable classifier for 3D medical images that reads each finding in its own window. Given a free-text finding such as "steatosis", it segments the structure where the finding would be seen ("liver"), named by an LLM or by the user, and scores the finding in a window around its own mask at native resolution. Trained only on public data, 65k annotated CT and MR images for segmentation and 38k report-CT pairs for classification, ClassTell sets a new state of the art in mean macro AUROC over five public test sets and an external cohort from University Hospital Bonn: its 82

---

### [349] PerturbAlign: Adaptive Multi-Reference Learning for Cell Perturbation Response Prediction with LLMs

**链接**: https://arxiv.org/abs/2612.01864
**作者**: Jie Deng, Dan Liu, Libo Zhang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cell perturbation response prediction asks how gene expression changes after a genetic or chemical intervention. LLM-based methods cast this task as conditional gene-sequence generation, but destructive transcriptomic profiling yields independently sampled control and perturbed populations without observed cell-level counterfactual pairs. Fixing one randomly sampled, condition-matched response for each control turns an arbitrary correspondence into token-level supervision, introducing pairing bias. We introduce PerturbAlign, a multi-reference learning framework for LLM-based gene-sequence training on unpaired perturbation data. Dynamic Matching adaptively updates supervised fine-tuning targets through confidence-gated balanced matching, while a multi-reference reward evaluates each Group Relative Policy Optimization (GRPO) rollout against multiple condition-matched references. Across sci-Plex3 and LINCS L1000, PerturbAlign improves Kendall correlation by 8.7 percentage points and reduc

---

### [350] Enhancing sLLM Translation for the Construction Domain via Fine-tuning and Retrieval-Augmented Generation

**链接**: https://arxiv.org/abs/2611.40458
**作者**: Min-Young Yu, Hanul Kim
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Communication barriers between site managers and a growing foreign workforce are a serious safety risk on construction sites. General-purpose translation applications misread construction-specific terminology, including Japanese-derived site slang, and such errors can become a latent cause of serious accidents. We propose a real-time, domain-specific translation system that combines a small language model (sLLM) with retrieval-augmented generation (RAG). Using LLM-based synthetic data generation, we build a Korean-English parallel corpus of 750 sentences centered on 50 key construction terms, and compare six configurations: a multilingual NMT baseline (M2M100 1.2B), its LoRA fine-tuned variant, a general-purpose sLLM (Gemma 3 4B), a fine-tuned Gemma 3 4B, the fine-tuned model with RAG, and the proposed Gemma 3 4B with RAG, which retrieves exact term translations from an external knowledge base. On 250 held-out sentences, the proposed model attains the highest semantic accuracy (COMET 0

---

### [351] Spanner: a Weights-Only Lineage Distance for LLMs Across Architectures and Tokenizers

**链接**: https://arxiv.org/abs/2611.41556
**作者**: Matthew Ritch
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Open LLMs are heavily remixed, so their lineages are difficult to trace. Existing weight-based model lineage measurements are restricted to models of the same size or tokenizers or do not properly handle model symmetries. Output-based lineage measurements cannot distinguish weight descent from distillation. We introduce Spanner ($D$), a weights-only pseudometric that projects attention and MLP invariants onto shared tokens and compares layer spans with Yanai's GCD. Spanner compares LLMs across architectures, tokenizers, and dimensions while ignoring symmetries such as residual stream rotation that do not change the models' outputs. We show that $D$ is invariant to model symmetries, that $D^2$ is an effective measurement of cumulative learning rate on Pythia ($R^2 = 0.98$), and that $D$ is competitive with or outperforms published baselines (0.991 AUROC on AWM, 0.889 on LLM Biometrics). We also show that $D$ separates weight descent from behavioral convergence. We use $D$ to audit a set

---

### [352] Parse, Don't Read: Grammar-Based Monitoring and Its Limits for Tracing Untrusted Instructions in AI Agent Actions

**链接**: https://arxiv.org/abs/2612.00822
**作者**: Asif Pinjari, Varun Talari, Dileep Kumar Salla, Chongwen Dong, Mithun Paul Saint-Germain
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an AI assistant reads a document, how can we tell whether the document changed what the assistant did? A monitor that flags every suspicious passage cannot distinguish an agent that ignored an instruction from one that acted on it. We introduce PARSE, a provenance monitor that uses grammatical structure to connect tool calls to the user's request and to commands in untrusted tool output. We evaluate it on AgentDojo against five open-weight LLM judges and two guardrail baselines. At a 1% false-positive budget, PARSE detects 41.5% of hijacks in our 400-hijack comparison subset, versus 8.0% for the strongest LLM judge we tested. The result depends on the negative examples used to set the threshold. When we restore 121 ambiguous benchmark negatives and recalibrate, PARSE detects 9.5%. Our ablations trace the gain to command detection: several parsers perform similarly. In live agent runs and adaptive evaluations, we find clear limits to what this signal can tell us. We see grammatical

---

### [353] Query-Oriented and Reasoning-Aware Perception for Versatile Speech Understanding

**链接**: https://arxiv.org/abs/2612.01740
**作者**: Weidong Chen, Yayue Deng, Rongjie Huang, Jiankun Zhao, Yuanyuan Wang, Helen M. Meng 等 (7 人)
**来源**: cs.CL cs.AI eess.AS
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing speech understanding systems rely on either implicit speech perception or query-agnostic speech perception, lacking the consideration of the relationship between perception and reasoning. What to perceive depends on the reasoning, while reasoning builds upon perceived information. To address this issue, we propose Query-oriented and Reasoning-aware Perception Optimization (QRPO), a reinforcement learning algorithm that trains a Perceiver to first determine what should be perceived for answering the query and then generate a reasoning-aware description for the perceived information. A Reasoner, which can be instantiated with arbitrary off-the-shelf large language model, performs downstream reasoning based on the description to generate the final response. The correctness of the response is further used as a reward signal to encourage the Perceiver to learn how to describe speech in a way that better supports downstream reasoning. We name the resulting PErceiver-REasoner framewo

---

### [354] When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift

**链接**: https://arxiv.org/abs/2611.40585
**作者**: Dawei Ren, Yan Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using language agents rely on cross-episode memory to amortize multi-step exploration, yet external application states mutate between sessions. Prior memory maintenance frameworks assume an explicit change trigger--a new document, version bump, drift event, or user correction. We study silent environment drift, where underlying databases and APIs change between episodes with no external signal. We introduce StaleWorld, a benchmark of 787 executable AppWorld tasks across 3,608 worlds with paired stable/drift arms, audited gold, background noise, global drift, and unseen templates for per-task difference-in-differences ($\mathrm{DiD}$). We propose Derivation-Certificate Memory (DCM), treating stored notes as warranted beliefs backed by read-only premise certificates verified live at read time: DCM-Core (minimal operator certificates), DCM-Auto (opportunistic in-budget LLM-synthesized verifiers under read-only sandboxing and cost gates), and DCM-Repair (witness-guided revision via li

---

### [355] AdaTree: Serving-Aware Adaptive Tree Construction for Speculative Decoding

**链接**: https://arxiv.org/abs/2611.38572
**作者**: Soohyun Cha, Jungi Lee, Jaewoong Sim
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates generative inference of large language models (LLMs) by using a small draft model to propose multiple candidate tokens, which are then verified in parallel with the target model in a single decoding iteration. While the state-of-the-art method of tree-based speculative decoding helps improve generation throughput over non-speculative inference, deploying it in LLM serving systems often yields suboptimal performance due to dynamically changing serving conditions. In particular, our analysis shows that the optimal tree configuration---the one that maximizes performance---varies with two key serving conditions: request rate and per-request characteristics. Based on the analysis, we present AdaTree, a plug-in component for LLM serving systems that dynamically adapts tree configurations to varying serving conditions. AdaTree predicts model execution time and acceptance length across different tree configurations and selects the one that maximizes speculative

---

### [356] Characterizing Energy Consumption in Large Language Models through Design Space Exploration on CPU--GPU Platforms for AI Infrastructure Co-Design

**链接**: https://arxiv.org/abs/2611.40182
**作者**: Angel Phillips-Ortega, Luis G. Leon-Vega, Niccolo Tosato
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) increase the computational and energy requirements of artificial-intelligence infrastructure. This work presents a Design Space Exploration (DSE) methodology to characterize energy consumption, generation throughput, and microarchitectural behavior of LLM inference on CPU and GPU platforms. Four models and five GGUF quantizations are evaluated using \texttt{llama.cpp} on a CPU-only node and NVIDIA V100, A100, and H100 nodes. The dataset combines whole-node power monitoring, CPU cache counters, and GPU kernel profiling. Reduced precision improves generation throughput to different extents across GPU generations, while the measured GPU kernel mix remains dominated by matrix operations. Importantly, short accelerator runs and differences in node power envelopes constrain cross-platform energy comparisons. These findings provide a measured baseline for energy-aware AI infrastructure co-design, while distinguishing observed system responses from architectural ex

---

### [357] A Multi-Granularity Self-Guiding Graph Diffusion Model for Predicting Private Car Activity

**链接**: https://arxiv.org/abs/2611.38768
**作者**: Bo Liu, Tong Li, Zhu Xiao, Wenjie Chen, Yongqiang Hei, Jingtao Ding 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Transportation networks have become a vital component of city infrastructure, with private cars accounting for the largest share of urban transportation. Private car activity reflects individualized travel behaviors, such as Arrive-Stay-Leave (ASL) sequences, which are critical for effective traffic management, parking optimization, and urban planning. In this study, we propose MAEDE (Multi-grAnularity sElf-guiDing Diffusion graph modEl) for probabilistic forecasting of regional private car activity. MAEDE employs a conditional diffusion model as its backbone, leveraging the strengths of diffusion models in probabilistic modeling and their ability to capture complex joint distributions. Additionally, MAEDE incorporates satellite imagery to capture environmental contexts using an LLM-enhanced contrastive learning module. In this module, the LLM generates textual descriptions related to private car activity for each image, and the contrastive learning component aligns these textual and v

---

### [358] CineCoder: Training Visual Coding Agents via Agentic RL for Consistent Multi-Shot Video Generation

**链接**: https://arxiv.org/abs/2611.39699
**作者**: Zexuan Yan, Yue Ma, Linfeng Zhang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in video diffusion models and LLM-driven coding agents have enabled promising progress in automated video generation. However, generating coherent multi-shot narrative videos remains challenging: end-to-end diffusion models struggle to preserve object states across cuts and often alter the entire video when a single shot is edited, while existing 3D agents suffer from fragile spatial control and slow environment interaction that bottlenecks interactive coding. To provide a stable world state across cuts, we present CineCoder, a visual coding framework that anchors scenes, stateful objects, and characters in executable code before draft-aligned reference-to-video synthesis. When using draft videos as references, it utilize existing frozen DiT models to generate videos across multiple shots while maintaining consistency in draft scenes and motion. Furthermore, to overcome the slow feedback loop that limits reinforcement learning updates in existing agent environments, we 

---

### [359] Rewriting Without a Rewriter: Distilling Prompt Enhancement into the Text Encoder

**链接**: https://arxiv.org/abs/2611.38550
**作者**: Mohammed Abdulrahman, Pascal Poupart, Suraj Kothawade
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rewriting image prompts with LLMs improves the semantic alignment of text-to-image (T2I) models, especially when the image's content needs to be inferred. However, the extra LLM call is expensive at deployment. We introduce Subtext, which distills the rewriter into the T2I model's text encoder: with the image generator frozen, the encoder is finetuned so that the plain prompt induces the denoising trajectory of the rewritten prompt. Velocity matching, the standard distillation objective in this setting, recovers the rewriter's gain on prompts that only need more detail (elaboration prompts), but struggles to bridge the gap on prompts that require reasoning. We therefore add a set-matching loss that pulls the encoder's padding outputs toward the words the rewriter adds. On SD3.5-Medium, the finetuned encoder matches the rewriter on eight elaboration benchmarks, and on five reasoning benchmarks it recovers twice the share that velocity-only distillation recovers, without additional deplo

---

### [360] Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop

**链接**: https://arxiv.org/abs/2612.02013
**作者**: Nayoung Choi, Xiaokai Wei, Shengjian Chen, Vincent Su, Jinho D. Choi
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Personalized query suggestion guides users toward what to search for by recommending queries tailored to their interests. Most prior work optimizes how appealing a suggested query is, but in production the query should also return search results the user finds valuable. On a large-scale gaming platform with a continually growing catalog, we train a small LLM to generate query suggestions from a user's recent play history via reinforcement learning, with the production search engine as the environment. Each query is rewarded by how well its search results cover the user's future game interests, and the query set is further rewarded for covering them jointly. On unseen users and later time periods, the trained model improves Hit@10 and Recall@10 by 9.5% and 11.3% over the initial model, and training with both rewards improves set-level recall@10 by 9.5%. This shows that a production search engine can serve directly as a training environment for personalized query suggestion, steering sug

---

### [361] Copula: Sound Sharing of Stochastic Nodes Across Runs of Agentic Systems

**链接**: https://arxiv.org/abs/2612.00629
**作者**: Bowen Sun, Haizhong Zheng, Beidi Chen, Chaowei Xiao
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic systems chain model and non-model calls, and are rerun after edits, as replicates and comparisons, concurrently and after crashes. We model a run as a DAG whose nodes are these calls. Because runs repeat, nodes meet the same inputs again, and caching could save their tokens, compute and time. But many nodes are random, and storing one output per input turns repeated calls into copies, while voting and replicates need them independent. Recent LLM caches therefore number repeated calls: the k-th identical call within a run reads the k-th stored sample, drawn only if missing. Repeated calls stay independent, but a replicate meant to be averaged rereads earlier runs' samples instead of drawing fresh ones. They also number only model calls, so a random non-model call upstream changes every downstream request, and costly ones, such as code execution, web APIs and simulators, rerun. Key observation: sharing a node's sample never changes the distribution any one run sees, only the corr

---

### [362] Selective Reception: Tracing How Super-Commentators Read Nachmanides' Secrets with Validated Knowledge Graphs

**链接**: https://arxiv.org/abs/2611.38901
**作者**: Hadar Miller, Eliezer Baumgarten, Oded Yisraeli, Moshe Lavee
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How did later kabbalists receive the commentary of Nachmanides (the Ramban, d. 1270) on the Pentateuch, especially its allusive "Secrets"? Their reception is largely conceptual: super-commentators take up his ideas without repeating his words, so methods tracing text reuse or citation capture only part of it. We represent 385 aligned passages, 38 comments of the Ramban and the responses to them in twenty super-commentary texts, as knowledge graphs of typed concepts and relations. The graphs are generated by large language models (LLMs) under a scholar-designed ontology, and every element is linked to the source words that ground it. To test their reliability, an LLM judge from another provider scores them, two experts in the tradition check the judge, and four generators and two general-purpose tools are compared. The experts agree only weakly, so the scores are read as relative; held-out F1 ranges from 0.74 to 0.92, and errors concentrate in how interpretive relations are labelled rat

---

### [363] Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory

**链接**: https://arxiv.org/abs/2611.40954
**作者**: Beichen Huang, Zongxi Li, Haoran Xie
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term conversational agents answer queries over hundreds of sessions where few turns support the answer. Verbatim retrieval scores turns individually for topical relevance, missing state updates, multi-turn links, and cross-query calibration, forcing systems to feed noisy, outdated turns inside a fixed top-$k$ window. Most memory systems therefore rely on offline LLM memory construction to resolve conflicts, link sessions, and compact context, burning tens of millions of tokens and irreversibly losing dates or phrasing. To recover these benefits directly over lossless verbatim retrieval, we propose Vernier, a single-pass evidence selector trained over frozen retrieval. Given a query and retrieved candidates, Vernier compares all turns bidirectionally in one forward pass, retains compact evidence sets, and prunes redundant or outdated turns within a budget under one fixed threshold. Evaluated zero-shot across five readers and four benchmarks up to 1.5M tokens, Vernier beats offline 

---

### [364] Learning Latent Moral Endorsement

**链接**: https://arxiv.org/abs/2612.00398
**作者**: Maciej Skorski and Mateusz Dubiel and Martin Theobald
**来源**: cs.CL cs.CY cs.HC stat.ME
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Moral Foundations Theory (MFT) explains differences in moral judgment across people and cultures, and its questionnaires are now widely used to assess human--LLM moral alignment across models and languages. Existing studies mostly summarize and compare responses by aggregating scores. This can unravel endorsement differences, but do not disentangle its sources: a different moral stance, a different sensitivity to individual statements, or variation among respondents. We address this gap with a generative Bayesian model of questionnaire responses. It jointly learns latent moral endorsement and item effects across groups of moral assessors, such as people of different languages and LLMs, and places them on a common scale with quantified uncertainty.

---

### [365] ZenMargin: Margin-Refined Two-Limb FP4 Attention for Long-Context Language Models

**链接**: https://arxiv.org/abs/2611.39144
**作者**: Yingwei Song, Tony Zhu, Kelly Peng, Yuan Gao, Huanrui Yang
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context LLM serving faces a frustrating trade-off on 4-bit tensor cores: uniform 4-bit attention degrades long-range retrieval, while selective FP16 fallback forces systems to keep a full-precision KV cache and leaves decoding unaccelerated. We show that no FP16 backup is needed. Analyzing why 4-bit retrieval fails reveals two root causes: quantization error concentrates along a few dominant key directions, creating strongly correlated score errors, and retrieval heads operate with narrow score margins where modest 4-bit noise flips the winning key. ZenMargin resolves both directly in 4-bit precision. It smooths keys with causal centering and a lightweight Hadamard transform, then splits every KV pair into a primary 4-bit tensor and a residual 4-bit tensor under a shared scale (two-limb NVFP4). During prefill, an online margin gate reads only the primary 4-bit limb for 95-99% of blocks and refines the remaining 1-5% of near-peak blocks natively on FP4 tensor cores; during decoding

---

### [366] VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model

**链接**: https://arxiv.org/abs/2611.40705
**作者**: Ziyang Liu, Jamie Tang, Yongyao Jiang, Tian Lan, Hongbin Xu, Yanzhao Yu 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language knowledge to enhance robotic generalization. However, their reliance on pure 2D data inherently constrains spatial reasoning for the 3D physical world, leading to insufficient spatial understanding that hinders dexterous fine-grained manipulation in complex environments. Existing solutions (using raw 3D data, auxiliary geometric models, or text-based 3D reasoning data) remain constrained by data scarcity, architectural and feature misalignment, or limited transfer to real-world interaction. In this work, we present VLA$^3$, a minimally invasive VLA model that achieves native spatial supersensing. Departing from intricate architectural engineering with dedicated designs, we unlock the inherent geometric potential of a standard mixture-of-transformer VLA backbone via lightweigh

---

### [367] When and Why Muon Wins: A Complexity-Theoretic Separation from SGD

**链接**: https://arxiv.org/abs/2611.41906
**作者**: Hongyi Tao, Dingzhi Yu, Difan Zou, Lijun Zhang
**来源**: cs.LG cs.AI cs.CL math.OC stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions, SGD is already minimax optimal, leaving no room for any worst-case complexity improvement. We show that a strict complexity separation emerges once the optimization framework aligns with the matrix structure of neural network parameters. Specifically, we study smooth matrix optimization under the operator norm, measure stationarity via the nuclear norm, and bound the covariance of stochastic gradient noise by a positive semidefinite matrix $\Sigma^2$. Under this formulation, we establish matching upper and lower complexity bounds for Muon without explicit dimension factors. By contrast, we prove matching upper and lower bounds for both vanilla SGD and SGD with momentum (SGDM), showing that 

---

### [368] Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer

**链接**: https://arxiv.org/abs/2611.41870
**作者**: Engin Deniz Alpman, H\"useyin Oktay Altun
**来源**: cs.LG cs.CL cs.CR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Linear probes on large language model activations are cheap monitors for safety, truthfulness, and prompt injection, but normally require retraining when models change. We ask whether a read-only probe trained on one model can transfer to another from unlabeled text. Across six models from four families (Qwen, Gemma, Llama 3.1, OLMo 3; 30 directed pairs), probes mapped via a 600-sentence SQuAD Orthogonal Procrustes rotation retain 95%-99% of matched native above-chance AUROC on input-property tasks (hh-rlhf, XSTest, MATH-500) and fold into a single dot product with zero extra VRAM. Transfer degrades on behavioral sycophancy (where counter-bias drops reflect label disagreement), 4K indirect injection, and adaptive evasion. Two findings stand out. First, a zero-hyperparameter mean-shift (difference-of-means) probe transferred best on all four mechanism tasks and matched or beat source-CV L2-logistic regression. Second, better alignment does not mean better transfer: whitened rotations hu

---

### [369] YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction

**链接**: https://arxiv.org/abs/2612.01727
**作者**: Chaoyi Chen, Qiange Wang, Zihan Wang, Jingqi Gao, Hao Yuan, Xiaofei Gao 等 (10 人)
**来源**: cs.DB cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Due to the semantic complexity of graph data and the diversity of graph analysis algorithms, non-expert users struggle to effectively translate high-level business requests into executable graph analysis workflows. In particular, solving real problems typically requires a multi-stage workflow involving multiple graph algorithms and graph queries. This hinders the broader adoption of graph analytics algorithms. To bridge the gap between end users and graph analytics techniques, we present YiGraph, an agentic system for autonomous graph data analytics. YiGraph employs the LLM as intelligent coordination hub and deterministic graph analytics algorithms as its core computational engine. Through an algorithm-centric unified orchestration framework, it bridges high-level intent and low-level execution, enabling automatic construction of multi-stage workflows over diverse graph algorithms, dependency-aware intermediate data transforming, and robust multi-step execution with effective failure 

---

### [370] EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability

**链接**: https://arxiv.org/abs/2612.01881
**作者**: Dolly Sah, Tanmay Sah, Harshul Jain, Tanya Sah, Saroj Pradhan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most AI agent benchmarks test agents in single-actor settings. If an agent calls tools and closes a ticket, it passes. Production enterprise systems behave differently. An agent can satisfy a user's request while breaking the database, such as duplicating a refund after a network timeout, overwriting a concurrent security patch, or acting on a frozen account. To solve this problem, we introduce EnterpriseSim, an open-source, PostgreSQL-based gym of 83 tasks (30 single-incident, 53 with 2+ hazards) across six connected departments. It injects ambiguous timeouts, runs four live background worker bots over shared records, evaluates SQL state directly without LLM judges, and replays every run deterministically. We run 3,619 episodes in total and find four main results. First, under guided prompts on these 53 multi-hazard tasks, model pass rates span 47.2% to 98.1%, yet none of the 7 evaluated models pass a concurrent security patch race unguarded. Second, switching to vague inbox alerts, 5

---

### [371] The Temporal-Semantic Graph: Topological Modeling of Narrative Evolution in Political Discourse

**链接**: https://arxiv.org/abs/2612.01877
**作者**: Patrick Giedemann, Pius von D\"aniken, Raquel Rodr\'iguez-Garc\'ia, Mark Cieliebak, Gerold Schneider, Jan Milan Deriu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce the Temporal-Semantic Graph (TSG) framework for modeling political discourse as a topological structure over time. Given a corpus of timestamped messages, the TSG uses the Mapper algorithm from topological data analysis to construct a graph whose nodes are clusters of semantically similar messages within overlapping time intervals and whose edges connect clusters that share messages across adjacent intervals. The resulting graph organizes discourse into connected components that correspond to temporally coherent episodes, supports the induction of a user similarity graph from co-occurrence in semantic space rather than from interaction metadata, and enables cross-corpus event discovery through component matching. We apply the framework to U.S. Senate tweets from the 115th-117th Congresses, enriched with Narrative Policy Framework annotations (setting, characters, moral foundations) produced via a crowdsourcing-grounded LLM pipeline. The induced user communities recover the

---

### [372] Benchmarking Continual Learning in Orchestration Agents

**链接**: https://arxiv.org/abs/2612.00604
**作者**: Shreyas Rajesh, Srijan Tiwari, Jonathan Taws, Laurent Mombaerts, Jacopo Pio Gargano
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise LLM agents complete requests by orchestrating across services that different teams own. Many of those requests repeat a similar workflow with different inputs, so an agent that continually learns from its past requests can complete tasks faster and more reliably. Meanwhile, service owners independently change the organizational rules governing these workflows, so agents must recognize when what they learned from earlier requests no longer applies and adapt. Recent benchmarks study continual learning in LLM agents or adaptation to evolving tools, but not a distinct, practically important challenge: learning to orchestrate repeated cross-service workflows while detecting changes in the organizational policies that govern them. To study this challenge, we introduce Continual Orchestration Bench, a benchmark that tests whether an agent can learn from repeated similar requests while adapting when service policies change. Built on AutomationBench, it covers eight enterprise workfl

---

### [373] Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions

**链接**: https://arxiv.org/abs/2612.01009
**作者**: Lingfeng Zhang, Min Zhang
**来源**: cs.LG cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are quantized or pruned before deployment, and a compressed model ships if its accuracy barely changes. For tabular decisions such as recidivism prediction, standard fairness tests do not close this gap: the same compressed model can look fairer under a group-parity test and less fair under an attribute-swap test. We present FairDrift, which treats input attributes as players in a cooperative game and uses Harsanyi interactions to trace a fairness change to the attribute combinations behind it. With four prompts per record, FairDrift splits the change into three routes: sensitive attributes alone, task attributes acting as proxies, and both jointly. We show that swap-based tests cannot see the proxy route. Across 69 accuracy-passing model-dataset pairs from 3 LLM families, proxy drift outweighs sensitive drift in 55% of pairs, a noise-controlled Pair Ledger pinpoints the few attribute terms behind a change (such as age $\times$ race) with almost no false al

---

### [374] When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability

**链接**: https://arxiv.org/abs/2611.40323
**作者**: Salomon Diei
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon software agents store execution traces and later retrieve them with natural-language questions, so the query and the memory are written in different "languages". LLM query expansion can bridge this gap, but it costs generation on every query. We study Selective Query-Side Expansion (SQE), which expands a query with hypothetical execution traces and paraphrases only when the top-1 dense retrieval score is low, then fuses all rankings with Reciprocal Rank Fusion. Across 8 resampled memory stores with rebuilt indices (4,000 queries over SWE-smith agent steps), SQE reaches 69.4% Recall@5 while expanding 48% of queries; in a token-measured rerun it uses 55% fewer LLM tokens than always-on expansion. The observed gain over dense retrieval is 0.9 Recall@5 points (95% CI [+0.1, +1.7], Holm-adjusted p=0.092). Recall@1 drops, and the fixed top-1 gate shows no reliable gain over random selection at a similar budget. In an oracle analysis, expansion helps only 5.3% of queries and hurt

---

### [375] Expert-Guided Bayesian Optimization for Sustainable Protein Design

**链接**: https://arxiv.org/abs/2611.40257
**作者**: Anna T. Thomas, Georgios Zaverdinos, Petros Mandalis, Andreas Orfanoudakis, Akihiro Takino, Sohum Patnaik 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic laboratories give LLM agents control of experiments, alongside scientific tools such as optimizers and code execution. How should such systems choose the next experiment? We study whether an LLM agent should propose experiments directly, delegate them to Bayesian optimization (BO), or select the design space itself and delegate refinement. We formalize the third option as Expert-Guided Bayesian Optimization (EGBO), in which an expert (e.g., an LLM or a human) selects a low-dimensional subspace for BO and may adaptively expand it over time. We decompose EGBO's suboptimality into a selection gap and an optimization gap, and characterize the coverage-dimension tradeoff governing when expert guidance helps. To support in silico prototyping before costly laboratory work, we introduce FormulateBench, a suite of 24 sustainable protein formulation tasks. In batched experiments that mirror our laboratory deployment, EGBO outperforms conventional BO. The strongest LLMs match EGBO without

---

### [376] Average-Case Lower Bounds For Sparse-Attention LLMs (Or: Why Open-Source LLMs Are Falling Behind?)

**链接**: https://arxiv.org/abs/2611.39147
**作者**: Youlong Ding
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Since DeepSeek-V3.2 introduced DeepSeek Sparse Attention (DSA) in September~2025, dynamic Top-$k$ sparse attention has swept across the open-weight LLM ecosystem (DeepSeek through V4.1, GLM, MiniMax, Qwen, Hunyuan, and Kimi) for its long-context efficiency. Yet since mid-2026, open-source frontier progress has visibly plateaued, opening a widening capability gap behind leading closed-source models. We show that sparse attention imposes a fundamental representational bottleneck. We formulate a general model of multi-layer dynamic Top-$k$ sparse attention, dubbed the \emph{Sparse Transformer}, allowing arbitrary scoring and hidden-state updates (subsuming DSA, blockwise indexers, sliding-window hybrids, softmax attention, etc). On Andreev's function over $n$ uniformly random bits (which is computable with $100\%$ accuracy by a $2$-layer Full Attention Transformer of dimension $O(\log n)$), we prove an unconditional \emph{average-case} lower bound for sparse attention. In particular, for 

---

### [377] Anchor: Amortized KV-Cache Compaction for Procedural Skills

**链接**: https://arxiv.org/abs/2612.02283
**作者**: Weixing Wang, Kexin Wang, Benjamin Bergner, Shayan Jawed, Yinghan Zhao, Bei Chen 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents increasingly rely on long procedural skills: prompts packaging tool schemas and invocation instructions that consume extensive context on every request. KV-cache compaction promises to reclaim this budget by emitting a compacted KV prefix for unseen skills in a single forward pass, yet existing methods perform poorly on procedural skills, producing missing or inaccurate tool calls. We identify a key training mechanism behind this, the anchoring effect: when knowledge-preservation (reconstruction) and instruction-following (tool-calling) objectives are trained sequentially, the second stage erases most of what the first stage stored, leading to suboptimal final tool-call accuracy. We therefore present ANCHOR (Amortized Neural KV Compaction with Held-On Reconstruction), an emitter network trained with on-policy distillation anchored by a low-weight reconstruction objective that keeps stored knowledge intact while improving tool-call fidelity. We also find that evaluating skill

---

### [378] An Evidence-Constrained Reliable Agentic AI System for Scientific Dataset Analysis

**链接**: https://arxiv.org/abs/2611.38498
**作者**: Qingqing Long, Chenyang Zhao, Xiaxun Xie, Haotian Chen, Xiaolei Du, Siyu Pu 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The fast-evolving field of Artificial Intelligence for Science (AI4S) has shown the critical role of scientific data in driving breakthroughs. This trend has led to various data-sharing services. As these platforms accumulate datasets, their role is moving beyond hosting and distribution. Researchers need platform-level analysis services to inspect files, understand basic file structure, and compute statistics. Existing data-sharing services and data-asking LLM agents usually treat files as flat inputs, making it hard to identify experimental-supported evidence, and thus produce unreliable results. This paper introduces CREST, an evidence-constrained agentic AI system for scientific dataset analysis. CREST builds an experiment-organized evidence graph that captures file roles and relationships, and then selects query-specific evidence. A role-aware analytical executor derives the evidence execution constraints for reliable analytical steps. CREST is deployed online, covering 10 million

---

### [379] SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations

**链接**: https://arxiv.org/abs/2612.00963
**作者**: Wei Alexander Xin, Akshat Bhandari, Aaron Fan, Tanisha Rathod
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Industrial LLM agents are increasingly evaluated as tool-using systems, but current benchmarks underrepresent maintenance workflows where decisions require coordinated reasoning across diverse operational interfaces. We present SmartGridBench, an AssetOpsBench extension for smart-grid power transformer operations. SmartGridBench pairs a license-clean synthetic transformer fleet with 36 validated transformer-maintenance scenarios and four tool domains: IoT telemetry, fault and maintenance standards, time-series forecasting, and work orders, exposed through both direct-call and Model Context Protocol (MCP) tool surfaces. The benchmark separates two often-confounded factors in industrial-agent evaluation: protocol transport overhead and orchestration strategy. In controlled A100 runs with Llama-3.1-8B-Instruct, we evaluate direct Agent-as-Tool, MCP Agent-as-Tool, optimized MCP transport, Plan-Execute, Verified Plan-Execute, Self-Ask, optimized-serving follow-ons, and mitigation ablations 

---

### [380] Closed-loop weld lobe development in resistance spot welding using large language models

**链接**: https://arxiv.org/abs/2611.40230
**作者**: Zhaochen Yang, Wayne Cai, Venkat Aitharaju, Hassan Ghassemi-Armaki, Jeffrey A. Abell, Chenhui Shao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weld lobe development is an important task in industrial resistance spot welding (RSW) because the lobe defines the combinations of welding current and welding time that produce acceptable welds. Welding engineers find the lobe boundaries through repeated trial welds and must repeat the trials whenever materials, equipment, or operating conditions change, which costs time, material, and labor. Large language models (LLMs) have been applied to manufacturing tasks such as knowledge retrieval, question answering, and process data analysis, but it is not known whether they can make quantitative process decisions. This paper proposes a closed-loop weld lobe development method for RSW using LLMs. In each iteration, the LLM selects the welding schedule for the next trial weld and updates its lobe prediction from the trial results collected so far. No task-specific training is required. We evaluate the method with Gemma, Claude Sonnet 5.5, and GPT-5.6 on eleven weld lobes from four open-access

---

### [381] Setting the Tone: An observational study of style cues in human--AI co-writing

**链接**: https://arxiv.org/abs/2612.00474
**作者**: Connie Hsueh, Hans W. A. Hanley, Samuel F. Way, Rebecca Jan{\ss}en, Chuck Kwong, Wendy Wang 等 (7 人)
**来源**: cs.HC cs.AI cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI writing assistants increasingly help shape the style of everyday communication, including the tone, syntax, and literary devices used in writing. Yet the interplay between users and AI systems and how each steers these stylistic choices remain poorly understood. In this work, we study how people request, revise, and respond to style directions in AI-assisted writing with Microsoft Copilot by analyzing a dataset of 355,844 privacy-redacted English-language conversations. We identify 510,511 distinct writing artifacts and use a multi-pass LLM-judge annotation pipeline to distinguish editing from drafting and to identify human style directions (what users ask for) and Copilot style suggestions. We find that work emails are the largest writing artifact category and primarily involve editing initial drafts for "professional" and "formal" styles. We find a large imbalance in which party contributes to the stylistic agenda: only about a quarter of writing artifacts contain any explicit hum

---

### [382] Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes

**链接**: https://arxiv.org/abs/2612.02380
**作者**: Liang Yue, Eric A. Vance
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When twelve frontier models from three labs agree against MMLU's answer key, the key is wrong on all 63 of those questions that experts or published sources can settle. The 142 public reward models of 17 developers err so alike that they count as 2.6 independent ones. When thirteen graders, the human vote among them, rank thirteen groups of reward models, they crown eleven different champions. Such shared errors and rankings are read as facts about the models. We show that they are made by keys, teachers and graders, and that one law joins the three. As models improve, learn from teachers or are pooled by graders, independent errors wash out and shared tilts concentrate, so the better the models, the more of what they share is made by us. Keys: by the experts' corrected key, frontier models err no more alike than the best earlier models (0.50 against 0.51). Teachers: in an experiment that assigns the teacher of 144 reward models, every LLM judge passes its errors to its students, more 

---

### [383] Label by Looking, Steer by Thinking: Visual Concept Labeling and Intervention

**链接**: https://arxiv.org/abs/2612.00783
**作者**: Patrick Ramos, Yuta Nakashima, Noa Garcia
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Concept-based representations that decompose images into sets of disentangled visual concepts increase interpretability and enable precise feature intervention. However, most approaches interpret concepts using a limited pre-defined vocabulary, require training on curated concept label data, or generate multiple images for hypothesis testing. Furthermore, they manually inspect concepts to determine which ones should be intervened on. We propose a modular framework for automatic concept labeling and intervention which uses a visually grounded captioner and an LLM to 1) label concepts in an open-ended, training-free manner that does not require multiple image generations; and 2) identify features to intervene on without manual inspection. We use our pipeline to label concepts in an SAE and show that compared to labels from pre-defined vocabularies, our open-ended labels are more expressive and descriptive of nuanced concepts. We further evaluate our pipeline on feature intervention by mi

---

### [384] GameSWE: Evaluating Coding Agents in Live Game Runtimes

**链接**: https://arxiv.org/abs/2611.39516
**作者**: Hui Shen, Zhihan Liu, Xingzhi Li, Sihan Xu, Yifei Zuo, Wenhao Chai 等 (10 人)
**来源**: cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are increasingly evaluated on repository-level tasks, where a change is judged by the repository's own tests. Yet much software runs inside a live host program, where correctness depends on runtime state, lifecycle events, and third-party components loaded alongside it. We introduce GameSWE, a benchmark of 150 repair and construction tasks built from open-source mods for 12 popular games across five programming languages. Each submission is compiled, loaded into the real game or its dedicated server together with the pinned third-party mods it depends on, and judged by fail-to-pass and pass-to-pass tests executed in the live runtime, without mocks or LLM judges. Across seven frontier and open-weight models, the best agent resolves 69.0% of tasks while three models remain at or below 25.0%, and even the best agent's per-game rate ranges from 40.0% to 93.3%. Our analysis shows that 70.0% of unresolved attempts end with the agent submitting its work as complete, and in at le

---

### [385] Ratio-Free Policy Optimization: A Bias-Variance View of On-Policy Fine-Tuning

**链接**: https://arxiv.org/abs/2611.38446
**作者**: Xiaohu Xie, Shahin Boluki, Ketan Ramaneti, Apoorva Kumar, Benjamin Z. Yao
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Practical LLM reinforcement learning is never strictly on-policy: each batch of rollouts is reused for many optimizer steps, and rollouts come from a separate inference engine. We show that GRPO degrades under both drifts, and collapses on coding, and explain why. We formalize on-policy fine-tuning (OPFT), updating a model on its own rollouts, as a loop of which GRPO and iterative rejection-sampling SFT are realizations, and propose Ratio-Free Policy Optimization (RFPO), which optimizes the surrogate $J_{\text{RF}}(\pi_\theta) = E_{\pi_{\text{old}}}[A \log \pi_\theta]$, a reward-weighted maximum-likelihood objective with no importance ratio. Three mechanisms make this surrogate stable: z-score advantages, negative samples, and a per-token trust region; the analysis also explains the collapse of iterative rejection-sampling SFT. A bias-variance analysis, checked by measuring both gradient estimators against a fresh on-policy gradient, shows that the importance-weighted estimator's error

---

### [386] DC-Bench: Does Agent Memory Keep What Decisions Depend On?

**链接**: https://arxiv.org/abs/2612.01503
**作者**: Leon Oks, Kelvin Li, Wei Lin, Dhruv Pendharkar, Leonid Karlinsky, Trevor Darrell 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and corre

---

### [387] AIDetx2: Lightweight and Explainable Detection of AI-Generated Text

**链接**: https://arxiv.org/abs/2612.00404
**作者**: Diogo M. Silva, Armando J. Pinho and Diogo Pratas
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The evolution of Large Language Models (LLMs) has made it increasingly difficult to distinguish human-written from AI-generated text, raising concerns about the spread of misinformation and fake news and about academic and scientific integrity. To address these problems, this work presents AIDetx2, an AI-text detection framework addressing three tasks: binary detection of human-written and AI-generated text, attribution of AI-generated text to the LLM that produced it, and localization of hybrid texts that mix human and AI segments through a sliding window. We built a diverse dataset of 923,162 samples, with texts from multiple themes and types generated by five open-weight LLMs, and used it to compare lightweight machine learning classifiers over handcrafted features with a fine-tuned BERT model as a deep learning alternative. The deep learning model achieved a higher Area Under the Precision-Recall Curve (AUPRC) in both tasks, 0.948 for binary detection and 0.929 for attribution, aga

---

### [388] Ocula: Active Sparse Perception Makes Better Visual Encoders

**链接**: https://arxiv.org/abs/2612.02359
**作者**: Bixing Wu, Chenghan Yang, Lihe Yang, Yujia Zhang, Xiaoyang Wu, Hengshuang Zhao
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human vision builds a rich understanding of the world by gathering detail as we direct our gaze over time. Yet typical visual encoders that process video as uniform dense grids must trade off spatial resolution, sampling frequency, and temporal span. We explore active sparse perception, in which a visual encoder uses its own sparse observations to guide spatial sampling of the next input. Our prototype, Ocula, implements this principle through learned gaze. This gaze-guided foveated sampling preserves fine detail near the gaze and coarse coverage of the full frame under a fixed patch budget. The encoder's visual outputs form a question-independent representation reused across subsequent queries. At matched input-patch and LLM visual-token budgets, Ocula outperforms sparse uniform encoding on six of eight video QA benchmarks. On Perception Test, it scores 68.53% versus 69.05% for dense uniform encoding, with about 75% fewer input patches and LLM visual tokens. Together, these results su

---

### [389] COMPASS: Physics-aware adaptive autonomy for particle accelerator commissioning

**链接**: https://arxiv.org/abs/2612.01675
**作者**: Junsheng Wang, Zhijun Wang, Xiaolong Chen, Penghui Shao, Xunye Cai, Yuchen Wang 等 (10 人)
**来源**: physics.acc-ph cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Continuous commissioning of a large particle accelerator involves multiple tasks with physical dependencies, and execution conditions change with beam and equipment states. We present COMPASS (Cooperative Multi-agent Physics-aware Accelerator Smart System), a commissioning framework that decouples expert operational knowledge, physical observations, specialized tools, and LLM-independent deterministic guardrails. It organizes continuous commissioning through adaptive task planning and performs an independent deterministic check before tool execution. On the AVAS virtual accelerator and the real HIAF superconducting linac, the system completed continuous radio-frequency phase commissioning with per-cavity energy inheritance; the real ten-cavity task took 59 min 58 s without human intervention. Across 360 controlled knowledge-ablation episodes on two open-weight language models, adding operational rules on top of facility-structure knowledge raised task completion from 55.6% and 31.1% to

---

### [390] SLED: Evaluating LLMs as Answerers and Judges for Low-Resource Domain-Specific Legal QAs

**链接**: https://arxiv.org/abs/2612.00337
**作者**: Osamah Abduljalil, Hessah Alfurih, Waad Alhoshan
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Problem: Systematic evaluation frameworks for LLM-based legal question answering (QA) remain underdeveloped, especially in low-resource, non-English domains. Expert validation is costly, LLM judge reliability and self-preference bias remain uncertain, and public benchmarks risk training-data contamination. Purpose: We propose SLED (Systematic LLM Evaluation and Dual-assessment) to jointly assess LLM legal answer quality, judge consistency, and human expert alignment. Methods: SLED is instantiated on Kuwait Labour Law No. 6 of 2010 using 125 contamination-minimised Arabic QA pairs: 16 scenario-based pairs from subscription judicial rulings and 109 from a print-only legal book, mapped to statutory provisions by an experienced Kuwaiti lawyer. Four LLMs (GPT-4o, Qwen, LLaMA-3, DeepSeek) act as answerers and judges using BM25 RAG (K=8) and IRAC prompting. Each judge scores all models (including itself) three times on correctness, completeness, and fluency (1-5 scale, median-stabilised). A 4

---

### [391] Claiming to Detect AI-Written Texts: An Already Obsolete Conception of Working with LLMs? -Extended Bilingual Research Edition (L'Esprit d'Archim{\`e}de, 2026, 16)

**链接**: https://arxiv.org/abs/2611.40748
**作者**: Olivier Las Vergnas (CIREL, LSM)
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When post hoc AI-text detectors are used to assess intellectual work, the issue is not merely the reliability of their classifications but the relevance of the conception of text production underlying their use. This article argues that this conception, centred on textual provenance, is already obsolete as a general framework for understanding human-LLM collaboration. Drawing on a previously developed framework distinguishing three regimes of generative AI use (prosthesis, orthesis and auxesis), it examines the particular case of deep orthesis, a methodological approach to sustained intellectual cooperation under human control. Different regimes of use can lead to identical final wording: neither finer segmentation nor additional provenance categories can therefore uniquely identify the regime of use from the final text alone. Exploratory trials with Pangram illustrate the context sensitivity of textual attribution but do not constitute a performance benchmark. The article further hypo

---

### [392] FOLBench: A Logic-Grounded Evaluation Suite for Evaluating Open-Ended Responses using Graph-Based Semantic Metrics on First-Order Logic form of Natural Language

**链接**: https://arxiv.org/abs/2611.38479
**作者**: Gosuddin Kamaruddin Siddiqi
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating open-ended responses from humans or large language models (LLMs) remains a fundamental challenge. Existing metrics ranging from BLEU and ROUGE to embedding-based similarity and LLM-as-a-judge struggle to capture logical fidelity, structural consistency, and semantic entailment. The outcome of this paper entails FOLBench, a logic-grounded evaluation suite that consists of graph-based metrics built from parsing the First-Order Logic (FOL) translated from Natural Language (NL). The suite of symmetric metrics and its composition compares the First-Order Logic forms of candidate Natural Language and gold references. FOLBench provides interpretable, deterministic, verifiable, and compositional evaluation signals. A parameter efficient fine-tuned small language model is also shared to facilitate translations from Natural Language (NL) to First-Order Logic (FOL). In addition, this fine-tuned language model is quantized using AWQ quantization method, thereby minimizes the high VRAM r

---

### [393] Response-aware trigger injection for MLLM copyright tracking

**链接**: https://arxiv.org/abs/2612.01889
**作者**: Chengwei Xia, Fan Ma, Ruijie Quan, Honglei Miao, Kun Zhan
**来源**: cs.LG cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) are increasingly fine-tuned for domain-specific applications, but such customization makes it challenging to trace the origin and verify the ownership of derivative models. Existing copyright tracking methods typically optimize triggers by adversarially updating the entire model, without considering the heterogeneous functional roles of different layers and parameters. Such global optimization may introduce perturbations unrelated to stable response mechanisms, weakening the association between triggers and transferable model behaviors. We observe that trigger inheritance is closely related to the functional components responsible for ownership-related responses, which provide more stable carriers for provenance information across derivative models. Based on this observation, we propose OriginTrace, a hierarchical trigger learning framework for provenance tracking of derivative MLLMs. OriginTrace first establishes general response awareness at t

---

### [394] Weak Labels Suffice to Read Out Event Response Patterns from Frozen MLLM Neurons

**链接**: https://arxiv.org/abs/2611.39456
**作者**: Pengfei Wei, Sirui Chen, Kei Yiu Kong, Liang Xu, Benfeng Wang, Chao Huang
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video event localization usually has only video-level labels, while events occupy a small fraction of each positive video. Existing methods either iterate on clip pseudo-labels, which accumulates errors, or rely on autoregressive MLLM generation, which is slow and often requires fine-tuning. We find that when events occur, the joint activations of frozen MLLM neurons exhibit low-dimensional event response patterns. After whitening with reference statistics, background dilution rescales but does not rotate the event directions, so video-level labels suffice to recover them. We propose NERVE (NEuron Readout of Video Events), which reads neuron activations in a single forward pass and obtains an event subspace in closed form by contrasting pool-level second-order statistics. A linear projection then yields event scores, with no pseudo-labels, tuning, or text generation. With a 2B backbone, NERVE matches or outperforms much larger MLLM-based methods on video anomaly detection, generalizes 

---

### [395] Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models

**链接**: https://arxiv.org/abs/2611.38491
**作者**: Rohith Peddi, Shravan Shanmugam, Likhitha Pallapothula, Ayush Shrivastava, Parag Singla, Vibhav Gogate
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video Generation Models (VGMs) synthesize visually plausible motion, yet it remains unclear whether they can accurately continue an observed scene when impending physical cues point toward an unintentional action rather than a routine activity. To this end, we introduce the VeWomOOD Dataset, comprising 1,487 Point of No Return (PNR) frame-annotated videos of real-world unintentional actions. Leveraging this dataset, we systematically evaluate frozen VGMs along two inference-time axes: (1) Denoising Trajectory Steering, in which our proposed training-free module combines enhanced versions of two existing inference-time video generation methods with a novel cross-chunk memory component, MemAlignTTO; and (2) Prompt Conditioning, in which an agentic planning-and-verification framework infers hierarchical MLLM semantic guidance from pre-PNR context. Furthermore, we propose an evaluation framework called VeWomEval that includes (a) a human-annotated dataset (VeWomEval Dataset) for cross-veri

---

### [396] Forgery Evidence Peaks Mid-Stack: Forensic Evidence Relay for Multimodal Forgery Detection

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/forum%3Fid%3DH3UPd6NZ4I&hl=zh-CN&sa=X&d=11802441853278095028&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv73heQq9JMbV-MX_jXT3xXC&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=3&folt=kw-top
**作者**: Y Lai, Y Liu, J Guo, K Lyu, Z Luo, S Li - The Fortieth Annual Conference on Neural …
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Across three MLLM -based forgery backbones and multiple manipulation types, we identify a mid-layer forgery evidence peak: tampered-region tokens are most linearly separable at upper-middle decoder layers and become less separable

---

### [397] ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression

**链接**: https://arxiv.org/abs/2611.41446
**作者**: Daehyeon Choi, Sangwoo Youn, Chanho Park, Jaihoon Kim, Phillip Y. Lee, Byung-Kwan Lee 等 (7 人)
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information. We introduce ReSQue (Representative Surrogate Query), which directly learns reusable queries to preserve information needed by future questions. We define oracle attention as the attention averaged over possible future questions, whose highest-scoring tokens maximize expected attention retention for a fixed cache. Since this oracle is unavailable, ReSQue constructs target attention by averaging question attention for each calibration video and directly optimizes head-level query vectors to match its distribution. Once learned, these queries are reused across videos and compression rounds, scoring cached keys without additional model or scorer-network forward passes. We evaluate ReSQue on three MLLM backbones and four video QA benchmarks. ReSQue achieves the best or tied-best accuracy in 25 of 27 long-v

---

### [398] Seeing or Rationalizing? Scene-Evidence-Guided Chain-of-Thought for Faithful 3D Multimodal Reasoning

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3DhFFajpszNV&hl=zh-CN&sa=X&d=10879017793531403242&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv6ZfqGGEOUyY4Eg7OLiQZ3n&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=8&folt=kw-top
**作者**: G Ma, L Guo, Y Zhong, C Zhao, M Yuan, S Yu - The Fortieth Annual Conference on Neural …
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> We evaluate an off-the-shelf 3D MLLM with standard free-form chain-of-thought prompting. For each question q, the model generates an answer â and a rationale ˆτ under three input conditions: Full Scene, where the original 3D scene x is provided;

---

### [399] SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting

**链接**: https://arxiv.org/abs/2612.02025
**作者**: Donghwan Chi, Yongjin Kim, Erdembileg Davaasuren, Hyomin Kim, Seohwan Yun, Yoonjin Oh 等 (10 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) have evolved into Omni MLLMs that understand and generate text, images, and speech. However, extending an existing MLLM with a new modality often causes catastrophic forgetting, degrading its existing capabilities. Moreover, the growing number of input-output modality combinations makes it difficult to collect sufficient paired training data for each combination. As a result, an MLLM extended with new modalities struggles with cross-modal alignment in tasks such as speech-to-image (S2I) generation, where speech-image pairs are scarce, despite better performance on speech-to-text (S2T) and text-to-image (T2I) generation. To address these challenges, we propose SIMB, a Self-Improving Cross-Modal Distillation method via a Mixture-of-Bridges without Forgetting for Omni MLLMs. Its Mixture-of-Bridges (MoB) architecture connects frozen modality experts through separate learnable bridges, enabling new modality combinations without degrading existing cap

---

### [400] HyperGPT: Toward Hyperspectral Image Understanding via Multimodal Large Language Models

**链接**: https://arxiv.org/abs/2611.40521
**作者**: Mingzhen Xu, Chunyao Wu, Liqing Yang, Dongchen Si, Di Wang, Haonan Guo 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) have made substantial advances in visual understanding and natural language interaction, but they make limited use of the rich spectral information in hyperspectral imagery (HSI). Existing models cannot directly process HSI and typically rely on a three-channel input or a compressed spectral representation. Such adaptations weaken fine-grained spectral features and obscure their correspondence with spatial locations, thereby hindering accurate HSI interpretation. We introduce HyperGPT, an MLLM for HSI understanding, together with HyperInstruct (100,918 training QA pairs) and HyperBench (20,000 QA pairs). The dataset comprises 34 fine-grained task groups that assess models' abilities to interpret spectral characteristics, reason about scene semantics and spatial relationships, and infer material composition and abundance. HyperGPT treats HSIs as video data varying along the spectral-channel dimension. It models spectral variation and spatial stru

---

### [401] Exploring Reward Design in GRPO Fine-Tuning of Qwen2. 5-VL for Power-Substation Weed Detection

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11795054/&hl=zh-CN&sa=X&d=7761024279288732372&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv7QX0C9zujdqtqOd8XXt-_5&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=4&folt=kw-top
**作者**: X Qu, S Li, M Liu, Y Yang, J Feng, J Lai 等 (9 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Our work presents a systematic investigation into GRPO post-training for MLLM -based object detection in power substation inspection. Our main contributions are threefold: (i) we build an annotated dataset for weed detection inside capacitor fences; (ii) we

---

### [402] Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning

**链接**: https://arxiv.org/abs/2612.01396
**作者**: Zhenyu Li, Shuhan Dong, Ruotong Xu, and Jinwei Qiao
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal Large Language Models (MLLMs) excel at interpreting visible content within isolated images but face an irreducible observational horizon in physical environments when reasoning about occluded objects, out-of-field-of-view (out-of-FoV) surroundings, or multi-year urban evolution. While Visual Place Recognition (VPR) offers a natural retrieval-augmented remedy, our systematic audit across 17 VPR backbones exposes three violated premises in naive top-1 appearance lookup: i) the Similarity-Complementarity Paradox, where appearance-maximizing retrieval returns visually redundant same-heading views; ii) Perceptual-Aliasing Poisoning, where false positives corrupt MLLM cross-attention while zero-shot models fail to interpret uncalibrated geometric cues; and iii) Geometric-Semantic Decoupling, where vision-language encoders suffer severe localization failure alongside cross-backbone similarity scale shifts. To resolve these tensions, we reformulate VPR into an epistemically gated ch

---

### [403] Generative Object Detection with Co-Training

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/forum%3Fid%3DIdUJaSN2pj&hl=zh-CN&sa=X&d=2665410440299708139&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv5Pp33_j8zkvs3wK3XTg1OJ&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=1&folt=kw-top
**作者**: Y Liu, Y Zhang, F Hou, Y Du, P Wang, Y Zhang 等 (7 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> MLLM with such an explicit optimization objective, we propose \textbf{GOD} (\textbf{G}enerative \textbf{O}bject \textbf{D}etection), a 3B-scale MLLM … GOD attaches a lightweight DETR-style object-query branch to the MLLM visual encoder, maps the resulting

---

### [404] CP-MOPD: Consensus Policy-Guided Multimodal Multi-Expert On-Policy Distillation

**链接**: https://arxiv.org/abs/2612.01698
**作者**: Qinxuan Wang, Shuo Tang, Zheyu Zhang, Yijing Yang, Han Shu, Chuang Wang 等 (10 人)
**来源**: cs.AI cs.LG
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-Teacher On-Policy Distillation (MOPD) transfers knowledge through supervision from domain experts on student-generated trajectories, but unreliable teacher guidance and policy conflicts among experts may hinder effective cross-domain capability integration. To address these challenges, we propose Consensus Policy-Guided Multi-Expert On-Policy Distillation (CP-MOPD), combining expertise-aware dynamic teacher selection with consensus-guided token masking. At each token position, CP-MOPD selects the expert with the strongest alignment between its expertise and teaching directions, while filtering supervision based on cross-expert teaching consistency and positive expertise alignment. This enables different experts to supervise interleaved tokens within the same student-generated trajectory, facilitating fine-grained cross-domain knowledge transfer. To validate our method, we construct two MLLM teachers specializing in global visual reasoning for STEM tasks and local detail recogniti

---

### [405] C2FT: Enhancing Fine-Grained Perception in MLLMs via Confuse-then-Contrast Fine-Tuning

**链接**: https://arxiv.org/abs/2611.41501
**作者**: Shaoxuan He, Benlei Cui, Shikai Qiu, Yuwen Zhai, Hui Xue, Longtao Huang 等 (8 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal Large Language Models (MLLMs) have demonstrated remarkable capabilities, yet they frequently struggle with fine-grained visual perception, often suffering from hallucinations when faced with visually similar but semantically distinct instances. A major underlying cause is the conventional single-sample Supervised Fine-Tuning (SFT) paradigm, which isolates training instances and limits the model's ability to explicitly learn subtle discriminative boundaries. To address this, we propose C2FT, a novel Confuse-then-Contrast Fine-Tuning framework that enhances fine-grained perception by shifting from independent supervision to joint supervision. Specifically, C2FT assesses the MLLM's internal uncertainty to dynamically mine model-specific semantic confusions, subsequently constructing challenging multi-image groups comprising hard positive and hard negative samples. By interleaving these samples into a unified prompt, our approach forces the MLLM's internal attention mechanisms t

---

### [406] SD-Track: Sparse-to-Dense Amodal Fusion for Question-Guided Tracking

**链接**: https://arxiv.org/abs/2611.40386
**作者**: Minseon Park, Changwoo Jeon, Jian Kim, Inhong Paek, Jaeyun Shin, Jong Chul Ye
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Spatio-temporal video grounding (STVG) localizes objects in space and time from natural language queries, including direct descriptions and questions that require reasoning over video events. While recent zero-shot approaches use multimodal large language models (MLLMs) to guide visual tracking, trackers that propagate visible masks can underestimate an object's full extent under occlusion. We introduce SD-Track, a framework for amodal tracking that fuses sparse MLLM predictions with dense visual tracks. An MLLM identifies the queried objects and creates a shared tracking plan with instance identities, visibility intervals, and initial bounding boxes at reference frames. The plan guides a visual tracker to generate dense trajectories and the MLLM to estimate each object's full extent (amodal) at sparse frames. Our fusion combines SAM3's consistent tracking with Gemini's full extent estimation. It interpolates coordinate corrections from spatially consistent box pairs along dense tracks

---

### [407] MURIS: A Map-Centric Multimodal Model and Benchmark for Indoor Spatial Reasoning

**链接**: https://arxiv.org/abs/2611.41423
**作者**: Ming-Ming Yu, Yu Bai, Yanghong Mei, Ziyi Bai, Yi Chen, Guiyu Zhao 等 (8 人)
**来源**: cs.CV cs.RO
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Maps provide compact spatial memory for multi-room exploration and long-horizon navigation, yet current spatial intelligence benchmarks predominantly focus on egocentric observations or reduce maps to lossy text and discrete choices. To advance Map Understanding and Reasoning in Indoor Spaces (MURIS), we introduce MURIS-Bench, a benchmark for direct visual-map reasoning through three continuous-coordinate tasks: ego-to-map localization (where am I), spatial language grounding (where to go), and path planning (how to get there). To support data-driven map reasoning, we develop a scalable pipeline that converts simulator and scan metadata into geometrically verified supervision, producing MURIS-Instruct with 186,646 synthetic and scan-derived examples. We evaluate 20 open-weight and proprietary MLLM configurations across synthetic and scan-derived environments, establishing a broad capability profile for direct visual-map reasoning. General-purpose MLLMs retain near-zero strict pose accu

---

### [408] A Dual Lens on Human Interaction: Grounding Social Video Reasoning with Dense Gaze Dynamics

**链接**: https://arxiv.org/abs/2612.01202
**作者**: Junho Kim, Leena Mathur, Houze Yang, Jeff Gustafson, Fiona Ryan, Sangmin Lee 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Understanding social interactions requires connecting fine-grained perception of non-verbal cues with high-level social reasoning. Gaze is a particularly informative cue, grounding spoken references and indicating speaker and listener attention. However, existing gaze estimation models primarily focus on vision-based localization without supporting language-based social reasoning, while multimodal large language models (MLLMs) reason about social interactions without explicitly modeling continuous gaze dynamics. We introduce SocialDualis, a dual-representation framework that bridges the gap between dense gaze modeling and multimodal social reasoning: an MLLM captures the query and broader social context, while a dedicated gaze pathway conditioned on the MLLM's latent representation predicts continuous gaze dynamics from video. Through joint training with gaze and social QA supervision, the two pathways share contextual information while preserving their complementary roles. To train an

---

### [409] SteeringFrames: Innocuous Changes that Steer Multimodal Language Models

**链接**: https://arxiv.org/abs/2611.40293
**作者**: Sanzhar Bissenali, Raphi Kang, Georgia Gkioxari
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Content Warning: this research paper includes hostile or harmful model outputs. Multimodal Large Language Models (MLLMs) extend LLMs to vision and audio, but these continuous input channels also expose them to adversarial attacks. We show that tools from mechanistic interpretability can be used to build targeted, innocuous perturbations that steer MLLM behavior. We introduce *SteeringFrames*, which encodes steering vectors into universal picture frames that change only an image's border and into short clips prepended to audio, pushing Vision and Audio LLMs toward compliant, evil, or sycophantic personas. Once trained, a frame or clip works zero-shot on unseen images and questions, with no access to model internals at inference. We evaluate on 9 Vision LLMs and 3 Audio LLMs from five model families. Compared with four prior attacks on vision-language models, ours achieves the highest average scores on jailbreaking benchmarks across three model families while altering the image the least

---

### [410] MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory

**链接**: https://arxiv.org/abs/2611.40794
**作者**: Kaiyan Lei, Jiayi Wang, Yuxuan chen, Kun Shao, Xule Liu, Chao Li 等 (8 人)
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With the advancement of multimodal agents, existing benchmarks primarily focus on fact retrieval and aggregation, overlooking whether agents can maintain persistent associations among objects or events, and resolve evolving references across long-term interactions. To address this gap, we introduce MemRR, a new benchmark for cross-modal referential reasoning in long-term multimodal memory, comprising 10 scenarios and 2,271 QA pairs. MemRR extends the fact retrieval paradigm toward cross-modal entity association and dynamic semantic reasoning, requiring agents to resolve references and establish persistent associations across referents. It has three dimensions: reference resolution, referential understanding and semantic inference, and seven subcategories, assessing the abilities to identify the referents, understand relationships and reason over explicit or implicit visual evidence and cross-turn context. In benchmarking evaluations, the best-performing MLLM achieves a Judge score of a

---

### [411] World As a Program: Programmable Spatial Reasoning for Multimodal LLMs

**链接**: https://arxiv.org/abs/2611.40532
**作者**: Wenbin Wang, Xianlong Liu, Liang Ding, Mengya Han, Han Hu, Yong Luo 等 (8 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Although Multimodal Large Language Models (MLLMs) have advanced rapidly, spatial reasoning remains limited by implicit, geometrically unconstrained representations. Meanwhile, existing explicit-geometry approaches may produce inaccurate or incomplete object geometry, limiting the reliability of subsequent spatial reasoning. Recent advances in 3D reconstruction enable explicit scene representations from ordinary videos. This raises a natural question: Can explicit 3D world states be made directly programmable for MLLMs? To this end, we propose WoRld As a Program (WRAP), a framework that converts standard video observations into an addressable and executable 3D scene state for MLLMs, where visual objects are exposed as Grounded Variables for 3D Program Reasoning. WRAP constructs candidate object point clouds from video observations and exposes them as Grounded Variables through persistent visual identifiers. The MLLM selects query-relevant variables from tagged frames and generates execu

---

### [412] SPC-FER: Semantic Prototype Learning for Facial Expression Recognition

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11795059/&hl=zh-CN&sa=X&d=5329706278639762497&ei=fhUPa4H8C_vP6rQPq6SpkQU&scisig=AIL1Nv5SgnzpSNyAp0evVjcCaVIt&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=2&folt=kw-top
**作者**: F Wang, Z Fu, J Feng - 2026 6th International Conference on Artificial …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> This paper proposes SPC-FER, a semantic prototype consistency learning framework for MLLM -based facial expression recognition. … Experiments on RAF-DB and FER2013 demonstrate that SPC-FER improves recognition accuracy and

---

### [413] Global Response Normalization in CTNet for Cross-Session Motor Imagery EEG

**链接**: https://arxiv.org/abs/2611.39636
**作者**: Chi-Sheng Chen and Yuun-Wen Chen
**来源**: q-bio.NC cs.AI
**匹配关键词**: EEG, BCI, Motor Imagery
**相关性评分**: 9.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Global response normalization (GRN) adjusts feature gains for each trial. We test this mechanism in cross-session motor imagery EEG decoding with CTNet. Prespecified comparisons pair training across five seeds, and an affine bridge controls for the 32 added parameters. On BCI Competition IV-2a and IV-2b, GRN changed accuracy by $+0.25\pp$ (95\% subject-bootstrap interval $[-0.06,+0.56]\pp$, $p=0.191$) and $-0.02\pp$ ($[-0.21,+0.15]\pp$, $p=0.859$), respectively. IV-2a CTNet accuracy varied from 76.47\% to 81.71\% across three training and validation protocols, while paired GRN estimates ranged from $-0.31$ to $+0.25\pp$. Replacing the trial-dependent response with its training-set mean changed 28 of 12,960 decisions on IV-2a and 13 of 14,200 on IV-2b. An energy-weighted fixed response minimized fitting-set feature error, with more class flips observed on both evaluation sets. Sensor stress tests and a short masked reconstruction pilot yielded no evidence of an accuracy benefit from the

---

### [414] SAMBA: Toward an EEG Foundation Model via Differential Mamba and Coordinate-Driven Spatial Embedding

**链接**: https://arxiv.org/abs/2511.18571
**作者**: Jiazhen Hong, Geoffrey Mackellar, Soheila Ghane
**来源**: cs.LG
**匹配关键词**: EEG, EEG Foundation Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [415] EdgeWizard: Motion-Resilient EEG Wearable with On-Device Processing

**链接**: https://arxiv.org/abs/2611.40625
**作者**: Teck Lun Goh, Rohan Juneja, Vishruti Ranjan, Tulika Mitra, Li-Shiuan Peh
**来源**: eess.SP cs.AR cs.LG
**匹配关键词**: EEG, BCI, Brain-Computer Interface
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing EEG systems struggle with degraded signal fidelity under motion and limited responsiveness due to latency and power constraints of tethered processing - limiting their use in real-world Brain-Computer Interface (BCI) applications. We present EdgeWizard, a fully integrated, motion-resilient EEG wearable that combines spring-loaded dry electrodes, a six-layer flexible PCB with a dedicated noise electrode layer, and a low-power SoC with a coarse-grained reconfigurable accelerator (CGRA). To enable efficient edge inference, we developed LPEEGNet, a 6-bit quantized, hardware-aware EEGNet variant that achieves 794x speedup and 25x memory reduction over the float32 baseline at 59.2GOPS/W. In a 15-participant IRB-approved trials, EdgeWizard achieved 95% Steady State Visual Evoked Potential (SSVEP) classification accuracy while users were walking at 3km/h, with end-to-end latency at 34.1ms and 71mW total power consumption (23 hours on a 500 mAh battery). To demonstrate the system's arc

---

### [416] ZeroMAG: Zero-Shot Multimodal Fusion Adapter Generation for Frozen EEG Foundation Models

**链接**: https://arxiv.org/abs/2610.03546
**作者**: Yubo Wang, Jingying Ma, Xinliang Zhou, Yangxuan Zhou, Jiquan Wang, Sha Zhao 等 (10 人)
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [417] UniEQA: Benchmarking Hierarchical EEG Understanding through a Unified Question-Answering Formulation

**链接**: https://arxiv.org/abs/2611.39805
**作者**: Yaojun Hu, Chunlai Dong, Chen Zhang, Xuetian Gao, Ruijian Xu, Yuxiang Cai 等 (9 人)
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Understanding users' intentions and states is important for personalized and interactive Web systems. Electroencephalography (EEG) captures neural activity related to intention, cognition, and affect, offering physiological evidence that can complement language and behavioral signals. Recent EEG foundation models learn transferable representations, but their downstream application commonly uses a separate prediction head for each dataset and retains dataset-specific target spaces and protocols. Natural language question offers a shared output format, yet existing evaluations either recast dataset-specific labels through fixed prompts or confine richer question sets to short clinical EEG segments. Fine-grained comparison across EEG domains and levels of interpretation therefore remains limited. We introduce UniEQA, a question-conditioned benchmark that casts diverse EEG targets within a common question-answering framework. UniEQA integrates 14 public datasets into 1.52M traceable questi

---

### [418] Disentangling EEG Signals for Visual Decoding

**链接**: https://arxiv.org/abs/2611.39737
**作者**: Marisa Ripoll, Moritz Nicolas Andres, Abbas Sohrabpour, Sheraz Khan, Klaus Diepold
**来源**: cs.HC cs.LG
**匹配关键词**: EEG, BCI
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In EEG-based visual decoding, when images are shown in quick succession, the brain is still processing one image when the next arrives. Every second of EEG recorded this way therefore contains the brain responses to several images at once. Despite this fact, EEG decoders treat each window as the response to a single image and treat the rest as noise. We take the opposite view and build on the premise that the signal is an overlap of the brain's responses to different stimuli. We derive a mathematical representation of the signal in which the input window corresponds to the sum of the responses to all images being processed. Each response is shifted by the moment of appearance and transformed spatially as it propagates through the brain. We turn this representation directly into a decoder. The resulting decoder distinguishes several images from a single window, including images that published decoders cannot detect at all. On single trials, as in live BCI decoding, it is more accurate t

---

### [419] Memory assessment using electrical stimulation in stereo- EEG : a national overview of clinical practices and proposal for a common methodological framework

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0987705326000833&hl=zh-CN&sa=X&d=1450039335364244214&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv7AQAHy6kaCP42ovVclQe9p&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=0&folt=kw-top
**作者**: V Guinet, S Hennion, H Catenoix, ML Cuny… - Neurophysiologie Clinique, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Memory assessment is an essential part of the presurgical evaluation of focal drug-resistant epilepsy, particularly when the temporal lobe is involved. While conventional neuropsychological assessment remains the gold standard, stereo- electroencephalography

---

### [420] NDMR-Net: A nonlinear dynamic multi-relation brain network for EEG -based brain disease classification

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0960077926016942&hl=zh-CN&sa=X&d=173690269113224033&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv4mjImX7aSkLslN1oziXPQQ&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=2&folt=kw-top
**作者**: H Hua, B Huang, X Yu - Chaos, Solitons & Fractals, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Abstract Electroencephalography ( EEG ) signals exhibit pronounced nonlinear, … encoder to learn latent temporal representations from EEG temporal patches, and then constructs latent … We evaluated NDMR-Net on four publicly available EEG

---

### [421] BrainRoiGNN: an anatomy-aware explainable graph neural network for resting-state EEG in Parkinson's disease

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41598-026-81717-1_reference.pdf&hl=zh-CN&sa=X&d=14407231110402741105&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv5UPAIKvOp2GB50EKOdMh73&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=9&folt=kw-top
**作者**: S Lee - Scientific Reports, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Parkinson’s disease (PD) carries an elevated mortality risk that follows from the same progressive neural dysfunction as its motor and cognitive phenotype. Resting-state electroencephalography ( EEG ) has been applied to this problem, but the

---

### [422] Mobile EEG Research: Studying the Brain Beyond the Laboratory

**链接**: https://scholar.google.com/scholar_url?url=https://www.emotiv.com/blog/mobile-eeg-research&hl=zh-CN&sa=X&d=4323430492880164631&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv5Mo_8AsPuTO3FS6FcRSW9d&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=4&folt=kw-top
**作者**: WIMEEG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> For decades, most EEG research has been conducted in carefully controlled laboratory environments. These settings allow researchers to minimize external variables and isolate specific cognitive processes under standardized conditions

---

### [423] Beyond Alignment: Supervising the Generator for EEG-to-Image Reconstruction

**链接**: https://arxiv.org/abs/2611.19232
**作者**: Sangmin Jo, Wootaek Jeong, Heung-Il Suk
**来源**: cs.CV cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [424] Interpretable EEG Microstates: Improving Modified K-Means Temporal Dynamics with a Recurrent, Person-Specific Variational Deep Embedding

**链接**: https://arxiv.org/abs/2611.38379
**作者**: Saheed Faremi, Andrea Visentin, and Luca Longo
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalographic (EEG) microstates are the elemen- tary units of large-scale cortical dynamics, but the standard method, Modified K-Means, returns only a hard label per frame and offers no representation to inspect. A generative deep embedding, the Convolu- tional Variational Deep Embedding model (Conv-VADE), learns mi- crostate templates jointly with a continuous latent space. The current study asks whether Conv-VADE reproduces the established temporal dynamics of microstate sequences while providing an organised, tempo- rally structured latent representation that the geometric baseline cannot offer. This is evaluated on the eyes-closed resting-state EEG data from 203 LEMON participants against a matched Modified K-Means baseline at cluster counts K = 3 to 20. It combines a five-axis recurrence suite with three interpretability lenses: capacity, internal dynamics and mani- fold faithfulness. The model recovers almost equivalent maps, near-parity variance explained after interpo

---

### [425] Bridging Fidelity and Latency: Conditional Flow Matching with CNN-Mamba Hybrid Architecture for EEG Denoising

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11816117/&hl=zh-CN&sa=X&d=10749571936516555492&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv6tdRZm8246ostSEyHwJdVl&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=8&folt=kw-top
**作者**: X Liu, X Chen, Y Lan, S Wu, Y Yuan, M Guo 等 (8 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Abstract—Deep learning has fundamentally revolutionized electroencephalography ( EEG ) … To bridge this gap between fidelity and latency, we propose E4D (Effective and Efficient EEG … Furthermore, to efficiently learn the

---

### [426] The time course of irony comprehension in the brain: a systematic review of EEG and ERP evidence

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0093934X26001744&hl=zh-CN&sa=X&d=15065933304140943721&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv5BwECViFf2TVvqVBbQLumi&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=1&folt=kw-top
**作者**: Y Du - Brain and Language, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG and ERPs are therefore especially informative because they separate processes that … Despite almost two decades of EEG /ERP work on verbal irony, to our knowledge no … The present review therefore asks: Which EEG /ERP signatures

---

### [427] Cross-Modal Prediction of fNIRS Haemodynamics From Infra-Slow EEG: Ridge Regression, Shared Low-Rank Space and Two-Run Calibration

**链接**: https://arxiv.org/abs/2611.38196
**作者**: Rafsan Jany, Muntasir Hossain, Maisha Rahman
**来源**: cs.LG cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective: Estimating haemodynamic signals from scalp electroencephalography (EEG) would allow low-cost monitoring, but cross-person prediction is close to chance after conventional filtering. We tested whether the band removed by that filtering carries the missing information. Methods: We analysed simultaneous EEG and functional near-infrared spectroscopy (fNIRS) from 88 people in four cohorts from three laboratories, and EEG with functional magnetic resonance imaging (fMRI) from 27 people. Ridge regression on EEG below 0.5 Hz was compared with band-power models under leave-one-person-out, leave-one-run-out and frozen-transfer validation. Pass rules were set before each test, amended tests are labelled, and Bonferroni correction covered all attempts. Results: In hBCI, a 0.5-45 Hz band-pass cut cross-person oxyhaemoglobin prediction by a deep network from Pearson r = 0.158 to 0.019. Infra-slow EEG gave r = 0.135-0.203 in three cohorts, against 0.006-0.045 for band power; one had poor o

---

### [428] EEG Spectral Patterns During Passive Viewing of Emotional Avatars in University Students and Lecturers: Individual Differences and Hemispheric Asymmetry

**链接**: https://scholar.google.com/scholar_url?url=https://www.mdpi.com/2076-3417/16/23/11798/pdf&hl=zh-CN&sa=X&d=5309735548592112063&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv6B0QzU43iARJI7g251tx0_&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=6&folt=kw-top
**作者**: MC Sáiz-Manzanares, R Ortega-Renuncio… - Applied Sciences, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) enables the investigation of spectral and hemispheric patterns during emotional-stimulus processing. This exploratory study examined EEG spectral power, hemispheric asymmetry, and discrimination between

---

### [429] A Unified Framework for EEG-Video Emotion Recognition with Brain Anatomy and Temporal Priors

**链接**: https://arxiv.org/abs/2611.38605
**作者**: JangHyun Kim, Seongro Yoon, Mingyun Jeong, Temo Saghinadze, Aowen Shi, Donghyeon Cho 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent studies in video- and EEG-based emotion recognition have shown notable progress. However, multi-modal emotion recognition remains largely unexplored, particularly the integration of physiological signals with video. This integration is crucial, as EEG-video fusion combines observable behavioral cues with internal neural dynamics and enables a more comprehensive and robust characterization of human emotion. To this end, we propose EVER, a novel EEG-Video Emotion Recognition framework that integrates information from both modalities. Specifically, EVER models the anatomical organization of multi-channel EEG signals and the temporal relationships among video clips through graph-based representations. These structured features are subsequently integrated with global modality representation using an inter-modal graph for emotion prediction. To provide a comprehensive evaluation, we establish a benchmark across two public EEG-video paired datasets, Emognition and MDMER. We evaluate 12

---

### [430] EEG -based emotion recognition with text-prompt mechanism and multi-scale data augmentation

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/article/10.1007/s11571-026-10592-3&hl=zh-CN&sa=X&d=1250276703892804362&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv7QEbybnm3C1tviUBOHjO7O&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=7&folt=kw-top
**作者**: H Wang, X Zhao, Z Li, Q Li, K Liu, Y Gao - Cognitive Neurodynamics 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> structure of EEG signals, overcoming limitations of conventional single-scale augmentation. (3) We design the Text-Prompt and EEG Fusion Module (TPEFM), which alleviates the inherent semantic ambiguity of EEG signals by dynamically

---

### [431] Temporal dynamics of spatial navigation and visuospatial attention: A review of EEG oscillations and event-related potentials

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0167876026002035&hl=zh-CN&sa=X&d=15518259237371845207&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv4FB4hTwysYIUsAra8llO5S&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=3&folt=kw-top
**作者**: O Kahveci, U Ay, CS Herrmann, T Demiralp - International Journal of …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In this context, EEG provides a valuable electrophysiological approach for tracking neural … EEG studies allow the temporal dynamics of spatial navigation to be examined across a … EEG signals can be evaluated in terms of modulations of

---

### [432] SpikeEEGNet: Spike-Driven Masked Autoencoder for Efficient EEG Modeling

**链接**: https://arxiv.org/abs/2611.39745
**作者**: Yongchang Gao, Shihao Zou, Linxia Xiao, Daiyan Li, Qingqing Zheng, Weixin Si
**来源**: cs.LG cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) reflects the dynamics of underlying neuronal activity. However, most EEG decoding methods rely on artificial neural networks (ANNs), which use dense, continuous-valued computations that differ fundamentally from the discrete, spike-driven (0/1) communication of biological neural systems. Spiking neural networks (SNNs) provide a biologically inspired alternative by modeling spike timing explicitly, offering fine-grained spatiotemporal processing and potential advantages for transient EEG event prediction and brain-state classification. Nevertheless, their sparse spike representations can constrain feature expressiveness. To address this challenge, we propose SpikeEEGNet, a highly efficient SNN framework coupled with a self-supervised spike-driven masked autoencoder (SMAE) pretraining paradigm. By reconstructing randomly tube-masked EEG signals, the model learns robust spatiotemporal representations from unlabeled data and supports efficient downstream fine-t

---

### [433] GALA: Gallery-Level Alignment for Real-Life Vision Decoding from EEG

**链接**: https://arxiv.org/abs/2611.24206
**作者**: Philippe Forest, Giulia Lioi, Mai Pham Quyen, Alix Lamouroux, Javen Shi, Adrien Merlini
**来源**: cs.AI cs.CV cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [434] DISNet: Dynamic Evolution of Cross-Dimen-sional EEG Interaction Networks for Characteriz-ing Sleep Stage Transitions

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11816137/&hl=zh-CN&sa=X&d=5235208023867863701&ei=fhUPa4GmA_vP6rQPq6SpkQU&scisig=AIL1Nv5x1LvP2rQbbvQxq-fXXJko&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=5&folt=kw-top
**作者**: F Wei, X Zou, J Pan, P Zhao, J Song, L Zhang - IEEE Journal of Biomedical and … 等 (7 人)
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Due to the stage-dependent relationship between different sleep stages and EEG interaction … traditional sleep stages to cross-dimensional EEG interactions, including cross-band and … the dynamic evolution of cross-dimensional EEG

---

### [435] NeuroPredict: EEG Based Deep Learning Framework for SSRI Response Prediction in Major Depressive Disorder

**链接**: https://arxiv.org/abs/2611.38096
**作者**: Md Fahimul Kabir Chowdhury, Jayed Mohammad Barek, Md Ariful Hasan and Haili Wang
**来源**: cs.LG cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Major Depressive Disorder (MDD) is a leading cause of disability worldwide, yet selective serotonin reuptake inhibitors (SSRIs) yield highly variable outcomes across patients . To address the need for individualized treatment prediction, we introduce NeuroPredict, a non-invasive EEG-based framework that leverages rich time-frequency representations of pre-treatment signals. EEG data were rigorously preprocessed with artifact removal and transformed using Wigner-Ville distribution (WVD), continuous wavelet transform (CWT), and constant-Q transform (CQT), then classified with a tailored convolutional neural network (CNN). We systematically benchmarked NeuroPredict against state-of-the-art pretrained models (Xception, DenseNet201, MobileNetV2) and EEG-specific baselines (EEGNet, DeepSleepNet, DeepConvNet). Our proposed CNN consistently outperformed these approaches, achieving a peak accuracy of 90.23% (95% CI for AUC: 96.3-97.1%), alongside strong sensitivity, specificity, and F1 score. T

---

### [436] Evaluating Neural Data Tokenizers: A Framework for Assessing Learned Representations of Spiking Activity

**链接**: https://arxiv.org/abs/2611.38540
**作者**: Federico D'Agostino, Alex Gilbert, Susanne Keller, Jaivardhan Kapoor, Nicolas Reategui, Vedang Lad 等 (10 人)
**来源**: q-bio.NC cs.AI
**匹配关键词**: Foundation Models, Neural Tokenizer
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models of brain activity aim to learn representations from large-scale neural recordings that generalize across sessions, subjects, species, and downstream tasks. Transformer-based models have emerged as a promising architecture for this goal and all begin with the same first step - tokenization: transforming sparse neuronal data into vector representations that downstream networks can consume. In other areas of machine learning, tokenization is its own design problem, distinct from the downstream foundation model. Several mostly implicit tokenization approaches dominate the literature, but their impact on downstream performance has not been systematically evaluated. Here, we propose four explicit desiderata for a neural tokenizer - reconstruction fidelity, downstream utility, cross-instance generalization, and compression - and a framework of metrics spanning seven dimensions, including firing statistics, encoding and decoding, and latent structure and robustness. We assemb

---

### [437] Zero-Shot Long-Term Forecasting in Foundation Models for Non-Autonomous Dynamical Systems

**链接**: https://arxiv.org/abs/2611.41148
**作者**: Christoph J\"urgen Hemmer, Florian Plaswig, Daniel Durstewitz
**来源**: cs.LG cs.AI math.DS
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most real world time series (TS) originate from some underlying dynamical system (DS), often with known external drivers or modulating factors like solar cycles or specific events. TS foundation models (TSFMs) can incorporate these drivers as covariates, but they are optimized for short-range forecasts and do not preserve a DS' long-term dynamical properties. By contrast, DS reconstruction (DSR) FMs learn and infer the TS-generating dynamical process, thereby predicting their long-term behavior. Existing DSRFMs are essentially autonomous, however, and do not naturally account for covariate information. Here we show that they can be enhanced by covariates through a simple trick, treating them as additional, driving state variables as in a skew-product conceptualization of non-autonomous DS. With this control-theory-inspired approach, we demonstrate that across multiple covariate TS forecasting tasks, our method matches or sometimes surpasses state-of-the-art TSFMs, without any further m

---

### [438] Adapting Foundation Models for Lesion-Aware Retrieval in 3D Neuroimaging

**链接**: https://arxiv.org/abs/2612.02201
**作者**: Simon L\'ecluse and Matthis Maillard and Th\'eo Estienne and Pietro Gori and Isabelle Bloch
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Content-based image retrieval (CBIR) holds immense potential as a tool for clinical decision support and as a core component of modern medical AI workflows. However, retrieving localized lesions remains a significant challenge: generalist foundation models struggle to isolate subtle pathological signals from surrounding healthy tissue, and existing evaluation standards lack the capacity to assess lesion-specific retrieval for localized abnormalities. To bridge this gap, we first introduce a challenging lesion-aware retrieval benchmark of 3D brain MRIs alongside a suite of multi-criteria and fine-grained metrics designed to precisely quantify spatial and clinical similarity. We then propose an adaptation framework that includes a targeted attention mechanism to focus the retrieval process on pathologies, a multi-modal fusion scheme to integrate complementary clinical information across distinct MRI sequences, and a novel patch-based retrieval method. We extensively validate our approach

---

### [439] CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry

**链接**: https://arxiv.org/abs/2612.01347
**作者**: Minghao Kong, Rui Zeng, Zirong Liu, Zinan Xiong, Haofei Wang, Jianxin Wu 等 (8 人)
**来源**: cs.CV cs.CE cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurate ultrasound biometry underpins fetal growth assessment and cardiac measurement. It requires landmarks that are localized precisely. These landmarks must also form consistent measurement geometry across images. Vision foundation models provide strong general-purpose features, but turning them into reliable measurement tools requires adapting them to the structured outputs of each clinical task. In this paper, we present CoG-Bio, which adapts a frozen DINOv3 foundation encoder into a single multi-task system for nine ultrasound biometry tasks spanning fetal, cardiac and vascular anatomy. Two low-rank adaptations of this encoder, a merge-refined predictor (MRP) and an independently adapted predictor (IAP), are trained with distinct histories and supervision weights, so that they produce complementary landmark configurations. For each image, the view disagreement of each predictor under fixed flip and crop policies sets a bounded fusion weight shared by all landmarks. Conditional s

---

### [440] TILDE: Teacher-in-the-Loop Distillation from Embodied Foundation Models

**链接**: https://arxiv.org/abs/2610.25376
**作者**: Yuxiang Lu, Yantong Liu, Jinghua Hou, Xueli Sun, Ruihua Han, Zhe Liu 等 (7 人)
**来源**: cs.RO cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [441] Semantic Communications for 6G: From Deep Joint Source-Channel Coding to Foundation Models and Agentic AI

**链接**: https://arxiv.org/abs/2611.39522
**作者**: Yiheng Zhang
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic communication (SemCom) shifts the design objective of a communication system from the faithful reproduction of bits to the faithful delivery of meaning, task-relevant information, or actionable intent. Driven by the demands of sixth-generation (6G) networks (immersive extended reality, autonomous machines, digital twins, and massive machine-type intelligence), the field has grown from a handful of deep joint source-channel coding (DeepJSCC) prototypes in 2019 into a broad research area spanning semantic information theory, multimodal coding, knowledge-aware reasoning, generative receivers, large AI models, multi-user networking, security, and standardization. This survey provides a structured and critical account of that evolution. We first formalize a unified three-level system model that maps the three levels of communication identified by Weaver (technical, semantic, and effectiveness) onto modern learning-based architectures, and we organize the literature along six cross-

---

### [442] CSTLoc: Adapting Vision Foundation Models for Cross-SpatioTemporal Instance Localization

**链接**: https://arxiv.org/abs/2612.00631
**作者**: Chang Yao, Bingwei Hui, and Hongqi Fan
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models provide transferable representations, but their generic similarity is not optimized for cross-modal instance identity. We study visible-to-infrared instance localization: given a visible crop from one time, the goal is to localize the same individual in an infrared full frame from another time amid same-category distractors. We construct CSTLoc (Cross-SpatioTemporal Localization), a benchmark of 117 instances with per-frame distractor annotations, difficulty grades, and seen/unseen splits, evaluated by the percentage of correct keypoints (PCK). Using frozen DINOv2 and InfMAE backbones, we decompose the task into spatial proposal generation and candidate-level identity verification. The locator already achieves a PCK-oracle@20 of 0.8513; candidate selection is the principal remaining error. We therefore introduce a Template-Contrastive Identity Adapter (TCIA), which applies role-specific LoRA to frozen DINOv2 features and learns identity discrimination from same

---

### [443] When Time Series Foundation Models Fail Under Cross-Channel Dependence

**链接**: https://arxiv.org/abs/2611.39397
**作者**: Jinmyeong Choi, Jinkwan Jang, Seul Lee, Taesup Kim
**来源**: cs.LG cs.AI stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multivariate time series foundation models (TSFMs) can access related series and covariates, but whether their forecasts reliably reflect the predictive value of cross-channel information remains unclear. We examine how TSFMs use cross-channel information through controlled synthetic experiments and real-world forecasting tasks. Our analysis covers cross-channel temporal relationships, dependence structures among observed channels, and the effects of known-future conditioning and covariate reliability. Useful cross-channel relationships are not consistently reflected in forecasts, while redundant or conditionally irrelevant inputs can still influence predictions. Statistical baselines fitted to the same observed contexts recover the relationships that the models underuse, indicating that these shortfalls reflect limited use of available information rather than its absence. On real-world tasks, conditioning on each model's own median covariate forecasts increases quantile loss and reduc

---

### [444] From Synthetic Databases to Relational Representations: The Role of Curricula, DFS, and Depth in Graph-Based Relational Foundation Models

**链接**: https://arxiv.org/abs/2611.39205
**作者**: Mohammad Sadeq Abolhasani, Viswanath Ganapathy
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prior-data fitted networks (PFNs) transfer from synthetic pretraining to unseen datasets without fine-tuning. We ask whether this recipe carries over to graph-based relational foundation models, and what governs the transfer. We pretrain the message-passing encoder Griffin on synthetic relational databases, keep it frozen, and read it out with a frozen in-context TabICL head. On 16 real-world classification tasks synthetic pretraining helps, and an ordered curriculum from schema-guided to schema-agnostic data beats every single-stage mixture of the same corpora as well as real-data pretraining alone; appending the curriculum after real-data pretraining is best of all. Frozen synthetic pretraining nevertheless turns out to be only a classification phenomenon: on the full regression suite of eight tasks no frozen encoder beats raw target-row features, and curriculum order, while it still matters, barely moves regression. Hop-bounded Deep Feature Synthesis (DFS) aggregates improve both me

---

### [445] Self-Geometry: GT-Free and Plug-and-Play Test-Time Adaptation for Geometrically Consistent 3D Vision Foundation Models

**链接**: https://arxiv.org/abs/2608.10708
**作者**: Seokhyun Youn, Dahyeon Kye, Ziyu Wan, Sung-Ho Bae, and Jihyong Oh
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [446] UAV-CinePilot: Can Embodied Foundation Models Master Autonomous Aerial Cinematography?

**链接**: https://arxiv.org/abs/2611.39384
**作者**: Xiangdong Li, Jianli Sun, Sibing Wei, Siyao Liu, Changtao Miao, Jian Di 等 (8 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-guided aerial cinematography requires an unmanned aerial vehicle (UAV) to translate natural-language instructions into coordinated flight and camera motions while maintaining desired visual relationships with a subject. Unlike point-goal navigation or generic target tracking, autonomous filming demands simultaneous control over target-relative geometry, camera trajectory, and image framing. To systematically benchmark end-to-end embodied policies on this task, we introduce UAV-CinePilot, a closed-loop aerial cinematography benchmark. We define a structured photography task space with five factors: target state, relative distance, relative azimuth, relative elevation, and framing. Within this space, we instantiate four foundational shot families into 41 concrete cinematography semantics. Using Unreal Engine 5.5 and AirSim, we collect 9,840 language-annotated filming episodes across ten simulation environments and 149 subject instances. We further propose six complementary metri

---

### [447] Towards Robust Adaptation of Graph Foundation Models under Label Noise

**链接**: https://arxiv.org/abs/2611.39660
**作者**: Rui Zhao, Bin Shi, Bo Dong
**来源**: cs.LG cs.SI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph foundation models (GFMs) have shown promising transferability across tasks, but adapting them to downstream settings still relies heavily on fine-tuning. Under label noise, however, adaptation becomes particularly challenging: GFMs cannot reliably detect corrupted labels before adaptation, yet direct supervised fine-tuning on noisy data may distort the useful priors learned during pre-training. To address this issue, we propose Prototype-calibrated Adaptation with Collaborative Tuning (PACT), a teacher-student distillation framework in which a robust teacher distills guidance to the student, aided by prototypes derived from pre-trained GFM priors. Specifically, PACT first employs a parameter-efficient LoRA teacher, which is less prone to memorizing noisy labels, to provide stable supervision for a high-capacity student and thus prevent pre-trained GFM representations from being rapidly distorted during full fine-tuning. With these representations preserved, PACT further introduce

---

### [448] Jolia 2: Reconciling Vision-Language Alignment and Dense Visual Learning for 3D CT Foundation Models

**链接**: https://arxiv.org/abs/2611.38128
**作者**: Julien Khlaut, L\'eo Butsanets, Baptiste Callard, Charles Corbi\`ere, Th\'eo Danielou, Antoine Saporta 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A foundation model should serve many tasks with one encoder. In CT, finding classification and segmentation are the two most common tasks, yet no model leads on both. Image-text alignment learns global representations adapted for classification, but leaves spatial features weakly structured. Image-only self-supervision and segmentation training give well-structured spatial features, but lag behind on classification. We argue that this trade-off comes from a missing spatial signal in report alignment, and that organ masks can supply it. We introduce Jolia 2, a foundation model trained with a novel method, MaTIS (Masks, Text and Image Self-supervision), which adds organ masks to report alignment and image-only self-supervision. It builds on ConQuer, which aligns organ queries with the matching sections of the report and was used to train the first version of Jolia. The masks now guide where each organ query looks and train the spatial features through a segmentation head. Masks come from

---

### [449] A Unified View of Distribution Shift in Machine Learning: From Classical Foundations to Foundation Models

**链接**: https://arxiv.org/abs/2611.40336
**作者**: Behraj Khan, Tahir Qasim Syed
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Distribution shift occurs when the data distribution changes between training and deployment. This survey unifies the terminology used to study distribution shift across classical machine learning, federated learning, foundation models, and world models. We connect a taxonomy of changes in the joint distribution of inputs and labels to causal assumptions that determine which shifts can be identified. We review methods for shift detection, correction, and performance estimation without target labels, and organize adaptation methods by what target information is available and when. We synthesize evidence that changes in the label distribution conditional on inputs dominate on the tabular benchmarks reviewed, and connect the taxonomy to anomaly, open-set, and out-of-distribution detection. For foundation models, we examine effective robustness, robust fine-tuning, and test-time adaptation. For world models, where an agent's actions shape the data it encounters, we bound model-based decisi

---

### [450] Graph-Aware Token Coarsening for Efficient Transformer-Based Wireless Foundation Models

**链接**: https://arxiv.org/abs/2612.00256
**作者**: Omar Erak and Fang Fang and Omar Alhussein
**来源**: cs.LG eess.IV eess.SP
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Wireless foundation models (WFMs) support IoT applications such as localization, sensing, and radio-frequency (RF) classification, but their dense token sequences make inference costly for resource-constrained devices. Token merging can reduce this cost, yet conventional feature-similarity-based methods do not explicitly preserve the graph-structured relationships induced by wireless measurement layouts and may overlook distinctive local features. We therefore propose Wireless-aware Coarsening and Merging (WiCoM), a training-free graph-based token coarsening framework that exploits sparse measurement graphs and local signal information to guide representation reduction. WiCoM constructs row-path graphs connecting neighboring tokens within the original patch grid and performs successive edge contractions while preserving contiguous original-patch support. For CSI inputs, a graph-Laplacian-guided merging rule favors pairs that resemble both each other and their neighbors, helping retain 

---

### [451] Do single-cell foundation models need 512 dimensions for one number?

**链接**: https://arxiv.org/abs/2611.40040
**作者**: Lecheng Zhang, Yuhao Yang, Stan Z. Li
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single-cell foundation models represent counts through high-dimensional value embeddings or ranked feature tokens. We asked how many dimensions counts need and what the network computes. In a controlled Transformer, a four-dimensional value track separated from a wide gene-identity backbone retains nearly all masked-prediction net gain, and an affine value encoder replaces pretrained value curves with little transfer loss. Across cohorts, clamping detected-gene values retains most gain in annotation, surface-protein prediction and perturbation-shift consistency, consistent with prevalent single-molecule counts. A two-feature encoder combining tie-free rank and within-cell standardised magnitude improves controlled retraining and preserves annotation when grafted onto pretrained scGPT. Gene offsets and three linear cell-level scalars approximate masked prediction and predict responses to count thinning. Depth leads in the controlled model; cell type leads in scGPT. Matched controls show

---

### [452] VCoT-Grasp: Grasp Foundation Models with Visual Chain-of-Thought Reasoning for Language-driven Grasp Generation

**链接**: https://arxiv.org/abs/2510.05827
**作者**: Haoran Zhang, Shuanghao Bai, Wanqi Zhou, Yuedi Zhang, Qi Zhang, Pengxiang Ding 等 (9 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [453] Sparse Autoencoders Find Causal, Lineage-Specific Context Features in Chromatin Foundation Models

**链接**: https://arxiv.org/abs/2612.00003
**作者**: Nicole Ching, Ayushi Mehrotra
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse autoencoders (SAEs) have produced important insights in language model interpretability, but their utility on transformers trained on scientific data remains underexplored. We extend the SAE-plus-causal-intervention toolkit to an epigenomics foundation model, EpiBERT, and ask whether it internally encodes a biologically meaningful contrast: in vitro (cell line) vs. in vivo (primary tissue) chromatin context. We train layer-wise Sparse Autoencoders with BatchTopK activations across six matched ATAC-seq conditions spanning blood, liver, and lymph lineages, introduce the Context Divergence Score---a contrastive $t$-statistic applicable to any probed transformer---to identify context-specific features, and validate them through causal ablation, linear context-steering, and three-level biological annotation (ChromHMM, HOMER, GO:BP). We find a depth-stratified context representation: context-specific features grow 3.8-fold from early to late layer (57 $\to$ 215 Bonferroni-significant)

---

### [454] TimeCanary: Randomized Training Data Attribution for Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.00890
**作者**: Weijia Han, Lisha Qu, Zhixu Du, Hai Helen Li, Yiran Chen
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models reuse large data collections, making the provenance of their forecasting ability increasingly difficult to assess. For data owners, accurate forecasts alone provide little evidence that a model learned from their released series. We introduce TimeCanary, a framework that randomly assigns secret marks before data release and tests whether training produces a preference for the assigned marks. A paired training design removes additive differences in mark difficulty shared across models, while diagnostic checks distinguish an attribution result from an unexplained score advantage. Controlled continued-pretraining experiments demonstrate key-specific attribution across forecasting architectures and reveal its dependence on training exposure, reference matching, and forecasting cost. These findings make training-data provenance experimentally testable alongside forecasting performance.

---

### [455] The Interplay of Demographic Composition and Supervision Budgets in Medical Imaging Foundation Models

**链接**: https://arxiv.org/abs/2611.41462
**作者**: Oscar Jimenez-del-Toro, G\"okhan \"Ozbulak, Dilermando Queiroz Neto, Roberto Pulvirenti, Lilian Berton, Andre Anjos
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical imaging foundation models enable data-efficient adaptation to downstream tasks, but the combined effects of demographic training composition and supervision availability remain poorly understood. We investigate how these factors influence adaptation and cross-population generalization by fine-tuning specialist and generalist foundation models on chest X-ray and retinal image classification tasks. Using matched training sample counts and increasing positive-example budgets, we compare younger-only, older-only, and mixed-age training strategies. We identify significant interactions between demographic training composition and positive supervision across all four model-task combinations. On chest X-rays, specialist and generalist models exhibit opposing shifts in the relative effectiveness of younger-only versus older-only training as supervision increases. On retinal images, both models show relative shifts toward older-only training. Comparisons with mixed-age fine-tuning furthe

---

### [456] Probabilistic Output-Space Multimodal Alignment for Biological Foundation Models

**链接**: https://arxiv.org/abs/2611.40569
**作者**: Aurelien Pelissier
**来源**: cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Masked language modeling (MLM) has transformed biological sequence modeling by learning conditional token distributions. However, continuous biological measurements are often modeled through pointwise regression or numerical tokenization, limiting structured probabilistic inference. We introduce Probabilistic Output-Space Multimodal Alignment (POMA), a framework that unifies categorical MLM and mean squared error as special cases of a generalized masked likelihood objective over native observation spaces. By retaining predictive distributions, POMA connects heterogeneous pretrained foundation models through unit-invariant, reference-centered likelihood ratios. The statistical structure of these distributions naturally enables correlation-aware scoring, analytical conditioning, and Bayesian evidence propagation across biological candidates, supporting concurrent prediction, experimental acquisition, and property-conditioned generation. Extensive evaluations across molecules, spectroscop

---

### [457] IND-Eval: Aligning Evaluation and Simulation for Industrial Time Series Foundation Models

**链接**: https://arxiv.org/abs/2610.16652
**作者**: Vebj{\o}rn Haugland (1), Pavel Gulin (1), David Foss (1), Peet Cremer (1), Erlend Aune (1), Simone Casolo (1) 等 (8 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [458] Pretraining Linear-Time Foundation Models on Information-Thin SAR Images

**链接**: https://arxiv.org/abs/2611.40319
**作者**: Ke Wang, Jiale Liu, Lei Chen, Nanzhe Wang, Xiaofeng Ai, Feng Zhao 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most synthetic aperture radar (SAR) foundation models follow the optical recipe: Transformers, often initialized from ImageNet, pretrained with masked image modeling, plus designs that suppress speckle as interference. This recipe pays the quadratic cost of softmax attention on large scenes and does not ask where the task information lies. We argue that SAR scenes with homogeneous clutter and sparse targets are information-thin: clutter reduces to a few local statistics that a recurrence can update, speckle creates no information shared across regions, and task evidence concentrates on sparse scattering structures. A fixed-size recurrent state can thus summarize the clutter and hold the few structures, so a linear-time encoder can suffice if pretraining teaches it what to keep. We therefore pretrain SARVim, a bidirectional Mamba-3 encoder, from scratch on MillionSAR, 1.07M images from 29 public SAR datasets. Physics-aware masked pretraining masks tokens by scatter saliency and reconstr

---

### [459] BCAT: A Block Causal Transformer for PDE Foundation Models for Fluid Dynamics

**链接**: https://arxiv.org/abs/2501.18972
**作者**: Yuxuan Liu, Jingmin Sun, Hayden Schaeffer
**来源**: cs.LG cs.NA math.NA
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [460] Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction and Fairness

**链接**: https://arxiv.org/abs/2611.40104
**作者**: Tanay Patel, Xuelong An, Chen Chen
**来源**: cs.LG cs.AI cs.CY
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> ECG foundation models which leverage self-supervised learning (SSL), can learn data-efficient, transferable representations from large-scale unlabelled ECG recordings to enable strong performance across a wide range of cardiac disease diagnostic tasks. However, few studies have explored the benefits of using foundation models for risk prediction tasks or whether they can improve demographic equity in these more challenging, yet clinically important, settings. To our knowledge, we present the first race-stratified fairness evaluation of a self-supervised ECG foundation model for incident heart failure (HF) risk prediction. We compare a supervised ResNet1D with an ECG foundation model (ECG-FM) using the Harvard-Emory ECG Database, with predictive performance measured by the concordance index (C-index) and fairness assessed across sex and racial subgroups using the Performance Gap (PG) and Coefficient of Variation (CV). Surprisingly, ResNet1D achieved the highest predictive performance, w

---

### [461] Benchmarking Tabular Foundation Models as Surrogates in Expensive Evolutionary Optimization

**链接**: https://arxiv.org/abs/2609.18130
**作者**: Lu Han, Jin Wang, Yuchen Li, Haoran Gu, Shulei Liu, Ziyang Shi 等 (7 人)
**来源**: cs.NE cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [462] Lost in the Slots: Revisiting Object-Centric Representations in the era of Foundation Models

**链接**: https://arxiv.org/abs/2611.38775
**作者**: Priyam Dey, Aditya Sahdev, Omkar Mahesh Kashyap, R. Venkatesh Babu
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Object-centric representation learning (OCL) has long been proposed as a principled solution to the binding problem, promising improved compositional reasoning and robustness. Yet its effectiveness in the era of foundation models remains unclear. We systematically evaluate whether explicit object-centric (OC) representations improve binding by pairing slot-based representations with pretrained foundation LLMs and evaluating them on diverse open-ended VQA, grounding, and hallucination benchmarks. Contrary to common assumptions, we find that slot-based OC representations consistently underperform dense patch-based features across all settings. To understand these failures, we analyze slot representations through the lens of the core components of binding: scene segregation and object representation, and identify three key limitations: (i) inferior scene segregation compared to the implicit grouping already present in pretrained visual backbones, (ii) inherent information loss introduced 

---

### [463] ARC-STAR: Auditable Post-Hoc Correction for PDE Foundation Models

**链接**: https://arxiv.org/abs/2605.22222
**作者**: Chengze Li, Lingwei Wei, Li Sun, Hongbo Lv, Jie Yang, Hanrong Zhang 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [464] Shortcut or Overlap? Separating Demographic Reliance from Genuine Biology in Medical Vision Foundation Models

**链接**: https://arxiv.org/abs/2611.38022
**作者**: Ritvij Sharma
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> If age and sex are removed from a medical foundation model's features, its disease predictions usually get worse. This drop has two very different explanations. The model may use age or sex as a shortcut, which is a fairness problem. Alternatively, the disease may change the image in the same way that aging does, as glaucoma and aging both change the optic disc, which is sound biology. Standard erasure analyses cannot tell these apart. We propose a test that can. It compares diseased and healthy patients of the same age and sex, so that demographics no longer predict the diagnosis, and asks whether removing age and sex from the features still hurts. A control that removes randomly reassigned demographics calibrates the answer. In experiments with known answers, the test ignores age confounding that we add to a dataset and detects disease signal that we plant along the age direction. We apply it to six foundation models on retinal photographs and chest radiographs. After matching on age

---

### [465] Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models

**链接**: https://arxiv.org/abs/2611.38785
**作者**: Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 3D Gaussian Splatting (3DGS) enables high-quality 3D reconstruction, but often struggles with degraded inputs, such as sparse views, unknown camera poses, or corrupted images. To handle these problems, many methods add depth guidance, camera refinement, or mechanisms for handling unreliable image regions during 3DGS training. However, recent vision foundation models can now recover much of the missing or unreliable information before 3DGS training, raising the question of whether these additional components are still needed. To investigate this question, we use pretrained vision models to improve the inputs, then compare standard 3DGS with task-specific methods on both the original and improved inputs. The PSNR gain of task-specific methods over standard 3DGS shrinks in 338 of 394 matched comparisons (86%). On improved inputs, this gain turns negative on average for unknown camera poses and poor exposure. Why do some components still help while others hurt? Controlled experiments show 

---

### [466] Tractus: Fast Dual-Mode Decision Foundation Models with Temperature-Guided Deliberation

**链接**: https://arxiv.org/abs/2611.40633
**作者**: Shaocong Xie, Zhiming Fang
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive decoding incurs sequential latency and token overhead in time-critical decisions, and free-form text lacks calibrated action probabilities. Prior approaches face distinct tradeoffs: single-pass scorers run at fixed depth, disjoint cascades drop KV prefixes across models, and unconditional chain-of-thought decodes traces on routine queries. We introduce Tractus, a 0.8B-9B dual-mode family on Qwen3.5 sharing one checkpoint per scale: Tractus-decision scores candidates in one prefill pass without decoding via a 99.9% smaller readout, while Tractus continues over the same KV prefix into reasoning when needed. Mode selection uses Thermostasis, an analytic mechanism with five constants and zero fitted temperatures combining bounded logit softcapping, shift-invariant centering, an analytic temperature schedule, joint confidence-margin routing, a safety ratchet, and two optional Decision Index 0.3 priors. Within our family under greedy decoding, adaptive deliberation emerges at 

---

### [467] Don't Forecast the Noise: Latent-Space Pretraining for Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2611.41588
**作者**: Jeremy Sylvain Cochoy
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Current time-series foundation models forecast in value space, following the language-modelling recipe of next-token prediction. Because the observed series is one realisation of a stochastic process, a value-space loss trains the model against targets that carry intrinsic noise that no model can predict. We propose Latent Forecasting, a training framework in which a patch embedding, an encoder and a causal forecaster are trained jointly to predict the next patch in latent space. The forecasts align with the latents of an EMA teacher, a contrastive loss separates the latents of different patches and series, and the SIGReg regulariser prevents the collapse of the latents. The framework is decoupled from the choice of encoder and forecaster architecture. A small head, trained on the frozen model, maps the latent forecasts back to values. We train and evaluate on GIFT-Eval. We demonstrate the feasibility of training a forecasting model in latent space only. The downstream forecast in valu

---

### [468] TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models

**链接**: https://arxiv.org/abs/2611.37302
**作者**: Haotian Gu, Hao Liu, Jiaying Ma, Jingjun Wang, Hanqing Zhang, Haolong Xiang 等 (8 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [469] FoundationCov: Making Geometric Foundation Models Probabilistic with Predictive Covariances

**链接**: https://arxiv.org/abs/2611.39478
**作者**: Ruogu Li, Xiang Fei, Jiting Cai, Hyeokjoon Kwon, Yutian Chen, Yuchen Zhang 等 (8 人)
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Feed-forward geometric foundation models demonstrate remarkable capabilities in recovering 3D scene geometry and camera poses from a sequence of images. However, despite their impressive accuracy, these models typically provide deterministic predictions with limited characterization of their uncertainty, making it difficult to reliably incorporate their outputs into downstream geometric estimation and sensor fusion pipelines. In this work, we introduce FoundationCov, a general covariance prediction framework for feed-forward geometric foundation models that jointly estimates dense pixelwise depth uncertainty, full 6-DoF relative pose covariance, and camera intrinsics covariance. Extensive experiments demonstrate that FoundationCov produces covariances that reflect the observed errors on unseen datasets without test-time calibration and improves downstream performance in uncertainty-aware multi-view reconstruction and visual-inertial estimation. Our work takes a step toward transforming

---

### [470] Lattice: From Tabular Foundation Models to General-Purpose Predictive Systems

**链接**: https://arxiv.org/abs/2612.02229
**作者**: Si-Yang Liu, Hao-Run Cai, Yi-Chen Zhu, Wei-Xiang Mao, Guo Yu, Zhen Xu 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large-scale pretraining has enabled foundation models to acquire transferable generative capabilities. Complementing content generation, prediction aims to infer unknown outcomes from observed data and constitutes a fundamental capability of intelligent systems. We present Lattice, a family of tabular foundation models designed as the predictive core of general-purpose predictive systems. Through large-scale synthetic pretraining, Lattice acquires transferable predictive capabilities and adapts to new tasks via in-context learning without fine-tuning. We develop classification and regression models with approximately 10M and 38M parameters. Evaluations on TabArena, TALENT, BeyondArena, and TabBench-Bio show that Lattice outperforms strong task-specific tabular methods and is competitive with tabular foundation models of comparable size, with favorable trade-offs between predictive accuracy and inference efficiency. Our native multi-output model, Lattice-MT, shares computation across ta

---

### [471] Foundation models for predicting human responses: When are they useful, and how do they compare with conventional models?

**链接**: https://arxiv.org/abs/2612.01226
**作者**: Zonghan Li, Feng Ji
**来源**: cs.CY cs.AI cs.ET
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Psychological research increasingly involves predicting behavior and psychological characteristics. Conventional models, such as regression and machine-learning models, depend on human data on the outcome collected within the current study and have difficulty using text directly. Foundation models, which are trained on large external datasets, can predict with small samples or with no human data on the outcome, and can use text directly. Here we provide a practical guide to tabular foundation models and large language models (LLMs) for psychological research. Using life satisfaction as a running example, we describe the steps by which each model family produces a prediction and contrast them with conventional models and provide example code. We then compare six foundation models with conventional models on structured participant information across 41 psychological and behavioral outcomes from nine large-scale studies (N = 22,622). Across most sample sizes, tabular foundation models mat

---

### [472] Emergent Abilities of Tabular Foundation Models: From Tables, to Text, Images, and Robotics

**链接**: https://arxiv.org/abs/2611.38843
**作者**: Marcos V. Conde, Laura Fink, Olivier Grellier, Sri Ambati
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) now rival or outperform tuned gradient-boosted trees on standard tabular benchmarks, performing in-context inference in one forward pass after pretraining on millions of synthetic tables. Yet nearly all TFM research remains confined to tables. We explore new capabilities and applications of TFMs across four domains absent from pretraining: natural language, images, motion forecasting, and sensor-driven control. Because a deployed TFM standardises each column and averages over column permutations, it operates on numerical row geometry with no trained multimodal projector. Writing sentence embeddings, flattened pixels, motion histories, or LiDAR scans as columns lets one frozen checkpoint (TabH2O) reach 93.3% on IMDb and 100-shot MNIST, add +24 balanced-accuracy points on mixed text-and-tabular fraud detection, beat matched linear, tree, and neural baselines on motion forecasting and robot cloning, and steer a car from LiDAR. We also measure where transfe

---

### [473] ADAPT: Adapting Vision Foundation Models to Dermatology on a Single GPU

**链接**: https://arxiv.org/abs/2611.38005
**作者**: Hasan Can Sa\u{g}lam, Mustafa \"Ozen, Berrin Yanikoglu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Models pretrained on natural images often transfer poorly to visually distinct domains, and adapting them with masked self-distillation is costly because of multi-crop training. We introduce ADAPT, an efficient self-supervised domain adaptation pretraining framework, using dermatology imaging as a challenging testbed for domain shift. ADAPT uses a SwinV2 teacher-student architecture: the student learns from masked and augmented views, and an EMA teacher provides stable targets from an unmasked view. With only one global and one local crop and no projection heads, the objective combines masked token-level distillation with global representation alignment, enabling the model to learn from unlabeled dermoscopic and clinical images. Pretrained on a curated corpus of over 121,000 images from the ISIC Archive, ADAPT yields transferable representations. Compared with supervised ImageNet initialization and self-supervised baselines including SimMIM, iBOT, and DINOv3, ADAPT achieves the best av

---

### [474] FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation

**链接**: https://arxiv.org/abs/2612.02196
**作者**: Tianwei Shen, Aleksandr Efitorov, Zixi Liu, Daniel Zou, Soha Pouya, Stan Birchfield 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scene flow for embodied systems has to be precise, metric, and generalizable. Currently, no method achieves all three. We present FoundationFlow, a scene-flow model that, trained only on simulated data, performs strongly on out-of-distribution (OOD) benchmarks it was never trained on. To achieve this, we build the recurrent coarse-to-fine refinement over correlation volumes on top of frozen vision foundation models. To close the data gap in the missing regimes, we create the FoundationFlow Synthetic Dataset (FFSD), which covers robot manipulation and moving people. Together, this model and data let FoundationFlow predict each pixel's image motion and depth change directly, instead of the per-pixel rigid-body motion that previous methods estimate. The result is simpler and faster, with no loss in accuracy or generalization. To thoroughly evaluate the generalization of our model, we introduce a benchmark suite that covers domains including egocentric video, autonomous driving, robotics a

---

### [475] HydroFM: Toward a Hydrological Foundation Model through Process-Informed Adaptation

**链接**: https://arxiv.org/abs/2612.00328
**作者**: Yutong Bi, Xiaofeng Liu, Yuan Yang, Carson Dudley, Reiden Magdaleno, William S. Currie 等 (7 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliable streamflow prediction across diverse watersheds requires models that can generalize beyond the hydrological conditions represented in observational training data. Although time-series foundation models offer broadly pretrained temporal representations, their effective adaptation to hydrological prediction and generalization beyond observed basins remain open challenges. We present HydroFM, a step toward a hydrological foundation model that combines general-purpose temporal pretraining, hydrology-specific architectural adaptation, and process-informed training. Training combines uncalibrated SWAT+ simulations from 56,011 watersheds across the CONUS alongside streamflow observations from 590 CAMELS basins, gradually shifting toward observed data. We evaluate 14-day probabilistic streamflow forecasts on temporally held-out observations and 1,788 unseen basins. HydroFM performs comparably to a task-specific encoder-decoder LSTM on the temporal holdout but achieves much higher skil

---

### [476] Breaking Data Bottlenecks in Hyperspectral Remote Sensing: The OFA-HSI Dataset

**链接**: https://arxiv.org/abs/2612.00671
**作者**: Sirui Wang, Jiang He, Zhenghang Yuan, Shanwen Wang, Xin Sun, and Xiao Xiang Zhu
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hyperspectral remote sensing offers significant po- tential for Earth observation (EO). Its development remains con- strained by long-standing data limitations. Existing benchmark datasets are typically small and geographically restricted, while large-scale hyperspectral archives often lack reliable annotations and multimodal alignment. These limitations become increasingly critical in the era of foundation models (FMs), which rely on large-scale, diverse data for pre-training. Moreover, emerging multimodal and conditional generative paradigms further require structured semantic and language-level signals. This paper reviews the evolution of hyperspectral datasets and foundation models, identifying key data bottlenecks that limit current research. We argue that the lack of large-scale mul- timodal hyperspectral datasets remains a fundamental barrier. To address this issue, we propose the One-for-All Hyperspec- tral Image dataset (OFA-HSI), which integrates multi-resolution hyperspectra

---

### [477] Multitask Adaptation of World Model with Capabilities Retention

**链接**: https://arxiv.org/abs/2611.38492
**作者**: Zeyu Shen, Zheyuan Zhang, Yifan Yin, Jennie Si
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in world modeling have enabled generalist agents to learn diverse tasks across embodiments within a single model, suggesting a path toward foundation models for continuous control. However, joint training on all desired tasks is not always feasible, as limited resources constrain access to collected data and simulation environments at a given time. An important goal is therefore to adapt trained multitask agents to newly accessible tasks while retaining their existing capabilities. We propose MACR, short for Multitask world model Adaptation with Capability Retention, a framework for adapting a pretrained multitask world model to multiple continuous control tasks simultaneously. Given a short probing trajectory, our framework retrieves a task-relevant dynamics representation from the trained world model to initialize adaptation, enabling the agent to learn multiple new tasks efficiently. We adapt world-model weights by jointly optimizing for new-task learning and capabil

---

### [478] Beyond Perfect Noise Models: Robust Preference Optimization for Vision-Language Alignment

**链接**: https://arxiv.org/abs/2612.00564
**作者**: Faizul Rakib Sayem, Shahana Ibrahim
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Preference optimization has emerged as an effective approach for aligning foundation models with human preferences and mitigating hallucinations. However, existing methods often assume reliable preference annotations, overlooking the noise and ambiguity inherent in preference feedback. This challenge is particularly pronounced in multimodal settings, where preference errors may arise from visual ambiguity, language priors, and semantic confusion between candidate responses. While explicitly modeling preference corruption offers a principled approach to learning from noisy feedback, accurately characterizing the underlying noise mechanism remains challenging due to its complex and potentially instance-dependent nature. In this work, we propose a robust preference optimization framework for vision-language models (VLMs) that integrates explicit noise correction with adaptive noise-tolerant optimization, reducing reliance on the accuracy of the assumed corruption model. Experiments under 

---

### [479] Active Vision Transformers

**链接**: https://arxiv.org/abs/2611.39952
**作者**: Nicholas Fry, Shinjeong Kim, Maciej Lewandowski, Marwan Taher, Piotr Dudek, Paul H. J. Kelly 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To meet the tight latency and power constraints of edge devices, we propose Active Vision Transformers (aViTs), an architecture that can adapt pre-trained task-agnostic vision foundation models, such as DINO, to be more compute efficient via foveated tokenisation. We add a persistent lightweight spatial memory to accumulate dense scene features over time and show aViTs can accurately capture the features from a range of different teacher models. To our knowledge, we outperform all other active vision foundation models on 2D image tasks such as segmentation and depth prediction, with comparable/fewer FLOPs and only 22 hours of training on a single GPU. We show that an aViT can achieve results that are competitive with a full ViT-B/L encoder while being up to 10$\times$ computationally cheaper. We demonstrate our method with VGGT-Omega's encoder running in real-time 37 fps (iPhone 13). Project Page: https://www.shinjeongkim.com/avit/

---

### [480] Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings

**链接**: https://arxiv.org/abs/2611.41055
**作者**: Feijiang Li, Zizheng Jiu, Yuhua Qian, Jieting Wang, Liang Du
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Image-text models such as CLIP provide powerful pre-trained visual features that enable strong zero-shot transfer and have been widely adopted in unsupervised learning. However, for image clustering on specific datasets, representations extracted from foundation models are not always well-suited to the target data distribution, thereby limiting their effectiveness. To address this issue, we propose FSRC, a deep clustering framework that introduces a new paradigm of adapting pretrained representations to unlabeled data structures before optimizing cluster assignments. Specifically, FSRC introduces a Local Relation Encoder (CNN+GAT) to capture relational cues among image patches and generate local relational embeddings, which complement the global semantic embeddings extracted from foundation visual models. These two types of embeddings are integrated through a mutual distillation mechanism that jointly optimizes the global and local clustering heads using distillation, alignment, and en

---

### [481] A Smartphone Photoplethysmography Foundation Model for Multidimensional Health Assessment

**链接**: https://arxiv.org/abs/2612.01357
**作者**: Matt Whitehill, Ryan Young, Michael Fagundo, Sarah Melby, Eric Chen, Yash Mishra 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Photoplethysmography (PPG) foundation models have shown that a single physiological signal can encode broad health information. However, their pretraining has relied on wearable or clinical sensors. Here we present, to our knowledge, the first foundation model of smartphone camera PPG, pretrained on 539,372 measurements from 57,740 individuals. A single representation predicted 40 health outcomes spanning medical conditions, treatments, lifestyle and demographics. For six core cardiometabolic and kidney conditions, it outperformed a model of age, sex and body mass index and existing PPG foundation models, with a mean area under the receiver operating characteristic curve (AUROC) of 0.768 (95% CI, 0.754, 0.781) in held-out participants and 0.750 (0.711, 0.788) across the five available conditions in an independent test set excluded from model development. Discrimination was similar across skin tones (mean AUROC 0.764 for Fitzpatrick types 5--6 versus 0.776 for types 1--2) and smartphone

---

### [482] RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation

**链接**: https://arxiv.org/abs/2611.41507
**作者**: Yu Bai, Ziyi Bai, Ming-Ming Yu, Chaojie Li, Chaoyi Xu, Jintao Li 等 (10 人)
**来源**: cs.RO cs.AI cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite considerable advances in robotics and foundation models, there is still limited understanding of what data, representations, and architectures are necessary for general-purpose humanoid intelligence. Addressing this challenge requires studying humanoids as autonomous systems operating in realistic settings, rather than merely as collections of individually learned tasks. RoboNoid investigates scalable humanoid intelligence that meets the demands of dynamic real-world environments. Our approach is grounded in two complementary principles: reducing the constraints on data acquisition and reducing the reliance on precision and predictability during execution. The former motivates an RGB-centric approach to learning, making use of visual data that can be acquired at scale across diverse sources and embodiments. The latter calls for agents capable of adapting not only to unfamiliar environments and tasks, but also to noisy observations, imperfect execution, and their own mistakes. S

---

### [483] CoHiD: Confidence-Aware Hyperbolic Image-to-LiDAR Distillation for LiDAR Representation Learning

**链接**: https://arxiv.org/abs/2611.38061
**作者**: Kaushik Roy, Saimunur Rahman, Sutharsan Mahendran, David Hall, Sagun Singh Shrestha, Peyman Moghadam
**来源**: cs.CV cs.LG cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning robust LiDAR representations is critical for autonomous systems, yet dense 3D annotation is expensive and difficult to scale. Image-to-LiDAR distillation offers a scalable alternative by transferring semantic knowledge from pre-trained Vision Foundation Models without requiring annotated 3D data. However, existing approaches typically align corresponding image and LiDAR features in Euclidean space and treat visual supervision uniformly, despite substantial variation in semantic specificity and correspondence reliability. We introduce CoHiD, a confidence-aware image-to-LiDAR distillation framework that operates in hyperbolic space. Specifically, we embed cross-modal features in the unit Poincar\'e ball and use hyperbolic radial distance as a confidence proxy, emphasizing informative teacher signals while suppressing uncertain ones. We further perform distillation at three complementary scales. Pixel-to-point alignment transfers fine-grained visual information, superpixel-to-sup

---

### [484] Vision Transformers Need Separated Local and Global Information Processing

**链接**: https://arxiv.org/abs/2611.40443
**作者**: Mingze Ma, Ravi Garg, Simon Lucey
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-supervised vision transformers have become common foundation models for several applications. However, when trained at scale, these models suffer from degraded local feature representations, in which often uninformative image-background patches store global class information. While several interventions have been proposed to detect and alleviate this problem, the underlying mechanism responsible for the formation of these global tokens remains underexplored. In this work, we investigate the root cause of this information leakage from the global [CLS] token to local patch tokens. Our analysis identifies local patch tokens' direct readout of global [CLS] information through self-attention as one of the direct causes of this phenomenon. We show that direct [CLS] readout precedes the emergence of high-norm tokens and attention sinks. Preventing the readout can remarkably enhance the local feature quality of vision transformers. Simply removing the problematic pathway from corrupted pr

---

### [485] QDMAC: Query-Distribution Mask-Aligned Context for TabPFN

**链接**: https://arxiv.org/abs/2612.00821
**作者**: Sesank Vardhan Arepalli, Ujval Irrinki, Rakesh Kumar Surapani, Arun Morampudi, Praveena Padi
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models accept missing values, but their labeled context may remain fully observed when deployment batches have unavailable feature panels. We introduce the Query-Distribution Mask-Aligned Context (QDMAC), a training-free tabular prior-data-fitted network (TabPFN) transformation that aligns context masks with an unlabeled query batch. QDMAC uses query masks but never query values or labels, assigns masks within label strata to avoid label shortcuts, and requires one TabPFN call. Under heterogeneous panel dropout, QDMAC reduced log loss relative to native TabPFN on seven of eight datasets in a frozen confirmatory study (median gain 0.0491 nats; two-sided exact Wilcoxon p = 0.0234). A separately frozen independent-dataset replication study reproduced the result on 15 datasets from OpenML Curated Classification 2018 (OpenML-CC18): 12 of 15 gains were positive (median 0.0308 nats; p = 0.0103). A supporting claim that QDMAC recovered more than half of the improvement from 

---

### [486] EchoACE: Action-Centric Embodied Echocardiography Foundation Model

**链接**: https://arxiv.org/abs/2611.38584
**作者**: Teng Wang, Haojun Jiang, Jiaqi Yu, Chenxi Li, Diwen Wang, Yang Yue 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Embodied echocardiography, which aims to automate or assist with cardiac ultrasound scanning, requires multiple complementary capabilities: deciding probe movements, predicting their visual outcomes, inferring past probe motion, and evaluating scanning progress. All these capabilities share a common foundation in understanding the physical displacements, i.e., probe actions, between ultrasound views. However, existing foundation models are predominantly appearance-centric, organizing their latent spaces by visual similarity. In echocardiography, observations from the same probe pose can differ substantially due to cardiac motion, respiration, and imaging settings, while those from distant poses can appear similar. As a result, their latent spaces fail to preserve the physical proximity of ultrasound views. In this paper, we present EchoACE, a foundation model that moves beyond appearance-centric pretraining toward action-centric representation learning. The central idea is to reshape u

---

### [487] FireGround: Benchmarking Embodied Decision-Making in Dynamic Residential Fires

**链接**: https://arxiv.org/abs/2611.38438
**作者**: Weiqin Zu, Yujie Lu, Miao Li, Yifan Chen, Huiying Li, Yizhe Huang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Dynamic embodied environments such as residential fire scenarios challenge agents to interpret evolving visual observations and act promptly as hazards evolve. We introduce FireGround, an Unreal Engine~5 benchmark coupling local visual perception, fire suppression, and civilian evacuation in 3D residential environments. Smoke and illumination changes affect observations, suppression alters fire progression, and civilian health deteriorates with exposure, requiring agents to balance information gathering with timely intervention. Its five tasks vary observation scope, rescue objectives, and robot teams, with metrics tailored to these challenges. We also introduce FireAgents, a standardized agent architecture supporting symbolic and visual observations under single-robot and centralized or decentralized multi-robot control. Evaluations of proprietary and open-source foundation models reveal lower performance under visual observations in several settings and difficulties translating broad

---

### [488] MEROS: The More a ViT Sees, the Less Precise It Needs to Attend

**链接**: https://arxiv.org/abs/2611.40234
**作者**: Hao Yu, Feng Xue, Hui Wei, Guoying Zhao
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models rely on global self-attention for dense representations, whose quartic cost dominates the compute of high-resolution perception. Existing training-free acceleration methods either select tokens or average token groups, both introducing systematic attention bias. We find that high-resolution attention combines a sharp local peak with a far field that is diffuse yet dominant: holding most attention mass despite spreading it thinly across distant tokens. For this diffuse far field, inverse-rate-weighted random sampling yields an unbiased estimate that rivals even the best same-size key selection. We further prove that its error bound halves as the image side doubles. Building on this finding, we introduce MEROS, a training-free operator for replacing self-attention in pretrained models. It computes each query's local tile exactly and samples the far field at stratified positions. Since sampling is input-independent, all queries in a tile share the same far-field s

---

### [489] Less Is More: Semantic Curation of Earth Observation Data for Self-Supervised Learning

**链接**: https://arxiv.org/abs/2611.41412
**作者**: Guillaume Astruc, Nicolas Gonthier, Cl\'ement Mallet, Loic Landrieu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Earth-observation (EO) foundation models are pretrained on large satellite archives with substantial spatial redundancy. While these archives are often sampled using hand-designed geographic and metadata-based rules, they are rarely curated semantically, despite the success of this approach in computer vision. We investigate the impact of data curation on self-supervised EO pretraining and introduce GeoSelect, a simple, training-free semantic curation method tailored to EO. In a single pass over the features of a frozen EO foundation model, GeoSelect selects a fixed-size subset that promotes both global diversity, across observations, and local diversity, within each observation, measured from its patch features. To evaluate curation independently of the pretrained representation used for selection, we establish a common protocol in which a new model is pretrained from scratch on each selected subset and evaluated by linear probing across an array of classification and segmentation ben

---

### [490] TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks

**链接**: https://arxiv.org/abs/2612.00210
**作者**: Leo Segre, Yoad Tewel, Gal Chechik, Yuval Atzmon, Yoni Kasten
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rendering dynamic scenes from monocular video has attracted growing interest, driven by applications in AR/VR, egocentric perception, and embodied AI. The task is challenging, as it requires jointly recovering accurate geometry, motion, and appearance from a single moving viewpoint. Recently, pretrained foundation models for tracking and reconstruction have made remarkable progress on the first two, providing robust 3D geometry and dense correspondences across diverse environments. However, their outputs are point clouds, which lack the representation needed to render high-quality video. We present TracksTo4DGS, an architecture that closes this gap by decoupling scene geometry and motion from appearance. Rather than learning temporal dynamics from scratch through an ambiguous rendering loss, TracksTo4DGS leverages frozen foundation models to explicitly define the 3D trajectory of each Gaussian, while a dedicated Attribute Network learns only the remaining properties required for high-f

---

### [491] GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation

**链接**: https://arxiv.org/abs/2612.01998
**作者**: Xingyu Zhang, Yingjie Yin, Shihao Wang, Chenguang Ma
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive streaming video generation enables low-latency, long-horizon synthesis, but scaling on-policy training to foundation models is constrained by activation memory. Conventional multi-chunk backward retains a separate computation graph for every supervised chunk, so peak memory grows with the rollout length. We introduce GOCS (Gradient backpropagation of One Chunk for Streaming), a memory-efficient framework that separates full-window trajectory construction from gradient computation. GOCS first records a no-grad rollout, constructs a single full-window distribution-matching target, and then replays the trajectory in temporal order while immediately backpropagating each supervised chunk. Under stop-gradient inter-chunk transitions, exact cache replay, and fixed parameters during gradient accumulation, we prove that sequential chunk backward yields the same generator gradient as simultaneous full-window backward. This reduces peak generator memory from O(|G|M+C) to O(M+C) whi

---

### [492] Beyond Uniform Delays: Structured Memory for Nonlinear Vector Autoregressive Forecasting

**链接**: https://arxiv.org/abs/2612.00374
**作者**: Gonzalo Uribarri
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In nonlinear vector autoregressive (NVAR) models, uniform delay grids trade resolution against reach. Reorganizing the delay memory avoids this trade-off and gives more accurate, more compact models. Structured-memory NVAR (SM-NVAR) replaces the uniform delay grid and joint polynomial library of next-generation reservoir computing (NGRC) with log-spaced delay blocks and block-local polynomial features. A fast-slow experiment ($\sim$100$\times$ scale separation) shows its advantage over NGRC, especially for hidden-state reconstruction. On 95 chaotic systems from dysts, SM-NVAR has the lowest overall error among fifteen models, including zero-shot foundation models, and significantly outperforms NGRC models at short and intermediate horizons with 32% fewer features.

---

### [493] CATCH: Contact-Aware Trajectory Diffusion for Coupled Hand-Object Reconstruction from Egocentric Video

**链接**: https://arxiv.org/abs/2611.40662
**作者**: Sangjun Noh, Jongwon Kim, Dongwoo Nam, Donghyun Hwang, Kyoobin Lee
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reconstructing how two hands and a manipulated object move together in 3D is central to understanding hand-object interaction (HOI) and to transferring human manipulation to robots. For robots learning from human videos, the object trajectory is particularly important. While hand estimators already perform well, the object is often occluded by the hands and remains hard to track. Single-frame methods lose consistency when chained over a video. Generative trajectory priors keep the interaction plausible over time, but rely on separate object pose estimators or external contact labels to locate the object. These estimators ignore how hands and objects move together and often fail under such occlusion. We propose CATCH, a diffusion prior that locates the object in egocentric video without an object pose estimator, given the object template, camera trajectory and visible masks. Conditioned on frozen 3D geometry and appearance features from visual foundation models, CATCH refines an off-the

---

### [494] PedsFM: Learning Pediatric Trajectories at Native Physiological Resolution with a Hybrid Discrete-Continuous Architecture

**链接**: https://arxiv.org/abs/2611.40221
**作者**: Daniela Chanci, Baraa Abed, Mehak Arora, Henry P. Foote, Kush Narang, Noah Stanco 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electronic health record (EHR) foundation models leverage self-supervised learning to extract clinically actionable insights without task-specific labeling. However, existing models are primarily developed and validated in adults, often discretize continuous physiological measurements, and exclude dense signals such as vital signs. These limitations are particularly relevant in pediatrics, where numerical variables are strongly age-dependent and children remain underrepresented in machine learning research. We introduce PedsFM, a pediatric-specific, decoder-only generative foundation model that jointly represents discrete clinical events and continuous physiological measurements at their native numerical resolution through dedicated embedding pathways and dual prediction heads. PedsFM was pretrained on 65,228 hospitalizations involving pediatric intensive care unit admissions across three U.S. hospitals, comprising 237 million training tokens. We evaluated generative plausibility, zero

---

### [495] SAGE: Semantic-Aware Gesture gEneration from Multi-modal Encoders

**链接**: https://arxiv.org/abs/2612.02230
**作者**: Fahad Ahmad, Peter Eisert, Anna Hilsmann
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Co-speech gestures are essential for expressive virtual humans, yet generating semantically meaningful gestures, i.e.~the iconic, metaphoric, and deictic movements that convey aspects of spoken content, remains challenging. While recent methods generate convincing beat gestures, semantic gestures are underrepresented in motion-capture corpora and require language understanding that is difficult to learn from only a few dozen hours of paired speech-motion training data. We address semantic gesture generation from a representation-learning perspective. Instead of learning semantic representations solely from limited gesture corpora, we leverage pretrained speech and language foundation models and adaptively fuse prosodic and semantic cues for gesture synthesis. This improves gesture realism by 3.6% (Frechet Gesture Distance 0.55->0.53) over the state-of-the-art EMAGE baseline while preserving speech synchrony. Beyond semantic conditioning, we systematically investigate the role of the un

---

### [496] It's Not Too Late to Boost Your Latents: Semantic-Aware Decoding for Latent Generative Models

**链接**: https://arxiv.org/abs/2611.41864
**作者**: Giorgos Petsangourakis, Giorgos Sfikas, Ioannis Kakogeorgiou
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Latent diffusion models increasingly exploit semantic representations from vision foundation models to improve image generation. Yet models that jointly generate these representations alongside VAE latents discard them at decoding time, reconstructing images from the latents alone. We introduce semantic-aware decoding, which conditions the decoder on both representations while keeping the pretrained generator and latent space fixed. We further show that useful semantics need not be jointly generated: semantics extracted from a reconstruction and fed back to the semantic-aware decoder already improve generation, suggesting that conventional decoders do not fully exploit the information available in the latents. Building on this observation, we train a semantic projector that predicts semantics directly from the latents, extending semantic-aware decoding to models that generate only VAE latents without an additional reconstruction at inference. Experiments on ImageNet demonstrate improve

---

### [497] Reliable evaluation for small molecule machine learning

**链接**: https://arxiv.org/abs/2612.01328
**作者**: Leopold Brinkmann and Rayk Kretzschmar and Jonas A. Emmert and Gordan Prastalo and Alberto Dalla Tomba and Fleming Kretschmer and Sebastian B\"ocker
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-validation (CV) allows us to assess the generalizability of machine learning models for small molecule property prediction. Yet, checking whether evaluation results carry over to the target application domain is non-trivial. We introduce a method for comparing any CV split of small molecules against any chosen domain of application. We find that existing splitting methods produce test sets far from the application domain and are prone to data leakage. Next, we introduce a new splitting method based on Maximum Common Edge Subgraph (MCES) distances, and show that resulting CV splits align much better with the application domain of biomolecules. We evaluate five baseline and nine foundation models on different splits, and find that the strongest baseline consistently outperforms all but four of the foundation models on commonly used experimental datasets. All models show a drop of about 0.06 and 0.1 AUROC for MCES splits, indicating that previous splits substantially overstate real-

---

### [498] Gravis: Embodied-Native Pretraining for Generalizable World Action Models

**链接**: https://arxiv.org/abs/2611.40617
**作者**: Shuhe Huang, Hengkai Tan, Gang Yue, Chendong Xiang, Zeyuan Wang, Xiaolong Liu 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Building embodied-native foundation models requires learning both physical dynamics and executable behavior. However, general-purpose video pretraining prioritizes content generation over embodied interaction, while heterogeneous embodiments, action spaces, and camera configurations complicate joint embodied learning. To address these challenges, we introduce Gravis, a two-stage embodied-native pretraining framework that learns visual interaction priors from curated real-world videos and grounds them in executable actions through unified learning from aligned heterogeneous embodied experience. First, we train Gravis-Video from scratch on real-world videos curated for physical continuity and enriched with robot manipulation and egocentric human interactions. We then construct Gravis-WAM and align heterogeneous human and robot data through native multi-view modeling, unified action representations, and explicit embodiment conditioning, retaining the spatial and embodiment-specific contex

---

### [499] From Frozen Features to Gaussian Token Spaces: Gradient-Free Kernel Prediction for Earth Observation

**链接**: https://arxiv.org/abs/2611.38700
**作者**: Dominik J. M\"uhlematter, Philip Janz, Xue Xia, Konrad Schindler, Helge Aasen, Mehmet Ozgur Turkoglu
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To make use of Earth observation (EO) foundation models, users must train a task-specific decoder, and often also fine-tune the foundational encoder for their task. This adds computational cost and can lead to overfitting when labeled examples are scarce. We propose an alternative way to employ pretrained foundation models: we show that one can, without any gradient-based optimization, reorganize the geometry of the pretrained feature space such that it becomes decodable with elementary predictors. Using ideas from self-supervised feature learning, we warp the feature space to give it an isotropic Gaussian distribution, and show that in this transformed space accurate predictions can be made with simple kernel-based prediction. The principle generalizes across different EO foundation models and makes it easy to integrate additional features such as DINOv3 as well as classical handcrafted spectral descriptors. Our approach is computationally very cheap and takes only a few minutes to se

---

### [500] Gen3DOrient: Generative Modeling of 3D-Structured Latents for Object Orientation

**链接**: https://arxiv.org/abs/2611.39378
**作者**: Zhiyuan Zhang, Guofeng Zhang, Jieneng Chen, Adam Kortylewski, Alan Yuille, Xingrui Wang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Analysis-by-synthesis has long been a fundamental approach to 3D perception, enabling geometric reasoning by rendering and comparing hypotheses against visual observations. However, its reliance on explicit 3D representations and rendering assumptions has limited its applicability to diverse, unseen objects. Recent advances in visual foundation models and generative modeling offer an opportunity to revisit this classical paradigm. In this paper, we propose Gen3DOrient, a generative approach to 3D object parsing through canonically aligned, 3D-structured latents. Instead of directly predicting geometric annotations, Gen3DOrient learns canonical 3D feature volumes from multi-view images through differentiable feature rendering supervision. Then we train an image-conditioned flow matching model to generate these representations from a single image. The resulting latents enable analysis-by-synthesis in feature space, where object orientations are inferred through render-and-compare optimiz

---

### [501] Conditional Projective Scenario Systems for Long-Horizon Joint Forecasting

**链接**: https://arxiv.org/abs/2612.00100
**作者**: Anurup Naskar, Pritthijit Nath, Paramita Koley, Niloy Ganguly
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern time-series foundation models (TSFMs) can estimate value distributions at individual future time steps, but these marginals do not specify which values are likely to occur together. This matters for quantities such as the future maximum, maximum one-step change, or time spent above a threshold, which depend on the complete forecast trajectory. In this study, we introduce the Conditional Projective Scenario System (CPSS), which transforms marginal forecasts from a frozen TSFM (TimesFM-2.5) into 64 weighted complete trajectories. CPSS first represents broad future alternatives and then introduces finer variations while preserving exact shared prefixes within each terminal forecast. When the forecast is truncated, identical prefixes merge and their probabilities are summed. Across eight datasets, CPSS achieves increasing gains over a closely matched 64-trajectory baseline as the forecast horizon grows. On a separate 12-domain, 128-step benchmark, CPSS reduces complete-trajectory er

---

### [502] LFM3 Technical Report

**链接**: https://arxiv.org/abs/2612.00514
**作者**: Mayank Agarwal, Rouzbeh Amin Tafreshi, Alexander Amini, Ishwarya Ananthabhotla, Farris Atif, Mihir Bafna 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present LFM3, the third generation of Liquid Foundation Models: a family of natively multimodal models designed to run on phones, laptops, robots, and other edge devices. The first release contains six 2B-class models built on a single pre-trained backbone: models for local agents, vision, speech, joint audio-visual understanding, and fast decisions in pipelines. We used automated hardware-in-the-loop search to design the backbone together with three new multimodal components. The Liquid vision encoder matches the accuracy of the Qwen3.5-2B vision encoder at 2.2x lower compute, a causal audio encoder processes speech while the user is still talking, and the LiquidCodec speech codec decodes at 87x real time on a single CPU thread. The backbone combines gated short convolutions with sliding-window and global attention, so only a quarter of its layers keep a cache that grows with context. The backbone is pre-trained on 22T tokens, with the context window extended to 256K tokens. The te

---

### [503] WASD: Writing Agents Steer Dreams

**链接**: https://arxiv.org/abs/2612.02446
**作者**: Xi Lin, Zhixu Li, Wenqian Zhang, Zhenghao Ni, Dayong Fang, Jiachen Li
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface for agents to reliably steer the RFM. We introduce Writing Agents Steer Dreams (WASD), which steers a World Action Model (WAM) by selectively rewriting its imagined future. This interface works across WAMs, improving recovery success by 15.3% absolute over the same correction in language. WASD has two variants: WASD-Zero and WASD-Tune. In WASD-Zero, the agent reads and edits predicted futures once before and once during execution, without retraining. On LIBERO-Recover, it raises OpenWAM from 52.2% to 67.0% and Cosmos from 42.7% to 61.4%, matching oracle guidance with over 40 times fewer tokens than an agent harness. However, even with oracle guidance throughout execution, some failures remain unresolved, suggesti

---

### [504] S3AL: Scaling 3D Hand-Object Annotation for Mesh-Free Learning

**链接**: https://arxiv.org/abs/2611.38666
**作者**: Weibo Li, Yuchen Deng, Sipeng Zheng, Ziheng Xi, Wanpeng Zhang, Zongqing Lu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning from human experience is central to embodied foundation models, yet requires accurate 3D hand-object interaction (HOI) annotations. Existing methods struggle with in-the-wild videos due to inaccurate reconstruction, costly optimization, or expensive agentic pipelines. We present S3AL, a framework aiming to Scale 3D hand-object Annotation for mesh-free Learning, which recovers dense 3D labels from monocular videos at over 10x lower annotation cost than prior methods. S3AL integrates pretrained hand, depth, and mesh priors with VLM-based verification for metric-scale estimation and pose selection, followed by contact-aware optimization, VLM filtering, and temporal refinement. It outperforms depth-assisted pose trackers and monocular HOI methods across all evaluated metrics, resulting in significantly higher quality while substantially reducing the cost. Using S3AL, we annotate over 1M in-the-wild frames to train a feed-forward predictor of mesh-free, object-centric 3D representa

---

### [505] Weaving 3D Physics and Property Models on a Self-Improving Molecular Loom

**链接**: https://arxiv.org/abs/2611.38107
**作者**: Shangqian Chen, Guojiang Zhao, Zeng Yu, Jiankun Wang, Hongshuai Wang, Zhifeng Gao 等 (7 人)
**来源**: cs.AI q-bio.BM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models for 3D molecular generation, property prediction, and interatomic potentials have matured rapidly as standalone artifacts. Yet translating them into industrial discovery pipelines remains difficult: teams rely on black-box predictors that cannot be retrained per campaign, out-of-distribution surrogate errors trigger reward hacking in reinforcement learning, and point-cloud generators suffer cross-scale gradient interference and charge artifacts. Here we introduce Loom, a composable framework weaving reusable property predictors, hot-swappable interatomic potentials, and 3D generators into a physics-grounded recursive self-improvement loop without modifying external predictor weights. First, a unified asset protocol and declarative critic bus mount differentiable 3D networks, QSAR ensembles, chemistry rules, and force fields behind applicability-domain and mechanical strain gates. Second, a heteroscedastic Gaussian-process atlas separates generator dispersion from epis

---

### [506] VGGT-Long++: Optimize Scale, Align Geometry, and Adapt Online for Globally Consistent Long-Sequence 3D Reconstruction

**链接**: https://arxiv.org/abs/2611.41137
**作者**: Rui Xu, Kai Deng, Siyuan Gao, Yigong Zhang, Jin Xie
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Extending feed-forward foundation models to long-sequence 3D reconstruction typically relies on registering adjacent overlapping chunks reconstructed independently. However, the same images may yield inconsistent geometric predictions across chunks, causing drift and degrading global reconstruction quality during sequential registration. VGGT-Long mitigates this issue through loop constraints and global Sim(3) optimization. Yet adjacent registration constraints still rely on local overlaps, while joint Sim(3) optimization may allow scale and pose errors to compensate for one another. A single similarity transformation also cannot fully resolve geometric discrepancies between chunks. Motivated by these observations, we propose VGGT-Long++, which extends this framework toward globally consistent long-sequence 3D reconstruction. Specifically, scale-wise graph optimization exploits long-range scale constraints from jointly reconstructed keyframe chunks to refine the registration chain of l

---

### [507] LoopVGGT: Training-Free Looped Vision Geometry Transformers

**链接**: https://arxiv.org/abs/2611.38227
**作者**: Yifei Liu, Jiahui Sun, Huaxi Huang, Hongjie Zhang, Xiao Sun, Zhihang Zhong
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can the geometric predictions of pretrained feed-forward models be improved without retraining or fine-tuning? We investigate training-free looped inference across five geometric foundation models: VGGT, Pi3, Depth Anything~3, MapAnything, and VGGT-$\Omega$. We introduce LoopVGGT, an architecture-aware framework that replays a contiguous block window with damped updates while preserving each backbone's native computation graph, including paired within-view and cross-view attention, specialized or scale tokens, and dense head interfaces. For VGGT, we further incorporate a dual-stream cache update so looping extends to windows containing intermediate DPT readout layers. Across nine static and dynamic benchmarks with one fixed configuration per model, looped inference yields broad aggregate improvements and substantial dataset-level gains, raising VGGT's HiRoom reconstruction F1 from 53.79 to 60.43 and improving all reported reconstruction metrics for MapAnything. We further characterize 

---

### [508] iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation

**链接**: https://arxiv.org/abs/2612.00389
**作者**: Miguel Rojas and Mauricio Araya
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo, Gazebo, and real-world environments, we validate our pipeline through a single-arm proof-of-concept in MuJoCo. By providing a low-cost VR teleoperation interface, our system enables the generation of contact-rich, action-contingent datasets. The framework seamlessly captures proprioception, active gaze, and tactile feedback, formatting them directly for training state-of-the-art Vision-Language-Action (VLA) models. By acting as a bridge between human instructional scaffolding and foundation models, iCub-LeRobot provides the cognitive robotics community with the foundational tools to study sensorimotor learning and the future emergence of c

---

### [509] ForensicJev: Adapting Jev-style decision models for image forgery detection and source attribution

**链接**: https://arxiv.org/abs/2611.41318
**作者**: Yaqi Li, Yabin Wang, Xiaopeng Hong
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper introduces ForensicJev, the first Jev-style framework to unify image forgery detection and source attribution. We formulate both tasks as choice tasks, casting forgery detection as binary choice and source attribution as variable-length multiple choice. Under this unified formulation, the backbone parameters and classification head are shared across both tasks. To prevent candidate-position bias, we design a candidate shuffling mechanism during training. We further construct a benchmark for forgery detection and source attribution covering 85 forgery sources. On this benchmark, ForensicJev outperforms specialist detectors and performs on par with or surpasses visual foundation models across both tasks, achieving the highest detection average precision of 97.39% and the highest 85-way source attribution accuracy of 62.32%.

---

### [510] AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training

**链接**: https://arxiv.org/abs/2612.02354
**作者**: Akshat Choube, Mohsen Sharifi Renani, Meysam Ghaffari, Junda Wang, Varun Mishra, Carlos Morato
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must operate under practical deployment constraints common in healthcare, including restricted internet access, reliance on open-source tooling, fixed computational budgets, and the need for reproducible experimentation. We present AutoCon, a multi-agent framework for autonomous post-training that separates experiment proposal, budget admission, execution, and diagnosis while preserving the ability to implement open-ended methods. Within this constrained setting, we compare three autonomy regimes under a common five-hour wall-clock budget: an unconstrained coding-agent baseline, literature-open AutoCon-OE, and template-based AutoCon-T. We evaluate a Sparse-EHR mixture-of-experts model for longitudinal ICD-code prediction on MIMIC-IV, running for each target metric (macro $F_1$, precision, and recall). AutoCon-T achieves the highest mean result

---

### [511] Fine-Tuning GridSFM Efficiently: Low-Rank Adaptation of Neural Surrogates for AC Optimal Power Flow

**链接**: https://arxiv.org/abs/2612.01088
**作者**: Ninad Sonawane, Abhey Kalia, Shireen Kudukkil Manchingal
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Grid foundation models offer reusable representations for power-system optimization, but deploying them across diverse networks requires affordable adaptation. Full fine-tuning updates the entire model for each specialization, creating a barrier to maintaining models for many grids. We investigate low-rank adaptation (LoRA) as a parameter-efficient fine-tuning alternative, using GridSFM-Open as a case study. On a 6,470-bus benchmark, the tested LoRA adapters train only 0.94-3.65% of the resulting model's parameters and reduce mean generation-cost error by approximately 60% relative to the frozen pretrained model, with gains extending to held-out contingencies. These findings show that substantial per-grid improvement is possible through small parameter updates and support a shared backbone with grid-specific adapters as a promising route toward real-world deployment.

---

### [512] Video models are in-context learners

**链接**: https://arxiv.org/abs/2611.40122
**作者**: Andreas Hochlehnert and Thadd\"aus Wiedemer and Paul Hayes and Thomas Kipf and Been Kim and Robert Geirhos
**来源**: cs.CV cs.AI cs.LG cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The transition from zero-shot prompting to few-shot in-context learning was an important milestone in the rise of large language models as general-purpose foundation models. We show for the first time that off-the-shelf generative video models (Gemini Omni 1.1, Seedance 2.5) are in-context learners too, requiring no weight updates, adapters, or architectural changes. Our findings are threefold: (1) Video models can leverage in-context examples to beat zero-shot performance across a wide variety of spatiotemporal prompt formats. (2) Across many tested computer vision and reasoning tasks, error rates systematically decrease with more in-context examples. (3) On a controlled task, in-context learning and best-of-N sampling are super-additive: more examples in context make inference-time scaling increasingly effective. Our findings reveal a deep parallel between frontier language and video models: the ability to infer patterns from in-context examples. This convergence raises a broader que

---

### [513] Tabular Selective Attention

**链接**: https://arxiv.org/abs/2612.02222
**作者**: Rohith Saai Pemmasani Prabakaran, Daniel De Dios Allegue, Nour Shaheen, David Holzm\"uller, Madelon Hulsebos
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) predict each test row by attending over a context of labelled training rows, so a prediction is only as good as the set of rows attention averages over. While these models perform well in low-data regimes, current state-of-the-art models employ context curation to generalize over larger datasets. Existing curation methods either sharpen attention with a temperature or shrink the context with nearest-neighbour retrieval. We prove that temperature scaling faces an inherent trade-off: a single scalar must balance suppressing the uninformative tail against preserving the attention mass over the entire informative set. Retrieval avoids this trade-off by explicitly selecting which samples enter the context in the first place. Yet in doing so, it uses row similarity as a proxy for the attention that the model would assign to each row. We address the limitations of both curation types with a new model-agnostic mechanism: Tabular Selective Attention (TSA). TSA l

---

### [514] Large Language and Vision-Language Models as World Models: A Survey

**链接**: https://arxiv.org/abs/2612.00190
**作者**: Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam, Md Rizwan Parvez
**来源**: cs.LG cs.CL cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence. This review surveys Large Language Models (LLMs) and Vision-Language Models (VLMs) not merely as text or vision processors, but as predictive systems capable of modeling state, causality, and dynamics. We organize the literature with a dual taxonomy: a theoretical taxonomy covering pixel-space generative simulators, latent-space predictive architectures, neuro-symbolic and code-coupled models, autoregressive foundation models, and hybrid mixtures of world models; and an application taxonomy covering autonomous driving, embodied robotics, interactive simulation and gaming, and social and agentic simulation. Synthesizing recent works, we conclude that although autoregressive transformers exhibit emergent topological and causal reasoning, robust physical world modeling requires moving beyond next-token prediction toward h

---
