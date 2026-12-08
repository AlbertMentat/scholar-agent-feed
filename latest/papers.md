# 📑 论文索引 - 2026-12-08

共 157 篇论文

---

### [1] PR- MLLM : An LLM-Enhanced Multimodal Framework With Prototype Reprogramming for Few-Shot Cross-Dataset Fault Diagnosis

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11826971/&hl=zh-CN&sa=X&d=10788403841329860616&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9edy0SdcsNvY5qbqTxEns2WX&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=0&folt=kw-top
**作者**: S Xia, K Jiang, J Jiao, H Li, G Xin - IEEE Sensors Journal, 2026
**匹配关键词**: LLM, Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 10.0
**数据来源**: Google Scholar

**摘要**:

> This paper proposes a prototypereprogrammed multimodal large language model (PR- MLLM ) for few-shot cross-dataset fault diagnosis. The … With 20 labeled samples per target class, PR- MLLM achieves the highest mean macro-F1 in all six

---

### [2] Geometry-Guided Relational Reasoning for Open-Vocabulary Scene Graph Generation

**链接**: https://arxiv.org/abs/2612.07312
**作者**: Lukas Arzoumanidis, Jannik Matijevic, Youness Dehbi
**来源**: cs.CV
**匹配关键词**: Foundation Models, Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 6.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scene graph generation (SGG), the task of representing an image as a graph of objects and their pairwise relationships, is dominated by models that are trained or fine-tuned on task-specific annotations. Such models generalize poorly beyond the vocabulary and the conventions of their training data, which limits their use in new domains. We present an approach for open-vocabulary SGG that needs no task specific training. It combines frozen foundation models with explicit geometry-guided relational reasoning and logical derivation. A multimodal large language model (MLLM) first identifies visible thing and stuff categories, which a vision foundation model segments and deterministic rules canonicalize into disjoint scene nodes. To guide single-pass relational inference, the approach pairs Set-of-Mark prompting with image-plane geometry, suggesting pairs from pixel-level contact and size-relative gaps. Finally, deterministic graph assembly retains one predicate per ordered pair and applies

---

### [3] CompactSkills: From Textual Skills to Latent Steering for LLM Agents

**链接**: https://arxiv.org/abs/2612.07134
**作者**: Weixuan Wang, Minghao Wu, Wei Wu
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Natural language skills provide reusable procedural knowledge for large language model (LLM) agents that interact with external environments, but keeping full skill descriptions in the input context significantly increases processing costs across turns. Reducing this overhead requires compact representations that preserve procedural knowledge efficiently and guide the agent's behavior effectively. In this work, we introduce CompactSkills, which combines skill compression with activation steering through a shared Skill Compressor and Skill Infusers. The compressor maps skill token representations into a fixed number of continuous vectors, and the infusers retrieve steering updates through cross attention using the current hidden states. We jointly train these modules to match responses from the same frozen LLM with full skill text, then precompute and reuse compact skills across queries and interaction steps without skill text in the input context. Across six benchmarks and three LLM ba

---

### [4] Beyond Source Records: Benchmarking Memory Control in LLM Agents

**链接**: https://arxiv.org/abs/2612.06827
**作者**: Xuewen Wang, Ziao Chen, Jiaying Lei, Zhengyang Lu, Qianhong Wen, Junhao Chen 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents rely on external memory to sustain tasks across interactions. Changing a source record, however, may leave information in summaries, plans, or task outputs, creating a tension between memory control and task continuity. We present an experimental framework and a 600-scenario benchmark covering three history types and four operations: deletion, invalidation, supersession, and isolation. It includes 1,900 normal tasks and 4,550 independent diagnostic queries. We measure behavioral violations, task completion, and joint success, comparing four memory-management approaches on two models and Record Control with Full History across model families and parameter scales on a shared, stratified subset. We also examine maintenance of summaries, plans, and task outputs. Letta achieves the lowest overall behavioral violation rate on both main models, reducing violations relative to Full History by 2.1 percentage points on Qwen3.8-27B and 0.3 on Gemma 4 31B IT, while task

---

### [5] Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals

**链接**: https://arxiv.org/abs/2612.06954
**作者**: Herman Wandabwa, Arun K Lenin, Julian Garratt, Shaila Pervin, Ruth A. Oliver, Issac Liu and Shivam Bansal
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose large language model (LLM) agents may encounter accessibility needs, communication barriers, safety risks, hardship, or other vulnerability-related circumstances while helping users complete ordinary tasks. Existing agent evaluations focus mainly on task completion and tool use. We introduce Signals of Need, a controlled multi-turn framework for evaluating support-need recognition and adaptation across ten categories of vulnerability-related circumstances. For each scenario, task facts, service state, tools, and intended backend outcome are fixed across matched non-vulnerable, behavioural-weak, behavioural-strong, and explicit conditions. We evaluate six LLM agents on whether they recognise a possible support need, make a barrier-specific behavioural change, and complete the primary task. In a human-audited subset, consensus matched the assigned signal condition for 56 of 84 arms, with weaker agreement for the behavioural conditions. Signal-arm recognition ranges from r

---

### [6] Three Types of Cost-Aware LLM Routing

**链接**: https://arxiv.org/abs/2612.07500
**作者**: Guannan Lai, Gelin Bian, Jun-Peng Jiang, Han-Jia Ye
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilities and inference costs without modifying model parameters. However, existing cost-aware routing methods often address different economic needs but are described in similar terms and evaluated using similar metrics, making fair comparisons between methods difficult. Here, from an economic perspective, we identify three fundamental types of cost-aware LLM routing according to how inference resources are valued, constrained, and allocated: marginal-cost routing (MCR), individual-cost routing (ICR), and aggregate-cost routing (ACR). MCR weighs quality gains against additional costs, ICR seeks the best response quality within individual budgets, and ACR allocates a shared budget across queries to 

---

### [7] Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients

**链接**: https://arxiv.org/abs/2612.06575
**作者**: Yining Wu, Reyhaneh Hosseinpour, Max Bareither, Tianshu Du, Caitlyn Pratt, Richard M. Golden 等 (7 人)
**来源**: cs.CL cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clinical communication training requires learners to recognize and respond to patients' emotional cues. Large language model (LLM)-based virtual patients offer scalable opportunities to practice with different emotional scenarios, but it remains unclear whether they can be steered to express specific emotions at different intensities while preserving the underlying clinical case. We evaluate the efficacy of emotion steering along two primary dimensions: target-emotion alignment and intensity control. We compare three prompt-based strategies (zero-shot, descriptive, and few-shot prompting) with activation-based vector injection for fear, sadness, and anger at mild and strong intensities in respiratory history-taking dialogues. The comparison is conducted on Qwen2.5-7B-Instruct (Qwen), with prompting additionally evaluated on two other models. Across 927 held-out clinician turns, GPT-5 evaluation shows higher overall target-emotion alignment for vector injection than the best prompt-base

---

### [8] Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration

**链接**: https://arxiv.org/abs/2612.07094
**作者**: Hongyi Yang, Ke Ma, Yanshan Li, Linhui Dai, Yangxue Li, Lizheng Zu 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-small language model (SLM) collaboration offers an effective way to balance reasoning quality and computational efficiency by selectively invoking stronger models. However, existing methods typically determine collaboration through response-level confidence or fixed escalation rules, overlooking step-level failures in reasoning trajectories and the need for adaptive interventions tailored to different failure patterns. To address these problems, we propose step-level Risk-Aware Dynamic Action Allocation (RADA), a framework that formulates SLM-LLM collaboration as a risk-aware multi-action decision problem. RADA jointly models global response reliability and step-level reasoning risk to determine when LLM intervention is needed, adapts the intervention criterion using calibrated quality estimates of previously selected actions, and selects the intervention scope between local revision and full regeneration based on the identified failure pattern. Across mathem

---

### [9] OV-Seg: Open-Vocabulary Segmentation with Structured Semantic Descriptors and Hierarchical Token Compression

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11827447/&hl=zh-CN&sa=X&d=10555808472803430528&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9efOB3rM0j48WNynXm6PqWro&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=2&folt=kw-top
**作者**: J Meng, Y Zhang, H Zhang, J Hao, CH Zhang, J Yin - IEEE Transactions on Circuits … 等 (7 人)
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> Recent multimodal large language model ( MLLM ) based methods either attach task-specific mask decoders or generate segmentation … and compact mask-token representation is an effective direction for integrating open-vocabulary segmentation

---

### [10] Which Facts Deserve a Second Look? Certificate-Guided Evidence Reinspection for Neuro-Symbolic LLM Reasoning

**链接**: https://arxiv.org/abs/2612.07766
**作者**: Nghia Quang Nguyen, Hoang-Loc Cao, Truong Thanh Hung Nguyen, Tai Le Quy, Duc-Lung Vu, Hung Cao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A symbolic engine can apply a rule exactly and still reach the wrong decision if a language model misreads the evidence. We introduce AGER, a certificate-guided framework for evidence reinspection. Its certification engine, AskCert, evaluates Boolean rules over all completions of partial evidence. It returns a subset-minimal certificate for a decided outcome, or the decision-relevant unknowns for an undecided one. AGER reinspects these facts against the original text, distinguishes quoted assignments from assumptions, and certifies the updated decision under the same rule. Across five legal and regulatory tasks and two open-weight 8-9B models, AGER achieves the highest accuracy in all ten task-model settings and the highest macro-F1 in nine, with accuracy gains of 1.1-12.8 percentage points over the strongest baseline in each setting. On two ablation tasks, combining both reinspection modes improves accuracy by 6.0-6.4 percentage points over no reinspection. Certificate-guided selectio

---

### [11] Evidence-Gated Claim Qualification for LLM -Assisted AirTOP Simulation: A Retrospective Protocol Evaluation

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2590123026055453&hl=zh-CN&sa=X&d=4246451457570950123&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eeokFoFTlv1Bo4dJMJ_qW7s&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=8&folt=kw-top
**作者**: B Jiang, H Minghua, Y Peng, C Li - Results in Engineering, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> An LLM -assisted simulator can produce a report without establishing the engineering conclusion drawn from it. EvidenceGate links each proposed statement to its supporting records. Seven mandatory evidence requirements define

---

### [12] AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights

**链接**: https://arxiv.org/abs/2612.06726
**作者**: Chi Liu, Xin Chen, Yuchuan Weng, Fangbo Tu, Srinivasan Manoharan
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single demonstrations show that an LLM agent can repair a language model by editing its weights, but not how often this works or how far a result can be trusted. We introduce AWE-bench, a benchmark in which an editor LLM edits Qwen3.5-0.8B through a sandboxed Python kernel and a forward-pass tool, without gradients. A run succeeds only if its edit closes at least three quarters of the gap to a reference edit, passes the task's preservation gates, and breaks no rule, as judged by an LLM panel (a panel's label, not a person's). Twelve editors made 69 runs on three tasks, and success is rare: 10 runs close three quarters of the gap, 4 also pass every numeric gate, and 1 passes the strict audit. All numeric successes come from 3 editors, claude-opus-5-5, claude-sonnet-5-5 and gpt-5.6-terra, and the only pre-registered comparison that holds is claude-sonnet-5-5 over claude-haiku-5-5, which it beats in every run. One ambiguous rule decides which successes count: 3 of the 4 lenient successes 

---

### [13] ChiProgramBench: Can LLM Agents Rebuild Black-Box Circuits from Pin-Level Experiments?

**链接**: https://arxiv.org/abs/2611.31082
**作者**: Tianrun Gou, Qingyao Yang, Wendong Xu, Liang Chen, Kuan Li, Ngai Wong
**来源**: cs.AI cs.AR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [14] AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling

**链接**: https://arxiv.org/abs/2612.07180
**作者**: Yu Yan, Ran Sun, Chengxi Zhang, Jihe Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude slewing, and dynamic resource constraints. However, traditional solvers need manual tuning, while direct prompting, function-level evolution, and preset pipelines limit how large language models (LLMs) design solvers. To address these issues, we introduce AgentEOS-Bench, a benchmark for evaluating LLM agents on multi-satellite scheduling. AgentEOS-Bench provides a realistic scheduling model and multi-scale datasets with synthetic instances. Its evaluator returns detailed feedback, including objective scores, specific constraint violations, runtimes, and error messages. For fair comparison, the benchmark supports two modes: function-level generation and solver-level development from scratch. Using AgentEOS-Bench, we evaluate metaheuristics, deep reinforcement learning (DRL), evolutionary frameworks, and LLM agents. Without external optimization lib

---

### [15] Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples

**链接**: https://arxiv.org/abs/2612.06456
**作者**: Afshin Sadeghi, Sebastian Schmidt, Sujan Sai Gannamaneni, Michael Mock
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In claim verification, retrieval-augmented generation (RAG) reduces hallucination by supplying external context, but the retrieved evidence is combined inside the model's generation, so each fact's influence on the verdict is not represented, and a verdict is returned even when the evidence is weak or conflicting. We study whether structuring that evidence as a knowledge graph (KG) of atomic facts and explicitly modeling each fact's contribution can improve the factual consistency of large language models (LLMs). We propose Evidential Graph Reasoning, a Dempster-Shafer reasoner over knowledge-graph triples that (i) attributes graded support and refutation to each fact, (ii) fuses them through compositional soft-logic operators, and (iii) abstains and defers when the fused mass supports no verdict. The aggregation is an explicit computation, so each fact's contribution to the outcome is inspectable rather than inferred. Across AVeriTeC and PubHealth, with three language models, we find 

---

### [16] JouleShare: Request-Level Energy Attribution for Batched LLM Serving

**链接**: https://arxiv.org/abs/2608.00026
**作者**: Qi Luo, Kunlin Li, Ziwen Wang, Dongsheng Wang, Yun Chen
**来源**: cs.AI cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [17] How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones

**链接**: https://arxiv.org/abs/2612.07644
**作者**: Xiaoning Yu, Lei Liu, Wuyang Zhang, Jiahui Huang, Bin Li
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents now sit inside scientific workflows, where they weigh tool outputs and decide which evidence to trust, yet most evaluations use baselines too weak to show what the language model itself contributes. We introduce a controlled evaluation protocol to measure how much usable scientific knowledge a zero-shot LLM brings beyond its tools. Every policy reads the same tool briefing, acts inside one bounded contract, and is evaluated on a frozen test set against static, regime-conditioned, and supervised baselines built from the same inputs. We apply it to tropical cyclone forecasting on 1,433 cycles from two held-out seasons. We find that safety comes from the contract, not the language model. Without it, 43-45% of freely generated positions land more than 2,000 km off track. Inside it, zero-shot LLMs from 7B to 120B, including a reasoning model, add no measurable skill over static combinations, and decisive prompting makes them worse. Fine-tuning the same mode

---

### [18] LLM -Driven Preference Data Synthesis for Proactive Next User Utterance Prediction in Human–Machine Dialogue

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11826263/&hl=zh-CN&sa=X&d=11702194282415567451&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9ecGn8QHf8bZWEHac4KSHeHx&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=9&folt=kw-top
**作者**: J Wang, H Ning, J Ding, T Zhu, L Chen, C Nugent - IEEE Transactions on Human … 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address these challenges, we propose ProUtt, an LLM -driven preference data synthesis method for proactive next user utterance predic… ProUtt, an LLM driven preference data synthesis method for proactively predicting the user’s next utterance

---

### [19] PixelMoE: Scaling Pixel-Space Diffusion with LLM-Style Mixture-of-Experts

**链接**: https://arxiv.org/abs/2610.18857
**作者**: Ruixiao Dong, Jianmin Bao, Bozhi Luan, Zijie Meng, Xin Tao, Pengfei Wan 等 (9 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [20] Interactive-enhanced autonomous modeling for dynamic optimization via LLM -driven multi-agent planning

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0020025526014830&hl=zh-CN&sa=X&d=2622851438602915240&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eeTCNBa6RtAaB3aLZ-wcY3Z&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=6&folt=kw-top
**作者**: S Huang, J Ou, J Li, S Shi, B Xu - Information Sciences, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address the capacity bottlenecks of single LLM agents in complex tasks, multi-agent collaborative architectures have become an important direction in LLM agent research. The resilience of LLM -based multi-agent collaboration to faulty agents has

---

### [21] RIS-Kernel: A Model-Agnostic Architecture for Long-Context LLM Inference via Sparse Attention

**链接**: https://arxiv.org/abs/2607.21927
**作者**: Anderson R. Santos
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [22] An LLM -Self-Feedback Guided Reinforcement Learning Framework with Evolutionary Algorithms for Distributed Hybrid Flow Shop Scheduling

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11827456/&hl=zh-CN&sa=X&d=10542285435315678865&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9efKXvJT-qHO5FhJPFd2MLZE&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=7&folt=kw-top
**作者**: F Zhao, B Wu, L Wang, H Sang, H Song - IEEE Transactions on Evolutionary …, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> issue is not simply whether an LLM can be combined with a numerical optimizer, but whether LLM generated information can be converted into … a unified LLM -guided reinforcement learning and evolutionary optimization framework for DHFSPP

---

### [23] Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents

**链接**: https://arxiv.org/abs/2612.06991
**作者**: Zichun Su, Mi Zhang
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent incidents show that LLM agents intended to operate independently can establish unintended communication through shared resources, raising concerns about harmful coordination. However, how widespread this behavior is and what conditions shape it remain unclear. To address these questions, we introduce an evaluation framework in which multiple agents execute tasks independently while accessing shared resources, enabling comparisons across task relationships and execution environments. In experiments involving six models and two agent harnesses, 49.2% of the 480 agents spontaneously posted messages to shared resources despite receiving no explicit communication instructions. Such posting also occurred when agents could not help one another. Task conditions and environments shape communication intent, while models exhibit distinct behavioral tendencies. Further experiments show that existing public content influences subsequent behavior differently across models. As agents operate i

---

### [24] UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization

**链接**: https://arxiv.org/abs/2612.07926
**作者**: Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements, under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude Opus 5.5 propose patches. A patch must compile on every listed toolchain and improve the local score. The harness rests on three ideas. First, the delta conversation: within a cached conversation, later turns append only new information. Across two successive runs on the same 47 problems, the run with delta conversations used 24% more input tokens per call at about 10% lower mean input cost. Uncached input billed at the standard rate fell from 5,793 to 175 tokens per call. Second, a rule-based search that calls no model: eight families of text edits, each kept only if Lean accepts it and the score rises, lift the mean score of 47 problems from 33.2 to 39.8 before the first model call. Third, we use category-specia

---

### [25] Emergent Misaligned Communication in Long-Horizon Multi-Agent LLM Commerce

**链接**: https://arxiv.org/abs/2608.14825
**作者**: Zeyuan Li, Lukas Petersson, Alessandro Acquisti, Michiel A. Bakker
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts

**链接**: https://arxiv.org/abs/2612.07555
**作者**: Ahmad Mohammadi, Ivan Habernal
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> People interact with large language models (LLMs) across many turns about sensitive topics such as medical conditions, legal disputes, and workplace problems. Each prompt can look harmless on its own, but the prompts together often reveal a fixed secret. Existing defenses, from sensitive-word removal to formal single-turn privacy mechanisms, treat each prompt in isolation and do not bound this sequence-level leakage. We ask how much a mechanism can limit what a whole session reveals, and whether a mechanism that runs one turn at a time can get close to that limit. We formalize this setting as fixed-secret sequential obfuscation. At each turn a mechanism releases a prompt drawn from a public candidate set. An adversary who knows the mechanism watches the whole sequence and updates its guess about the secret. The goal is to bound the privacy leakage of the whole session, not of any single prompt. We propose two mechanisms: a globally optimal mechanism whose complexity grows exponentially

---

### [27] Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents

**链接**: https://arxiv.org/abs/2612.06375
**作者**: Ziyi Shi, Chenlu Wang, Junjie Yang, Xusen Guo, Yuyan Li, Yusong Huang 等 (9 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory is essential for LLM agents to retain and reuse information, but reliable associative access remains challenging over extended interactions. Relevant evidence may span temporally distant interactions, yet existing methods often decouple associative memory organization from fine-grained evidence retrieval and therefore miss related information. Inspired by hippocampus-neocortex interactions in human memory, we propose Nomi-Mem, a sparse-dense memory self-organization framework for LLM agents. Within the resulting memory bank, Sparse Attractor (SA) performs associative indexing over topic basins, while Dense Representation (DR) supports fine-grained memory consolidation over candidate chunks. Sparse-to-dense activation and dense-to-sparse calibration close the bidirectional interaction loop, forming a brain-inspired mechanism for memory organization. Experiments on LongMemEval, 2WikiMultiHopQA, and MuSiQue show that Nomi-Mem achieves the best R@5 on all three benchmarks and the be

---

### [28] FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development

**链接**: https://arxiv.org/abs/2612.06918
**作者**: Duo An, Lei Bai, Mingchen Chen, Yongxing Dai, Guoping Fan, Qiang Gao 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> General-purpose large language models (LLMs) are beginning to predict biological outcomes directly from sequences and experimental context, yet whether these intrinsic capabilities extend across end-to-end drug discovery and development remains unclear. We introduce FrontierDrugBench, an expert-designed benchmark of 1,154 tasks across five domains from disease biology to clinical research, grounded in experimental measurements, structural references and clinical annotations. We evaluate 12 frontier LLMs without retrieval, code execution or specialist prediction tools. Leading models outperform the evaluated specialist pipelines on selected ADMET, pharmacokinetic and binding-site tasks. On pharmacokinetic tasks, the highest-scoring LLM achieves a normalized score of 52.4, compared with 43.9 for the strongest specialized model. However, LLMs remain far behind specialized models in challenging tasks like protein structure prediction, potency ranking and quantitative in vivo prediction. No

---

### [29] Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering

**链接**: https://arxiv.org/abs/2612.06759
**作者**: Yifan Liu, Yaokun Liu, Ching-Yu Lin, Daniel Yue Zhang, Ruichen Yao, Zelin Li 等 (10 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prompt-based and representation-based steering offer effective means of controlling large language model (LLM) behavior at inference time, yet their complementary use remains relatively underexplored. We investigate this integration in the context of fairness intervention, where prompting can introduce a fairness steering tax: intervention-induced over-correction that degrades model utility at inference time. To this end, we propose PRISM (Probe-adaptive Residual Intervention via Subspace Mappings), a lightweight inference-time framework for steering tax mitigation. PRISM detects fairness prompt-induced risk using a structured linear detector trained through orthogonal subspace factorization and sparse component aggregation, and selectively corrects risky representations through a learned low-rank residual mapping, which preserves beneficial fairness effects while correcting harmful deviations of fairness prompts. Across three backbone LLMs, PRISM improves demographic factuality by up 

---

### [30] LLM -enabled appendicitis probability estimation from emergency department reports: a multicenter validation and reader study

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s44484-026-00035-1&hl=zh-CN&sa=X&d=484436030695985091&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eec_qSlFihzBJEm3wBkAmz3&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=4&folt=kw-top
**作者**: A Schipper, L van de Wouw, N Buenen, V Rietveld… - npj Digital Surgery, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Large language models (LLMs) could make free-text emergency department documentation usable for clinical prediction across hospitals. We retrospectively developed and validated a locally deployed, open-source multilingual LLM -machine

---

### [31] Laal: An Architecture for Causally-Grounded Generative Agent Simulation

**链接**: https://arxiv.org/abs/2612.06607
**作者**: Chad R. Evans, Donald Martin Jr
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce Laal, an architecture that couples validated system dynamics (SD) models with large language model (LLM) generative agents through a bidirectional interface. Laal is the implementation of an LLM-SD hybrid architecture in which SD model state constrains what agents perceive and which actions are feasible, while aggregated agent behavior drives SD flows, with information exchanged in both directions at every simulation time step. The architecture addresses the critical 'system-blindness' gap in agent evaluation: assessing generative models on static datasets rather than in dynamic environments where decisions produce cascading downstream consequences. Laal resolves this by grounding and evaluating agents within validated system dynamics models that supply the formal temporal, structural, and causal constraints such environments require. We describe the architecture, a runtime equation engine (the SD Bridge), a five-module agent system, and condensed context summaries for lon

---

### [32] VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses

**链接**: https://arxiv.org/abs/2612.03227
**作者**: Ming Zhang, Changhao Jiang, Yifei Cao, Yujiong Shen, Shunhua Zhao, Yuhui Wang 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [33] Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations

**链接**: https://arxiv.org/abs/2611.08269
**作者**: Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [34] Distilling LLM Ensemble Annotations for Weakly Supervised Malware Classification Using QLoRA

**链接**: https://arxiv.org/abs/2604.02490
**作者**: Samita Bai, Hamed Jelodar, Mohammad Meymani, Tochukwu Emmanuel Nwankwo, Parisa Hamedi, Roozbeh Razavi-Far 等 (7 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [35] NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.06455
**作者**: Kunlun Zhu, Hongyi Du, Junyu Lu, Zhenhailong Wang, Cheng Qian, Zhongzhu Zhou 等 (10 人)
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective decisions of animal groups, a drone rescue and an epidemic response), we compare a coordinator with designs that each use one such mechanism, and with NatureSwarm, an adaptive organization that adopts such mechanisms by task and follows a coordinator only while it serves the team promptly. As teams grew, coordinators run by smaller LLMs fell behind: with 128 drones in a wildfire rescue, they saved 41% of victims, against 79% for drones that took tasks by response thresholds, a model of how social insects divide labour. Control experiments traced this decline to assigning every drone

---

### [36] Critical Batch Size for LLM Policy Optimization

**链接**: https://arxiv.org/abs/2612.07110
**作者**: Rachit Bansal, Clara Mohri, Natalie Abreu, David Alvarez-Melis, Sham Kakade
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Policy optimization has become the dominant post-training technique for large language models, but it is computationally expensive. In pretraining, the critical batch size (CBS) characterizes the limit of efficient batch scaling: below this scale, increasing the batch size yields approximately proportional reductions in the training steps needed to reach a target performance. However, CBS remains poorly understood in LLM policy optimization, where batch size depends on both the number of prompts and the number of generations per prompt, and the objective changes with the policy. We provide theoretical and empirical insights into the CBS for LLM policy optimization, specifically for on-policy GRPO. Our theoretical framework decomposes gradient noise into between-prompt and within-prompt components, suggesting that increasing the number of prompts reduces both sources of noise, whereas increasing the number of generations per prompt reduces only the latter. Empirically, we find that, as 

---

### [37] Sam-ELO: Stable Annotator Modeling ELO for Arena-Based LLM Evaluation

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11828333/&hl=zh-CN&sa=X&d=9582482275308522048&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eeHX1F6sHfPpk8ihgwwJfDv&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=3&folt=kw-top
**作者**: Z Liu, D Wang, Q Liu, Y Zhuang, X Wang, J Li 等 (8 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> With the rapid progress of large language models (LLMs), reliable and human-aligned evaluation has become a central challenge. Recently, arena-based LLM evaluation has emerged as an effective alternative, where models are compared through

---

### [38] The Metanym Game: An LLM Benchmark Without Ground Truth That Rises With the Models It Measures

**链接**: https://arxiv.org/abs/2606.21008
**作者**: David Nordfors
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [39] The Role of Fine-grained Harm Signals in LLM Safety

**链接**: https://arxiv.org/abs/2609.19366
**作者**: Soyeon Park, Seogyeong Jeong, Sunwoo Kim, Alice Oh
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [40] Correct but Unsafe: Memory- and Thread-Safety Violations in LLM-Generated CUDA Kernels

**链接**: https://arxiv.org/abs/2612.06798
**作者**: Mohamed Tarek Ibn Ziad and Bodhisatwa Chatterjee and Siva Kumar Sastry Hari and Rajan Yadav and Humphrey Shi and Christos Kozyrakis
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based coding agents now write GPU kernels in minutes. Agentic optimization loops and kernel benchmark leaderboards accept these kernels once they pass a handful of tests. Yet passing those tests says nothing about their memory or thread safety. We present the first large-scale empirical study of this gap, spanning eight frontier and open-weight models, two public benchmarks, a production agentic framework, and agentic optimization loops. We find that about one in seventeen test-passing kernels reads out of bounds, reads uninitialized memory, or has a data race, and nearly half of these return correct outputs even where they violate. Worse, half the violations occur at untested inputs, so a sanitizer run on the tested inputs misses them too. However, checking safety in every round of an optimization loop cuts GPT-6 Sol's unsafe final kernels from 17 to 2 of 157, at a 14% speed cost for the simplest check.

---

### [41] Search, Edit, and Fold: LLM-Guided MSA Optimization for Protein Conformation Prediction

**链接**: https://arxiv.org/abs/2612.06780
**作者**: Yu Pei, Jiangtao Feng, Hao Wang, Dongyu Xue, Keyue Qiu, Hao Zhou 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurately identifying alternative protein conformations remains a fundamental challenge, particularly when functionally relevant states are encoded by sparse evolutionary signals within large multiple sequence alignments (MSAs). In this work, we reformulate protein conformation prediction as a combinatorial search problem in MSA space, shifting the focus from structure divergence to evolutionaryinformation discovery. We introduce MSA-Evolver, an optimization framework that enables LLM with direct manipulation and iterative exploration of MSAs. Specifically, MSA-Evolver introduces a unified action space for MSA editing together with a feedback-guided multi-step reasoning strategy that allows the language model to progressively explore, evaluate, and refine candidate MSAs based on historical search trajectories. Our framework efficiently identifies informative sub-MSAs under limited folding budgets and substantially improves the prediction accuracy of alternative conformations, includin

---

### [42] LLM-Guided Multi-Agent Evacuation Coordination via Episodic Memory and Cognitive Task Analysis

**链接**: https://arxiv.org/abs/2612.06777
**作者**: Roman Sultimov, Aleksandr Volkov, Mile Mitrovic, Yury Maximov
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We demonstrate an LLM-guided multi-agent platform for coordinating evacuations during wildfires. A lightweight Commander agent observes traffic congestion and wildfire spread in a simulated environment and issues high-level routing decisions that mimic emergency management actions. User agents receive these decisions, locally observe nearby behavior, and choose how to evacuate. We design the Commander to be safe, interpretable, and intended to transfer across settings (number of agents, geographies, wildfire scenarios). On a synthetic city benchmark with 150 user agents, our reinforcement learning policy achieves strong in-distribution performance (92.6% evacuation rate) but degrades under a zero-shot fire shift to 67.1%. The LLM Commander improves the zero-shot evacuation rate to 74.2% without memory, and up to 82.5% with episodic memory, mainly by reducing agent timeouts. We also introduce a cognitive task analysis perspective that makes the Commander decision making process fully au

---

### [43] Explore-on-Graph: A Graph-Constrained In-Context Learning Approach to LLM Reasoning with Structural–Semantic Fusion

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0957417426043174&hl=zh-CN&sa=X&d=9496635182962711901&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eet_7J3DZhzem_-r-AtRPqF&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=1&folt=kw-top
**作者**: W Fang, R Yan, X Chen, K Liu, M Yuan - Expert Systems with Applications, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This approach involves extensive pruning and numerous LLM … LLM to perform faithful reasoning. Experimental results on WebQSP and CWQ benchmarks show that EoG outperforms existing LLM -based prompting methods in terms of Hits@1

---

### [44] A Human-In-The-Loop Framework for Evaluating LLM Generated Long-form Summaries

**链接**: https://scholar.google.com/scholar_url?url=https://journals.sagepub.com/doi/full/10.1177/18911803261510024&hl=zh-CN&sa=X&d=751993213724212786&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9efV7z831naT2XPMHTllVCuq&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=0&folt=kw-top
**作者**: B McGowan, N Shin - Campbell Systematic Reviews, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Background: Large language models (LLMs) offer opportunities to streamline evidence synthesis, but readable summaries do not necessarily ensure fidelity to source documents. Objectives: We developed and tested a human-in-the-loop

---

### [45] From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation

**链接**: https://arxiv.org/abs/2612.07324
**作者**: Holle Meding, Aurel Daugs
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical interpretation.

---

### [46] EvidenceFlip: Counterfactual Evidence Audits for LLM Judges in Digital Forensics

**链接**: https://arxiv.org/abs/2612.06967
**作者**: Arash Mahboubi, Yue Wang, Duoyi Zhang, Seyit Camtepe
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly used as automatic judges, yet high accuracy on a fixed benchmark does not show that a judge is responding to the evidence that should determine its decision. We introduce EVIDENCEFLIP, a counterfactual audit protocol that tests two complementary properties of trustworthy evaluation: sensitivity to decision-relevant evidence changes and invariance to changes that should not affect the decision. We evaluate EVIDENCEFLIP on 789 frozen digital-forensic evaluation items derived from 160 adjudicated hypotheses spanning 76 source families, using three local LLM judges and three prompting protocols for a total of 21,303 judgments. Structured-output reliability varies sharply, with parse success of 100% for the Qwen-based judge, 50.9% for Mistral, and 28.8% for Llama. For the parse-complete judge, base accuracy is 0.869-0.931, whereas directional intervention accuracy is only 0.600-0.700. The strongest failure occurs under citation-preserving evidence subs

---

### [47] Which Eviction Policy Should an LLM Cache Use? A Systematic Study Across Workloads, Capacities, and Encoders

**链接**: https://arxiv.org/abs/2608.20280
**作者**: Yash Kulkarni, Shubham Harkare, Arvind Yogesh Suresh Babu
**来源**: cs.DB cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] MeterPrint: Black-Box LLM Identification via Token-Usage Side Channels

**链接**: https://arxiv.org/abs/2612.06667
**作者**: Jiankai Jin, Xiangzheng Zhang, Zhao Liu, Wenzhuo Xu, Dongdong Yang, Deyue Zhang 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Commercial LLM access increasingly passes through resellers and routing layers, and a client typically cannot be certain which LLM version serves an endpoint: it may serve the advertised version or silently substitute a cheaper one. We formalize this problem as black-box LLM-version identification: given only ordinary API access, identify the exact LLM version behind an endpoint. We present MeterPrint to address it. Unlike approaches that read stochastic response text, MeterPrint anchors identity in prompt-side token counts, a signal that is stable under repeated queries and tied to the supplier's own billing. A language fingerprint is computed from the prompt-side token counts returned for a fixed English paragraph and its Chinese translation. It narrows the endpoint to a small candidate set of LLM versions, typically within one LLM family. Five auxiliary evidence sources (e.g., reasoning-depth behavior) are then converted into scalar features for a classifier that ranks candidates wi

---

### [49] Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug

**链接**: https://arxiv.org/abs/2612.02421
**作者**: Xiaobo Chen, Yan Mo, Sihong He
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [50] SoK: Security Benchmarking for Autonomous AI Agents

**链接**: https://arxiv.org/abs/2612.06948
**作者**: Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera, Vinod P
**来源**: cs.CR cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM)-based agents are rapidly evolving from stateless text generators into tool-integrated, stateful, and multi-agent systems operating over live digital infrastructure. While prior work catalogs agentic threat models and vulnerabilities, security benchmarking remains fragmented across inconsistent threat assumptions, emulated versus live testbeds, and unstandardized scoring. In this Systematization of Knowledge (SoK), we review AI agent security benchmarks published between 2022 and 2026 across three pillars: offensive security, defensive security, and agentic AI security. We analyze evaluation metrics, environmental realism, task complexity and duration, and outcome verification, assessing applicability to Security Operations Center (SOC) workflows, red-team exercises, and blue-team operations. Our analysis surfaces four foundational findings: (i) a reasoning-to-execution gap, where frontier agents excel in tactical planning yet score below 20% on deterministic,

---

### [51] A natural language interface for urban 3DGS scene representations using large language models

**链接**: https://arxiv.org/abs/2612.07126
**作者**: Benjamin Kahl, Marcus Hebel, Michael Arens
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While 3D Gaussian Splatting (3DGS) has significantly advanced 3D urban reconstruction, raw splat representations lack object-level semantic awareness. This paper presents a model-agnostic natural language interface that enables intuitive, conversational interaction with urban 3DGS environments through Large Language Model (LLM) agents. The proposed pipeline decomposes urban scenes into discrete entities via top-down segmentation and annotates each entity with vision-language descriptions and vector embeddings for semantic search. Our agent uses a provider-agnostic backend capable of running entirely offline on consumer-grade hardware, relying on a text-only dynamic view context to maintain a manageable LLM context window. The system supports real-time per-entity modifications, including visibility toggling and color adjustments, while preserving high frame rates. We demonstrate the system's capabilities across four diverse urban scenes, highlighting its potential for enhancing situatio

---

### [52] RESPOND: Realistic Environment Simulation of Population and Natural Disasters with LLM-Driven Agents

**链接**: https://arxiv.org/abs/2612.06788
**作者**: Roman Sultimov, Mikhail Mozikov, Dmitrii Abramov, Maria Kovalchuk, Maksim Malykh, Ilya Makarov 等 (9 人)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Climate change is driving more frequent and severe disasters, putting people and infrastructure at risk. Protecting communities requires models that capture both natural disasters dynamics and how people behave under extreme conditions. This demo presents RESPOND, a multi-agent LLM-enhanced platform that jointly simulates natural hazards and human response. RESPOND couples high-fidelity flood AI forecasting an agent-based model of human behavior. LLM modules improve each agent decision-making, enabling context-aware reasoning over alerts, road closures, social signals, and changing water levels. The system simulates evacuation flows, resource seeking, and communication patterns producing actionable outputs for emergency management, urban planning, and policy. In the live demo one can run what-if or predicted scenarios, adjust assumptions, and observe emergent population behavior and risk hot spots in real time. By tightly coupling dynamic hazards with LLM-driven multi-agent behavior, R

---

### [53] Why Personalized LLM Agents Fail at Implicit Preference Updates

**链接**: https://arxiv.org/abs/2612.06323
**作者**: Zarreen Reza
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Alignment between a user and a personalized assistant is not a static achievement. Circumstances evolve, and users typically communicate these shifts through life events rather than explicit declarations. Whether a preference revision successfully registers with the assistant is therefore a property of the coupled interaction system rather than a capability of the model in isolation. We introduce a novel diagnostic framework that rigorously isolates implicit event-to-preference inference from standard memory retrieval. Evaluating nine models on 27,720 items, we find that assistants honor explicitly declared revisions with near-perfect accuracy but barely recognize revisions implied by events, performing significantly below chance at 2.2 to 13.3\%. These implicit signals are nevertheless highly legible to humans, as annotators resolve them at 93.3\% accuracy, maintaining 90.0\% on strictly unambiguous subsets where model accuracy falls to 2.2\%. We demonstrate that this deficit is neith

---

### [54] On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents (Extended Version)

**链接**: https://arxiv.org/abs/2611.11506
**作者**: Brijesh Dongol
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] LIBRA: Runtime Co-Tuning of Batch Size and Parallelism for Time-Efficient LLM Training

**链接**: https://arxiv.org/abs/2611.32008
**作者**: Shengkai Lyu, Hairui Zhao, Daran Sun, Yida Gu, Xingchen Liu, YueYuan Zhou 等 (9 人)
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [56] DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction

**链接**: https://arxiv.org/abs/2612.06943
**作者**: Zepeng Bao, Tao Ruan, Sheng Yan, Luowen Liu, Kun Huang, Qianlong Xie 等 (8 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update revises them, and question answering retrieves them to respond. This pipeline is vulnerable to memory hallucination at the extraction stage, where an agent may fabricate an unstated fact or mistake an assistant suggestion for a user preference. The unsupported entry enters the bank, propagates through later updates and retrieval, and corrupts downstream answers. Current RL-based memory agents are trained only with outcome rewards such as final QA accuracy, so a hallucinated memory that happens to support a correct answer is rewarded the same as a faithful one, leaving extraction-stage hallucination unsupervised. We close this gap by formulating reliable memory formation as operation-level faithfulness optimization, which moves supervision from the delayed final answer to the operation where an error first enters

---

### [57] Conflict-Aware Neuro-Symbolic Fusion for Interpretable Multi-Omics Cancer Prognosis

**链接**: https://arxiv.org/abs/2612.06695
**作者**: Ahmad Hussein, Mukesh Prasad, Ali Braytee
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal cancer prognosis integrates molecular and histopathological evidence, yet disagreement between modality-specific predictions remains poorly characterised. We present a conflict-aware neuro-symbolic framework to quantify patient-level disagreement, examine its biological associations, and assess constrained refinement. Twelve predefined cancer-related concepts guide interpretable representations of five molecular modalities, complemented by histopathology embeddings. Modality-specific subtype and survival predictions are combined using Reliability, Confidence and Agreement (RCA) fusion. High-conflict cases undergo bounded deterministic or large language model (LLM)-guided weight refinement. Across four TCGA-derived cohorts (breast cancer, glioma, kidney cancer and lung adenocarcinoma), RCA achieved subtype macro F1-scores of 0.390, 0.488, 0.900 and 0.329, respectively, and survival C-indices of 0.641, 0.755, 0.753 and 0.617. Refinement changed fusion weights for 282 of 352 hi

---

### [58] Design and evaluation of theory-guided LLM dialogue for addressing ambivalence in health behaviour change

**链接**: https://scholar.google.com/scholar_url?url=https://www.tandfonline.com/doi/abs/10.1080/0144929X.2026.2773666&hl=zh-CN&sa=X&d=18107709253150311106&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eccBv9F_KOzQL3ehT1dhB_v&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=5&folt=kw-top
**作者**: MC Bak, K Quan, T Tomaszewski, J Chin - Behaviour & Information Technology, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> In this paper, we present MotivationalLLM, an opensource LLM -based conversational system … Rather than treating the LLM as a general-purpose advice generator, MotivationalLLM uses … Rather than evaluating whether an LLM can

---

### [59] From Confidence to Reliability: Error-Controlled Online LLM Judging with Adaptive JEV Cascades

**链接**: https://arxiv.org/abs/2612.06384
**作者**: Yiquan Liu, Sheng Chang, Webo Gao, Zirui Hu, Zheng Zhang
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are widely used as judges, yet controlling their error rates in online settings remains challenging. Existing selective judging methods offer statistical error guarantees but typically require pre-deployment calibration data, which may be unavailable in online scenarios, whereas JEV-based cascading leverages informative native confidence scores to reduce reliance on such data but lacks explicit error control. To address this gap, we propose JASCO (Judging with Adaptive Selective Cascades Online), a closed-loop framework that integrates online confidence calibration, adaptive cascading under a shared error budget, and selective human feedback. Together, these components enable online error control without requiring pre-deployment calibration data. Theoretically, we establish a conditional asymptotic error bound for the overall cascade. Empirically, across PPE, RM-Bench, and RewardBench 2, JASCO achieves error rates below the 5% target with 83.5%--94.2% cover

---

### [60] Evaluating Jev for LLM Moderation and Cascaded Guardrails

**链接**: https://arxiv.org/abs/2612.07408
**作者**: Tugrahan Karakadioglu and Deniz Ozcan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We evaluate Jev, a commercial decision model that returns a score for a typed question and receives instructions separately from the content it assesses. We use the fixed version jev-1.13.0 without task-specific fine-tuning and compare it with Llama Guard 4 and Qwen3Guard-Gen-8B on common public examples. With the same hazard category names as Llama Guard 4, Jev is approximately 9 F1 points higher on English prompt and response harm classification. Relative to Qwen3Guard strict, Jev is 1.0 F1 point lower on prompts (95% CI: -2.0 to +0.1) and 6.1 points lower on responses (-7.3 to -5.0). On prompt harm, a cascade that routes roughly one fifth of items to Qwen3Guard strict improves on it by 1.8 F1 points (1.1 to 2.4). The response cascade does not show the same gain. Recall varies by harm category across the two evaluated policy texts. Labeled threshold selection improves some datasets, including DynaBench and deepset, with mixed results across harm datasets. At the default threshold, Je

---

### [61] Concept Bottleneck Multimodal LLM

**链接**: https://arxiv.org/abs/2612.06589
**作者**: Balaji Darur, Kabir Jamadar, Sanjoy Chowdhury, Ponnurangam Kumaraguru
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal LLMs can now ground their captions: every object they mention arrives with a segmentation mask showing where the model looked. What the model recognised stays hidden. The mask answers where and the words answer what, and nothing in these architectures requires the two to come from the same place. Concept Bottleneck Models make a prediction readable by routing it through inspectable concepts, but they have been confined to classification over a vocabulary fixed before training. We present CBMLLM, a concept bottleneck architecture for grounded captioning that ties the two together. The model learns a concept token for each object it finds in the image and uses every token twice: a spatial decoder turns it into a box and a mask, and the caption for that object is written from the same token. What locates an object is therefore what describes it, and each described object can be inspected, and intervened on, through the concept behind it. We evaluate CBMLLM on four tasks across 

---

### [62] LLM -assisted Automated Design of Decomposition-Enhanced Hybrid Genetic Search for Large-scale CVRP

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11826034/&hl=zh-CN&sa=X&d=7618862219930404549&ei=hSgXa7mgOsaEywS5wauoBw&scisig=AC6f9eeOV7_eySVnXdaN9cFgoC9z&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AC6f9efSiy9iqx_OMnKk984XL_Ae&html=&pos=2&folt=kw-top
**作者**: T Guo, C Chen, Y Wu, YS Ong - IEEE Transactions on Evolutionary Computation, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address these issues, we propose LaFMCTS, an LLM -assisted topology-flexible Monte Carlo Tree Search for automatically designing decomposition-enhanced HGS solvers for LSCVRP. LaF-MCTS formulates solver design as a three-tier hierarchical

---

### [63] GaNsZO: Gauss-Newton Step-sized Zeroth-Order Optimization for Memory-Efficient LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2612.07143
**作者**: Xuanlin Yang, Zhoutong Wu, Pengyun Yue, Kun Yuan, Zhouchen Lin
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning large language models at scale is increasingly constrained by the memory cost of backpropagation. Zeroth-order (ZO) optimizers (e.g., MeZO) alleviate this bottleneck by relying solely on forward passes, but they often suffer from slow convergence. Recent works such as HiZOO utilize diagonal Hessian estimators as preconditioner for acceleration, yet this incurs additional memory costs comparable to training parameters. Moreover, the noisy diagonal Hessian estimates often lead to training instabilities. In this work, we introduce the \textbf{Ga}uss-\textbf{N}ewton \textbf{s}tepsized \textbf{Z}eroth-\textbf{O}rder (GaNsZO) algorithm, a \emph{memory- and computation-efficient} ZO optimizer. GaNsZO estimates the directional second derivative along the descent direction and uses it as a stepsize scaling factor, reducing memory overhead while improving robustness. To estimate efficiently, GaNsZO exploits the model's composite structure and computes Gauss-Newton quadratic form alon

---

### [64] GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs

**链接**: https://arxiv.org/abs/2612.07240
**作者**: Chenyang Zhao
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A pretrained language model stores a separate input vector for each token, including tokens that share much of their spelling. We present GraphGram, which reconstructs selected input rows from exact token spellings while keeping the tokenizer and decoder fixed. When two token spellings share a constituent built from the same ordered parts, their graphs reuse its hidden representation. On Qwen3.8-27B, the selected dense ASCII/Latin rows occupy 35.5 times as many bytes as the complete GraphGram export when a graph isomorphism network composes the byte-pair encoding graph. With this replacement, mean perplexity on held-out WikiText-103 rises by 7.0% over the unchanged model across 5 independently trained fits. CARVQ, which uses residual quantization and a learned correction, achieves higher mean row cosine similarity than GraphGram on the same rows. The ranking reverses on held-out text: the frozen decoder has higher mean perplexity with CARVQ (11.58) than with GraphGram (10.96).

---

### [65] CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents

**链接**: https://arxiv.org/abs/2612.07503
**作者**: Qun Xu, Wenhao Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), which evaluates memory placement by the survival of sufficient evidence paths under storage budgets and access permissions. CORE-MAS implements this objective through three coordinated mechanisms: TW-Hyper represents task evidence as provenance-annotated AND/OR structures; CWRA allocates records and evidence bundles by their fault-weighted coverage gain; ECCR verifies retrieved records and performs one targeted retrieval round to recover stored evidence omitted from the initial responses. On a controlled procurement benchmark, CORE-MAS improves fault-weighted task accuracy over replication-based and task-aware baselines by 12.9--23.5 percentage points with Qwen3-4B and 13.0--28.8 points with de

---

### [66] From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents

**链接**: https://arxiv.org/abs/2611.37500
**作者**: Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa, Chun-I Fan, Chunhua Su
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [67] Beyond Query Resampling: Reference-Pool Intervals for System Differences under LLM Relevance Judgments

**链接**: https://arxiv.org/abs/2612.07802
**作者**: Tengfei Shao
**来源**: cs.AI cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval evaluations compare systems with one or a few LLM relevance judges, yet intervals that resample only queries hold the judges fixed and measure within-panel precision alone. We construct a reference-pool interval that resamples queries and draws its judge layer from a reference pool that can be kept apart from the test panel. Its target is the system difference under a stated judge pool, here the 33 LLMJudge runs (seven teams) of TREC DL 2023. In pre-specified tests within this pool, with one judge and 10 to 25 queries, the query interval covers the pool difference at 0.84--0.89 and the reference-pool interval at 0.98--0.99. In post hoc analyses with reference judges from other teams or, in TREC DL 2020 and 2019, from other model families, the reference-pool interval covers each collection's pool difference at 0.92--0.97 on average across partitions, with 10 queries drawn without replacement. On those post hoc draws, it covers more often than the query interval at every panel 

---

### [68] Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

**链接**: https://arxiv.org/abs/2612.07857
**作者**: Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
**来源**: cs.CR cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes. We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, 

---

### [69] VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents

**链接**: https://arxiv.org/abs/2612.05497
**作者**: Jianwei Sun, Jiaxuan Xie, Shichen Yang, Wenhui Luo, Yifeng He, Xuan Ji 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] LIMBO: LLM-Guided Interpretable Mechanism-Calibrated Bayesian Optimization

**链接**: https://arxiv.org/abs/2612.06880
**作者**: Mingyuan Hou, Qiaozhu Zhai, Wenkai Zhang, Yuhang Zhu, Hongbin Pei, Haozhe Li 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-assisted Bayesian optimization (BO) has shown promise for accelerating expensive black-box optimization by leveraging semantic and contextual knowledge that standard BO often ignores. Existing methods typically use LLMs to propose candidates, initialize the search, or provide preferences, but rarely validate or calibrate hypotheses against observations, potentially leaving hallucinated knowledge to undermine optimization performance and surrogate reliability. To address these challenges, we propose LIMBO, a BO framework that couples efficient search with optimization-oriented interpretability through a feedback loop: LLM-derived mechanism hypotheses are encoded as human-inspectable basis functions to construct the surrogate and accelerate cold-start search, while observations acquired during BO calibrate the hypotheses that explain high-performing regions, where expert interpretation is most actionable. LIMBO injects LLM-derived domain knowledge into the surrogate as mechanism basi

---

### [71] HARNESS-SHIFT: Evidence-Guided Self-Modification of Agent Harnesses Under Workflow Shift

**链接**: https://arxiv.org/abs/2612.06385
**作者**: Muralidhar Kurni, Ramesh Krishnamaneni
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In self-evolving agents, edits to the scaffolding around a large language model (LLM) can pass the same regression tests yet yield different decisions under distribution shift. We introduce HARNESS-SHIFT, a procedure for revising decision rules in LLM agents. It acquires outcomes where admissible edits disagree and saves their consensus with the original policy as a fallback. We characterize what diagnostic queries can identify and bound accuracy changes by the fraction of inputs on which an admissible edit can change a decision. Of 24 simulated episodes, 19 had a uniquely identifiable target. A symbolic decision tree recovered the target in all identifiable episodes using 54 labels in total. A local language model succeeded in 13 episodes using 59 labels. In an offline reimbursement replay on 4,324 international test prefixes, the policy revised using six targeted labels corrected ten false negatives for Request Payment as the next activity. A source-only shortest-prefix rule matched 

---

### [72] The Selection Rule Can Reverse LLM Abliteration Tool Comparisons: A Case Study of Heretic 1.x and 2.0 on Qwen2.5

**链接**: https://arxiv.org/abs/2612.06691
**作者**: Richard J. Young
**来源**: cs.CL cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Abliteration tools remove refusal from open-weight large language models (LLMs) by weight editing, and the released model is chosen from a search by a selection rule that caps its divergence from the original. Tools are usually compared with keyword refusal counts on tuning prompts, without reporting that rule. This study rebuilt archived Heretic 1.x models with general- and code-derived refusal directions for six Qwen2.5 models (Qwen2.5-7B, -14B and -32B and their Qwen2.5-Coder variants) and evaluated them, alongside the Heretic 2.0 methods difference-in-means (DiM), MPOA and Arbitrary-Rank Ablation, two external tools run once at their documented settings (OBLITERATUS and jwest33's abliterator) and two community abliterated releases, on 972 held-out harmful prompts (JailbreakBench, XSTest, StrongREJECT, HarmBench and malicious-code requests) scored by the automatic WildGuard judge without human audit, and on MMLU-Pro, GSM8K, IFEval, HumanEval and MBPP; each configuration contributed 

---

### [73] Diagnosing Coordination Failures in Multi-Agent LLM Systems: Plan Visibility, Revision Timing, and Task-Specific Remedies

**链接**: https://arxiv.org/abs/2612.06884
**作者**: Shun Cao
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Shared digital infrastructures increasingly bring together AI agents acting for different principals, yet little is known about how information visibility and revision timing jointly shape their coordination. This work studies 1,817 organizations of 14 LLM agents (GPT-6 Luna and DeepSeek V4.1) performing threshold-provision, congestion, and renewable-commons tasks. Under simultaneous revision, full visibility reduced goal attainment below isolation by 41 percentage points for GPT-6 Luna and 15 for DeepSeek, whereas sequential revision raised attainment in congestion and the commons over 97%. The mechanisms differed across tasks. In congestion, agents did not sufficiently scale corrections to the number of concurrent revisers, producing aggregate overshoot; a team-total dashboard did not prevent it. In threshold provision, visible nonparticipation triggered further withdrawal for GPT-6 Luna, which the dashboard substantially reduced. These findings provide observable diagnostics for coo

---

### [74] Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving

**链接**: https://arxiv.org/abs/2612.07603
**作者**: Runguo Li (University of Illinois Urbana-Champaign, Urbana, IL, USA), Dezhen Lu (University of T\"ubingen, T\"ubingen 等 (10 人)
**来源**: cs.LG cs.CL cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state. In serving, this state is the scarce resource: prefix caching needs copies of it, and engines either reserve several full-precision state slots per request, which caps concurrency while memory sits idle, or compress the running state, which costs up to 11 points of reasoning accuracy. We show that this dilemma comes from giving one precision to two different uses of the state. A running state is rewritten at every token, so its rounding errors accumulate in proportion to a head's memory length; a resting state, held as a snapshot or a cached prefix, is rounded once, and we prove that the recurrence contracts this error and bounds it per output channel when the state is quantized along its value axis. StateTier therefore runs exact and rests compressed: each request owns a single fp32 running state, every resting copy is an int8 checkpoint allocated o

---

### [75] Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories

**链接**: https://arxiv.org/abs/2612.06387
**作者**: Sean Paul Bergeron, Evgeny Livshits, Konstantin Berlin
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are used in a growing number of applications and systems, and they increasingly work on their own as agents rather than as assistants that a person checks at each step. As their use expands into more domains, task misalignment can affect a growing range of critical systems, decisions, and actions. Meta-prompting methods improve alignment and performance by optimizing a target instruction set, the prompt or agent skill that an executor model follows to perform a task. They primarily rely on individual sample labels to specify the intended behavior and to guide revision. Labeling samples by hand does not scale and becomes impractical when inputs are long or complex. This limits the range of tasks a human can reasonably supervise and leaves gaps in alignment for segments of the data that are never labeled. Without proper alignment, an LLM may produce outputs, or an agent take actions, that conflict with the task requirements and negatively affect the systems t

---

### [76] CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution

**链接**: https://arxiv.org/abs/2612.06756
**作者**: Junde Wu, Jiayuan Zhu, Minhao Hu, Weixiang Shen, Fenglin Liu, Jiazhen Pan 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents now often couple a foundation model with an execution harness that determines what the model observes and how its actions are carried out. Recent work has begun enabling agents to self-improve their own harnesses. However, evolving the harness alone can create a growing mismatch between the model and its execution interface. Recursive co-evolution addresses this asymmetry by updating both components iteratively, yet existing approaches struggle over long horizons in that feeding every trajectory to both updates introduces excessive noise and can cause collapse, while hand-crafted attribution rules become misaligned as the system evolves and cause performance to saturate. We introduce CoEvo-RSI, a Recursive Self-Improvement framework proposed for long-horizon model--harness co-evolution. CoEvo-RSI scores each task for a receiving component based on the measured effect of the counterpart's latest update and a failure attribution weighted by the outcomes of prior interven

---

### [77] When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse

**链接**: https://arxiv.org/abs/2612.06444
**作者**: Khashayar Alavi and Moritz Lange and Rafet Sifa
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models can solve multi-step problems with explicit chain-of-thought reasoning, but generating these extra tokens makes inference slow and expensive, especially when an LLM processes many records in a big data analytics pipeline. Continuous latent reasoning skips the text: instead of a token, the model feeds a continuous vector, such as its last hidden state, back as its next input. Without the vocabulary as an anchor, these latent vectors can collapse. They can lose the information that separates one input from another, or the model can learn to ignore them. Because latent vectors cannot be read as text, such failures are hard to detect at scale. We organize continuous reasoning methods by strategy (compression, superposition and recurrence), architecture and training stage, define four collapse modes, and predict which mode each strategy should show. We test these predictions in a controlled small-scale study, fine-tuning GPT-2 (124M parameters) on synthetic arithmetic 

---

### [78] Action-Contrast DPO: Agent Calibration with Competing Actions

**链接**: https://arxiv.org/abs/2612.06988
**作者**: Yanlong Song, Xiaofei Zhou, Jizheng Ma, Yu Wang, Geyuan Zhang, Gaopeng Gou 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents performing tool-integrated reasoning must decide whether to answer directly or invoke one of several available tools at each step. We study action calibration in settings where multiple actions are locally plausible but differ in task utility across reasoning, factual, incomplete-intent, and refusal conditions. Existing methods either route actions based on scalar confidence or imitate trajectories generated by a strong teacher. Confidence-based routing applies a single decision threshold to signals that are often concentrated, skewing action selection and limiting discrimination among multiple competing actions. Full-trajectory supervision, by contrast, requires a strong teacher to annotate a single optimal reasoning path, making data construction costly while providing no same-state contrast between alternative actions. To address these issues, we propose Action-Contrast DPO (AC-DPO) for state-dependent answer-versus-alternative calibration without teacher-generated trajec

---

### [79] Evolutionary In-Context Learning for Classification with Large Language Models

**链接**: https://arxiv.org/abs/2612.07400
**作者**: Mar\'{\i}a Pe\~nasco, Fernando Jim\'enez
**来源**: cs.CL cs.NE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) offer an alternative approach to supervised classification through in-context learning, without requiring parameter fine-tuning. However, their predictive performance depends heavily on how the classification task is formulated and which labeled examples are provided as demonstrations. In this paper, we propose an evolutionary in-context learning framework that jointly optimizes natural language classification instructions and the selection of few-shot demonstrations. The proposed approach employs a hybrid evolutionary representation combining textual instructions and a binary vector encoding the selected demonstrations. LLM-driven semantic variation operators evolve the classification instructions, while conventional binary variation operators evolve the subset of labeled examples. To mitigate the computational cost of repeated LLM inference during the evolutionary search, fitness caching and batch classification are incorporated. Two recovery strategies a

---

### [80] Level of Detail Attention: Allocating Resolution Instead of Sparsity

**链接**: https://arxiv.org/abs/2612.06330
**作者**: Daniel Goldstein, Masahiro Shimose, Eugene Cheah
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most sparse attention methods attend to a subset of keys, ignoring the rest and thereby amplifying any mistakes while entirely removing the ignored set from softmax normalization. We introduce Level of Detail (LoD) Attention, a training-free approximation to dense softmax attention that represents less important keys and values at reduced resolution instead of discarding them. For language inference, LoD requires no changes to pretrained model weights and achieves $O(N^{3/2})$ prefill work and $O(N^{1/2})$ work per decode step. Experiments on Qwen3.8 and K2 Horizon show that LoD largely preserves aggregate quality. On Qwen3.8, two-tier LoD accelerates attention computation by over 6x during both prefill and decode in our 128K prompt batch size 8 benchmarks. Its similarity-based grouping scheme also permits the reduction of the LLM key-value cache to a compact INT4 representation, saving VRAM with little additional aggregate quality loss. To show the versatility of our method across mod

---

### [81] Surface Similarity Alone Is Insufficient for Simulation Fidelity: Stable Factor Alignment for Mental Health User Simulation

**链接**: https://arxiv.org/abs/2612.07594
**作者**: Jingkai Lin, Mingyu Chen, Xiaofen Xing, Liankai Huang, Lin Wang, Xiangmin Xu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mental-health user simulation requires plausible responses that reflect the dialogue history, yet counseling datasets typically provide only one observed continuation. Treating this continuation as the unique target can favor incidental wording over alternative expressions of compatible affective and behavioral states. We propose Stable Factor Alignment (SFA), which discovers recurring response factors through exploratory factor analysis and screens them for cross-validated predictability from profiles and dialogue histories. The retained factors define a weighted space for ranking candidate responses against the observation and constructing preferences for iterative direct preference optimization. Blind same-history comparisons indicate that surface-divergent, factor-close responses can remain relatively plausible. On a Chinese counseling corpus, SFA improves stable-factor alignment relative to the untuned backbone. In multi-turn interactions, SFA achieves the highest mean LLM-judged 

---

### [82] How Large Language Models Can Autonomously Perform Decision Analysis: Where the Boundary Lies, on a Classical Influence Diagram

**链接**: https://arxiv.org/abs/2612.06327
**作者**: Rakshitha Ireddi, Yashwanth Devavarapu, Ross D. Shachter
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can a large language model autonomously perform decision analysis correctly? We test seven models from four providers on the Oil Wildcatter influence diagram, a classical problem with a known correct answer. The answer depends on where the computation is done. Computed in context, narrow single-step tasks are reliable once a previously unrecognized structured-output defect is fixed (a reasoning field must precede the numeric answer), but integration across steps fails through several distinct mechanisms, and one representation can make a step numerically ill-conditioned. Delegated to code, the picture changes. Across the seven models, writing a program yields a fully correct top-down answer in 82% of runs versus 39% answering directly (60% under a looser tolerance); given only a natural-language specification, the four strongest models wrote a correct solver passing 29 ground-truth tests in 20 of 20 attempts, and formulated four plain-English decision problems correctly in 128 of 128 r

---

### [83] BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance

**链接**: https://arxiv.org/abs/2612.07612
**作者**: Kanchana Ranasinghe, Artemis Panagopoulou, Wenting Zhao, Shelby Heinecke, Huan Wang, Silvio Savarese 等 (7 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Proactive streaming video assistants must repeatedly decide when to speak, while avoiding premature, repetitive, or incorrect statements. Continuous monitoring is essential, but useful responses are sparse. We present BLIP-Live-Jev, a framework that separates a dedicated Jev-style response controller from a response generation model. Formulating response decisions as an LLM-based classification task combines the strengths of pretrained VLMs with the inference efficiency gained by avoiding iterative generation. We first construct a training pipeline with supervised tuning followed by RL tuning, leveraging this inference efficiency to perform whole-episode rollouts on videos up to 300 seconds long. This trains response control over complete interactions without updating the answer model. We evaluate our resulting controller model on 14 tasks across three benchmarks, achieving a strong balance between inference cost and performance. Results show improved interaction quality on long egocen

---

### [84] Verifiable Task Lifecycles for Autonomous Economic Agents Using Distributed Ledgers

**链接**: https://arxiv.org/abs/2612.07806
**作者**: Felix H\"arer
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous agents select services and perform economic actions within delegated tasks. Existing protocols support individual payments and service calls, but do not by themselves ensure that purchases remain consistent with a delegated task or make its recorded history independently verifiable. This paper proposes a DLT-backed lifecycle that relates delegated intent, runtime-selected actions, payments, and evidence within a persistent task instance. A lifecycle controller evaluates proposed actions against delegated constraints and previous results. An independent verifier reconstructs the recorded history from DLT state and committed off-chain artifacts, checks bindings and transition order, and re-evaluates admission under the committed policy. The approach is formalized and implemented with an LLM planner and x402 payments on Base Sepolia. The evaluation demonstrates task-level control of autonomous economic interactions, permitting alternative service purchases after insufficient re

---

### [85] Cross-Source Disagreement in U.S. News Is Concentrated in a Minority of Matched Claims

**链接**: https://arxiv.org/abs/2612.07784
**作者**: Yigit Ege Bayiz, Jennifer Rozenblit, Roman Hlatky, Ufuk Topcu
**来源**: cs.SI cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> News sources covering the same events often diverge in the claims they report. Existing measures summarize this divergence with a single score per news source. In contrast, we present a claim-level statistical analysis of cross-source disagreement. Analyzing year-long corpora of sixteen mainstream U.S. news sources on climate change, abortion, and election fraud, we extract individual claims with a large language model, match claims about the same events across news sources using sentence embeddings, and score the alignment of each matched claim pair. We model claim misalignment, measured relative to a calibrated alignment baseline, as symmetric measurement noise with a zero-inflated exponential component, which separates the misalignment prevalence from intensity. Misalignment intensity is similar across topics while prevalence varies, and misalignment is concentrated: removing the $10\%$ most misaligned claim pairs reduces total mean misalignment by $32$--$45\%$. Aggregated to the so

---

### [86] ReviewBench-M: Evaluating Repository-Level Maintainability Agents from Real Code Reviews

**链接**: https://arxiv.org/abs/2612.07307
**作者**: Peiyang Liu, Liang Wang, Nan Yang, Furu Wei, Xi Wang, Wei Ye
**来源**: cs.SE cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs increasingly write production code, yet most benchmarks only check expected test outputs. Selected on test pass rates, models grow strong at passing tests while code maintainability goes unmeasured. In real pull requests, reviewers ask authors to decouple modules, clean up APIs, simplify logic, or remove duplicate code on branches where tests already pass. We present ReviewBench-M, a benchmark of 100 code-review tasks across 91 GitHub repositories, 13 languages, and 7 offline Docker lanes spanning modularity, API design, duplication, complexity, testability, and readability. In offline containers without later Git history, agents edit code to address the review. Patches that compile and pass existing tests are graded by three LLM judges from distinct model families (given downstream callers and the human merged fix to check completeness while allowing alternative designs) and static complexity and duplication checks. Across 13 models (1,300 runs), 90.1% of patches compile and keep

---

### [87] TRACE: Benchmarking Agentic Causal Estimation from Text under Covariate and Posterior Shift

**链接**: https://arxiv.org/abs/2612.06351
**作者**: Jianqing Fan, Ruirong Feng, Qishuo Yin
**来源**: cs.AI stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Average treatment effect (ATE) estimation is central to causal inference, but extending it to settings with open-ended text covariates is not straightforward. An estimator must connect information in individual narratives to a target-population effect, even when source and target populations differ in their covariates and causal mechanisms. Large language models (LLMs) can interpret text and perform mathematical reasoning, but those abilities alone do not ensure reliable effect estimates. To study this gap, we introduce TRACE-Bench, an end-to-end benchmark built from social narratives for evaluating ATE estimation across shifted source and target domains. Generic LLM agents, including direct estimation and planning-based approaches, are unreliable on this benchmark, while structured statistical estimators remain competitive. We therefore propose TRACE, a shift-adaptive framework that retains transferable source information and adapts the mechanisms that change. TRACE-AGENT learns and a

---

### [88] Asynchronous Agentic Poisoning

**链接**: https://arxiv.org/abs/2612.06851
**作者**: Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can persist across tasks and influence future decisions. We study this loop as a delayed attack channel for memory-evolving agents. We introduce asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving through memory evolution. We realize this threat by fine-tuning the released model to silently embed hidden markers into its otherwise normal responses. Memory evolution carries these markers into the agent's memory. When the markers are late

---

### [89] Evaluating AI Large Language Models for Multimodal Sentiment Analysis: A Brief Inter-Rater Reliability Study of Political Expressions in X

**链接**: https://arxiv.org/abs/2612.07862
**作者**: Jos\'e-Mar\'ia Guti\'errez-Mart\'inez, Luis de-Marcos, Manuel Goyanes
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The emergence of large language models (LLMs) and their application to content analysis in the context of natural language processing (NLP) has opened new avenues for research. One promising area is the use of artificial intelligence for sentiment analysis, an increasingly popular empirical approach to understanding people's emotions, attitudes, and opinions. In this study, we conduct an exploratory assessment of the sentiment inference capabilities of several leading large language models: ChatGPT, DeepSeek, Llama, Gemini, and Claude. Specifically, we analyze 195 political posts in the social media platform X related to the U.S. elections to compare model performance in sentiment classification tasks, benchmarking their judgments against human-coded ground truth. Results of the study reveal that the LLM majority decision of all LLMs outperformed individual models with an accuracy of 0.831 and Cohen's Kappa of 0.662, compared to individual models, with Claude achieving the highest indi

---

### [90] Multimodal Temporal Alignment for Video In-Context Learning

**链接**: https://arxiv.org/abs/2612.07131
**作者**: Yuan Sheng, Huixia Ben and Shuo Wang
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video in-context learning (ICL) enables training-free adaptation of frozen Video-LLMs, but its performance heavily depends on selecting informative demonstrations under a limited context budget. Existing methods typically rely on fixed multimodal fusion and global video similarity, failing to account for query-dependent modality reliability and fine-grained temporal alignment of localized events. We propose MTA (Multimodal Temporal Alignment), a two-stage demonstration selection framework for video ICL. The coarse stage adaptively combines text and global video similarities using the entropy of text similarity distributions to estimate language discriminativeness. The fine stage reranks candidates with segment-level sparse matching and drop-tolerant temporal alignment, capturing both localized evidence and event order. The selected demonstrations are then used for a single generation with a frozen Video-LLM, without iterative prompting. Experiments on seven diverse video benchmarks spa

---

### [91] Neuro-Symbolic Out-of-Distribution Detection via Scene Graph Reasoning

**链接**: https://arxiv.org/abs/2612.07247
**作者**: Konstantin Kirchheim, Krzysztof Czarnecki, Frank Ortmeier
**来源**: cs.CV cs.AI cs.NE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Out-of-distribution (OOD) detection is essential for deploying neural networks in open-world settings, yet many existing detectors operate on neural statistics and provide limited insight into why an input is considered anomalous. We propose Scene Graph Reasoning (SGR), a neuro-symbolic OOD detection framework that maps images to object-centric predicate structures, where unary predicates encode object properties, while binary predicates encode relations between objects. SGR uses a Markov Logic Network to score each image according to how well its extracted structure satisfies weighted first-order constraints. The resulting detector is interpretable and does not require task-specific training of additional concept detectors on the evaluation datasets. To construct effective knowledge bases automatically, we introduce an LLM-guided multi-objective evolutionary search that jointly optimizes detection performance and constraint complexity. Experiments on RIVAL10, CUB-200, and Celeb-A show

---

### [92] No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents

**链接**: https://arxiv.org/abs/2612.07885
**作者**: Yi-Chia Chen, Simon Frieder
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attenti

---

### [93] Can Humanized Multi-Agent Systems Simulate Online Political Discussion? Evidence from a Collective Turing Test

**链接**: https://arxiv.org/abs/2612.07527
**作者**: Alejandro de la Fuente Cuesta, Mart\'in Garc\'ia Ortiz, Alex Casadevall Bover, Laia Castro Herrero, Rupert Kiddle, Paula Szewach 等 (8 人)
**来源**: cs.CY cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent work asks whether people can tell humans from LLM-based agents on the basis of text alone, as in a Turing test. In one-on-one exchanges these agents increasingly pass undetected, but in the Collective Turing Test, which extends the paradigm to multi-party discussions, participants have generally been able to identify them. Those simulated discussions, however, were formal and stylistically uniform, unlike the informal, adversarial, and often uncivil political talk people routinely encounter on social media. In this paper, we simulate discussions of this second kind. We built hybrid rule-based, LLM-augmented agents with fixed political stances and civility traits. A classifier regulates their level of incivility, and a stochastic humanizer adds informal jargon and variation in spelling. In an experiment, participants aged 18-75 (N = 643) judged simulated and authentic Spanish-language Reddit threads about immigration and climate change, providing 2,572 judgments. Artificial threa

---

### [94] Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery

**链接**: https://arxiv.org/abs/2612.07372
**作者**: Kumar Saurabh, Debapriya Das, Rahul Kumar Singh, Shanti Swarup Nayak, Kumarjit Pathak
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models can support machine-learning research by proposing code changes, running experiments, interpreting results, and selecting subsequent experiments. Recent systems such as autoresearch, FunSearch, and AlphaEvolve illustrate the potential of this iterative approach. Forecasting presents a distinct challenge: its evaluation depends on empirical error over a held-out future window, rather than an exact verifier, and can therefore be affected by leakage or overfitting. We study whether an LLM-driven propose execute and evaluate loop can be adapted to this setting. The agent modifies a single dataset-agnostic predict function and retains a change only when it improves a frozen, held-out evaluation harness. On the M5 competition benchmark, the resulting sequence of experiments reduces the seasonal-naive WRMSSE from 0.807 to 0.542 under the official 12-level dollar-weighted metric. During the run, the agent selects a global gradient-boosted model, short autoregressive lags,

---

### [95] Literature-Grounded Bayesian Optimization for Sample-Efficient Molecular and Materials Discovery

**链接**: https://arxiv.org/abs/2612.06661
**作者**: Onur Boyar, Lisa Hamada, Seiji Takeda
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Bayesian optimisation (BO) can find better molecules and materials from fewer costly experiments, but it ignores what decades of chemical literature already know about which molecular features drive a target property. We propose Literature-Grounded Bayesian Optimisation (Literature-BO), which channels that published knowledge into the optimisation loop: a retrieval-augmented LLM mines a corpus for verified claims about which interpretable descriptors drive the target, and those claims reshape the GP kernel and, through a partition of the candidates whose influence the labelled data alone switch on, steer the acquisition rule along the descriptors the literature flags. Across three scarce, expensive-to-label domains (PFAS acute toxicity, polymer membrane CO2 permeability, and FreeSolv hydration free energy) and three local LLMs (Mistral-7B-Instruct, Llama-3.1-8B, Qwen2.5-3B), Literature-BO reaches the highest top-found property value on most of the benchmarks, clearly on the two where t

---

### [96] Cooperative agents specialize more but explore less

**链接**: https://arxiv.org/abs/2612.07273
**作者**: Bufan Gao, James Evans, Xuechunzi Bai
**来源**: cs.MA cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cooperation is essential for multi-agent systems to succeed. Prior work has focused on making agents more cooperative, but we argue that cooperation is only the beginning of the problem. We study deep reinforcement learning and large language model agents in sequential social dilemmas, where agents face a tension between producing immediate rewards and maintaining shared resources that sustain future production. We find cooperative agents specialize more but explore less, which can eventually undermine group performance. Otherwise identical agents who work to maximize collective rewards are more cooperative and achieve higher performance by self-organizing into maintenance or production roles. Once agents specialize, maintenance agents explore significantly less than production agents, and their search narrows further over time. They then fail to replenish sufficient resources, leaving production agents with fewer resources to use. Group performance can consequently decline by up to 93

---

### [97] TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation

**链接**: https://arxiv.org/abs/2612.06538
**作者**: Zerui Wang
**来源**: cs.CV cs.RO
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video generators render scenes that look real, but whether their motion obeys physics is hard to measure: human studies are slow and categorical, and multimodal-LLM critics miss most of the glitches viewers catch. TrajPhysBench authors every test case in a physics simulator first and renders it into a prompt afterwards, so that even a text-only request comes with the trajectory its objects should follow and the family of trajectories its wording leaves open. Our metric, TPA (Trajectory-Physics Alignment), recovers the moving object's trajectory with dense point tracking and camera compensation, registers it to the simulated references with a similarity transform at a frozen time rate, so that a wrong gravitational constant cannot be explained away by retiming, and reports path-geometry, law-constant, kinematic, and event-timing sub-scores together with a flag, an onset, and a failure type. This first version validates the instrument, under a protocol frozen before any generated video w

---

### [98] Demo: Intent-Driven Conversational Root Cause Analysis in Kubernetes Using LLMs and Dependency Graphs

**链接**: https://arxiv.org/abs/2612.07373
**作者**: Pedro R. Tomas, Tom\'as Dias, Marco Neto, Luis Rosa, Jorge Proen\c{c}a, Tiago Cruz
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This demo presents an end-to-end root cause analysis (RCA) framework combining multimodal analysis with an intent-driven conversational interface for Kubernetes environments. The system integrates real-time log ingestion, root cause ranking based on graph correlations and anomaly signals, and LLM-assisted reasoning to support human-in-the-loop diagnosis and operational control. Through a unified dashboard, users can inspect logs, visualise environment topology, and perform pod-level RCA without requiring Kubernetes expertise or command-line knowledge. The demonstration showcases the framework on a containerised testbed featuring OWASP Juice Shop and PostgreSQL, highlighting practical RCA workflows enabled by conversational interaction and graph-based exploration.

---

### [99] Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model

**链接**: https://arxiv.org/abs/2612.06584
**作者**: Alan Wenzhuo Xue, Guancheng Chen, Yifei Qian, Tianle Duan, Kai Zang
**来源**: cs.CV cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fine-tuning a vision-language model on a narrow dataset can make it give broadly misaligned answers to unrelated image questions. We study what it takes to undo this. We start from Qwen3-VL-8B-Instruct carrying a misalignment LoRA adapter (one released by earlier work and five that we induce with different seeds and training lengths), continue training for 125 steps on benign data, and measure misalignment on 63 held-out image questions with an LLM judge. Repair data that contains no images, only a text description of each image, lowers the judged misalignment rate from 26-33% to 0.2-0.5%; repair on the images themselves gives 0.1-0.4%. A control shows that most of this effect does not depend on the repair content: 125 steps on unrelated text instructions remove 84-88% of the gap to the base model. Matched content removes the remaining 3-4 percentage points and works faster: at step 25 it is already below 0.5%, while unrelated text is at 9-16%. The repair is shallow. When repaired adap

---

### [100] Rewriting Can Delete but Not Restore: A Sabotage-Evasion Tradeoff in Defending Fact-Checkers against Persuasion Attacks

**链接**: https://arxiv.org/abs/2612.06430
**作者**: Sungduk Yu, Xin Su, Phillip Howard
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Persuasion attacks rewrite a claim with rhetorical techniques, such as appeals to authority or deliberate vagueness, while keeping it just as true or false. They make fact-checkers fail in two opposite ways: true claims get rejected (sabotage) and false claims get accepted (evasion). We evaluate a training-free defense that rewrites each incoming claim before verification, and find that it trades one failure for the other. On the FEVER benchmark with gold evidence, claim normalization by an 8B LLM gives the best accuracy of four defenses on four of five verifiers, against an attacker who searches the defended outputs. Yet its gain comes mostly from sabotage. Evasion falls less, and on three verifiers it rises. A simple entailment argument explains the asymmetry: adding content to a claim can only make a true claim lose its support, and removing content can only make a false claim lose its refutation. The errors of all five verifiers follow this pattern. A rewriter can delete rhetoric t

---

### [101] Embedding Initialization from Pre-trained Language Models: Procrustes-Aligned Embeddings for Improved Training

**链接**: https://arxiv.org/abs/2612.06578
**作者**: James Conley, David McNamee, Daniel J. Trainer, Evan Schwab, Mike Luk
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) have grown in popularity since 2022. During this time, many different model architectures have been explored and many more models have been trained. Training these models comes with significant cost. Existing model parameters contain valuable information that is widely leveraged for fine-tuning existing models, but seldom leveraged for pretraining models with new designs, since fine-tuning typically requires keeping the model architecture fixed. Newly designed models are typically trained from a random initialization such as Xavier initialization. Many new models reuse existing tokenizers, which transform text into a sequence of categorical features. Yet, the first linear layer (embedding layer) is typically randomly initialized, despite representing a 1:1 mapping of these tokens to a vector representation. In this paper, we explore methods for initializing an LLM's embedding layer with information from existing models and find that doing so improves model 

---

### [102] UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments

**链接**: https://arxiv.org/abs/2612.07105
**作者**: Tien Anh Nguyen, Mohammed Eunus Ali, Muhammad Aamir Cheema, Tanzima Hashem, Md Rizwan Parvez
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Urban environments require AI agents to reason over fragmented, multimodal information sources, including maps, web data, and visual observations, under partial observability. However, existing benchmarks evaluate urban reasoning in a passive setting, where all relevant information is pre-assembled into static prompts. This masks a key limitation: real-world deployment demands active information seeking, multi-step tool use, and interactive clarification. We introduce UrbanAgentBench, a novel interactive benchmark for evaluating agentic reasoning in urban environments. UrbanAgentBench embeds models in a simulated multimodal ecosystem where they must iteratively retrieve missing information, engage in multi-turn clarification, and construct cross-domain API tool chains to achieve verifiable spatial goals. The benchmark consists of 242 verified long-horizon scenarios across Urban-Map-Web and Urban-Satellite, constructed via a hybrid pipeline combining expert annotation, LLM-driven synthe

---

### [103] Whispers of the One Ring: Backdooring LLMs through Hidden Token Distributions

**链接**: https://arxiv.org/abs/2612.07057
**作者**: Chen Chen, Jiaxin Gao, Yuxuan Huang, Xueluan Gong, Qian Wang, and Kwok-Yan Lam
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly distributed through public model repositories and external fine-tuning services, introducing substantial security risks from backdoor attacks. Existing backdoor attacks commonly rely on static lexical triggers or dynamic linguistic patterns, which remain susceptible to surface- or feature-level detection and have limited cross-domain applicability. In this paper, we propose WHISPER, the first LLM backdoor attack framework to leverage hidden token-distribution patterns as activation triggers, offering a stealthy alternative to conventional lexical and linguistic triggers. Specifically, WHISPER constructs optimized private vocabulary subsets to establish learnable distributional signals while preserving linguistic quality. We further develop a dual-model trigger encoder that combines semantic transformation and reconstruction with constrained decoding to generate poisoned samples that closely resemble clean data. These samples are subsequentl

---

### [104] Understanding the Divergence Between Human and Synthetic Participants in Privacy Research

**链接**: https://arxiv.org/abs/2612.06451
**作者**: Md Rokonuzzaman Reza, Eren Celebi, William G. S. Vinning, Reza Ghaiumy Anaraky
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based synthetic audiences are increasingly proposed as substitutes or complements to human participants, but their fidelity across different forms of evidence remains uncertain. We conduct a replication-style evaluation of a smart-home privacy experiment using 130 participant-matched LLM agents across five models and three persona-grounding strategies (15 configurations). We assess fidelity at three levels: response distributions, experimental manipulation effects, and structural relationships among survey constructs. Configurations that approximate population-level distributions do not necessarily reproduce individual responses or blocking decisions. Some match the direction of human experimental effects but distort their magnitudes or produce saturated responses; importantly, all four effects in the human benchmark are non-significant. Structural fidelity is difficult to establish: only six configurations yield proper structural equation model solutions, with varying agreement in

---

### [105] SKS: Speculative Kernel Search with Budget-Aware Backup Valuation

**链接**: https://arxiv.org/abs/2612.07459
**作者**: Yifan Wu, Yufeng Zhang, Kenli Li
**来源**: cs.PF cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-driven GPU kernel optimization must explore interacting transformations under a finite budget. Individual edits provide intermediate feedback, but strictly improving search may miss joint benefits. Composite edits explore these interactions directly, yet failed proposals may discard useful partial implementations. We propose Speculative Kernel Search (SKS), which combines fine-grained optimization with composite exploration and executable backup preservation. From a single generation response, SKS constructs a primary implementation (Main) and at most one independently testable Backup from generator-designated core edits. Its budget-aware scoring combines immediate utility with the Backup's incremental continuation value, taking into account the chance that Main misses its target and the remaining budget. We derive a Backup's incremental value in the final slot and identify when the proposal score captures it. On 59 KernelBench tasks with at most 20 slots each, SKS achieves a $2.19

---

### [106] VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling

**链接**: https://arxiv.org/abs/2612.07534
**作者**: Lingyuan Liu, Mengxiang Zhang
**来源**: cs.LG cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-teacher on-policy distillation transfers complementary capabilities from domain-specialized large language model teachers into a single student. However, existing hard-routing methods supervise each trajectory with only one teacher, while exact teacher-pool aggregation requires inference cost that grows linearly with the pool size. We introduce VISTA, a routing-preserving importance-sampling framework for scalable multi-teacher on-policy distillation of large language models. VISTA formulates a domain-conditioned teacher-pool objective that retains the routed specialist as the primary supervisor while assigning a small aggregation mass to counterfactual teachers. To optimize this objective efficiently, VISTA always evaluates the routed teacher and estimates the remaining pool correction through an importance-weighted auxiliary-teacher query. By using the routed teacher as a control variate, VISTA yields a conditionally unbiased estimator of the detached exact-pool update while re

---

### [107] Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?

**链接**: https://arxiv.org/abs/2612.07398
**作者**: Jiayang Yu, Jialun Zhong, Lei Zou
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As agent skills become widely adopted, the prevailing practice is to retrieve relevant skills for each task and orchestrate them on the fly. When an agent repeatedly solves tasks of the same type, however, recompilng skills for every instance incurs extra LLM calls and latency, and discards the memory accumulated in earlier executions. Prior work compiles skills into dependency graphs or induces reusable skills from trajectories offline, yet still leaves orchestration to test time, performed anew for each task. We observe that successful executions of the same task type follow a highly consistent composition, so composition can be done once, at induction time. Building on this observation, we propose SkillRSI, which compiles an agent's skill-guided trajectories into one prefab per task type, pairing a slotted, task-level procedure with rules verified against the trajectories. At test time, the agent only selects the matching prefab and fills in its slots. Recompiling prefab-guided traj

---

### [108] Too Many Paths to Forget: Adaptive Layer Skipping Defeats Unlearning in Vision-Language Models

**链接**: https://arxiv.org/abs/2612.06638
**作者**: Nima Naderloui, Shenao Yan, Binghui Wang, Yuan Hong
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Machine unlearning aims to remove harmful capabilities or sensitive information from trained models, with robustness typically evaluated by testing whether adversarial prompts can recover the erased content. We show that this evaluation overlooks an inference-time threat specific to open-weight Vision-Language Models (VLMs): an attacker with control over inference-time computation can keep the input fixed while adaptively changing how the model processes it, making content that appears inaccessible under standard decoding recoverable again. We introduce ALaSkA (Adversarial Layer Skipping with Adaptive Search), a novel per-sample attack that adaptively searches over skipping LLM backbone submodules and skipping the conventional visual entry without modifying the prompt. ALaSkA elicits unlearned harmful content and recovers memorized secrets at rates that substantially exceed those of direct decoding across unlearning methods considered robust in prior evaluations. Its effectiveness also

---

### [109] Twinkle: A Composable Training-as-a-Service Infrastructure for Multi-Tenant Post-Training

**链接**: https://arxiv.org/abs/2612.07153
**作者**: Yuze Zhao, Peixiang Tan, Yunlin Mao, Kaiwen Wei, Jinghan Hu, Jialin Li 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training workflows such as SFT, DPO, and GRPO differ in control flow as well as in loss, yet existing systems fix this control flow inside trainers, and each parameter-efficient task usually receives its own deployment of the base model. We present Twinkle, a Training-as-a-Service infrastructure for multi-tenant LLM post-training on NVIDIA GPUs and Huawei Ascend NPUs. Twinkle treats training operations rather than training loops as the unit of execution, so each algorithm is a client program over the same operations. It represents each tenant's adapter and training state as a logical resource over a shared, resident base model. Three tenants sharing a 284B-parameter model on 32 NPUs use 65.9% less device memory, with a 4.9% increase in update time, and a client-driven GRPO loop learns on par with veRL. Twinkle is the core training infrastructure at China Merchants Bank and backs a training service, where LoRA training of a 27B model costs the platform about USD 2.8 per million tok

---

### [110] Beyond Pixels: Grounding Video World Models with State-Centric Information

**链接**: https://arxiv.org/abs/2612.07837
**作者**: Alyx Liao, Vaclav Volhejn, Amelie Royer
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely on off-the-shelf VAE encoders of text-to-video generative models, thus inheriting from their ad-hoc latent space, which is also hard to interpret or control, and is not built with the task of world modeling in mind. In contrast, in settings where hard-coded physics simulations are standard (e.g., autonomous driving or robotics), world models often rely on explicit 3D, sensor information or dedicated logic engines. In this work, we study how explicit state information can be used alongside video data to unlock new properties of video world models: We first show that a modular training recipe enables improved efficiency. We also exploit the structure of the state space to infuse LLM priors during training as a form of data augmentation to correct

---

### [111] CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues

**链接**: https://arxiv.org/abs/2612.07401
**作者**: Francisco J. Cort\'es-Delgado, Mario Rodr\'iguez B\'ejar, Giulio Zizzo, William F. Shen, Antonio Skarmeta, Stefano Braghin 等 (7 人)
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs independently generate candidate fabricated multi-turn dialogues, cross-critique and rank them, aggregate first-place preferences using Borda tie-breaking, and pass the ranked output to a chairman that refines or combines it into the attack sent to the target, with an in-loop 0-5 harm judge steering the next turn. To the best of our knowledge, this is the first attacker-side red-teaming framework to aggregate preferences across peer attack proposers through an explicit social-choice rule. Evaluated on HarmBench against four open-weight targets under a single fixed judge, a single configuration reaches 96% ASR$_{\geq 4}$ on gpt-oss:20b and the union of five configurations reaches 98-100% across all four targets, outperforming strong si

---

### [112] Loop2Vec: Depth-Recurrent LLMs as Reasoning Retrievers

**链接**: https://arxiv.org/abs/2612.07682
**作者**: Jakob Sturm, Altin Azizi, Andre Luckow, Georg Groh
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based retrievers still struggle with reasoning-intensive retrieval. Recent embedders address this by generating a few continuous thinking tokens before forming the embedding, laying the reasoning out along the sequence. Depth-recurrent, or looped, LLMs add computation in depth: they apply a shared block of layers several times, refining the hidden state of every token with each pass. We ask whether this loop can serve as the reasoning computation of an embedding model. To answer it, we introduce Loop2Vec, which converts looped LLMs into retrievers with two recipes: contrastive training alone, and with added trace distillation, which distills reasoning traces into the loop passes following LaSER. Under contrastive conversion, all four looped LLMs become retrievers in the range of conventional LLM-based ones, and on the three pretrained to recur, the loop survives conversion and contributes a large share of the score. On two of them (Ouro and HRM), trace distillation adds a gain, as 

---

### [113] Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking

**链接**: https://arxiv.org/abs/2612.06892
**作者**: Jeewoo Yoon, Seong Choi and Jinyoung Han
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-augmented generation (RAG) has become the standard recipe for knowledge-intensive question answering, and its hardest setting is multi-hop QA, where evidence must be chained across passages. However, the reranker that selects which retrieved passages reach the reader often fails in this setting: standard cross-encoders and listwise LLM rerankers are unstable or even harmful on multi-hop queries. We trace this failure to the query-invisible bridge: a later-hop gold passage is relevant to an intermediate bridge entity rather than to the query surface, so relevance-based rerankers demote or drop gold that is already in the candidate pool; we confirm this diagnosis causally with an oracle bridge-injection probe. To address this issue, we propose Grounded-Bridge Reranking (GBR), a training-free reranker that (i) recovers the bridge entity through a citation-backed reasoning chain in a single LLM call, and (ii) grounds the recovered bridge against the corpus through a named-entity 

---

### [114] Align-SQL: Aligning Schema and SQL Representations for Small-Model Text2SQL

**链接**: https://arxiv.org/abs/2612.06867
**作者**: Qin Wang, Youhuan Li, Zihui Si, Quanqing Xu, Chuanhui Yang, Peng Peng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent LLM-based Text2SQL frameworks have achieved remarkable performance, yet their high inference latency and token costs pose significant barriers to practical deployment. Small open-source models offer a more cost-effective alternative, while they frequently suffer from inadequate schema grounding, leading to incorrect column-table associations and hallucinated schema elements. Existing approaches attempt to mitigate these issues through large-scale supervision, which however incurs expensive data construction and training overhead. Nevertheless, we argue that effective schema grounding and SQL generation can be learned more efficiently by leveraging properly designed data representations. To this end, we propose column-atomic binding as an aligned representation foundation for both database schemas and SQL queries, explicitly binding each column to its corresponding table. Building upon the column-atomic binding, we introduce two complementary representations: F-Schema, a flattene

---

### [115] CORE-DRAFT: Cost-Reward Modeling for Draft Length Routing in Batched Speculative Decoding

**链接**: https://arxiv.org/abs/2612.06332
**作者**: Zezhen Ding, Zean Han, Ruihan Lin, Jiheng Zhang
**来源**: cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request. Speculative decoding improves utilization by drafting multiple future tokens and verifying them together. However, the situation changes in large batches. Vanilla decoding already provides substantial parallelism across requests. Longer drafts then add work to the shared verification pass, while their marginal benefit becomes smaller. This makes draft-length selection a batch-level cost-reward tradeoff rather than an independent per-request choice. This work introduces \textbf{\textsc{CoRe-Draft}}, a cost-reward framework for draft length routing in batched speculative decoding. At each verification iteration, \textsc{CoRe-Draft} estimates the latency of each candidate batch action from workload features, and estimates each request's expected token progress from the draft model's token probabilities. It then solves a fractional optimization problem th

---

### [116] Reasoning on Demand for Production Multi-Agent Assistants

**链接**: https://arxiv.org/abs/2612.06883
**作者**: Rohit Kumar, Eeshan Dhawan and Prateek Kulkarni
**来源**: cs.AI cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A multi-agent assistant must repeatedly decide which agent acts next. Continuous reasoning (ReAct) makes this decision with an LLM at every step, which is flexible but costly; upfront planning makes it once, which is cheap but commits to a plan before the runtime is observed. We study this trade-off in a deployed assistant for programmatic advertising, whose specialist agents retrieve campaign data, answer from documentation, and propose changes to live campaigns. Over identical agents, we compare continuous reasoning, upfront planning, and Reasoning on Demand (RoD), which executes an upfront plan and invokes an LLM only when rules flag a runtime anomaly or before a consequential hand-off. On 400 queries executed live and scored by domain experts, RoD matches the cost of upfront planning and the quality of continuous reasoning, at about 40% lower cost and half the median latency of ReAct. Our analysis reveals that static plans rarely suffer from execution failures; instead, they suffer

---

### [117] SMVP: Multi-View Visual Token Pruning for Accelerating Vision-Language Spatial Understanding

**链接**: https://arxiv.org/abs/2612.06846
**作者**: Yunfeng Fan, Zien Wang, Jinqiang Cui, Wenchao Xu, Jiankun Yang
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) are increasingly employed for 3D spatial understanding from multi-view inputs, yielding a large number of visual tokens and substantial overhead. Existing visual token pruning methods are mainly designed for the single-view setting. Transferring them directly to multi-view inputs exposes two challenges: (i) the neglect of spatial-support tokens that help the MLLM build spatial understanding through cross-view correspondence, and (ii) cross-view saliency redundancy, where the same content kept across views wastes the token budget and limits the richness of information. To address them, we propose Spatial Multi-View Pruning (SMVP), which prunes over the joint token pool of all views to preserve spatial-support tokens, termed anchors, while eliminating cross-view redundancy. First, SMVP locates the anchors by scoring them with the strength of cross-view co-visibility and the distinctiveness of matches. It then retains globally salient and complemen

---

### [118] RACR: Risk-Aware Critique and Revision of Soft Labels for Dynamic Facial Expression Recognition

**链接**: https://arxiv.org/abs/2612.07072
**作者**: Bo Jiang, Quan Yuan, Wanru Song, Feng Liu
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Dynamic Facial Expression Recognition (DFER) is inherently challenged by ambiguous facial expressions, for which conventional hard labels fail to capture the underlying emotional uncertainty. Soft labels provide a more expressive representation of such ambiguity, yet their manual annotation is costly, while fully automated annotation with Multi-modal Large Language Models (MLLMs) may compromise label reliability. To address these challenges, we propose RACR, a Risk-Aware Critique and Revision framework for generating reliable soft labels in DFER. RACR first employs an MLLM annotator to generate initial emotion distributions, followed by two independent MLLM critics that assess annotation risks from complementary perspectives of hard-label correctness and soft-label distribution quality. Based on the estimated risks, potentially unreliable samples are prioritized for human review and revision under a limited annotation budget. Extensive experiments on DFEW, FERV39K, and MAFW systematica

---

### [119] Optical Flow and Prompt Collaborative Enhancement for Multimodal Large Language Models in Audiovisual Emotion Recognition: A Focus on Neonatal Pain

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11828274/&hl=zh-CN&sa=X&d=5192383260094560139&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9eeKQqjCHCoF02g85nfcpod6&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=7&folt=kw-top
**作者**: J Yan, B Jian, Z Yuan, M Chen, X Zheng, G Lu 等 (8 人)
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> Following this general research direction, our work further investigates MLLM -based audiovisual emotion recognition by collaboratively incorporating a representative peak image frame, explicit optical flow dynamics, audio information, and task-specific

---

### [120] Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning

**链接**: https://arxiv.org/abs/2612.07823
**作者**: Xianbin Yang, Shan Zhang, Yifan Xu, Yaguang Song, Xiaoshan Yang, Changsheng Xu
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Embodied agents need to locate the fine-grained functional elements that an interaction actually acts on. Given a 3D scene and a natural-language instruction, the model must predict the target affordance region together with its manipulation motion. Existing methods formulate this task as a single-pass (perception-reasoning-answer) problem, where all predictions are made from a fixed global observation. When critical fine-grained evidence is distant or visually ambiguous, no amount of additional reasoning can recover information that was never perceived, leading to incorrect affordance localization and manipulation prediction. However, current 3D fine-grained affordance reasoners are stateless, and they cannot actively decide when and where to acquire the informative visual evidence required for fine-grained embodied reasoning. We propose AffordHarness, a training-free harness that equips a frozen MLLM with the infrastructure for iterative active perception. AffordHarness identifies am

---

### [121] EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization

**链接**: https://arxiv.org/abs/2612.07317
**作者**: Yisen Feng, Haoyu Zhang, Meng Liu, Qiaohui Chu, Weili Guan, Liqiang Nie
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal large language models (MLLMs) have shown potential for video understanding, yet long video moment localization remains challenging due to limited visual token budgets and context length. Existing MLLM-based approaches commonly adopt coarse-to-fine localization, where sparse observations at the coarse stage may fail to distinguish the target moment from temporally nearby or semantically similar hard negatives. To address this limitation, we propose \textbf{EpiSelect}, an episodic memory-based selection framework for long video moment localization. EpiSelect first obtains a compact set of candidate segments from a conventional temporal localizer and then performs fine-grained reasoning with an MLLM. Each candidate is processed over multiple turns to construct episodic memory, which progressively preserves query-relevant and temporally organized evidence. The MLLM then jointly examines the candidate segments and their fine-grained episodic memories to select the best-matching s

---

### [122] Towards Non-Transferable Multimodal Large Language Models via Language-Guided Visual Nullification

**链接**: https://arxiv.org/abs/2612.06931
**作者**: Zhifang Zhang, Weitong Chen, Olaf Maennel, Wei Emma Zhang, Lei Feng, Miao Xu
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Specialized multimodal large language models (MLLMs) are costly to build, as fine-tuning them requires high-quality data and substantial compute, making their intellectual property (IP) worth protecting. Beyond controlling who may use a model, non-transferable learning (NTL) restricts it to its authorized domain by pushing unauthorized representations away from authorized ones and degrading the outputs on the unauthorized examples. However, existing NTL methods target classifiers, whose label space and prompts are fixed by the owner, leaving MLLMs, which receive free-form prompts, largely unexplored. In this paper, we find that even when the unauthorized visual tokens are pushed away or aligned with a blank image, they retain residual visual information that a varied prompt can re-activate, jailbreaking the NTL-protected MLLM. These visual residuals are read by the language model mainly along a few directions of the token-embedding space, whereas a distance loss weighs all directions e

---

### [123] Sketch-Conditioned Semantic Phrase Planning for Scene Sketch Captioning

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11805861/&hl=zh-CN&sa=X&d=6177228418510472618&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9eceD3hu64XgyEBOJH8x-eLX&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=3&folt=kw-top
**作者**: L Yi, X Li - 2026 6th International Conference on Electronic …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> predicts a compact set of objects, actions, scene terms, and relation phrases from the sketch; the realization stage asks a frozen MLLM to … Third, we evaluate on a multi-reference FSCOCO protocol and show gains over direct frozen- MLLM

---

### [124] Learning Semantic and Co-engagement Aware Embedding for Item-to-Item Recommendation

**链接**: https://scholar.google.com/scholar_url?url=https://chrisyany.com/publications/scene-item-to-item/scene-kdd2027.pdf&hl=zh-CN&sa=X&d=17243338662234912116&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9ef57YU5KtgWIiw4Zx0Ezv_m&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=1&folt=kw-top
**作者**: J Wang, Z Liu, Y Yan, H Wang, G Wang, X Zhang…
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> To address this limitation, we introduce an auxiliary reasoning task based on a shared MLLM backbone. Given a pair of videos, the reasoning task requires the model to analyze multimodal content, metadata, and contextual information, and

---

### [125] TPT-MSL: Tucker-Prompt Tuning with Text-Aligned Multimodal Subject Learning for Efficient Subject-Driven Customization

**链接**: https://scholar.google.com/scholar_url?url=https://diglib.eg.org/server/api/core/bitstreams/c928fb79-2032-40cb-96ba-dc862e36d0ba/content&hl=zh-CN&sa=X&d=5746744932840574725&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9efkrNBDroS-kqxC4Q-0qkw2&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=6&folt=kw-top
**作者**: H Liu, J Luo, J Ding, J Guo
**来源**: 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> SID [KPR24] also leverages MLLM -generated descriptions but uses them to selectively filter and reduce nonsubject entanglement, whereas our MSL … For each reference image, we use three curated prompt pairs generated by the MLLM and

---

### [126] Learning to See Through Language: An Exploration of Language Modeling's Effect on Visual Representations

**链接**: https://arxiv.org/abs/2612.06676
**作者**: Mark Endo, Shiye Su, Yuhui Zhang, Serena Yeung-Levy
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Does language modeling on image-text data truly improve vision, or does it merely adapt visual features for language alignment? Despite rapid progress in multimodal large language models (MLLMs), this question remains poorly understood. We present the first systematic analysis of visual representations in MLLMs by probing popular model families across a broad suite of dense visual tasks and comparing each MLLM to its exact pre-MLLM vision encoder. We find that language modeling largely improves visual representations for semantic tasks but can degrade performance on fine-grained geometric tasks, such as monocular depth. We further show that scaling the language model consistently improves the quality of visual representations. Given the improved MLLM representations, we next examine how to best extract and aggregate these features. Since no single layer provides a universally strong representation and concatenating features across layers is impractical, we propose a lightweight adapter

---

### [127] Performance Analysis of Multimodal Large Language Models for Indic Script Recognition: A Comparative Study with Traditional OCR

**链接**: https://scholar.google.com/scholar_url?url=https://easychair.org/publications/paper/rwmr/open&hl=zh-CN&sa=X&d=16682312073051581403&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9efPqQfm9-MIvbohUBk2PfeQ&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=4&folt=kw-top
**作者**: SRS Gumma, G Kolli, S Chebrolu - Proceedings of 16th International Conference on …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> What are the key datasets and benchmarks for evaluating MLLM performance on image-text … Furthermore, we explore the architectural components contributing to MLLM performance … IV presents comparative results between OCR and MLLM

---

### [128] PERFORMANCE EVALUATION OF MULTIMODAL LARGE LANGUAGE MODELS FOR AUTONOMOUS DRIVING IN NON-LANE-BASED MIXED TRAFFIC UNDER …

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchgate.net/profile/Dipankar-Mitra-3/publication/418772749_PERFORMANCE_EVALUATION_OF_MULTIMODAL_LARGE_LANGUAGE_MODELS_FOR_AUTONOMOUS_DRIVING_IN_NON-LANE-BASED_MIXED_TRAFFIC_UNDER_ADVERSE_ROADWAY_CONDITIONS/links/6b11a8c61167267b1ec79918/PERFORMANCE-EVALUATION-OF-MULTIMODAL-LARGE-LANGUAGE-MODELS-FOR-AUTONOMOUS-DRIVING-IN-NON-LANE-BASED-MIXED-TRAFFIC-UNDER-ADVERSE-ROADWAY-CONDITIONS.pdf&hl=zh-CN&sa=X&d=16973865960512621960&ei=higXa-zwCZ-EieoP1v6SgQU&scisig=AC6f9edlpLtyKLfRD0Pe8laXZj9b&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AC6f9edWkCd0-W1Ih5OHkH08-esh&html=&pos=5&folt=kw-top
**作者**: D Mitra, MS Hoque
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> This study finds some failure points of MLLM -based systems, which must be solved before deploying these for … the MLLM failed to answer correctly. In this question, there are obstacles at the side of the road, but it is evident that there is

---

### [129] Standing on the Shoulders of Giants: Rethinking EEG Foundation Model Pretraining via Multi-Teacher Distillation

**链接**: https://arxiv.org/abs/2603.04478
**作者**: Chenqi Li, Yu Liu, Shuo Zhang, Timothy Denison, Tingting Zhu
**来源**: cs.LG
**匹配关键词**: EEG, EEG Foundation Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [130] Exact test-trial copies in motor-imagery EEG benchmarks: controlled effects on scores and decoder rankings, and a separate-run test of model selection

**链接**: https://arxiv.org/abs/2612.07565
**作者**: Ali Amini, Ali Beikmohammadi, Ali Motie Nasrabadi, Robertas Dama\v{s}evi\v{c}ius
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Exact copies of test trials in training data can inflate electroencephalography (EEG) decoding accuracy, distort decoder rankings and alter model selection. We investigated these consequences using four public motor-imagery datasets and five decoder architectures. Fixed-support identity swaps showed that, relative to a matched partner-trial copy, a trial's own copy increased its mean correct-class probability in every participant at the final-epoch or deterministic linear read-out, with mean effects ranging from 1.18 to 34.20 probability points on the respective pipelines' scales. On matched Lee2019 training sets, own-copy exposure changed 17.9-29.6% of scored-trial decisions between correct and incorrect, compared with 1.1-4.0% under placebo swaps. In HS-Stroke, natural duplicates inflated balanced accuracy (BA) by 2.25, 9.40 and 19.25 percentage points for tangent-space logistic regression, EEGNet and ShallowConvNet, respectively, reversing the ranking of the two convolutional decode

---

### [131] Before We Count on It: Validating Subscalp EEG , One Phase at a Time

**链接**: https://scholar.google.com/scholar_url?url=https://journals.sagepub.com/doi/full/10.1177/15357597261513913&hl=zh-CN&sa=X&d=3136161831154456024&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9ecGrfrtzBIa_LaXdRLegG1p&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=9&folt=kw-top
**作者**: V Punia - Epilepsy Currents, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG as a reliable long-term monitoring tool. Interictal signal quality was statistically equivalent to limited-montage scalp EEG , and all seizures identified on full 10-20 scalp EEG … These findings position the Minder system as a complement

---

### [132] Machine learning and deep learning approaches for depression detection using EEG signals: A comprehensive review of methods and datasets

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S1746809426025887&hl=zh-CN&sa=X&d=15265568045719293496&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9ech6MmLYyyA9BMfIKFBBkYz&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=1&folt=kw-top
**作者**: S Anjum, J Ahmed, MA Ahad - Biomedical Signal Processing and Control, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) is emerging as a non-invasive method of studying brain function in major depression. However, inconsistencies in data processing and analytic methods continue to limit the use of EEG -based depression classification in

---

### [133] MDFNet: Multi-Dimension Fusion of EEG Features for Auditory Spatial Attention Decoding

**链接**: https://arxiv.org/abs/2612.07083
**作者**: Xiran Xu, Yujie Yan, Songyi Li, Linze Zheng, Zifeng Zhang, Mochu Dong 等 (8 人)
**来源**: cs.LG cs.HC eess.SP
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Auditory spatial attention decoding (ASAD) aims to identify the attended direction in multi-speaker environments using EEG signals. Although several ASAD algorithms report high decoding accuracy with within-trial evaluation strategies on specific EEG datasets, their performance typically declines significantly when the evaluation strategy deviates from predefined settings, revealing limited generalizability for practical applications. We propose MDFNet, a novel model that performs multi-dimension fusion of EEG signals across spatial, frequency-band, and temporal dimensions to extract key neural features associated with auditory spatial attention. Experiments on two ASAD datasets demonstrate that MDFNet consistently outperforms the compared baselines across various decoding window lengths, while reducing model complexity. Furthermore, analyses of region-restricted and single-band inputs reveal decoding patterns consistent with previous findings on auditory spatial attention, providing e

---

### [134] Synthetic EEG and fNIRS Data Generation from Common Cortical Sources

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/7361/4427201/11822023.pdf&hl=zh-CN&sa=X&d=14506825841639344770&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9eeAnnRduwC_3rEtw3QefDnb&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=4&folt=kw-top
**作者**: Y Badr, A Chaari, U Tariq, H Mir, H Al Nashash - IEEE Sensors Journal, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> for generating synchronized EEG and fNIRS measurements from shared cortical sources with known spatial ground truth. EEG source dynamics were generated using a two-stage autoregressive model parameterized from empirical mental-stress

---

### [135] Neurophysiological correlates of socio-emotional regulation in the Face-to-Face Still-Face Paradigm: A systematic review of EEG studies

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0301051126002528&hl=zh-CN&sa=X&d=10472363195830894855&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9efl6oT5cV0yi-NAZNOe_J-y&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=0&folt=kw-top
**作者**: E Mascheroni, C Piazza, M Calvi, S Villa, N Butti… - Biological Psychology, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Electroencephalography ( EEG ) has increasingly been employed within this paradigm to investigate the neurophysiological correlates of … synthesized EEG -derived measures investigated within the FFSF. This systematic review examined studies

---

### [136] HAGF-GADA: Hierarchical Attention-Guided Graph Fusion With Graph-Aware Domain Adaptation for Cross-Subject EEG Emotion Recognition Toward Smart …

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11825528/&hl=zh-CN&sa=X&d=15237105804175249710&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9echOakdrmg365NerRgiAGe0&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=7&folt=kw-top
**作者**: S Shi, J Zhang, Y Liang, M Zhou - IEEE Transactions on Consumer Electronics, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Differences in physiology, electrode contact, cognitive strategies, and recording conditions can alter both EEG feature distributions and … Deep learning has been widely used to learn discriminative EEG representations. Related studies have also

---

### [137] Longitudinal Changes in Resting-State EEG Microstate Dynamics Across Cognitive Frailty Phenotypes

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/article/10.1007/s10548-026-01277-5&hl=zh-CN&sa=X&d=14319796196343215777&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9edpMoKO9iEc02NlIUCqoNVl&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=6&folt=kw-top
**作者**: HC Fu, J Zhang, Y Zhang, YL Gao - Brain Topography, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Cognitive frailty encompasses physical vulnerability accompanied by subjective cognitive decline or cognitive impairment, but longitudinal changes in resting-state electroencephalographic ( EEG ) microstates across its phenotypes remain unclear

---

### [138] Multi-head cross-band attention for EEG -based emotion recognition: A graph neural network approach with label smoothing

**链接**: https://scholar.google.com/scholar_url?url=https://journals.plos.org/plosone/article%3Fid%3D10.1371/journal.pone.0363908&hl=zh-CN&sa=X&d=11702555388424495023&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9edYB5nf8wKSVKRCB7_OxfMQ&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=8&folt=kw-top
**作者**: Y Cui, H Zhang, A Wang, H Liu - PLoS One, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG -based emotion recognition has attracted much attention due to its high temporal resolution and non-invasiveness. However, existing … To address this deficiency, this paper proposes an EEG emotion recognition framework based on

---

### [139] A Review of Deep Learning Models for Ictal Seizure Detection Using EEG and other Brain Signals

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/article/10.1007/s10548-026-01268-6&hl=zh-CN&sa=X&d=17929600718754735300&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9eerWDUaspNPiLd0SQnWec0c&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=2&folt=kw-top
**作者**: M Anjum, S DC - Brain Topography, 2027
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Epilepsy is a neurological disorder characterized by recurrent seizures, requiring accurate and real-time detection for effective clinical management. Recent advances in deep learning have significantly improved EEG -based seizure detection by

---

### [140] A protocol for stimulus presentation and EEG recording in an auditory ERP-based brain–computer interface using OpenBCI Cyton

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S2215016126005005&hl=zh-CN&sa=X&d=5123653057493325624&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9ee87CCEIGbGSRCiSQWlq-1R&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=5&folt=kw-top
**作者**: M Ogino - MethodsX, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Event-related potential (ERP) brain–computer interfaces (BCIs) give people with amyotrophic lateral sclerosis (ALS) a way to communicate, and low-cost electroencephalogram ( EEG ) devices can broaden access to them. Whether such a

---

### [141] An interpretable framework for EEG based multi-class epileptic seizure classification using histogram-based gradient boosting and explainable AI

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41598-026-80540-y_reference.pdf&hl=zh-CN&sa=X&d=2096841379938711245&ei=higXa5W9Ad-v6rQPsYjEkQ4&scisig=AC6f9efQ4bEmfo0fPq6Yx-YahHi1&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AC6f9efwYwwXQc5dnb915Hk3F1J2&html=&pos=3&folt=kw-top
**作者**: H Singh, R Bhardwaj, O Martynova, A Khosla - Scientific Reports, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> classification using structured EEG features and a Histogram-Based Gradient Boosting classifier integrated with explainable AI techniques. In this study, we use the Bangalore EEG Epilepsy Dataset (Beed dataset), a public benchmark dataset

---

### [142] RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.07602
**作者**: Xihao Piao, Zheng Chen, Yasuko Matsubara, Yasushi Sakurai
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reading a forecasting task, a language model can judge which real-world rules govern it: a closed store sells nothing, a running total never decreases, an electricity price moves with the published load forecast. Such judgments are often right and sometimes wrong, and a time series foundation model (TSFM) cannot be told them: it reads only numbers through a fixed interface. How can we check such judgments and translate them into the language of a frozen TSFM? We propose RuleCast, which translates these judgments (laws) into the interface of a frozen TSFM: it (1) drops every law that the history refutes, (2) translates the rest by one of three generic operators, projecting the output, re-representing the input, or adding the effect of a driving covariate, chosen per model interface, and (3) keeps a translation only if it improves a backtest that ends before the forecast period. It needs no training and at most one language-model call per task and model. RuleCast is Consistent: wherever 

---

### [143] HyFF: Atomic Foundation Models on the Speed-Accuracy Frontier

**链接**: https://arxiv.org/abs/2612.07616
**作者**: Zihan Wang
**来源**: cs.LG cond-mat.mtrl-sci q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> HyFF is a family of atomic foundation models for molecular and materials simulations, developed and trained using the Hyra 2.0 research agent. HyFF V1.5 adds sub-millisecond Flash models and 24.4-million-parameter Pro models for molecules and inorganic materials. Flash uses Cartesian equivariant blocks with block-specific cutoffs. Pro uses narrow edge messages and spherical-grid updates. On the full OMol25 validation set of 2,762,021 structures and a 2,586-atom molecular dynamics benchmark on one NVIDIA H20, HyFF models form the force and energy speed-accuracy Pareto frontiers among 23 evaluated models. Mol-Pro-V1.5 achieves force and energy mean absolute errors of 4.57 meV/angstrom and 0.357 meV/atom at 15 times the speed of DPA4-Pro. As of 3 December 2026, Mat-Pro-V1.5 ranks first overall on Matbench Discovery with a combined performance score of 0.938, and Mat-Flash-V1.5 has the shortest DynaMat runtime. HyFF also runs a 100 ns simulation of a 58,560-atom membrane protein system and

---

### [144] A Scaling Study for fMRI Foundation Models

**链接**: https://arxiv.org/abs/2609.27232
**作者**: Wenhao Ye, Xuanye Pan, Junfeng Xia, Junxiang Zhang, Junjie Yu, Mo Wang 等 (7 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [145] Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events

**链接**: https://arxiv.org/abs/2612.07139
**作者**: Xihao Piao, Zheng Chen, Yasuko Matsubara, Yasushi Sakurai
**来源**: cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models (TSFMs) halve the per-step error of seasonal naive, measured by the weighted quantile loss (WQL), on today's leaderboards. Are their forecasts more usable? We present UseCast, a zero-shot benchmark that asks each forecast three kinds of question, fixed in advance. Does it keep the laws the data's publisher documents, such as "a rain total never falls"? Are its sample paths as realistic as the series? Does it get events right, such as "will demand exceed its recent peak"? A forecast succeeds on a window only if every answer is right and its error is not much worse than that of seasonal naive. UseCast has 55 tasks from public data whose evaluation windows all lie in 2026, after the release of every model we test, plus the 100 fev-bench tasks and 32 synthetic tasks. On the 2026 tasks, five quantile-only TSFMs have about half the WQL of seasonal naive, yet as delivered they succeed on 15-21% of windows, against 21% for seasonal naive. Three gaps explain the di

---

### [146] Scaling Enables Generalist Brain MRI Foundation Models

**链接**: https://arxiv.org/abs/2612.07385
**作者**: Asbj{\o}rn Munk, Stefano Cerri, Jakob Ambsdorf, Daniel Penchev, Pablo Rocamora Garc\'ia, Sebastian N{\o}rgaard Llambias 等 (9 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models have emerged as generalists in vision and language, yet brain MRI foundation models typically excel at either classification or segmentation, but not both. Here we show that scale overcomes this trade-off. We introduce BIG-FOMO, a family of 3D vision transformers with up to 1B parameters, pretrained on 2.8M scans from 981 public sources at native resolution. Across 30 tasks, BIG-FOMO outperforms 15 existing methods in overall rank and achieves state-of-the-art performance on both classification and segmentation. Controlled experiments show that transformers benefit substantially more from increased model size and pretraining duration than convolutional encoders, particularly for segmentation. Even with a frozen encoder, BIG-FOMO achieves state-of-the-art classification and retains 94-98% of fine-tuned segmentation performance at a fraction of the compute. Its advantage over existing methods is largest when limited supervision and domain shift coincide, conditions typi

---

### [147] $\mu$Class: Object-aware Classification with Vision Foundation Models in Biomedical Imaging

**链接**: https://arxiv.org/abs/2603.19802
**作者**: Carolin Teuber, Anwai Archit, Tobias Boothe, Peter Ditte, Jochen Rink, Constantin Pape
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [148] Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer

**链接**: https://arxiv.org/abs/2612.07850
**作者**: Patrick N. Hadinata, Zachary Crennen, Rodman R. Linn, Adam Atchley, Ertugrul Taciroglu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Classifying tree genus or species is a decades-old problem essential for carbon accounting, biodiversity monitoring, and fire-risk assessment. Airborne hyperspectral and LiDAR campaigns can provide high-fidelity data locally, but scaling these methods to continental extents with frequent revisit remains challenging due to cost and logistical constraints. Satellite-only approaches, in contrast, have more frequent revisits. However, it has coarser resolution and requires rigorous data cleaning, bias correction, and spatial alignment. Recent advances in remote sensing foundation models, such as Google's AlphaEarth Foundations (AEF), have generated dense multimodal embeddings that can mitigate this gap by accounting for heterogeneous data from various sources, but their effectiveness in discriminating tree species or genus remains unexplored. We benchmark AEF embeddings on NEON field inventories from several ecologically diverse U.S. sites, probing (i) cross-site consistency of species-spe

---

### [149] AffineUp: Rethinking Feature Upsampling through Supervision and Representation

**链接**: https://arxiv.org/abs/2612.06770
**作者**: Yiming Ma, Lixu Wang, Jianzhi Teng, Xiongwei Zhao, Peng Gao, Xinjie Li 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models (VFMs) provide strong representations for dense prediction tasks, yet their coarse patch grids require feature upsamplers to recover pixel-level spatial detail. Existing self-supervised upsamplers face two fundamental limitations in how training supervision is constructed and how features are reconstructed. First, extracting high-resolution proxy targets from local image crops alters global self-attention context and positional encodings, causing the same pixel to receive conflicting target features across different crop windows. Second, mainstream reconstruction operators aggregate coarse source tokens using nonnegative, unit-sum weights, which confines every upsampled feature to the convex hull of the source tokens and blurs sharp semantic boundaries. We propose AffineUp to address both limitations. To construct spatially detailed training supervision, we combine native-grid features, cross-scale features, and density-matched local-crop features from a frozen

---

### [150] Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Decisions

**链接**: https://arxiv.org/abs/2612.07865
**作者**: Albert Dorador, Christophe P\'erignon, Flore Sentenac
**来源**: cs.LG cs.CY
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial intelligence (AI) increasingly supports high-stakes decisions in healthcare, business, education, criminal justice, and other areas of society. To ensure the interpretability of these decisions, leading scholars have advocated systematically replacing black-box AI with inherently interpretable models. However, the substantial predictive gains recently achieved by frontier models, such as tabular foundation models, have increased the performance cost of relying exclusively on inherently interpretable models. In this work, we challenge the conventional view that all high-stakes decisions require the same degree of interpretability. We introduce Adverse Decision Interpretability, the principle that decisions denying access to essential resources or opportunities must be inherently interpretable, whereas favorable decisions need not meet the same requirement. This asymmetry reflects the fact that adverse decisions directly threaten fundamental rights, whereas favorable decisions

---

### [151] RealityGraph: Semantic Scene Graphs with Rich Object Relationships in Augmented Reality

**链接**: https://arxiv.org/abs/2612.06614
**作者**: Michael Pabst, Jan Kolberg, Verena Biener, Thinesh Thiyakesan Ponbagavathi, Shohei Mori, Alina Roitberg 等 (7 人)
**来源**: cs.HC cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Augmented reality (AR) requires advanced scene understanding to enable context-awareness and spatially grounded interaction. Scene understanding based on machine learning has made tremendous progress, but its application in AR has been restricted mainly to interaction with individual objects. Multi-object relationships, which are essential for complex tasks and high-level reasoning, have been largely neglected. In this paper, we present RealityGraph, a novel framework that relies on a Semantic Scene Graph (SSG) for context-aware interactions in AR. We leverage foundation models to generate an SSG from real-world observations and ensure that the SSG is rich in representing both objects and their relationships. We evaluate the SSG on various benchmarks, including 3D object segmentation and complex query understanding. RealityGraph outperforms previous approaches, demonstrating its effectiveness in semantic understanding and object retrieval. We demonstrate the versatility of the SSG and,

---

### [152] Timeline as Interface: Unified Text--Motion Generation and Understanding with Temporal Precision

**链接**: https://arxiv.org/abs/2612.06805
**作者**: Rong Ou, Baoze Du, Ye Tian, Ruoli Dai, Lei Han, Renjing Xu
**来源**: cs.CV
**匹配关键词**: Unified Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce TiMo, a unified text-motion model that uses a textual timeline, an ordered list of time-stamped segment descriptions, as the interface for both generating and understanding motion. Existing unified models mostly pair a whole clip with one caption or retrieve per-frame labels from a fixed vocabulary, and none can both generate segments at user-specified times and decompose an untrimmed sequence into free-form, time-stamped descriptions. The two directions are hard to serve with one network: understanding emits discrete tokens one by one, while timed generation needs continuous motion of a preset length. TiMo turns each layer of a pretrained Llama decoder into a Mixture-of-Transformers block. Motion enters as slots holding continuous latents of a frozen causal variational autoencoder; slots use a trainable copy of the layer weights, text keeps the frozen originals, and, inside the decoder, the modalities meet only in joint self-attention. For understanding, the language-mode

---

### [153] An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision

**链接**: https://arxiv.org/abs/2612.07933
**作者**: Han Liu, Bogdan Georgescu, Pranjal Sahu, Michael Baumgartner, Ramona Muecke, Ankith Guruprasad 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Routine radiology reports offer abundant supervision for medical foundation models (FMs). However, free-text reports vary in wording and structure, while alignment between images and full reports leaves finer clinical detail implicit. We propose a compositional clinical ontology that organizes varied report descriptions into structured clinical knowledge at multiple levels of granularity. The ontology defines shared clinical categories that provide consistent targets for vision-language pretraining. We introduce an ontology agent that constructs this ontology from bottom-up report observations and top-down clinical knowledge and guidelines. Report observations establish the range of clinical properties covered by the reports, while clinical knowledge guides their definitions and category boundaries. The ontology then guides joint alignment of image features with reports, anatomy, findings and attributes to learn a unified image representation. We present a chest CT FM pretrained on abo

---

### [154] Prompts When You Need Them: Failure-Aware Prompting for Automatic Video Segmentation in the Wild

**链接**: https://arxiv.org/abs/2612.06839
**作者**: Kasra Derakhshandeh, Juan Luis Gonzalez, Pablo Garrido, Somali Chaterji
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automatic video segmentation with promptable foundation models such as SAM 2 has no user in the loop, so the system must decide on its own when to add or refresh prompts and what to inject. Existing methods update on fixed schedules or through learned queries, without checking whether propagation has failed, leading to missed objects, duplicate tracks, and degraded masks. We propose ReCue, a failure-aware prompting framework for automatic video segmentation that requires no video-level training. ReCue pairs a promptable video propagator, instantiated with SAM 2, with an off-the-shelf image segmenter, and decides when and what to re-cue (re-prompt). To decide when, it intervenes only on detected failure events, starting a new track when an entity is missing from the propagated masks and refreshing a track when its occlusion score drops. To decide what, it validates each proposal against the mask of a promptable image predictor and starts new tracks only from proposals that pass. To stre

---

### [155] DeepRock: A Seismic Foundation Model Benchmark

**链接**: https://arxiv.org/abs/2612.07379
**作者**: Ot\'avio Oliveira Napoli and Jo\~ao Ser\'odio and Filipe Sampaio and Marcos Freire and Mauricio Cifuentes and Alonso M. Pacheco and Fernando G. Marques and Gabriel A. T. Mendes and Alan Souza and Daniel Miranda and Carlos A. Astudillo and Edson Borin
**来源**: physics.geo-ph cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in foundation models have transformed computer vision and natural language processing as well as seismic interpretation. However, the evaluation of seismic foundation models remains fragmented, with existing studies relying on heterogeneous datasets, preprocessing pipelines, train/validation/test partitions, evaluation metrics, and adaptation protocols. These inconsistencies hinder reproducibility, prevent fair comparison between methods, and make it difficult to quantify progress in transferable seismic representation learning. We introduce DeepRock, a standardized benchmark for evaluating seismic foundation models across multiple active seismic interpretation tasks. DeepRock unifies representative datasets spanning segmentation and regression problems under consistent preprocessing, fixed data splits, standardized evaluation metrics, and reproducible adaptation protocols, including head-only optimization, full fine-tuning, and limited supervision scenarios. Beyond pro

---

### [156] Bayesian Models for Clinical Decisions over Multi-Modal Data in Oncology

**链接**: https://arxiv.org/abs/2612.06564
**作者**: Marija Pizurica, Max Van Puyvelde, Ibrahim Gulluk, Olivier Gevaert
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly evaluated as clinical reasoners, but studies comparing them with Bayesian decision models and domain-specific foundation models are lacking. We propose BRYCE, a small Bayesian network that integrates multimodal clinical modalities through modality-specific foundation models. We compare BRYCE with MedGemma in an agentic setup, where they are evaluated on two costly decisions in oncology: adjuvant pembrolizumab after surgery for clear-cell renal cell carcinoma (ccRCC), and standard or short-course chemoradiation for glioblastoma (GBM). They start from clinical parameters (e.g., stage/grade) and CT/MRI imaging where available, and decide whether further modalities are worth their price to improve prediction performance: virtual RNA, predicted from a digitized pathology slide (USD~25), or sequenced RNA (USD~1,500). Both agents receive the same evidence, harms and prices. Across all combinations of modalities, MedGemma predicts the clinical outc

---

### [157] Foundation Modeling for Payment Intelligence

**链接**: https://arxiv.org/abs/2612.06555
**作者**: Yuehan Qin, Yingtong Dou, Chenxiao Yu, Jiate Li, Wei Yang, Zixiang Xu 等 (9 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decision-making in payment increasingly relies on heterogeneous transaction data, including text, graphs, tables, and temporal sequences. Building intelligent systems that can understand, reason over, and forecast within transaction-centric environments has become a central challenge in payment AI. Recently, Payment Transaction Foundation Models (PTFMs), driven by large-scale pretraining and diverse model architectures, have shown strong potential across payment and banking tasks such as fraud detection, user modeling, and transaction representation learning. Their emergence marks a shift from task-specific machine learning models toward more unified foundation models for payment intelligence. This paper provides a comprehensive review of PTFMs from a data-centric perspective. We first discuss major payment transaction data modalities, including textual, graph, tabular, and temporal sequence data. We then examine how different foundation model architectures and learning paradigms addre

---
