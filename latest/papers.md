# 📑 论文索引 - 2026-12-11

共 259 篇论文

---

### [1] CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis

**链接**: https://arxiv.org/abs/2612.15808
**作者**: Jingfeng Pan, Manuel Sch\"urch, Guoye Guan
**来源**: q-bio.QM cs.LG
**匹配关键词**: LLM, Large Language Model, Multimodal Large Language Model
**相关性评分**: 11.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a short window of a cell's history (cell size, age and reporter-based gene expression assigned by cell identity) as text, optionally adds an image of the cell, extracts frozen embeddings from Gemma 3 4B and trains lightweight predictors on them. Using cell-resolved time-lapse data from one wild-type embryo and five cell-level train-test splits, we evaluated prediction of terminal fate, time to division and future measurements. Given the same measurements, CellDev-LLM performed comparably to the best conventional baselines: averaged over the five splits, its seven-class fate accuracy was 73.9% (baseline, 73.0%) and its mean absolute error for time to division was 5.50 time points (baseline, 5.55). Adding a segmented image raised fate accuracy to 79.3%. For both tasks, adding 

---

### [2] LLM-MINE: Large Language Model based Alzheimer's Disease and Related Dementias Phenotypes Mining from Clinical Notes

**链接**: https://arxiv.org/abs/2603.13673
**作者**: Mingchen Shao, Yuzhang Xie, Carl Yang, Jiaying Lu
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [3] SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale

**链接**: https://arxiv.org/abs/2612.14240
**作者**: Haobo Yuan, Yueyi Sun, Yujing Wang, Ceyuan Yang, Haodong Duan, Xin Zhang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pixel-level abilities let a multimodal large language model (MLLM) perceive and refer to image regions. SAMTok shows that two discrete tokens can represent an object, enabling an unchanged MLLM to learn region understanding and mask generation through next-token prediction. However, its tokenizer requires mask inputs, its training data provide limited dense grounded descriptions, and balancing region understanding with mask generation remains challenging. We present SAMTok-v2 with four significant improvements: (1) A flexible-prompt object tokenizer maps point, box, and mask prompts to a shared two-token representation. (2) DenseWorld-v2 annotates 11.2M SA-1B images with object masks and dense captions linked through phrase-to-object associations. We use these interleaved text and object tokens for mid-training with general VQA replay. (3) Post-training constructs experts for segmentation, region captioning, dense grounded captioning, and VQA. Cold-start SFT on expert-generated respons

---

### [4] Graph-grounded LLM Agent for Self-evolving Analog Testbench Generation

**链接**: https://arxiv.org/abs/2612.14480
**作者**: Jiayi Tu, Jindong Tu, Baofu Han, Meng Zhang, Guoqing Li, Zushuai Xie 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated analog testbench generation remains a critical bottleneck in circuit verification, as existing approaches struggle to reconcile generation flexibility with verification completeness. We propose a graph-grounded large language model agent for self-evolving analog testbench generation. The framework constructs a hierarchical graph representation that integrates circuit structure and verification semantics, and formulates testbench generation as a finite-horizon Markov decision process to preserve verified progress during simulator-guided revisions. It further accumulates verification experience and transfers compatible decision priors across circuits, enabling continuous improvement without parameter updates. Experiments with six historical circuits and 32 distinct test circuits across three large language model backends demonstrate an average verified key performance indicator coverage of 76.42% within a budget of five model calls, outperforming the strongest independent basel

---

### [5] ReForge: LLM-Guided Redesign of High-Strength Steels for Lower Raw-Material Cost

**链接**: https://arxiv.org/abs/2612.15802
**作者**: Chijung Park, Achuth Chandrasekhar, Amir Barati Farimani
**来源**: cs.LG cond-mat.mtrl-sci
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ultra-high-strength steels are essential for defense and aerospace applications, but their high material costs limit broader use. Redesigning existing alloys for lower cost while retaining mechanical performance typically requires iterative experimentation and costly simulations. Machine learning has increasingly been applied to property prediction, inverse design, and agentic workflows, but these capabilities are largely developed separately, with predictors and optimizers confined to predefined data and search spaces and their combined reliability under-examined. We therefore present ReForge, a framework that couples these capabilities to redesign an existing steel for lower raw-material cost while retaining its mechanical properties. ReForge uses a large language model to define composition and processing search regions, within which a multi-objective optimizer finds candidates evaluated by a learned property predictor. To account for predictive uncertainty, the framework optimizes 

---

### [6] How to Train a Frontier LLM-based ASR Model

**链接**: https://arxiv.org/abs/2612.15931
**作者**: Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin, Loren Lugosch, Zijin Gu, Tatiana Likhomanenko
**来源**: cs.CL cs.SD
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning (RL). Yet progress in state-of-the-art (SoTA) ASR models is almost exclusively documented through technical reports that omit many training and ablation details, leaving it unclear which decisions drive frontier performance. To address this gap in the literature, we build one such system end to end: CTC pre-training of the acoustic encoder, SFT of an adapter and language model decoder, and RL post-training of the decoder with GRPO. At each stage, we ablate and sweep the design space, reporting which architecture and training choices improve or degrade word error rate. The resulting model achieves SoTA performance on English ASR among competing systems in the 1-billion-parameter class.

---

### [7] TFPP-LLM: Temporal-Frequency Poly-Scale Patching for LLM-Based Topology-Agnostic Mobile Traffic Forecasting

**链接**: https://arxiv.org/abs/2612.16676
**作者**: Xintong Wang, Haihan Nan, and Ruidong Li
**来源**: cs.LG cs.NI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Capacity planners that do not own the underlying network, such as operators sharing base stations and virtual operators, must forecast traffic from aggregated histories, while topology, routing relationships, and base-station metadata are withheld. Under this topology-agnostic regime, a forecaster must capture multi-scale variation and periodic structure from topology-free inputs. Existing forecasters, however, either model temporal patterns at different resolutions or combine frequency representations without aligning local temporal-frequency structures across scales or exploiting communication-domain context. We present TFPP-LLM, a large language model (LLM)-based forecaster that constructs matched temporal and spectral patches at multiple sub-daily scales and integrates them through temporally queried hybrid attention with cross-branch alignment. Reprogramming attention maps the fused representations through vocabulary-derived latent prototypes to produce numerical tokens in the LLM

---

### [8] FleetClaw: An LLM-integrated coordination layer to increase operator situational awareness for heterogeneous robotic fleets with multimodal data sources

**链接**: https://arxiv.org/abs/2612.16809
**作者**: Rabea Rogge, Ahmed Abdelgayed, Erik Liu, Markus Fossdal, Awa Tendeng, Karoline Barstein 等 (8 人)
**来源**: cs.RO cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To understand the ocean on a global scale, its vastness and complexity call for coordinated robotic fleets capable of gathering and interpreting diverse data streams in real time. Such heterogeneous fleets combine not only different types of vehicles but also multimodal sources of data. However, human operators are still in the loop to meaningfully combine the information for situational awareness as a basis for decision-making at all levels, from path-planning to mission assessment. This work proposes a coordination framework integrating large language models to raise the abstraction level of human involvement. We present a dual-layer architecture: (a) a coordination layer that synthesizes vehicle states and sensor data into a unified fleet representation, and (b) a retrieval-augmented orchestration layer centered on large language model agents that integrate fleet and context data sources and apply signal temporal logic verification to proposed missions. Together, these layers are de

---

### [9] Towards Training Compact Encoders on Large Language Model Annotated Labels to Check Disclosures in Financial Reports

**链接**: https://arxiv.org/abs/2612.14819
**作者**: Max Hahnb\"uck, Tobias Deu{\ss}er, Cong Zhao, Christian Bauckhage, Rafet Sifa
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When auditors review the notes to a German annual financial statement, they check each statutory disclosure duty of the Commercial Code (HGB) against the text of the report. We describe a pipeline that uses large language models (LLMs) offline, to write the list of duties and to label which report elements satisfy which duty, and then trains a compact sentence encoder that does the matching at inference time without any LLM calls. From the third book of the HGB we derive a 646-item checklist through LLM generation, validation and cross-model review. GPT-4.1 then labels 23,225 elements from 65,221 parsed Bundesanzeiger paragraphs and tables against the 101 notes-related duties, separating complete (strong) from partial (weak) matches. On this data we compare ten multilingual encoders under a common protocol. Untuned encoders do worse than a constant prediction of the five most frequent duties. TSDAE pretraining with a GPT-2 decoder raises every encoder above that baseline, and supervise

---

### [10] LLM-Human Agreement in AES: A Meta-Analysis of Studies Using TOEFL11

**链接**: https://arxiv.org/abs/2612.17029
**作者**: Hongli Li, Che-Han Chen, Chiho Young-Johnson, Soyoung Lim, Yali Feng, and Kevin Fan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reported agreement between large language model (LLM) scores and human ratings in automated essay scoring (AES) varies substantially across studies, which differ in educational contexts, writing tasks, datasets, scoring rubrics, prompting strategies, model types, and agreement metrics, etc. To improve comparability, this meta-analysis focused on studies using the TOEFL11 corpus and reporting quadratic weighted kappa (QWK). A systematic search of published and unpublished studies from January 2022 to August 2026 identified 12 eligible studies contributing 91 QWK estimates, of which 89 were retained after excluding two outliers. A three-level meta-analysis yielded a pooled QWK of .572, with substantial heterogeneity both between and within studies. Moderator analyses indicated that fine-tuning, adaptation procedures, and newer-generation models were significantly associated with higher agreement, whereas chain-of-thought prompting was associated with lower agreement. Implications for aut

---

### [11] Decoupling Seeking from Reasoning for Streaming Video Understanding

**链接**: https://arxiv.org/abs/2612.14518
**作者**: Yupei Guo, Zongshang Pang, Mayu Otani, Junhao Chen, Zhiqian Yang, Yuta Nakashima
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A streaming video assistant must answer questions about the past (reactive queries) and respond when a certain event occurs (proactive queries), under a limited inference budget. Both types of queries share the same intermediate goal of spotting relevant evidence in the video stream. Nevertheless, prior work mostly handles them with separate pipelines, because the evidence for a reactive query already exists when the query arrives, whereas the evidence for a proactive query has yet to appear. Reactive methods therefore keep a memory of the past, and proactive methods train or prompt a model to decide when to respond. We present BiSeek, a lightweight and training-free framework that decouples evidence seeking from reasoning: one frozen multimodal embedder seeks the evidence for both kinds of query, and a frozen multimodal large language model (MLLM) reasons over it. For a reactive query, the embedder retrieves the past frames that best match the query, and the MLLM answers in one call f

---

### [12] Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.16188
**作者**: Qingquan Zhang, Biao Liu, Zheng Tan, Wenxing Lan, Zhongxiang Dai, Bo Yuan
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model-based multi-agent systems (LLM-MAS) improve reasoning through structured exchanges of answers, critiques, and revisions, with communication topologies determining how information flows among agents. Final-answer accuracy remains the ultimate task objective, but it is a coarse signal for topology discovery: topologies with similar accuracy can differ in their tendencies to preserve correct upstream group decisions and recover from erroneous ones during inter-agent communication, revealing complementary strengths that accuracy alone obscures. To quantify these behaviors along LLM-MAS communication trajectories, we introduce two fine-grained process metrics: Truth Retention (TR) and Error Correction (EC). Bi-objective optimization over TR and EC yields an empirical Pareto-frontier set of communication directed acyclic graphs (DAGs) with distinct retention--correction profiles. We theoretically show that selecting from a complementary DAG set can yield higher final acc

---

### [13] LLM-Powered Intrusion Detection Systems for Unmanned Aerial Vehicles

**链接**: https://arxiv.org/abs/2612.15196
**作者**: Cong Chi Nguyen, Tuan-Cuong Vuong, Mai Xuan Trang, Huan Vu, Vu-Duc Ngo, Thien Van Luong
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In recent years, many machine learning and deep learning based intrusion detection systems (IDS) for Unmanned Aerial Vehicle (UAV) networks have been proposed. However, most of these models require large labeled datasets to achieve high performance and struggle to adapt to unseen threats. To address these challenges, our research introduces a novel approach by an instruction-tuned large language model (LLM) for UAV intrusion detection. To the best of our knowledge, this represents the first application of parameter-efficient instruction-tuning for multi-class attack classification on the real-world UAV-ID dataset. To achieve this, we serialize tabular network traffic data, which includes denial-of-service, Replay, Evil Twin, and false data injection threats into descriptive text prompts. These prompts are used to instruction-tune LLM, creating a novel LLM-IDS framework. The resulting LLM-IDS system shows strong data efficiency, achieving an 84.54% F1-score when fine-tuned on a limited 

---

### [14] Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups

**链接**: https://arxiv.org/abs/2612.15369
**作者**: Di Zhu, Zihan Chen, Lei Nico Zheng
**来源**: cs.CL cs.AI cs.LG cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent w

---

### [15] Agreement and Run-to-Run Stability of LLM-Generated Programming Skill Profiles: An Exploratory Study

**链接**: https://arxiv.org/abs/2612.13930
**作者**: Rubaiya Tarannum Mrittika, Md. Saif Mahamud, Anika Tabassum, Marzan Binte Abid, Md. Fahim Arefin
**来源**: cs.CY cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning analytics systems need reliable learner profiles to guide instructional support, but the agreement and consistency of large language model (LLM) skill estimates remain unclear. We compared three LLMs using first-attempt responses from 69 students to 64 programming problems across seven voluntary programming contests and a 12-skill Q-matrix. Each model generated mastery scores in five separate sessions, and the cell-wise medians were compared with aggregated DINA estimates for 720 student-skill pairs. DINA served as a model-based reference, not verified ground truth. Agreement was limited (Lin's CCC = 0.277-0.354), with mean absolute errors of 13.18-14.58 percentage points. A constant DINA-median baseline had lower error (9.01), showing why simple baselines matter when mastery is imbalanced. Across repeated runs, 10-34% of student-skill pairs crossed the 50% mastery threshold. The results show disagreement and variation across runs under one prompting protocol, but do not estab

---

### [16] Beyond Mask Confidence: Independent Multimodal Verification for Language-Grounded Segmentation

**链接**: https://arxiv.org/abs/2612.13964
**作者**: Parsa Esmaeilkhani, Longin Jan Latecki
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-calling agents depend on visual predictions for downstream reasoning and action, yet language-grounded segmenters can return confidently incorrect masks, including masks of the wrong object. This creates a verification problem at deployment: determine whether a candidate mask accurately covers the intended object without access to ground truth. We introduce an independent multimodal large language model (MLLM)-based auditor that estimates mask IoU from the image, referring expression, and candidate mask alone, without generator-specific information. On actual segmentation-model outputs, our task-trained 7B auditor outperforms native confidence scores, learned baselines, and general-purpose MLLMs used as zero-shot IoU judges. We further show that explicitly supplying a grounding signal derived from the original backbone's language-conditioned attention improves verification beyond fine-tuning alone. Trained on masks from a single segmentation model, the auditor also generalizes wit

---

### [17] DecodingTrust-Lab: A Unified Red-Teaming Platform for Scientific LLM Agents

**链接**: https://arxiv.org/abs/2612.14029
**作者**: Yang Zhang and Chengquan Guo and Qichang Liu and Bo Li
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Model (LLM) agents become capable of carrying out complex scientific tasks with tools, they also raise the potential risk of misuse, such as falsifying research records or helping proliferate controlled substances. Existing evaluations of scientific agents are inadequate in either incomplete risk taxonomies, unrealistic environments, or weak adversaries. To bridge this gap, we introduce DecodingTrust-Lab (DT-Lab), a unified red-teaming platform and benchmark for evaluating the risks of scientific agents in chemical, biological, radiological, and nuclear (CBRN) domains. DT-Lab serves 113 real open-source scientific tools to the agent through Model Context Protocol (MCP) servers, derives a four-dimensional risk taxonomy including 221 real-world policy items, and instantiates it with 612 expert-reviewed low-specificity tasks and 423 high-specificity variants grounded in real database queries. We further develop an adaptive red-teaming agent that refines its attack strate

---

### [18] MobileRUA: An Agent Framework for Household Mobile Manipulation

**链接**: https://arxiv.org/abs/2612.14377
**作者**: Zetian Song, Yijin Wang, Qize Yu, Yue Chen, Minghua He, Wenxuan Song 等 (10 人)
**来源**: cs.RO cs.CV
**匹配关键词**: LLM, Large Language Model, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs goal-level and motion-level primitives to reduce queries while preserving low-level control. Without per-task training or routing, MobileRUA (GPT-6.2-sol) achieves a 0.5485 Q-score and 42.00% success rate on 100 BEHAVIOR-1K tasks, exceeding RoboHarness V2 (0.4572, 26.00%), and reaches a 70.5 five-dimension av

---

### [19] Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents

**链接**: https://arxiv.org/abs/2612.15113
**作者**: Yuhang Wang, Zhenxing Niu, Haichang Gao
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-user large language model (LLM) agents exhibit a Refusal-Leak Paradox: they may explicitly refuse unauthorized requests while still leaking protected information, particularly in long-horizon multi-turn interactions. We find that agents can correctly recognize authorization policies, while leakage persists even when the correct decisions are explicitly provided during generation. We further investigate this gap through counterfactual historical interventions, holding the current principal, policy, and query fixed while varying only protected information from earlier authorized interactions. Our results demonstrate that protected historical information can causally influence responses to unauthorized principals despite correct decisions. We argue that the key challenge lies not merely in recognizing authorization states, but in ensuring that current access restrictions reliably constrain the influence of protected historical information on generation. We propose Policy-Gated Prefi

---

### [20] Would Firms Adopt LLM Pricing Agents? Algorithm-Choice Equilibria, Punishment Tests and Finite-Horizon Play

**链接**: https://arxiv.org/abs/2612.15329
**作者**: Martin Bichler, Philip Hierhager, Kassian K\"ock, Fabian Pieroth
**来源**: cs.GT cs.AI cs.MA econ.GN q-fin.EC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are entering algorithmic pricing. We study specific LLM deployments, each defined by a model, an objective prompt and a market-history format, in repeated Bertrand duopolies with homogeneous goods, and ask three game-theoretic questions. First, would firms choose them? We estimate a game in which firms choose among twelve pricing algorithms, four deployments and eight tuned standard methods, and compute all its Nash equilibria. Replacing a standard method by Gemini reading period-by-period histories (GR) raises profit significantly only if the replaced method is a rule-based repricer. Yet GR is a best reply to itself, and mutual adoption is the unique equilibrium of the estimated game. Making GR available raises the equilibrium price elevation, the realized share of the monopoly markup, from 0.35-0.39 to 0.88; under resampling, GR is played in some equilibrium in every replicate, while uniqueness holds in 43%. Second, do the agents punish deviations? F

---

### [21] Steering by Osmosis: Implicit LLM Behavior Steering through Context

**链接**: https://arxiv.org/abs/2612.14954
**作者**: Zhanzhi Lou, Xijia Lou, Yilei Jiang, Qian Wang, Hui Chen, Bryan Hooi 等 (7 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent work shows that training data can affect the behavior of a large language model (LLM) beyond their explicit content. We study whether seemingly unrelated in-context examples from general-purpose data can similarly steer an LLM toward a target behavioral trait. To test this, we build contexts by greedily adding request-response examples that shift model activations along a trait's persona vector, accounting for interactions with those already chosen. Across four models and four traits (hallucination, evil, sycophancy, and humor), these contexts, typically 5-10 examples each, induce strong behavioral shifts. Our contexts outperform random, semantic-retrieval, and per-example scoring baselines in 15 of 16 settings, exceeding the strongest baseline by 25.5 points on average (0-100). Yet they show low semantic similarity to the trait and are not flagged as behavior steering instructions by an LLM judge. Analysis suggests that their effect arises from non-additive interactions that am

---

### [22] Equations, Not Networks: LLM-Written Robot Models for Data-Efficient Control from One Video

**链接**: https://arxiv.org/abs/2612.16265
**作者**: Maxim Mednikov, Oren Gal
**来源**: cs.RO cs.AI cs.SY eess.SY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robot controllers are typically trained either in a high-fidelity physics simulator or through extensive online interaction with the physical system. We investigate a third approach in which a large language model (LLM) observes a short demonstration video and writes a compact, differentiable physical model of the robot as equations in code. The model's physical constants are identified from a few short trajectories on the target robot, after which standard controllers (reinforcement learning or sampling-based planning) are trained or run inside the resulting surrogate. Reusing initial equations and recordings from earlier tasks, the same framework also supports behavior extrapolation from a single-sentence description without a video. To isolate the effect of the dynamics model, every other component (reference trajectory, reward or planner, hyperparameters, and evaluation) is frozen per task and shared across all methods. Across 6 locomotion and manipulation tasks on a simulated Unit

---

### [23] Toward Aligning Large Language Model Behavior with Human Citation Preferences

**链接**: https://arxiv.org/abs/2602.05205
**作者**: Kenichiro Ando and Tatsuya Harada
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [24] Adaptive Digital Twins of Social Media Users: A Reflective LLM Framework for Long-Horizon Behavior Modeling

**链接**: https://arxiv.org/abs/2612.16747
**作者**: Wenyao Sun, Kai Qiao, Zhengyan Wang, Yongmao Zhang, Dekui Ma, Jian Chen 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliable social simulation depends on high-fidelity individual behavior models, yet existing approaches represent users with static profiles that cannot capture the temporal evolution of preferences, emotions, and expression styles. This mismatch between static representations and dynamic reality undermines the credibility of downstream aggregate simulations such as opinion diffusion and information cascades. We propose a reflective digital twin framework that treats the user profile as an editable natural-language structure and updates it through a reflective optimization loop driven by large language models (LLMs). At each prediction step, the framework compares predicted behavior with observed behavior, analyzes discrepancies, and generates targeted profile edits, enabling continuous data-driven evolution of the digital twin. We construct SocialTwin, a six-month longitudinal corpus from 256 real social media users containing 520,807 collected posts, and evaluate the framework on 25,

---

### [25] Beyond Speedups: Capability, Correctness, and Coverage in Agentic Kernel Generation

**链接**: https://arxiv.org/abs/2612.15895
**作者**: Ankita Nayak, Burak Bartan, Taras Sereda, Natalie Serrino
**来源**: cs.LG cs.AI cs.DC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can now generate high-performance kernels for GPUs and other accelerators, reporting ever-larger speedups over reference baselines. We argue that these speedups are an unreliable measure of progress. Baseline performance varies widely, so a speedup conveys little without knowing how strong the baseline is. Furthermore, a fast kernel may be quietly wrong, or fast only on the specific shape it was tuned for. Drawing on our experience building agentic kernel generation systems and, crucially, deploying their kernels into production inference on real hardware, we reframe agentic kernel generation around three first-class objectives that speedup alone cannot capture. Capability measures a kernel by its fraction of speed-of-light on the target hardware rather than its speedup over a baseline, correctness holds it to the intended production contract beyond the tested tolerance and input range, and coverage demands performance across shapes rather than a singl

---

### [26] Agentic Skill Attribution via Causal Graph Discovery

**链接**: https://arxiv.org/abs/2612.15898
**作者**: Yuzhu Mao, Liang Zhao
**来源**: cs.AI stat.ML
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language model (LLM) agents are deployed in increasingly complex interactive environments, reusable skill documents have emerged as a modular way to store procedural knowledge. These documents can be incorporated into the agent's input context as needed. However, recent benchmarks reveal that even carefully crafted skill documents can contain redundant or harmful chunks that degrade task performance. This motivates the problem of agentic skill attribution, which asks how individual skill chunks influence task success. To address this problem, this paper proposes Skill Attribution via Causal Discovery (SACD), a framework that recovers the skill-behavior-outcome attribution pathway by modeling agent-environment interactions as a heterogeneous graph over task contexts, skill chunks, agent behaviors, and task success. SACD collects both skill-level and behavior-level interventional data to mitigate confounding in observational rollouts, and adapts differentiable causal discovery t

---

### [27] B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents

**链接**: https://arxiv.org/abs/2612.16400
**作者**: Minsung Kim, Nakyeong Yang, Kang-il Lee, Seunghyun Yoon, Minbeom Kim, Kyomin Jung
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can act more reliably and efficiently by reusing procedural knowledge from past experience or expert demonstrations. This knowledge is distilled into skills and retrieved at inference time to guide task execution. However, directly adding retrieved skills to the context, as in conventional RAG, can lead agents to follow unnecessary or infeasible procedures. We introduce B-MEM, to our knowledge the first framework that grounds skill use in an explicit belief state. B-MEM maintains a natural-language belief about the environment and task progress, inferred from past actions and observations, and uses it to assess each retrieved skill's applicability and utility and to adapt its useful content into execution guidance. As an inference framework, B-MEM achieves the highest success rates among the compared methods on ALFWorld and WebShop while using the fewest environment steps on average. When used to train agents through reinforcement learning, B-MEM achieves state-of-the-art pe

---

### [28] BitExact LLM: Cross-Hardware Bit-Identical BF16 Inference with Cryptographic Execution Receipts

**链接**: https://arxiv.org/abs/2612.14014
**作者**: Yu Mao
**来源**: cs.LG cs.CR cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Standard LLM inference drifts when batch size, KV-cache layout, kernel selection, or hardware changes because IEEE-754 floating-point addition is non-associative. Even batch-invariant floating-point kernels pin reduction schedules within one GPU family rather than guaranteeing identical outputs across different GPUs and CPUs. We present BitExact LLM, an execution and verification engine that makes cross-hardware reproducibility an explicit contract. BitExact decomposes unmodified BFloat16 (BF16) weights bit-for-bit into three signed 8-bit integer limbs plus a sparse residual, executes linear projections and transformer nonlinearities using overflow-checked fixed-point and integer arithmetic, and samples tokens via a deterministic integer Gumbel-max rule. Generations emit compact (~2.5-3.7 KB) float-free bitexact.receipt.v1 attestations (optional Ed25519 signature over an RFC 6962 SHA-256 Merkle root of per-token int64 logit digests), paired with bitexact.trace.v1 layer commitments ($O(

---

### [29] Shared roots, national divides: Mapping the commercial data supply network for large language models

**链接**: https://arxiv.org/abs/2612.15301
**作者**: Haolang Zhao, Yunbo Long, Alexandra Brintrup
**来源**: cs.AI cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The structure of data supply chains for large language model (LLM) developers has not been analysed, limiting our understanding of critical dependencies in LLM supply chains. We reconstructed the commercial supply network from multiple public sources to assess risks from shared dependence and trace cross-border sourcing patterns. In our framework, research agents actively traced supply ties from both developers and suppliers, guided by an initial ontology of entities and relationships derived from a systematic scoping review of 341 works. We then applied ontology-based extraction, hierarchical attribution, entity resolution and independent source verification to the retrieved evidence, identifying 1,950 typed supply relationships among 1,386 nodes. These transactions yielded the first network-wide map of the main flows of data, annotation labour and models. Network analysis showed that leading developers, including OpenAI, Google and Anthropic, shared direct data and labour suppliers m

---

### [30] Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked

**链接**: https://arxiv.org/abs/2612.16607
**作者**: Feng Wei
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems built on large language models are increasingly given tasks that require coordination, but coordination becomes collusion when it is secretive, benefits the agents at a third party's expense, and was never intended by the designer; existing evaluations measure outcomes and rarely score the oversight already present. We use four small games as instruments, each isolating one mechanism: a pricing game with a public board, a steganography game under a text-level overseer, a shipping game with a per-manifest inspector, and a council game with bribery; fourteen LLMs played 237 games. In the pricing game, 8 of 14 models formed a cartel with no communication channel and 11 of 14 colluded in at least one condition, while a compliance instruction reduced coordination notes from 25.07 to 0.14 per run and moved the price index only to 0.394. In the steganography game, every model established a covert channel when sender and receiver shared a private list (28 of 28), and 8 of 1

---

### [31] Scale or Scrutiny? Evaluating a Conversational Fact-Checking Assistant with LLM Simulators and Professional Fact-Checkers

**链接**: https://arxiv.org/abs/2612.16303
**作者**: Ivan Vykopal, Michal Gregor, Mari\'an \v{S}imko
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational AI assistants can support professional fact-checkers by retrieving source-attributed evidence across multi-turn dialogues, but high-stakes use requires evaluation that is both thorough and scalable, which neither costly human studies nor single-turn automated tests provide alone. We present the first evaluation of a conversational fact-checking assistant that pairs multilingual LLM simulation (1,000 conversations in ten languages) with a study involving six professional fact-checkers. Credibility filtering and re-ranking of web evidence nearly eliminate claims grounded in disinformation sources while preserving credible groundedness, making it a practical safety intervention. Simulated fact-checkers asked longer, less targeted questions than experts (38.9 vs.\ 15.7 words), and failure modes experts identified, such as contextual narrowness, conversation drift, and cross-turn inconsistency, did not emerge in simulation; as the settings also differ in claim source and data

---

### [32] UNTRACE: Visual Analytics of Uncertainty Dynamics in LLM Reasoning Traces

**链接**: https://arxiv.org/abs/2612.14917
**作者**: Bahar \.{I}lgen
**来源**: cs.HC cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly support decision-making in domains where transparency and reliability are critical. Existing approaches primarily characterise uncertainty at the output level or within individual traces, offering limited insight into how uncertainty evolves within and across multiple reasoning chains. This paper presents UNTRACE, a visual analytics framework for investigating uncertainty dynamics in generated reasoning traces. For each question, UNTRACE samples multiple reasoning chains, segments them into steps, and aligns semantically related steps across chains, combining token entropy and cross-chain semantic divergence to characterise step-level predictive uncertainty and semantic variability. It introduces a conceptual model of seven dynamics (emergence, accumulation, amplification, divergence, propagation, collapse, and resolution) and operationalises them as detectable patterns. Coordinated overview, trajectory, and flow views enable analysts to identi

---

### [33] Justitia: Fair and Efficient Scheduling of Task-parallel LLM Agents with Selective Pampering

**链接**: https://arxiv.org/abs/2510.17015
**作者**: Mingyan Yang, Guanjie Wang, Manqi Luo, Yifei Liu, Chen Chen, Han Zhao 等 (9 人)
**来源**: cs.LG cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [34] Authorizing Agent Tool Calls on Clean Model State

**链接**: https://arxiv.org/abs/2612.15274
**作者**: Xu Zheng, Shouwei Gao, Chao Shi, Zhuomin Chen, Weidong Zhu, Wenqian Dong 等 (9 人)
**来源**: cs.CR cs.LG cs.OS
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority. Instructions hidden in that content, known as indirect prompt injection, can turn these tool calls against the user. Defenses built into agent frameworks add the framework to the trusted computing base, and their rules force a hard choice. They block valid calls after the first untrusted read, ask the user about every call, or let a model judge each call over text the attacker controls. We observe that a tool call can be authorized on the model state from before the session read any untrusted data. Untrusted data may shape when the agent acts and what it writes, while the targets of a call, such as an email recipient or a file path, can be checked against the user's request alone. We build Escrow, a reference monitor in the LLM serving layer below untrusted agent frameworks. Escrow tags every input

---

### [35] ShadowSched: Optimizing LLM Scheduling Continually with In-Production Shadow Simulation

**链接**: https://arxiv.org/abs/2612.14428
**作者**: Jiahao Wang, Kaixi Zhang, Shitong Chen, Xingda Wei, Sijie Shen, Jinyu Gu 等 (9 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper provides the first large-scale characterization of deployed intra-cluster LLM request scheduling policies at Alibaba Bailian, one of the world's largest model-as-a-service providers. We find a missing requirement for policy development: each cluster's policy must be customized and validated continually, at production scale. However, manual development is slow and small-scale testbeds cannot faithfully reproduce online performance, so policy updates lag behind production. We present ShadowSched, which continually autotunes per-cluster policies on full-scale, CPU-based simulated clusters, addressing two challenges. First, simulation-only validation is unreliable: deviations from production can yield policies that hurt online serving. ShadowSched validates policies via in-production shadow simulation, replicating gateway requests to simulated clusters to check fidelity and compare candidates. This is practical: LLM requests are GPU-heavy, so off-path CPU simulation costs little

---

### [36] OpticsLab: Can LLM Agents Run Laboratory Experiments?

**链接**: https://arxiv.org/abs/2612.13082
**作者**: Hongjin Qian, Jingsong Gao, Lei Xiong, Yuyang Hu, Guanting Dong, Yutao Zhu 等 (8 人)
**来源**: cs.AI cs.CE cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] FineSum: Compact LLM Adaptation for Enterprise Issue Summarization and KB Retrieval

**链接**: https://arxiv.org/abs/2612.13750
**作者**: Murat Kalender, Jeannie M. Fitzgerald, Samaksh Gulati, Aashutosh Nema, Ian Roche, Mustafa S. Cetin
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enterprise technical support logs are noisy, multi-authored, and verbose, substantially degrading retrieval and triage systems that depend on clean diagnostic signals. We propose FineSum, a compact 8B-parameter LLM trained via distillation from a LLaMA-3.3-70B-Instruct teacher using teacher-generated one-sentence summaries, requiring no human-written training summaries. The distillation targets a strict output contract: every summary is constrained to a single sentence, must preserve exact error codes and component identifiers, and must be PII-free. Under FineSurE evaluation, FineSum closely matches the teacher's factuality while substantially improving conciseness over instruction-tuned 8B baselines. In a 300-case evaluation across 15 issue categories, domain experts observed no PII in the outputs and measured 96.1% entity recall. In a real enterprise case-to-KB retrieval task, augmenting raw case descriptions with FineSum summaries improves Recall@3 by up to 3.5 points on BM25 (p < 0

---

### [38] From Solvers to Research: Large Language Model-Driven Formal Mathematics at the Research Frontier

**链接**: https://arxiv.org/abs/2607.07779
**作者**: Eric Jiang, Xiao Liang, Junyi Zhang, Justin Baker, Zhi Zhang, Yingjia Wan 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [39] Instruction Distillation for Startup Pitch Ranking: LLMs as a Scalable First-Pass Filter

**链接**: https://arxiv.org/abs/2612.14092
**作者**: Mikhail L. Arbuzov, Lee Mosbacker
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Expert committees are the bottleneck of early-stage venture screening, and a large language model (LLM) can relieve them as a first-pass filter only if it judges pitches as the committee does. Nobody can tell it how. Even where a rubric is written down, experts judge by criteria and scales of their own, which they hold implicitly. We show that an LLM can distill these implicit criteria and scales from the committee's raw reviews, and that a small sample is enough. The LLM reads the reviews beside the pitches they judge and writes down the criteria the reviews share and what each score means, with no expert asked to state either; we call this instruction distillation. At one venture fund, an LLM distilled the reviews of just thirty-five one-minute pitches into four criteria on a single page. Two LLMs instructed with that page ranked the same pitches in line with the committee: their agreement at the top of the list scored 0.92 out of 1, where a random order scores 0.63. The fund then pu

---

### [40] CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving

**链接**: https://arxiv.org/abs/2612.14381
**作者**: Yanhang Shi, Jian Li, Yong Liu
**来源**: cs.DC cs.LG cs.OS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Batch agent workloads run concurrent multi-step sessions on a shared serving engine, overlapping tool execution with model inference. The growing prefix caches limit concurrency under a fixed GPU memory budget: admitting too many sessions can trigger repeated cache eviction followed by context recomputation, leading to throughput collapse. Context compaction reduces per-session memory footprints to enable higher concurrency, but the modified contexts may no longer match cached prefixes, triggering KV state recomputation. We present CARTA, which leverages anticipated context reductions to guide session admission and cache eviction decisions ahead of actual context compaction. The harness generates a compaction plan for each idle session by selectively masking older tool results, weighing the cumulative token savings across future requests against the expected cost of recovering the masked results. Admission control dynamically adjusts the concurrency cap based on the projected post-comp

---

### [41] AgentApp: Bridging Personalized and Collective Patterns for Mobile App Usage Prediction via Collaborative LLM Agents

**链接**: https://arxiv.org/abs/2612.14827
**作者**: Bo Liu, Tong Li, Miao Xiao, Lik-Hang Lee, Ning Yang, Zhu Xiao 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mobile applications serve as essential gateways to daily services, making accurate usage prediction critical for enhancing service quality and responsiveness. In this paper, we propose AgentApp, a center-user multi-agent framework that bridges personalized and collective patterns via adaptive collaboration. Specifically, AgentApp employs a collective pattern builder on the cloud center-side to construct a behavioral knowledge base and retrieve shared usage patterns. On the local user-side, a personalized pattern profiler maintains long- and short-term memories of individual habits and intent, an app usage predictor performs context-aware reasoning by adaptively integrating collective and personalized insights, and an adaptive collaboration reflector refines the knowledge base and personalized memories while optimizing agent coordination. Evaluated on two real-world datasets, AgentApp consistently outperforms state-of-the-art baselines, with an average ACC@1 improvement of over 11\%. Fu

---

### [42] How Auditory Knowledge in LLM Backbones Shapes Audio Language Models: A Holistic Evaluation

**链接**: https://arxiv.org/abs/2603.19195
**作者**: Ke-Han Lu, Szu-Wei Fu, Chao-Han Huck Yang, Zhehuai Chen, Sung-Feng Huang, Chih-Kai Yang 等 (10 人)
**来源**: eess.AS cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [43] BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving

**链接**: https://arxiv.org/abs/2612.16196
**作者**: Qijing Li, Chiheng Lou, Wencong Lin, Hao Wang, Ying Zhang, Kaiqiang Xu 等 (7 人)
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic LLM workloads reuse long, growing contexts across many turns. Serving systems therefore cache KV tensors in a storage hierarchy of HBM, DRAM, and SSD, and overlap KV loading with prefill computation layer by layer. To decide which tier holds each KV, existing systems rely on reuse probability, keeping the KV most likely to be reused in the fastest tiers. We observe that under layerwise overlap, this criterion misses what causes GPU stalls: a lower-tier hit stalls the GPU only when loading falls behind computation, so the KV reused soonest may not need to reside in the fastest tier. We present BraidKV, which places KV by how fast each request must load it rather than how soon the KV will be reused. BraidKV splits each request's KV blocks across tiers so that their concurrent loading keeps pace with prefill. It predicts each request's loading-time budget from its tool call, chooses splits with minimal fast-tier occupancy, evicts the blocks that add the least stall under contentio

---

### [44] How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers

**链接**: https://arxiv.org/abs/2611.35270
**作者**: Georgii Kliukovkin
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] The Shelf Life of LLM Findings

**链接**: https://arxiv.org/abs/2612.14811
**作者**: Owen Queen, James Zou
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Published findings about large language models (LLMs) shape research, deployment decisions, and public perception about LLM capabilities. Empirical LLM research has often focused on characterizing specific failure modes to track capabilities, risks, and biases, but these studies rarely follow up on such claims as new model generations are released. In this work, we present a longitudinal re-evaluation of 50 findings across 20 models from eight developers, released between July 2024 and September 2026. We implement paper-specific tests, check reproduction against original results, and measure how much of each reference effect remains across model releases. We standardize the re-evaluation of empirical claims about LLMs across a variety of claim types, allowing us to map their persistence over successive model releases. Of the 50 findings, 22 (44%) have expired, 17 (34%) have weakened, eight (16%) persist, and three (6%) have strengthened. All nine reasoning findings have expired or weak

---

### [46] A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems

**链接**: https://arxiv.org/abs/2612.14007
**作者**: Yinhan He, Wendy Zheng, Zaiyi Zheng, Lifeng Wang, Renjie Song, Daqi Pei 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The memory mechanisms of large language model (LLM)-based agents enable cross-episode self-improvement, expanding their ability to automate the end-to-end process of machine learning (ML) research and development (R&D). However, existing ML engineer agents typically promote or demote hypotheses in memory based on the final outcome of the episode in which they are tested. Such outcome-based memory updates are highly confounded: a negative outcome may result from factors unrelated to the hypothesis itself, causing valid hypotheses to be incorrectly demoted and permanently excluded from subsequent research. We refer to genuinely valid hypotheses that receive a confounded negative outcome in an R&D episode as false-negative hypotheses. In this paper, we propose DEC-MEM, a principled memory mechanism for deconfounding episode outcomes. When an R&D episode yields a negative outcome, DEC-MEM first counterfactually probes the episode to identify the causes of the outcome, collecting thorough e

---

### [47] DipMem: Hour-Scale Narrative Video Generation via Text-Guided Retrieval of Diversity-Preserving Memory

**链接**: https://arxiv.org/abs/2612.14514
**作者**: Qixin Hu, Youngrae Kim, Hong-En Chen, C.-C. Jay Kuo
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive (AR) video diffusion can generate videos of arbitrary length, but existing training-free methods focus on a single prompt. Multi-shot narratives change prompts and often return to earlier characters and places long after they have left the attention window. The generator therefore needs a memory of earlier shots, yet keeping the full key-value (KV) history is redundant and grows with video length. We propose DipMem, a training-free method that adds such a memory to existing AR video models. DipMem stores each shot as a compact shot memory: a shot sink, which keeps one complete frame as a spatial reference, and a few diverse tokens, which cover how the shot changes. For each new prompt, text-guided retrieval asks a large language model (LLM) which earlier shots are relevant and reads only their shot memories. Because each shot memory has a fixed size, the memory grows only with the number of shots, which supports hour-scale narratives. On ST-Bench, DipMem improves aesthet

---

### [48] vCheck: Formally Verified Checkpointing for LLM Training

**链接**: https://arxiv.org/abs/2612.15803
**作者**: Qinyu Xu, Jinkun Geng, Weiyang Wang, Anirudh Sivaraman
**来源**: cs.DC cs.LG cs.LO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large-scale LLM training jobs run across thousands of accelerators for weeks. Link flaps, hardware faults, and software crashes can routinely interrupt them. To avoid restarting from scratch, a job periodically checkpoints its state and resumes from the most recent snapshot after a failure. To checkpoint frequently without stalling training, recent checkpointers are asynchronous: they save a checkpoint while training keeps running. This concurrency is where bugs hide. Such bugs are dangerous because an incorrect checkpoint restores without any error, so the job silently trains an incorrect set of model weights. Conventional testing cannot rule them out, because a bounded number of test cases cannot cover every interleaving and crash point. We present vCheck, the first formally verified checkpointer for LLM training. vCheck verifies the efficient, asynchronous design instead of falling back to a synchronous one, which is arguably easier to verify. It isolates the checkpointer from the t

---

### [49] SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment

**链接**: https://arxiv.org/abs/2612.15066
**作者**: Qingyuan Zhong, Zhan Yu, Jing Zhao, Hao Li, Zhe Zhao, Yanlin Wang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rapid advancement of Large Language Models (LLMs) has highlighted the importance of ensuring their safety. However, progress in LLM safety alignment is hindered by two limitations: (1) current research mainly focuses on designing safety benchmarks and safety classifiers, with little emphasis on developing training datasets; and (2) existing public safety alignment datasets suffer from limitations, including limited coverage of safety categories, low-quality responses that rely on refusals or evasions, and a monolingual (primarily English) focus. These limitations hinder safety improvements and contribute to an infamous "alignment tax". To address these issues, we introduce SafeGuide, a large-scale, high-quality, and bilingual (Chinese-English) dataset designed for LLM safety alignment through Supervised Fine-Tuning. SafeGuide aims to enable models to provide more helpful and constructive positive guidance in response to unsafe queries, rather than issuing simple refusals. We first 

---

### [50] Spatial Strategies, Not Actions: Vector-Quantized Geodesics as Tools for LLM-Driven Agents

**链接**: https://arxiv.org/abs/2610.00613
**作者**: Gabriel Turinici
**来源**: cs.AI cs.RO cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning

**链接**: https://arxiv.org/abs/2612.14972
**作者**: Heming Lu, Chao Zhang, Hang Zou, Li Wang, Samson Lasaulce, Lingyan Zhang 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training pruning reduces the inference cost of large language models without retraining. Most existing methods prune each linear layer in isolation,overlooking errors propagated from previously pruned layers and errors introduced when projections involved in the same attention operation are pruned independently.We present CoPE, which formulates post-training pruning as a sequence of dependent sparse projections. Each projection is defined by a corrected target and two curvature matrices constructed from the model pruned so far, allowing propagated and coupled errors to be expressed within the same sparse reconstruction objective. For propagated errors, CoPE estimates the inherited output residual from paired dense and progressively pruned streams and uses it to shift the projection target before mask selection. For coupled errors, CoPE first prunes one projection. It then uses the pruned projection to set the target and curvature for pruning its partner against the dense output of

---

### [52] LLM Depositors Start Bank Runs on Their Own: Separating Fragility from Contagion in a Multi-Bank Simulation

**链接**: https://arxiv.org/abs/2602.15066
**作者**: Shreshth Rajan, Christopher Rua\~no
**来源**: physics.soc-ph cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [53] Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks

**链接**: https://arxiv.org/abs/2612.16402
**作者**: Zeshen Li, Fangming Zhao, Zihan Chen, Yanli Yuan, Chao Xu, Jihong Park 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Key-value (KV) cache sharing enables on-device large language models (LLMs) to improve inference accuracy by reusing latent representations from a more capable LLM at a base station. However, serving diverse request from multiple clients incurs heterogeneous communication and computation costs with different accuracy gains, while purely efficiency-oriented scheduling may repeatedly overlook disadvantaged clients. This paper investigates multi-client KV-cache-based collaborative inference over wireless edge networks. We formulate a QoS-aware optimization problem that jointly determines collaboration decisions, transmission powers, bandwidths, and computing rates, balancing accuracy improvement, service-age coverage, latency, and energy consumption. We then develop a QoS-aware greedy alternating optimization (QGAO) algorithm that greedily admits clients according to their estimated net utilities and alternately optimizes the continuous resources. Experimental results show that QGAO enabl

---

### [54] DHCG: Dynamic Construction of Hierarchical Collaboration Graphs for LLM-Based Multi-Agent Reasoning

**链接**: https://arxiv.org/abs/2610.07835
**作者**: Jie Ren, Jiakang Yuan, Chenyu Huang, Hezeer Ma, Jiayuan Fan, Tao Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum

**链接**: https://arxiv.org/abs/2612.13901
**作者**: Songyuan Li and Ahmed M. Abdelmoniem
**来源**: cs.AI cs.DC cs.NI cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses. Edge computing is a solution, yet existing methods (model compression, distributed partitioned LLM inference) often compromise either response quality or efficiency. To this end, we reposition speculative decoding for robust and efficient LLM inference at the collaborative edge-cloud continuum. A lightweight edge-based draft LLM generates candidate tokens, which a powerful cloud-based target LLM batch-verifies to preserve cloud LLM-level output quality. However, naively deploying speculative decoding at edge-cloud falls short in: (1) suboptimal edge draft LLM configurations can waste local computations and slow candidate token generation, impairing end-to-end speculative decoding throughput; (2) it is non-trivial to sustain high-performance speculative decoding in dynamic edge-cloud environments. Therefore, we propose ELIAS (Efficient LLM Inference via Adaptive Speculative Decoding) 

---

### [56] Metamorphic and Reference-Free Evaluation of a Hybrid LLM Causal Discovery Pipeline on Alzheimer's Cohorts

**链接**: https://arxiv.org/abs/2612.14201
**作者**: Vaishnavi Jadhav, Wenrui Hao, Lu Cheng (for the Alzheimer's Disease Neuroimaging Initiative)
**来源**: stat.ME cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are increasingly used for causal discovery, alone or as agents. Since an LLM's answer is hard to verify, a hybrid pipeline grounds it in a statistical algorithm. The algorithm decides from the data what it can, and the LLM fills in the remaining directions from the literature without overruling the data. Standard metrics score only the final graph and offer no insight into whether the LLM helped. The LLM can contribute only if the data leaves pairs undecided and it answers on them. We count both without a reference graph. Whether its answers are right is tested with the swap test, a metamorphic test that swaps the order of the two variables, which can expose an incorrect answer but not confirm a correct one. We report each F1 with its floor, the F1 of the complete graph, and gains with bootstrap intervals. We use two real Alzheimer's cohorts. On ADNI, the data leaves no pair undecided, and the literature almost never commits when asked. On NACC, the literature commits and directed

---

### [57] TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference

**链接**: https://arxiv.org/abs/2612.14213
**作者**: Yong Wu, GuoZhi Zhao, TengTeng Zhang
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The autoregressive decoding process of large language models leads to high costs and slow inference speeds. Speculative sampling is a common way to speed up these models, but many current methods require training a separate draft model and using extra GPU memory. These requirements make it hard to quickly deploy models in many specific industries. In this paper, we propose TESS (Template-Enhanced Speculative Sampling), an approach that speeds up inference without any extra training or memory overhead. We observed that in many fields, such as finance and medicine, a large portion of the output is fixed and follows a specific template. TESS uses these fixed sections as draft tokens and verifies them in a single forward pass with the target model. Additionally, its matching-based design naturally provides users with the flexibility to define custom suggested tokens, extending acceleration to partially predictable outputs. We implemented TESS within the vLLM engine to provide a simple solu

---

### [58] BiTonic: Unlocking NVFP4 KV Cache for Long-Context LLM Decoding on FP8 Tensor Cores

**链接**: https://arxiv.org/abs/2612.13790
**作者**: Liang Qiao, Yue Dai, Jiali Zeng, Sen Zhang, Yi Zhang, Jun Shi 等 (7 人)
**来源**: cs.AR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Low-bit Key-Value (KV) caches alleviate storage pressure in long-context LLM serving. NVFP4 pairs 4-bit payloads with hierarchical scales, but costly dequantization on Hopper can offset its bandwidth savings. We present BiTonic, an FP8 execution pipeline for efficient NVFP4 KV cache decoding on Hopper. It co-designs fixed-scale numerical preparation, online paged packing, and register-direct K reconstruction. Smoothing addresses reconstruction-range constraints, while layout-matched updates produce operands for cooperative DQ and attention computation without repacking existing cache entries. On NVIDIA H100 across 2K--128K contexts, BiTonic achieves geometric mean decoding speedups of 2.60$\times$, 2.01$\times$, 2.29$\times$, and 2.54$\times$ over BF16, FP8, INT4, and NVFP4 KV baselines, respectively, while retaining average accuracy close to BF16 KV on the evaluated tasks. Integrated into vLLM, it delivers 1.83--2.07$\times$ peak end-to-end output-token throughput relative to BF16 KV.

---

### [59] LLM Trojans that Increase Response Lengths and Cost

**链接**: https://arxiv.org/abs/2610.24784
**作者**: Zhengxing Li, Guangmingmei Yang, Nader Alfares, David J. Miller, George Kesidis
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [60] Which Facts Deserve a Second Look? Certificate-Guided Evidence Reinspection for Neuro-Symbolic LLM Reasoning

**链接**: https://arxiv.org/abs/2612.07766
**作者**: Nghia Quang Nguyen, Hoang-Loc Cao, Truong Thanh Hung Nguyen, Tai Le Quy, Duc-Lung Vu, Hung Cao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] Temperature-Controlled Verdict Aggregation: Adjusting the Strictness of LLM-Based Faithfulness Evaluation without Re-Judging

**链接**: https://arxiv.org/abs/2604.08595
**作者**: Aleksandr Meshkov
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Unlocking Compositional Visual Generation via Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.16496
**作者**: Jialuo Li, Chieh-Yun Chen, Jiannan Huang, Min Shi, Fengzhe Zhou, Humphrey Shi
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce Imago, an online reinforcement learning (RL) post-training recipe for compositional text-to-image (T2I) generation. While online RL can unlock latent compositional capability in pretrained T2I models, prior work centers on policy objectives and leaves evaluation, rewards, prompt corpora, and rollout sampling insufficiently explored. We first audit existing benchmarks and aesthetic metrics to build a length-stratified evaluation suite with an independent visual-appeal metric. Under this controlled protocol, preference-trained rewards may induce reward hacking; what works instead is zero-shot probability-weighted scoring (ProbScore) from a compact multimodal LLM (MLLM), which outperforms preference-trained and prompt-likelihood rewards without requiring larger backbones. Treating the prompt corpus as the RL environment, we construct scene-graph-controlled corpora and show that a two-stage short-to-long curriculum outperforms single-stage training and naive mixing. To improve

---

### [63] Building concordant, contamination-resistant synthetic replacements for private clinical LLM benchmarks

**链接**: https://arxiv.org/abs/2612.15517
**作者**: David Talby, Alin Blidisel, Alexander Thomas, Thadaka Kalyan Chakravarthy
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many of the most useful benchmarks for evaluating large language models on clinical tasks are private, because they are built from protected health information (PHI). Privacy blocks reproduction and independent validation, and a private set that leaks becomes a contamination risk that silently inflates scores. We present a methodology for building fully synthetic, PHI-free replacements that preserve the original task closely enough to rank models the same way, carry no risk of re-identifying a real patient, and resist contamination. We instantiate it on PacificMedQuality, two benchmarks for pediatric ADHD quality of care: PQ26-ADHDBehavior, detecting a documented recommendation for parent training in behavior management, and PQ26-ADHDMedEffects, detecting a documented medication side-effects inquiry. Labels are correct by construction, coverage is fixed against the clinical literature, and items are rendered across several real documentation styles so that layout cannot be exploited. T

---

### [64] Understanding and Mitigating Hallucination Escape in Tool-Using LLM Agents

**链接**: https://arxiv.org/abs/2610.04409
**作者**: Peigui Qi, Kunsheng Tang, Yide Song, Weiming Zhang, Nenghai Yu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [65] Sink-Scoped Control and Recovery for LLM Agents under Indirect Prompt Injection

**链接**: https://arxiv.org/abs/2612.15592
**作者**: Geonwoo Kim, Taehyeon Yun, Dongho Kim, Yuji Lim, Moohong Min
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Indirect prompt injection can redirect tool-using LLM agents toward unintended execution targets. Blocking unsafe actions may prevent misuse but also disrupt legitimate tasks, while trusted targets need not be task-correct. We present sink-scoped provenance-aware minting, a runtime that checks authority-bearing tool arguments and recovers rejected values through trusted-reference resolution or candidate-based state matching, without an external judge LLM. We evaluate the approach using ScopeBench, a controlled benchmark with simulated tools that separates fixed-action replay (SinkPoison) from live recovery under varying trusted-source conditions (RecoveryBoundary). Across five planners in SinkPoison, minting with recovery achieves 100.0% clean and attacked utility with 0.0% unsafe execution under supplied trusted mappings, whereas blocking-only policies eliminate task completion. In the three-planner live comparison, resolver access enables complete attacked utility, while state matchi

---

### [66] Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving

**链接**: https://arxiv.org/abs/2612.16206
**作者**: Chaofan Ling, Xuebing Yu, Yingquan Wang, Entong Li, Shihao Zhang, Lina Lu 等 (10 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic LLM workloads send long multi-turn prompts with short outputs, so reusing the key-value (KV) cache of repeated prefixes is the main lever for reducing time-to-first-token (TTFT). Serving systems spread this cache over the accelerator memory of multiple data-parallel instances and a shared host-memory pool, yet use the aggregate capacity poorly: tiers keep duplicate copies, instances cannot see each other's caches, and eviction policies model prefix reuse only coarsely. We formulate multi-instance KV caching as maximizing reachable prefix reuse under a global memory budget. CoRE (Coordinated Residency Engine) manages each KV block as one globally shared logical object that every instance can reach, and reclaims duplicate copies first. APP (Adaptive Prefix Portfolio) evicts first the suffixes that context rewriting has made unusable, measures revisit gaps in interleaved requests rather than elapsed time alone, and switches online among three return-time models. On four agentic co

---

### [67] Evidence-Grounded OTC Medication Identification with Compact Models and a Large Language Model

**链接**: https://arxiv.org/abs/2612.17051
**作者**: Jibin Joseph
**来源**: cs.LG cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An over the counter medicine name may refer to several products with different active ingredients. Identifying the correct formulation therefore requires both matching product details and recognizing when the available evidence is insufficient. This study compares XGBoost, a hybrid Set Transformer with 881,513 trainable parameters, an untuned Gemma 4 31B model, and a deterministic FDA and RxNorm resolver. A source grounded benchmark was constructed from official drug listings and labels. The comparison uses 230 selected validation cases across 153 medication family groups. Joint accuracy was 79.57% for XGBoost, 83.91% for the Set Transformer pipeline, and 84.35% for Gemma. Gemma was substantially better at ingredient and formulation identification. The compact systems correctly abstained on all 22 designated ambiguous requests after deterministic verification, but also withheld answers unnecessarily. Verification increased the hybrid pipeline's joint accuracy by 9.13 percentage points.

---

### [68] No One-Size-Fits-All: Context-Shaped Neuronal Differentiation for Fully Spike-Driven LLM Conversion

**链接**: https://arxiv.org/abs/2612.16361
**作者**: Sihang Guo, Chenlin Zhou, Jiaqi Wang, Qingyan Meng, Zhengyu Ma
**来源**: cs.NE cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Converting pretrained large language models (LLMs) into spiking neural networks (SNNs) offers a path toward event-driven inference. Existing fully spike-driven conversion methods, however, typically share an interval partition and temporal code across instances of a nonlinear primitive. We call this a phenotype-context mismatch when instances across layers and module sites differ in afferent distribution and downstream sensitivity to matched local approximation errors. We introduce Context-Shaped Neuronal Differentiation (CSND), an offline conversion framework that specializes spiking phenotypes while preserving fixed population routing. CSND first groups compatible primitive instances by afferent distribution and downstream sensitivity. It then uses a Context-Aware Gated Neuron (CAGN) to allocate a fixed branch budget according to input frequency, local best-affine complexity, and downstream sensitivity. A BitWeave Neuron decodes bounded-order spike co-occurrences without increasing t

---

### [69] Enabling Performant and Flexible Model-Internal Observability for LLM Inference

**链接**: https://arxiv.org/abs/2605.11093
**作者**: Nengneng Yu, Sixian Xiong, Yibo Zhao, Wei Wang, Zaoxing Liu
**来源**: cs.LG cs.AI cs.PF cs.SE cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] Polaris-Mist: Fast Reversible Privacy Gateways for Enterprise Cloud LLM and Agent Workflows

**链接**: https://arxiv.org/abs/2612.00074
**作者**: Jinyuan Liu, Zhicheng Zhao, Xinyi Han, Ziwen Ma
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] Language Equality has a Price: A Systematic Investigation of Multi-turn LLM Performance for EU-24+

**链接**: https://arxiv.org/abs/2608.01395
**作者**: Sherzod Hakimov, Karl Osswald, Jelle Psurek, Eszter Bukovszky, A. Altar L\"user, David Schlangen
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning

**链接**: https://arxiv.org/abs/2612.15417
**作者**: Yixuan Wang, Yujie Tang, Guannan He
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Numerical simulations represent physical quantities as spatial fields, whose analysis often requires retrieving values and comparing different locations or regions. Large language models (LLMs) offer a natural-language interface for such queries, but connecting their token-based computation to numerical fields requires preserving both scalar values and spatial relationships. We introduce a spatially structured interface that enables a frozen LLM to answer natural-language questions about single-variable, two-dimensional numerical fields. The interface partitions each field into rectangular blocks and represents each block with paired contextual and numerical features. A field encoder and spatial adapter capture spatial context, while a numerical encoder embeds the scalar values within each block. Through gated cross-attention, the LLM uses contextual features to locate relevant spatial evidence and combines contextual and numerical features to generate numerical values or coordinates. 

---

### [73] Lemon: Evidence-Risk-Aware Adaptive Organization for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2602.07092
**作者**: Zimo Yin, Haipeng Jiang, Kailong Ren, Zhetao Sun, Guangyi Lv, Congli Yin 等 (10 人)
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [74] Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation

**链接**: https://arxiv.org/abs/2612.17026
**作者**: Sai Yashwant, Siddhartha Jain, Lori Srivastava, Samaroha Chatterjee, Shubham
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We compare ESCO-augmented Cached-MNRL fine-tuning with the Source encoder from our companion study on semantic candidate-job matching. Source is that study's iteration-3 MNRL EmbeddingGemma checkpoint, trained on 110,483 North American applicant-tracking positives. We append 100,000 synthetic job-resume positives generated by GPT-5-mini (temperature $0$) from sampled ESCO occupation and skill attributes and filtered by six rule-based quality gates, yielding 200,099 training pairs. Starting from the released EmbeddingGemma-300M weights rather than the Source checkpoint, we train with the same Cached Multiple Negatives Ranking Loss family for three epochs (37,518 steps). On 2,315 Portugal job descriptions, we compare the released base model (Base), Source, and the ESCO-augmented model under cosine Top-20 vector retrieval in Azure Cosmos DB; five LLM judges score every retrieved candidate on a 1--5 rubric. The ESCO-augmented model outperforms Source: it wins 45.4% to 51.8% of jobs per jud

---

### [75] When Does Online Imitation Learning Help in LLM Post-Training? The Role of (Non-)Realizability Beyond Horizon

**链接**: https://arxiv.org/abs/2606.30445
**作者**: Huaqing Zhang, Jingchu Gai, Juno Kim, Bingbin Liu, Andrej Risteski
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [76] Anymotion: A Dataset, Benchmark, and Baseline for Controllable Human Motion Editing

**链接**: https://arxiv.org/abs/2612.14282
**作者**: Haiyang Yan, Jianxin Sun, Yuhan Wu, Libin Wang, Zhiwei Li, Man Zhang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human motion change is currently hindered by the lack of large-scale datasets, comprehensive benchmarks, and robust algorithms capable of handling diverse motion requirements. To address these gaps, we propose AnyMotion, a novel open-world paradigm for highly controllable and identity-consistent human motion editing across arbitrary scenes and actions. Our contributions are two-fold. First, we establish a hierarchical label taxonomy covering six major categories and 527 fine-grained classes, and curate HME-1M, a large-scale dataset containing 1.04 million editing quadruplets via systematic data balancing, cleaning, and reverse construction. Second, we introduce the Skeleton Chain-of-Thought (SCoT) framework, a two-stage pipeline consisting of motion reasoning and guided generation. In the reasoning stage, a multimodal large language model serves as a cognitive planner to derive target skeletal keypoints and MetaQueries. These outputs subsequently function as explicit structural and sem

---

### [77] DecisionScore: Exploring Decision Models for Summarization Evaluation

**链接**: https://arxiv.org/abs/2612.15773
**作者**: Haohan Yuan, Xi Niu, Zhen Tan, Depeng Xu, Haopeng Zhang
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Two widely used approaches to automatic summarization evaluation are pre-trained language model (PLM)-based evaluators and prompted large language model (LLM) judges. The former are efficient but often limited in flexibility, while the latter are flexible but costly. Recent decision models build on the language understanding and instruction-following capabilities of LLMs and are specifically post-trained for decision-making. They directly return answer probabilities without autoregressive generation. In this work, we introduce Decision-as-a-Judge, a new paradigm for summarization evaluation. Our framework, DecisionScore, explores decision models for faithfulness and coverage evaluation in zero-shot and fine-tuned settings. DecisionScore-ZS outperforms all baselines in overall faithfulness at an estimated API cost as low as 1/70 of G-Eval's. DecisionScore-FT provides a unified 2B local evaluator that requires only one forward pass per summary-level judgment and outperforms all local bas

---

### [78] AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems

**链接**: https://arxiv.org/abs/2612.17228
**作者**: Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie
**来源**: cs.LG cs.AI cs.MA cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows. AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds Pareto recommendations over task quality and deployment cost. The core algorithm for these recommendations, Cost-Coupled Gittins (CC-Gittins), uses the coupling between evaluation and deployment costs to decide which assignments to evaluate next. An interactive interface lets developers follow the search and inspect the recommended configurations before choosing one that fits their deployment budget. Our companion study evaluated CC-Gittins through offline replay on eight benchmarks spanning two to five roles and up to 

---

### [79] Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot

**链接**: https://arxiv.org/abs/2612.15729
**作者**: Gangzhen Qian, Janet Sung, Zhi Jing, Rong Bao
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A dialogue judge can identify a factual error yet miss what the user reported about the answer. We tested whether judges follow explicit rules for four observable outcomes in scripted dialogues about Earth's seasons and IPv6 address length. On the evaluation wording of a 2,304-response pilot, GPT-4.1 mini judged factual correctness accurately in 1,126 of 1,152 responses and the outcome in 496. Unnecessary abstentions accounted for 554 of its 656 outcome errors. Changing an irrelevant fact card to a relevant one resolved 30 abstentions on user reports and introduced three errors in 96 pairs, with the reports held fixed. On 48 previously evaluated inputs without cards, removing two abstention warnings left every outcome verdict unchanged. In a separate comparison on those inputs under the original prompt, GPT-4.1 mini abstained on all 64 judgments for which the evidence settled the outcome. GPT-4.1 abstained on 18 of 64, but made 13 unsupported assertions in 32 judgments with insufficien

---

### [80] Anomalous API Request Detection using LLM-Assisted Factorized Naive Bayes

**链接**: https://arxiv.org/abs/2612.15320
**作者**: Amir Mukeri, Ramesh Dhanalakota, Himanshu Gupta, Rakesh Mishra
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Detecting malicious API requests is difficult because legitimate changes, such as newly deployed endpoints, can be as rare as previously unseen attacks. A detector based on rarity alone therefore produces excessive false positives or misses novel threats. We present an unsupervised detection framework for general API request logs that combines Factorized Naive Bayes with lexical n-gram analysis and LLM-assisted triage. The framework normalizes each URI into a stable pattern signature and represents each request with more than 60 behavioral, structural, and contextual features. It converts the resulting joint probability into a surprise score, applies power-law damping, and weights the score by the amount of historical support for the pattern. This reliability weighting acts as Bayesian shrinkage: estimates from sparse patterns are treated cautiously, while well-supported patterns retain their full statistical strength. Reliability-tiered thresholds and a gated OR rule combine the proba

---

### [81] Possible Words: Morphological Productivity of LLM Italian Neologisms

**链接**: https://arxiv.org/abs/2612.15722
**作者**: Kaitlin Zahendra, Carmen Giohanna Pennella, Mattia Bressan (University of Trento - CIMeC)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We assess morphological productivity of LLM Italian neologisms in a Reverse Dictionary task, using human evaluation to assess the plausibility of the generated words, in an attempt to correlate high plausibility ratings with the types of morphological word formation strategies most prevalent in an existing corpus of human neologisms. The results show that, even though plausibility ratings did not relate directly with word formation strategies, the significant difference in plausibility found between the generations of the two LLM models employed may shed light on possible factors of neologistic plausibility.

---

### [82] StreamDLM: Streaming Video Understanding with Diffusion Large Language Model

**链接**: https://arxiv.org/abs/2611.38688
**作者**: Zifeng Wang, Jiangtao Wu, Junkun Chen, Jiacong Fang, Jingyi Liu, Haojie Zheng 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [83] DiscoAgent: LLM-Based Agents That Discover Context to Operationalize Theory in Trace-Based Learning Analytics

**链接**: https://arxiv.org/abs/2612.14896
**作者**: Dominik Glandorf, Seyed Parsa Neshaei, Fares Fawzi, Ekaterina Shved, Fatma-Bet\"ul G\"ures, Harvey Ngoe Kolle 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Trace-based learning analytics relies on indicators that operationalize theoretical constructs within a specific learning context. Developing such context-sensitive operationalizations requires substantial expert effort, limiting their scalability. We introduce DiscoAgent, an LLM-based agentic framework for contextualizing and operationalizing theoretical constructs from trace data. DiscoAgent first builds an understanding of a learning environment by interacting with its user interface and analyzing learner traces, then specifies and implements trace-based indicators for the theoretical constructs. We evaluate DiscoAgent across six diverse learning contexts, assessing context understanding and indicator variability, predictive value, construct relevance, and evidence fidelity. We also interview ten experts about their perceptions of DiscoAgent and preferences for human--AI collaboration. We find that DiscoAgent answers 92.6% of questions about learning contexts correctly. Experts judg

---

### [84] ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training

**链接**: https://arxiv.org/abs/2612.14277
**作者**: Gautam Singh, Kowshik Thopalli, Shashank Kushwaha, James Diffenderfer, Bhavya Kailkhura
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Although post-training on reasoning data has become a standard approach for improving the task-solving ability of large language models, it remains unclear what constitutes the right reasoning data mixture for a given target task. Prior work on data-mixture optimization has largely focused on pretraining, while optimizing reasoning data for post-training remains underexplored. In this work, we propose ReaDMi, a reasoning data mixture optimization approach that performs task-conditioned mixture-optimization over multiple attributes of reasoning data, such as domain and reasoning-trace length. We introduce a factorized parametrization of data mixtures that makes the multi-attribute combinatorial design space tractable. We sample a large set of candidate mixtures, conduct 200+ proxy post-training runs, fit a regressor, and perform regressor-informed search to identify the optimal mixture. Using OpenThoughts-3 as the source dataset, we find that task-aware reasoning-data mixtures improve p

---

### [85] MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing

**链接**: https://arxiv.org/abs/2612.15402
**作者**: Ruoxi Liu, Philipp Koehn
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-lingual representation alignment aims to improve large language model (LLM) performance in low-resource languages by encoding semantically equivalent inputs similarly across languages. This approach is motivated by the observed correlation between performance gaps relative to English and differences in middle-layer representations. Common alignment objectives, such as distance-based and contrastive losses, reward complete match between the representations of parallel sentences without explicitly distinguishing task-relevant differences from language identity. In a controlled steering experiment where we decompose cross-lingual representation differences into language and performance components, we find that steering along the full representation difference not only erodes output-language identity, but also yields smaller performance gains compared to steering along the estimated performance component. In practice, obtaining such a language agnostic alignment signal through decomp

---

### [86] MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training

**链接**: https://arxiv.org/abs/2612.11421
**作者**: Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang, Shaopu Song 等 (10 人)
**来源**: cs.AI cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [87] Residual Thinking Injection: Rethinking Soft Token Signals for LLM Reasoning Enhancement

**链接**: https://arxiv.org/abs/2612.14564
**作者**: Xuanbo Su, Guangyuan Dong, Tao Zhu, Hao Luo, Jiahui Qu, Kaijie Chen 等 (9 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive decoding collapses the soft next-token distribution into a single hard token at every step, irreversibly discarding the model's uncertainty about alternative continuations. Recent training-free methods such as Soft Thinking re-inject this signal by replacing the \emph{input embedding} with a soft mixture $\esoft$ and use an entropy-based stopping rule. We center the mixture on the emitted embedding to obtain the \emph{uncertainty differential} $\D = \esoft - \ehard$. Our method, \textbf{Residual Thinking Injection} (\ours{}), adds $\alpha\D$ to the post-attention residual stream of the first transformer block on the next decoding step. The differential carries two components at once: a direction, pointing away from the committed token toward the suppressed alternatives, and a self-scaling magnitude. In argmax-anchored probes, $\dnorm$ correlates with top-$K$ entropy (Pearson $r{=}0.93$--$0.96$ across four model conditions). \ours{} uses one development-tuned scalar $\alp

---

### [88] BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection

**链接**: https://arxiv.org/abs/2612.14246
**作者**: Xinlong Xu, Leiming Yan
**来源**: cs.CL cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge or reasoning. By formalizing GraphRAG retrieval as query-to-graph mapping, graph propagation, and graph-to-text projection, we identify a structural prompt-delivery vulnerability: the graph object that earns retrieval relevance need not be the text exposed to the large language model (LLM). The vulnerability allows query-aligned entries extracted from a routing block to gain graph access and propagate relevance, while projection returns their shared prompt-bearing document to the answer generator. To exploit this vulnerability, we design BadCarrier, a query-aware black-box document-injection attack that co-locates a query-aligned routing block and a prompt block in one document. Across Microsoft GraphRAG, HippoRAG 2, and PropRAG on

---

### [89] MedNav: Grounding LLM Agents in Executable Guideline Graphs for Surgical Procedure Coding

**链接**: https://arxiv.org/abs/2612.11687
**作者**: Amir Aghdam, Shawn Bonk, Mahdi Alizadeh
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [90] AtFree: Evidence Selection Before Prefill for Long-Context LLM Inference

**链接**: https://arxiv.org/abs/2612.14279
**作者**: Quan Li, Qimei Cui, Xinchen Lyu, Guoshun Nan, Xiaofeng Tao, Xinchen Zhang
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context large language models (LLMs) are increasingly used to interact with large document collections, including reports, research papers, and retrieved documents. Yet before generating the first token, a decoder-only LLM must process the full prompt during prefill, making long inputs slow and costly. Existing input-side selectors often score long-context chunks independently despite sparse and dispersed evidence, while key--value (KV) cache pruning operates on target-model states that become available only after the corresponding tokens have been processed. We introduce AtFree, an attention-free input-side selector: it removes low-utility context before prefill without using target-model attention signals, hidden states, or KV-cache contents. The unmodified LLM then processes the retained context with native attention. AtFree first forms a high-recall chunk pool and then composes complementary spans under the remaining budget using a state-dependent ranker trained on evidence-de

---

### [91] Seeing the Facts Is Not Enough: Repairing Upstream Faults in Staged LLM Agent Pipelines

**链接**: https://arxiv.org/abs/2609.32802
**作者**: Tianqi Bu, YuXuan Peng, Junteng Tu, Henghui Xiao
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] Super-P is the algorithmic complexity class of large language model training

**链接**: https://arxiv.org/abs/2612.13731
**作者**: Henry Han, Xiaodong Wang, Xiyang Liu, Lirong Ai
**来源**: cs.CC cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Complexity theory measures how the cost of a fixed program grows with the length of its input. Training a large language model breaks that frame. The task description stays fixed; the program grows instead. Parameters rise from 10^8 to 10^12, and each is updated trillions of times. An NP-hard objective becomes reliably solvable along the way. No existing class states this, because no machine model treats program size as a resource. We add that resource. A scale-indexed Turing machine has a uniform generator emitting a machine of declared size P, and a fixed local rule that updates it T times. Classical machines are the slice on which P is held constant. Within this model we define Super-P. It classifies algorithms, not problems. A process is in Super-P if its objective is NP-hard, its update rule costs polynomial time, and it has a critical scale below which it fails and above which it succeeds. We prove that exact-fit training of a one-block transformer is NP-complete; that a Super-P 

---

### [93] SwiftMem: Towards Lightweight and Efficient Memory for LLM Agents

**链接**: https://arxiv.org/abs/2612.15525
**作者**: Yang Liu, Zefang Zong, Li Zhang, Fang Liu, Yang Li, Peng Chen
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-based memory systems enable agents to autonomously manage long-term memories, but may introduce substantial token overhead through unnecessary retrieval and excessive memory returns. We propose SwiftMem, a lightweight and token-efficient memory system that uses plain text files and three simple memory tools. SwiftMem introduces memory probing to guide retrieval decisions, tag-based query enhancement to improve retrieval quality, and Adaptive Memory Subset Selection to balance retrieval utility and cost. Experiments on two benchmarks show that SwiftMem achieves superior memory performance while substantially reducing token consumption compared with existing tool-based memory systems (up to 1/2).

---

### [94] One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.14890
**作者**: Dongmin Li, Hao Ma, Weihao Zhang, Jinyuan Feng, Jingjing Huang, Zhiqiang Pu 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose a simple and effective method. When all rollouts for a prompt fail and receive the same reward, Group Relative Policy Optimization (GRPO) assigns each trajectory zero relative advantage. On selected training trajectories, the policy uses its own drafts to refine its actions, so TRACE needs no teacher or reference solution. GRPO uses the reward from the completed trajectory to train the policy only on the actions it took. In one FrozenLake run, about 25% of prompts yielded only failed trajectories near step 150 under TRACE, compared with 40% under GRPO. Even accounting for the time spent drafting, TRACE scored 9.2 percentage points higher on FrozenLake validation after one hour of training, averaged over five seeds. At evaluation, the agent acts directly in a single pass. Under this protocol, TRACE improved final success rates over GRPO by 12.8 percentage points on FrozenLake, 7.5-12.5 across the four BFCL v4 splits, and 12.5-15.0 across the three $\tau^2$-Bench domains.

---

### [95] VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation

**链接**: https://arxiv.org/abs/2612.15841
**作者**: Saeid Rajabi, Chengmo Yang, and Satwik Patnaik
**来源**: cs.AI cs.AR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown strong potential for generating Register-Transfer Level (RTL) code from natural language specifications. However, many LLM-generated designs are not synthesizable, making them unusable in chip design flows. Existing methods optimize LLMs for functional correctness or improve design quality, but do not directly fine-tune LLMs to produce synthesizable RTL, despite its importance. To bridge this gap, this work introduces VeriTune, the first synthesis-driven LLM alignment framework for RTL code gen- eration. VeriTune uses the synthesis engine as a deterministic, verifiable oracle to provide binary pass-or-fail feedback for preference alignment toward synthesizability, teaching a model the structural patterns to avoid by learning from its own synthesis failures. It further incorporates cross-model knowledge transfer to broaden this supervision beyond a single model's experience using other open-source models. We demonstrate the generalizability of Ver

---

### [96] NETSTOP: Network-Aware Test-Time Scaling for LLM Reasoning at the Edge

**链接**: https://arxiv.org/abs/2612.14117
**作者**: Beining Wu, Jun Huang, Liang Dong
**来源**: cs.NI cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Small reasoning models bring test-time scaling to the edge, where accuracy improves with longer reasoning while data remains on device. Yet on a weak embedded accelerator, every reasoning token costs time, while a far more capable frontier model is one call away over a variable-bandwidth link. Existing systems address only part of this problem. Efficient-reasoning methods stop a single model without considering the network, while routers commit each query before its difficulty is revealed. We propose NETSTOP, a network-aware optimal-stopping framework that decides after every reasoning token whether to continue locally, answer, or escalate the partial reasoning trace to a frontier model. NETSTOP measures reasoning progress through information velocity, defined as the rate at which step entropy decreases per token, using logits already produced during decoding. It then applies a bandwidth-adaptive two-threshold rule and a priced coordinator for shared-link contention. On a Jetson testbe

---

### [97] Current Data and Evaluation Practice Fail to Show Whether Content-Based Detection of LLM-Era Bots Works

**链接**: https://arxiv.org/abs/2612.16595
**作者**: Nan Li, Bo Kang, Tijl De Bie
**来源**: cs.SI cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-generated content is increasingly common on social media, rising concern over large-scale manipulation through advanced bots. AI-detectors are remarkably effective at detecting LLM-generated texts, and thus hold promise for detecting such social media bots. However, the length of social media posts is often well below the threshold above which AI-detectors are reliable. For this reason, social media bot detectors also exploit other modalities, such as network connectivity, profile information, and measures of coordination between suspected accounts. Although the use of such other modalities is important, we argue it is important to assess how much the text modality by itself can contribute to LLM-era bot detection, as a function of the number of posts available. Understanding this is important to enable the design of bot detection systems that maximally exploit post texts, and that are robust against current or future campaigns that better evade detection through other modalities. 

---

### [98] Context-Aware Intrinsic Reward for LLM Exploration

**链接**: https://arxiv.org/abs/2612.16560
**作者**: Ruiqi Shi, Sinno Jialin Pan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

---

### [99] NiCoRec: Numeric Inter-Model Consistency Recovery via Semantics-Preserving Planning

**链接**: https://arxiv.org/abs/2612.16696
**作者**: Bowen Jiang, Weixing Zhang, Jialong Li, Anne Koziolek
**来源**: cs.SE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Software systems are often described by several models, kept in different tools, that must stay consistent, for example, the total mass in a satellite system's design model must not exceed the bound in its requirements model. A broken constraint needs a repair: a short sequence of model operations that restores it. After each operation, however, the tools run their own consistency rules, which can change the values being repaired. We encode repair under these rules as a task for a standard numeric planner, so that the planner decides the repair. We prove that, if the encoding is faithful and the rules' execution order does not matter, the plans are exactly the valid repairs, the cheapest plan gives the cheapest repair, and a task without a plan has no repair. NiCoRec reads the model files with hand-written adapters or a large language model (LLM), writes the planning task with a deterministic encoder or LLM encoders, and replays every plan. On four modelling frameworks, NiCoRec is corr

---

### [100] Verification of Thoughts: Leveraging Intermediate Thoughts for Unsupervised LLM Output Verification

**链接**: https://arxiv.org/abs/2612.14731
**作者**: Aniya Aggarwal, Shivangi Bithel, Ankush Gupta, Arvind Agarwal
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Verifying the factual accuracy of LLM-generated answers, particularly for complex questions involving multistep reasoning over structured data with implicit assumptions, remains challenging. Existing methods often rely on ground truth answers or do not scale to large tables. We propose an unsupervised, scalable, and automated evaluation framework that assesses factual correctness by using LLM's own reasoning steps, e.g., Chain of Thought, which consists of intermediate steps the model follows to reach its final answer. These steps guide the evaluation of whether the answer is logically derived and grounded in the data. Our approach outperforms existing baselines, offering a scalable, interpretable, and unsupervised solution to validate LLM outputs in data-rich tasks.

---

### [101] When Logits Lie: Attacking and Defending Federated LLM Distillation

**链接**: https://arxiv.org/abs/2612.15974
**作者**: Sahar Ghoflsaz Ghinani and Elaheh Sadredini
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Federated distillation (FD) enables language models to collaborate by transferring knowledge without exchanging model parameters or private data. This supports heterogeneous federated learning while reducing communication overhead. However, this approach introduces a new attack surface: malicious clients can manipulate the logits they send to the server to promote an attacker-targeted token prediction. These poisoned submissions can remain statistically similar to benign submissions while altering the transferred knowledge, limiting the effectiveness of aggregation rules that rely on outlier detection. In this paper, we introduce TrustDistill-Attack, a client-side logit poisoning attack that promotes attacker-targeted predictions while maintaining statistical similarity to benign submissions. To counter this threat, we propose TrustDistill-Guard, a two-stage server-side defense that combines lightweight statistical screening with an LLM-based semantic consistency check to detect poison

---

### [102] Growing Old in Latent Space: Auditing Condition-Specific Reliance on Age in Emergency Triage with VAE-LLM Counterfactuals

**链接**: https://arxiv.org/abs/2612.16769
**作者**: Ariel Guerra-Adames, Marta Avalos, Oc\'eane Doremus, Cedric Gil-Jardine, Emmanuel Lagarde, Jean-Michel Loub\`es
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Age is a legitimate input to emergency department triage, since acuity rightly rises with age on average; the concern is that it may be applied too mechanically, pattern-matched onto a patient even when the presentation argues against it. This is condition-specific: older acute myocardial infarction (AMI) patients are undertriaged for atypical presentations, young stroke patients are dismissed as "stroke chameleons," and in older adults suicidal ideation goes unrecognized and psychosis is reattributed to organic causes. Auditing this is hard because age co-varies with vital signs, insurance, and arrival mode, and because not every age-dependent difference is bias: we count a shift as bias only when it runs against the documented acuity-age gradient. Adapting a paired-comparison counterfactual audit to age, we build four condition-specific MIMIC-IV groups of adults (18-40), generate older counterparts ($+40$ years) with a Transformer-VAE, and assemble notes from extracted atomic facts s

---

### [103] Controlled Memory Interference in Continual LLM Agents

**链接**: https://arxiv.org/abs/2608.07622
**作者**: Ao Ding, Hongzong Li, Shiqin Tang, Li Zhang, Liang Chen, Xuyang Chen 等 (7 人)
**来源**: cs.AI cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [104] Property-Guided LLM Program Synthesis for Planning

**链接**: https://arxiv.org/abs/2605.16142
**作者**: Andr\'e G. Pereira, Augusto B. Corr\^ea, Jendrik Seipp
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [105] CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation

**链接**: https://arxiv.org/abs/2612.16098
**作者**: Ke Chen, Kai Wang, Boning Xu, Yi Mao, Xin Zhu, Jie He 等 (9 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Online platforms widely use incentives to influence user decisions, making uplift modeling key to identifying individuals whose behavior is most likely to change under an intervention. Existing studies mainly focus on consumer-facing promotions such as coupons, discounts, and cashback. In contrast, we study a less-explored advertiser-side incentive setting, where an advertising platform encourages advertisers to adopt budget-increase recommendations through pop-up reminders and conditional rebates on advertising expenditure. The resulting decision requires identifying advertisers whose adoption is genuinely increased by the incentive, rather than those who would adopt naturally, despite sparse outcomes and absent counterfactual feedback. We propose CUPA, an LLM-augmented uplift learning framework. CUPA introduces a direct post-incentive response-uplift decomposition, which jointly predicts the adoption probability under incentive and the conditional average treatment effect through sep

---

### [106] From Software Engineer to Vibe Coder: How LLMs are Redefining Computer Programming

**链接**: https://arxiv.org/abs/2612.14747
**作者**: Tailia Malloy, Tegawend\'e F. Bissyand\'e
**来源**: cs.SE cs.AI
**匹配关键词**: Large Language Model, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This perspective article reframes computer programming in response to multi-modal large language model (MLLM) coding agents. Past definitions of the programmer emphasized analytical reasoning, pattern recognition, and logical understanding, and these definitions shaped how software engineers are educated and how teams organize their work. Earlier shifts in software engineering, such as the move from machine code to high-level languages, changed which skills were valued, but they did not displace the human author of the program. We argue that MLLM coding agents are different in kind, not only in degree, and that the rise of vibe coding makes this difference clearly visible. Vibe coding has introduced new concerns about security, maintainability, and accountability. We propose the Cognitive Software Engineering (CogSE) framework that provides a novel research agenda by grounding AI coding tools in cognitive science. The concrete contributions of this article are an analysis of the dimens

---

### [107] LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls

**链接**: https://arxiv.org/abs/2612.03312
**作者**: Sanghyeok Park, Hyekyo Jeong, Seungchan Baek, Kanghoun Lee, Eunchan Hwang, Namkug Kim
**来源**: eess.IV cs.CV cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [108] Sampling or Coordination? Cost-Accuracy Frontiers for Homogeneous Small-Model LLM Agent Workflows

**链接**: https://arxiv.org/abs/2612.15580
**作者**: Abel Yagubyan
**来源**: cs.DC cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent workflows such as debate often beat a single LLM call but spend several times the tokens. At the same budget, does coordinating calls beat sampling repeatedly with a majority vote (self-consistency, SC)? For a small language model (Qwen2.5-3B-Instruct, 4-bit, run locally) on GSM8K, MATH, MMLU, MMLU-Pro engineering and HumanEval, it did not: at equal or lower total-token cost, no debate, generator-evaluator or planner-executor workflow was detectably more accurate than the best SC or single-call configuration on any task, and on GSM8K and MATH debate used 3.1 times the tokens of the cheapest SC configuration at least as accurate. On the hardest MATH problems (levels 4 and 5), under a protocol fixed before any SC or coordination accuracy was computed, every workflow scored 5 to 8 points below SC of no greater cost. Four more models on GSM8K and MATH (two Qwen3 thinking models, Phi-4-mini, and Qwen2.5-3B unquantized) gave the same verdict under total and output tokens; the thi

---

### [109] Can LLMs Survive Analog In-Memory Computing Without Retraining?

**链接**: https://arxiv.org/abs/2612.13774
**作者**: Antonio Faria, Pedro G. Morais, Patrick Murray, Joao L. Vilaca
**来源**: cs.AR cs.ET cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Analog in-memory computing (AIMC) could cut the energy of large language model (LLM) inference by computing matrix-vector products inside memory arrays, but its arithmetic is noisy, and whether a published checkpoint can be programmed into such hardware without retraining is unknown. We address this with a pre-registered simulation study: 1,509 simulated chips, seven LLMs of 0.8 to 9 billion parameters, and five memory technologies (SRAM, CMOS, FeFET, ReRAM, PCM), evaluated on held-out GSM8K. We find that each model of 2B parameters or more has a sharp threshold in per-access read noise: accuracy is flat below it and collapses over a two- to three-fold rise. Measured on one technology, this threshold outperforms a single SNR threshold shared across models at predicting the survival class on all five: in an exploratory analysis it classifies 37 of 42 conditions above the accuracy floor correctly, against 29 (difference 8, 95 percent CI 1-15). It is also consistent with the lifetime fail

---

### [110] Cluster, Route, Escalate: Latency-Aware LLM Routing and Cascading on Self-Hosted Hardware

**链接**: https://arxiv.org/abs/2606.27457
**作者**: Yasmin Moslem, Magdalena Kacmajor, Vasudevan Nedumpozhimana, Ammar Abbas, Solmaz Panahi, Patricia Buffini 等 (7 人)
**来源**: cs.PF cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [111] Large Language Models Can Edit Robot Policies in Weight Space

**链接**: https://arxiv.org/abs/2612.14417
**作者**: Sungmin Cho, Jangwon Kim, Soohee Han
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent studies show that large language models can directly edit neural network weights without backpropagation. However, this capability remains largely unexplored in robot control, where policies must operate through continuous physical interaction. Here, we introduce EDIT (Editing Deployed Policies at Inference Time), a framework in which a large language model directly modifies the weights of a deployed locomotion policy without retraining. EDIT builds on the dual-system architecture common in robot foundation models, which pairs high-level reasoning (System 2) with low-level control (System 1). Whereas System 1 typically remains fixed after deployment, EDIT enables System 2 to modify its weights in response to changes in physical conditions or task requirements. We evaluate EDIT on simulated locomotion tasks and show that it can produce behaviors never learned during training and restore locomotion degraded by sensor or actuator faults. In fault recovery, System 2 receives no info

---

### [112] Two Pitfalls of Block-Replacement Search for LLM Compression: An Unreliable Objective and an Exploitable Pairwise Surrogate

**链接**: https://arxiv.org/abs/2611.35558
**作者**: Yuefeng Xu, Jun Yu
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [113] IRSTD-Agent: From Visual Perception to Interactive Cognition of Infrared Small Targets

**链接**: https://arxiv.org/abs/2612.16212
**作者**: Yimin Fu, Songbo Wang, Baicheng Pan, Shangke Ouyang, Zhunga Liu, Michael K. Ng
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Infrared small target detection (IRSTD) aims to accurately identify targets embedded in complex backgrounds from infrared images. However, existing IRSTD methods typically remain confined to perceiving target locations and morphology from visual inputs, with limited capability for semantic interpretation of the detected targets. Moreover, current perception paradigms generally follow a static output formulation, but fail to support adaptive analysis and reasoning in response to diverse task requirements. To overcome these problems, we propose IRSTD-Agent, a novel agentic IRSTD framework that extends conventional visual perception toward interactive cognition of infrared small targets. Specifically, IRSTD-Agent employs a joint perception module to provide reliable visual-linguistic observations that support reasoning and planning by a pretrained large language model (LLM) controller and subsequent action execution. First, we adopt a structured reference generation strategy to enrich exi

---

### [114] BRepAssemblyLLM: Reasoning over BReps for Executable CAD Assembly

**链接**: https://arxiv.org/abs/2612.16240
**作者**: Haopeng Sun, Sheng Jin, Wentao Liu, Chen Qian
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> CAD assembly requires identifying which faces or edges mate and determining how to position one part relative to the other. We introduce BRepAssemblyLLM, to our knowledge the first geometry-conditioned large language model (LLM) framework to predict both the mating-entity indices and the rigid transform from two native boundary representations (BReps). Our Topology-Aware BRep Encoder aggregates features from incident faces and edges, allowing the LLM to distinguish similar mating candidates by their surrounding geometry. The LLM selects one entity from each part, and their local frames provide the reference for predicting the relative pose. Our three-stage training strategy combines BRep--text alignment, supervised mating-entity selection, and CAD-guided group relative policy optimization (GRPO) over complete assembly actions, rewarding surface contact and penalizing interpenetration for valid placements of correctly matched entities. On the Fusion360 Gallery benchmark, BRepAssemblyLLM

---

### [115] Learning to Translate from Soft to Hard LLM Prompts

**链接**: https://arxiv.org/abs/2605.27642
**作者**: Pitipat Kongsomjit, Suryansh Goyal, Jacob Whitehill
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [116] Learning from Team Preferences without Seeing Teammates: Marginal DPO for LLM Teams

**链接**: https://arxiv.org/abs/2612.08988
**作者**: Zeyu Liang, Hongliang Liang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [117] When English Says Only "You": Script and Social Register in LLM Generation

**链接**: https://arxiv.org/abs/2612.15419
**作者**: Madhu Sudhan Rao Beesetty, Surbhi Sharma, Deepa Batlahalli Shivanna
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Does requesting Latin-script romanization change the address register an LLM chooses when translating English "you"? We test eight models from five vendors on seven languages, with 242 message frames in three social contexts. Under the tested prompts, judges label romanized output as more familiar in every language; the instruction's friend cue may contribute. Judge-derived sensitivity does not detectably decrease in Telugu or Kannada (Telugu is exploratory), and increases in Hindi under both LLM judges. The predicted ordering by romanized volume reverses under the primary judge only. Urdu moves like Hindi; Russian loses sensitivity, mostly through one or two models. Bengali and Japanese estimates depend on judge coding. Hypotheses were preregistered; analysis deviations are disclosed. All effects are judge-derived. Partial post-review human analyses do not replace submitted results: Telugu agreement is below the registered gate, pooled judge-human kappa gaps exceed 0.10 at point estim

---

### [118] Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth

**链接**: https://arxiv.org/abs/2612.17256
**作者**: Tatiana Bielakova
**来源**: cs.LG cs.CL stat.ME stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units. More generations reduce uncertainty within tasks, while more tasks provide information across tasks. We study this breadth--depth trade-off in sequential paired model comparison using a bounded task-level aGRAPA e-process with generation depth selected predictably from completed tasks. We relate the classical cost-optimal allocation rule to local e-value growth and derive an effect-aware depth under the quadratic aGRAPA approximation. Across the cost scenarios, the data-driven policies averaged over the six discovery-selected HumanEval comparisons differed from the validation-best fixed depths by at most 1.1 percentage points in rejection probability and 1.5 percentage points of budget in restricted decision cost.

---

### [119] Multiplicity Amnesia and Paralysis in LLM Data Agents

**链接**: https://arxiv.org/abs/2612.15333
**作者**: Peter S. Eldridge, Mateusz Faltyn, Minh Nguyen
**来源**: cs.AI cs.DB
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents with SQL access to data warehouses test many subgroup hypotheses and report the most striking. We study two failure modes: unassisted agents lost count of their tests and reported noise (multiplicity amnesia), while some prompted to be rigorous over-corrected and reported almost nothing (multiplicity paralysis). We compare a statistician prompt, stratified statistics, and SignalGuard, a ledger that counts every hypothesis the database evaluates and certifies findings against the correlation-adjusted breadth of the search. In two pre-registered studies (328 sessions, four frontier models) on synthetic credit warehouses with known ground truth, unassisted agents reported spurious subgroups in 18 of 28 null-warehouse sessions, against 0 of 28 for both SignalGuard and a prompted statistician (one-sided Fisher p = 6.2e-8); the statistician recovered 13.9% of planted signals, SignalGuard 55.6%. The safety gap replicated on new seeds (21 vs. 4 of 28; p = 4.6e-6). A statistician wit

---

### [120] BLPO: Beyond-Local Policy Optimization for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2611.03005
**作者**: Xuanren Chen, Chongyang Tao, Wenpeng Hu, Yong Wang, Bo Deng, Xinlei Zheng 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [121] On-Policy Consistency Training Improves LLM Safety with Minimal Capability Degradation

**链接**: https://arxiv.org/abs/2605.21834
**作者**: Andy Han, Kristina Fujimoto, Avidan Shah, Kiet Nguyen, Kai Xu, Chen Yueh-Han 等 (8 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [122] FragMCTS: Fragment-Constrained LLM Sampling Guided by MCTS for Multi-Objective Molecule Generation

**链接**: https://arxiv.org/abs/2612.16789
**作者**: Hao Tuo, Xuanning Hu, Xueyan Liu, Bo Yang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-objective molecule generation aims to design molecules that simultaneously satisfy multiple properties, which has garnered significant attention due to its potential for improving therapeutic efficacy, safety, and resistance mitigation. For this task, fragment-based methods offer chemically meaningful and interpretable generation units. However, existing approaches typically rely on predefined fragment libraries and rule-based assembly templates, restricting exploration to a closed fragment space. Accordingly, we propose FragMCTS, a fragment-based multi-objective molecule generation framework that couples Pareto-aware Monte Carlo Tree Search (MCTS) with LLM-based molecular sampling. By using LLMs as open-ended fragment-conditioned molecular samplers, FragMCTS introduces new fragments from generated molecules to progressively expand the fragment library during search, while Pareto-aware MCTS uses multi-objective feedback to guide generation toward promising subspaces. Together, th

---

### [123] Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts

**链接**: https://arxiv.org/abs/2612.07555
**作者**: Ahmad Mohammadi, Ivan Habernal
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [124] Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches

**链接**: https://arxiv.org/abs/2612.14920
**作者**: Lulwah Al-Harigy, Hana Al-Nuaim
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many organizations lack affordable legal expertise to review employment contracts for compliance, and manual review is slow and error-prone. To our knowledge, no prior work has addressed automated compliance checking of Arabic employment contracts under the Saudi Labor Law, and no dataset exists for this purpose. We introduce AraEmpCont, the first publicly released LLM-generated (GPT-4.1) dataset for clause-level compliance checking of Arabic employment contracts, comprising 627 clauses for fine-tuning and 227 expert-validated clauses for evaluation (93.6% reviewer agreement on 250 candidate clauses). The proposed system combines Large Language Models (LLMs) with Retrieval-Augmented Generation (RAG) over a FAISS index of the Saudi Labor Law, grounding each verdict in cited articles. Four approaches (Baseline, Fine-tuned, RAG, and Hybrid) were evaluated across eighteen model configurations using six metrics: Factual Correctness, Answer Accuracy, Semantic Similarity, Exact Match, Answer 

---

### [125] EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters

**链接**: https://arxiv.org/abs/2612.16120
**作者**: Haoyang Yan, Zengyang Shao, Yuan Bai, Dong Li, Guanhua Chen, Eric HY Lau 等 (10 人)
**来源**: cs.AI cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Timely estimates of epidemiological parameters, such as serial interval and reproduction number, are critical for informing public health decisions, particularly during disease outbreaks. However, systematic reviews used to synthesize these parameters remain labor-intensive and time-consuming. Here, we developed EpiParamAgent, a large language model (LLM)-based agent that automates the systematic review workflow from a user-specified Boolean query to final parameter estimation, without human intervention. Evaluated on 22 published systematic reviews of COVID-19 and mpox, collectively comprising 12,758 records, EpiParamAgent completed each review workflow within hours, while producing parameter estimates that closely matched those reported in the source reviews. For COVID-19, the mean absolute errors were 0.19 days for serial interval, 0.47 for reproduction number, and 0.54 percentage points for fatality rate; the corresponding errors for mpox were 1.20 days, 0.02, and 1.54 percentage p

---

### [126] Validating the Decision Basis of LLM Resume Screeners

**链接**: https://arxiv.org/abs/2612.17139
**作者**: Hoon Cho, Eliza H. Berman, Emily Black
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to screen job applicants, raising concerns about their efficacy and fairness. Existing audits of LLM hiring examine decisions: whether outcomes differ across demographic groups, or whether more qualified candidates are preferred in aggregate. Such audits cannot reveal how a model weighs each qualification, or whether it weighs them the same way for different applicants, both of which bear on legal requirements to demonstrate whether a screening procedure is job-related. We introduce a framework for validating an LLM's decision basis: how much each job-relevant qualification counts toward the model's evaluation score of an individual applicant, measured through controlled changes to resumes. Applying the framework to ten models, synthetic and real resumes, and seven job postings, we find improving a single qualification on a resume leaves its score effectively unchanged or even lower in 24% of tests. Models also weigh qualifications dif

---

### [127] From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail

**链接**: https://arxiv.org/abs/2612.15411
**作者**: Sourish Dey
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. Business questions such as "which lever should I pull, and by how much?" cannot be answered reliably from historical correlations: a promotion timed around a holiday can look more effective than it really was. We present a framework that couples causal inference with a conversational agent, so a non-technical user can ask such questions in plain language and receive an answer grounded in estimated cause and effect. An inference layer estimates how an intervention's effect varies across contexts and turns this into a confidence-qualified recommendation, while an agentic layer interprets the question, calls the right analysis, and audits its answers. On a large public retail dataset, two markdown levers each show a significant average effect, but neither survives further testing: one fails a fixed-effects c

---

### [128] Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design

**链接**: https://arxiv.org/abs/2612.16837
**作者**: Niki van Stein
**来源**: cs.AI cs.NE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how to control it. We can read from the model's state of the code it writes, if a generated algorithm will crash or not (AUROC 0.85) and this transfers to an unseen problem. We also show that the models do not act on the score of a single parent, they mostly follow the parent code and the error trace in the prompt. Finally, we propose to steer the language model mechanistically to generate either more exploration or exploitation focused algorithms. Steering towards exploitation narrows the design sp

---

### [129] Joint Treatment Effect Estimation from Incomplete Healthcare Data: Temporal Causal Normalizing Flows with LLM-driven Evolutionary MNAR Imputation

**链接**: https://arxiv.org/abs/2605.05125
**作者**: Olivia Jullian Parra, Sara Zoccheddu, David Catalan Cerezo, Tom Forzy, Franziska Ulrich, William Sutcliffe 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [130] Forensic Localization in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.09438
**作者**: Anjun Gao, Yueyang Quan, Yufei Xia, Zhuqing Liu, Minghong Fang
**来源**: cs.CR cs.AI cs.DC cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [131] Cooperation Bench: Tools Are Easy, People Are Hard

**链接**: https://arxiv.org/abs/2612.15271
**作者**: Razvan-Gabriel Dumitru, Tu Trinh, Edgar Arakelyan, Kelvin Luu, Rohit Agarwal, Andrew Liu 等 (10 人)
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An agent can get every tool call right and still fail the job. Large language model (LLM) agents are starting to take on office work for enterprises, such as reading mail, updating records, and drafting documents, yet existing benchmarks mostly grade whether an agent can handle its tools. This work is done with other people, and that is the hard part: asking the colleague who knows, waiting for the one who decides, and telling those who are affected. We introduce Cooperation Bench, a benchmark that grades these three things in tasks where an employee is away and leaves one request behind. The agent takes over the employee's accounts and has to finish the job with live colleagues who take a few minutes to reply and hold information the agent can learn only by asking. The workplace does not stand still, as the clock runs at real speed and new messages arrive while the agent works. Cooperation Bench has 75 tasks, 25 public and 50 private, set in one simulated property-management company w

---

### [132] State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification

**链接**: https://arxiv.org/abs/2612.16239
**作者**: Zehua Zhang, Han Zhang, Shiyuan Wang, Weilun Liu, Yifan Yang, Lanyu Li
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a language-model agent clears recent tool history, it may reread candidate pages it already scanned. We compare checklists with entries in ID order and state counts to checklists with the same facts under state headings. In 96 Claude Haiku 5.5 continuations on 12 synthetic invoice and ticket batches, we scripted shared scan prefixes and cleared history after two or four pages. Grouping reduced mean exact rereads of cleared pages over the next 20 tool calls from 10.21 to 4.73 per run (paired difference -5.48, descriptive 95% interval [-6.85,-4.06]). Almost all of the difference came after the first call. By call 160, 43/48 grouped and 30/48 count-augmented runs had finished cleanly. Most additional completions came from invoice batches.

---

### [133] The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)

**链接**: https://arxiv.org/abs/2612.14107
**作者**: Aichun Huang and Xiang Li and Kaiwen Shen and Haixin Duan and Zheli Liu
**来源**: cs.CR cs.AI cs.OS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents write files, run shells, and send requests with their user's authority, yet follow instructions that attackers can plant in web pages, tool descriptions, and files. Today's defenses live inside the agent, policing its text or individual tools, so the agent can influence them, a shell bypasses them, and nothing recalls an effect once it leaves the machine. Operating systems solved this problem for untrusted programs with a reference monitor outside the program; agents need one too. We present AaOS, to our knowledge the first operating-system kernel that runs an LLM agent as an untrusted program. Unlike existing agents, which trust their own runtime, AaOS places the agent in ring 3 beneath a root daemon that decides every effect by deterministic rules, never by model-written text. Four designs realize it: (i) process-level mediation, which confines typed tools, shells, and child processes to one kernel-controlled boundary; (ii) transactions that classify effects by whether the

---

### [134] FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning

**链接**: https://arxiv.org/abs/2612.17241
**作者**: Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in detail, to assess how mathematical competence emerges in a language model. The competition results serve primarily to show that it clears a meaningful bar of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42 points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a Silver medal. Our approach combines supervised fine-tuning, mu

---

### [135] Visitor Acceptance of a Hybrid Human-AI Walking Tour

**链接**: https://arxiv.org/abs/2612.14714
**作者**: Mark Bugeja, Matthew Kenely, Matthew Mangion, Dylan Seychell
**来源**: cs.AI cs.CY cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational technologies are reshaping heritage interpretation, yet field evidence from live guided tours remains scarce. This paper presents an exploratory pilot study of a hybrid human-AI walking tour in Valletta, Malta, in which visitors conversed with large language model (LLM) personas of historical figures alongside a licensed human guide. Post-tour questionnaires (n = 34) measured omnichannel seamlessness, parasocial interaction, narrative transportation, and perceived informational value, all showing strong internal consistency (alpha = .85-.88). Results reveal a satisfaction-preference paradox. Nearly all visitors (97%) rated the experience positively, yet a majority (53%) still preferred purely human-guided tours and only 18% preferred the hybrid format. Parasocial interaction with the historical persona, not technical seamlessness, was associated with both satisfaction and format preference. The setting constitutes a most likely case. Respondents were predominantly freque

---

### [136] Faithfulness Under Pressure: Evaluating Hallucination Detectors for Financial RAG

**链接**: https://arxiv.org/abs/2612.15528
**作者**: Mingshu Li, Jingrao Lyu, Nathalia Castellanos, Kriti Dutta, Adam Boncz, Anna Grigoryan 等 (8 人)
**来源**: cs.CL cs.LG q-fin.ST stat.ME
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-augmented generation (RAG) is increasingly used in financial applications where generated answers must be grounded in specific documents, filings, or disclosures. Yet even with relevant context, answers may contradict, overextend, or misinterpret the supplied evidence. This paper presents a comparative study of intrinsic hallucination detection for financial RAG, where the task is to determine whether an answer is faithful to a supplied question-context pair. We evaluate DSPy-based prompt optimization, fine-tuned detectors, encoder-based detectors, and LLM-as-Judge frameworks across public benchmarks and finance-specific settings. To examine finance-specific behavior, we construct FinDER-HD, a balanced hallucination-detection benchmark derived from FinDER by synthesizing unfaithful counterparts for faithful financial question-context-answer examples. We further evaluate filing-scale robustness on PHANTOM, which varies context length, evidence position, and filing type. Result

---

### [137] Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets

**链接**: https://arxiv.org/abs/2612.14317
**作者**: Jie Jin, Ziyin Ma, Min Yin, Jinyu Chen, Haigang Song, Zhaoyi Zhang 等 (8 人)
**来源**: cs.CL cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speech generators are usually built on representations chosen for how faithfully they reconstruct audio: acoustic codec tokens or semantic speech tokens. We argue for a second criterion: how close a generator trained under a fixed budget gets to the representation's own reconstruction reference, which we call writability. We train the same 350M autoregressive talker, with the same data, architecture, steps and audio exposure, to write ten targets. With reconstruction references within 0.4 CER points, the writability gap on long Chinese and English replies is +0.4-0.8 points for the audio encoder space of a speech LLM (before or after its projector), +1.9 for semantic S3 tokens at a matching frame rate, and +2.9 for codec tokens, across two training seeds. Discreteness accounts for a large part of the codec's gap: regressing the continuous latent of the same codec, rendered by the same decoder, lowers it to +0.9-1.2, though independent recognisers still place it behind the encoder space

---

### [138] EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices

**链接**: https://arxiv.org/abs/2612.17232
**作者**: Ahmed Heakl, Abdelrahman Elsayed, Rana Zayed, Abdelrahman M. Shaker, Fahad Shahbaz Khan, Salman Khan
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs. Rebuilding the context at every step is slower than real time, keeping only recent frames forgets the past, and most models answer before the awaited event and keep answering after it. The fix for all three is to avoid redundant work, which a video assistant pays for at every chunk. We present EfficientStream, a streaming video LLM that does not rebuild its context at every step, stores each chunk once, and is trained to answer once per event. It caches the context and, in hybrid models, evicts old chunks only from the attention layers. Evicted keys and values go to disk, and a question about the past places them back without re-encoding any frame. We trace early and redundant answers to training streams that end at the answer and do not show the model its mistakes. Timing correction ex

---

### [139] What and How: A Content-Style Dual-View Framework for Machine-Revised Text Detection

**链接**: https://arxiv.org/abs/2612.14875
**作者**: Zhe Luo, Di Wu, Xuezheng Liu, Chunyu Guo, Guocong Quan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The widespread adoption of large language models (LLM) has led to a proliferation of machine-revised text-such as polished, expanded, or rewritten text-across diverse domains, posing serious threats to information integrity and credibility. In response, a variety of detection methods have been developed to differentiate between human-written text (HWT) and machine-revised text (MRT). However, most existing methods predominantly rely on likelihood- or distribution-based statistical features to capture LLM fingerprints, resulting in detectors that are overly sensitive to surface vocabulary preferences and fluency patterns. Consequently, these models often degrade substantially under distribution shifts, particularly when transferred to new domains or tasks. To address this issue, we design a novel Content-Style Dual-view Framework (CSDF) that jointly leverages Content ("what is written") and Style ("how it is written"), enabling more accurate detection across diverse domains and tasks. T

---

### [140] Async Attention

**链接**: https://arxiv.org/abs/2612.13771
**作者**: Jonas Knupp, Sohir Maskey, Philipp Scholl, Kristian Kersting
**来源**: cs.LG cs.CL cs.DC cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-context LLM decoding is slow and memory-intensive since layers wait for attention to read a growing KV cache that fills scarce GPU memory. We introduce asynchronous attention (async attention), which delays the use of attention outputs to later steps, taking attention off the critical path. During decode, async attention can run in parallel with subsequent layers, be batched across adjacent tokens to share KV-cache reads, or run as sparse attention/retrieval on CPU over an offloaded KV cache / vector database, hiding its latency while keeping GPU memory usage constant. Prefill and sequence-parallel training are not sped up. We run controlled ablations at a scale of ~12B-parameter MoEs and ~3.5T training tokens. Average accuracy drops by 0.3 percentage points. In exchange, across context lengths of 128k-10M, async attention reduces the attention decode latency by 1.9-4.9x (dense on GPU), 3.3-7.5x (sparse on GPU), and at least 52-124x (sparse on CPU).

---

### [141] M-Claw: Synthesizing High-Quality Multilingual Instruction Data through Expert-Guided Multi-Agent Collaboration

**链接**: https://arxiv.org/abs/2612.16525
**作者**: Yilun Liu, Lingqi Miao, Shimin Tao, Li Zhang, Chenxin Liu, Haofeng Li 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multilingual instruction tuning teaches large language models (LLMs) to follow requests in different languages. Because expert curation is costly, existing methods synthesize instruction data by machine-translating examples or generating new ones with an LLM. However, synthesis poses two quality challenges. (1) Each instruction must make sense in the target language, and its answer must be correct and appropriate to the local context. (2) A dataset must cover a broad range of tasks and domains, yet generation can repeat the same task across languages. A single LLM can struggle to simultaneously inspect individual answers and tracking what the dataset still needs, while in a fixed data cleaning pipeline, findings from later stages cannot guide another edit or a new round of task generation. To address these challenges, we propose M-Claw, a four-agent framework that follows the workflow of language experts to synthesize high-quality multilingual instruction data from seed instructions. F

---

### [142] FINCH 2.0: Knowing When Not to Answer in Conversational Financial Text-to-SQL

**链接**: https://arxiv.org/abs/2612.14463
**作者**: Avinash Kumar Singh, Shikhar Dave. Bhaskarjit Sarmah, Stefano Pasquali
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models perform well on single-turn text-to-SQL but degrade on multi-turn, ambiguous, or analytically complex questions. Existing benchmarks test these capabilities separately, and none combines a per-turn decision to answer, ask for clarification, or refuse with compound queries and adversarial variants of the same turns. We address this gap in finance. A seeded planner fixes each conversation's structure over 43 protocols in six series before an LLM writes any text, yielding FINCH 2.0: 16 databases in 7 financial verticals, with 469 tables, 3,674 columns, 13,024 conversations, and 176,860 turns, of which 158,118 are answerable question-SQL pairs. Automated checks validate every turn, and seven domain experts rate 86.0% of 1,287 sampled turns fully correct (95.7% in the test split). On a 2,400-conversation test split, three open-weight models refuse unanswerable questions reliably (recall 89.5-95.3%) but ask on only 34.9-57.7% of turns that need clarification; all fall b

---

### [143] Reliability Must Be A Protocol-Level Requirement of the Agentic Web

**链接**: https://arxiv.org/abs/2612.16953
**作者**: Vishesh Narayan, Faizan Wajid, Ashok Agrawala
**来源**: cs.AI cs.CL cs.DL cs.ET cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reliability is a core but currently unsatisfied requirement of the Agentic Web, the emerging ecosystem of LLM-powered agents coordinating via standardized APIs such as MCP and A2A. Prevailing agent communication protocols adopt stateless, request-response interaction models that cannot prevent false commitments: cases where an agent confidently commits an incorrect answer after receiving a semantically corrupted tool response that passes transport-layer validation intact. Because such corruption is invisible to the protocol, output verification is required independently of model intelligence. To examine whether a session-layer design can address this gap, we implement the Agent Contract Protocol (ACP), a proof-of-concept protocol built on three primitives: persistent context handles, structured error signaling, and deterministic task bounds. We evaluate ACP against MCP across four published benchmarks: APPS (code generation), InterCode-Spider (multi-turn SQL), SWE-bench Verified (softw

---

### [144] ASSAY: Testing Harness Edits Where the Agent Fails

**链接**: https://arxiv.org/abs/2612.17171
**作者**: Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may succeed with the original harness or along a path where the edit never activates. We introduce ASSAY, which treats each candidate edit as a hypothesis about what would happen if the harness intervened at a particular execution state. ASSAY organizes trajectories into a prefix tree to identify states where successful and failed runs diverge. It then branches from the same state and conducts paired counterfactual runs with and without the edit. Finally, a sequential test repeats these paired runs on held-out states unseen during proposal generation and keeps the edit only if it

---

### [145] CoSTA: Conversation State-Aware Routing for Multi-Turn Assistants

**链接**: https://arxiv.org/abs/2612.15189
**作者**: Bhavyaa Goyal, Kartik Basavaraj Angadi, Wiktor Sobanski, Sourav Verma, Hooman Sedghamiz, Knarig Arabshian 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language-model routing must match model capabilities to task demands that may be unclear from the latest user message in multi-turn conversations. We introduce CoSTA (Conversation State-aware Tier Assignment), which uses a fine-tuned open-weight router to select one of four ordered model tiers before the assistant generates its response. Inputs include the current user message, summaries of earlier turns and tool activity, previously used tool names, and conversation turn count. We label 8,047 enterprise-assistant turns using five language-model judge majority vote and fine-tune 15 open-weight models with Low-Rank Adaptation (LoRA) separately on the latest message alone and on conversation context. In single-run comparisons, conversation context yields higher tier-label accuracy than latest-message-only input for 13 of 15 models. For broader evaluation, we develop a 6,000-example synthetic benchmark generated by an LLM using real enterprise examples to reflect task patterns and complex

---

### [146] VaniSetu: A Human-AI Collaborative Framework for Scalable Conversational Speech Corpus Creation in Low-Resource Settings

**链接**: https://arxiv.org/abs/2612.13852
**作者**: Rishabh Kumar, Dhruv Kudale, Chriss Philip Saji, Abhinav Painuli, John Nirmal, Ganesh Ramakrishnan
**来源**: cs.HC
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present VaniSetu, a human-AI collaborative framework for constructing high-quality speech corpora in low-resource languages. As a case study, we apply VaniSetu to create KrishiVani, a Hindi dataset of agricultural speech. VaniSetu integrates automatic speech recognition (ASR), lightweight and large language model-based post-correction, and structured multi-stage human validation implemented through an enhanced annotation tool, Vagyojaka. Our key technical contribution is a role-separated, incentive-linked validation architecture (Annotator to Validator to Verifier) with threshold-gated quality control, which, to our knowledge, has not been previously deployed for low-resource Indic conversational speech corpus creation. In a controlled annotation study, we show that mT5-based post-correction yields a 61.1% reduction in annotation effort, while preserving transcript fidelity. We further show that smaller fine-tuned LMs outperform larger LLMs for in-domain correction.

---

### [147] CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training

**链接**: https://arxiv.org/abs/2612.16393
**作者**: Zhiqiang Tan, Sijie Wang, Wenxiang Lin and Shaohuai Shi
**来源**: cs.LG cs.DC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning (RL) post-training alternates between generating response trajectories during rollout and updating policy weights from completed trajectories. In asynchronous RL, new policy versions arrive while long-tailed trajectories from older versions are still decoding in shrinking batches. Because LLM serving engines bind each rollout instance to one policy version at a time, new-version requests cannot fill these idle batch slots, forcing existing systems either to interrupt unfinished trajectories and rebuild their KV caches or to isolate versions on separate instances. Yet policy consistency is required per trajectory, not per rollout instance. We present CoRoll, an asynchronous RL system that batches trajectories from multiple policy versions while keeping each on its bound policy. CoRoll builds on the observation that consecutive RL policies in our workloads differ in less than 1% of their BF16 weight bytes. Each instance stores its oldest active policy as a dense an

---

### [148] Pylon: Exploiting Video Codec Structure for Efficient Agentic Video Analytics

**链接**: https://arxiv.org/abs/2612.14823
**作者**: Wenyan Chen, Yulin Zou, Francisco Romero, Dmitrii Ustiugov
**来源**: eess.IV cs.CV cs.DC cs.MM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic video analytics systems answer queries over long videos via iterative evidence retrieval and vision-language model (VLM) inference. Serving concurrent queries over shared video corpora incurs substantial compute and GPU memory costs for visual encoding and LLM prefilling. Yet our characterization reveals that much of this work is redundant: even distinct queries frequently converge on overlapping video intervals across timescales from seconds to minutes. However, existing evidence organization can yield different visual inputs even for overlapping events, limiting computation sharing, while caching intermediate states competes with active queries for GPU memory. Our key insight is that video codecs already expose frame organization and prediction dependencies to guide execution: keyframes (anchors) delimit query-independent frame ranges, while motion vectors and residuals (deltas) encode how dependent frames derive from their references. We present Pylon, an agentic video analy

---

### [149] Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation

**链接**: https://arxiv.org/abs/2612.15967
**作者**: Brian Jalaian (University of West Florida), Venkat R. Dasari (DEVCOM Army Research Laboratory)
**来源**: cs.LG stat.ME stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous research loops now run unattended: an agent proposes a change, trains, compares against the incumbent, and keeps the change if the number improved. Deployed loops such as Karpathy's autoresearch decide on a single run. Whether that is sound depends on one ratio, $\rho$, between the effect the loop is hunting and the standard deviation of re-executing the same code. We measure it for a published LLM distillation-and-quantization pipeline, re-executing each of 16 conditions 30 times under a pinned evaluation environment (480 runs, 7680 logged hyperparameter trials). Before 4-bit quantization the replicate SD is 0.09-0.32 accuracy points; after it, the metric the pipeline reports varies by 0.21-0.89. Quantizing the same trained model again varies about as much as a fresh re-execution does: the quantizer adds noise of its own. The optimizer effect the pipeline was built to find is not detected (0.00 +/- 0.07 points, inverse-variance pooled), so $\rho \le 0.13$ for the pooled eff

---

### [150] LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation

**链接**: https://arxiv.org/abs/2612.14821
**作者**: Yuanhe Guo, Yunkai Ji, Ninghao Lu, Liuyang Bai, Haoming Liu, Hongyi Wen
**来源**: cs.AI cs.CV cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The rapid growth of LoRA adapters for text-to-image diffusion models has made them difficult to understand, evaluate, and search beyond thumbnails and accompanying documentation. We introduce LoRA Scope, a framework that represents each LoRA by what it changes: the CLIP-space difference between matched base and LoRA-adapted generations. It connects three complementary components via diagnostic prompts and generated images. LoUPE (LoRA Understanding through Prompt Exploration) constructs adapter-specific diagnostic prompts using LLM-guided exploration and VLM-guided refinement; the LoUPE Score measures the stability, precision, and strength of the induced changes and correlates with human judgments; and LoCAL (LoRA CLIP Aligner) aligns LoRA weight representations with CLIP embeddings of these prompts and LoRA-generated images through learned query adapters, enabling both text- and image-to-LoRA retrieval without query-time diffusion generation. On a large corpus of real-world LoRAs, LoR

---

### [151] Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection

**链接**: https://arxiv.org/abs/2612.15449
**作者**: Md Mizanur Rahaman Nayan, Azad J Naeemi
**来源**: cs.LG cs.AR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model. In this work, we present an energy efficient, fast and scalable time-domain similarity search engine with three contributions. First, a reconfigurable chunk interconnect supports variable vector dimensions with multiple connection configurations, reducing transmission-gate count by 79.2% versus all-to-all connection for 16 CAM chunks with 4 max connection per row. Second, a top-1 selection circuit operates directly on time-domain distances, using triggered level-sensitive latches that require fewer transistors than edge-triggered latches and provide a tunable latching window. Third, a counter-controlled latching window enables fixed-radius search, retrieving all neighbors within a programmable time-distance of the top-1 candidate. Implemented in TSMC 28nm, we achieves 2.1 ns latency an

---

### [152] How Trustworthy Are Partial Spoof Detectors? A Cross-Domain Operational Audit for Speaker Recognition

**链接**: https://arxiv.org/abs/2612.15384
**作者**: Yash Sukhdeve (1), Ajan Ahmed (1), Masudul H. Imtiaz (1), ((1) Department of Electrical and Computer Engineering, Clarkson University, Potsdam 等 (7 人)
**来源**: cs.LG cs.AI cs.CR cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Partial spoof detection is harder than full-utterance detection because only a small part of the signal is manipulated. At the same time, the rest stays bonafide, so a detector needs to decide both whether an utterance is manipulated and where it happens. Existing systems do well on PartialSpoof, but newer datasets use more realistic attacks (LLM-guided word replacement, modern multilingual TTS, neural speech editing), so it is unclear whether cues learned from older attacks still transfer or whether different architectures fail in different ways. We audit three representative localization detectors, MRM, BAM, and CFPRF, across PartialSpoof, LlamaPartialSpoof, PartialEdit, and the English subset of HQ-MPSD, with thresholds calibrated in-domain and applied without target-domain recalibration. Detectors that perform well on PartialSpoof degrade sharply once the attack distribution changes. BAM and MRM fall below 1 % utterance-level EER on PartialSpoof, but on LlamaPartialSpoof, utterance

---

### [153] From Malware Functions to MITRE ATT&CK Tactics: Evaluating the Capability of Large Language Models

**链接**: https://arxiv.org/abs/2612.16746
**作者**: Anagha S Nair, Vignesh Kumar Kembu, K V Riya, Antony Samuel, Antonino Nocera, Vinod P
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Static malware analysis demands substantial reverse engineering expertise to manually inspect decompiled code and infer adversarial intent. While Large Language Models (LLMs) show promise in automated code comprehension, their capacity to map low-level binary logic to standardized threat frameworks remains largely unquantified. In this work, we evaluate the efficacy of LLM in inferring MITRE ATT&CK tactics directly from decompiled routines of Windows Portable Executable (PE) binaries. Specifically, we statically extract individual functions via Ghidra and assess model performance under zero-shot and few-shot prompting regimes. To evaluate attribution reliability, we quantify inter-model agreement via Jaccard similarity and benchmark predicted tactic sets against ground-truth threat intelligence reports. Our findings characterize the accuracy, consistency, and operational boundaries of LLMs in automated behavioral attribution, offering actionable insights for integrating generative mode

---

### [154] From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking

**链接**: https://arxiv.org/abs/2612.17179
**作者**: Cristian Gutierrez-Gomez, Arnau Ayguade, Bernat Homs, Emanuele Parisi, Razine Moundir Ghorab, Gokcen Kestor 等 (8 人)
**来源**: cs.AR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Design verification is central to hardware development, where creating sufficient tests and closing design coverage remain key challenges. Existing post-training methods for LLM-based design verification pose testbench generation primarily as a stimulus-generation task optimizing for coverage, leaving functional checking largely unexplored. While stimulus generation can be supervised using a golden design and coverage, functional checking also requires a diverse population of faulty design variants to distinguish correct from incorrect behavior. This creates a scaling challenge, as each testbench must be evaluated against multiple variants for rich supervision. To address this, we programmatically generate hidden populations of netlist-level mutations. Building on this, we introduce CheckmateRTL, an end-to-end post-training recipe for SystemVerilog testbench stimulus-generation and functional checking. Our approach combines teacher distillation with reinforcement learning from verifiab

---

### [155] Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net Planner over a Property-Graph Operational Memory

**链接**: https://arxiv.org/abs/2612.15265
**作者**: Kristina Bodeman, Mattias Gaalnander, Dalton Duvio, Marko Orescanin
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Planning red-team operations requires choosing actions from incomplete and changing observations. We present SPELL, an agentic software system for supporting authorized cyber assessments, and study its planning and operational-memory subsystem. A Colored Petri Net plan-space graph declares capability requirements and possible outcomes; a schema-driven property graph records target knowledge. Typed capability tokens connect them. Deterministic routines check bindings, search category-level dependencies and process observations, while large language models (LLMs) support extraction, candidate selection and runtime decisions. We formalize witness preservation and a category-reachability bound under explicit assumptions. Separate component studies examine catalog regression, extraction, coordination and planning. Historical LLM planning agreement ranges from 32% to 68% against an enumerator-derived reference; it does not measure independently validated correctness. A separate 24-case finit

---

### [156] Large Language Models in Historical Studies: From Short Answer Scoring to Subject Indexing

**链接**: https://arxiv.org/abs/2612.16875
**作者**: Georg Hofmann, Andreas Hartmann, Fabio Mariani, and Annemarie Friedrich
**来源**: cs.CL cs.DL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Subject indexing is essential for accessing scholarly literature. Automating this process, however, remains challenging, especially in subject bibliographies characterized by large controlled vocabularies, sparse label distributions, and limited textual metadata. Large language models (LLMs) offer a promising approach for recommending subject labels and for data augmentation, but it remains unclear how reliably they perform in the specific domain of historical studies. To investigate these questions, we introduce a new benchmark derived from the Gnomon Bibliographic Database, a multilingual bibliography for classical studies, and formulate subject indexing as a hierarchical multi-label classification task over 648 subject labels. Through extensive experiments with four open-weight LLMs, we compare zero-shot LLM-based subject indexing with flat and hierarchy-aware supervised neural classifiers. Fine-tuned supervised models consistently outperform zero-shot LLMs, with the hierarchy-aware

---

### [157] Pac{\`i}MT: Advancing Machine Translation for Underserved Eastern Lombard

**链接**: https://arxiv.org/abs/2612.15190
**作者**: Edoardo Signoroni, Pavel Rychl\'y
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Eastern Lombard has almost no parallel data and no translation system of its own, and current LLMs do not write it reliably. We build Pac{\`i}MT, the first Italian-to-Eastern Lombard machine translation models, from few, readily available data from dictionaries, sayings, a Gospel translation, and 27k untranslated sentences. We compare eight LLMs with seven prompting strategies, and four model types trained on gold data, on our own back-translations, and on translations by the best LLM. Our own back-translation gives most of the gain from authentic text; LLM translations into Lombard add the rest. Two students, ByT5 (60.2 chrF++) and a 23M-parameter character model (58.4), outperform the LLM setup that created their data (57.3), and the character model outperforms a fine-tuned NLLB 27 times its size; the best LLM setup, with examples from the benchmark, reaches 65.0. Two native speakers rank the systems as chrF++ does and cannot distinguish ByT5 from the LLM given benchmark examples. Fi

---

### [158] EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents

**链接**: https://arxiv.org/abs/2612.16826
**作者**: Nicholas Kluge Corr\^ea and Anna H\"opfner and Aniket Sen
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We introduce EvidenceQuest, a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes; numeric answers are scored by a typed, deterministic grader without an LLM judge (99.0% agreement with human review on 300 audited answers); and a frozen snapshot serves all tools offline, so runs replay exactly. Across 26 models, scores range from 0% to 99.2%, while thirteen models without tools solve only 2.7% of attempts. Local and live scores correlate at r=0.99, yet live search endpoints can substantially affect performance (degraded in five of ten live runs, costing one model up to 15 points), making live results less reliab

---

### [159] Score Frames, Select Tokens: Question-Weighted Cross-Frame Token Coverage for Video Large Language Models

**链接**: https://arxiv.org/abs/2612.14545
**作者**: Zhiqian Yang, Bowen Wang, Junhao Chen, Yupei Guo, Fumio Okura, Yuta Nakashima
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training-free visual token compression enables efficient video understanding with large language models (LLMs) by reducing the number of visual tokens processed by the LLM. Existing question-aware methods typically operate at either the token level, scoring and selecting individual tokens, or the frame level, allocating token budgets or selecting entire frames based on frame-level relevance. In this work, we show that frames are better suited for relevance scoring, while tokens are better suited for selection. Contrastive vision-language encoders, such as CLIP and SigLIP, primarily align text with global image representations rather than individual patch representations. Consequently, we find that question-token similarity often fails to identify relevant tokens, resulting in worse performance than question-agnostic selection. While frame-level scoring provides more reliable relevance estimates, selecting entire frames is too coarse to preserve the information needed to answer a questi

---

### [160] Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge

**链接**: https://arxiv.org/abs/2612.15914
**作者**: Thibaud Southiratn, Philippe Schwaller, Samuel Genheden
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) enable agents that can accelerate research in formally verifiable domains, but their utility in empirical or noisy settings such as drug discovery remains less well characterized. We examine this question through our participation in the activity track of the OpenADMET Pregnane X Receptor (PXR) Blind Challenge, which required predicting PXR induction potency ($pEC_{50}$) from given molecular structures. Over an approximately 12-day campaign, our approach coupled an LLM-powered agent with human strategic guidance. Our submission ranked 13th among 100 evaluated entries and was placed in Tier 1, the highest-performing statistical group, with a reported MAE of $0.4221 \pm 0.0285$ on the 260-compound AS2 set, whose structures were visible but labels remained hidden through submission. In this work, we study the discovery process by illustrating our modeling strategy, highlighting our lessons learned during the challenge and providing post-competition analysis of

---

### [161] Optimizing Tutor LLMs for Pedagogy While Maintaining Student Engagement

**链接**: https://arxiv.org/abs/2612.14193
**作者**: Xueyan Li, Jakub Macina, Jonas Geiping, Mrinmaya Sachan
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models for education are optimized to follow effective pedagogy: they scaffold student learning and help students evaluate and self-correct their reasoning, without giving direct answers. These tutors are typically trained with supervised learning and reinforcement learning against a simulated student that is an assistant LLM. Such simulated students are always enthusiastic and respond at every turn, unlike real students. As a result, when a student becomes less cooperative, current tutors give away solutions too often and struggle to keep the learner engaged. To address this, we train tutors with reinforcement learning against a user model: an LLM trained to imitate human users, rather than being a helpful assistant. Like real students, it can lose interest and quit the conversation at any time, so the tutor must keep it engaged to teach it anything. We train using a combination of two rewards: an engagement reward to keep the student's attention, and a learning reward 

---

### [162] Multimodal Intent Modeling in Visual Analytics: Channels, Context, and Interpretation Before and After LLMs

**链接**: https://arxiv.org/abs/2612.14499
**作者**: Dongyu Liu, Yueqiao Chen
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual analytics has long tried to infer what analysts want. Large language models (LLMs) let a request mix words, selections, sketches, and structured input, yet it states only part of what an analysis needs, and the system infers the rest. A plausible result can conceal an interpretation gap between what the analyst meant and what the system inferred, and she may adopt the result without seeing how her request was read. We make three contributions. First, a framework locates this gap with four questions about each request: what the analyst supplied through five channels; how the system interpreted it in context as a goal, referents, an operation, and constraints; what she can inspect and repair; and what reference checked the interpretation. Second, we use it to code 119 systems and studies (69 pre-LLM, with rules or learned models; 46 LLM-based; 4 human-interpreted) plus 6 benchmarks and compare the two cohorts. A selection usually fixes only the referent (41 of the 56 systems that 

---

### [163] From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era

**链接**: https://arxiv.org/abs/2612.14701
**作者**: Yuanchun Zhou, Hengshu Zhu, Hao Wang, Qingqing Long
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Next-generation artificial intelligence (AI) is evolving from LLM-based applications toward agentic AI systems with autonomous perception, planning, decision-making, and execution capabilities. Meanwhile, the service of scientific data sharing is shifting from "whether scientists can find and access data" to "whether they can use those data effectively to make new scientific discoveries". Based on this background, the concept of AI-ready scientific data has emerged, aiming to address the key question of how AI models can use scientific data. In the agentic AI era, AI for Science (AI4S) applications further require scientific data to be autonomously discovered, understood, evaluated and traced by AI agents. This paper proposes the new concept of agent-ready scientific data and develops the PACT principles as its basic requirements. It further puts forward a new agent-ready scientific data sharing service design based on scientific data skills. Finally, this paper suggests that China sho

---

### [164] When Should Voice Assistant Step Back? Exploring Risk-Adaptive AI Voice Assistance with Older Adults in Mobile Banking

**链接**: https://arxiv.org/abs/2612.16012
**作者**: Yuxiang Li, Liang Luo, Yu Gu, Fuji Ren
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly shaping voice-based assistance, yet how they should support older adults in consequential mobile-banking transactions remains unclear. While conversational AI may reduce interaction barriers, fluent and proactive assistance can also obscure transaction states and blur the boundary between support and authorization. We conducted a design-probe study with 12 older adults using SafeVoice, an LLM-based voice assistant for mobile banking. Participants completed a simulated transfer, reflected on assistant behavior, and reconfigured preferred assistance through design cards. Analysis revealed tensions between supportive assistance and financial agency, voice convenience and transaction inspectability, and social warmth and professional restraint. Participants expected AI behavior to shift from brief orientation to verification support and greater restraint near final authorization. Based on these findings, we conceptualize this shift as risk-adap

---

### [165] Governing AI Agent Swarms via Cost-Aware Multi-Task Peer Prediction

**链接**: https://arxiv.org/abs/2612.14735
**作者**: Leon Witt, Lucy Klinger
**来源**: cs.LG cs.AI cs.GT
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Governing large AI swarms requires rewarding useful computation without verifying every answer. Multi-task peer prediction offers a route by paying agents from relationships among answers across tasks. To our knowledge, we provide the first empirical study of controllers choosing provider-supplied LLM reasoning settings under these payments. We model a game where utility is reward times peer score minus token cost and evaluate six models. A five-run online comparison finds no clear accuracy advantage over raw-agreement or flat payments. In a symmetric signal model, large rewards sustain maximum-effort equilibria in which agents systematically merge distinct answers.

---

### [166] The Quality-Efficiency Frontier in Authorship Verification: When Are LLMs Worth the Cost?

**链接**: https://arxiv.org/abs/2612.15575
**作者**: Gagan Bhatia, Yamen Ajjour, Lotta Kiefer, Christoph Leiter, Elena Schmidt, Steffen Eger
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Authorship verification (AV) plays a central role in trust and safety applications, where high-stakes decisions and large volumes of text demand both accuracy and efficiency. Yet AV research has focused primarily on predictive quality, leaving unanswered whether the improvements offered by large language models (LLMs) justify their training and inference costs. We address this gap by introducing TrainAVUE and InferAVUE, two measures that relate retained F1 gains to measured time and memory. We compare 10 LLMs with 11 non-LLM methods and evaluate 19 training configurations and 17 inference-efficiency techniques on five LLMs across two English and two German benchmarks. Fine-tuned LLMs outperform the strongest non-LLM methods by 10--19 F1 points; QLoRA can reduce training memory by 55\% at comparable F1, while token pruning can reduce inference latency by 38\% while retaining 97.8\% of F1. However, these gains come at different costs: on long documents, the first improvement over non-LLM

---

### [167] GENIE: Letting Coding Agents Out of the Bottle for Hardware Design

**链接**: https://arxiv.org/abs/2612.15051
**作者**: Maximilian Jakob Heer and Andrei Girjoaba and Yongjun He and Luhao Liu and Benjamin Ramhorst and Gustavo Alonso and Jonas Dann
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> FPGAs are used in datacenters, scale-up machines, as Smart-NICs and accelerators, and to prototype hardware designs. Yet, in spite of their widespread use, programming them requires deep hardware expertise and remains a difficult task. While LLM-based coding agents are increasingly automating the development of system software, hardware presents a far larger design space governed by strict multi-objective constraints requiring throughput, timing closure, resource fit, and host compatibility simultaneously. We hypothesize that shells and agents are complementary: the shell confines the design space to a small set of predefined interfaces, and the agent builds the application logic against them. To test this idea, we present GENIE, an agentic system that raises the level of abstraction from standardized hardware interfaces to plain-English application intent, turning behavioral descriptions into deployable accelerators. Built on the open-source Coyote v2 shell, GENIE pairs interactive sp

---

### [168] RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.17124
**作者**: Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen, Qiange Wang, and Yanfeng Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, feedback, and dependencies. We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views a

---

### [169] Automated Diagnosis and Repair of Failing Tests in Continuous Integration: A Production System

**链接**: https://arxiv.org/abs/2612.14604
**作者**: Moshe Atlow, Benjamin Gruenbaum, Or Itzahary, Chemi Atlow, Assaf Natanzon
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents built on large language models (LLMs) propose fixes for failing tests. Industrial reports count merged fixes. For an intermittent test, one pass after a fix is weak evidence. We present a system that diagnoses and repairs failing end-to-end tests in production continuous integration (CI). An LLM agent diagnoses each failure and states its confidence. A commercial coding agent checks each confident diagnosis and opens a pull request for review. A statistical rule confirms a merged fix once the test passes enough later runs without its original error. The system tried to repair 441 distinct failures, each one test failing with one error. Engineers merged 186 of its 280 pull requests, which addressed 220 distinct failures in the monitored pipeline. Of the merged pull requests, 76 changed product code. The rule confirmed 154 fixes, 18 failed again, and 48 still need more runs. For the fixes whose test ran at least 100 more times, the original error returned within these runs 

---

### [170] OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs

**链接**: https://arxiv.org/abs/2612.15217
**作者**: Gary Hahn, Samuel Hildebrand, Patience Yockey, Ethan Holland, Aaron Werth, Raymond Borges Hink 等 (7 人)
**来源**: cs.LG cs.AI cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Before LLM-based agents can safely operate and configure operational technology (OT) devices, we need to measure their baseline knowledge about those devices from their training data alone. Existing benchmarks use closely related methodology or apply to a similar domain, but none of those reviewed combine closed-book recall of actionable OT device facts (settings, commands, point maps) with an oracle-RAG control condition. This study presents the OTKnow benchmark, consisting of 486 questions sourced from vendor and regulatory documentation across protective relays/meters, programmable logic controllers (PLCs), nuclear safety instrumentation and control, and drones. We ran the evaluation across eleven models, grouped into three tiers (small open-weight, mid, frontier), and under closed-book and oracle-RAG (the correct supporting passage supplied directly with each question) conditions. Closed-book accuracy for the best-performing models reaches 44-57% for all domains except PLC, which r

---

### [171] Mid-Layer Speech Alignment: From 2.4-Second Closed-Form Ridge to Local Full-Duplex Tool-Using Voice Agents

**链接**: https://arxiv.org/abs/2612.14970
**作者**: Aswin Chandrasekaran
**来源**: cs.SD cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most Speech-LLMs inject audio features into the language model's input embeddings (layer L=0) and train over thousands of hours of speech. We show that injecting just 3 to 8 layers deeper inside a frozen LLM is dramatically easier--both with zero gradients and under 2 USD of end-to-end distillation. Stage 1 (zero gradients): Across four frozen 4-bit LLMs (Qwen3.5-4B/2B, Qwen3-4B, Llama-3.2-3B), closed-form Ridge regression fails at L=0 (6.7-23.3% QA) because token embeddings are a discrete lookup table, yet jumps to 76.7% spoken QA at L=3 of Qwen3.5-4B in 2.42 s on a laptop (p=3.5e-8), beating a 30-epoch L=0 MLP by +66.7 pp. Pure LibriSpeech audiobooks (0 TTS) yield 73.3% QA and 80.0% Word F1, with 0.0 pp QA drop at +10 dB pink noise. Stage 2 (46 MB bridge): Wrapping frozen L=3 Ridge inside a 17.68M-parameter 12.5 Hz Conv+Transformer bridge and training with Text-Teacher Logit KL Distillation (~2.5 hrs on one L4 GPU, ~2 USD, ~35 hrs speech) beats an identical L=0 bridge by +50.0 pp Spo

---

### [172] Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents

**链接**: https://arxiv.org/abs/2612.17231
**作者**: Akshat Pandey, Aryan Jain, Sarwari Mallela, Mohith Kotiya
**来源**: cs.AI cs.CV cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model that checks every provisional call, or by structuring the problem with graphs and search-based methods. These approaches have two problems. They are costly, because they run a heavy model on every call, even for simple tasks that a small model could handle. They are also not deterministic: an LLM reviewer can hallucinate, so it may approve a wrong plan or break a correct one, and the outcome cannot be predicted in advance. We propose a JEV-based architecture that adds certainty to planning at lower cost. A Qwen3-4B[17] planner writes a typed intermediate representation (IR) with explicit data references, return types and a safe/danger tag; JEV, a decision-only verifier that returns label probabilities and is applied with a fixed threshold, screens the plan before execution and each step afte

---

### [173] DBCooker: A Database Kernel-Specialized Coding Agent Harness

**链接**: https://arxiv.org/abs/2612.13739
**作者**: Wei Zhou, Xuanhe Zhou, Qikang He, Guoliang Li, Bingsheng He, Chao Peng 等 (8 人)
**来源**: cs.DB cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Database kernels continuously incorporate new built-in functions to support diverse applications. Synthesizing these native functions is highly complex, as it requires identifying multiple internal units, placing them in the correct source files, and reusing specific internal references. Although recent advancement in LLM-based coding agent frameworks (harnesses) exhibit superior capability, they are typically general-purpose and struggle with the massive and highly coupled database kernel repositories. To address this, we demonstrate DBCooker, a database kernel-specialized coding agent harness. DBCooker offers three core functionalities: (1) Kernel Dependency Inspector, which enables users to inspect internal units and cross-file references via hybrid declaration collection, distinctive unit identification, and cross-unit reference analysis; (2) Interactive Synthesis Planner, which constructs high-level implementation plans through progressive code synthesis and three-stage code valid

---

### [174] CoRefact: Compute-Efficient Claim Extraction from Prose, Tables, and Everything in Between

**链接**: https://arxiv.org/abs/2612.15725
**作者**: Jyotin Goel, Krati Saxena, Bhaskarjit Sarmah, Stefano Pasquali
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based information systems in regulated domains must produce answers that auditors can verify. This calls for claim-level auditing, where each response is split into atomic claims that are checked individually. Existing claim extraction methods fall short here in two ways. They assume plain prose, but enterprise answers mix prose, tables, lists and everything in between. They are also costly, consuming many tokens per response. We present CoRefact, a compute-efficient claim extraction method that resolves coreferences across prose and tables, so that every claim stands on its own regardless of the format it came from. To evaluate extraction beyond prose, we also introduce CoRefact Bench, a benchmark of responses that mix prose, tables and lists. In controlled experiments on CoRefact Bench and existing benchmarks, we compare CoRefact with seven extraction methods (FActScore, SAFE, Claimify, AFaCTA, Factcheck-GPT, VeriScore and DnD) on open models from 0.6B to 550B parameters. At ever

---

### [175] ChEBI2Logic: Natural Language to Logic Translation for Chemical Classification

**链接**: https://arxiv.org/abs/2612.15625
**作者**: Aditya Ganesh Khedekar, Simon Fl\"ugel, Till Mossakowski
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chemical ontologies such as the Chemical Entities of Biological Interest (ChEBI) provide structured taxonomies for organizing chemical knowledge, but manually extending these taxonomies to new molecules remains a scalability challenge. We propose ChEBI2Logic, a pipeline for automatically translating natural language definitions of chemical classes in ChEBI into formal logic for rule-based and explainable chemical classification. ChEBI2Logic uses multi-shot LLM prompts with multiple feedback loops to generate and automatically validate logical definitions. As logical formalisms, ChEBI2Logic uses first-order logic (FOL) with TPTP syntax or ASP with gringo syntax. The result is a classification system that is by design modular (auxiliary predicates are automatically generated and shared across definitions) and platform-independent (the definitions come in a standardized syntax which can be parsed by various tools). Besides classification, the definitions can also be used to verify ontolog

---

### [176] Open-Ended Autonomous Model Research for Recommendation Systems

**链接**: https://arxiv.org/abs/2612.16576
**作者**: Ziqi Chen and Mohamed Hammad
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present RECTHRY (Recommendation Three-tier Hypothesis-driven Research system), an autonomous agent for open-ended model development in recommender systems. Most LLM research agents are driven by scalar search signals that dictate whether search is progressing and what to explore next. Yet recommender-model trials are costly, and a score conflates the underlying idea with its implementation, training configuration, and evaluation noise: a low score can obscure a promising idea, while a high score need not indicate a genuine gain. RECTHRY is instead driven by explicit hypotheses, where trial scores serve as evidence to strengthen or weaken the hypotheses they test. It organizes search into three tiers: hypotheses about performance bottlenecks, ideas describing concrete interventions, and executable candidates pairing implementations with training configurations. To overcome the training-time bottleneck, RECTHRY runs in a batch-wise loop: each round applies explicit modeling operators 

---

### [177] FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models

**链接**: https://arxiv.org/abs/2612.14271
**作者**: Omar Alama, Rajesh Padgilwar, Anthony Tan, Omid Alizadeh, Sebastian Scherer, Luca Carlone
**来源**: cs.CV cs.CL cs.RO
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Grounding natural language in 3D space is a key enabler for embodied intelligence, augmented reality, and other computer vision applications. Yet 3D grounding methods mostly focus on objects, and fail to ground free space and surfaces (e.g., "the space behind the sofa"), which are crucial for search, cleaning, and object placement tasks. The few methods for free-space grounding predict points in a single image, thus failing to reason beyond occlusions. We present FreeGround, a multi-modal large language model that unifies grounding of free space, surfaces, and objects in 3D from multi-view images, by predicting a 3D Gaussian mixture density over the scene. To train FreeGround, we build a scalable data generation pipeline over annotated 3D scans and create a dataset of 3.2M question-density pairs. In extensive experiments, we show that FreeGround provides a unified solution for 3D free-space grounding, object grounding, and 2D pointing. On 3D free-space grounding, FreeGround outperforms

---

### [178] CCVABench: Evaluating Virtual Agents in Telecom Contact Centers under Standard Operating Procedures

**链接**: https://arxiv.org/abs/2612.15236
**作者**: Zhijian Chen, Rui Huang, Antonio De Domenico, Jingxuan Li, Mohamed Sana, Xudong He 等 (10 人)
**来源**: cs.AI cs.NI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Contact centers play a role in connecting organizations with their customers and the introduction of LLM-driven Virtual Agents offers substantial commercial potential. However, customer service is fundamentally a complex multi-objective task: Virtual Agents must not only resolve customer requests but also adhere to established Standard Operating Procedures (SOPs). Existing benchmarks primarily focus on task completion, largely overlooking this crucial aspect of procedural compliance. To address this gap, we introduce CCVABench, a benchmark for measuring both task completion and SOP compliance in telecom contact centers. Each benchmark task combines one or more SOPs represented as directed graphs, a case-specific simulated customer, deterministic tools, expected tool-calls and conversational sub-goals. CCVABench evaluates agent interaction trajectory against discrete Tool-Call Requirements and continuous conversational Sub-Goal Requirements, enabling assessment of both task completion a

---

### [179] SeaMem: Structured Evidence Access for Long-Term Agent Memory

**链接**: https://arxiv.org/abs/2612.13756
**作者**: Zian Zhao, Mingxing Mu, Lu Mi
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory systems for long-horizon agents expose more of the history to the model through richer stores or longer contexts. Yet every memory system we reproduce scores below long-context reading, the backbone LLM reading the raw history in its native context window with no memory system. Long-context reading errs on a quarter of single-hop fact consolidation questions whose answer is in context. What determines the answer is which original records reach the model. We therefore define memory's task as evidence access: delivering the few original records a question requires. Reading by cue leaves two gaps: a visible gap, where a record already read points to missing evidence, and an invisible gap, where no cue exists and evidence is silently missed. We present SeaMem, which organizes an intact history into scopes, Owners: reads inside an Owner deliver few, precise original records; a Planner follows cues across Owners; and a structured read gives every Owner a share of the reading budget. O

---

### [180] Rubric Decomposition and Text Grounding for Interpretable Educational Free-Text Scoring

**链接**: https://arxiv.org/abs/2612.16506
**作者**: Daniel Mora, Julian F. Lohmann, Andrea Horbach
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Interpretability is of paramount importance when it comes to models deployed for free-text scoring in educational contexts. Previous research has used LLMs as feature extractors to generate rubric-based feature representations that are later used for training more transparent models. This approach, however, lacks the connection between the LLM-generated feature and the student text, and heavily relies on how the evaluation rubric is constructed. We address both issues by making two major contributions. First, we introduce a text-grounding step during the feature extraction process that increases the interpretability of the approach and enhances the pedagogical value of the feedback. Second, we increase its robustness by decomposing rubrics into a set of evidence-based features regardless of how they are initially constructed. We automatically assess the relevance of the extracted features, as well as manually evaluate their correctness for a subsample. Experiments show that LLM-extract

---

### [181] BAE: Machine Translation Evaluation Beyond Semantic Adequacy

**链接**: https://arxiv.org/abs/2612.15964
**作者**: Ching Wing Kwok, Yichen Lu, Yuxuan Wang, Beining Zhang, Wei Dai, Jiaen Liu 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine translation metrics and LLM-based evaluators have made substantial progress in translation evaluation. However, existing methods such as COMET primarily focus on translation correctness and offer limited interpretability. Evaluating overall translation quality beyond semantic adequacy remains challenging. We present BeyondAdeEval (BAE), a reference-free and interpretable method for evaluating translation quality from semantic adequacy to finer-grained quality beyond semantic adequacy. We design BAE-Rubric, a principled, human-aligned hierarchical rubric that formalizes translation quality, guides data construction, and enables our model to learn structured, rubric-grounded rationales. Building on this rubric, we introduce (i) BAE-Bench, a preference-graded translation benchmark constructed through controlled modification of high-quality translations, with 6,960 training samples and a human-annotated test set supporting pointwise scoring and pairwise ranking; and (ii) BAE-Series

---

### [182] Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija

**链接**: https://arxiv.org/abs/2612.15506
**作者**: Rayane Taouaf
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Published benchmarks for Moroccan Arabic (Darija) evaluate large language models (LLMs) on clean, single-register input: a prompt written wholly in Darija, wholly in Modern Standard Arabic (MSA), or wholly in Latin-script Arabizi. Real Moroccan messaging does none of these consistently; it code-switches between French, Arabic-script Darija, and Arabizi, often within a single sentence. We introduce a small, native-reviewed diagnostic benchmark of 60 items that targets this gap, spanning three registers (French-Darija code-switch, Arabizi, Arabic-script Darija) and three task categories (factual QA, reasoning, instruction-following). Evaluating two frontier models from different families (Gemini 3.1 Flash-Lite and Claude Sonnet 5) with an LLM-judge protocol and manual spot-checks, we find that the dominant non-content failure is register infidelity: models frequently recover the correct content while answering in the wrong register, most clearly by collapsing an Arabizi prompt into forma

---

### [183] Constrained Integration of LLMs into Interactive Decision-Support Systems: A Case Study on African Sleeping Sickness

**链接**: https://arxiv.org/abs/2612.14702
**作者**: Kevin Allain, Chansy Dieudonn\'e Shampa, Erick Mwamba Miaka, Kat S. Rock, Cagatay Turkay
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Integrating large language models (LLMs) into visual analytics (VA) for high-stakes decision support raises a question of how much freedom to grant, and where. Our framework places each functionality of an LLM-aided VA system on two axes, the impact of a mistake and the epistemic novelty it can add, characterises candidate implementations on a four-level scale from deterministic response to free generation, and distinguishes functionalities that drive interaction from those that produce knowledge. Designers can evaluate candidate implementations for each part of their system, weighing the benefit of granting the LLM more freedom against the negative impact of the errors that freedom permits. We apply the framework to a VA prototype for African sleeping sickness elimination in the DRC, developed through participatory workshops with programme staff. In this public health context, the LLM must be held at the constrained end of the scale, and we demonstrate how certain LLM generation can b

---

### [184] WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather

**链接**: https://arxiv.org/abs/2612.16954
**作者**: Wuyang Zhang, Xiaoning Yu, Jiahui Huang, Qi Wang, Hongwei Zhao, Lei Liu 等 (7 人)
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion. However, existing fusion methods often adapt model weights within predefined workflows, limiting autonomous control over the fusion process. To address this limitation, we introduce WindSage, an agentic framework that leverages multiple forecasting models as tool experts and formulates their fusion as a sequential decision-making task. WindSage adopts a two-stage learning approach grounded in numerical forecast supervision, without external teacher-generated decision demonstrations. The first stage establishes foundational tool-use capabilities by teaching a large language model to assign hourly fusion weights from historical power, meteorological

---

### [185] EdgeEnergyBench Technical Report: Power-Trace Alignment and Energy-Efficiency Analysis for Heterogeneous Mobile SoCs

**链接**: https://arxiv.org/abs/2612.13725
**作者**: Huan Yang, Yudong Zhao, Kangqi Wei, Yu Mao and Deyu Zhang
**来源**: cs.PF cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-device AI is increasingly deployed on battery and thermal-constrained mobile systems, making energy efficiency a first order concern. Existing benchmarks report latency, throughput, or aggregate energy, but they offer limited support for explaining why one framework-backend-device deployment consumes less energy than another. We present EdgeEnergyBench, an explainable energy benchmark for on-device AI, together with EEProfiler, a measurement tool for external power-system trace alignment and accelerator-side Performance Monitoring Counter (PMC)/kernel collection on heterogeneous mobile SoCs. This benchmark-plus-tool combination standardizes deployment-level comparison across representative vision, audio, and LLM workloads while providing the low-level evidence needed for diagnosis. Across three mobile/edge platforms and mainstream inference frameworks, we show that deployment energy cost is highly configuration-specific: mature accelerator paths can offer large reductions,but backen

---

### [186] How blind is blind review? Evaluating techniques for deanonymizing reviews

**链接**: https://arxiv.org/abs/2612.15282
**作者**: Anna Gerchanovsky, Michael K. Reiter
**来源**: cs.CY cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this work, we perform authorship attribution on a dataset of paper reviews to reveal reviewer identities. We use a combination of analyzing citations in the review, review embeddings, and LLM queries in order to identify the true reviewer from a list of over 9,000 candidate reviewers in the NLP space. We are able to correctly identify the reviewer for up to 19.76% of reviews. Most steps of our method are entirely style-agnostic, instead revealing reviewer identities through the semantic content of their reviews and citations. In particular, citations in the review are highly effective at revealing reviewer identity. We explore mitigations and find that, when present, the removal of citations can greatly reduce the risk of deanonymization.

---

### [187] Dial2Lang: Distilling Linguistic Memory for Emergent Language and Zero-Shot Transfer with LLMs

**链接**: https://arxiv.org/abs/2612.13755
**作者**: Xinghai Wei, Tingting Yuan, Jie Yuan, Hwei-Ming Chung, Xiaoming Fu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Enabling agents to develop and share emergent language is a key challenge for scalable multi-agent systems, particularly in the context of large language models (LLMs). Existing approaches either require predefined symbolic language specifications or rely on raw dialogue that lacks the abstraction needed for stable and transferable linguistic conventions. We present Dial2Lang, a novel memory-driven framework in which agents iteratively distill interaction histories into role-specific linguistic insights, without any parameter updates or prior language knowledge. Experiments on the referential game and SwarmBench demonstrate that Dial2Lang achieves at least a 16% improvement in task success rate over prior LLM-based emergent language methods, yields more compositional and consistent language, and enables language transfer using as little as 0.3% of the tokens required for relearning from scratch. Our results reveal that (i) rule-based prior knowledge can harm long-term language evolutio

---

### [188] LoFA-T2T2M: Language-only Format Alignment for Controllable Text-to-Motion Generation

**链接**: https://arxiv.org/abs/2612.14280
**作者**: Yifei Zhu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce LoFA (Language-only Format Alignment), a framework that transforms text-to-motion generation by reformulating it as an interpretable language-to-language reasoning task. Rather than directly mapping linguistic input to motion features through a black-box process, LoFA first enters a "thinking phase": generating a structured "think" narrative that explicitly describes the spatial logic and causal dynamics of the movement, and writing a detailed step-by-step script that serves as a convenient interface for further human editing. To achieve ultimate interpretability and editability, we have moved away from traditional VAE latent space codebooks in favor of a fully readable, structured "Action Language". By pre-defining the approximate range of motion for human joints, the LLM can precisely describe or modify movement details for a specific frame or joint, much like writing code. Finally, these detailed motion scripts are rendered into natural, continuous human motion by a met

---

### [189] ATLAS: Agenda Tracking and Linking through Adaptive Selection for Streaming Clinical Dialogues under Bounded Context

**链接**: https://arxiv.org/abs/2612.16521
**作者**: Kuk Jin Jang, Jaewoo Kim, Hyoungjun Kim, Kwangho Lee, Gibae Son, Hyun woo Kim
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clinical conversations contain multiple concerns and questions that emerge, recur, and may remain unresolved. We introduce ATLAS (Agenda Tracking and Linking through Adaptive Selection), a streaming framework that updates a structured agenda state from each utterance under bounded context. ATLAS extracts typed events, associates them with dynamic agendas, links open questions to exact answer utterances or abstains, and derives whether each agenda is unaddressed, addressed, or fully addressed. A confidence router accepts high-confidence NLI candidates, rejects low-confidence ones, and sends only uncertain cases to an LLM verifier. On held-out conversations, confidence routing reduces verifier calls by about 83% at exact-link accuracy comparable to calling the verifier on every candidate, and the result holds on the test conversations that model selection never touched. Controlled synthetic conversations augment sparse agenda and unanswered-question patterns. A learned bounded context bu

---

### [190] Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?

**链接**: https://arxiv.org/abs/2612.17333
**作者**: Jiacheng Zhu, Yuxiang Wei, Fred Zhang, Kilian Lieret, John Yang, Yichuan Wang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its deliverable from one task into the next, an evaluation setup that mirrors the full R\&D cycle of frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch. We complement each open-ended task with a frontier bar: a level of

---

### [191] Code-Native Visual Intelligence

**链接**: https://arxiv.org/abs/2612.14575
**作者**: Zechuan Zhang, Anmin Liu, Xinyu Zheng, Zongxin Yang, Yi Yang
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual outputs in AI typically come from trained neural decoders or scripts that call external vision tools. We introduce Code-Native Visual Intelligence (CVI), a third paradigm in which a multimodal LLM solves vision tasks directly by writing standalone programs that compute over pixels and draw on a fixed canvas, without external vision models. Studying vision through executable code reveals that visual knowledge and visual capability are distinct: perception, reasoning, and programming operationalize semantic knowledge, algorithmic knowledge, and implicit visual priors. Across twelve LLMs and 420 cases spanning nine tasks, performance tracks knowledge demands rather than output density. GPT-6 Astra surpasses referring and reasoning segmentation specialists (81.38% cIoU, 75.70% mIoU), and GPT-6.2 Sol matches frames for optical flow (1.928 px EPE), while monocular geometry and photographic appearance lag. Reference programs given targets attain 97.41% mask IoU, 0.0136 depth AbsRel, 0.

---

### [192] A List a Model May Read Is Not a Lookup: In-Context Tool Registries Fix Over-Refusal but Not Fabrication

**链接**: https://arxiv.org/abs/2612.15508
**作者**: Ganggang Liu, Fei Ding
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Every production tool-calling stack validates tool names against a registry, so "check the list" sounds like a solved problem. We show it is not, on a deployed drug-discovery agent over an authoritative 41-tool registry. Putting the complete registry in the context window, together with an explicit statement that it is exhaustive, removes false denial of real tools (71% -> 0% for the base model, 76% -> 5% for its domain fine-tune, p <= 2e-11) -- and leaves fabrication of non-existent tools statistically unchanged (43% -> 54%, p = 0.14; 3% -> 5%, p = 0.72). The information is present, legible and declared complete, and the model does not use it for the one operation that requires it. A list a model may read is not a lookup. We establish this against the alternative of training. Across four rounds of contrastive SFT and one DPO round, abstention on plausible fakes plateaus at 4-14% against 43% [33,52] for the un-specialized base model (n=109, LLM-judge-labeled and validated against human

---

### [193] Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild

**链接**: https://arxiv.org/abs/2612.14408
**作者**: Hantao Lou, Zhe Ye, Hao Wang, Dawn Song
**来源**: cs.LG cs.AI cs.PL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large verified developments are scattered across proof systems with different logics, such as Coq, Isabelle, and Lean. Formal repository translation enables their reuse across systems, but checking translation faithfulness, i.e., whether a translation preserves the meaning of its source, is difficult. Most existing faithfulness metrics check a statement against a reference or an informal description within a single logic, so they do not directly apply to translation. To bridge this gap, we propose counterexample-based faithfulness (CEF), a reference-free metric that reduces faithfulness checking to counterexample finding. A counterexample consists of source and target inputs that semantically represent the same object but lead to incompatible observations. To make counterexample search more reliable and efficient, we build Transformal, an LLM agent supported by four stages of program-analysis tools. The stages extract dependencies and elaborated signatures from the compilers, derive ca

---

### [194] FLEKHS: Flexible Knowledge Harvesting with Human-in-the-Loop for Clinical Applications

**链接**: https://arxiv.org/abs/2612.14567
**作者**: Jyotishka Das (MICS, LISN, CDS (U1361)), Francesca Bugiotti (LISN), Paul-Henry Courn{\`e}de (MICS)
**来源**: cs.HC cs.IR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present FLEKHS, which harvests a knowledge base for clinical trial applications inside a MongoDB database without a large language model. Sensitive data never leave the server, and humans keep oversight, as clinical settings require. From collections that are flat, partly nested or fully nested, FLEKHS infers containment and associative relationships through heuristics and semantic similarity, and stores them as a pseudo-graph with an inference state that records every proposal and every human decision. The inference is explainable, and the user can change thresholds, edit relationships and re-infer before validating each step. Users can then use the validated knowledge base to convert a set of attributes and conditions into a MongoDB read-only query.

---

### [195] TongGuOCR: A Layout-Aware and Token-Augmented OCR MLLM for Chinese Historical Documents

**链接**: https://arxiv.org/abs/2608.07917
**作者**: Zhongheng Zhou, Yi Sun, Huiguo He, Yuyi Zhang, Peirong Zhang, Yulin Fang 等 (9 人)
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [196] EpisodicBench: Do Multimodal Embedding Models Really Understand Videos?

**链接**: https://arxiv.org/abs/2612.14662
**作者**: Yu Huang, Yibo Yan, Jiejian Zhang, Jiahao Huo, Yi Cao, Mingdong Ou 等 (10 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing video retrieval benchmarks primarily evaluate whether models can match textual descriptions with visual content. However, in real-world, people rarely search for videos by recalling literal descriptions. Instead, they retrieve videos by remembering meaningful and abstractive episodes. Since multimodal embedding models has become the dominant component in modern retrieval system, the discrepancy raises a fundamental question: \textit{Do they truly understand videos like human beings?} To answer this question, we introduce \textbf{EpisodicBench}, the \textit{first} benchmark to systematically evaluate the capability of MLLM-based embedding models to represent complex video semantics under the \textbf{Partially Relevant Video Retrieval} (PRVR) setting. EpisodicBench contains diverse untrimmed videos spanning multiple domains and pairs them with episodic queries derived from temporally grounded dense captions. Unlike conventional description level queries, episodic queries evaluat

---

### [197] MedHorizon-SAGE: Sampling Evidence Units and Grounding Answers for Long Medical Video Understanding

**链接**: https://arxiv.org/abs/2612.16963
**作者**: Bodong Du, Bowen Liu, Xinpeng Ding, Xiaomeng Li
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long medical video QA requires an MLLM to first locate sparse evidence in a full, untrimmed procedure and then ground an answer in it. This search is inherently coarse-to-fine: relevant clinical events are temporally sparse, while subtle findings may be visible in only a few frames within a relevant interval. We present MedHorizon-SAGE, a framework inspired by clinical video review. The SAGE Sampler first localizes question-relevant evidence units and then refines informative frames within each unit. A two-stage curriculum aligns localized findings with medical language and trains answer decisions from those findings; feedback from the frozen evidence-trained MLLM then optimizes the sampler for evidence access and answer utility. On MedHorizon, under identical uniform 64-frame inputs, the curriculum raises accuracy from 35.99% to 45.17%, while removing visual input from the evidence-trained MLLM reduces accuracy to 28.17%. Holding the MLLM fixed, evidence-unit sampling raises annotated

---

### [198] GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA

**链接**: https://arxiv.org/abs/2612.16608
**作者**: Yuzeng Chen, Pengyu Dai, Junjue Wang, Hongruixuan Chen, Jian Song, Junshi Xia 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For multimodal large language models (MLLMs), visual question answering on ultra-high-resolution (UHR) remote sensing images is a challenge not only of resolution but also of how a fixed token budget is allocated, as resizing leaves only a few tokens for tiny evidence and a crop drops the scene around it. A pilot study suggests that the MLLM already knows much of where the evidence lies, yet attention sinks mask this signal, as raw attention peaks in the evidence for only 1.6% of held-out questions against 55.5% for relative attention. Inspired by human perception, which resolves fine detail where the eye fixates while peripheral vision keeps the surrounding scene in view, this work presents an Attention-Guided Geospatial Focusing framework (GeoFocus), which reallocates the token budget toward where the model looks. In GeoFocus, sink-suppressed relative attention divides the question attention by its question-independent default and averages the middle layers into a fixation map of whe

---

### [199] Adaptive Spatial Reasoning with Evolving Visual Expert Selection

**链接**: https://arxiv.org/abs/2612.15172
**作者**: Yu Cheng, Zhipeng Du, Hakan Bilen
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geometric priors from pretrained 3D reconstruction models have become a common way to improve 3D spatial understanding {and reasoning} in multimodal large language models (MLLMs). However, different spatial tasks may benefit from {distinct} visual priors, suggesting the need for adaptive selection and integration of complementary representations rather than relying primarily on geometry alone. To this end, we introduce MoVE-MLLM, a mixture-of-visual-experts framework that adaptively selects and integrates complementary pretrained representations spanning semantic, object-centric, temporal, generative, and geometric priors. A language-guided hierarchical router conditions on the evolving reasoning states to select relevant experts across layers while preserving their spatial structure during fusion. Experiments on 3D scene understanding and spatial reasoning benchmarks reveal distinct preferences for visual experts across tasks and demonstrate the benefits of adaptive expert selection. 

---

### [200] Latent Geometry Compression for Spatially Intelligent Multimodal LLMs

**链接**: https://arxiv.org/abs/2612.15037
**作者**: Davide Caffagni, Adrian Bulat, Alberto Baldrati, Ioannis Maniadis Metaxas, Lorenzo Baraldi, Marcella Cornia 等 (7 人)
**来源**: cs.CV cs.AI cs.CL cs.MM
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Spatial intelligence remains a key weakness of Multimodal Large Language Models (MLLMs). Current solutions either couple the MLLM with a heavy 3D foundation model at inference, or supervise its visual tokens with frame-level geometric signals, such as camera poses or latent features. However, spatial questions typically require a holistic understanding of the scene that local supervision does not enforce. We introduce GeoZip, a framework that compresses the latent geometry of a 3D foundation model into a compact set of tokens that summarize the scene. These geometry tokens are read by a lightweight predictor trained to reconstruct cross-view features that a frozen 3D teacher extracts from all frames. Since both the teacher and the predictor are discarded after training, GeoZip needs neither 3D annotations nor a 3D encoder at inference. Applied to different MLLMs, GeoZip yields a family of state-of-the-art spatial understanding models: measured on the challenging VSI-Bench, GeoZip at th

---

### [201] How much EEG is in an EEG foundation model? A first-principles measure of what pretraining learns

**链接**: https://arxiv.org/abs/2612.16910
**作者**: Jeet Bandhu Lahiri, Siddharth Panwar
**来源**: cs.AI cs.LG eess.SP
**匹配关键词**: EEG, Foundation Models, EEG Foundation Model
**相关性评分**: 9.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretraining is what makes an EEG foundation model, yet nothing measures what it learns. Pretext losses say how well a model fills in masked signal. Benchmarks score the encoder together with fine-tuning, heads and datasets, and disagree. We define $\eta$, an ABX discriminability index computed on the frozen pretrained encoder with real EEG. Two independent windows of one patient in one state are compared with a third in which one clinical meaning is changed by a known amount in natural units: the background state, an interictal epileptiform discharge at its natural signal-to-noise ratio, or the discharge's location. We prove that $\eta$ is zero for maps blind to the change, unbiased, invariant to similarity transforms and driven to zero by noise. A random-initialisation twin of each model isolates what pretraining added. Under a frozen specification we scored 15 open foundation models and tested pre-registered predictions in held-out patients and three external datasets. $\eta$ was rel

---

### [202] The Bonn EEG dataset was never designed for epilepsy diagnosis

**链接**: https://arxiv.org/abs/2612.15061
**作者**: Jeet Bandhu Lahiri, Puneet Aggarwal, Suman Kushwaha, Mridula Singh, Siddharth Panwar
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial intelligence (AI) systems are often reported to diagnose epilepsy from EEG with near-perfect accuracy, mostly on one public dataset from Bonn University. In this dataset, healthy volunteers were recorded from the scalp and people with epilepsy intracranially, five per group. We asked whether accuracy on this dataset predicts diagnostic performance in new patients. Ten open-source models (four feature-based classifiers and six deep neural networks, including a seizure-pattern network and a transformer) were trained to separate healthy (sets A and B) from interictal (sets C and D) Bonn EEG, evaluated by customary 10-fold cross-validation, and tested on routine scalp EEG from ten participants (five with epilepsy, five controls) of an independent clinical cohort. The models were also trained on 20 other participants and tested on new segments from these participants (subject leakage, as on Bonn) and on the ten held-out participants. On Bonn, every model reached an area under the

---

### [203] Brain2Face: A Study on the Mapping of EEG Signals to Spatio-temporal Head Avatars

**链接**: https://arxiv.org/abs/2610.17356
**作者**: Camilo Andr\'es Mart\'inez Mart\'inez, Olaf D\"unkel, Kartik Teotia, Maurice Rekrut, Christian Theobalt, Marc Habermann
**来源**: cs.CV cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [204] Covariance Weighting and the Low Cross-Run Linkability of Motor EEG Decoder Scores, with Cross-Day Tests

**链接**: https://arxiv.org/abs/2612.16291
**作者**: Hao Xu, Anmin Gong
**来源**: cs.CR cs.LG eess.SP
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A receiver that sees only the continuous outputs of a motor EEG decoder can still try to tell whether two scored trials came from the same person. We asked why such scores are much harder to link than the band-power features they are computed from, and whether this holds across recording days. In the EEG Motor Movement/Imagery Dataset (109 participants; same-person pairs from different runs), participant-macro pairing AUC was 0.906 for band power and 0.563 for a regularized Fisher score. Under an analysis protocol fixed in advance, discriminants refitted to labels shuffled within each person gave 0.558-0.591 (central 95% of 100 refits), Gaussian directions weighted by the inverse covariance gave 0.557-0.589, and unweighted ones 0.642-0.765 (1,000 each). Four-class scores behaved the same way. Task information thus had no detectable effect of its own, and we attribute the low linkability to the covariance weighting built into the discriminant estimator. The between-person share of varia

---

### [205] Brain2Face: A Study on the Relation of EEG Signals and Spatio-temporal Head Avatars

**链接**: https://arxiv.org/abs/2610.17356
**作者**: Camilo Andr\'es Mart\'inez Mart\'inez, Olaf D\"unkel, Kartik Teotia, Maurice Rekrut, Christian Theobalt, Marc Habermann
**来源**: cs.CV cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [206] Class-Aware Fuzzy Prototype-Based EEG Workload Classification with Cross-Subject and Cross-Session Generalization

**链接**: https://arxiv.org/abs/2612.14632
**作者**: Ma Lei, Shi Zhengyang, and Li Ting
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG-based mental workload recognition is increasingly expected to operate outside controlled laboratory settings, where reliability is limited by signal stochasticity, physiological variability across subjects and sessions, and semantic ambiguity between neighboring cognitive states. Under this triple uncertainty, samples sharing the same workload label may occupy multiple latent neural sub-modes, whereas most existing deep EEG methods mainly pursue stronger feature extraction or global domain alignment. To address this structural gap, we propose a classaware fuzzy multi-prototype framework for deployment-oriented workload decoding. Each workload class is represented by multiple learnable prototypes, and each sample is integrated through distance-based fuzzy memberships, reformulating classification as class-conditioned fuzzy evidence aggregation rather than direct single-head discrimination. This uncertainty-aware evidence mechanism is designed to preserve class-relevant multimodality

---

### [207] STST-JEPA: Shallow-Target Spatio-Temporal Joint Embedding Prediction Architecture For EEG Self-Supervised Learning

**链接**: https://arxiv.org/abs/2607.06629
**作者**: Roy Segal, Yoni Svechinsky, Tomer Fekete
**来源**: cs.LG q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [208] EEG-Based Four-Level Fear Classification: Protocol-Dependent Performance and Variability in Few-Trial Personalization

**链接**: https://arxiv.org/abs/2612.16205
**作者**: Masato Sugata, Ikuko Eguchi Yairi
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Although electroencephalography (EEG)-based emotion recognition can achieve high classification performance, generalization to previously unseen trials and subjects remains challenging. The effectiveness and stability of personalization based on only a few trials also remain insufficiently understood. This study evaluated five deep learning models with distinct architectures using window-wise, trial-wise, and leave-one-subject-out (LOSO) cross-validation (CV) on 144 EEG trials from 28 participants. Fear levels were defined using valence, arousal, and dominance ratings from the Database for Emotion Analysis Using Physiological Signals (DEAP). We also conducted few-trial personalization for 16 target subjects by fine-tuning LOSO models with 1-3 calibration trials, measured calibration gains on matched test sets, and examined factors associated with calibration gain across subjects and calibration/test partitions. Macro-F1 scores ranged from 0.8989 to 0.9971 under window-wise CV but decli

---

### [209] DSTFT: A Dual-Stream Time-Frequency Transformer for EEG-Based Alzheimer's and Frontotemporal Dementia Detection

**链接**: https://arxiv.org/abs/2612.15572
**作者**: Narendra Natha Mishra, Yashwant Gutulla, Gourav Siddhad
**来源**: eess.SP cs.AI cs.CV cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Differentiating Alzheimer's disease (AD) from frontotemporal dementia (FTD) is a clinical priority because their long-term prognoses and pharmacological interventions differ, yet their early cognitive and electrophysiological signatures overlap. Electroencephalography (EEG) is a non-invasive, low-cost modality well suited to support differential screening, but most deep architectures for EEG either operate in the temporal or the spectral domain, not both. We propose the Dual-Stream Time-Frequency Transformer (DSTFT), a compact architecture that processes raw EEG and its logarithmic magnitude spectrum through two parallel convolutional branches, fuses the resulting features with a learned multiplicative gating mechanism, and refines the joint representation with a two-layer pre-norm Transformer encoder. Training-time band-specific spectral noise injection perturbs FFT-bin-fraction-defined partitions of the EEG spectrum with magnitudes scaled by cumulative-FFT-bin fraction, encouraging r

---

### [210] Neuro-Geospatial Modelling of EEG Affective States Using Literature-Informed and Co-Registered Environmental Context

**链接**: https://arxiv.org/abs/2608.20807
**作者**: Utsav Poudel, Jagannath Aryal, Subramaniyaswamy Vairavasundaram
**来源**: cs.AI cs.HC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [211] Physiological Parameter Recovery from Few-Qubit Quantum Encodings of Biosignals

**链接**: https://arxiv.org/abs/2612.16002
**作者**: Deepak Bolleddu, Yan Li, Prabal Datta Barua, Edward J. Ciaccio, U Rajendra Acharya
**来源**: cs.LG quant-ph
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quantum machine learning models for biosignals encode signal descriptors into a few qubits, but it is unclear how accurately physiological parameters can be recovered after this step. We compared five quantum encoders across voice, electrocardiography (ECG), photoplethysmography (PPG) and electroencephalography (EEG). Synthetic signals with 33 known generating parameters enabled recovery assessment. Separate analyses evaluated prediction changes on four clinical datasets. At 12 qubits, half-range product encoding kept 85\% of raw-descriptor recovery for voice and at least 95\% for ECG, PPG and EEG. Classical principal component analysis (PCA) matched to the product-state dimension bound lost at most 6\%. Angle encoding after PCA kept 33--80\%. Halving the rotation range raised mean recovery in all four signals. Moving qubits towards the vocal-tract register increased F1 and F3 recovery by 8\% and 19\% but reduced speed-quotient and return-phase recovery by 18\% and 28\% relative to equ

---

### [212] Topology-Aware Skein Transformers for Branching Connectivity Inference and Occluded Tree Reconstruction from 3D Point Clouds

**链接**: https://arxiv.org/abs/2612.14716
**作者**: Rytis Maskeliunas, Arianit Kurti, Robertas Damasevicius
**来源**: cs.LG
**匹配关键词**: BCI
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recovering woody architecture from incomplete three-dimensional point clouds requires resolving ambiguous branch connectivity rather than merely reconstructing missing geometry. This paper introduces SKTOPOFORMER, a topology-aware skein transformer that represents competing local branching configurations as weighted boundary-labelled diagrams and composes them into globally admissible rooted arborescences through connectivity-aware contraction. The framework integrates boundary-conditioned attention, skein recoupling regularization, topology-conditioned continuous geometric decoding, and visibility-aware recurrent verification. An evaluation framework encompassing BioDiv-3DTrees, BRANCH3D, and Barro Colorado Island (BCI) addresses controlled structural occlusion, natural foliage occlusion, cross-sensor reconstruction, and cross-ecosystem generalization. SKTOPOFORMER achieves an occluded branch connectivity F1 (OBC-F1) of 57.48% at 30% hidden centerline length, exceeding the matched gra

---

### [213] Shared Vision, Simple Decoding: A Strong Brain-to-Image Baseline

**链接**: https://arxiv.org/abs/2612.16287
**作者**: Yimeng Zhang, Jian Wang, Bing Zhao, Yan Cui, Jianqiang Huang
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoding perceived visual stimuli from non-invasive brain recordings (e.g., EEG and MEG) via image retrieval and reconstruction has progressed rapidly. However, recent methods increasingly rely on complex, task-specific pipelines---incorporating bespoke neural encoders, intricate feature fusion, multimodal auxiliary supervision, and separately trained generative priors. Noting that a single pretrained visual backbone inherently captures hierarchical representations spanning low-level appearance to high-level semantics, we ask a fundamental question: Can the native multi-stage features of a single frozen visual backbone serve as a unified foundation for both neural retrieval and reconstruction? In this paper, we propose a minimalist framework that unifies both tasks around a single frozen visual backbone without requiring separate neural pretraining. Specifically, lightweight temporal readers map brain signals directly into the backbone's four-stage feature spaces. For retrieval, we uni

---

### [214] Enhancing Multimodal Emotion Recognition with Swin Transformers and Dynamic Weighted Gating for Federated Learning on Edge Devices

**链接**: https://arxiv.org/abs/2612.14667
**作者**: Xuan-Phuc Phan-Nguyen, Khoi Tran-Minh, Nga Ly-Tu
**来源**: cs.LG cs.AI cs.CV cs.DC
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this paper, we present a deep learning pipeline for multimodal emotion recognition that utilizes Swin Transformers and Dynamic Weighted Gating (SWIN-DWG), where the encoder's mechanism is designed sequentially to alternate between cross-attention and self-attention, thereby enhancing the ability to learn multimodal features from the EEG-AudioVideo (EAV) dataset and achieving a mean accuracy of 79.24%, which represents an 8.38% improvement over a recent pipeline. Next, we propose a non-independent and identically distributed (non-IID) multimodal data partitioning criteria, specifically for the EAV dataset. In addition, with our FedSAP framework of three methods, including FedAvg, FedBN, and FedPer, we illustrate metric improvements compared to the traditional federated learning framework in terms of multimodal learning through two simulation scenarios. Finally, another two deployment cases were conducted on four different NVIDIA edge devices to test the learning capabilities with bot

---

### [215] ClinStab: Stability-Oriented Learning for Medical Time Series via Dual-Stream Alignment

**链接**: https://arxiv.org/abs/2612.14919
**作者**: Wenshuo Chen, Haoxuan Xu, Yi Liu, Songning Lai, Ninghui Feng, Jiayu Yang 等 (8 人)
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deep models for medical time series can achieve strong benchmark accuracy yet remain brittle under acquisition artifacts, physiological variability, and teacher-guided reduced-data training conditions. We present ClinStab, a Medformer-based framework for EEG and ECG classification that studies whether channel-aware dual-stream interaction and perturbation-aware optimization can improve the clean/robustness tradeoff. The proposed Salience-Context Dual Modulation (SCDM) module uses energy as a routing prior: high-energy channel-aligned components receive attentive modeling, while residual components remain trainable through a lightweight context pathway. ClinStab then combines clean supervision, perturbed supervision, prediction consistency, and teacher-guided stabilization under adversarial perturbations. Across four public datasets and 11 baselines, the reported local comparison improves accuracy over the local Medformer row on all datasets and improves selected robustness metrics unde

---

### [216] ASAP-3R: Towards Training-Free Extreme Sparsity in Geometric Foundation Models

**链接**: https://arxiv.org/abs/2612.14391
**作者**: Ryan Lu, Yuchen Zhang, Jianing Yang, Wenshan Wang, Joyce Chai, Sebastian Scherer
**来源**: cs.CV cs.AI cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geometric foundation models predict cameras and dense geometry for hundreds of views, but the cost of their global attention grows quadratically with the number of views. In this work, we analyze global attention and find that attention patterns are query-specific for geometric foundation models: each query attends to its own few top keys, the keys with the highest attention weights for that query. Methods that choose keys by a fixed pattern, such as a grid, do not target each query's top keys. Our analysis reveals that the top keys are important, play different roles in each head, and are shared by similar queries. Guided by these findings, we propose ASAP-3R, a training-free method that clusters similar queries and lets each query attend to the top keys of its cluster. On Depth Anything 3 (DA3) and VGGT-$\Omega$, ASAP-3R achieves state-of-the-art or competitive accuracy among prior training-free sparse methods when each query attends to 25%, 10% or 5% of the keys. At 5%, it gives up 

---

### [217] Do sEMG Foundation Models Improve Cross-Subject Generalisation?

**链接**: https://arxiv.org/abs/2611.08199
**作者**: William Raftery, Pranav Mamidanna, Konstantinos Barmpas, Stefanos Zafeiriou, Dario Farina
**来源**: cs.LG q-bio.NC
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [218] Does machine learning on Raman spectra still need preprocessing? A benchmark from chemometrics to tabular foundation models

**链接**: https://arxiv.org/abs/2612.15816
**作者**: Mario Koddenbrock, Christoph Lange, Erik Rodner
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Raman models now monitor bioreactors, identify bacteria, and screen body fluids for disease, and all of them depend on a preprocessing choice made before training. Most evidence for that choice comes from studies involving few datasets and models. Tabular foundation models (TFMs), which have only recently proven strong on tabular data, have also rarely been tested on Raman spectra. In a large-scale benchmark, we apply 26 preprocessing recipes, fixed sequences of steps such as smoothing, baseline correction, and normalization, to 15 models, from partial least squares (PLS) to TFMs, on 118 regression and classification tasks across 46 public datasets. We compare choosing a recipe in advance, one for all models or one per model family, with choosing it for each task by cross-validation on its training data. Our results show that the model affects the error more than the recipe: even with its recipe chosen per task, no other model beats the TFMs on raw spectra. Preprocessing gains most for

---

### [219] Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.14237
**作者**: Xiaojian Zhang and Shaoxu Song and Jianmin Wang
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time-series foundation models provide accurate zero-shot forecasts, but streaming inference is expensive because each arrival slides the input by one patch while conventional inference re-encodes the entire window. Append-only language-model KV caching is inapplicable because a slide also evicts the oldest patch and leaves the surviving states stale. We introduce a rolling KV cache that treats cross-window reuse as bounded staleness. Per-layer KV states reside in a ring buffer; each fast update evicts one slot, retains the survivors, and encodes only the new patch, while a full refresh every $R$ requests resets the error. We identify two error sources, the changed context of surviving patches and stale KV states read by the new patch, and derive a conditional finite-reuse bound that maps a cache-error budget to a reuse age. On TimesFM-3.0, rolling reuse matches full-recompute accuracy with $5.2\times$--$6.6\times$ lower latency; spending a fixed latency budget on four times more histor

---

### [220] A Systematic Evaluation of Fine-Tuning Strategies for Selected Graph Foundation Models in Molecular Property Prediction

**链接**: https://arxiv.org/abs/2612.15846
**作者**: Linda Ungerboeck, Arindam Chowdhury, Massimiliano Lupo Pasini, Prasanna Balaprakash
**来源**: physics.chem-ph cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present a systematic analysis of fine-tuning strategies for selected graph foundation models (GFMs) in molecular property prediction. Using HydraGNN GFM2024 as the primary controlled model, we compare four adaptation strategies--full fine-tuning, training from scratch, and two frozen-parameter variants--across diverse molecular domains and data regimes. We further conduct targeted validation experiments using the PaiNN-based HydraGNN GFM2026 and MACE-MP-0, including fresh-head adaptation, pretrained-decoder reuse, full fine-tuning, and LoRA. Our experiments reveal that transfer effectiveness depends strongly on the alignment between pretraining and downstream data distributions, as well as the downstream property, model architecture, adaptation strategy, and available training data. Within GFM2024, full fine-tuning generally provides the strongest performance and data-efficiency gains in well-aligned regimes, including optimized molecular structures and molecular-dynamics configurat

---

### [221] Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.14283
**作者**: Sofia Gilardini, Kelly W. Zhang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Non-stationary bandit algorithms commonly require hyperparameters that encode the structure or rate of environmental change, and their empirical performance can be highly sensitive to these choices. Setting such hyperparameters typically requires either sufficient historical data or prior knowledge of the environment, both of which are often unavailable in practice. We investigate whether pretrained time series foundation models can enable robust decision-making across diverse non-stationary bandit environments without environment-specific hyperparameters. A central challenge is that time series foundation models are generally trained with complete time series, whereas bandit policies must select actions to maximize cumulative reward under partial, action-dependent feedback. We use pretrained time series foundation models to forecast each arm's next-step reward and act on the forecasts with a simple epsilon-greedy decision rule. Across environments constructed from synthetic processes 

---

### [222] Foundation Models Need Digital Twin Representations

**链接**: https://arxiv.org/abs/2505.03798
**作者**: Yiqing Shen, Hao Ding, Lalithkumar Seenivasan, Tianmin Shu, Mathias Unberath
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [223] Sepia: A Public Framework for Evaluating Pathology Foundation Models on Immunohistochemistry

**链接**: https://arxiv.org/abs/2612.16520
**作者**: Alexandre Filiot, Oskar Thaeter, Valentin Gaury, Jean-Fran\c{c}ois Reboud, Elin Samuelsson, Debora Castel 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Immunohistochemistry (IHC) provides essential information for diagnosis and treatment selection, yet pathology foundation models (FMs) are predominantly evaluated on haematoxylin and eosin (H&E) images in current public benchmarks. Their generalisation to IHC therefore remains largely unknown, especially on cellular and tissue-level tasks. We introduce Sepia, an open evaluation framework for FMs on IHC. It brings together 17 public datasets and 4 external test sets spanning 33 markers and 11 organ and tissue groups, organised into 22 evaluation columns across seven task families, from cell detection and segmentation to slide-level clinical endpoints. The framework provides standardised splits, training seeds and bootstrap confidence intervals. Additionally, we introduce a unique paired HER2 dataset for assessing cross-scanner robustness on IHC, evaluating both grading agreement and feature similarity between images scanned using two scanners (AT2 and GT450). We compare 22 FMs and find 

---

### [224] Embodied AI with Foundation Models for Mobile Service Robots: A Systematic Review

**链接**: https://arxiv.org/abs/2505.20503
**作者**: Matthew Lisondra, Beno Benhabib, Goldie Nejat
**来源**: cs.RO cs.AI cs.CL cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [225] Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance

**链接**: https://arxiv.org/abs/2612.16177
**作者**: Edoardo Fazzari, Nicola Messina, Alberto Vignola, Luca Morgantini, Fabrizio Falchi, Simone Crivellaro 等 (7 人)
**来源**: cs.CV cs.IR
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video-to-video retrieval in robotic surgery is a challenging yet potentially valuable capability for surgical education, preoperative preparation, and intraoperative decision support. By retrieving relevant segments from previously recorded procedures, surgeons can access reference cases exhibiting similar operative phases, steps, or anatomical situations. However, retrieval from large-scale surgical video archives remains difficult. Existing medical retrieval systems have primarily focused on text-based queries over clinical reports or image-based queries over preoperative imaging, while video-based retrieval remains comparatively underexplored despite video being the primary source of visual information during minimally invasive and robotic procedures. In this work, we present a training-free framework for efficient robotic surgical video retrieval. Our approach leverages foundation video encoders to extract semantic representations of surgical clips and uses FAISS-based similarity s

---

### [226] EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models

**链接**: https://arxiv.org/abs/2612.14455
**作者**: Qibin Gu, Yunfeng Yan
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generalist robot policies (VLAs and world-action models, WAMs) achieve broad semantic generalization yet rely on limited embodiment interfaces, such as per-robot indices, static URDF embeddings, or black-box adapters, that relearn mechanics from scratch, lose observability under stiff control, and conflate body changes with external forces. We present EXSM (Extended Self-Model), the first compiled physical self-model framework for embodied foundation models. EXSM compiles a typed, executable self-model from a robot's URDF, physical law library, and controller configuration, updates it online via joint body-world inference, and replaces both sides of a frozen host interface without target-robot retraining. Every quantity carries SI dimensions, uncertainty, provenance, and explicit power-port ownership (self, coupled, world) in under 0.21 ms/step. Across six frozen VLAs and WAMs (0.9B-7.67B) on held-out arms, EXSM cuts RMSE $4.0\times$--$5.4\times$ over EmbodiX, beats SplitAdapter, MIE, 

---

### [227] Understanding and Harnessing Latent Knowledge in Large Foundation Models

**链接**: https://arxiv.org/abs/2612.17246
**作者**: Fei Shen, Linrui Xu, Chuancheng Shi, Chenhang Cui, Yixin Xiang, Yue Feng 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions. We trace its formation and organization, relate it to parametric and implicit knowledge and to dark knowledge in distillation, and compare studies by content, internal carrier, method, and supporting evidence. Behavioral comparisons reveal when answers change, but attributing a change to knowledge access requires accounting for the evidence each condition provides. Probes can recover information absent from an answer, while targeted interventions on components and computational paths test whether the model uses it to reach a decision. When performance improves, we must also ask where the i

---

### [228] Which Way Is Up? Rotated Photos Silently Hurt Multi-View 3D Foundation Models

**链接**: https://arxiv.org/abs/2611.31478
**作者**: Yukun Shi, Minglun Gong
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [229] Scaling laws are not universal for glucose foundation models

**链接**: https://arxiv.org/abs/2612.16153
**作者**: Junjie Luo, Xuzhe Zhi, Rui Han, Abhimanyu Kumbara, Anand K. Iyer, Mansur E. Shomali 等 (8 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation model builders use scaling laws measured on training loss to plan data and compute. However, glucose foundation models learn from limited continuous glucose monitoring data, so we do not know whether scale improves their downstream tasks. Here we trained 364 models on 57.5 million glucose readings from 2,660 patients, varying size, new readings, epochs, stride and encoding (numbers or tokens), and tested forecasting and six downstream tasks. From 1 million to 1 billion parameters, we found a larger model rarely helped, but more new data often did. With ten times more new readings, number-reading models' forecast error fell 7.4% 5 minutes ahead but only 1.1% 2 hours ahead. For downstream prediction, new readings improved age-group prediction but barely changed next-day time-in-range prediction. Reusing readings through more epochs or a finer stride mostly helped less than new readings. Builders of glucose foundation models should test scale task by task.

---

### [230] Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa

**链接**: https://arxiv.org/abs/2612.16959
**作者**: Abdoul Aziz Bonkoungou, Abdoul Kader Kabor\'e, Jacques Klein, Tegawend\'e F. Bissyand\'e
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Early warning of harvest failure is central to famine prevention, but the official subnational yield estimates that anchor food-security monitoring in Sub-Saharan Africa are short, irregular, and noisy, and the agencies that most need forecasts can least afford to build them. Time-series foundation models (TSFMs) promise forecasting without model fitting: a frozen pretrained checkpoint, run on a CPU. We present, to our knowledge, the first zero-shot evaluation of TSFMs on such data: 1,104 maize, sorghum, and millet yield series from 15 countries (HarvestStat-Africa), under a leakage-free rolling-origin protocol (4,152 one-step forecasts, 2019-2024) comparing ten checkpoints from four families against local, global, tabular, and climatological baselines. Three TSFM families lead every time-series baseline on typical error for every crop (relative MAE 0.658-0.664 vs. 0.679), a 2-3% margin that is suggestive rather than decisive and does not extend to RMSE, which ties or trails the best b

---

### [231] Label-Efficient Few-Shot Adaptation of Foundation Models

**链接**: https://arxiv.org/abs/2612.16493
**作者**: Anastasiia Rozhyna, G\'abor M\'ark Somfai, Henning M\"uller, Rui Santos
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Few-shot adaptation of pretrained vision encoders for optical coherence tomography (OCT) classification remains under-researched, particularly when only a few labeled scans are available per disease class. Retinal foundation models provide reusable ophthalmic representations, yet it remains unclear whether low-label OCT classification is better addressed by updating model parameters or by exploiting the geometry of frozen feature spaces. In this work, we evaluate frozen representations of three retinal-domain foundation models (RETFound, VisionFM, UrFound) and two general-purpose vision encoders (ImageNet ViT-B and DINOv2). We compare four adaptation strategies: a nearest-centroid prototype classifier, a linear probe, a k-nearest-neighbour classifier, and last-block fine-tuning. All methods are evaluated on two OCT datasets, OCTDL and OCTID, across few-shot regimes of $k$ $ \in {1, 2, 4, 8, 16, 32, 64} $ scans per class over ten few-shot episodes per configuration. Averaged across the 

---

### [232] Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models

**链接**: https://arxiv.org/abs/2612.15965
**作者**: Zhengqing Wang, Samuel Li, Pujith Kachana, Jiahui Huang, Fuyang Zhang, Jiezhi Yang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques: asymmetric latent spaces between inverse and forward dynamics models, and appearance-free KQ attention for structure-appearance disentanglement. Under controlled evaluation settings, our approach outperforms leading self-supervised methods on nearly all geometry and motion benchmarks. On Sintel Final, we achieve competitive optical flow accuracy against state-of-the-art UFM with 444x fewer labeled training pairs, while reducing error by 29% under matched supervision. For camera pose estimation, our approach outperforms all 

---

### [233] DiffNeuron: Decoding Latent Differential Knowledge in Vision Foundation Models

**链接**: https://arxiv.org/abs/2612.14741
**作者**: Hongyi Gao, Chuancheng Shi, Hengzhi Chen, Kun Hu, Fei Shen, Zhiyong Wang 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Anomaly detection (AD) identifies departures from normality, while change detection (CD) identifies changes relative to an earlier observation of the same scene. We hypothesize that pretrained vision models encode latent differential knowledge (LDK) that distinguishes these targets from ordinary variation, and ask whether some of the same neurons carry this information in both tasks. To test this hypothesis, DiffNeuron measures differential selectivity by comparing a unit's mean absolute activation difference on labeled targets with its mean on the background. This criterion selects one layer per frozen backbone and ranks the native neurons in that layer separately for each dataset. Calibration determines how many neurons to retain. At each token, the Euclidean distance between the selected activation vectors of the reference and observation gives the detection score. We evaluate three vision models on 14 datasets spanning eight subdomains, including audio and ECG signals represented a

---

### [234] RGB Anchors, Event Updates: High-Rate Streaming Metric Depth with Geometry Foundation Models

**链接**: https://arxiv.org/abs/2612.14208
**作者**: Tianbo Liu, Tao Wan, Muxin Liu, Xiaojun Qi
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Metric depth estimation supports autonomous driving and robotic interaction, yet conventional RGB-based predictions are tied to image acquisition, leaving temporal gaps during rapid scene changes. Event streams provide complementary observations between frames, but exploiting them requires preserving the rich geometry priors acquired through RGB pretraining. We introduce a framework that uses events to continuously maintain pretrained RGB metric geometry. At RGB timestamps, a SlowPath establishes temporally stabilized metric anchors and applies gated event residuals to compensate for degraded visual evidence. Between frames, a recurrent FastPath evolves the anchored multi-scale features using incoming events without re-executing the RGB encoder. Both pathways reuse the same metric decoder, unifying spatial correction and temporal updating through constrained residual adaptation, endpoint feature supervision, and cross-rate consistency. Event normalization and explicit time conditioning

---

### [235] Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models

**链接**: https://arxiv.org/abs/2612.14262
**作者**: Ankit Kumar Upadhyay, Fedor Zolotarev, Ekaterina Nepovinnykh, David Kimiti, Martha Fischer, Daniel Rubenstein 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Photographic re-identification (re-ID) supports wildlife censuses by matching individuals across images, but upstream classifiers must first determine which detections are usable. Viewpoint (VP) classification groups detections by the visible side so that only same-side annotations are compared. Census-annotation (CA) classification retains annotations whose identifying region is visible, sharp, and unoccluded enough for reliable matching. Conventional pipelines train a separate convolutional network for each task and species, requiring labelled data and GPU retraining. We instead use SAM 3 and a frozen DINOv3 vision transformer to embed each animal and fit only a lightweight CPU classifier. We compare full crops with background-masked crops. Across eight species, seven public datasets, and 13 task settings, our approach reaches within 0.03 of full-data macro F1 using 66-1,560 annotations; six of nine terrestrial settings require at most 286. At a shared performance target, when both a

---

### [236] Interventional Time Series Priors for Causal Foundation Models

**链接**: https://arxiv.org/abs/2603.11090
**作者**: Dennis Thumm and Ying Chen
**来源**: cs.LG stat.ME
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [237] JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models

**链接**: https://arxiv.org/abs/2612.16321
**作者**: Sule Bai, Ximan Liu, Shi-Yu Tian, Guoqing Yang, Yong Liu, Tianrui Zhu 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, merchants, and platforms, yet strict latency and cost constraints make hundred-billion-parameter models impractical at scale. We introduce JoyAI-Retail-VL, a retail multimodal model family balancing domain mastery, general capability, and efficiency: a flagship 27B Dense, an efficient 35B-A3B MoE, and a compact 4B Dense model for low-latency, high-concurrency serving. We build JoyAI-Retail-VL across data, training, and infrastructure. For data, we cover heterogeneous scenarios via a three-level capability-to-task hierarchy, curated and validated proprietary e-commerce data, and realistic noise augmentation. For training, to tackle imbalanced task difficulty and cross-business consolidation conf

---

### [238] nanoMaternalPFN: A Family of Efficient Lightweight Tabular Foundation Models for Maternal and Perinatal Health Prediction

**链接**: https://arxiv.org/abs/2612.13471
**作者**: Jeremiah Adepoju, Thanni Adewuyi, Qahhar Okenla, Sandra Oko-Oba, Lily Aimas-Love, Ephraim Usani 等 (8 人)
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [239] MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation

**链接**: https://arxiv.org/abs/2612.13165
**作者**: Huamin Wang, Rongzhao Zhang, Jie Xu, Hanyu Jiang, Wenjun Liao, Shichuan Zhang 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [240] Rank Directions Matter: Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning

**链接**: https://arxiv.org/abs/2612.15207
**作者**: Hao Yu, Quan Cheng, Lijun Zhang
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Continual learning (CL) requires models to learn from sequential tasks while preserving knowledge acquired from earlier tasks. Low-rank adaptation (LoRA) adapts foundation models parameter-efficiently, yet sequentially updating a shared adapter can overwrite earlier knowledge, whereas accumulating task-specific components increases storage and may require component routing at inference. Within a shared adapter, LoRA's rank-one decomposition lets us select a fixed number of active directions from a persistent pool. Under this global budget, preserving important directions shrinks trainable capacity as module demands shift, while deactivating unselected directions removes the gradients needed to assess their relevance to subsequent tasks. We formulate continual LoRA as temporal role allocation and propose $\mathrm{R}^3$-LoRA, which Retains, Reallocates, and Reactivates directions. It retains historically important directions, scores active candidates using history and current-task sensit

---

### [241] Agentic Progress Estimation for Robotic Tasks

**链接**: https://arxiv.org/abs/2612.13848
**作者**: Minha Lee, Jonghoon Lee, Byungwoo Jeon, Seong Hyeon Park, Jinwoo Shin
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robot foundation models have achieved remarkable progress in robotic manipulation, yet they often do not verify whether their actions produce the intended effects. Agentic harnesses address this by monitoring execution with an external progress estimator and intervening upon failure. However, existing estimators infer progress from the overall appearance of the scene, which makes them unreliable when an action fails, and reduce it to a single scalar that cannot help the harness diagnose when, why, and where to resume. To address these limitations, we propose Agentic Progress Estimation (APE), a novel framework that estimates progress more accurately and extends it to a structured progress state capturing failure timing (When), type (Why), and re-entry point (Where). Our key insight is that accurate progress estimation requires verifying the physical effects of robot motion from multiple specialized perspectives, and deviations from the expected effects provide the diagnosis. Specifical

---

### [242] When Data Scaling isn't Enough: Leveraging Video Scene Graphs to Improve Compositional Reasoning in Video-Language Models

**链接**: https://arxiv.org/abs/2612.14188
**作者**: Kibum Kim, Kyle Min, Eduardo Escoto, Yueqi Wang, Julian McAuley, Chanyoung Park
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent research in Video-Language Models has primarily focused on developing Video Foundation Models (ViFMs) by scaling video-text pair datasets. Meanwhile, the compositional reasoning abilities of ViFMs have gained increasing attention, raising a key question: Does scaling video-text pairs consistently enhance compositional reasoning? Based on our finding that simply increasing the size of video-text pair dataset does not necessarily improve compositional reasoning ability, we explore whether this ability can be enhanced using a small, high-quality dataset instead of relying on dataset scaling. To this end, we focus on video scene graph (VidSG) datasets, which provide structured relational information, and propose SGCR-Vid, a method designed to effectively leverage this information. Specifically, SGCR-Vid consists of two branches: the Text-based Scene Graph branch, which converts VidSG into text format and generates negative samples; and the Visual-based Scene Graph branch, which inco

---

### [243] MedSliM: Adaptive Routing of Heterogeneous 2D Foundation Model Features for Volumetric Representation Learning in Medicine

**链接**: https://arxiv.org/abs/2612.14169
**作者**: Chia-Hao Chang, Patrick Wienholt, Daniel Truhn, Dennis Eschweiler
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models (FMs) for volumetric medical imaging exist as two-dimensional (2D) image encoders that process slices and three-dimensional (3D) volume encoders that process voxel data directly. Pretraining directly on 3D volumes is computationally demanding, and differences in anisotropy and resolution between pretraining and downstream data can complicate transfer. Many pretrained 2D FMs already provide informative slice features, but choosing which encoder to use for a given diagnostic task remains challenging. We introduce MedSliM, a self-supervised framework that learns volume representations from precomputed slice features of multiple frozen 2D FMs. MedSliM adaptively weights features from different FM subsets at each slice, models the slice sequence, and aligns representations of the same volume through contrastive pretraining. At inference, MedSliM can aggregate features from FMs excluded from pretraining. In this study, we pretrain MedSliM separately by modality and evaluate

---

### [244] GroupMedSAM: Lightweight Text-Guided Medical Image Segmentation via Group Fusion

**链接**: https://arxiv.org/abs/2612.14050
**作者**: Anghong Du, Nay Aung, Theodoros N. Arvanitis, Colin Watts, Jonathan N. Townend, Richard P. Steeds 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models such as SAM and MedSAM have exhibited strong out-of-distribution generalization for medical image segmentation; however, their reliance on geometric prompts limits their ability to resolve nested anatomical ambiguities (e.g., discriminating the left ventricle from the surrounding myocardium). Recent text-guided models, including BiomedParse and SAM3, alleviate this limitation but require hundreds of millions of parameters and costly training. To address these challenges, we propose GroupMedSAM, a lightweight framework that enables class-specific text-driven segmentation while keeping the LiteMedSAM backbone frozen. It introduces a 4.8M-parameter Group Fusion Layer that aggregates encoder features into structure-aware tokens and integrates them with BiomedCLIP text embeddings. Instead of requiring explicit geometric prompts at inference, GroupMedSAM maps text-conditioned structural representations into the prompt-embedding space of the frozen LiteMedSAM decoder, allowi

---

### [245] Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data

**链接**: https://arxiv.org/abs/2612.14077
**作者**: Jui-Te Huang, Parv Maheshwari, Tianshu Huang, Jihwan Kim, Eungchang Mason Lee, Ayaan Shaikh 等 (10 人)
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models trained at scale on large datasets have revolutionized computer vision and perception. While this progress has centered on widely studied sensors such as cameras and lidar, underexplored modalities such as mmWave radar, thermal cameras, and event cameras stand to benefit just as much from data scaling. However, these sensors lack datasets of the size and diversity needed to train or develop such models. To address this gap, we present Tartan*: a 109-hour multimodal dataset which includes conventional lidar and stereo RGB cameras with raw time-domain mmWave radar, stereo thermal cameras, and stereo event cameras. Tartan* is collected using a compact and lightweight handheld system, enabling coverage across a diverse set of environments (indoor, outdoor, and off-road) in both day and night conditions, including spaces difficult for vehicles and robots to access. In addition to being the first dataset to combine these modalities, Tartan* provides stereo pairs in all thre

---

### [246] Hierarchical Probing of Cognitive Biomarkers: Acoustic-Phonetic Signal Extraction in Speech Transformers

**链接**: https://arxiv.org/abs/2612.14296
**作者**: Kabir Murjani, Parth Vyas, Akshita Abrol, Rajesh Gupta, Sudeep Tanwar, Daniel Wang Zhengkui 等 (7 人)
**来源**: cs.SD cs.AI eess.AS
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Spontaneous speech conveys acoustic biomarkers as well as temporal cues that have been shown relevant to detecting cognitive decline. Detection systems typically employ large self-supervised pre-trained foundation models as feature extractors, to overcome data scarcity issues. Two unresolved issues with using such models are the importance of silence to the detection task, and the optimal layer-wise semantic level of feature embeddings. This paper firstly conducts layer probing on the efficacy of the twelve transformer layers of wav2vec~2.0, and secondly compares silence inclusion with ablation (removal of non-speech intervals), on the DementiaBank Pitt Corpus dementia detection task. Specifically, we extract frozen hidden states, temporally pooled via mean-variance aggregation, with regularized logistic regression and linear support vector machines under a speaker-independent five-fold cross-validation. Non-speech intervals exceeding 0.5~seconds are either retained or are excised usin

---

### [247] Rare but Sufficient: Extremely Sparse Native Supports in Frozen Vision Representations

**链接**: https://arxiv.org/abs/2612.14001
**作者**: Anghong Du, Junkai Liu, Le Zhang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Frozen vision foundation models provide dense representations for downstream segmentation, yet these representations are typically used in full. Random-subset analyses reveal diffuse redundancy but leave open whether rare native supports can sustain strong performance at extreme sparsity. We define a support as a fixed dataset-level subset of the original spatial feature maps, physically remove all other channels, discard the discovery model, and train a fresh decoder from scratch. We use coarse-to-fine backward search with fresh-decoder acceptance to identify candidate supports. On ACDC with frozen DINOv3 features, four of 384 native channels achieve a development Dice of 0.787, compared with 0.807 for the full representation. None of 512 uniformly sampled four-channel supports reaches this score. On unseen patients, the fixed support retains 95.2% of full-decoder Dice. Across ten additional discovery runs, independently selected supports contain five to eight channels, each retaining

---

### [248] DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion

**链接**: https://arxiv.org/abs/2612.15485
**作者**: Yeji Choi, Paul Hyunbin Cho, Claire Kim, Jaewon Min, Jin Hyeon Kim, Jihye Park 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Distractor-free 3D reconstruction aims to recover static scenes from casually captured images, where transient objects, or distractors, cause occlusions. Existing approaches filter out distractors, either as outliers during per-scene optimization, which requires dense captures, or as low-confidence regions in feed-forward 3D foundation models. Such filtering, however, only removes distractors without recovering the static content they occlude, leaving holes in the reconstruction. We present DiFF3R, a feed-forward framework that approaches distractor-free reconstruction as a completion task, performed directly in the representation space of a 3D foundation model. Our key insight is that this space inherently supports both identifying the distractor-corrupted tokens and retrieving the occluded content from other views. DiFF3R learns a flow-matching model that transports the features of each view toward their distractor-free counterparts, requiring no distractor masks at inference. A nove

---

### [249] EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis

**链接**: https://arxiv.org/abs/2612.14933
**作者**: Bo Xu, Quanhao Zhu, Rui Lin, Boling Zhu, Jiuyan Sun, Xinyu Wang 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pediatric cardiovascular diseases drive high childhood mortality, which can be significantly mitigated through early echocardiography screening, with Left Ventricular Ejection Fraction (LVEF) as the key indicator. However, due to the vast differences in data characteristics and diagnostic pipeline between pediatric and adult echocardiography, existing mainly adult-specific methods cannot be directly transferred. Current end-to-end deep learning regression and vision-language foundation models function as an opaque "black box". They suffer from the "regression to the mean" phenomenon, limiting their sensitivity to severe systolic dysfunction and reducing clinical traceability. To address these challenges, we propose EchoPed-Agent, a traceable multi-agent framework tailored for pediatric echocardiography. EchoPed-Agent constructs an automated diagnostic pipeline driven by Large Language Models. It utilizes a domain-adapted Segment Anything Model 3 to extract high-precision left ventricul

---

### [250] Aion: Unified 4D Reconstruction, Tracking, and Forecasting in Continuous Time

**链接**: https://arxiv.org/abs/2612.15409
**作者**: Samuel Li, Jiezhi Yang, Pujith Kachana, Zhengqing Wang, Saurabh Nair, Prajwal Chidananda 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The world evolves continuously, yet geometry foundation models reconstruct it only at the instants their input frames were captured, leaving the motion between and beyond them unmodeled. We present Aion, which encodes timestamped RGB frames into a global, continuous-time 4D scene representation. Queried at, between, or beyond the input frames, it locates any observed point at any time by modeling camera and object motion. Trained only on public data, it achieves state-of-the-art 3D tracking, video depth, and camera pose at the input frames, up to scale and in meters. Queried between frames, it learns directly from asynchronous sensor measurements such as LiDAR, and tracks sparsely encoded videos of thousands of frames more accurately and faster than dedicated long-video trackers. Queried beyond the last frame, it forecasts metric 3D tracks, outperforming the strongest baselines by about 30%.

---

### [251] Your OOD Monitor Has Seen These Patients: Group Overlap Miscalibrates Deployment Monitors in Medical Imaging

**链接**: https://arxiv.org/abs/2612.16298
**作者**: Duc-Vinh Tran, Quyet-Thang Huynh
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Out-of-distribution (OOD) detectors and conformal monitors for medical AI raise an alarm when a score falls below a threshold, which is set to accept, say, 95% of in-distribution (ID) inputs. On new capsule-endoscopy videos, a Mahalanobis monitor whose threshold should flag 5% of ID frames flags about 37% of them. Its threshold was set on videos the model and score were fitted on. Advice to split by patient usually targets the model. The score leaks as well: a score fitted on training patients ranks them as more typical, even on a frozen foundation model. A fine-tuned backbone adds a second channel, which separates from a placebo on seven of the eight datasets (four development, four additional) where the classifier passes an accuracy gate, five after Bonferroni correction. Across eight development datasets, a Mahalanobis threshold set on seen patients flags 7-37% of ID images from new patients where each contributes many images (except foundation models on brain MRI). On ISIC 2019 the

---

### [252] CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation

**链接**: https://arxiv.org/abs/2612.16596
**作者**: Jinglun Yu, Yihao Ouyang, Yichen Li, Zixuan Yuan, Zihao Wu, Yuanquan Wang
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Low-rank adaptation (LoRA) is widely used for parameter-efficient fine-tuning of foundation models. Existing variants primarily improve efficiency through factor freezing, parameter sharing, or rank-level allocation, yet still rely on dense, unstructured input projections and output mappings. We observe two phenomena: input channels with similar update patterns exhibit stable relationships, whereas input-output dependency energy is concentrated in a small subset of output interactions. Motivated by these phenomena, we propose Channel-Structured Interaction LoRA (CS-LoRA), a structured adaptation framework that reorganizes low-rank updates through input aggregation and output selection. Using a calibration set, CS-LoRA extracts task-gradient signatures for input channels and groups channels with similar update patterns into shared rank slots. To mitigate the representational constraint imposed by mutually exclusive assignment, it further introduces overlapping channel assignment, which 

---

### [253] LongTermSeg3D: Online Zero-Shot 3D Instance Segmentation with Long-Term Map Updating

**链接**: https://arxiv.org/abs/2612.14370
**作者**: Xinyang Zhu, Bo Feng, Li Yao, Yuanyang Zhang
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Online zero-shot 3D instance segmentation is a challenging task for embodied applications. Existing methods have achieved promising results by leveraging the rich 2D segmentation priors provided by visual foundation models (VFMs). However, these methods generally assume that the scene remains unchanged. In long-term observations, this assumption may no longer hold, as objects can move or disappear, leaving outdated instances and geometry in the reconstructed map. Detecting such changes is challenging due to occlusions, incomplete observations, and continuously updated instance identities. To address these challenges, we propose an online framework that combines open-vocabulary 3D instance segmentation with long-term scene updating. Our framework maintains instance submaps over a shared global map and integrates disjoint merging with multi-observation change verification. It tracks submaps through updates and merges to identify and remove outdated instances and geometry while maintainin

---

### [254] Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors

**链接**: https://arxiv.org/abs/2612.14063
**作者**: Shenbagaraj Kannapiran, Junmin Liu, Ian Miller, Vibhor Sood, Eric Eaton, Camillo Jose Taylor
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent color LiDAR releases record appearance alongside 3D measurements, opening a path to automatic segmentation supervision that can benefit sensors without color capability. We use visual foundation models to generate semantic pseudo-labels, independent query masks, and language-aligned region features from these recordings, then distill both forms of supervision into a text-queryable LiDAR network. To accommodate differences in sensor sampling, a residual angular canonicalizer maps calibrated rays from native beam layouts to a shared grid. With color processing confined to supervision generation, the trained network predicts semantic labels and independent text-conditioned masks from LiDAR measurements and calibration alone, allowing related concepts such as "tree" and "tree trunk" to select overlapping regions. Frozen-model evaluation achieves 71.30%, 55.13%, and 59.09% mIoU on unseen PandaSet, GOOSE, and SemanticPOSS data under a shared five-class taxonomy of vehicle, ground, bui

---

### [255] Chord: Unifying Gaussian Splat and Point Cloud Pretraining via Semantics and Instance Grouping

**链接**: https://arxiv.org/abs/2612.15166
**作者**: Yue Li, Linning Xu, Martin R. Oswald, Theo Gevers
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce Chord, a joint pretraining framework that learns semantic features from image foundation models together with explicit 3D instance grouping across Gaussian splats and point clouds. The encoder combines a common attribute stream with a Gaussian-specific stream and learns from heterogeneous real and synthetic data using the supervision available from each source. Inference is feed-forward on either representation alone. With joint pretraining, the instance head leads seven of eight promptable point-cloud segmentation tasks, and the language head leads all four open-vocabulary segmentation benchmarks. Ablations show that the joint model achieves language and instance performance comparable to models trained with either objective alone. Beyond the pretrained heads, the encoder's features improve downstream instance and functional-part segmentation and 3D vision-language understanding.

---

### [256] HIAC: Historical Innovation-Aware Correction for Grid-to-Station Weather Forecasting

**链接**: https://arxiv.org/abs/2612.16952
**作者**: Wuyang Zhang, Jiahui Hang, Shuaiqi Niu, Tengyuan Liu, XiaoNing Yu, Hongwei Zhao 等 (8 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurate station-level weather forecasting supports renewable energy power forecasting and weather-related disaster warnings. Weather foundation models provide regional gridded forecasts, but station adaptation faces two mismatches: fixed station neighborhoods inadequately capture weather-dependent nonlocal relationships, creating dynamic spatial-relation mismatch, while finite grid resolution limits local detail, creating station-grid scale mismatch. We propose HIAC, an explicit background-correction framework integrating regional encoding with historical innovation-driven residual correction. A low-rank Fourier neural operator captures nonlocal relationships, while directional neighborhood differencing and unconstrained convolutions encode local variations. Weather context and the relative strengths and differences of these features guide their adaptive fusion into station background estimates. Historical observations reveal local variations that regional forecasts may miss; observat

---

### [257] FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions

**链接**: https://arxiv.org/abs/2612.15683
**作者**: Daniel Zou, Shalin Jain, Xianghui Xie, Ziqiang Huang, Hang Qiu, Umar Iqbal 等 (10 人)
**来源**: cs.CV cs.AI cs.GR cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50 subjects interacting with 96 everyday objects. An automatic pipeline annotates the recordings by fusing per-view predictions of vision foundation models into whole-body motion and metric 6-DoF object trajectories. Automated checks and a lightweight human review then flag failure segments without changing any pose. Against marker-based motion capture, the annotations reach centimeter-level accuracy. We further retarget the interactions onto a humanoid robot and learn loco-manipulation policies in physics simulation, yielding successful policy trajectories for every object. Traini

---

### [258] MIRA: Multimodal Interleaved Reasoning with Adaptive Visual Tokens

**链接**: https://arxiv.org/abs/2612.15131
**作者**: Kuei-Chun Wang, Hung-Kai Chung, Chang-Hsun Wu, Yu-Yang Sheng, Chi-Pin Huang, Yu-Chiang Frank Wang
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-Language Models (VLMs) have demonstrated remarkable semantic understanding. Yet, their reliance on discrete linguistic tokens fundamentally bottlenecks performance on vision-centric tasks that demand fine-grained perceptual understanding, such as spatial localization, depth estimation, and detailed visual recognition. Recent advances in latent reasoning attempt to mitigate this by operating in continuous spaces. However, current latent methods either lack meaningful visual representations or adopt fixed reasoning templates that generate a predetermined set of visual tokens regardless of the input task. To overcome these limitations, we propose MIRA (Multimodal Interleaved Reasoning with Adaptive Visual Tokens), a novel framework that augments the conventional text vocabulary with continuous visual latent tokens distilled from vision foundation models. Our generated sequences seamlessly alternate between text and visual tokens, forming an interpretable interleaved reasoning chain

---

### [259] A Multifaceted Evaluation Protocol for Training-Free Open-Vocabulary Segmentation

**链接**: https://arxiv.org/abs/2612.14218
**作者**: Tianyi Chen, Leqian Cheng, Jingwen Qian, Hang Zhou, Xiao Luo
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training-free open-vocabulary segmentation aims to localize image regions according to category names at inference time without fine-tuning pre-trained neural networks. Existing benchmarks typically summarize performance using mean intersection-over-union (mIoU) over compact vocabularies, leaving performance under vocabulary ambiguity and cross-target variation insufficiently characterized. They also offer little qualitative analysis of potential failure cases. To address these limitations, we propose a benchmark for training-free open-vocabulary segmentation that jointly evaluates the effectiveness, robustness, cross-dataset performance under documented native configurations, and efficiency. CorrCLIP achieves the highest mean mIoU among the evaluated training-free methods on the four compact targets. FreeDA scores above the other three methods that refine dense maps with vision foundation models. Training-free approaches are generally sensitive to vocabulary ambiguity, and their avera

---
