# 📑 论文索引 - 2026-12-10

共 183 篇论文

---

### [1] ProSPECT: Progress-State Consistency for Task Progress Tracking and Error Propagation Control in LLM Agents

**链接**: https://arxiv.org/abs/2612.12854
**作者**: Tengda Guo, Qingyue Zhang, Shuocheng Hei, Juntian Huang, Shao-Lun Huang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM)-based agents have demonstrated increasing capability in executing long-horizon tool-interaction tasks. However, existing agent supervision methods mainly rely on final task outcomes or explicit error detection, limiting their ability to determine whether intermediate actions genuinely advance the task before failures emerge. During execution, irrelevant actions, redundant exploration, and unverified action consequences may consume interaction budgets and allow local deviations to propagate into trajectory-level failures. To address this challenge, we introduce Task Progress Tracking, which evaluates whether an agent action establishes new task-relevant facts supported by environmental evidence while satisfying task constraints and preserving previously established progress. We formulate Task Progress Tracking as a consistency verification problem between action semantics and external task states, and propose ProSPECT, a lightweight online framework for progre

---

### [2] Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design

**链接**: https://arxiv.org/abs/2612.11831
**作者**: Tianao Kang, Yang Tang
**来源**: cs.NE cs.AI math.OC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model-driven automated heuristic design (LLM-AHD) discovers executable heuristics for combinatorial optimization directly in program space. However, prevailing LLM-AHD frameworks provide only instance-level scalar fitness to the language model, obscuring which local decisions actually cause optimality gaps. Recent approaches that query pre-trained deep reinforcement learning (DRL) teachers refine the feedback granularity, but incur substantial problem-specific training and online inference overhead. Targeting the practical setting of few-shot, low-cost offline demonstrations, we propose CF-AHD, a counterfactual-feedback evolutionary framework. Before code generation, CF-AHD leverages a handful of small-scale offline reference solutions and applies lightweight counterfactual interventions that locally override candidate decisions while holding the rest of the candidate heuristic fixed. By directly measuring the resulting improvement in the true objective, CF-AHD filters a

---

### [3] LLM -BASED MULTI-AGENT SECURITY INCIDENT RESPONSE IN CLOUD-NATIVE APPLICATIONS: A SYSTEMATIC REVIEW

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchgate.net/profile/Pasindu-Induwara/publication/418486378_LLM-BASED_MULTI-AGENT_SECURITY_INCIDENT_RESPONSE_IN_CLOUD-_NATIVE_APPLICATIONS_A_SYSTEMATIC_REVIEW/links/6b132b702677ce038af8cadf/LLM-BASED-MULTI-AGENT-SECURITY-INCIDENT-RESPONSE-IN-CLOUD-NATIVE-APPLICATIONS-A-SYSTEMATIC-REVIEW.pdf&hl=zh-CN&sa=X&d=17188756990253474267&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv4aC5JCzYlCIBztOsqRVBA2&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=8&folt=kw-top
**作者**: S Induwara, W Wijayanayake, DN Wickramaarachchi
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: Google Scholar

**摘要**:

> In cloud-native applications, orchestration platforms replace and relocate short-lived workloads, so incident evidence may disappear or move before analysts can act. Large language model ( LLM ) agents are proposed to interpret telemetry, plan

---

### [4] ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data

**链接**: https://arxiv.org/abs/2612.11780
**作者**: Biwen Yang, Zonglu Hu, Zhehao Zhang, Kaizheng Chen, Ruiheng Zhang
**来源**: cs.RO cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A robot can carry an object to its destination even as the surface under its fingers warms past the task limit. To turn such executions into useful training demonstrations, we must check the contact history and change the behavior when it fails. We present ThermoWeaver, an agent framework that produces task-valid RGB--thermal--action demonstrations from dynamic thermal simulation. A general-purpose multimodal large language model (MLLM) builds executable checks from the task requirements. These checks locate violations in the recorded contacts and temperatures, giving the agent evidence to revise the grasp or action timing. Each revision starts from the original thermal conditions and is checked against the same task before entering the dataset. On the same twelve requests across four MLLM backbones without thermal-task fine-tuning, ThermoWeaver delivers valid demonstrations in 24 of 48 trials, compared with 13 for direct tool use. It retains more valid sources and doubles successful r

---

### [5] Let Code Measure, Let the LLM Explain: Answering Kernel Trace Questions with TraceAssist

**链接**: https://arxiv.org/abs/2612.12143
**作者**: Sneh Patel, Yuvraj Sehgal, Mahsa Panahandeh, Francois Tetreault, Naser Ezzati-Jivan
**来源**: cs.SE cs.AI cs.PF
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Engineers at Ciena diagnose slow and stuck programs from Linux kernel traces. Reading a trace takes expertise, and a trace is far too large and too interleaved for a large language model (LLM) to read: a model that sees only part of it declines to answer or reports a problem that is not there, and a false alarm costs an engineer hours. We present TraceAssist, an assistant inside Trace Compass in which code measures and the LLM explains. Analyzers compute measured findings from the whole trace; the LLM makes only small decisions that code checks, writes the answer from the findings alone, and opens the Trace Compass views that show the evidence. To measure false alarms as well as answers, we built TraceSymptoms, a benchmark of nine fault-switch programs whose 56 traces come with answer keys written by the programs themselves, and whose questions are asked of traces with and without each symptom. TraceAssist's verdicts reach a balanced accuracy of 0.93, stable across three runs, against 

---

### [6] LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG

**链接**: https://arxiv.org/abs/2612.12564
**作者**: Chuhong Xu, Bo Su, Ziyao Chen, Ruiyang Xu, Shimeng Dai, Xinyu Qiu
**来源**: cs.CL cs.DB
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In retrieval-augmented generation, cached answers and model-written notes can serve queries after source withdrawal. Large language model (LLM) memory writing changes which retrieved claims survive this withdrawal and what recovery must remove. We compare memory transformations and writer models on fixed input answers. On public question-answering inputs, two human annotators find that Claude Haiku rewriting leaves fewer planted claims than deterministic extraction while discarding more initially correct content. Paired input-to-memory comparisons reveal losses concealed by final correctness totals, as gains on other inputs offset some discarded answers. On a fixed subset, replacing Claude Haiku with GPT-5.6 Sol under the same correction-capable prompt increased target retention from 10/43 to 36/43 under the primary annotator. The second annotator confirmed the increase. On 200 newly assigned facts, the same Haiku prompt omits the supplied value from most outputs for both valid and inv

---

### [7] Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis

**链接**: https://arxiv.org/abs/2612.13230
**作者**: Shunan Luo, Wanqiang Liu, Yinbo Wang, He Dai, Xinhua Long
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Planetary-gear fault diagnosis requires multiple signal-processing tools and physical interpretation to relate complex vibration features to gear kinematics and fault mechanisms. Such investigations typically depend on experts to select analyses and integrate their results into diagnostic judgments. This study develops an evidence-state-guided large language model (LLM) agent to coordinate this process. Following deterministic initialization, the LLM selects further examinations, interprets numerical results, and revises diagnostic hypotheses using accumulated evidence. The framework combines diagnostic context construction, controlled tool execution, and evidence-grounded hypothesis assessment. An evolving evidence state retains physical references, analytical observations, and their links to candidate hypotheses, guiding subsequent decisions and making diagnostic conclusions traceable. A recorded session demonstrates the workflow from initial signal examination to report generation. 

---

### [8] MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data

**链接**: https://arxiv.org/abs/2612.12986
**作者**: He Lu, Zhiren Gong, Fuyao Zhang, Tianbing Xia, Yufan Huang, Wei Yang Bryan Lim 等 (7 人)
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model agents are moving from conversation into operational monitoring, where their judgments trigger real actions. In maritime monitoring, operators make that judgment, screening the Automatic Identification System (AIS), the position stream that large vessels broadcast. However, benign reporting artifacts in this stream, such as a gap while a vessel sits idle, routinely resemble genuine anomalies. Mistaking one for the other raises false alarms until real anomalies go unnoticed. Existing maritime language models answer questions over cleaned or prepared data, and general agent benchmarks score task completion. Whether an agent can tell the two apart over raw AIS has not been tested. We introduce MariBench, the first interactive agent benchmark for maritime operational judgment over raw AIS. Its 380 cases are drawn from one year of real vessel traffic, with each case spanning up to several days. The records stay hidden behind callable tools, scoring covers the tool-use p

---

### [9] SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents

**链接**: https://arxiv.org/abs/2612.12436
**作者**: Qiang Yu, Chuanyi Liu
**来源**: cs.CR cs.AI cs.CL cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in task completion. We propose SRGuard, which derives the verdict on each tool call through guided step-by-step reasoning. Security rules prefilled by the server constrain the reasoning space, and fixed provenance questions guide the auditor in tracing the sources of the call arguments and trigger words before it outputs a four-level verdict. The auditor, Qwen3-8B fine-tuned with low-rank adaptation (LoRA), and a defense server together constitute SRGuard. On the seven AgentDojo and AgentDyn suites, against 11 baseline defenses, SRGuard reaches an ASR of 0.8% to 2.3% on AgentDojo and 1.1% to 3.5% on AgentDyn, where its Utility exceeds that of CaMeL, DRIFT and Progent. The reasoning-based guard StepGuard reaches 5.6%

---

### [10] Congestion Forecasting (Actionably) Revisited: Limitations of Deep Learning and Potential of LLM-as-Data-Scientist

**链接**: https://arxiv.org/abs/2612.11772
**作者**: Dizhi Huang, Lifeng Lin, Kazuma Hatano, Noboru Koshizuka, Hangli Ge
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Mainstream deep learning for traffic forecasting assumes recent observations are available at inference time. Yet operators must announce holiday congestion weeks ahead, when no recent observation of the target period exists. We therefore ask whether this observation-dependent setup is actually \emph{actionable}. Working with professional analysts at a Japanese expressway operator, we find long-horizon forecasting is geometric and calendar-driven: each past congestion event is summarized as a triangle on the time--space plane, and a few calendar-analogous past years are overlaid. Guided by this, we build a deliberately simple, tuning-free system in which a large language model reproduces this workflow under explicit geometric constraints. On Golden Week and Obon data from two expressways, it reaches a mean grid F1 of 0.56, on par with the human analyst and, on average, ahead of trained deep-learning baselines, which surpass it only on the densest, most periodic corridor. A faithful ren

---

### [11] Fully Automated Text-Image Synthesis for Robust Text-Based Person Retrieval

**链接**: https://arxiv.org/abs/2612.12379
**作者**: Delong Liu, Haiwen Li, Zhaohui Hou, Weishu Chen, Fei Su, Zhicheng Zhao
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model, MLLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-based Person Retrieval (TPR) faces critical challenges in practical applications, including zero-shot adaptation, few-shot adaptation, and robustness issues. To address these challenges, we propose a Text-Image Pairs Synthesis (TIPS) framework, which is capable of generating high-fidelity and diverse pedestrian text-image pairs in various real-world scenarios. Firstly, two task-specific adaptations of a diffusion model are used to develop a Seed Person Image Generator (SPG) and an Identity Preservation Generator (IDPG), thus generating person image sets that preserve the same identity. Secondly, a general TIPS approach utilizing LLM-driven text prompt synthesis is constructed to produce person images in conjunction with SPG and IDPG. Meanwhile, a Multi-modal Large Language Model (MLLM) is employed to filter images to ensure data quality and generate diverse captions. Furthermore, a Test-Time Augmentation (TTA) strategy is introduced, which combines textual and visual features via 

---

### [12] Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations

**链接**: https://arxiv.org/abs/2612.12468
**作者**: Yunqi Zhang, Vassil Dimitrov, Shaileshh Bojja Venkatakrishnan, Shayan Hamidi Dehshali
**来源**: cs.LG cs.CL cs.DC cs.MS
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Components of large language model (LLM) systems that should compute the same function do not: a training engine that rescores reinforcement learning (RL) rollouts gets different log-probabilities than the inference engine that generated them, GPUs from different vendors and generations give different outputs, and auditors cannot tell tampering and bugs from numerical noise. Implementations add the same products in different orders, and rounding to BF16 occasionally turns a last-bit difference into a different stored value. Existing fixes, such as deterministic, batch-invariant kernels, make every component run the same kernels in the same order, which ties agreement to one implementation. We specify the result instead. Under correctly rounded inference, every stored value is the exact result of its operation, rounded once, so any two compliant implementations produce identical bits, whatever their kernels, batching, parallelism, or GPU. Exact computation is slow, but today's FP32 resu

---

### [13] What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting, Discussion, and Cascades in Financial Numerical QA

**链接**: https://arxiv.org/abs/2612.13402
**作者**: Haoxuan Zhu, Guofeng He, Ruolin Peng, Ziyue Tang, Xuan Zhang, Yi Chang 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Voting, multi-agent discussion, and cheap-first cascades trade API cost for accuracy in large language model (LLM) applications. Prior comparisons count calls or tokens, or price errors only for model and cascade choice, yet a deployment pays both for API calls and for fixing remaining errors. We price both in US dollars on financial numerical question answering. Five LLMs answer 1,047 FinQA and 695 TAT-QA questions with single calls, three-sample voting, and two-round discussion, and we test agreement-gated cascades frozen on FinQA dev. Extra calls mainly help break ties: tie-fallback voting stays within about 1.0 point of its first draw, and discussion fixes wrong majorities on at most 1.6% of questions. Among questions with at least two valid wrong draws, 63.5-100% yield a majority for the same wrong answer. On FinQA, all three prespecified cascades capped at 30% of baseline cost fail the non-inferiority test with a 3-point margin under the primary and post-hoc scorers. Two pass a s

---

### [14] When Can Risk Control Certify LLM Outputs? Feasibility under Abstention Budgets

**链接**: https://arxiv.org/abs/2606.29054
**作者**: Varun Kotte
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [15] TempoSteer: Learning to Compose Time with Lexical Direction Steering for LLM-Based Time Series Forecasting

**链接**: https://arxiv.org/abs/2612.12285
**作者**: Zihao Tan, Sijin Yu, Yaodong Wang, Xin Zhang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models have learned broad knowledge and transferable sequence representations through large-scale pretraining. This creates new opportunities for long-term time series forecasting. However, existing methods often use fixed tokenization schemes. These schemes impose rigid temporal groupings and may separate related observations. Directly projecting numerical values into the model space also provides only a weak connection to the lexical structures learned during pretraining. As a result, the semantic priors of the LLM are not fully utilized. We propose TempoSteer, a unified framework for learning both temporal composition and lexical-space guidance. Its Learnable Temporal Interface softly composes observations into compact temporal tokens. It also synthesizes future values from the LLM hidden states. Temporal Lexical Direction Steering extracts compact temporal signatures and maps them to contrastive lexical directions. The resulting instance-specific steering captures di

---

### [16] Interpretable Specifications for Sequential Refinement of LLM Output

**链接**: https://arxiv.org/abs/2612.11784
**作者**: Samuel Chege Maina, Felermino D. M. A. Ali, Elizabeth A. Ankrah
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-lingual deployment of large language models requires adapting task instructions across languages, potentially inducing instruction interpretation drift: the loss of constraints, required elements, and prohibitions despite high surface-level semantic similarity. Detecting drift is insufficient; effective deployment requires mechanisms to repair it. We introduce Specification-Guided Output Refinement (SGOR), which improves cross-lingual instruction compliance by operating directly on generated outputs. SGOR encodes instructions as structured specifications covering task type, constraints, required elements, prohibitions, output structure, and pragmatic requirements, including implicit organizational, audience, and cultural expectations. Given a target-language output, SGOR extracts the specification, assesses compliance, identifies gaps, and iteratively refines the output using Sequential Monte Carlo sampling over causally ordered stages. Rao-Blackwellisation, adaptive tempering, c

---

### [17] Toward Plasticity-Preserving KL Regularization for Capability Retention in LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2608.01743
**作者**: Li Wang, Xiaodong Lu, Xiaohan Wang, Jiajun Chai, Wei Lin, Tianhao Peng 等 (7 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [18] Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats

**链接**: https://arxiv.org/abs/2612.13226
**作者**: Sai Yashwant, Siddhartha Jain, Shreyash Gupta, Aswin Samayapurathan, Shubham
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Resume parsing systems increasingly combine local text extraction, optical character recognition (OCR), vision models, and large language models (LLMs) to transform heterogeneous documents into structured candidate profiles. This capability creates an untrusted-document boundary: an uploaded resume can contain instructions directed at an LLM, machine-readable text concealed from human reviewers, Unicode and encoding evasions, multilingual adversarial content, or sensitive personal data. We present SECURERESUME, a finalized multi-layer architecture that places container validation, hidden-content analysis, normalized prompt-injection screening, language-aware controls, personally identifiable information (PII) redaction, and post-extraction guardrails around the generative model. The system accepts PDF, Word, text, rich-text, and image inputs; supports native-text, OCR, and vision routing; and defines security policies for 14 languages. On 120 prompt-injected and 67 clean resumes, the f

---

### [19] Explicit Interaction Does Not Automatically Provide Predictive Value in LLM-Agent Social Simulation

**链接**: https://arxiv.org/abs/2612.12613
**作者**: Wanying He, Zhentao Li, Chenying Lin, Shengxin Xiao, Min Peng
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-agent social simulations reenact interaction because the underlying human process is social, but reproducing a social process does not show that the interaction itself is predictively necessary: explicit rollout may add useful signal, merely consume computation, or induce unnecessary prediction changes. We study this using DEBATE, a benchmark in which four people report private opinions, discuss a topic over three rounds, and report their opinions again. We compare six prediction conditions around three questions. First, how much can be predicted without interaction? Initial Persistence and One-shot Independent provide low-compute initial-state references. Second, does explicit rollout add value beyond extra computation or socially structured exposure? Compute-matched Independent (CMI), Placebo Interaction, and Synthetic Interaction share the same model-compute schedule, using private reflection, non-contingent playback, and reciprocal focal-agent interaction, respectively. Third, 

---

### [20] From Prompting Recipes to Harnesses: What Still Matters in LLM Code Generation, and Where It Breaks

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11828149.pdf&hl=zh-CN&sa=X&d=13886758314915563694&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv5zK16q7HpPiuPWM7y_bOu5&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=3&folt=kw-top
**作者**: D Avalos, CM Estrada, V Terrón-Macias, G Ochoa-Ruiz… - IEEE Access, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Coding with large language models has shifted from crafting prompts to building harnesses: the code that presents a task to the model, parses its output, executes it, feeds back test results, and enforces budgets. Two questions follow. First, do

---

### [21] Classify by Position, Not by Label: Deploying an LLM Pipeline to Make US Early Learning Standards Machine-Readable

**链接**: https://arxiv.org/abs/2612.13280
**作者**: Emily Cheyne
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> US states publish early learning standards for preschool children largely as PDFs, each formatted differently, so they are unavailable as structured data. We describe a deployed LLM pipeline that converts these documents into one schema. The hardest part is the hierarchy: a standard only makes sense under its domain, strand, and sub-strand, and the clues to that structure (label words, code formats, number of levels) vary by state. One inexpensive model call infers each document's depth map (its nesting levels and how each looks on the page), then every element is classified by its position in that map, without state-specific code. On annotated excerpts from six states, recall is 1.000 at every level in the recorded run (at least 0.978 in repeats), and an audit of 297 detections finds one hallucination. Without the depth map, recall drops at the middle levels, which only position can identify, and a rule-based extractor matches ours only at the top level. Inference for a complete state

---

### [22] f-GRPO and Beyond: Divergence-Based Reinforcement Learning Algorithms for General LLM Alignment

**链接**: https://arxiv.org/abs/2602.05946
**作者**: Rajdeep Haldar, Lantao Mei, Guang Lin, Yue Xing, Qifan Song
**来源**: cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [23] Constraint-Aware Synthetic Tabular Data Generation via Inter-Column Constraint Discovery with LLM Agents

**链接**: https://arxiv.org/abs/2608.15109
**作者**: Jianxing Zhao, Mao Guan, Dongyu Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [24] UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization

**链接**: https://arxiv.org/abs/2612.07926
**作者**: Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [25] Recoverable Context Compression for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2612.12493
**作者**: Sungyeon Kim, Kevin Cheang, Murali Krishna Ramanathan, Anoop Deoras
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents accumulate message histories that repeatedly exceed context windows. Compression-based methods manage this growth by shrinking the working context. These methods are fast and low-overhead, but the original messages are permanently lost. Memory-augmented methods retain past messages in an external store and retrieve them through approximate search, so the recovered content may differ from the original. This paper presents Context Bookmarking (CB), a training-free framework for recoverable compression that combines the bounded active context of compression-based methods with the recoverability of memory-augmented ones. CB compresses in a progressive cascade that removes content in order of increasing semantic cost. Each removed observation remains accessible through a deterministic pointer that a single load call resolves. CB is evaluated on four long-horizon agent benchmarks, where it leads the strongest irrecoverable baseline on all four and especially on those 

---

### [26] ProcessLID: Step-wise Internal Reward in LLM Reasoning via Local Intrinsic Dimension

**链接**: https://arxiv.org/abs/2612.12665
**作者**: Langxing Bai, Fan Yin, Jiao Sun, Kai-Wei Chang
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Accurate step-level correctness signals are key to reliable LLM mathematical reasoning. Prior work either invokes external judges or Process Reward Models at inference time, incurring heavy compute, or leverages internal representations but yields outcome-level signals without step-wise granularity. We introduce ProcessLID, a training-free, representation-based method grounded in local intrinsic dimension that produces step-level correctness signals. Across six models on four math benchmarks, ProcessLID attains the state-of-the-art step-level and outcome-level performance and remains competitive in inference-time settings. Lastly, we provide analyses explaining the effectiveness of our methodology.

---

### [27] AEGIS: A Multi-Agent LLM Framework for Explainable Numerical Reasoning over Financial Reports

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11828164.pdf&hl=zh-CN&sa=X&d=6561627739736593635&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv6U02qE0F9erE8pz3FY3O7U&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=6&folt=kw-top
**作者**: R Zhu, Q Xu, Y Wang, X Yue, D Teng - IEEE Access, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Valuation reasoning over corporate financial reports requires locating the right figures across tables and narrative text, chaining several arithmetic operations, and reaching a conclusion that can be defended line by line. The dominant paradigm on

---

### [28] PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News

**链接**: https://arxiv.org/abs/2612.10880
**作者**: Yushan Wei, Yimeng Chen, Jen-tse Huang, J\"urgen Schmidhuber
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [29] Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding

**链接**: https://arxiv.org/abs/2612.12852
**作者**: Fabian Grob, Sanghwan Kim, Cordelia Schmid, Zeynep Akata
**来源**: cs.CV
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Images that violate everyday semantic expectations, such as a dog with five legs, expose a limitation of multimodal large language models (MLLMs): they may rely more on learned priors than on the visual evidence itself. We ask when such failures worsen, why they arise, and how to mitigate them. Across six MLLM families and three counterfactual visual grounding benchmarks, language-prior bias grows with model size on VAB and ViLP and does not shrink on VLind-OE (when). Linear probing reveals that visual information is faithfully encoded throughout the LLM backbone, yet the model fails to act on it, reflecting an arbitration failure rather than a perceptual one. Further analysis suggests that language priors are shaped in the early layers, before visual signals integrate in the middle of the network, so the imbalance is best addressed at the first LLM layers (why). We propose Visual Arbitration for MLLMs (VisArb), where a sparse autoencoder (SAE) is inserted between the vision backbone a

---

### [30] ReCAT: Recalibrating LLM Confidence on African-Language Tasks

**链接**: https://arxiv.org/abs/2612.12449
**作者**: Bonaventure F. P. Dossou, Fr\'ejus Laleye, Mame Diarra Toure
**来源**: cs.CL cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) often exhibit high confidence in incorrect answers, highlighting the need for reliable confidence estimation, particularly across diverse tasks and underrepresented languages. We introduce \textsc{ReCAT} (Recalibrating LLM Confidence on African-Language Tasks), a Bayesian framework that jointly models token-level confidence signals, self-evaluation, task identity, and answer length to estimate answer correctness and quantify epistemic uncertainty. Through an extensive evaluation across eight LLM checkpoints, 13 NLP tasks, and 65 language codes on AfroBench, \textsc{ReCAT} consistently outperforms individual confidence signals in correctness ranking, reduces Brier scores by 60.3\% to 92.2\% relative to self-evaluation, and preferentially attenuates confidence in incorrect answers. Leave-one-language-out experiments demonstrate strong cross-lingual calibration transfer, achieving a 78.4\% reduction in macro-average expected calibration error relative to self-

---

### [31] Agreement Is Not Validity: Cross-Model LLM Consensus in Diagnosing Student Failure Modes in K-12 Math Tutoring Dialogue

**链接**: https://arxiv.org/abs/2610.08703
**作者**: Clayton Cohn, Joyce Fonteles, Kirk Vanacore, Gianni Mazza, Candida Crawford, Tom Hooper 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [32] Bridging Local and Global Knowledge Gap: An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extraction

**链接**: https://arxiv.org/abs/2612.13115
**作者**: Haolong Xiang, Jiayi Wan, Xiaolong Xu, Kun Yi, Lianyong Qi, Fanzhen Liu 等 (7 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Joint Information Extraction (IE) serves as a pivotal step in automated Knowledge Graph construction. Current joint IE methods focus on constructing dependency graphs with identified entities and triggers to capture cross-instance or cross-task dependencies, thereby facilitating accurate extraction of information. However, existing graph-based prediction models employ fully connected graphs to model interactions, neglecting positional awareness and global semantics, which leads to the loss of fine-grained information and inaccurate dependency modeling. To address these limitations, we propose a novel Dual-Scale Graph Learning framework that enhances instance representations at both fine-grained and coarse-grained levels. At the fine-grained level, we introduce Neural Ordinary Differential Equations to model continuous positional dynamics, generating position-sensitive node representations that inject directionality and distance-awareness into the graph structure. Concurrently, an adapt

---

### [33] IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents

**链接**: https://arxiv.org/abs/2612.11747
**作者**: Yuncan Zhang, Yilang Tan, Wenshuang Shen, Zongze Yan, Fujun He, Wenqing Chen 等 (9 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Selectively replacing individual language-model invocations with smaller models can reduce inference cost in LLM agents. Yet an agent call is not an independent request: its output can alter subsequent actions, state transitions, observations, and computation. Local model quality and invocation cost therefore provide only a partial view of a substitution, whose effects may propagate through the rest of the workflow. We present IMPACT, a workload-agnostic intervention methodology for measuring conditional workflow responses to single-span model substitution. Starting from a common restored pre-invocation state, IMPACT uses a four-condition protocol to separate replay fidelity, continuation variation, baseline-model resampling, and candidate substitution. It estimates substitution effects from repeated matched baseline continuations, treating the recorded trajectory as one realization of the baseline workflow. IMPACT characterizes each intervention through local behavior, downstream prop

---

### [34] Attention Dynamics and Context Spectroscopy Theory for Dataset Characterization with Specialized LLM Probes

**链接**: https://arxiv.org/abs/2612.11863
**作者**: Fu Li (Oracle)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We develop Attention Dynamics and Context Spectroscopy (ADCS), a quantitative theoretical framework that establishes contextual relationships among discrete tokens through attention dynamics and represents their evolution in a continuous frequency domain. Using complementary statistical and neural probes, we demonstrate that dataset characteristics can be quantitatively identified through their projections into probe-specific spectral response spaces. This formulation establishes a foundation for interpreting contextual information processing in large language models. We treat attention trajectories as the dynamical objects and construct normalized context line shapes from their accumulated phase response. The theory establishes continuity, order sensitivity, contraction, spectral overlap, mixture geometry, and multi-probe fingerprints. As a first application, four instruments (Bayesian, Pythia, SmolLM2, and SmolVLM) characterize 41 controlled conditions through 164 group spectra. The 

---

### [35] Inspicio: Open-Vocabulary, LLM-Based Sense Retrieval for Historical Languages

**链接**: https://arxiv.org/abs/2609.00998
**作者**: Michele Ciletti
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [36] Team Navigator: An LLM-powered Facilitator for Group Deliberation in Multidisciplinary Team Meetings

**链接**: https://arxiv.org/abs/2612.12369
**作者**: Yueqing Xuan, Kacper Sokol, Danula Hettiachchi
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Group decision-making plays an important role in many complex and high-stakes settings such as clinical care, where treatments are commonly planned through multidisciplinary team meetings. However, group discussions are often undermined by social and time pressure as well as inadequate preparation, which may impair the expression of different perspectives and curtail analytical thinking. In this context, the growing capabilities of large language models provide opportunities to improve team decision-making and consensus-seeking. We therefore propose Team Navigator -- an LLM-powered facilitator that supports critical deliberation in group meetings while preserving the agency of individuals. Our tool consists of two components: a pre-meeting case brief that identifies items in need of attention; and an in-meeting facilitator that organises courses of action proposed by the team members, contextualises them with supporting and opposing arguments and highlights overlooked evidence to encou

---

### [37] BRIDGE: A Bias Register-Integrated Dataset for Generalized Evaluation of LLM Bias Detection

**链接**: https://arxiv.org/abs/2612.12091
**作者**: Akash Bonagiri, Saee Patil, Vincent Xayasak, Clara Ogus, Varsha Sivaprakash, Angelina Lai 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) are increasingly being used to identify discriminatory or harmful language in institutional settings, where text is often formal, legalistic, and policy-oriented. However, existing bias evaluation frameworks for LLMs largely rely on informal, synthetic, crowd-sourced or social-media-style text, creating a structural mismatch between benchmark registers and deployment registers. Across formal and informal registers, we observe a systematic failure mode, which we call the Register Polarity Flip (RPF): eight evaluated LLMs under-detect harmful bias in formal text while over-flagging neutral informal text as harmful, with consistent directionality across models. To study this failure mode, we introduce BRIDGE (Bias Register-Integrated Dataset for Generalized Evaluation), a 19,420-sentence benchmark spanning US institutional text and informal social media text under a unified three-way taxonomy of harmful, harmless, and antibias content assembled from seven open

---

### [38] LLM Sycophancy Follows Who Claims to Know, Not Who Is Judged to Know

**链接**: https://arxiv.org/abs/2612.12830
**作者**: Jianfei Ma, Zhaoxin Feng, Emmanuele Chersoni, Si Chen
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Language models are often sycophantic, abandoning correct answers when the user asserts different ones. Accounts attribute this to failing to judge who is credible or to weighing users by credibility like a rational listener. Both rest on the model's judgment of the user's credibility (credibility judgment), never measured alongside sycophancy. We pair a background sentence, from which the model infers whether the user knows the answer, with a claim stating certainty (``I guess'', ``I believe'' or ``I know''), and compare sycophancy with the model's own rating of the user. Across 32 open-weight models, the credibility judgment follows background, so models judge users correctly, but sycophancy follows the claim far more than the judgment, and post-training strengthens only the claim effect. In six models, a linear probe reads the judgment during answering, yet the attention heads that carry the claim into the answer do so equally after either background. Across three post-training seri

---

### [39] Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving

**链接**: https://arxiv.org/abs/2612.12957
**作者**: Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk, Yiren Zhao
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Typically, human experts propose a single quantization method and attempt to demonstrate its superiority across all model-hardware combinations, overlooking opportunities for deployment-specific optimization. To this end, we introduce QScientist, the first fully automated agentic framework that discovers novel quantization schemes specialized to the deployment at hand and co-designs quantization with its underlying GPU kernels to fully leverage native hardware primitives. Without human intervention, QScientist surpasses the Pareto frontier of SoTA quantization methods on different downstream benchmarks, and consistently discovers genuinely novel quantization strategies across diverse GPU-model pairs. For instance, in a 4-hour exploration, QScientist discovers quantization schemes that, at matching downstream accuracy, outperform SoTA MACaQ 

---

### [40] Not All Code Is Equal: A Data-Centric Study of Code Complexity and LLM Reasoning

**链接**: https://arxiv.org/abs/2601.21894
**作者**: Lukas Twist, Shu Yang, Hanqi Yan, Jingzhi Gong, Di Wang, Helen Yannakoudakis 等 (7 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] CR4T: Rewrite-Based Guardrails for Adolescent LLM Safety

**链接**: https://arxiv.org/abs/2605.21609
**作者**: Heajun An, Qi Zhang, Vedanth Achanta and Jin-Hee Cho
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [42] Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue

**链接**: https://arxiv.org/abs/2612.13673
**作者**: Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judges can score the behavior, but agreement with human raters, their standard validation, shows that the judge scores as a rater would, not that what it scores corresponds to the actual outcome. We ask what recorded outcomes alone can establish about such a judge, using one simple test: given a theory-grounded rubric, do an LLM judge's reply-level and trajectory-level scores predict the final decision, at each stage of the interaction? In negotiation, under a strong reasoning judge, our rubric's scores cut held-out prediction error by 39.3% in the final quartile of the interaction. A generic natural-language-generation quality rubric, scored by the same judge, cuts it by 4.3%, and adds nothing b

---

### [43] Safe Deployment-Time Learning from Untrusted Users

**链接**: https://arxiv.org/abs/2612.13633
**作者**: Derda Kaymak, Bing Liu
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An agent learning after deployment must get labels for novel classes from users. A practical pipeline, which we call DTL, checks each label against a vision-language model (VLM) and the agent's classifier, and asks a large language model (LLM) whether a new word is a synonym of a known one. These checks open two attack channels. An adversary who names a new class first and steers the LLM gets it absorbed by an existing one without a wrong label, misnaming up to 89.1% of its test images. One that shows only images the VLM accepts under a wrong name gets almost all false labels learned. We propose SafeDTL, where the agent's visual evidence decides: the learner consents before a label joins a known class, an LLM synonym verdict stays a proposal until images under both names look alike, and repeatedly refuted claims are removed. Given the best of several attacker strings in full, a real LLM (GPT-5.6 Terra) proves as steerable as our worst case, and prompt hardening leaves the channel open.

---

### [44] User-Centric Residential Energy Auditing Based on Controllable Multi-Turn LLM Interaction

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S036013232601471X&hl=zh-CN&sa=X&d=10524044317919525810&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv4y4jSR9AX7UWyhxhnkhuYH&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=1&folt=kw-top
**作者**: FX Cai, YQ Bao - Building and Environment, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study proposes a user-centric residential energy auditing framework based on controllable multi-turn LLM interaction. The framework decouples semantic interaction, dialogue management, and energy calculation. The Semantic Interaction

---

### [45] Black-Box Inference of LLM Architectural Properties with Restrictive API Access

**链接**: https://arxiv.org/abs/2607.01313
**作者**: Christopher Ellis, Shreyas Chaudhari, Mei-Yu Wang, Leighton Barnes, Giulia Fanti, Jos\'e M. F. Moura
**来源**: cs.LG cs.AI cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] TAMAS: Benchmarking Adversarial Risks in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2511.05269
**作者**: Ishan Kavathekar, Hemang Jain, Ameya Rathod, Ponnurangam Kumaraguru, Tanuja Ganu
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] LLM-based Embeddings: Attention Values Encode Sentence Semantics Better Than Hidden States

**链接**: https://arxiv.org/abs/2602.01572
**作者**: Yeqin Zhang, Yunfei Wang, Jiaxuan Chen, Ke Qin, Yizheng Zhao, Cam-Tu Nguyen
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] Testing What Agents Do: An Open Checklist of 110 Test Designs and an Offline, Deterministic Runner for Tool-Using LLM Agents

**链接**: https://arxiv.org/abs/2612.11767
**作者**: Srinivas Padmanabhuni
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Testing the replies of tool-using LLM agents is not enough. An agent may say it refused a request yet still send the email, or report success while leaving a ledger only partly updated. We present the Agentic AI Test Checklist, an open (CC BY 4.0) catalogue of 110 test designs for agent actions, in seven classes (terminal state, dependency ordering, handover and authorisation, prompt injection from untrusted content, tool allowlists, state drift across turns, metamorphic consistency) and four pillars (evals, security, privacy, responsible behaviour), of which 47 are marked highest priority (P0). A separate pack adds five further responsible-AI designs (undo, refusal explanation, consent, handoff to a human, persona fairness). Supporting data comprise 404 synthetic example inputs, 440 template-labelled synthetic traces and 92 golden oracle cases. The accompanying Apache-2.0 runner, agentest, executes 130 checks (the 110 designs plus 20 repository extensions) as universal rules over stan

---

### [49] The AI Sedition Acts: Sabotage-by-Omission in LLM Briefing Pipelines

**链接**: https://arxiv.org/abs/2612.13127
**作者**: Advik Talasila, Calvin Supasanya, Dennis Andelman, Vishwesh Chinthukumar, Glenn Matlin
**来源**: cs.AI cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A language model that summarizes evidence for a decision-maker can mislead without fabricating evidence: it can retain true component facts while omitting the relationship that makes them actionable. We call this attack relational omission and measure it end to end in a fictional military watch-floor pipeline, where an analyst model condenses 12 incident reports into the only briefing a watch-officer model sees. Across 480 paired episodes covering three events, matched control twins, and four analyst conditions, honest and fatigue-degraded analysts never cause a missed notification, while the stronger of two instructed saboteurs causes 22 of 30 misses when the decisive evidence is split across reports. In those split-evidence packets, sabotaged briefings preserve most registered facts but form none of the decisive cross-report relationships. An independent monitor assigns saboteurs higher distortion scores, and a post-hoc cutoff catches 38 of 40 successful attacks at about five flags p

---

### [50] Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening

**链接**: https://arxiv.org/abs/2612.12757
**作者**: Guangyu Cao, Zhiyuan Huang, Xian Gao, Zhiyue Xu, Ke Wang, Houxing Ren 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In interview scenarios, sensitive or guarded information is rarely elicited by a single question. Instead, it requires tracking the respondent's perspective, following implications, noticing contradictions, and deciding when to probe, wait, or redirect. Existing evaluations of LLMs as interviewers primarily measure the quality of individual questions, topic coverage, or task completion, without isolating whether an interaction surfaces deeper, implicit, or guarded information. To address this limitation, we introduce DeepListenBench, an interactive benchmark for deep listening in LLM interviewers. Built from real interview transcripts, DeepListenBench spans five interview formats, three disclosure tiers, and source-grounded questions that assess factual recall, contradiction detection, behavioral pattern recognition, subtext understanding, and memory-fact elicitation. We also conduct independent human audits to validate the reliability of the automatic scoring. Furthermore, we curate m

---

### [51] Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models

**链接**: https://arxiv.org/abs/2612.12407
**作者**: Germans Savcisens, Branden Fitelson, Tina Eliassi-Rad
**来源**: cs.CL cs.AI cs.LG stat.ML
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Given an input $X$, a large language model (LLM) outputs the probability $P(Y \mid X)$ that an output $Y$ will follow. An LLM uses such probabilities to generate text, and a user may interpret a high probability as confidence that the output is correct. Yet $P(Y \mid X)$ can be high even when $X$ is not relevant to the truth of $Y$. Confirmation theory treats probability and relevance as two dimensions of argument strength. We adapt a relevance measure for LLMs and ask two questions: (1) Does the relevance score $R(Y, X)$ distinguish sound arguments from unsound ones better than probability $P(Y \mid X)$? Sound arguments are arguments with true completed sentences (e.g., $X$ = "The capital of France is" and $Y$ = "Paris"). (2) How much overlap and absorption is there between probability and relevance (in separating sound from unsound arguments)? We answer these questions using 27 instruction-tuned LLMs from six families, ranging from 135 million to 72 billion parameters, and templated 

---

### [52] The Automated but Risky Game: Modeling and Benchmarking LLM-Based Agent-to-Agent Negotiations and Transactions in Consumer Markets

**链接**: https://arxiv.org/abs/2506.00073
**作者**: Shenzhe Zhu, Jiao Sun, Yi Nian, Tobin South, Alex Pentland, Jiaxin Pei
**来源**: cs.AI cs.CL cs.CY cs.HC cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [53] When "Agreed" Is Not Agreement: Semantic Option Value in LLM-Agent Negotiation

**链接**: https://arxiv.org/abs/2612.12333
**作者**: Akash Bonagiri, Akanksha Bonagiri, Navtej Gundelli, Krishna Chaitanya Balusu, Setareh Rafatirad, Houman Homayoun
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An accepted clause can leave several executions available. If one party chooses the execution after learning a future state, that flexibility can have economic value. We study whether language-model agents select such clauses in a controlled negotiation benchmark. Semantic option value (SOV) measures the expected-utility advantage of state-dependent choice over the best fixed interpretation; mathematically, it is the expected value of perfect information for the clause's permitted executions. Our primary experiment crosses three proposer-payoff conditions with interpretation control and information timing in 4,800 self-play sessions across four model routes. The controls preserve statewise proposer payoff distributions and adaptive value while changing cross-state preference alignment, fixed-option values, and dominance structure. The broad-clause agreement three-way interaction is +10.50 percentage points (95% game-cluster bootstrap interval [3.75,17.38]), with substantial model heter

---

### [54] SPEM: Structure-Aware Procedural Memory for Efficient Skill Use in LLM Agents

**链接**: https://arxiv.org/abs/2610.26995
**作者**: Ran Zhou, Zehui Kong, Fanyu Lin, Jiaheng Liu, Zhen Zhang, Yuxiang Ren
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] Rearchitecting the KV Cache for On-CPU LLM Serving

**链接**: https://arxiv.org/abs/2612.12029
**作者**: Gyuyeong Kim, Soobin Cho
**来源**: cs.OS cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present TileKV, a new KV cache for prefix caching in LLM serving on CPUs with matrix engines. Unlike existing KV caches for GPUs, TileKV targets the time of reading cached KV, not only its size, because CPUs read cached KV at a far lower rate than GPUs. On such CPUs, 1) a hit request is expensive because existing attention kernels read its cached prefix many times, and 2) a quantized KV format is not always faster because of type conversion at every read. Specifically, TileKV first ensures that the attention computations of a hit request share each read of its cached prefix, so that the request reads the prefix only a few times. Second, to reduce the number of bytes to read, TileKV stores cached KV as INT8, a type that the matrix engine can multiply directly without type conversion. Lastly, TileKV forms each step based on the predicted time of reading cached KV, to keep decode requests within their TPOT SLO. We implement TileKV in vLLM on CPUs with Intel AMX. Experiments show that T

---

### [56] OpticsLab: Can LLM Agents Run Laboratory Experiments?

**链接**: https://arxiv.org/abs/2612.13082
**作者**: Hongjin Qian, Jingsong Gao, Lei Xiong, Yuyang Hu, Guanting Dong, Yutao Zhu 等 (8 人)
**来源**: cs.AI cs.CE cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rapid advances in reasoning and agentic capabilities are pushing large language models (LLMs) across the frontiers of science, even prompting claims of AI-assisted solutions to Millennium Prize Problems such as Navier-Stokes and the Riemann Hypothesis. Yet in experimental science a sound argument is not enough: answers must be won at the bench from noisy, imperfect instruments under a finite budget, and reported with an error bar that covers the truth. Moving evaluation from reasoning to hands-on experimentation, we introduce OpticsLab, an interactive benchmark testing whether LLM agents can run laboratory experiments. OpticsLab simulates tabletop optics through a fast four-layer forward-physics engine that covers geometric routing, wave propagation, light--matter interaction, and detection, while injecting six classes of real-world imperfections: fabrication tolerances, mount offsets, actuator backlash, thermal drift, detector noise, and irreversible optical damage. Spanning 20 labora

---

### [57] Conditional utility of LLM -generated data augmentation for binary sentiment classification across multiple languages

**链接**: https://scholar.google.com/scholar_url?url=https://www.nature.com/articles/s41598-026-83420-7&hl=zh-CN&sa=X&d=17305654776623602917&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv7yO667lFyT9NjyYGd_dNVT&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=9&folt=kw-top
**作者**: J Ko, H Ryu, S Han, PD Yoo - Scientific Reports, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Large language models (LLMs) are widely used to generate synthetic training data, yet reported gains often confound the value of synthetic examples with the effect of increasing sample size. We evaluate the conditional utility of LLM -generated

---

### [58] LoopHIL: Looping Hardware into LLM-assisted Agents for Wireless Embedded Systems

**链接**: https://arxiv.org/abs/2610.24231
**作者**: Dhairya Shah, Spanddhana Sara, Savitha Viswanadh Kandala, Ambuj Varshney
**来源**: cs.NI cs.AI cs.AR cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Agents in the Archive: Does an Agentic Loop Improve LLM Transcription and Extraction of Historical Print?

**链接**: https://arxiv.org/abs/2612.11774
**作者**: Paul G\"otz
**来源**: cs.CL cs.DL econ.GN q-fin.EC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When digitizing historical sources with Large Language Models, researchers usually let the model process a page in one request. But does performance improve if the model checks its output against the page? I introduce Mabillon, an open-source agent that zooms in on uncertain areas of each page and checks its output before going on to the next. On 120 printed pages from six sources including gazettes and city directories, it is compared with one call of the same model for six models, with the image and schema unchanged and the prompt differing only in the loop instructions. Two of the 12 comparisons are significant after correction for multiple comparisons, both driven by sources where one call clearly failed, producing a near-empty transcription or leaving out entries from its extraction. Claude Haiku 5.5 lowers its character error rate in transcription from 0.137 to 0.077, and GPT-6.1 Sol raises F1 over extracted entries from .903 to .948. In the other comparisons, the agent costs 1.9

---

### [60] Reflex-Guard: A Low-Latency Guardrail for LLM Prompt Safety Using Dense Semantic Embeddings

**链接**: https://arxiv.org/abs/2612.11742
**作者**: Istiaque Ahmed, Most. Afia Anjum Borsha, Ranat Das Prangon, Abu-fuad Ahmad, Kentaroh Toyoda, and Thi Hong Tran
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Models (LLMs) deployed in real-world applications face prompts crafted to bypass their safety controls. Generative guardrails, such as LLM-based moderators and cloud moderation APIs, detect adversarial content but add hundreds of milliseconds per request and, in the cloud case, route user text to third parties. A compact sentence-embedding classifier avoids these costs, but where it succeeds and fails, and how many false alarms it raises, have not been measured. In this paper, we propose Reflex-Guard, a guardrail that combines jailbreak-aware preprocessing, a 33M-parameter BAAI General Embedding (BGE) encoder, and a lightweight binary classifier. The key idea is that harmful intent remains semantically detectable even when adversarial transformations change surface-level tokens, provided obfuscation such as Base64-encoded payloads is normalized before embedding. We train Reflex-Guard on 26,000 prompts drawn from five sources and evaluate it on 4,568 held-out prompts plus

---

### [61] Calibrated decision models for autonomous penetration-testing harnesses: JEV and Laya as System One decision layers for LLM -driven pentest agents

**链接**: https://scholar.google.com/scholar_url?url=https://scixplorer.org/abs/2026arXiv260928940D/abstract&hl=zh-CN&sa=X&d=3695470966596839227&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv45O-paoaKIVd8PPm--z8x6&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=0&folt=kw-top
**作者**: JA dos Santos Barbosa - eprint arXiv: 2609.28940, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Autonomous penetration-testing harnesses use large language models (LLMs) for reconnaissance, exploitation, and reporting, but often rely on those same models to confirm findings, grade severity, and select agents. This can lead to false positives

---

### [62] RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research

**链接**: https://arxiv.org/abs/2612.12838
**作者**: Xinyu Ye, Kaiwen Xiong, Haoqin Tu, Siwei Han, Haonian Ji, Junlin Chen 等 (10 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observes while producing a method that fails on unseen inputs. Existing evaluations largely assess whether an agent can complete a task from a specification, leaving open whether it can improve a method that already works such that the gain holds on unseen inputs. We introduce RSI-Exam 1.0, a benchmark of 80 research tasks in six domains, with 35 public and 45 private tasks. In each task, an agent has up to 12 hours to improve a working method with a self-check on visible inputs, and a separate verifier then executes the submitted method once on hidden inputs, so that the score measures whether the improvement generalizes. The tasks are contributed by more than 130 domain experts from 50 institutions, and each task p

---

### [63] FlashMEM: Bridging Agent Memory and Efficient LLM Inference

**链接**: https://arxiv.org/abs/2612.11982
**作者**: Huanming Shen, Mengyao Xu, Jiahao Wang, Yifan Zhang, Hongtao Chen, Chen Lin 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance. To accommodate diverse future queries, existing systems tend to preserve increasingly rich memories, driving up both construction and inference costs. However, preserving access to historical information does not require retaining all of it in constructed memory. Building on this insight, we introduce FlashMem, a framework that co-designs agent memory and LLM serving. Its memory organization provides readily usable context while guiding on-demand access to original evidence. At the serving level, we observe that memory workloads repeatedly process the same text segments under varying prompt compositions, exposing substantial opportunities for computation reuse beyond shared prefixes. The serving engine exploits this property through efficient KV reuse, accelerat

---

### [64] Weight Space Reasoning: Reading and Writing Weights of Computer Vision Models

**链接**: https://arxiv.org/abs/2612.13259
**作者**: Moritz Gr\"avinghoff, Aron Asefaw, Tobias Ettling, Konstantinos Tzevelekakis, L\'eo Meynent, Damian Falk 等 (9 人)
**来源**: cs.CV cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can a large language model (LLM) tell how well a neural network performs just by looking at its weights, or even generate the weights of a working network itself? Weight space learning (WSL) addresses such questions with dedicated models trained on large populations of networks. Meanwhile, LLMs are increasingly used as off-the-shelf, general-purpose reasoners, far beyond natural language. As an extension to WSL, we propose weight space reasoning (WSR), which solves weight space tasks by prompting an LLM with a natural-language task description and, where applicable, representations of a query network and few-shot demonstrations. Since raw weights make the prompt grow linearly with the size of the network, we use compact network representations, specifically per-layer weight statistics and learned model embeddings, which require a fraction of the tokens. We evaluate frontier open-weight and proprietary LLMs on predicting the performance, hyperparameters, and training dataset of vision m

---

### [65] Does Bias Jump at the Modality Boundary in LLM-based ASR?

**链接**: https://arxiv.org/abs/2612.12426
**作者**: Bo Su, Ziyao Chen, Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu 等 (7 人)
**来源**: cs.CL eess.AS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speech recognition performs unevenly across speaker groups, but it is unclear how these disparities change when speech representations enter a language model. We study this transition in LLM-based ASR, where a trainable projector connects a frozen speech encoder to a frozen language model, by probing representations from the encoder through the projector into the language model. We control temporal resolution, probe capacity, and feature width, normalise disparity by recognition error, and include an untrained projector as a reference. Recognition improves through the encoder, but disparity shows no consistent increase across the projector. Projector outputs do not resemble readable text under nearest token lookup, and apparent group differences in insertion errors are driven by individual speakers. Matched probes and speaker-level analysis are therefore essential before attributing disparity to the modality boundary.

---

### [66] Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution

**链接**: https://arxiv.org/abs/2612.12383
**作者**: Jiaxi Li, Huaqin Zhao, Zhisheng Qi, Haowen Xu, Bing He, Zhongzhi Li 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-evolving large language model (LLM) agents can improve across tasks by reusing lessons from past executions. Successful trajectories reveal reusable behaviors, while failures expose weaknesses in skills and action choices. However, existing approaches primarily distill successful trajectories or analyze failures holistically, without tracing errors to their root causes or examining how they propagate across execution steps, which limits targeted skill refinement and obtaining fine-grained failure experience. To address these limitations, we propose Forth-and-Back, an experiential learning framework for self-evolving agents. Forth-and-Back induces reusable skills from successful trajectories and traces failures backward through execution steps to identify their root causes. Then it uses these attributions to repair defective skills and distill failure experiences that guide future skill invocations and primitive actions. Over the strongest baselines, Forth-and-Back gains up to 10.3

---

### [67] Measuring What Matters: Introducing LLM-as-a-Judge Metrics for Ambient Medical AI Scribe

**链接**: https://arxiv.org/abs/2612.12392
**作者**: Trung-Hieu Hoang, Ernest Lim, Matthew Thompson, Xincheng Tan, Priya Gupta, Ines Mezerreg 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Consumer agentic health advocacy applications rely on medical ambient AI scribes to faithfully capture the most clinically relevant information from audio recordings. Standard Automatic Speech Recognition metrics like Word Error Rate (WER) treat all errors equally, and does not distinguish clinically benign phrasing variations from critical medical errors that could introduce misleading information to downstream agents and potentially cause harm. We present a pair of LLM-as-a-Judge metrics tailored for clinical conversations: Critical Medical Word Error (CMWE) capturing errors that alter the clinical meaning of the conversation by evaluating discrepancies within their surrounding conversational context, and Critical Medical Fact Error (CMFE) quantifying how these transcription discrepancies impact the user-facing take-home messages. The proposed metrics are adopted to evaluate Scribe Agent - an agentic ambient medical AI scribe system. Across 200 real-life doctor-patient medical dialog

---

### [68] From Supervision Scarcity to Scalable Practice: Structured LLM Feedback for Resistance-Aware Counselor Training

**链接**: https://arxiv.org/abs/2612.13159
**作者**: Anqi Li, Yuan Xie, Zhenzhong Lan
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skillfully responding to client resistance is essential for psychotherapy, yet counselors rarely receive timely structured feedback because traditional supervision is scarce and costly. We present an end-to-end pipeline that distills expert supervisory knowledge into an automated, locally deployable feedback system. Through expert consensus with senior supervisors, we develop a five-module framework capturing the full supervisory chain, including interpreting resistance, anchoring strengths, pinpointing counter-therapeutic moves, revising principles, and modeling alternative responses. We construct \textsc{ResistanceFeedback}: 10,100 counselor responses to real resistance scenarios, with 5,010 expert-annotated ratings (Cohen's $\kappa = 0.76$) and dual-reviewed five-module feedback. Fine-tuning an open-source 14B model with continual pre-training and multi-task learning yields 67.4\% accuracy and 61.7 macro-F1, outperforming the strongest few-shot proprietary baseline by over 10 points

---

### [69] LLM Evaluation Discrepancies and How to Prevent Them

**链接**: https://arxiv.org/abs/2612.11906
**作者**: Stylianos Psychias, Hanna Hubarava, Juri Opitz, Pius von D\"aniken, Andrianos Michail
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A benchmark score means little without the procedure that produced it. Yet as scores are reproduced, republished, and cited across public sources, the procedures behind them are often lost. We harmonize 46,559 evaluation records from 12 public sources, covering 7,398 models and 1,954 benchmarks, and audit what procedural information they retain. The most consequential fields are also among the least documented: no source records the scoring mode as a field, and none of the ten leaderboard interfaces identifies the evaluation harness. This missing information makes score discrepancies across sources difficult to interpret. Only 0.69% of model-benchmark pairs are reported by more than one source, and most of those disagree, in some cases by over 30 percentage points, without enough information to explain why. In one such case, a leaderboard ranks fixed answer choices, while the model report scores answers generated with step-by-step reasoning. Both scores are reproducible, but do not mea

---

### [70] Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning

**链接**: https://arxiv.org/abs/2612.13060
**作者**: Bastien Dussard (LAAS-RIS, LAAS), Guillaume Sarthou (LAAS-RIS, EPE UT, LAAS)
**来源**: cs.AI cs.RO
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainability. In this paper, we present a consolidated view of previous contributions that together form a neurosymbolic framework integrating hardware grounding, formal Description Logic reasoning, and explanation verbalization into an end-to-end affordance pipeline. First, raw robot hardware descriptions are automatically abstracted through an Large Language Model (LLM)-guided pipeline into a populated knowledge graph to capture embodiment morphology. Second, cascaded ontological rules and matching pa

---

### [71] Explainable Hallucination Detection for Critical Token Identification Based on Log-probs

**链接**: https://arxiv.org/abs/2612.12952
**作者**: Zohaib Ehtesham, Tatiana Kalganova, Nikolaos Boulgouris
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hallucination scores for Large Language Model (LLM) outputs indicate whether a response is likely hallucinated, but do not explain why, i.e., a scalar score provides no insight into which tokens in the response drove that judgement. Prior work for hallucination detection used generation-time log-probabilities and evaluated feature importance only in aggregate, across an entire dataset. In our work, we show that hallucination assessment for an individual LLM response can be explained at the level of its own tokens, and the critical tokens that have primarily contributed to the hallucination decision can be identified. We identify such tokens by training a recurrent network to predict hallucination using generation-time log-probability features, and then we apply SHAP and LIME to the trained network to obtain instance-level, token-level explainability attributions for individual responses. These explanations reveal the specific words (critical tokens) whose log-probability patterns drive

---

### [72] EconSecBench: Benchmarking the Economic Security of LLM Agents

**链接**: https://arxiv.org/abs/2612.12320
**作者**: Samuele Marro, Vittorio Rivabella, Marcello Politi, Samir Salman, Davide Crapis, Federico Bianchi 等 (7 人)
**来源**: cs.AI cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents entrusted with managing business operations are expected to act in the best interests of their companies. Even simple uses of agent capabilities, such as making a purchase, issuing a refund, or making changes to a contract, may have monetary consequences in case of mistakes or manipulation. We introduce EconSecBench, a benchmark of 48 scenarios to test the ability of LLM-based agents to complete economically consequential business requests, both benign and adversarial. We conduct an extensive empirical study evaluating 10 different language models across all scenarios and settings (for a total of 2,880 agent-environment episodes). We find that all ten models incur losses when subject to adversarial business interactions, with loss rates ranging from 5.6% to 74.3%, while nine models incur economic loss even in genuine settings. Together, our results highlight the importance of studying the economic security of business agents as a distinct challenge, involving both failure to suc

---

### [73] When Does Iterative Self-Correction Improve LLM Reasoning? A Structured Review of Feedback, Verification, and Failure Modes

**链接**: https://scholar.google.com/scholar_url?url=https://journals.zeuspress.org/index.php/CAI/article/download/2015/1811&hl=zh-CN&sa=X&d=2006915050913672319&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv5GXLknU4voQjP2ZzVkYtI5&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=5&folt=kw-top
**作者**: Y Du - Computers and Artificial Intelligence, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Useful feedback may matter more to successful self-correction in large language models (LLMs) than another reasoning pass alone. A changed answer does not, by itself, show that the model has identified an error. This structured critical review

---

### [74] Two-Timescale Mobility-Aware Module Placement for LLM Serving in Vehicular Edge Networks

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11828129/&hl=zh-CN&sa=X&d=6770767697963188657&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv4HAsMtbEWDTnUf9cM2Yi_N&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=2&folt=kw-top
**作者**: L Zhang, H Guo, S Wang, Y Xun - IEEE Internet of Things Journal, 2026
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Connected and autonomous vehicles increasingly rely on large-model services for perception, reasoning, interaction, and driving assistance. Vehicular edge computing supports these services by deploying reusable model modules at

---

### [75] MARS-Agent: A Multi Agent Reasoning System with LLM -based Hypothesis Deliberation for Aerial Scene Recognition

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/4609443/4609444/11825353.pdf&hl=zh-CN&sa=X&d=8851899075637731110&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv7ebmuulILLnPxn9X8bJeQB&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=4&folt=kw-top
**作者**: MJ Abbas, MA Khan, J Li, M Alhefdi, S Ayouni, J Shin… - IEEE Journal of Selected … 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> LLM -… - LLM Projection: Each agent projects its assigned scale-specific visual input into the LLM embedding space through a unique trainable projection. Blackboard Read Projection: The agent projects accumulated evidence stored in the

---

### [76] LLM Capability Is Not a Scalar: Measuring the Shape of Reasoning-Model Behavior with Path Consistency and Sampling Fingerprints

**链接**: https://arxiv.org/abs/2612.12138
**作者**: Akash Bonagiri, Clara Ogus, Saee Patil, Vincent Xayasak, Varsha Sivaprakash, Angelina Lai 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reasoning models are compared almost entirely by a single accuracy number, typically Pass@1 on a benchmark. But this number is a lossy projection: it collapses how a model produces an answer down to whether its first attempt is correct, discarding information that bears directly on deployment. We show that this lost structure is real by holding accuracy fixed and asking what still varies: two models with nearly identical Pass@1 can differ sharply in how consistently they reason across repeated attempts, and in how their accuracy scales as attempts accumulate. We introduce two complementary instruments for measuring it. Reasoning Path Consistency (RPC) quantifies how similar a model's reasoning paths are across repeated attempts, along lexical, structural, and semantic axes, with preliminary human-alignment evidence for its semantic variant. Parametric Sampling Fingerprints (PSF) fit a three-parameter curve to a model's Pass@k trajectory, summarizing how its accuracy grows with addition

---

### [77] Plausible but Ungrounded: Etiology, Detection and Verification Limits of LLM Hallucination

**链接**: https://arxiv.org/abs/2611.39468
**作者**: Hillsea Rana, Amit Bhola, Piyush Singh, Yash Kumar
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [78] LED-ML: Causal Lens of Layer-wise Energy Dissipation in LLM

**链接**: https://arxiv.org/abs/2612.11729
**作者**: Sudharsan Vijayaraghavan
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper presents an observability mechanism for LLM internals that simultaneously captures forward activations and Vector-Jacobian Products (VJPs) of target output logits. It provides lightweight, hook based implementation designed to extract runtime tensors and target gradients safely across layers. A down-sampled subset of these captured tensors are rendered into text based visual maps and Graphics Interchange Format(GIF) animations. This framework provides an illustrative and intuitive interface for analyzing the internal states and semantic interpretations of deep models, enabling architecture debugging, training diagnostics, and dynamic routing.

---

### [79] Agentic Text-Guided Object Counting and Detection

**链接**: https://arxiv.org/abs/2612.13047
**作者**: Niki Amini-Naieni, Ivana Kaji\'c
**来源**: cs.CV cs.AI
**匹配关键词**: Large Language Model, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Counting and detecting any object in images specified by text is important for applications ranging from cell counting in medicine to wildlife monitoring in ecology. Currently, the leading approach to this task is to use specialist open-world counting models, designed and trained explicitly for counting and detection. However, such Specialist Counters lack reasoning capabilities, work best when they are prompted with visual exemplars in addition to text, and are sensitive to their hyperparameter settings. To address these limitations, we propose Counting Agent, an approach that pairs a Multi-Modal Large Language Model (MLLM) with a Specialist Counter. The MLLM guides image enhancement and selects prompts and thresholds for the counter, verifying each step, and then diagnoses the counter's failure modes and corrects them by revising these inputs or editing the predicted bounding boxes. Across six counting and detection benchmarks, Counting Agent outperforms its Specialist Counter, and i

---

### [80] DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs

**链接**: https://arxiv.org/abs/2612.12067
**作者**: Hannah Sansford, Peter A. Devine, Nick Ryan, Ben Sirb, Alex Chiocchi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many enterprise workflows apply the same procedure at scale, and at each juncture within a procedure, decisions are made about which path to follow. Large language model (LLM) agents generate text at every step, which can be costly, and recent methods that provide procedural guidance to the model increase cost further. Moreover, this guidance-based approach does not ensure that procedural steps are enforced. We introduce DeciderGraph, a framework which executes a given procedural graph with a small decision model. The graph determines which actions are permitted, and the model acts as a classifier, choosing from the options specified for each question. Across two benchmarks, generative LLM baselines incur 9--170 times the inference cost per correct answer of DeciderGraph with the 9B-parameter Elephant-1. Additionally, we demonstrate that, depending on the workflow, LoRA adaptation of the decision model or selective escalation to a reasoning model can increase accuracy further, while ke

---

### [81] ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching

**链接**: https://arxiv.org/abs/2612.12987
**作者**: Taoran Fu, Ziqian Wang, Shugong Xu
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive LLM agents decode one action at a time, yet their next-token objective never asks the representation to encode whether future actions remain feasible. The result is action myopia: agents walk into irreversible dead ends on tasks that demand lookahead. Diffusion language models owe part of their planning advantage to jointly predicting future tokens, and ForeAct brings this joint prediction into agent training at action granularity, without test-time search. Two objectives act on lightweight heads attached to action-boundary states. Latent Future-Action Prediction forecasts distributions over future action sketches estimated from offline teacher continuations, while Plan-Consistency Regularization keeps successive forecasts consistent as the environment branches. The heads are removed at deployment, leaving the unchanged single-pass ReAct loop. Finetuned separately on $\tau^2$-Bench Airline and Retail, AppWorld, and SWE-bench Verified, ForeAct improves macro-average succe

---

### [82] FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development

**链接**: https://arxiv.org/abs/2612.06918
**作者**: Duo An, Lei Bai, Mingchen Chen, Yongxing Dai, Guoping Fan, Qiang Gao 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [83] Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

**链接**: https://arxiv.org/abs/2612.07857
**作者**: Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
**来源**: cs.CR cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [84] An Agile LLM ‐Driven Human–Robot Collaboration Framework for Industrial Disassembly Enhanced by Agentic Reasoning–Guided RAG

**链接**: https://scholar.google.com/scholar_url?url=https://asme.onlinelibrary.wiley.com/doi/abs/10.1002/jcis.70006&hl=zh-CN&sa=X&d=16480078374985194149&ei=A3kZa5mQHJTGieoP47C4gAY&scisig=AIL1Nv4f5B4G9wOwW7AqSI371cX1&oi=scholaralrt&hist=F21tmVgAAAAJ:10503022509620818264:AIL1Nv54qJgw9jCiGIOVcdDlgt0k&html=&pos=7&folt=kw-top
**作者**: C Liu, T Zhang, G Qiu, Y Chen, Q Zhou, Y Bi - Journal of Computing and Information … 等 (7 人)
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> To address the issue, this article presents a novel LLM -driven HRC framework for industrial … provide LLM with task allocation strategy, disassembly priority, and safety monitoring protocol, enabling accurate domain knowledge embedding. The

---

### [85] Decomposing Where IC3 Gets Stuck with LLM Agents for Hardware Model Checking

**链接**: https://arxiv.org/abs/2612.11771
**作者**: Hongtai Zhu, Runxuan Fang, Yechuan Xia, Jianshuo Xu, Jianwen Li, Geguang Pu
**来源**: cs.AI cs.LO cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> IC3 often gets stuck at one frame. We present CLAD (Checker Locates, Agent Decomposes), in which IC3 locates the proof gap where it gets stuck. An LLM agent infers the design semantics from the RTL code and decomposes this proof gap into auxiliary properties. These auxiliaries guide the search of IC3 so that it makes progress again. In our experiments, CLAD formally proves all 66 properties of two RISC-V processors that the IC3 engine of the state-of-the-art model checker rIC3 cannot prove within 5 hours. With proof reuse across properties, CLAD proves all 37 PicoRV32 properties with either GPT-6.1 Sol or DeepSeek-V4.1-Flash, taking 3.7 and 8.7 minutes per property on average, respectively.

---

### [86] OfficeRL: Training Office-Editing Agents via Verified Task Synthesis

**链接**: https://arxiv.org/abs/2612.13448
**作者**: Mingxuan Li, Jingbo Zhou, Le Zhang, Dejing Dou, Hua Wu
**来源**: cs.AI cs.CL cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents show promise for improving productivity in knowledge work, where editing documents, spreadsheets, and presentations is a routine activity. Prior work has focused largely on application-specific tasks such as generating slides and performing spreadsheet calculations. How to systematically train agents through reinforcement learning (RL) to make precise, user-specified edit actions across applications remains underexplored. A central challenge is to translate the intended effects of diverse Office operations into conditions that can be verified reliably in the saved file. We present OfficeRL, to our knowledge the first open RL environment for training Office-editing agents with verifiable rewards across Word, Excel, and PowerPoint. We unify editing tasks across the three applications by encoding the expected effects of Office operations as 675 executable rules over Office Open XML (OOXML) files. Then we use a synthesis pipeline that combines rules to cre

---

### [87] Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents

**链接**: https://arxiv.org/abs/2612.11787
**作者**: Munireach Nannory, Stephen Puplampu, Sheryl Sanchez, Oliver Winkler, Vivek Chawla, Sergei Kalinin 等 (8 人)
**来源**: cs.RO cond-mat.mtrl-sci cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-driving laboratories are transforming chemistry and materials synthesis, yet mechanical testing, which tells whether a candidate material is worth pursuing, still waits for a person at the instrument: many commercial nanoindenters are operated mainly through closed graphical interfaces. Here we show that a team of AI agents can run such an instrument on its own, without any vendor programming interface, by driving its operator software through an allow-listed command layer. From a plain-English objective, a language model compiles machine-checkable goals, a vision-language agent reads the live microstructure, a Gaussian-process surrogate decides where to indent next, and a deterministic rule engine alone decides whether to continue. With a single authorization, the operator handed over the instrument for three hours. Working blind to the specimen's composition, the agents steered the indenter about 200 micrometers into an unexplored region and reached the hardest, stiffest phase t

---

### [88] Quality-Aware Fragile Watermarking for Tamper-Sensitive Verification of LLM Outputs

**链接**: https://arxiv.org/abs/2612.09855
**作者**: Zheng Chen, Zhirui Wang
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] Errors Cascade but Answers Survive: Self-Exciting Error Dynamics in Mathematical Chain-of-Thought Reasoning

**链接**: https://arxiv.org/abs/2612.11852
**作者**: Raj Firke, Dipesh Walte
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chain-of-thought (CoT) prompting treats each reasoning step as causally building on the last, yet the statistical structure of step-level errors remains uncharacterized. We adopt an AR(1) autoregressive framework to quantify step-level error dependence and show that errors in CoT are self-exciting: an error at step t increases the probability of error at step t+1 by 1.4-3.0x across individual models (within-chain permutation test controlling for problem difficulty, p < 2x10^-4), with the AR(1) model outperforming both independent baselines and Hawkes process formulations. This replicates across five architectures (3B-46B), three reasoning benchmarks (mathematical and logical), two decoding strategies, and is independently confirmed on PRM800K human-annotated data (R = 3.2x, p < 10^-249; no LLM judge). A controlled error-injection experiment (499 paired chains, six architectures including frontier APIs) shows that a single corrupted arithmetic step increases downstream error rates by 1.

---

### [90] Kinex: One Self-Improving Agent for Every Robot

**链接**: https://arxiv.org/abs/2612.12448
**作者**: Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, Huijie Tang, Yuyang Zhang 等 (9 人)
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools that cannot accumulate experience. We present the Kinex agent, which equips any foundation model with a general and self-improving robotics harness, allowing it to operate across diverse robot morphologies in both simulation and the real world. Kinex structures robot control into three layers, comprising a Device layer of modular ROS 2 interfaces, an Execution layer orchestrating them via Python asyncio over a persistent runtime with a unified world clock for sim-to-real alignment, and a Skill layer of progressively disclosed procedural guidance. Beyond interactive control, Kinex supports two self-improving deployment modes: Code-as-Policy distills a standalone task program that runs with zero LLM calls, while C

---

### [91] SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking

**链接**: https://arxiv.org/abs/2612.12969
**作者**: Yichen Sun, Qirui Liu, Yan Wang, Xuekun Zhang, Jianan Lin, Linbo Jiang 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> On-policy distillation (OPD) has emerged as an effective paradigm for large language model fine-tuning, delivering substantial gains on Web-oriented tasks such as knowledge-intensive question answering and agentic Web interaction. However, we find that OPD can cause safety degradation: initially aligned models become substantially more compliant with harmful queries, even when trained on benign task data. Existing safety-preserving methods have primarily been developed for supervised fine-tuning (SFT), where similar safety degradation has been observed. We demonstrate that directly adapting representative methods to OPD provides limited safety protection or sacrifices downstream utility, mainly due to the shift from token-likelihood optimization on fixed demonstrations in SFT to teacher-student distribution matching along student-generated trajectories in OPD. To address this challenge, we propose Safety-Preserving On-Policy Distillation (SP-OPD), which uses a safety reference objectiv

---

### [92] A Large-Scale Characterization of Human-Driven Agentic Workloads

**链接**: https://arxiv.org/abs/2612.11778
**作者**: William Nixon, Muxin Tian, Yunjia Zheng, Haryadi S. Gunawi, Juncheng Yang
**来源**: cs.NI cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are becoming a rapidly growing source of LLM inference traffic, yet their workload characteristics remain poorly understood. Existing workload studies primarily focus on general LLM traffic, thus providing limited insight into the behavior of agentic workloads. In this work, we aim to bridge this gap by studying 3.7 months of production traffic from FreeInference, spanning 209B input tokens and 12K sessions across 13 agent harnesses, revealing workload properties hidden through traditional request-centric studies of LLM serving. Our analysis shows that most agentic sessions are long-lived, consisting of bursts of LLM-tool loops separated by long user idle periods. Contexts grow substantially but are mostly cached, while outputs remain short, causing cache reads to dominate token volume and API cost. Active session latency is dominated by tool execution, yet tool parallelism remains uncommon. Prefix reuse is disrupted by long user idle periods and context mutations perform

---

### [93] Vista: A Detect-then-Verify Framework for Zero-Shot Multivariate Time Series Anomaly Detection

**链接**: https://arxiv.org/abs/2612.12423
**作者**: Yichun Wang, Minghua Ma, Hang Dong, Qingwei Lin, Yingnong Dang, Dongmei Zhang 等 (9 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multivariate time series are central to cloud monitoring and industrial telemetry, where anomalies signal service degradation or equipment faults while target-domain labels remain scarce at deployment. Label-free statistical detectors scan long streams quickly, yet their raw anomaly scores cannot be calibrated reliably across unknown fault types and leave event boundaries and affected channels unresolved. Recent LLM detectors offer a zero-shot alternative, yet prompting over long, mostly normal streams forces global search for rare events; scanning channels independently also misses correlation breaks and causes LLM calls to scale with channel count. We present Vista (Verifiable Inspection of Statistical TimeSeries Anomalies), a training-free detect-then-verify framework that separates high-recall statistical screening from LLM verification grounded in local and cross-channel evidence. Stage 1 runs a fixed statistical detector bank to propose structured anomaly claims and merges relate

---

### [94] SimNet++: From Real Captures to Physically Interactive Worlds

**链接**: https://arxiv.org/abs/2612.13621
**作者**: Quan Meng, Snehal Jauhri, Angela Dai
**来源**: cs.CV cs.GR cs.LG cs.RO
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions. Reconstructing these scenes requires recovering the detailed geometry as well as physical structure reflecting these complex arrangements in these real observations. We introduce SimNet++, a dataset reconstructed from all 1006 ScanNet++ scenes as physically interactive twins, with instance, part, articulation, material, and physical property annotations. From a multi-view image capture of a scene, we reconstruct it as an editable, part-based scene program. The scene programs are constructed by multimodal LLM agents orchestrated to create reusable part-based object programs specifying objects, parts, joints, and physical properties. To achieve accurate alignment to the real observations, we introduce a part-aware geometric alignment to fit rigid alignment, joint states, and local nonrigid corrections. To produce physically interactive reconstructions, w

---

### [95] EnMem: Experience as Intuitive Encoder Memory

**链接**: https://arxiv.org/abs/2612.13219
**作者**: Tianyi Li, Wenxuan Dong, Nan Wang, Donger Luo, Xinyun Zhang, Hao Geng
**来源**: cs.AI cs.AR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents can retrieve rules or query generative memory models, yet still lack fast, internalized intuition for real-time action. Simply training experience into weights fails when rules shift conditionally: old habits are hard to erase, and continual updates turn overconfident or unstable. To separate rule editing from fast execution, we introduce EnMem (Experience as Intuitive Encoder Memory). EnMem marks invalid records inactive in an auditable Explicit Bank and periodically compiles active experience into a 435M cross-encoder with Brier training, flushing transient patches. In 20-39 ms with zero output tokens, one encoder supports local tool gating with any System 2 LLM and closed-loop candidate ranking. Across five runs under conditional policy shifts, EnMem leads mixed accuracy (89.5%) and selective coverage (91.8%), improves retention over naive fine-tuning (92.6% vs. 90.5%), curbs variance, and ports across five LLMs. On 15,274 lithography trials, it beats neural and tree surr

---

### [96] AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing

**链接**: https://arxiv.org/abs/2612.12289
**作者**: Jason Chen, Toan Nguyen, Yue Wang, Daniel Seita
**来源**: cs.RO cs.CV cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training. Editing the weights does not require GPU training, the original training data, or its training pipeline. Since each edit is derived by reasoning about how the network controls the robot, editing weights enables a greater understanding of the policy rather than treating it as a black box. AgentMimic leverages a closed loop of four frontier LLM agents. A network agent inspects the pretrained policy and identifies which weights or layers to modify and whether additional layers are needed. A study agent investigates different parts of the network in simulation to find how the model's internal features control t

---

### [97] A dataset of phishing and legitimate emails with human classification judgments and psychometric profiles

**链接**: https://arxiv.org/abs/2612.13187
**作者**: Giuseppe Desolda, Andrea Esposito (WIMMICS), Francesco Greco, Cesare Tucci
**来源**: cs.CR cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This Data Descriptor documents a dataset that links simulated email messages, individual psychometric characteristics relevant to phishing susceptibility (i.e., personality traits, emotional intelligence traits, susceptibility to persuasion dimensions), and their phishing-recognition responses. In particular, this corpus contains 36 English-language emails, evenly split between phishing and legitimate messages, covering six communication topics, and three intended difficulty levels. The 143-column email matrix comprises eight experimental metadata fields (including the HTML content), four stimulus-design descriptors, 81 deterministic characteristics, 27 content and presentation cues directly coded during corpus preparation, and 23 contextual semantic descriptors for which three LLM readings per email are documented. Inter-annotator reliability is assessed separately for the 23 semantic descriptors using two recorded reviewer-rating series and their adjudicated consensus values. An onli

---

### [98] Out of One, Many? A Logistic Regression Passes the Same Test

**链接**: https://arxiv.org/abs/2612.12946
**作者**: Swaroop Panda
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Argyle et al. (2023) showed that GPT-3, conditioned on the backstories of real survey respondents, reproduces the pattern of associations in the American National Election Studies, and called this property algorithmic fidelity. Their evidence underpins the use of LLM "silicon samples" across the social sciences. We re-analyse their public replication data without running any language model. First, we reproduce their published results. Second, a multinomial logistic regression that samples from its predicted probabilities passes their main pattern correspondence test 3.3 times more closely than GPT-3 (mean absolute difference in Cramer's V of 0.017 vs. 0.055), and the same regression trained on only about 85 human respondents matches GPT-3. We call this number the human-equivalent sample size. Third, we show why: the test is passed by construction by any calibrated imputation model, and the sampling temperature only moves the generated associations between too strong and too weak, which

---

### [99] Where Decisions End and Generation Begins: Discriminative Decision Primitives for Medical Agents

**链接**: https://arxiv.org/abs/2612.11744
**作者**: Hao Wei, Wenjin Qi, Mengxian He, Minqing Zhang, Linyuan Li, Wu Yuan
**来源**: cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agents built on large language models (LLMs) handle almost every intermediate step by generating text, even when the step only requires a choice among a few options, such as which tool to call, whether the evidence suffices, or whether a drafted action is safe. Each such step pays for the generation and then parses the text back into a choice. We argue that steps of this kind are low-entropy decisions that one model can serve by scoring a list of options supplied at call time and returning a probability for each. We test this in medicine, where we identify nine recurring steps and introduce MedDecisionBench, 18 tracks (9,310 items) covering all nine, and compare Jev, a general discriminative decision model, with gpt-5.6-sol, a frontier generative LLM, over 18,620 decision calls. Jev is statistically equivalent to the LLM on four tracks (three evidence-relation tracks and one relevance track) and significantly ahead on a fifth. Across the 18 tracks it reaches a mean accuracy of 0.758 ag

---

### [100] Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture

**链接**: https://arxiv.org/abs/2612.11820
**作者**: Lucas Zarzeczny
**来源**: cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model proposes any action, a supervisor can decide either to release its current intention, request a revision, or escalate the action to a secondary model. Is it possible for a risk-sensitive reinforcement learning based model to reduce severe failures while preserving successful completions at the same review cost? This study compares a constrained risk-sensitive distributional offline actor-critic (CRDO-AC) with soft actor-critic (SAC). The study collects all three candidate responses from each of the 2,048 synthetic cases. It then trains the controllers on two workflows. Based on the 1,024 cases that were held-out from the two workflows, the CRDO-AC averaged 44.0 severe failures across three seeds, compared with 52.3 for SAC. This is a 15.9% relative reduction. From a statistical point of view, the upper one-sided 95% bound on the paired failure-rate difference is -0.13 percentage points. Eligible completion rises from 40.55% to 42.09%, but the lower bound on 

---

### [101] Constraint Lifecycle Tracking for Multi-Turn Instruction Following in Large Language Models

**链接**: https://arxiv.org/abs/2612.12404
**作者**: Yujie Feng, Yueheng Sun, Wei Yu, Qiyao Peng
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-turn instruction following is essential for reliable LLM-based assistants. However, when user requirements persist, change, or cease to apply across dialogue turns and topics, an assistant must determine which historical constraints remain valid for the current response. Existing methods often rely on concatenated history, retrieved context, or turn-level relations, leaving the validity of historical requirements to implicit model inference. As a result, LLMs may overlook long-distance constraints, incorrectly follow obsolete instructions, or inherit constraints from unrelated topics. We therefore formulate multi-turn instruction following as a constraint lifecycle tracking problem and propose CLIF, a training-free framework that explicitly tracks each constraint's topic scope and lifecycle state, enabling response generation to be guided by the currently applicable constraints. CLIF consists of three key modules: (1) Turn-level Semantic Parsing, which extracts turn-level semanti

---

### [102] DoZero: Tiny Portuguese Embedding Models Trained from Scratch

**链接**: https://arxiv.org/abs/2612.13444
**作者**: Tardelli Ronan Coelho Stekel
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization. Each model is a single mixture-of-experts encoder with two output views: a mean-pooled single vector for classification, clustering and similarity, and 128-dimensional per-token vectors scored with MaxSim (late interaction) for search. Training has two stages. The first distills Qwen3-Embedding-8B into the single vector on 800k decontaminated Portuguese texts. The second trains both views jointly on up to 690k synthetic query-passage pairs written by an LLM and filtered by a teacher round trip, with mined hard negatives and knowledge distillation from a ColBERT teacher. On MTEB-BR, a benchmark of native Brazilian-Portuguese tasks, the 1.5M and 7.5M models reach 48.6 and 50.0 macro when the eight search tasks are routed to the MaxSim view (46.0 and 48.7 with the single vector alone). No model below 97M parameters on the MTEB-BR leaderboard s

---

### [103] Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution

**链接**: https://arxiv.org/abs/2612.12514
**作者**: Hongan Li, Guoqing Xia, Lipeng Ma, Bin Liang, Sihang Jiang, Yanghua Xiao 等 (7 人)
**来源**: cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In multi-agent systems using large language models (LLMs), errors can propagate between agents, making the responsible agent and decisive error step harder to identify. Existing approaches include direct LLM analysis and agentic investigation. Direct analysis may overlook execution context, while agentic investigation needs failure-specific knowledge to select and interpret evidence. To meet this need, experiential learning can derive guidance from past investigations. However, applying it to failure attribution poses two challenges---assessing whether attribution reasoning is sound and identifying how evidence resolves earlier responsibility questions. We propose LEAF (Learning from Evolving Analyses of Failures), which learns reusable attribution guidance from how responsibility judgments and their supporting reasoning evolve through evidence-based review. LEAF compares initial and reviewed analyses to derive experience even when attribution is unchanged. It checks this experience ag

---

### [104] AI-Moderated Patient Interviews at Scale: A New Methodology for Real-World Evidence

**链接**: https://arxiv.org/abs/2612.12747
**作者**: Jonas Witt, Neven Borak, Lorenzo Famiglini, Lev Petrov
**来源**: cs.HC cs.CL cs.CY
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evidence from patients' own words shows how a disease and its treatment affect daily life in ways that clinical records rarely capture. Recruited-panel interviews reach few patients, social media listening does not allow researchers to ask questions and structured patient platforms are built around predefined items. We describe a methodology for collecting longitudinal real-world data through on-demand interviews conducted by a large language model. Patients personalise an AI health companion by telling their story in their own language and receive educational content in return. A mechanism we call the Focus Graph keeps the interview state outside the model and decides what may be asked next and when the interview is complete. A retrospective phase captures the patient's history and a prospective phase follows the journey as new events occur. Narratives are de-identified and converted into a versioned log of events, each linked to the text it was extracted from and results are shared o

---

### [105] Chemical Knowledge Distilled from Language Models Improves Environmental Biodegradability Prediction of Small Molecules

**链接**: https://arxiv.org/abs/2612.13310
**作者**: Maarten R. Dobbelaere, Istvan Lengyel, Christian V. Stevens, Klaus K\"ummerer, Philippe Schwaller, Kevin M. Van Geem
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pharmaceuticals that persist in the environment can harm aquatic and terrestrial life and promote antimicrobial resistance. Designing them to degrade in the environment requires an estimate of biodegradability before synthesis. However, existing in silico tools are not accurate enough. Here, we show that the chemical knowledge of large language models (LLMs) can be transferred into a graph neural network that predicts ready biodegradability in the closed-bottle test (OECD 301D) from molecular structure alone. The network learns to reproduce LLM-written descriptions of 115,000 molecules and is fine-tuned on closed-bottle data of 623 compounds. In cross-validation, the distilled model ranked compounds as well as an LLM prompted directly, with about a third of its false positives. On unseen scaffolds, it recognized 51% of the readily biodegradable compounds, against 37% for a network trained without the descriptions. Of 50 pharmaceuticals excluded from training, it classified 76% correctl

---

### [106] Mechanism-Aware Cognitive Recalibration for Cold-Start Cognitive Diagnosis

**链接**: https://arxiv.org/abs/2612.12637
**作者**: Shanshan Wang, Jiaxin Pang, Xun Yang, Xiaowei Fu, Mengzhu Wang, Xingyi Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cognitive Diagnosis (CD) is crucial for intelligent education, yet the continuous influx of new exercises poses a strict zero-shot exercise cold-start challenge to existing diagnostic systems. Recent methods leverage Large Language Models (LLMs) to bridge this gap, but they remain limited by two diagnostic-specific biases. Consider that each interaction involves two entities, i.e., students and exercises. On the one hand, for the student-side, prematurely converting historical interactions into textual profiles compresses fine-grained continuous cognitive evidence into coarse semantic descriptions. On the other hand, for the exercise-side, directly using LLM-derived representations may introduce surface-similarity bias, where superficial textual cues overshadow the underlying cognitive mechanisms driving student responses. To address these limitations, we propose Mechanism-Aware Cognitive Recalibration (MACR), a behavior-based framework for zero-shot cognitive diagnosis. Firstly, MACR 

---

### [107] Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution

**链接**: https://arxiv.org/abs/2612.12500
**作者**: Rahul Chandelkar
**来源**: cs.AI cs.CR cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM decompiler refiners rewrite noisy static-decompiler pseudocode into cleaner C, yet models trained with supervised cross-entropy or sparse unit tests often fail agreement on verifier-tested behaviour, hallucinate symbols, and silently erase memory-safety vulnerabilities (Crash Absence). We introduce Rosetta, a 3.4B-active rank-32 LoRA family on Inkling-2-Mini (Rosetta, zero-thinking Rosetta-Fast, and an optional blind repair loop Rosetta-Repair on the same weights) trained over free Ghidra 12.2 inputs via four-stage reinforcement learning (GSPO, privileged-teacher Decomp-SDPO, and KL-anchored GSPO) on 5,908 tasks with no duplicate or near-duplicate rows detected by our audit. Every rollout is graded inside a bubblewrap sandbox by a four-gate verifier combining differential fuzzing, AddressSanitizer/UBSan, explicit Crash Parity, behaviour-gated readability, and AST anti-invention checks. On HumanEval-Decompile Track B, Rosetta's output passes the re-execution tests on 85.37% of strip

---

### [108] NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature

**链接**: https://arxiv.org/abs/2612.12791
**作者**: Harshit Kumar and Saptarshi Bej
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The Parkinson's disease (PD) literature is growing faster than any single researcher can read: PubMed indexes more than 150,000 PD publications since 2000, and close to 11,000 appeared in 2025 alone. General-purpose large language models (LLMs) can summarise this literature fluently, but they often produce claims that cannot be traced to a source. We present NeuroLens, an open web workbench that couples a domain-specific retrieval-augmented generation (RAG) pipeline with literature analytics and an evidence-linked paper reader. NeuroLens indexes open-access PD full texts from PubMed Central using section- and table-aware chunking, retrieves evidence with a hybrid of dense vectors (bge-small-en-v1.5 in Qdrant) and BM25 fused with Reciprocal Rank Fusion, and re-scores candidates with an ONNX cross-encoder before a hosted LLM writes a structured answer in which every claim carries a numbered citation. Each citation resolves to the exact source passage, and one click opens the original pap

---

### [109] HybridSR: Efficiently Guiding Search-based Symbolic Regression

**链接**: https://arxiv.org/abs/2612.12051
**作者**: Henrik Voigt, Maurice Wenig, Michael Habeck, Joachim Giesen
**来源**: cs.AI cs.LG cs.NE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Symbolic regression aims to discover mathematical equations from data. While numerous search strategies exist, none is best on every task. Prior attempts to combine strategies rely on rigid, statically configured pipelines. Conversely, recent LLM approaches predominantly generate equations directly. This is computationally expensive and risks recalling memorized formulas rather than discovering them from data. We present HybridSR, a framework that decouples candidate equation search from search orchestration. HybridSR integrates six complementary search strategies, two of them introduced in this work, coupled through a shared archive of equations. It can be deployed as static portfolios, pipelines, or under an adaptive LLM orchestrator. The orchestrator dynamically decides which strategy to run, for what duration, and from which candidate equations to start. Because the search strategies handle the heavy lifting, orchestration remains lightweight. On SRBench and LLM-SRBench, combining 

---

### [110] AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent

**链接**: https://arxiv.org/abs/2612.13684
**作者**: Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu, Luoyuan Zhang 等 (10 人)
**来源**: cs.CL cs.AI cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v

---

### [111] HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control

**链接**: https://arxiv.org/abs/2612.12582
**作者**: ZiYi Dong, Hao Li, Weijian Deng, Yunhe Su, Liang Lin, Pengxu Wei
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM agent is shaped not only by its language model, but also by the harness that runs it: the control logic that decides what context the model sees, which proposed commands are executed, when to call the model again, and when to stop. These decisions are central to long-horizon agent performance, yet existing harnesses are typically hand-engineered or obtained through search over harness programs, and remain fixed after deployment. We introduce HarnessNet, a neural feedback controller that learns the harness while keeping the LLM frozen. At each step, HarnessNet reads the interaction history and emits one executable control: request the LLM, execute a previously proposed command, read an environment output, or finish. Controls can reference earlier replies or observations instead of regenerating them, allowing long outputs to be reused exactly. The controller is first trained to imitate an engineered harness, then improved from task success by comparing multiple attempts on the sam

---

### [112] Auto-Evolved Kits for Nucleic Acid Design

**链接**: https://arxiv.org/abs/2612.13014
**作者**: Amit Kohli, Ishan Dave, Prabhnoor Sodhi, Lakshya A Agrawal, Sidharth Sankhe, Karim Elmaaroufi 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Designing nucleic acids, whether to fold to a particular structure or to bind a target molecule, is a challenging combinatorial search problem. Moreover, validating designs is itself difficult; it often cannot be done in real time and existing validated designs are relatively few. We present auto-evolved kits: libraries of code automatically optimized by an LLM to help an agent solve a task. We use recently developed LLM-driven reflective optimization to evolve kits for nucleic acid design. The resulting kits enable AI agents to outperform state-of-the-art methods in inverse RNA folding, DNA sequence design for transcription factor binding, and antisense oligonucleotide (ASO) drug design. Notably, with kits, we solve the decade-old unsolved Eterna100-V1 inverse folding benchmark and retrospectively rediscover Tofersen, an existing FDA-approved ASO for ALS.

---

### [113] Sync or Sink: Conversational Pace Matching for Human-Robot Collaboration

**链接**: https://arxiv.org/abs/2612.12466
**作者**: Yifan Yin, Binze Li, Shiye Cao, Katherine Guerrerio, Seokhyun Baek, Tianmin Shu 等 (7 人)
**来源**: cs.RO cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversations are intrinsically dynamic: emotions, topics, task needs, and interpersonal relationships continuously change as an interaction unfolds. These changes create shifting communication demands, requiring people to continually adjust how they exchange information. Humans are known to be inherently good at managing conversation. To better understand how people adapt to changing conversational dynamics, we analyze two corpora of collaborative dialogue and characterize conversational pace along three measurable dimensions: speech rate, utterance length, and lexical density. We find that conversational pace varies substantially within conversations and that conversational partners adjust their paces to match each other over the course of the conversation. Inspired by this, we developed an adaptive conversational pace matching policy for an LLM-powered social robot, enabling it to continuously adjust its conversational pace to its partner. We then evaluate the robot in a human-robot

---

### [114] PreReviewBench: Benchmarking LLMs for Editorial Desk Screening in Scholarly Publishing

**链接**: https://arxiv.org/abs/2612.11746
**作者**: Ming Chen, Zhiyuan Ning, Yi Du
**来源**: cs.DL cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Before any reviewer is assigned, a journal editor decides whether a manuscript merits external review. Yet this routine desk screening has no benchmark. We present PreReviewBench, the first controlled benchmark for journal desk screening. Because real desk decisions are confidential, we pair Web of Science papers published in 2025 with journals to construct proxy labels: true matches, within-field caliber surpluses and deficits, and cross-field scope mismatches. The 7,292 balanced paper-journal instances span four broad areas and 58 journals, supporting desk triage, branch-specific assessment (caliber fit or rejection cause), and transfer-journal recommendation. Evaluating four frontier LLM families, we find average triage accuracy of 0.965 on cross-field scope mismatches but only 0.572 on within-field caliber deficits, where blind expert-led review reproduces the triage labels perfectly. Transfer recommendation is weaker still, with the best Hit@1 at just 0.369. Models are also sensit

---

### [115] A Write-Path Reconciliation Leak in Shared Agent Memory

**链接**: https://arxiv.org/abs/2612.12108
**作者**: Fei Wang, Nizar Kadri
**来源**: cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Modern agent frameworks let the model maintain its own memory: on each write, an extractor LLM reconciles the new message against retrieved memories. We show that this write path is an access-control boundary that read-side isolation does not cover. We configure Mem0 2.2.1 as one shared pool with per-user read gating (our construction: we omit Mem0's native per-user id, as its documented shared-namespace mode does). A co-tenant who only writes and reads its own records can then recover other users' private values: a wrong guess about a victim makes the extractor retrieve the victim's record without a read-permission check and reflect its true value into a record the attacker owns. On the real library this happens in $252/270$ wrong-guess writes ($30/30$ targets), provided the victim's stored memory names them. Whether the extractor narrates the retrieved value depends on the model, not its vendor: on the real library Claude Haiku and a current DeepSeek model each leak $252/270$ while g

---

### [116] The Hegel Machine: Epistemic Recursive Self-Improvement Where the History of Assumptions Is the Theory Itself

**链接**: https://arxiv.org/abs/2612.13350
**作者**: Yifan Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Science neither discards refuted theories to keep only the latest winner nor replays raw laboratory logs before every calculation. When an anomaly breaks a law, scientists narrow its domain of validity, keep the older equation where it still holds, and lift shared structure into a broader concept. Continual LLM agents instead sit at two brittle extremes: appending raw history inflates compute and degrades under drift, while flat memory archives lose the causal lineage needed to tell parameter drift from structural failure, upgrade shared abstractions safely, or keep old laws active as fast limiting cases.

---

### [117] Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

**链接**: https://arxiv.org/abs/2612.13678
**作者**: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser
**来源**: cs.CV cs.AI cs.GR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We argue that a control representation should (i) encode multiple factors (such as identity, location, motion, timing, stacking order, and camera movement) in a unified control space that can be used to supervise a video generator, and (ii) be easy for users and LLM agents to author and revise predictably. We introduce Program2Video, which controls video with compact visual programs written in our domain-specific language (DSL), from which a compiler computes the motion. The compiled program is rasterized into a control video that can be previewed and edited before a video model is invoked. Heterogeneous controls compile into one shared vocabulary and can be combined, and users edit the programs

---

### [118] Ermis Voice: Listening and Turn-Boundary Control for CPU-Based Telephone Voice Agents

**链接**: https://arxiv.org/abs/2612.12906
**作者**: Lucas Rafael Stefanel Gris, Frederico Santos De Oliveira, Daniel Casanova, Beatriz Almeida Fel\'icio, Alef Iury Ferreira, Raul C\'esar Reis Mata
**来源**: cs.CL eess.AS
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Running telephone voice agents on commodity CPUs requires resolving most turns locally without a cloud LLM. Because Ermis Voice handles 99.3% of caller turns in its local voice and decision layers -- cutting voice-layer compute cost to US$ 0.0002-0.0014/min on 16-vCPU AMD EPYC Turin servers -- task success is bounded by listening (recognising short answers and dictated data over degraded 8 kHz mu-law lines) and turn-boundary control (not cutting hesitations). Chasing raw response latency undermines both: on human speech (eot-bench), the fastest-deciding profile (latency) closes 45.0% of mid-turn pauses prematurely versus 17.8% for the balanced production default, despite close calibrated latencies and a tie on simulated calls. We evaluate this across 2,039 simulated calls and 1,492 human-recorded samples in Brazilian Portuguese and English. On 240 calls paired with a text oracle, 13% (32/240, 95% CI 9.6-18.2%) failed only with audio versus 2% with perfect text (p < 0.05), while an Engl

---

### [119] Beyond Intelligibility: Minute-Long Lip-to-Speech

**链接**: https://arxiv.org/abs/2612.12748
**作者**: Hayata Yuasa, Hiroki Nishizawa, Hirokatsu Kataoka, Shigeo Morishima
**来源**: cs.CV cs.SD
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Lip-to-speech (L2S), which synthesizes synchronized speech from lip movements, plays a crucial role in assistive communication and audio reconstruction for silent video. While large-scale datasets and generative models have pushed L2S toward lower WER (Word Error Rates) and tighter lip synchronization, evaluation benchmarks remain limited to short utterances and constrained scenarios, obscuring semantic drift and cross-utterance contradictions in longer speech. In practice, however, clear, synchronized audio is insufficient without preserving the speaker's message across continuous speech, making content-level evaluation essential. To address this, we introduce AVOLA-360 (Audio-Visual One-minute Lip-to-speech Assessment), a benchmark of 360 one-minute videos across three scenarios: presentations, monologues, and dialogues. It also defines three content metrics: semantic fidelity, discourse coherence, and linguistic fluency. To improve content quality, we introduce C3LS (Cascaded LLM-In

---

### [120] Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2

**链接**: https://arxiv.org/abs/2612.13614
**作者**: Umair Mehmood Imam (Bineric AI)
**来源**: cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages. On every benchmark we used, it leaks less than GLiNER2 and at most half as much as OpenAI privacy-filter, including on Gretel multilingual and on nor-check, a new Norwegian benchmark. It is not best everywhere: bardsai v3 wins on Gretel English, its own training distribution, and all benchmarks are synthetic. We describe a fair evaluation protocol, report paired confidence intervals, and show where Heimdal still loses.

---

### [121] The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated

**链接**: https://arxiv.org/abs/2612.13623
**作者**: David Hartmann, Anna Ricarda Luther, LK Seiling, Dimitri Staufer, Manuel Tonneau, Jan Batzner
**来源**: cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech. Each score depends on a tool, its version, and its configuration, yet published studies mostly present scores as a property of the text. As Perspective shuts down at the end of 2026 and researchers move to other instruments, we ask under which conditions published results can still be validated. We argue that a score must be identifiable (named at the version, checkpoint, or query date) and reproducible (obtainable again, or archived with its text) before its validity can be assessed. We test these conditions in three studies. First, a census of 8,215 papers with 21,729 instrument uses shows that only 11.3% of uses are identifiable and 6.8% also report the configuration needed to reproduce them; excluding in-house models, only 24% are identifiable. Second, rescoring 52 datasets with arch

---

### [122] Architecture-aware Kimi Delta Attention Inference on AMX CPUs

**链接**: https://arxiv.org/abs/2612.12960
**作者**: Yukun Zhou and Yiming Qiao and Guangxin He
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Contemporary CPUs equipped with Intel Advanced Matrix Extensions (AMX) bring substantial matrix compute to LLM inference, while Kimi Delta Attention (KDA), a delta-rule linear-attention mechanism, is rapidly gaining adoption in production models. Yet existing KDA inference kernels target GPUs exclusively, and directly porting GPU kernel designs onto AMX CPUs suffers severe latency overhead across both prefill and decode. Through analytical modeling and profiling, we identify three GPU-to-CPU architectural inversions behind this gap: a prefill compute tax from explicit matrix inversion, a prefill memory tax from off-chip inter-chunk staging, and a decode barrier tax from intra-head slicing. Therefore, we redesign KDA inference kernels for AMX CPUs around whole-head locality in each core's private L2 cache, combining head-owned chunk-serial recurrence and sync-free value-dimension parallelism for prefill with fused sequential whole-head execution for decode. On Kimi Linear 48B-A3B across

---

### [123] Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents

**链接**: https://arxiv.org/abs/2612.12523
**作者**: Hemanth HM
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Attaching large Model Context Protocol (MCP) or SDK tool catalogs (60-443+ schemas) directly to LLM agents inflates prompt length by up to 124k tokens per request, collapses tool selection accuracy on compact local models, and can break provider prefix caching when mutated per turn. We present Tool-Prune (v0.4.0), an open-source JavaScript and Python library for calibrated tool selection and schema pruning unifying three execution tiers: (1) TurboQuant, a zero-dependency offline 1024-dimensional retriever combining schema-weighted feature extraction, corpus-IDF Count-Sketch, Fast Walsh-Hadamard rotation, 4-bit symmetric PolarQuant, and 1024-bit branchless SWAR Quantized Johnson-Lindenstrauss (QJL) residual correction (0.040 ms in Rust SIMD, 0.106 ms in pure JS, 0.93-1.45 ms in pure Python on 100 tools); (2) pluggable on-device WebGPU/WASM decision models (webml-kit); and (3) cloud TypeSafe System One (Jev) with calibrated choice probabilities and two-stage TurboQuant Top-200 shortlisti

---

### [124] LabEvolve: Evidence-Driven Program Evolution for Quantum Circuit Compilation

**链接**: https://arxiv.org/abs/2612.12168
**作者**: Jinghong Hu, Krishna Upadhyay, Umar Farooq, A.B. Siddique
**来源**: cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many engineering problems, such as quantum circuit compilation, require a program that solves unseen instances within a time limit. Program evolution with large language models (LLMs) can find such programs, but most existing frameworks have three limitations. First, they choose edits based on evaluation results, without measuring why a program falls short. Second, they keep new programs with higher mean scores even when the difference is not statistically significant. Third, they keep the same search strategy when progress stalls. We present LabEvolve, an evidence-driven framework organized like a research laboratory with three roles that base their decisions on diagnostic measurements and statistical tests. An LLM director plans next steps from measurements of the best programs. LLM researchers implement each idea and test it in their own experiments. A rule-based controller replaces a program only with one that passes a paired statistical test. When search stalls, the controller sta

---

### [125] Do AI Reviewers Converge? Diversity Collapse in Model-Generated Peer Review

**链接**: https://arxiv.org/abs/2612.12922
**作者**: Xuzhe Hou, Shengxin Zhang, Riley Stacy, Emily Black, Varun Chandrasekaran
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to generate or assist reviews. This raises the risk of generative monoculture, where models converge on homogeneous judgments and language patterns, limiting the novelty of scientific progress. We study this phenomenon over 1,943 human reviews from 509 ICLR papers with 10,172 reviews generated by five state-of-the-art LLMs under multiple prompting strategies. We evaluate human and LLM review diversity across several dimensions, including praise-to-critique balance and semantic similarity. Across metrics, LLM-generated reviews exhibit systematic convergence: for example, they are substantially more praise-heavy, and more semantically similar across unrelated papers, suggesting a lack of paper-specific feedback. Specialized review agents reduce---but do not eliminate---these effects. Our work demonstrates the risk of introducing epistemic monoculture into peer review and develops methods to measure it. If left unchecked, this monoculture

---

### [126] From Chatbots to Traffic Controllers: The Evolution of Large Language Models in Transportation Systems Management and Operations

**链接**: https://arxiv.org/abs/2612.12036
**作者**: Iman Reihanian, Yunfei Hou, Guoyuan Wu
**来源**: cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are entering transportation along a trajectory from human-facing interfaces toward operational decision support - a shift that changes the safety, latency, and governance requirements at each step. This narrative review deliberately re-centers the LLM-in-transportation conversation from the autonomous-vehicle research agenda onto the infrastructure-operator perspective: traffic-management workflows, signal operations, incident management, and freeway operations where public-sector accountability and fail-safe defaults - not vehicle perception or control - are the binding constraints. We propose a three-role taxonomy - Chatbot, Predictor, and Controller - organized by depth of operational coupling rather than by task domain, and argue that each role is governed by a distinct safety doctrine (epistemic, calibration, and operational safety, respectively) requiring different verification approaches. Across 66 reviewed studies, three structural tensions recur: probabil

---

### [127] Mathematics as a Search Space: Discovering Algorithms for Visual Token Reduction

**链接**: https://arxiv.org/abs/2612.13312
**作者**: Jun Ling, Xuzheng Yang, Meiling Tao, Peng Wang, Yang Yang, Heng Tao Shen
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a vision-language model receives only a small fraction of an image's visual tokens, its performance depends on what information the selected subset preserves. Mutation-based LLM search improves existing selectors through evaluation feedback, but what the subset should preserve and which mathematical operations might serve that objective often remain implicit. To make these choices explicit, we propose AI-Math-AI, whose factorized search space pairs a mathematical formulation specifying what to preserve with a mathematical tool for deriving a selection rule. In each search attempt, an LLM derives and implements a selector using mathematical knowledge retrieved for the selected tool. Given the same number of search attempts, AI-Math-AI exceeded the strongest mutation-based baseline by 9.1 percentage points in accuracy. Its high-performing selectors spanned five mechanisms, whereas the baseline's used only one. We further evaluated three vision-only selectors from the broader search 

---

### [128] NL2FullStack: Evaluating Data Modeling and Full-Stack Application Generation from Natural Language

**链接**: https://arxiv.org/abs/2612.11756
**作者**: Brent Friedman, Abhiram Chundru, Arya Forutanpour, Yifan Wang
**来源**: cs.DB cs.AI cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents can now build database-backed applications from written specifications. Existing benchmarks, however, grade either user-visible workflows or schema resemblance to a reference, leaving business logic and data integrity untested. We present NL2FullStack, a benchmark for data modeling and full-stack application generation from natural language. Given a business brief and an engineering contract, an agent must build a bootable Node/Express application on PostgreSQL whose backend implements the required workflows and whose database enforces the stated rules. Grading is deterministic, uses no LLM judge, and runs in three tiers covering database integrity, backend business logic, and interface wiring. Across 89 tasks with five attempts each, pass rates range from 33.5% (DeepSeek V4 Pro) to 67.6% (Claude Opus 4.8). Every model passes the database tier on 87-96% of attempts and the top three pass the interface tier on 89-93%. The separation of model performance comes from the back

---

### [129] Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities

**链接**: https://arxiv.org/abs/2612.12438
**作者**: Gianluca Martino, Zhe Zhang, Zihan Zhu, Ryan Roussel, Zack Buschmann, Sean Gasiorowski 等 (10 人)
**来源**: physics.acc-ph cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large experimental facilities, such as particle accelerators. At accelerators, online optimizers are available in many control rooms and have been demonstrated on well-defined tuning problems. But the work around each run is still manual. An operator judges the machine state, chooses the task, sets variables, constraints, algorithm and hyperparameters, and decides what to do with the result. So these tools are used less than they could be. We call this the "orchestration gap." We close it by giving these decisions to an agent built with the Osprey framework, in which a large language model calls tools. The agent drives optimizers, and an operator approves each plan first. We tested the same software stack on a different task at each of three facilities. At LCLS, the agent chose algorithms and hyperparameters and extended the tuning step by step to q

---

### [130] MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory

**链接**: https://arxiv.org/abs/2612.12621
**作者**: Jianhao Chen and Shiqin Wang and Haoyang Chen and Jiawei Chen and Jianjie Huang and Tieyun Qian
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Memory-augmented large language model agents place retrieved histories directly into the generation context. Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-relative directional exposure of the exact selected memory pack uncharacterized. We introduce MADE (Memory Audit of Directional Exposure), a pre-generation auditing framework that separates relevance, declared targets, provenance, and rendering order while reporting complementary vector, scalar, and non-canceling exposure summaries. These summaries support context inspection and cost-explicit comparison of feasible memory packs before generation. Across ten Schwartz values, controlled interventions produce a 2.88-point supporting-opposing gap and an eleven-level dose-response slope of 1.83. Under matched retrieval score, source, token count, and pair constraints, aligned packs scored 0.44 points above opposed packs. Dimension-wise analyses show that response changes are co

---

### [131] Text2Flowsheet: Generating DWSIM-Ready Flowsheets from Natural Language Descriptions

**链接**: https://arxiv.org/abs/2612.11849
**作者**: Suparshva Jain, Shubham Paliwal, Arushi Jain, Amit Sangroya, Monika Sharma
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Transforming natural language process descriptions into process flow diagrams (PFDs) can streamline engineering workflows, reduce design errors, and accelerate early-stage process development. We present \textit{Text2Flowsheet}, an interactive system that converts textual process specifications into DWSIM-compatible flowsheets, enabling seamless integration with simulation environments for further analysis. Given a process description, the system generates a structured flowsheet in which unit operations are connected via material streams, forming a simulation-ready process representation. Text2Flowsheet leverages a stepwise LLM-driven workflow combined with validation mechanisms to ensure structural consistency and simulator compatibility. We evaluate the system using structural similarity metrics and DWSIM import success rates, demonstrating robust performance across processes of varying complexity and showing that structured generation with validation improves usability over zero-sho

---

### [132] Towards Scalable Speech Quality Assessment with Natural Language Reasoning and Descriptions

**链接**: https://arxiv.org/abs/2612.12166
**作者**: Yijie Li, Xinyu Liang, Pol Grau Jurado, Fredrik Cumlin, Christoffer Ottersten, Victor Ungureanu 等 (8 人)
**来源**: eess.AS cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Descriptive speech quality assessment (SQA) bridges numerical ratings with natural-language reasoning but is severely constrained by the cost of human annotation. To overcome this scalability limit, we introduce an automated dataset construction framework, leveraging controlled synthetic degradations, multi-dimensional pseudo-labeling via pretrained SQA models, and LLM-driven text generation. Using this framework, we create AutoSQA-1k, a 1,000-hour multilingual dataset comprising 246k speech clips. We validate this dataset by fine-tuning a large audio language model and compare it against the human-annotated QualiSpeech baseline. Results show that training on AutoSQA-1k yields absolute Pearson correlation coefficient (PCC) gains of 0.055 to 0.312 across six unseen human-rated datasets. Further, our experiments suggest improvement in noise and distortion detection, as well as interval of occurrence.

---

### [133] RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection

**链接**: https://arxiv.org/abs/2612.12649
**作者**: Kunjie Qian, Hui Ma, Xiaodong Zhang, Jinpeng Hu, and Zenglin Shi
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational stance detection (CSD) remains challenging as targets are often referenced indirectly, while stances are implicitly conveyed through contextual and pragmatic cues across multiple conversational turns. Although the Chain-of-Thought (CoT) prompt enables large language models (LLMs) to perform multi-step reasoning, unconstrained reasoning may fail to follow the structured decision process required by CSD. Moreover, explicit rationale generation incurs substantial inference overhead. To this end, we propose RADI, a Reasoning Anchor guided implicit CoT DIstillation framework for CSD. We first design a structured CoT prompt that decomposes CSD into three reasoning stages to guide a teacher LLM in producing task-aligned rationales. From quality-filtered teacher outputs, we extract hidden states at the boundaries of the three reasoning stages and the final answer position as four compact reasoning anchors. We then align these anchors with progressively deeper student layers, tra

---

### [134] A standardized schema for automated meta-analysis of white-matter tracts literature

**链接**: https://arxiv.org/abs/2612.13658
**作者**: Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli
**来源**: q-bio.NC cs.CL q-bio.QM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and is vital for understanding development, aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major WM tracts across individuals. However, rapid literature growth and a lack of standardized reporting hinder automated information extraction. To address this, we developed a schema-based, LLM-driven WM extraction framework featuring a harmonized tract vocabulary derived from atlases, pipelines (e.g., TractSeg), and biomedical ontologies (Uberon, SNOMED CT). Evaluated on a manually annotated dataset of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by up to 18% across four of five LLMs (all q < 0.001). This demonstrates that vocabulary-guided LLM extraction can scale WM research synthesis, advancing large-scale meta-analysis.

---

### [135] Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings

**链接**: https://arxiv.org/abs/2612.13575
**作者**: David Tarjan
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on. Structures that allow parameters to be off-loaded from accelerator memory are thus valuable and have been extensively studied. Among these, the work on adding embeddings to modern LLM architectures has reached production models. Here we introduce N-gram PLE, a per-layer embedding that indexes its tables by local n-grams and reads them through per-layer, context-dependent gates. We show that it is more scalable than prior solutions, raising the 11-task downstream average by 5.4 points over a dense 1B-parameter base model vs. only 0.7 points for an equally sized Engram module. On a 1B MoE model with 4B of tables, N-gram PLE raises the average by 3.5 points vs. 1.3 for Engram with the same table size. Controlled ablations show that three choices matter: reading the tables at many layers, gating them channel by channel with the hidden state, and keying them by n-grams. A prototype ser

---

### [136] Agent-Driven RTL Optimization Under Constrained Interaction: An Evidence-Audited Study of Candidate Evaluation and Physical-Design Outcomes

**链接**: https://arxiv.org/abs/2612.11765
**作者**: Sarthak Bhardwaj
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We report an exploratory study of a locally hosted LLM agent (qwen3-6-35b-lm-studio) asked to rewrite a nine-state FSM to close post-route setup timing in a LibreLane/OpenROAD flow on sky130A. Six runs used three interaction-budget protocols. The study was designed to test whether showing the agent post-route PPA measurements changes its behavior. That treatment was not established: no trajectory contains a post-route measurement, the agent-callable STA tool returns pre-route metrics only, and final post-route results come from an evaluation flow the agent never sees. We therefore make no causal claim about feedback visibility; "visible" and "hidden" are treated as configuration labels, not a controlled contrast. Across six runs, 83 checkpoint records represent 7 unique candidate designs. Three completed post-route evaluation; four failed on interface errors before reaching the flow. The agents made 77 finish calls, and only one run terminated successfully. The three evaluated candidat

---

### [137] Self-training with Pseudo-label Alignment and Label-type Prompting Enhances Mispronunciation Detection and Diagnosis Ability in Multimodal Large Language …

**链接**: https://scholar.google.com/scholar_url?url=https://www1.se.cuhk.edu.hk/~hccl/publications/pub/ncmmsc_st.pdf&hl=zh-CN&sa=X&d=1383743635482750208&ei=A3kZa7zxKZWuieoP4dfy6Ak&scisig=AIL1Nv5LuNNVYmgkUaVMP0uCzXPU&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=1&folt=kw-top
**作者**: H Meng
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> During training final models (model-STs), we instruct the MLLM to precisely predict the sequence [L AH V|V|F] for this pseudo-labeled sample by … During inference, the "Label type" is set to "<Human-labeled pronunciation>" to instruct the

---

### [138] BoxTuning: Object-Aware Visual Prompting for Multimodal Model Fine-Tuning

**链接**: https://scholar.google.com/scholar_url?url=https://openreview.net/pdf%3Fid%3Dq6gwQDgllS&hl=zh-CN&sa=X&d=14183318231184014989&ei=A3kZa7zxKZWuieoP4dfy6Ak&scisig=AIL1Nv4P8OcVs94zDkKxEouZ7upm&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=2&folt=kw-top
**作者**: Z Qian, W Feng, R Han - The Fortieth Annual Conference on Neural Information …
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> • We introduce BoxTuning, a unified object-aware visual prompting framework for video MLLM fine-tuning that integrates colored bounding boxes, trajectory trails, and a compact object legend into a modality-aligned representation. • In BoxTuning, we

---

### [139] RetractBench: Measuring, Explaining, and Repairing Answer Retraction Failures in Streaming Video MLLMs

**链接**: https://arxiv.org/abs/2612.12398
**作者**: Siqing Wu, Yu Wang, Shengjie Zhao
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming video MLLMs can answer while a scene unfolds, but later frames can invalidate an answer that was correct when emitted. Existing benchmarks evaluate the current video state without testing whether a model withdraws its own standing answer. We introduce RetractBench, the first benchmark that evaluates whether a streaming video MLLM retracts its own prior answer while that answer remains readable as a standing commitment. It contains 8,005 items from 6,141 videos and 869.5 hours across nine sources. Overturn items require commitment, correction after invalidating evidence, and persistence, while stable controls penalize unwarranted revision. RetractF1 balances persistent retraction with stable hold. Before intervention, RetractF1 ranges from 0.176 to 0.578 across backbone configurations and streaming systems. Matched replays that vary only the readable answer history show that the retained answer suppresses revision, which reveals self-commitment anchoring. Targeted attention kn

---

### [140] Hierarchical Capability Diagnosis: Threshold-Free Diagnosis of Multimodal LLMs from a Single Image

**链接**: https://arxiv.org/abs/2612.12011
**作者**: Bhrij Patel, Soumya Suvra Ghosal, Ramasuri Narayanam, Ananya Sai, Soumyabrata Pal
**来源**: cs.AI cs.LG
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose Hierarchical Capability Diagnosis (HCD), a novel exploration strategy for diagnosing the visual question answering (VQA) capabilities of multimodal large language models (MLLMs). Given an image and a target MLLM, and with no labeled data, practitioners need to know which questions a target model answers reliably, which only sometimes, and which never. We formalize this problem as capability--reward discovery. It differs from failure discovery, which searches for questions the target gets wrong at one fixed cutoff, by seeking diverse capabilities at every reward level, so the findings do not depend on a chosen threshold. To measure it, we introduce the Reward-Integrated Vendi Score (RIVS), which scores the diversity of the capabilities in the questions found within reward windows, integrated over the whole reward range. To maximize RIVS, HCD grows a tree of capabilities, i.e., the skills a question requires such as counting or reading small text, and uses the target's rewards

---

### [141] REVIVE: REVisable Inference-time Visual Event Memory for Streaming Video Understanding

**链接**: https://arxiv.org/abs/2612.12422
**作者**: Dezhen Wang, Yu Wang
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Streaming video understanding requires models to answer queries at arbitrary times from an ever-growing observed prefix under bounded memory and unknown future queries. Existing training-free controllers limit memory growth by evicting, merging, or summarizing visual tokens, but these irreversible operations prevent later evidence from correcting early event boundaries and linkages. The problem is acute near emerging boundaries, where transient changes, recurring objects, and delayed cues make early assignments uncertain. We call this Premature Memory Commitment (PMC). To address this problem, we propose REVIVE, a training-free controller that represents the history of a frozen MLLM as a versioned, revisable event belief state. A Provisional Event Ledger retains recent evidence for direct querying, while Versioned Event Subspace Memory compresses older evidence into event-local subspaces supporting bounded move, split, merge, and reopen operations. Source-linked boundary witnesses reta

---

### [142] A Comprehensive Survey of Robust Hashing Methods for Zero-Shot Cross-Modal Image-Text

**链接**: https://scholar.google.com/scholar_url?url=https://books.google.com/books%3Fhl%3Dzh-CN%26lr%3D%26id%3D2Ww4EgAAQBAJ%26oi%3Dfnd%26pg%3DPA338%26dq%3DMLLM%26ots%3DDbZNFQWOQJ%26sig%3D7xNpBBWNK68QzVi1xM34qnnY-2Y&hl=zh-CN&sa=X&d=717500853607273623&ei=A3kZa7zxKZWuieoP4dfy6Ak&scisig=AIL1Nv4pHpZHfQMvSqbA5RkqkeJS&oi=scholaralrt&hist=F21tmVgAAAAJ:16615086028366742172:AIL1Nv7ZtfCfVzrJbncruGtkyRGX&html=&pos=0&folt=kw-top
**作者**: J Su¹, L Zhao, X Xu, K Ubul¹ - CCF Xinjiang Computer Conference: 1st CCF Xinjiang …, 2026
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: Google Scholar

**摘要**:

> MLLM -driven modality adaptation has emerged as a new trend: MM1 [12] enhances cross-modal alignment by optimizing image resolution (378× 378) and adopting the C-Abstractor connector; MLLM -I2W [24] leverages MLLM for subject

---

### [143] EndoVLG: Region-to-Region Vision-Language Modeling for Endoscopy Report Generation

**链接**: https://arxiv.org/abs/2612.12749
**作者**: Khanh Truong Long, Tung Nguyen Vu, Cong Nguyen Chi, Trang Mai Xuan
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Gastrointestinal endoscopy is essential for early cancer screening. However, diagnostic reports are still written manually. This is timeconsuming and inconsistent, and busy clinicians often omit clinical detail. Automating report generation with multimodal large language models (MLLMs) is a natural direction, but existing MLLM approaches encode each endoscopic image as a single global feature vector. This dilutes small pathological cues, such as polyps, within surrounding-tissue noise, and it discards the surface-texture and geometric morphology that a professional report requires. We propose EndoVLG to address this gap: an automated endoscopy report generation framework built on a Fine-Grained Region-to-Region mechanism that decomposes each image into three clinically meaningful streams (Global Context, Local Texture, and Geometry) instead of one undifferentiated feature vector, so that overall context and fine lesion detail are both preserved. EndoVLG is trained through a three-stage

---

### [144] Beyond Reconstruction Error: Evaluating Missing-Channel EEG Recovery by Prediction Preservation in Brain-Computer Interfaces

**链接**: https://arxiv.org/abs/2612.12584
**作者**: Jiwoon Lee, Youngshin Kang, Junghwan Lee, Syed Bahauddin Alam, Cheolsoo Park
**来源**: eess.SP cs.LG
**匹配关键词**: EEG, BCI, Brain-Computer Interface
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When electrodes fail after a brain-computer interface (BCI) has been calibrated, the missing electroencephalography (EEG) channels are usually reconstructed so that the decoder can continue to operate, and the reconstruction method is typically chosen by signal error. Whether this choice preserves the decoder's predictions is unclear. We compared spherical-spline interpolation, three models trained for this study (two generative models and the self-attention model SAITS) and the pretrained ZUNA 1.1 model in nine BCI Competition IV Dataset 2a participants and 30 PhysioNet participants, at two channel-loss levels per dataset, with participant-specific Riemannian tangent-space classifiers held fixed. The ranking of methods depended on the criterion. SAITS achieved the lowest missing-channel mean absolute error (MAE) and spherical splines the lowest Frobenius covariance error, whereas all three study-trained models had lower log-Euclidean and affine-invariant Riemannian errors than splines

---

### [145] From Generalization to Adaptation: Rolling-Origin Subject-Specific Continual Learning for EEG Foundation Models

**链接**: https://arxiv.org/abs/2612.12572
**作者**: Baijia Yu, Kanglei Zhou, Dongyang Li, Liyuan Wang
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) foundation models have shown promising transferability across downstream decoding tasks, yet most studies focus on cross-subject generalization or static within-subject evaluation. In practice, EEG systems are often used repeatedly by the same individual, requiring sustained adaptation to temporally evolving subject-specific signals. In this work, we study multi-block within-subject EEG adaptation from a continual learning perspective. We show that preserving chronological structure is essential, as temporal disruption changes the causal evaluation structure and can overestimate practical adaptation performance. To this end, we introduce a rolling-origin benchmark for continual within-subject EEG adaptation, which preserves temporal structure and enables reproducible evaluation of fixed-label EEG decoding under within-subject temporal drift. We further propose Rolling-Origin Subject-specific Adaptation (ROSA), a continual adaptation framework for pretrained

---

### [146] ScaleBrain: A Scale-Consistent Framework for EEG Foundation Models

**链接**: https://arxiv.org/abs/2611.14035
**作者**: Minyu Zhou, Yajing Wu, Yongqiang Tang, Wang Jia, Wensheng Zhang
**来源**: cs.LG eess.SP q-bio.NC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [147] Quantifying Neurophysiological Interpretations of Decoding Models for EEG-Based Brain-Computer Interfaces

**链接**: https://arxiv.org/abs/2612.12559
**作者**: Param Rajpura, Yogesh Kumar Meena
**来源**: cs.LG cs.ET cs.HC
**匹配关键词**: EEG, BCI
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Attribution maps are widely used to verify whether deep-learning EEG decoders rely on expected brain regions, but this verification remains visual. Visual comparison cannot distinguish whether a decoder uses the intended physiological mechanism, an adjacent signal, or structure in the data and architecture. This study makes the verification quantitative and falsifiable. We propose the Neurophysiological Interpretability Framework for EEG-Decoders (NIFE), which quantifies whether an EEG decoder relies on a neurophysiological prior, a brain region with a frequency band or time window stated in advance. NIFE checks that recordings carry class information in that brain region, scores the decoder's attribution there against the raw input, an untrained network and a signal-matched reference, and tests whether the decoder's accuracy depends on the brain region. We evaluate NIFE on deep learning architectures (EEGNet, ATCNet, and EEG-Conformer) across three BCI paradigms: SSVEP, P300, and moto

---

### [148] Rewiring Brain-to-Vision Mapping: Hierarchical Embedding Alignment for Brain Decoding

**链接**: https://arxiv.org/abs/2612.12339
**作者**: Xiang Gao, Hui Tian, Yanming Zhu, Xuefei Yin and Alan Wee-Chung Liew
**来源**: cs.CV
**匹配关键词**: EEG, Brain Decoding
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG-based visual decoding aims to identify visual stimuli from neural activity and provides a computational tool for investigating brain-to-vision correspondence. Existing methods commonly align EEG signals with visual representations in a single embedding space, overlooking the hierarchical organization of visual processing and temporal dynamics of neural responses. To address these limitations, we propose a hierarchical EEG-visual embedding alignment paradigm that captures early-stage, late-stage, and category-level correspondences between neural signals and visual features. To incorporate the temporal characteristics of visual-evoked responses, we introduce an ERP-guided temporal prior weighting module that emphasizes distinct post-stimulus windows for low-level and high-level representation learning. We further develop a dual-graph spatiotemporal encoder to model electrode-topology dependencies and temporal continuity. Extensive experiments on benchmark datasets under intra-subject

---

### [149] HiFuse: A Hierarchical Visual Fusion Framework for Unified EEG Visual Decoding

**链接**: https://arxiv.org/abs/2612.12650
**作者**: Wenjiang Zhang, Chen Zhang, Huimin Zhao, Suyu Zhong
**来源**: cs.CV
**匹配关键词**: EEG, Neural Signal
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoding visual perception from electroencephalography (EEG) is a key step toward understanding human vision and building practical brain-computer interfaces. Recent methods achieve this by aligning EEG with pretrained visual representations, yet a substantial modality gap remains. We identify three fundamental mismatches underlying this gap, concerning the visual details that EEG hardly reflects, the multiple levels of abstraction it spans beyond any single layer, and the semantics it carries beyond the space of any single vision model. To address them jointly, we propose HiFuse, a hierarchical visual fusion framework that integrates complementary information across visual priors, layers, and vision models, with the fusion adapting to their growing heterogeneity. Without assuming how much detail or abstraction EEG reflects, HiFuse lets the neural signal shape the visual target, and this alignment supports retrieval, classification, and reconstruction within a unified framework. In 200

---

### [150] Efficient Physiological Prior-Driven Label Refinement for Cross-Subject EEG Emotion Recognition

**链接**: https://arxiv.org/abs/2607.15566
**作者**: Hongyu Zhu, Lin Chen, Yuming Fu, Sheng Huang, Luwen Huangfu, Mounim A. El-Yacoubi 等 (8 人)
**来源**: cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [151] Context-sensitive EEG microstate dynamics reveal rapid neural reorganization during naturalistic MOBA gameplay

**链接**: https://scholar.google.com/scholar_url?url=https://www.sciencedirect.com/science/article/pii/S0306460326003370&hl=zh-CN&sa=X&d=14007727782131494248&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv6-pEWeV9nZgy6f_CSCma1S&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=1&folt=kw-top
**作者**: Z Lin, S Fengxia, L Yingcun, L Xin, Z Dongdong - Addictive Behaviors, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> EEG data from 23 experienced MOBA players during six naturalistic Honor of Kings matches and resting-state conditions (eyes closed/eyes open) using a public OpenNeuro dataset (ds005520). EEG … scores and EEG microstate indices after

---

### [152] EEG -Based Emotion Recognition

**链接**: https://scholar.google.com/scholar_url?url=https://books.google.com/books%3Fhl%3Dzh-CN%26lr%3D%26id%3D0Ww4EgAAQBAJ%26oi%3Dfnd%26pg%3DPA473%26dq%3DEEG%26ots%3DdxSfPCZL3v%26sig%3D5_IMzyvyQaj9CvGjJUH77ss34AA&hl=zh-CN&sa=X&d=10797958575984775814&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv4Jw5irEavIa83UOJZQwkro&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=5&folt=kw-top
**作者**: J Cong, L Zhang - CCF Xinjiang Computer Conference: 1st CCF Xinjiang …, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This paper proposes a Neuro-Geometric Attention Network (NGA-Net) for EEG -based emotion recognition, introducing a novel neuro-physiological geometry framework to model spatial-temporal relationships in EEG signals. The NGA-Net integrates three

---

### [153] This Person Does Not Exist: Synthetic-Subject Augmentation for Cross-Subject EEG Decoding

**链接**: https://arxiv.org/abs/2612.12179
**作者**: Philippe Forest, Giulia Lioi, Mai Pham Quyen, Adrien Merlini, Javen Shi
**来源**: cs.AI cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Models trained for EEG-to-image decoding typically lose about half of their accuracy when they are evaluated on subjects they were not trained on. In this work, we look inside one such decoder, ATM, in order to understand how it relies on subject identity while processing signals from different subjects. To do so, we split each trial into the subject's mean event-related potential (ERP) over all images and an image-dependent residual, and show that ATM reads image content conditionally on this mean ERP. We use activation patching to trace this conditioning through electrode attention and feed-forward gates, which we find to be largely private to each training subject. Because of this, the mean ERP of a new subject finds no matching set of gates, which in turn generates a mean displacement of the embeddings that drives most of the accuracy loss on new subjects. Building on this diagnosis, we introduce SESAME (SynthEtic-Subject Augmentation with Mean ERPs), a new method of data augmentat

---

### [154] ReBE-Net: A Residual-Benefit Early-Exit Network for Real-Time EEG Attention Recognition on Wearable Devices

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/abstract/document/11828176/&hl=zh-CN&sa=X&d=12791897477408315545&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv6kKHLfqaD7x9UKWKLjRV2q&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=0&folt=kw-top
**作者**: T Chen, J Wei, C He, Y Liu, Y Liu - IEEE Internet of Things Journal, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> the result—two quantities that do not coincide on EEG . We therefore reformulate EEG early exit as estimating the residual benefit of deep … learns, directly from the raw multi-channel EEG , whether deeper feature extraction still yields a benefit for the

---

### [155] Affective Modulation of Morphosyntactic Processing: An EEG Study of Mood Effects on Subject-Verb Agreement Violations

**链接**: https://scholar.google.com/scholar_url?url=https://lup.lub.lu.se/record/164a246e-4d51-48e3-b9e9-a522062a92f2&hl=zh-CN&sa=X&d=16802199954608774850&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv7qTqLzkyU_6llyVxmW_7PE&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=7&folt=kw-top
**作者**: E Kopaeva, F Heinat, E Klingvall - Society for the Neurobiology of Language, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> By integrating controlled mood induction with a well-established agreement violation paradigm and high-density EEG , this study aims to clarify how affective states interact with the neural architecture of language comprehension. Relying on

---

### [156] Patient-Level Failure in Cross-Patient EEG Seizure Detection: Beyond the Cohort Mean

**链接**: https://scholar.google.com/scholar_url?url=https://www.researchgate.net/profile/Joshua-Omorodion-3/publication/418785999_Patient-Level_Failure_in_Cross-Patient_EEG_Seizure_Detection_Beyond_the_Cohort_Mean/links/6b1208eb1167267b1ec79fc1/Patient-Level-Failure-in-Cross-Patient-EEG-Seizure-Detection-Beyond-the-Cohort-Mean.pdf&hl=zh-CN&sa=X&d=796761745313690632&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv6RAy6T9V3SB2Rz84olzCo0&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=8&folt=kw-top
**作者**: J Omorodion, MA Olamilekan, A Rehman
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Cross-patient EEG seizure detection is conventionally reported as a cohort mean, which cannot express what a clinical service will encounter patient by patient. We evaluate two independently developed detectors using held-out case-wise

---

### [157] NeuroPHM: Coupling Wearable- EEG Pilot-State Monitoring and Aircraft Prognostics Through a Grounded Multimodal Language Model for Neuroadaptive Cockpit …

**链接**: https://scholar.google.com/scholar_url?url=https://ieeexplore.ieee.org/iel8/6287639/6514899/11828133.pdf&hl=zh-CN&sa=X&d=12232872338381484777&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv5qTwv46qmLjqYPzGn0xI9n&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=3&folt=kw-top
**作者**: W Zhu, Y Jiang, W Yang - IEEE Access, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Flight incidents often arise when an aircraft anomaly meets a crew whose fatigue, workload, or inattention impairs the response, yet pilot-state monitoring and aircraft prognostics and health management (PHM) alert independently. We present

---

### [158] Research Progress on EEG in Panic Disorder: Current Status, Challenges, and Future Prospects

**链接**: https://scholar.google.com/scholar_url?url=https://sjssygncj.tjh.com.cn/EN/10.16780/j.cnki.sjssgncj.20251052&hl=zh-CN&sa=X&d=9169955658996697540&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv4JTknJuL7nXXYN7sRQYxKx&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=2&folt=kw-top
**作者**: 吴思燕， 张函， 史珂， 夏叶， 王紫薇， 冯捷， 杨渊 - Neural Injury and Functional …
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Resting-state EEG studies have demonstrated abnormalities such as frontal alpha asymmetry, altered EEG microstates and impaired … samples and incorporating advanced techniques such as high-density EEG , source localization

---

### [159] DGCA-Net: Dynamic Gated Calibration and Contrastive Alignment Network for Automatic Sleep Staging based on EEG and EOG

**链接**: https://scholar.google.com/scholar_url?url=https://assets-eu.researchsquare.com/files/rs-11654662/v1_covered_8dfd433a-dd4a-488c-9d12-514d5ded873b.pdf%3Fc%3D1795676058&hl=zh-CN&sa=X&d=676593816301095641&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv4wUR_J1H-iR4dCarAqTk2N&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=9&folt=kw-top
**作者**: X Liu, J Yang, J Zhou
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Automatic sleep stage classification has evolved from single-modal to multimodal paradigms, incorporating diverse signal sources such as EEG and EOG. However, effectively fusing multi-modal sleep data remains challenging. The channel-wise

---

### [160] Decoding Imagined Speech: A Strictly Subject-Independent Approach Using EEG

**链接**: https://scholar.google.com/scholar_url?url=https://scixplorer.org/abs/2026arXiv260929820M/abstract&hl=zh-CN&sa=X&d=8840029800548826228&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv5N9brzLTqQLSQCpMpc4Y4P&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=6&folt=kw-top
**作者**: F Møllskov Trier, X Mao, S Puthusserypady - eprint arXiv: 2609.29820, 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> Imagined speech decoding from electroencephalography ( EEG ) has gained increasing … This study presents a transparent baseline investigation of a multi-class imagined speech EEG … targeting improved cross-subject generalization in EEG -based

---

### [161] A structured entropy-token transformer for continuous depth of anaesthesia estimation from single-lead EEG

**链接**: https://scholar.google.com/scholar_url?url=https://link.springer.com/content/pdf/10.1186/s40708-026-00347-5_reference.pdf&hl=zh-CN&sa=X&d=9022728545060952098&ei=A3kZa-vdIIawieoPxruz6QU&scisig=AIL1Nv4wM5qA5EFPMNMoAi974mKJ&oi=scholaralrt&hist=F21tmVgAAAAJ:13652302033965123655:AIL1Nv4cb8K37bRNlxFibqagmnBp&html=&pos=4&folt=kw-top
**作者**: B Informatics
**来源**: 2026
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: Google Scholar

**摘要**:

> This study presents a single-lead EEG framework for continuous BIS estimation based on structured refined composite multiscale entropy. For each EEG window, refined composite multiscale sample, permutation and fuzzy entropy are computed

---

### [162] Robustness in Foundation Models

**链接**: https://arxiv.org/abs/2612.12299
**作者**: Ghassan AlRegib and Mohit Prabhushankar
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models have transformed artificial intelligence by providing general-purpose representations that can be adapted to a wide range of tasks and modalities. As these models become increasingly integrated into real-world systems, robustness can no longer be viewed as a single property evaluated at deployment. Instead, robustness emerges throughout the entire lifecycle of a foundation model, from pretraining and adaptation to deployment, monitoring, and human interaction. This survey presents a unified framework for robustness in foundation models based on three complementary paradigms: a priori robustness, which shapes representations during pretraining; a posteriori robustness, which adapts and aligns models after training; and post hoc robustness, which evaluates and safeguards models during deployment. We introduce primary and secondary robustness as complementary perspectives on the learning problem and use them to analyze self-supervised learning, transformers, multimodal f

---

### [163] VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

**链接**: https://arxiv.org/abs/2612.13611
**作者**: Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou, Weijia Wu 等 (7 人)
**来源**: cs.RO cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accuracy of subtask annotations. To address this issue, we propose Visual Action-Grounded subtask Annotation (VAGA). Our key insight is that visual observations around changes in the motion patterns of individual robot body parts provide key evidence of task progress. VAGA detects visual signal changes to localize action event boundaries, then uses visual evidence from boundary frames to guide a VLM in aggregating action events into subtasks. Experiments on our human-annotated VA

---

### [164] Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models

**链接**: https://arxiv.org/abs/2612.13392
**作者**: Fan Gao, Yahui Liu, Zhaoxing Zhang, Jiyang Qi, Jiahui Yang, Dongjia Zhao 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spatial relations in human-legible photographs. We term this mismatch between advanced reasoning and fragile visual perception the Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured student photographs with corresponding digital versions. Across 15 frontier MLLMs, accuracy drops by 21.0-60.0 percentage points on photographs, with a mean drop of 33.9 points. Extended reasoning, using token budgets up to 96K or provider-specific maximum reasoning settings, does not close this gap: the best observed wild-image accuracy is 69.0%, and some models regress by up to 13.0 points. Error analysis identifies perceptual errors in 87.8% of 288 audited clean-correct/wild-incorrect responses, involving glyph recognition,

---

### [165] In-Context Learning with Tabular Foundation Models for Methane Emission Classification

**链接**: https://arxiv.org/abs/2612.12277
**作者**: Anju Gopinath, Prajay Vora, Stuart N. Riddick, Nikhil Krishnaswamy, Pandarasamy Arjunan, Gerald P. Duggan
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Methane emissions from natural gas production infrastructure can be classified as vented, meaning expected during normal operation, or fugitive, meaning emissions caused by leaks. This distinction is important because regulations are being developed to impose fines for excessive fugitive emissions. Current classification methods rely on labor-intensive manual Optical Gas Imaging (OGI) surveys or on-site sensor measurements. Although less expensive than OGI, on-site sensors can have difficulty distinguishing vented from fugitive emissions. Because fugitive emissions must be addressed promptly, automated classification using machine learning could improve efficiency. We evaluate whether in-context learning (ICL) with a pretrained tabular foundation model can deliver competitive results without task-specific neural parameter updates. Using equipment, methane emission rate, event duration, and source height, we compare TabFM with Logistic Regression, Decision Tree, Random Forest, and XGBoo

---

### [166] nanoMaternalPFN: A Family of Efficient Lightweight Tabular Foundation Models for Maternal and Perinatal Health Prediction

**链接**: https://arxiv.org/abs/2612.13471
**作者**: Jeremiah Adepoju, Thanni Adewuyi, Qahhar Okenla, Sandra Oko-Oba, Lily Aimas-Love, Ephraim Usani 等 (8 人)
**来源**: cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Maternal and perinatal prediction in low-resource settings often has few labeled records to learn from and limited compute to deploy on. We present nanoMaternalPFN, a family of lightweight tabular foundation models with three configurations of 357K, 830K and 2.75M parameters, pretrained on synthetic tasks and predicting from labeled context records with frozen weights. We evaluate two Tiny checkpoints, pretrained on a generic prior and on a 70% maternal-informed prior mixture, against single-estimator TabPFN v2 on eight retrospective tasks from seven source cohorts, with 16-64 labeled records per task. Both Tiny checkpoints had AUROC close to TabPFN v2: +0.41 points for Tiny Generic (cohort-level 95% CI -3.42 to +4.23) and -0.05 points for Tiny Mix70 (95% CI -2.54 to +2.43). TabPFN v2 achieved higher observed accuracy and lower Brier score and calibration error. On the same x86-64 CPU under PyTorch, Tiny Generic ran warmed predictions in 6.01 ms versus 66.38 ms, reached a first predict

---

### [167] MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation

**链接**: https://arxiv.org/abs/2612.13165
**作者**: Huamin Wang, Rongzhao Zhang, Jie Xu, Hanyu Jiang, Wenjun Liao, Shichuan Zhang 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In-Context Learning (ICL) enables foundation models to adapt to new tasks without parameter updates, yet their capability for medical image segmentation remains underexplored. This work presents MICS-Bench, a comprehensive benchmark and systematic analysis of foundation models for training-free medical in-context segmentation. Using a unified prototype-based support-query framework with frozen visual encoders, we evaluate 19 general-domain, medical-specific, and multimodal models across nine imaging modalities with 38 targets. Experimental results show that ICL ability varies substantially across target structures and model families, with SAM3 achieving the overall best performance, and its in-context segmentation outperforms text-prompted segmentation models in dealing with unseen classes. In addition, medical-specific foundation models had an advantage on some radiological modalities, but did not provide universal advantages over general-domain models. We also found that support-side

---

### [168] $\mu$Class: Object-aware Classification with Vision Foundation Models in Biomedical Imaging

**链接**: https://arxiv.org/abs/2603.19802
**作者**: Carolin Teuber, Anwai Archit, Tobias Boothe, Peter Ditte, Jochen Rink, Constantin Pape
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [169] Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience

**链接**: https://arxiv.org/abs/2612.13513
**作者**: Akash Karthikeyan, Tianwei Ni, Pierre-Luc Bacon
**来源**: cs.LG cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Behavioral foundation models (BFMs) learn general-purpose policies and successor features from reward-free offline data, enabling agents to retrieve a policy for a given reward function without additional learning or planning. However, this policy can fail when test-time dynamics differ from those seen during pretraining. Memory-based approaches address this mismatch through in-context learning without updating model parameters. We study reward-free continual training for adaptation to unseen dynamics within a limited online interaction budget. We introduce AdaBFM, which frames pretraining as learning an adaptive prior distribution over test-time dynamics. At test time, it adapts this prior through continual fine-tuning on reward-free online experience. The zero-shot policy is conditioned on causal memory and a belief over successor ensemble members, allowing it to adapt as evidence accumulates, while predicted reductions in successor-belief entropy guide the collection of task-compati

---

### [170] Faithful Reconstruction of Spectral Line Features in Neural Codecs for Astronomical Foundation Models

**链接**: https://arxiv.org/abs/2612.12055
**作者**: Anagh Pandya, Anirban Samaddar, Aidan Simpson, Zhongyuan Zhang, Alexander P. Ji, Michael Maire 等 (9 人)
**来源**: cs.AI astro-ph.IM cs.CE
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoencoders that compress astronomical spectra into compact latent tokens are a key building block for multimodal foundation models. Still, standard reconstruction objectives tend to smooth over the narrow emission lines that carry most of the information about the underlying physics. In this study, we show that quantization in state-of-the-art convolutional spectrum autoencoders worsens emission line reconstruction. We propose architectures trained with an inverse-variance-weighted Gaussian likelihood that respects flux noise and masks, augmented with two line-targeting terms --- an unsupervised peak and a supervised line loss---that explicitly penalize errors at emission lines. Using Sloan Digital Sky Survey (SDSS) spectra, we evaluate our approach for emission-line reconstruction and downstream galaxy property prediction. We demonstrate that our approach significantly improves performance with fewer training steps in line reconstruction (up to $\sim 73\%$) and downstream property p

---

### [171] Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models

**链接**: https://arxiv.org/abs/2612.12325
**作者**: Mohit Prabhushankar and Ghassan AlRegib
**来源**: cs.LG cs.AI cs.IT math.IT
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are billion-parameter neural networks that are trained under statistical learning principles to reason inductively regarding multifarious tasks at inference. However, foundation models are increasingly deployed in settings where the statistical principles that they were trained on may not hold. During deployment, users intervene in these systems' functionality through prompts, instructions, demonstrations, analogies, retrieval, tool calls, memory, verification, search, and multi-step reasoning. These operations change the effective knowledge state available at inference time, all of which are not well described by induction alone. This paper argues that Michalski's Inferential Theory of Learning (ITL) provides a useful conceptual basis for describing deployed foundation models as multistrategy, goal-directed inference systems. In ITL, learning is modeled as the transformation of knowledge through transmutations such as generalization, specialization, abstraction, conc

---

### [172] PianoPoet: Unifying Piano Transcription and Rendering via Autoregressive Modeling

**链接**: https://arxiv.org/abs/2612.11981
**作者**: Louis Bradshaw, Zhi Zhong, Shuyang Cui, Keisuke Toyama, Kin Wai Cheuk, Christian Simon 等 (10 人)
**来源**: cs.SD cs.AI cs.LG
**匹配关键词**: Unified Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Piano transcription and rendering connect the acoustic and symbolic domains of music in opposite directions, but models that unify these tasks have historically lagged behind task-specific methods. One approach to unified modeling is to formulate both tasks as inverse sequence-to-sequence problems that share a token representation space; however, audio input and output formats appropriate for each task differ significantly. In this paper, we investigate this challenge and present PianoPoet, a single-checkpoint autoregressive framework that unifies both tasks with a shared transformer backbone. PianoPoet shares a common MIDI tokenizer for both directions while decoupling audio representations: continuous semantic audio frames for fine-grained transcription and discrete acoustic tokens from a piano-specific codec for realistic piano rendering. PianoPoet outperforms prior unified models, achieves the best results among the evaluated generative transcription methods, and outperforms specia

---

### [173] OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents

**链接**: https://arxiv.org/abs/2612.13675
**作者**: Yaoyin Zhang, Chongjun Tu, Zhibo Wang, Wei Cheng, Shuang Li, Difan Zou 等 (7 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon task. We propose OSCP (Ordered State-Change Prediction), an auxiliary prediction method for RL of foundation model agents. In each policy update iteration, OSCP reuses the rollouts collected by the current policy, extracts task-relevant state changes from successful trajectories, and orders them in time to form auxiliary prediction targets. At multiple interaction steps, the interaction history and a prediction instruction form an auxiliary query, and the ordered state changes from that step until successful task termination serve as its target. The shared policy model learns t

---

### [174] Unified Neural Population Tokenization for Generalizable Decoding Across Recording Conditions

**链接**: https://arxiv.org/abs/2612.12440
**作者**: Ningling Ge, Sicheng Dai, Ziyi Wang, Yu Zhu, Shan Yu
**来源**: cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Intracortical brain-computer interfaces require frequent recalibration as neural recordings drift across sessions. Self-supervised neural foundation models aim to eliminate this burden by learning representations from large multi-session data, yet none has achieved zero-shot cross-session decoding. We identify the tokenizer as a key bottleneck. Existing designs commonly introduce session-specific parameters that hinder generalization to unseen sessions. To address this, we introduce the Unified Tokenizer (UT), which contains no session-, subject-, or unit-specific parameters. UT applies a shared temporal encoder to each neuron independently, pools over the neuron dimension to produce a fixed-size representation regardless of population size, and compresses the result into a low-dimensional latent space. The tokenizer is trained with reconstruction and behavioral prediction losses. We prove permutation invariance and derive a finite-population bound on cross-condition token discrepancy.

---

### [175] FOVIS: FOveated VISion for Ultra-High-Resolution Remote Sensing Reasoning

**链接**: https://arxiv.org/abs/2612.13625
**作者**: Yunqi Zhou and Chengjie Jiang and Haowen Zheng and Xitian Wang and Shouzheng Xu and Zexing Long and Letian Shi and Xiaofeng Fan and Jiafeng Yan and Sihang Zhao and Chun Yuan and Jing Li
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ultra-high-resolution remote sensing reasoning poses a distinctive challenge for foundation models: critical evidence is often small, sparse, and spatially distributed across a broad visual field. Answering such questions requires not only locating task-relevant regions, but also integrating them according to the intent of the question. Many existing approaches rely on early token pruning or post-hoc test-time refinement, potentially discarding useful evidence before reasoning or introducing additional visual exploration during inference. In this work, we present FOVIS, a new framework that enables native selective computation for ultra-high-resolution remote sensing imagery. Inspired by human foveal vision, FOVIS introduces Foveated Attention, which organizes visual tokens into 2D spatial chunks and focuses computation on a small set of task-relevant ones. At its core, Foveal Routing combines affinity-based scoring for query--chunk relevance estimation with intent-guided scoring to st

---

### [176] PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience

**链接**: https://arxiv.org/abs/2612.13002
**作者**: Shenghan Lin, Qicheng Xu, Zhecheng Yuan, Xiangchen Tian, Chenhao Lu, Zilin Kang 等 (9 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training with real-world experience is critical for reliable deployment of robot foundation models, but heterogeneous data from demonstrations, human corrections, and autonomous rollouts are difficult to convert into stable policy updates. We present PIVOT, an iterative real-world post-training system built on Trust-Region Flow Matching Optimization (TRFO). TRFO provides a unified reinforcement-learning objective for heterogeneous deployment experience, using signed advantages to attract high-value transitions and repel low-value ones within a trust region while preserving the flow-matching training form. At each iteration, we first collect on-robot data using the current policy, estimate transition-level values via distributional TD learning, and then apply TRFO to update the policy. The updated policy is subsequently redeployed on the robot to gather the next round of experience, forming an iterative post-training procedure. On a suite of precise, contact-rich bimanual manipulat

---

### [177] Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation

**链接**: https://arxiv.org/abs/2612.13337
**作者**: Praveenbalaji Rajendran, Mingzhe Hu, Shansong Wang, Keyur D. Shah, Hania Al-Hallaq, Zhen Tian 等 (8 人)
**来源**: cs.CV cs.AI physics.med-ph
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In medical imaging, foundation models (FMs) have emerged as powerful backbones for a wide range of downstream tasks.However, existing FMs are constrained by fixed input resolutions, fragmented task-specific knowledge, and the need for large-scale training corpora and substantial computational resources. To address these limitations, we propose multiteacher consolidation through self-supervised agglomerative distillation for computed tomography (MOSAIC), a resolution-flexible multi-teacher self-supervised distillation framework for CT representation learning that consolidates complementary knowledge from diverse medical imaging FMs. Specifically, MOSAIC integrates feature-level distillation from multiple expert teachers with an image-based joint-embedding predictive architecture (I-JEPA) objective, enabling the model to learn robust anatomical, semantic, and contextual representations from multi-resolution computed tomography (CT) slices by predicting masked target features. We evaluate

---

### [178] WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis

**链接**: https://arxiv.org/abs/2612.13258
**作者**: Junshu Pan, Zhixiang Zhou, Xingyu Hu, Wenhan Wang, Kejia Bian, Xiaoyang Yuan 等 (10 人)
**来源**: cs.CV cs.AI cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execution environments hinders systematic comparison across these paradigms. To address this challenge, we introduce World Artificial Analysis (WorldAA), a unified evaluation framework that characterizes world modeling capabilities across four task categories and eight capability dimensions. WorldAA is implemented through WorldAAKit, a modular and extensible toolkit that automates model-benchmark matching while preserving native evaluation protocols and result traceability. We evaluate 20 models across 24 benchmarks and propose the WorldAA Index to disentangle performance on supported tasks from coverage-aware overall performance. Our results reveal growing overlap in task capabilities across model paradigms, yet th

---

### [179] Robustness from the Prior: Regression in Context from Contaminated Tables

**链接**: https://arxiv.org/abs/2612.12150
**作者**: Lei Li
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models predict a new row from the rows of a table that they read as context. They are trained on synthetic tables without recording errors. We show that when a real table does contain errors, a predictor that is consistent for the distribution of the rows learns the distribution of the recorded outcomes, errors included. Its excess error then tends to a constant that is quadratic in the share of bad rows and linear in their size, and more rows do not remove it. We then put the errors into the prior: training continues on synthetic tables whose context rows are contaminated while the query targets stay clean. We prove that the target of this training weighs the clean and the contaminated reading of a context by their posterior probabilities, and that it pays on clean tasks only where errors are both hard to detect and consequential. For every filter followed by any predictor, some weight gives a target at least as good on clean and on contaminated tasks from the prior

---

### [180] TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification

**链接**: https://arxiv.org/abs/2612.13610
**作者**: Etienne Le Naour, Tahar Nabil, Nicolas Vautier
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models have recently demonstrated strong zero-shot forecasting capabilities, but their potential extends beyond forecasting to other fundamental tasks, including imputing missing observations and extracting representations for downstream applications. This report presents TS-ICL v2, the second generation of TS-ICL, a time-indexed In-Context Learning encoder--regressor Transformer (39M parameters) that unifies forecasting and imputation as timestamp-aligned regression, while also learning general-purpose representations for time series classification.TS-ICL v2 introduces a simplified channel-independent encoder, a regressor that attends both along time and across variates in every layer, and a substantially larger training budget on a richer synthetic prior featuring a new causal covariate generator. Empirically, (i) TS-ICL v2 delivers strong zero-shot forecasting performance across multiple forecasting benchmarks. Notably, it remains robust to missing observation

---

### [181] Laminar: Querying Biology at Any Scale with Tissue Embedding Fields

**链接**: https://arxiv.org/abs/2612.12003
**作者**: Elyas Heidari, Mohammad Tinati, Darui Jin, Vahid Balazadeh-Meresht, Domenico Calafato, Oliver Stegle 等 (7 人)
**来源**: cs.AI q-bio.GN
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Biology is organized at nested spatial scales, from molecules to cells to multicellular neighborhoods. Imaging-based spatial transcriptomics (iST) captures all these scales in a single experiment, measuring up to billions of transcripts, each with its gene identity and sub-micrometer position. Existing foundation models typically pool transcripts into predefined units before learning, tying the representation to the scale of those units and obscuring the molecular organization within them. We introduce tissue embedding fields, which encode local and broader tissue context in a unit vector at each measured transcript. A region of any size or shape is represented by summing and normalizing the vectors of its transcripts. The tissue is therefore encoded once, and the spatial unit of analysis is chosen at query time. To compute such fields at billion-transcript scale, we introduce Laminar, a local-to-global encoder whose interaction cost grows linearly with transcript count. Self-supervise

---

### [182] PinMix: Image-Guided Coordinate-based Fusion of Geospatial Foundation Representations

**链接**: https://arxiv.org/abs/2612.13028
**作者**: Yuru Jia and Valerio Marsocci and Maarten Vergauwen and Andrea Nascetti
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained geospatial representations are increasingly accessible, whether extracted from foundation models or distributed as precomputed Earth embeddings. Developed from diverse observations and learning objectives, these representations offer different views of the same landscape. Combining them offers an opportunity to bring together information that no single representation captures equally well, but how to best harness their distinct strengths for downstream tasks remains an open question. We introduce PinMix, a lightweight coordinate-based framework that approaches the fusion of complementary representations as an image-guided readout at each queried location. Guided by fine-grained spatial cues and pretrained feature context, PinMix jointly attends to nearby tokens across heterogeneous representations, learning both where to read and which sources to draw from at queried locations. Across seven dense-prediction benchmarks, PinMix consistently improves over individual representat

---

### [183] RiboLoop: A parameter-efficient and interpretable RNA foundation Model

**链接**: https://arxiv.org/abs/2612.12434
**作者**: Jiahao Zhang, Shiyu Jiang, Xinyue Xu, Jiayuan Ding, Hao Wang, Mohsen Guizani 等 (10 人)
**来源**: q-bio.BM cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations traceable across successive loops. Across 31 non-coding RNA assays, RiboLoop models ranked first and second overall in zero-shot prediction of mutation effects on RNA activity. The top-ranked RiboLoop model outperformed Evo 2 (40B) using approximately 1/260 as many parameters while maintaining high inference throughput. With identical small predictors trained on each model's frozen representations, RiboLoop predicted secondary structure best on three of four standard test sets, and led in protein-binding prediction (22 data sets), non-coding RNA classification, and splicing-

---
