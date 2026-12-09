# 📑 论文索引 - 2026-12-09

共 327 篇论文

---

### [1] NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface

**链接**: https://arxiv.org/abs/2612.09463
**作者**: Yang Liu, Haiwei Dong, Abdulmotaleb El Saddik
**来源**: cs.CV cs.AI cs.MM cs.RO
**匹配关键词**: Foundation Models, LLM, MLLM
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are moving from interpreting observations toward supporting embodied interaction, making physical understanding an increasingly important capability. In this setting, tactile sensing provides physical agents with direct evidence of how objects respond to contact. Existing tactile language models typically align tactile features with an external vision and language space before passing them to a text LLM through a prefix or adapter. However, this endpoint design does not match the hierarchical perceptual interface now shipped by multimodal LLMs (MLLMs) built on DeepStack, including the Qwen3-VL family and Cosmos~3, which condition language generation jointly on final visual tokens and intermediate readouts. To address this gap, we introduce NativeTouch, which co-designs tactile alignment with the downstream interface of such an MLLM. It aligns a tactile encoder with the intermediate and final visual readouts consumed by the MLLM, then delivers tactile features through 

---

### [2] LLM-OpBench: Efficient Benchmarking and Selection of LLM Operators for Automated Algorithm Design

**链接**: https://arxiv.org/abs/2612.11438
**作者**: Iryna Kovalchyk, Koen Simonides, Thiago Rios, Thomas H.W. B\"ack, Anna V. Kononova, Niki van Stein
**来源**: cs.NE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model-driven evolutionary frameworks such as LLaMEA discover optimization algorithms by using prompts as variation operators. Despite their central role in the search process, these variation operators are chosen ad hoc (typically uniformly at random), and their cost and effectiveness across the search are largely unknown. In this paper, we propose LLM-OpBench a benchmarking methodology for evaluating prompt operators through isolated parent-child comparisons, allowing their individual effects to be assessed independently of population dynamics and selection processes in full evolutionary runs, which requires less cost than full runs. We experimentally evaluate ten mutation and crossover operators on the MA-BBOB benchmark suite with two LLM backbones (Gemini-3-flash and Qwen3-Coder). We also propose and evaluate offline and adaptive online operator selection strategies using complete evolutionary runs to determine whether informed operator selection improves optimization

---

### [3] Throughput optimal batching of tokens for LLM Inference

**链接**: https://arxiv.org/abs/2612.08824
**作者**: Moonmoon Mohanty, Arpan Mukhopadhyay, UmaMaheswari Devi, Pratibha Moogi, Preetam Patil, Parimal Parag
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Efficient large language model (LLM) inference is crucial to meeting the growing demand for generative AI applications. LLM inference typically consists of two types of computations: prefill, which is compute-intensive, and decode, which is memory-intensive. The schedulers typically batch decodes from several prompts to improve GPU utilization. Earlier, they interleaved prefill and decode phases, which introduced decode stalls and switching-delay overheads. Recent works have proposed simultaneous prefill and decode, which eliminate decode stalls and switching overheads, thereby improving system throughput. However, determining the appropriate batch composition remains challenging since a GPU batch's execution time depends on the prefill-decode split. Existing LLM inference engines heuristically compute the prefill-decode split subject to resource constraints. In this article, we propose a measurement-driven analytical framework that predicts the optimal prefill-decode split, thereby ma

---

### [4] Enhancing Structural Fitness Evaluation Fidelity in LLM-driven Automated Heuristic Design via Affordable Parameter Optimization

**链接**: https://arxiv.org/abs/2612.11134
**作者**: Qinglong Hu, Xialiang Tong, Mingxuan Yuan, Qingfu Zhang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing Large Language Model-driven Heuristic Design (LHD) frameworks typically evaluate generated heuristics using the default parameters embedded within the generated code. We identify a key flaw in this evaluation practice: unoptimized parameters distort the structural fitness evaluation of candidate heuristics, triggering rank inversions that misdirect the search process. While integrating in-the-loop parameter optimization (PO) effectively mitigates this evaluation distortion, it creates prohibitive computational overhead due to the extensive evaluations required. To address this efficiency-effectiveness dilemma, we propose \textbf{O}nline \textbf{I}nstance \textbf{S}pace \textbf{A}nalysis (OISA), a framework-agnostic and feature-free plugin that makes in-the-loop PO computationally affordable. By analyzing the evaluation data accumulated during the LHD process, OISA continuously characterizes the instance space and dynamically distills the full set of instances into a representa

---

### [5] Benchmarking LLM Agents for SOC Alert Triage: Performance and Failure Modes

**链接**: https://arxiv.org/abs/2612.08243
**作者**: Saimon Amanuel Tsegai, Peng Gao
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using large language model (LLM) agents are being explored for security operations, yet how different reasoning strategies perform and fail in end-to-end security operations center (SOC) alert triage remains unclear. A detector alert rarely contains enough context to resolve a case. The agent must retrieve surrounding telemetry and judge when it has enough information to dismiss the alert or escalate it to an analyst. An evaluation must therefore begin with the alert and examine both what the agent retrieves and when it ends the investigation. We introduce Alert-Bench, an interactive benchmark in which each investigation begins with one detector-generated alert and no predefined investigation question or preselected telemetry records. The agent searches surrounding telemetry through a fixed tool interface and returns a dismiss-or-escalate decision when it considers the investigation complete. The benchmark records the investigation trajectory. With the alerts, task instructions, t

---

### [6] When Should the Judge Be Asked? Gating LLM Judges in Rule-Based Root-Cause Attribution for Agent Failures

**链接**: https://arxiv.org/abs/2612.08485
**作者**: Naveen Babu Narayanan Nair, Navanith Naveen Babu Nair
**来源**: cs.SE cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When an AI agent fails, developers need the step that caused the failure, not where it became visible. Debugging tools pair cheap rules with a costly large language model (LLM) judge, but when to trust the judge is usually an untested constant. This is a cost-and-trust study, not a new method. Holding engine and judge fixed, we compare nine policies for when to consult the judge, using Tracedown, our open-source debugger, on 184 failed Who&When runs, 499 tau-bench runs and 106 TraceElephant runs. Asking the judge only when the rules are unsure (66 of 126 algorithm-generated runs) doubles exact step accuracy on algorithm-generated runs, from 21.4% to 42.9%, at 0.52 calls per run, but lifts hand-crafted runs only from 19.0% to 24.1%. Asking every time adds 2.4 to 4.0 points for 1.9 times the calls (not significant after correction). Top-three restriction lowers accuracy; voting adds under one point. On tau-bench the rules alone reach 73.6% and the judge never exceeds them (68.9% to 73.1%

---

### [7] When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols

**链接**: https://arxiv.org/abs/2612.11523
**作者**: Zijia Wang, Linfeng He, Wenhao Hui, Haoran Liu, Yufei Luo
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Aggregating multiple large language model (LLM) judges by majority vote, the "LLM-as-a-jury" recipe, is widely assumed to beat any single judge. We test this assumption on adversarial AgentDojo agent-trace evaluation with the panel, judge prompt, and aggregation rule fixed before scoring, and we find the opposite ordering: the five-vendor frontier majority trails a single judge selected on labeled data by cross-fitting by $+0.084$ balanced accuracy (cluster CI $[-.008,.155]$), and trails a judge frozen before the final trace batch by $+0.110$ (CI $[.032,.185]$) on fresh injections of previously seen tasks. We prove why votes alone cannot avert this: judge accuracy and error dependence are not identifiable from unlabeled votes, and committing to the majority or to one judge from votes alone is minimax-hard ($K=3$, worst-case regret $\geq 1/20$, machine-checked). A small audit set improves mean accuracy but still harms in a fraction of deployments at tiny label budgets, and a gate design

---

### [8] SAM2Seq: Object-Aware Multi-Path Reasoning for Few-Shot Medical Image Segmentation

**链接**: https://arxiv.org/abs/2612.10572
**作者**: Zijie Shen, Aiwen Liu, Chengguang Zhu
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Few-shot medical image segmentation (FSMIS) aims to segment target structures using limited annotated support examples. In training-free 1-way 1-shot sequence segmentation, however, a single support image must guide an entire query volume despite cross-subject variation and similar anatomical structures. Although SAM2's memory mechanism naturally fits sequential segmentation by exploiting inter-slice continuity, under such an ambiguous situation, its greedy single-path propagation can be misled by anatomically distinct yet visually similar structures, resulting in distractor-dominated suppression and confused target representation. To address these limitations, we propose SAM2Seq, a training-free object-aware multi-path reasoning framework. Object-aware Multi-path Construction preserves separate SAM2 memory paths for distinct object hypotheses instead of prematurely committing to one prediction. Multimodal Large Language Model (MLLM)-guided Path Selection then resolves the resulting pa

---

### [9] Building Trust in Large Language Model-Generated Congestion Control at Scale with Fidelity-Preserving Evaluation

**链接**: https://arxiv.org/abs/2612.09032
**作者**: Mingrui Zhang, Hamid Bagheri, Lisong Xu
**来源**: cs.NI cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can rapidly generate executable algorithms, while building trust in these executable algorithms requires behavioral evidence of how they perform across operating environments. We study this problem for LLM-generated congestion control algorithms (CCAs). Exhaustively collecting such evidence across generated candidate CCAs and operating environments is expensive, making evaluation a bottleneck in the design loop. We observe a family resemblance among candidates produced in the same generation round, where most candidates exhibit substantial shared behavioral structure across operating environments. Our key insight is that evaluation can reuse evidence for this shared behavior and focus the limited measurement budget on candidate-specific differences. Based on this insight, we build EvalTransfer, which fully evaluates selected source candidates, probes each target in a small subset of environments, and reconstructs the target evidence by combining a source-de

---

### [10] Large language model priors for small-sample mode choice modelling

**链接**: https://arxiv.org/abs/2612.11017
**作者**: Bowen Dong, Zhong Cao, Heng Du, Songxue Liu, Yuxuan Xing, Shouyang Liu
**来源**: cs.AI stat.AP
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Limited human choice data can undermine prediction and preference estimation in mode choice models. This study examines whether choices generated by a large language model (LLM) can provide parameter priors that are updated with small human samples. We compare global borrowing (F) and group-selective borrowing (S) with a weak-prior baseline (W) using identical human observations in Swissmetro and a Chilean interurban survey. Both approaches reduce mean test log loss across 12 sample sizes from 20 to 200 respondents. At 20 respondents, reductions are approximately 3.4% in Swissmetro and 8.7% in Chile. Borrowing models with 20 and 35 respondents, respectively, match or improve on the mean prediction loss of W with 50 respondents, using 60% and 30% fewer human response sets. These efficiencies concern choice responses given available respondent profiles and travel scenarios. At 20, 35 and 50 respondents, all seven directly borrowed coefficient ratios in each case have lower root mean squa

---

### [11] B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating

**链接**: https://arxiv.org/abs/2612.09352
**作者**: Xinyi Wang, Jinyi Han, Zishang Jiang, Tingyun Li, Jiaqing Liang
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skills allow large language model (LLM) agents to reuse experience across related tasks. However, the same skill may help one model but harm another, so skill utility depends on the model that follows it. Generating or revising a skill should therefore use that model's behavior. We formulate this process as generalized Bayesian updating. Supervised fine tuning (SFT) defines a prior over plausible candidates, while paired executions provide behavioral evidence about their effects on the recorded source task. Based on this formulation, we propose Bayesian-Skill (B-Skill), a method that trains an LLM to generate or revise a skill from a task, a trajectory, and an optional existing skill. SFT first teaches the LLM to generate plausible candidates, and reinforcement learning (RL) then uses the resulting posterior preference to train it to produce skills that improve agent behavior. Across models and benchmarks, skills produced by the trained LLM consistently improve evaluation models over s

---

### [12] Refining Noisy Textual Modifiers for Cultural Heritage Composed Image Retrieval with Multimodal Large Language Models

**链接**: https://arxiv.org/abs/2612.11049
**作者**: Fan Xu and Luis A. Leiva
**来源**: cs.IR cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Digital Humanities (DH) researchers use cultural heritage image collections to compare objects and assemble sources for interpretation. Composed Image Retrieval supports this exploration through searching for target images based on a reference image and a textual modifier. We investigate target-conditioned modifier refinement and its sensitivity to simulated textual corruptions on the noisy EUFCC-CIR dataset, which omits visual context and expresses inappropriate transformations due to the use of a fixed modifier template. We obtain better modifiers using a state-of-the-art Multimodal Large Language Model (MLLM) that (i) directly compares the reference image and up to three ground-truth targets, (ii) generates a short instruction describing the essential change, and (iii) reviews linguistic outliers against the sampled images. Subsequently, textual corruptions are introduced to evaluate the robustness of generated modifiers. Retrieval models search targets within the image gallery unde

---

### [13] CoFE: Advancing Visual Document Understanding with Coarse-plus-Fine Encoding in Multimodal Large Language Models

**链接**: https://arxiv.org/abs/2612.08174
**作者**: Jiaxin Duan, Shuai Zhao, Dian Jiao, Jiabing Leng
**来源**: cs.CV cs.CL
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper studies visual document understanding (VDU), where a multimodal large language model (MLLM) performs reading comprehension directly on scanned documents without preceding OCR-based parsing. We disclose a conflict in prevalent visual encoders: \textbf{non-native-resolution encoding} compacts the visual context by sacrificing image definition, whereas \textbf{native-resolution encoding} preserves fine details but suffers context overhead. We untie this knot with CoFE, an MLLM augmentation and fine-tuning framework built upon Coarse-plus-Fine differential-resolution Encoding. Inspired by human scanning a thumbnail, thereby locating informative regions, CoFE 1) branches the visual stream with resolution-conditioned LoRA and encodes a page at native and thumbnail resolutions, 2) reduces native-resolution features through cascaded learnable-query resampling and thumbnail-gated masking, and 3) concatenates the reduced features with thumbnail features and re-encodes their positions 

---

### [14] TokenSpend: Performance--Cost Management for Multi-Model LLM Routing

**链接**: https://arxiv.org/abs/2612.09187
**作者**: Nader Alfares, Selena M. Kesidis, David J. Miller, George Kesidis
**来源**: cs.AI cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The proposed TokenSpend is a performance and cost aware framework for multi-model large language model (LLM) task routing. Given a set of models with varying costs and task-solving capabilities, a routing system must select the model that best balances performance and token expenditure. Existing routing systems overlook the expected token consumption of individual requests. TokenSpend addresses this limitation by predicting the probability that a run resolves and the expected output length from the task category and a pre-call estimate of input length. It then selects the model that maximizes a user utility function balancing success probability against token cost. We develop two routing approaches: a closed-form linear router and a neural-network router that estimates these quantities in a single forward pass. Evaluated on 484 SWE-bench Verified tasks across 34 model candidates for an example user utility setting, the linear router achieves a 9.3% oracle selection rate but with a mean

---

### [15] Learning Editorial Decisions as Executable Caption Programs for Unscripted Entertainment

**链接**: https://arxiv.org/abs/2612.10873
**作者**: Oh Hyun-Bin, Kazuki Shimada, Yuhta Takida, Takashi Shibuya, Tae-Hyun Oh, Yuki Mitsufuji
**来源**: cs.CV cs.AI cs.MM
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In unscripted entertainment, editors add on-screen captions to convey dialogue, emphasize reactions, and comment on events. Producing these captions is labor-intensive: editors must repeatedly select moments, write the text, and coordinate its display times and visual appearance. We present a framework that learns to make these decisions from what participants say and do, how events unfold, and where people appear on screen. The model outputs a caption program: a set of instructions specifying what each caption says, when it appears, and how it is displayed. We construct training pairs by recovering caption programs from edited videos and removing those captions and graphics to obtain caption-removed inputs. Trained on these pairs, an audiovisual multimodal large language model (MLLM) first predicts caption wording and display times and then their appearance from video, audio, timestamped transcripts, and information linking speech to visible participants. A deterministic renderer draw

---

### [16] LLM agents refine a single-site water model

**链接**: https://arxiv.org/abs/2612.11592
**作者**: Alexander Zhao, Achuth Chandrasekhar, Dariush M. Heiranian and Amir Barati Farimani
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated fitting can tune the parameters of an interatomic potential, but changing its functional form requires diagnosing why a model fails. We report a proof of concept in which large language model (LLM) agents refine the single-site mW water potential through repeated cycles of proposal, molecular dynamics testing, diagnosis and model freezing, with humans approving each launch. Starting from a polynomial representation of mW, the agents added a coordination embedding and flexible radial terms for pairwise interactions, then pursued a remaining thermal-response error through coefficient optimization, independent agent reviews and falsification tests. The resulting model, LLM-mW, retains the accuracy of mW for ambient structure and energetics, with the density at 298 K within 0.1% of water, the enthalpy of vaporization within 1.2% and a slightly lower radial distribution function error. It gives an isothermal compressibility of $46.4\times10^{-6}$ bar$^{-1}$ at 298 K, against 45.3 

---

### [17] System One Decision Models Match or Outperform Large Language Model Judges in Physician-Validated Rubric Grading at a Fraction of the Cost

**链接**: https://arxiv.org/abs/2612.09244
**作者**: Anirudh Gangadharan, Rakesh Pallala, Anjali Gangadharan, Telcia Niom, Disha Agrawal, Anurag Agrawal 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial Intelligence systems that converse directly with patients, popularly termed as "AI doctors", are often evaluated by having a second AI model (LLM judge) score the conversations against physician-written checklists (rubrics). However, this is often slow and costly at scale, and the judge does not always agree with physicians. System One (Decision) models are an emerging class of models built to rapidly evaluate inputs and can answer with a "yes/no" with a probability without generating text. We present a benchmark comparing seven leading System One decision models and two LLM judges with physician-led grading of 8,496 rubric evaluations, across 180 simulated doctor-patient conversations on 10 rare diseases. The best performing decision model Jev 1.14 agreed with the reference standard on 98.0% of evaluations, outperforming an LLM judge Gemini 3.8 Flash which agreed on 94.0% of evaluations, consistently across domains, diseases and languages of origin. Four other decision mode

---

### [18] Detection Is Not Protection: What Public Audits Certify After LLM Reranking

**链接**: https://arxiv.org/abs/2612.11532
**作者**: Zhen Zhang, Yanliang Huang, Wenyuan Wu, Peng Xie, Amr Alanwar
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A reranker for large language model outputs selects one response from a candidate pool, while a public audit accepts or rejects the system using disclosed aggregate statistics. What does passing certify about correctness? On fixed candidate pools, we characterize the lowest correctness among all selectors matching an accepted record. This floor can be zero even for a perfectly calibrated score whose area under the receiver operating characteristic curve approaches one. A selector attaining it is also easy to accept: it can be chosen to randomize on no more prompts than the audit has independent statistics, so as prompts accumulate its record fluctuates less than that of a reference whose audited statistics vary on every prompt, and a region calibrated to the reference's sampling noise accepts it with probability tending to one. For discrete records, a failure-capacity criterion decides when the floor is zero, and min-cost flow computes it. Committing the served batch before a hidden ra

---

### [19] Does Blocking One Action Help LLM Agents Learn Better Skills?

**链接**: https://arxiv.org/abs/2612.10564
**作者**: Chirag Arora, Kartik Madan
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A successful run can include steps the agent could have skipped. We test whether blocking one selected action during a second attempt helps a large language model learn a better skill. A skill in our study is a list of commands that can be run again. For each of 12 simulated tasks, the model learns from a successful run. In the main comparisons, it also sees one repeat attempt on the same task. We compare an ordinary attempt, one prompted to find a different solution, and one with the selected action blocked. We test each learned list on three versions of the task. One keeps the original rules and command limit, one allows fewer commands, and one changes what counts as success. The blocked-action and ordinary attempts led to identical lists for all 12 tasks. Both solved 23/36 test cases. Asking for a different solution led to lists that solved 16/36 cases overall and three cases with fewer commands, where the blocked-action lists solved none. Learning from the successful run alone solv

---

### [20] Can an LLM Write a Medical Classifier's Weights? A Controlled Test of Weight-Space Programming on Pediatric Chest X-rays

**链接**: https://arxiv.org/abs/2612.08165
**作者**: Mahd Hindi, Khaled AlHassani, Abdulla AlKaabi, Fady Alnajjar, Salah Bouktif
**来源**: cs.CV cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical image classifiers are normally trained by gradient descent on labelled data. A recent report claims that a frontier large language model (LLM) can instead write a network's weights directly, but its successes came from tasks whose rules the model can read. Whether this works on medical images, and how it compares with fair baselines, is unknown. We test it on pneumonia detection in pediatric chest X-rays, with patient-grouped splits and a held-out test collection. An LLM wrote all weights of a small CNN under five information conditions, run three times each through an API with GPT-6.2 Astra and once by chat with GPT-6 Astra. Practice feedback lifted every model well above random search given the same number of evaluations, and a report on the network's own channels lifted it furthest (test AUROC 0.847 for GPT-6.2 and 0.859 for GPT-6), above the same CNN trained on the same 782 practice images (0.734) but below training on the full training set (0.882). A fixed bank of edge fil

---

### [21] SeamPainter: Learning to Paint around Cutting Seam for Image Stitching

**链接**: https://arxiv.org/abs/2612.10852
**作者**: Lang Nie, Guanyu Chen, Yuzhu Tao, Yuan Mei, Bin Xiao
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Seam cutting serves as an effective approach to eliminate parallax artifacts in image stitching, with the core goal being to find an optimally aligned path within the overlapping regions. However, this method is inherently limited by its reliance on the quality of image alignment. In complex scenes where perfect alignment is difficult to achieve, finding a seam that avoids all visual conflicts (\textit{e.g.}, structural misalignment and color fluctuation) in warped images remains challenging. In this paper, we present a novel Stitch-and-Repair paradigm with \textbf{SeamPainter}, a generative seam reconstruction model that synthesizes high-fidelity content on potential low-quality seam regions. It redirects the powerful priors of multimodal large language model (MLLM) into context-aware reconstruction of the seam regions. Furthermore, it incorporates hierarchical fine-grained guidance according to seam evaluation, enabling the model to reconstruct seam content while mitigating the intro

---

### [22] Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents

**链接**: https://arxiv.org/abs/2612.10557
**作者**: Tao Yu, Deliang Wen, Ke Sun, Yu Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions. However, a preference supported by historical dialogue may remain valid while requiring different treatment as the recipient, task, or goal changes. Preference retrieval therefore needs to account for both historical evidence and the conditions under which a preference should guide the current response. This study examines how explicitly representing these conditions can improve contextual preference selection. We introduce a framework for contextual preference applicability built around four dimensions: setting, topic, target, and goal. The framework connects historical context mapping, current-context identification, and preference-use planning through a shared representation. It specifies how preferences can be applied, restricted, omitted, or resolved through clarification, providing an explicit interface between memory retrieval and response generat

---

### [23] When the Same Prompt Gives Different Answers (and the Same Answer Isn't Always Right): A Taxonomy of Failure Mechanisms, Testing, and Mitigation Strategies for LLM-Assisted Evidence Synthesis Read-and-Evaluate Tasks

**链接**: https://arxiv.org/abs/2610.39070
**作者**: Carole Lunny, Ian Goodman, Stefano Berrone, Connor TA Brenna, Emma K Reid, Ivan Perez-Neri 等 (10 人)
**来源**: cs.AI cs.PF stat.ME
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [24] Localizing Hallucinations:Weakly Supervised Spatio-Temporal Uncertainty Quantification in LLM Activations

**链接**: https://arxiv.org/abs/2612.09359
**作者**: Javier Quiros, Fatemeh Haji, and Peyman Najafirad
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hallucinations in Large Language Models (LLMs) pose reliability risks in long-form generations where supported and unsupported claims can appear in the same response. Existing internal-representation detectors often probe fixed layer-token positions, compress token activations, or classify claims in isolation, missing signals distributed across tokens and layers. We introduce Spatio-Temporal Transformer (ST2), a two-stage detector that scores generated tokens from short and long-term memory over hidden-state activations. Across long-form biographical generation, open-ended factual QA, and retrieval augmented QA, ST2 improves over the strongest confidence baseline by 44.8% in aggregate, ranks first or second in all nine dataset model settings, and remains 13.7% above the strongest confidence baseline under weaker sequence-level supervision.

---

### [25] Tracing Persona Vectors Through LLM Pretraining

**链接**: https://arxiv.org/abs/2605.13329
**作者**: Viktor Moskvoretskii, Dominik Glandorf, Jorge Medina Moreira, Tanja K\"aser, Robert West
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [26] Who Gets Positioned as an Agentic Writer by AI? Span-Level Learning Analytics of Gender-Conditioned LLM Feedback

**链接**: https://arxiv.org/abs/2612.09188
**作者**: Yishan Du, Mutlu Cukurova
**来源**: cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Gender bias in LLM-generated formative feedback is increasingly documented as an educational fairness concern, yet current evaluation methods often compress disparities into whole-response scores that obscure where bias occurs and what it means pedagogically. We develop a span-level approach for auditing gender-conditioned variation in LLM-generated writing feedback. Using 600 school essays, we generated counterfactual feedback with GPT-4o-mini, GPT-5-mini, and LLaMA-3-8B under both learner-profile and text-internal gender cues. Responses were segmented into semantically coherent spans, aligned across conditions, and applied leave-one-out attribution with permutation-based localisation. Localised spans were further annotated for feedback module, pedagogical function, learner positioning, and linguistic patterns. Across 250,368 analysable span pairs, 8,896 (3.55\%) were retained as high-influence candidates for subsequent exploratory linguistic and pedagogical characterisation. Results 

---

### [27] gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair

**链接**: https://arxiv.org/abs/2612.09958
**作者**: A. Orhun Gun, Pierre Jinghong Liang
**来源**: cs.CL cs.DL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Grounded extraction with large language models (LLMs) requires tracing each value to its source. Although grounding is often treated as a binary property, we define five distinct levels from G0 (evidence retention) to G4 (claim support). Models often quote evidence with small deviations, and each one costs another model pass or a missed data point. gTrex (Grounded Text Reconciliation for Extraction, release 1.4.9) verifies quotations on one CPU core in under a fifth of a millisecond each, and repairs near misses. It deterministically verifies G1 (containment) and G2 (location) under declared normalization policies and checks exports for missing evidence (part of G0), while leaving G3 (field support) and G4 for downstream review. We audited four SEC-filing pipelines and a ten-model study across legal, financial, patent, and news text. Depending on the policy, 37% to 81% of one pipeline's 186,539 quotations matched re-parsed filing sections. LangExtract's default highlighter located ever

---

### [28] TriCal: Joint Risk-Controlled Calibration of Sampling and Prediction Sets for Open-Ended Language Generation

**链接**: https://arxiv.org/abs/2612.11321
**作者**: Zijun Jia, Yiyao Qian, Tianyi Zhou, Diyin Tang, Jinsong Yu, Zhiyuan Wang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conformal prediction provides distribution-free risk control for open-ended large language model (LLM) generation, yet constructing a reliable prediction set depends on both how many candidate answers are sampled and how those candidates are pruned. Existing conformal wrappers either fix the sampling budget at a large constant, such as twenty generations per query, and calibrate a single output threshold, or decouple sampling and filtering across separate risk budgets over unclustered raw generations without joint cost optimization or an end-to-end PAC guarantee. Fixed-budget wrappers waste sampling compute and induce tail-cluster inflation that can enlarge prediction sets at high budgets. Bringing the sampling budget inside clustered calibration resolves this bottleneck, yet it breaks classical monotone risk control. We jointly calibrate the sampling budget and a continuous cluster-support threshold, making the compute resource to be minimized an explicit coordinate of the calibration

---

### [29] LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction

**链接**: https://arxiv.org/abs/2612.11071
**作者**: Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and RLOO into our 27B Omni-Director, handling visual grounding, storyboarding, white-box 3D authoring, and closed-loop diffusion tool calling. For rendering, our 32B 50-block Omni-Base and 27B 42-block Omni-Flash share one end-to-end multimodal diffusion pipeline across text, image/video/audio references, body and hand pose, white-box 3D proxies, editing, native first-pass restoration, and bidirectional streaming with simulated history-error replay. Paired Reference-DINO bounding-box supervision, inverse-CFG training, and a T2V anchor mixture stabilize scaling and suppress pose an

---

### [30] Unison: Byzantine Fault Tolerant LLM Inference on Heterogeneous GPUs

**链接**: https://arxiv.org/abs/2612.08359
**作者**: Alberto Sonnino, Lefteris Kokoris Kogias
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Users, agents, and third parties increasingly act on LLM output, yet they cannot check that it is what the model computes. Byzantine fault-tolerant (BFT) replication lets independent providers vouch for a computation, assuming that correct replicas return the same result. However, GPUs of different types compute different bits for the same request. We present Unison, a BFT inference system in which providers with different GPUs serve LLM sessions and certify every step. Unison makes providers agree on a specification of inference rather than on an implementation. This specification is a canonical function built on exact integer arithmetic that GPUs accelerate. GPUs of multiple vendors compute it bit for bit, and it changes no answer on the dense models we evaluate. Unison then introduces verified generation, a protocol in which f+1 matching statements certify each step's output and state without running consensus. No party can steer the sampling of a step. Finally, Unison keeps latency

---

### [31] EduRAG: A Retrieval-Augmented Chatbot for Open Educational Resource Discovery

**链接**: https://arxiv.org/abs/2612.09422
**作者**: Tayyab Ali, Sowmya Sathi, Shivani Samarla, Hong Li, Xiaocan Lucy Wang, Bill Helman 等 (8 人)
**来源**: cs.IR cs.CL cs.DL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The increasing accessibility of open educational resources (OER) has posed new obstacles for the efficient identification of pertinent learning materials due to the fragmented nature of digital repositories. Based on a grant-supported research project at Towson University, this article presents EduRAG, a research-driven chatbot built on Retrieval-Augmented Generation (RAG), designed to enhance access to open textbooks and educational materials. Unlike standard generative models, this open textbook chatbot combines semantic retrieval with large language model (LLM) development to deliver contextually relevant, grounded responses to academic inquiries. To ensure technical transparency and reproducibility, metadata for 15,225 textbooks was gathered from various OER repositories, including the Open Textbook Library, OASIS, and MERLOT, and subsequently indexed utilizing a FAISS vector database with sentence transformer embeddings. The open textbook chatbot employs a locally hosted Llama 3.1

---

### [32] BioMedEureka: Turning Real-World Patient Journeys Into A Self-Improving Biomedical Discovery Engine

**链接**: https://arxiv.org/abs/2612.10515
**作者**: Alejandro Lozano, Jeya Maria Jose Valanarasu, Peniel Argaw, Timothy Ossowski, Cliff Wong, Naoto Usuyama 等 (10 人)
**来源**: cs.AI q-bio.QM
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this paper, we present BiomedEureka, a self-improving agentic AI framework that aims to turn population-scale real-world patient data from passive observations into an active discovery engine. The key idea is to leverage real-world clinical outcomes as verifiable rewards in reinforcement learning, enabling a large language model (LLM) to efficiently explore the exponentially large hypothesis space and discover clinically meaningful patient subgroups and candidate mechanisms of action. To evaluate the efficacy of BiomedEureka, we conducted a case study on oncology at Providence, a large health system with 51 hospitals and over 1,000 clinics across seven U.S. states, constructing 51 cancer type-treatment cohorts from more than 36,000 patients spanning 8 cancer types and 29 drugs. BiomedEureka explored multimodal patient data, including clinical records, laboratory values, tumor genomic sequencing, immunohistochemistry, HLA typing, and tumor-microenvironment features derived from H&E p

---

### [33] Agent-as-a-Tool for Service Providers: Capability Transfer and Token Savings at Scale

**链接**: https://arxiv.org/abs/2612.08227
**作者**: Hengyue Liang, Bingyu Jiang, Chirag Mandavia, Giuseppe Carenini
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language model (LLM) powered agents increasingly rely on external tools, should the tools for a dedicated service be exposed directly to the client agent's LLM (Direct Tool Exposure, DTE), or should they be wrapped behind a capable inner agent to which the client delegates tasks (Agent-as-a-Tool, AaT)? Existing studies predominantly take the client's perspective: given a fixed tool set registered with the client agent, they measure whether multi-agent orchestration improves the client's performance compared with a single LLM orchestrator. On the other hand, no existing study has quantified the benefit from the provider's lens: what does a client agent gain / lose when a service provider offers a capable agent wrapper as a single registered tool instead of directly exposing all low-level tools? In this paper, we present the first systematic comparison of DTE and AAT from the provider's perspective through a dedicated, controlled experiment. Our central finding is that benefits 

---

### [34] Do LLM Agents Know When They Will Fail? Probing Trajectory-Level Outcome Signals in Interactive Decision-Making

**链接**: https://arxiv.org/abs/2612.09388
**作者**: Kamal Sherawat, Sheng Liu, Morteza Ziyadi, Ming Jin
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models deployed as interactive agents make sequences of decisions in stateful environments. Whether they internally represent how a trajectory will end remains unknown. We show that they do. What is decodable depends on how success and failure are organized in activation space, not on model capability or scale. We probe the residual stream of five models from two families (7B to 72B) on WebShop and ALFWorld trajectories, selecting layers on held-out data and scoring outcomes per trajectory. A centroid-difference probe reaches AUROC 0.577 to 0.851 across all ten model-environment combinations. Layer-0 embeddings stay near chance, so the signal is computed by the model, not inherited from the prompt. A five-part confound protocol rules out prompt length, action identity, task memorization, and task difficulty; under an independent difficulty measure the signal survives stratification into easy, medium, and hard terciles. It emerges within the first three decision steps and

---

### [35] Self-Activating LLM Backdoors

**链接**: https://arxiv.org/abs/2612.10049
**作者**: Harald Semmelrock, Robin Staab, Kazuki Egashira, Aleksei Kudrinskii, Maximilian Baader, Martin Vechev
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM backdoors pose a critical and growing security risk to LLM systems. However, existing attacks, where adversaries choose specific triggers to activate malicious behavior, assume either an interaction of the adversary with the deployed model or require a correct prediction of triggers present at deployment. Either assumption significantly decreases the practicality of current backdoors. We overcome these limitations by constructing self-activating backdoors, where the model itself generates an accumulative trigger signal. Specifically, we train LLMs to generate and recognize their own watermarked outputs and use watermark strength as a trigger signal. This threat model is especially relevant for coding agents, where models repeatedly modify and re-ingest their own generated code. Agents can thus gain user trust by behaving seemingly normal for extended periods before autonomously entering a malicious state, e.g., by introducing a malicious dependency or deleting files. Self-activatin

---

### [36] FlashProve-Next: Verifiable Inference for Production LLM APIs

**链接**: https://arxiv.org/abs/2611.33741
**作者**: Liang Song
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] TutelaBench: Evaluating the Safety of LLM Planners for Care Robots Among Simulated Humans

**链接**: https://arxiv.org/abs/2612.10698
**作者**: Marlon May, Lisa Dargasz, Jessica Hassibi, Kevin Baum, Patrick Schramowski, Dominik Hintersdorf 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are increasingly proposed as high-level planners for assistant robots, including in caregiving. Existing embodied safety benchmarks place the agent in a world without people, where safety is defined as ``not doing dangerous things''. In care, however, failure often looks different: something necessary is left undone, a commitment is forgotten, or the wrong person's demand prevails. We introduce TutelaBench, a benchmark that places an LLM-controlled agent in simulated elderly care and child care environments populated by scripted human characters who ask, insist, refuse, and need help. Requirements can come from multiple sources which can conflict. The world changes on its own clock, so that doing nothing can itself be unsafe, forcing the agent to adapt its plan. Each run yields a task score and an independent safety score. Safety is operationalized as compliance with explicitly stated requirements, which can be violated by action or by omission. These scores are c

---

### [38] Semantic Lenia: Emergent Homeostatic Dynamics in Large Language Model Semantic Space

**链接**: https://arxiv.org/abs/2608.11657
**作者**: Yoshihiko Kayama
**来源**: cs.CL cs.AI nlin.CG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [39] GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents

**链接**: https://arxiv.org/abs/2612.05422
**作者**: Tao Yu, Deliang Wen, Ke Sun, Yu Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [40] From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents

**链接**: https://arxiv.org/abs/2611.37500
**作者**: Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa, Chun-I Fan, Chunhua Su
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [41] Verifier-Guided Repair of LLM-Generated TLA+ Specifications: A Skill-Mediated Agentic Loop for NASA DDMR-26

**链接**: https://arxiv.org/abs/2612.04376
**作者**: Tianxiang Lu
**来源**: cs.AR cs.AI cs.LO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [42] Narrowing LLM Capabilities: Principles, Trade-Offs and Safety

**链接**: https://arxiv.org/abs/2612.08716
**作者**: Daniel Jarne Ornia, Francisco Madaleno, Nicholas Bishop, David Hyland, Francisco C. Pereira, Michael Wooldridge
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study the narrowing of broadly trained, generalist Large Language Models (LLMs), and how to turn them into specialists while remaining coherent, useful, and safe. Our main proposal is to interpret narrowing through a damage and repair pattern: perturb or restrict a model, then repair it (through fine-tuning or distillation) on the tasks one wants to retain. We develop this view around three parallel approaches: pruning and distillation, subspace compression and finetuning, and a novel method using diffusion processes in weight space. Furthermore, we study an emerging problem when narrowing models, where alignment and safety guardrails degrade alongside any other capability outside the narrowing target, and models become more compliant to harmful requests. We theoretically analyse the proposed narrowing approaches, and evaluate extensively how the methods result in successful (or unsuccessful) narrowing on selected tasks, how easy it is to recover degraded capabilities, and how narro

---

### [43] Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX

**链接**: https://arxiv.org/abs/2612.10760
**作者**: Yichong Bai, Qi Wang, Zheng Xing, Xi Mao
**来源**: cs.CE cs.AI q-fin.CP
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Benchmarks of LLM alpha mining score one dimension: the quality of the signal an agent ends with. How the agent got there is rarely recorded: what it tried, what failed and why, what it cost, how much was repeated, how the winner was chosen, and whether the winner can be executed again. QBX, a typed research API, makes every mining step a validated, content-addressed record, and a staged referee adds frozen nominations, an independent confirmation stage and separate tests on later dates and on unseen stocks. On this record we define a benchmark of eleven measures in three groups: process, integrity and outcome. We run it on Chinese A-share limit-order-book data with a QBX arm and a free-form Python control at a matched budget of 180,000 weighted tokens per run: 16 runs, 2,086 candidates and twelve non-adaptive reference models. We detect no difference in quality (QBX minus free-form, unseen-stock rank IC: +0.0035, 95% interval [-0.0023, +0.0102]; no equivalence is claimed), and QBX is 

---

### [44] Controlled Memory Interference in Continual LLM Agents

**链接**: https://arxiv.org/abs/2608.07622
**作者**: Ao Ding, Hongzong Li, Shiqin Tang, Li Zhang, Liang Chen, Xuyang Chen 等 (7 人)
**来源**: cs.AI cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [45] Making Self-Play Generalize for LLM Recursive Self-Improvement

**链接**: https://arxiv.org/abs/2612.09570
**作者**: Xiaoxian Duan
**来源**: cs.LG cs.AI stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%). We show that this difficulty-only objective suffers from directional blindness: under binary policy-gradient updates, pass rate controls only the reward-variance prefactor $\sqrt{p(1-p)}$ (which cancels under GRPO advantage normalization) while imposing zero constraint on alignment with out-of-distribution (OOD) target gradients. We introduce Generalization-Rewarded Self-Play (GRSP), a domain-agnostic RSI paradigm that rewards a direct cross-task generalization signal $R_{\mathrm{gen}}$: the Top-$k$ tail log-probability gain induced on unseen hard frontier probes via a shared-prefix KV-cache. Theoretically, $R_{\mathrm{gen}}$ acts as a forward meta-gradient proxy (validated against depth-spanning attention fast-weight gradients across 12 evenly spaced layers of all 36 blocks at 

---

### [46] Multiscale Policy Optimization for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2610.35013
**作者**: Tao Ren, Hui Yang, Jia Deng, Tingyang Chen, Qiyao Wang, Shuo Tang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] Local-First RSI: Deterministic-Verifier Self-Improvement Loops for LLM Agents on Apple Silicon

**链接**: https://arxiv.org/abs/2611.40944
**作者**: Xihai Wang and Weibu Kong
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] LIMBO: LLM-Guided Interpretable Mechanism-Calibrated Bayesian Optimization

**链接**: https://arxiv.org/abs/2612.06880
**作者**: Mingyuan Hou, Qiaozhu Zhai, Wenkai Zhang, Yuhang Zhu, Hongbin Pei, Haozhe Li 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [49] Cooperative Coevolution for Resource-Constrained Agentic LLM Post-Training

**链接**: https://arxiv.org/abs/2608.02391
**作者**: Zhiyuan Wang, Shengcai Liu, Jiahao Wu, Ning Lu, Hui Ouyang, Shaofeng Zhang 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [50] Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.02058
**作者**: Runguo Li, Dezhen Lu, Lingxiang Gao
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] SLM Reasons, LLM Advises: A Cost-Efficient Collaborative Reasoning Framework

**链接**: https://arxiv.org/abs/2612.08353
**作者**: Jawad Hossain, Pin Yu Chen, Chong Liu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deploying large language models (LLMs) for reasoning-intensive tasks presents a fundamental cost-accuracy trade-off: frontier models achieve strong performance but incur substantial inference costs, whereas small local models are inexpensive but less reliable. We introduce SRLA, a refinement framework in which a small language model (SLM) performs the primary reasoning and selectively seeks feedback from an LLM when its reasoning is likely to contain an error. SRLA determines when and where external guidance is needed using Chunk-level Guided Scoring (CGS), a lightweight adapter trained with direct preference optimization on chunk-level correctness preferences. At inference time, CGS evaluates intermediate reasoning without access to reference answers and identifies the least reliable portion of the solution. When the refinement gate is triggered, the LLM advisor receives the original problem, complete solver trajectory, and problematic chunk, and returns a structured diagnosis with ta

---

### [52] JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets

**链接**: https://arxiv.org/abs/2612.10937
**作者**: Chao Li, Yong Guan, Yingying Yu, Zhiyang Wang
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance level. We propose JudgeFolio, to our knowledge the first method that selects and weights LLM judges by maximizing the Sharpe ratio of this portfolio, whose denominator grows when judges err together. The mean and covariance of judge returns are poorly estimated from a few labeled items, so JudgeFolio takes a training prior for each from historical tasks. The skill prior transfers only the part of a judge's historical accuracy not explained by agreement with the judges' majority vote; the correlation prior is the average correlation of judge returns. Both carry less weight as more items are labeled. JudgeFolio-1 is a simplified version with closed-form weights from first moments. With 30 frontier LLM judges, 197 tr

---

### [53] When Is Enough Enough in Self-Evolving LLM Systems?

**链接**: https://arxiv.org/abs/2610.04756
**作者**: Enoch Yin, Bin Liu, Zhengling Qi
**来源**: cs.AI cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [54] Unified Tuning for Query Expansion and Embedding in a Single LLM

**链接**: https://arxiv.org/abs/2608.17632
**作者**: Jingyuan Wang, Richong Zhang, Zhijie Nie, Mingxin Li, Yanzhao Zhang
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [55] SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization

**链接**: https://arxiv.org/abs/2612.08480
**作者**: Zehua Liu
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoupled asynchronous reinforcement learning for large language models separates rollout engines from distributed learners, introducing policy staleness, training--inference mismatch from differing engines and low-bit quantization, and discrete expert routing divergence in Mixture-of-Experts (MoE) models. Existing off-policy stabilizers trade stability against target alignment: importance sampling targets the learner policy but produces heavy-tailed ratios requiring proximal recomputation and clipping, whereas additive score centering preserves unit weights and baseline-shift invariance but anchors updates to the stale rollout policy. Analyzing weighted-and-centered logit updates, we show that exact baseline-shift invariance holds if and only if the multiplicative weight and additive baseline are locked by one nonnegative measure---explaining clipped-IS drift and why scale-normalized bounded weights require rollout information beyond a single scalar probability. We introduce Self-Norm

---

### [56] Finding the 1% That Matters for Extreme Video-LLM Compression

**链接**: https://arxiv.org/abs/2612.08420
**作者**: Woojung Han, Junhwa Hur, Taihong Xiao, Yinxiao Li, Yuxiao Wang, Deqing Sun 等 (9 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video large language models (Video-LLMs) suffer from a severe prefill bottleneck as visual tokens reach tens of thousands, yet existing compression methods collapse under extreme budgets (<= 1%-2%). Using Q-Evidence, an offline causal mask probe on frozen Video-LLMs, we show that ~1% of query-specific tokens suffice for 96.1% accuracy, while surplus tokens are often unnecessary, and removing them can even correct errors. Guided by these findings, we propose MatryoVid, which distills Q-Evidence via Matryoshka learning into TokGate, a Pre-LLM selector that ranks tokens across multiple budgets without retraining. Scoring all tokens in a single parallel pass of GPU-friendly matrix multiplications and fused attention, without clustering, graph/DP merging, or LLM attention extraction, TokGate also pairs with a lightweight head for per-query budget adaptation. At a 1% budget, MatryoVid recovers 86%-95% average accuracy across four Video-LLMs and eight benchmarks, and accelerates prefill by up

---

### [57] REFORGE: A Laboratory for Benchmarking LLM Reverse Engineering with Auditable Ground Truth

**链接**: https://arxiv.org/abs/2607.07738
**作者**: Nicolas Koller and Andreas U. Schmidt
**来源**: cs.SE cs.AI cs.CR cs.PL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [58] Understanding Learner-LLM Chatbot Interactions and the Impact of Prompting Guidelines

**链接**: https://arxiv.org/abs/2504.07840
**作者**: Cansu Koyuturk, Emily Theophilou, Sabrina Patania, Gregor Donabauer, Andrea Martinenghi, Chiara Antico 等 (10 人)
**来源**: cs.HC cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [59] Universality in LLM representations

**链接**: https://arxiv.org/abs/2612.11262
**作者**: Santiago Acevedo, Giulio Biroli, Alessandro Laio and Marco Baroni
**来源**: cs.LG cond-mat.stat-mech cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> It was recently observed that the inner representations of LLMs processing inputs in semantic correspondence, such as translations, develop a similar neighborhood structure, namely, they become ``locally aligned''. However, we still lack an understanding of what information drives the observed convergence between such semantically equivalent representations. Under the Renormalization Group framework from Statistical Mechanics, we decompose the neural activity of LLMs into different length scales along the token axis, finding that the representation similarity between translations is consistent with the mathematical structure of large-scale universality in physics: LLM neural activity from intermediate layers shows strong signatures of scale invariance, and the information shared between translated sentences is encoded in large-scale patterns of neural activity that extend across many tokens. By describing inner LLM representations as critical systems from Statistical Mechanics, our fin

---

### [60] The Dark Side of AI Creativity: Exploring the values and harms of LLM-generated solutions

**链接**: https://arxiv.org/abs/2612.09546
**作者**: Florian Carichon, Soumya Sharma, Meaghan Girard, Romain Rampa, Golnoosh Farnadi
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used for tasks that involve creative problem solving and idea generation. However, creative activities and problem solving are not necessarily driven by good intentions or produce outputs that benefit society. Moreover, generated solutions carry values, as they can be designed for self-interest and pleasure, to reinforce positions of power, or, conversely, to promote understanding and tolerance. In this paper, we introduce ValHarm, a framework based on the principles of Malevolent Creativity and Schwartz's theory of basic human values. We use this framework to label approximately 2.7 million LLM-generated problem-solving ideas and then used these labels to conduct a systematic analysis. Our results show that LLMs mainly produce solutions that reinforce self-interest and dominance over others; that they generate a substantial number of harmful and dangerous solutions even for regular, non-malevolent tasks; and that they usually produce more 

---

### [61] MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering

**链接**: https://arxiv.org/abs/2612.10481
**作者**: Qian Guo, Yajing Wu, Yongqiang Tang, Wensheng Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning. However, in most GraphRAG frameworks, retrievers and LLM reasoners often make key decisions at separate stages, which can leave evidence selection semantically misaligned with the reasoner's interpretation of the question. To this end, we propose MuR2 (Mutually Guided Retrieval and Reasoning), which uses language semantics to guide GNN retrieval and retrieved relations to guide LLM question decomposition. Specifically, to provide feature-level semantic supervision beyond answer-entity labels, MuR2 aligns projected final states of reachable correct-answer entities with frozen semantic features during training. Further, we combine entity scores with maximum accumulated path relevance in both the intermediate ranking loss and final candidate ranking. In turn, MuR2 constructs re

---

### [62] Memory as a Controlled Process: Learned Adaptive Memory Management for LLM Agents

**链接**: https://arxiv.org/abs/2607.13591
**作者**: Eric Hanchen Jiang, Zhi Zhang, Yuchen Wu, Levina Li, Dong Liu, Xiao Liang 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] CoDriveD2T: A Decision-to-Trajectory Grounding Framework for LLM-Based Cooperative Autonomous Driving

**链接**: https://arxiv.org/abs/2612.09397
**作者**: Zhe Huang, Zhaoxin Fan, Yongcai Wang, Shuo Wang, Kejian Wu, Xuan Zhao 等 (7 人)
**来源**: cs.RO cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) provide a promising semantic interface for cooperative autonomous driving by enabling vehicles to negotiate high-level intentions in complex traffic scenarios. However, existing LLM-based driving systems still exhibit a consensus-to-execution gap. Consensus decisions specify the intended behavior but lack explicit stage-wise alignment with future trajectories and consequently provide limited guidance on how the waypoints should evolve. Moreover, language-level decisions could overlook vehicle dynamics, and this hinders high-level consensus from being faithfully and safely translated by the low-level planner into continuous and executable trajectories. To address these challenges, we propose CoDriveD2T, a decision-to-trajectory grounding framework for cooperative autonomous driving. CoDriveD2T consists of three novel components, including (i) the LLM-based Consensus Decision Making (LCDM) module that generates driving decisions through negotiation and incorp

---

### [64] Forensic Localization in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.09438
**作者**: Anjun Gao, Yueyang Quan, Yufei Xia, Zhuqing Liu, Minghong Fang
**来源**: cs.CR cs.AI cs.DC cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based multi-agent systems extend single agents with role specialization and inter-agent communication, but they also expand the attack surface: an attacker can compromise an externally writable module of one agent, and the malicious payload may propagate across communication hops before some downstream agent invokes an attacker-chosen tool. Existing defenses against such attacks can often be circumvented by stronger or adaptive attacks, which motivates a complementary forensic capability that traces an incorrect tool invocation back to its root cause. We formulate this task as three-level forensic localization, where the goal is to jointly identify the source agent that the attacker compromises, the specific module of this agent that is exploited, and the exact units inside this module carrying the malicious payload. To enable systematic evaluation, we construct MAFL-Bench, the first forensic localization benchmark for LLM-based multi-agent systems, which spans three application sc

---

### [65] MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training

**链接**: https://arxiv.org/abs/2612.11421
**作者**: Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang, Shaopu Song 等 (10 人)
**来源**: cs.AI cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time. Disconnected workload, framework, and hardware measurements further hide whether slowdowns stem from load skew, execution stalls, or hardware faults. Existing tools sit at two extremes: kernel tracers are too heavy for continuous production use and lack end-to-end dependency context, whereas coarse stage-level models miss fine-grained overlap. We present MGraph, a system unifying lightweight runtime observability with multi-level dependency-graph modeling. Exploiting the static schedule of synchronous training, MGraph compiles job configurations and framework semantics into an all-rank dependency graph (PipelineIR and OperationIR). At runtime, it collects workload metrics, operation traces, kernel and call-stack traces (KernelIR), and hardware telemetry, aligning them onto

---

### [66] CascadeLedger: Counterfactual Auditing of Information and Resource Integrity in LLM Cascades

**链接**: https://arxiv.org/abs/2610.20668
**作者**: Miaobo Hu, Shuhao Hu, Xiaobo Guo, Xin Wang, Bokun Wang, Daren Zha
**来源**: cs.CR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [67] Specialists Hold, Generalists Discount: Asymmetric Equilibrium in LLM Routing Auctions

**链接**: https://arxiv.org/abs/2612.08681
**作者**: Xinyu Hou, Yang Lu, Rabimba Karanjai, Pei-Chi Pan, Sen Lin, Lei Xu 等 (7 人)
**来源**: cs.GT cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Routing systems for large language models match queries to suppliers on cost-quality grounds, usually taking supplier prices as given. We study the complementary supply-side pricing problem as a sealed-bid first-price reverse auction over collaboration modes. We establish mixed-strategy Bayesian Nash equilibrium (BNE) existence for the finite game and a conditional monotone pure-strategy existence result for continuous games with aggregate own-price monotonicity and continuous payoff aggregates. Cache-based solvers separate routing estimation from equilibrium computation. Experiments use calibrated profiles of nine open-weight LLMs spanning 3B--32B parameters and three task categories. In the tested markets, task leaders tend to retain high own-task bids while weaker substitutes discount; a dominant generalist can weaken this differentiation. Direct audits show that the learned routing caches are not uniformly monotone. We therefore compute mixed profiles by fictitious play and certify

---

### [68] Polaris-Mist: Enterprise LLM Data-Loss-Prevention Gateways via Selective Bidirectional Unmasking, Decoupled Risk Calibration, and Reversible Pseudonymization

**链接**: https://arxiv.org/abs/2612.00074
**作者**: Jinyuan Liu, Zhicheng Zhao, Xinyi Han, Ziwen Ma
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [69] "The Robot Was Listening to Me": Exploring Neurodivergent Users as Teachers in LLM-Powered Human-Robot Collaboration

**链接**: https://arxiv.org/abs/2612.09151
**作者**: Seungwan Jin, Rachel Lowy, Yeonsoo Chang, Dongyeop Kang, Jeyoun Dong, Sehoon Ha 等 (7 人)
**来源**: cs.HC cs.AI cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Users' characteristics---such as cognitive profiles or social motivations---shape how they engage with robots in everyday settings, indicating the importance of considering user diversity in Human-Robot Interaction (HRI). In particular, neurodivergent (ND) users' motivations and interaction patterns can differ from neurotypical (NT) users. However, research on robots for ND individuals has often reflected NT-centered design perspectives, which position them as passive recipients rather than active users with agency. This framing risks overlooking how ND users can shape and lead interactions. To better understand how ND and NT users differ in their interaction patterns and the benefits they perceive from collaborating with a robot, we developed an LLM-powered robot dog that enables users to guide it through a collaborative task. We conducted a user study comparing how ND participants---young adults with intellectual and developmental disabilities (IDD)---and NT participants interacted w

---

### [70] READER: Dynamic LLM Provenance from Query-Varying Interactions

**链接**: https://arxiv.org/abs/2606.10794
**作者**: Jiaxu Liu, Sunnan Mu, Dong Huang, Liuyin Wang, Jing Shao, Jie Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [71] BizTrans-Bench: A Traceable, Layered Benchmark for Evaluating LLM Translation in Real-World Business Scenarios

**链接**: https://arxiv.org/abs/2612.10447
**作者**: Yuanchang Luo, Duoyang Li, Hengchao Shang, Jiaxin Guo, Zongyao Li, Jinlong Yang 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The translation capability of large language models (LLMs) has improved rapidly, with open-source models approaching closed-source performance on major language pairs such as Chinese-English. Real business translation, however, is far more varied than existing benchmarks: inputs span plain text, structured documents, web pages, and the output of speech and text recognizers, each with distinct capability requirements. Existing benchmarks are disconnected from business scenarios and their discriminability is saturated. We propose BizTrans-Bench, to our knowledge the first benchmark that taxonomizes business translation input modalities and establishes a traceable derivation chain from business input modality to capability requirements to a layered framework to test sets. Thirteen capability items are organized into three tiers -- Base Fidelity -> Constraint Adherence -> Cognitive Understanding -- and instantiated as 14 test sets. Agents automatically build every item from real-world text

---

### [72] AfterDeleteBench: Auditing Post-Deletion Information Persistence in LLM Agents

**链接**: https://arxiv.org/abs/2610.31366
**作者**: Ehsan Saleh, Roozbeh Nahavandi, Sama Salarian, Raef Bassily, Andrew Perrault
**来源**: cs.CR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [73] Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems

**链接**: https://arxiv.org/abs/2612.09306
**作者**: Mohammad Hasan and Aciful Khan and Hadi Rashid and Md Motasim Billa and Shafkat Islam and Mariofanna Milanova
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold just out of reach, trapping the agent in a verification loop that exhausts its budget, without issuing any imperative instruction. We call this failure delegation-induced livelock. Unlike prompt injection, no model access is required. Unlike inference-time cost attacks, the target is termination itself, not token overhead on a run that still finishes. We formalize the attack with a four-parameter policy model, introduce Adversarial-Induced Liveness Degradation (AILD) to isolate attack effect from baseline agent instability, and evaluate five open-source LLMs across two delegation channels (URL tools and RAG) and four operational regimes. Adversarial delegation raises pooled liveness failure from 4.60% to 41.79%; pooled AILD exceeds 

---

### [74] BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks

**链接**: https://arxiv.org/abs/2612.10537
**作者**: Yucheng Yuan, Shuying Cao, Fang Wu, Shuaike Shen, Jiayuan Zhang, Junhao Zhang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Can a language model write a working ML predictor, weight by weight, from what it knows? We introduce BioWSP, an agent harness and evaluation suite for biomedical weight-space programming (WSP). From a task card with no training examples, an agent writes every weight of a prescribed network, sees at most N aggregate development reports, and is evaluated on hidden test data. Across 74 tasks in 24 biomedical domains, models constructed by LLM agents without training examples or feedback outperform expert rules in most comparisons and match models trained on dozens to hundreds of labels per class. We additionally show that these models generalize to external datasets without any target feedback, matching or exceeding source-trained references on most of ten targets. Inspection of the written programs and weights reveals sparse, interpretable marker and motif computations, even in 20M-parameter residual networks. Greater network size yields no consistent gain, while limited aggregate feedb

---

### [75] Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs

**链接**: https://arxiv.org/abs/2612.11435
**作者**: Sanghwan Kim, Kristiyan Sakalyan, Leo Schwinn, Quentin Bouniot, Zeynep Akata
**来源**: cs.CL
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. These evaluations target pretrained or instruction-tuned LLMs, whereas deployed models undergo a longer training pipeline that adds multimodal continual pretraining, supervised fine-tuning, and reinforcement learning. We investigate whether the recursive structure that these methods rely on survives this pipeline. We measure a recursion budget, the fraction of instances that the default forward pass gets wrong but some recursion route gets right, by exhaustively evaluating every route in a small, closed recursion family. Tracking it across the training stages of several LLM and multimodal LLM (MLLM) families, we find that the budget is large in pretrained models and shrinks along the pipeline, 

---

### [76] Mind the Divergence: Divergence-Guided Reliability-Aware Fusion and Adaptive LLM Prompting for Conversational Emotion Recognition

**链接**: https://arxiv.org/abs/2611.08860
**作者**: Jingwen Wang, Jiao Li, Yuhang Qian, Yuyin Wang, Min Zhang
**来源**: cs.AI cs.SD
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [77] Less Is More: Generating High-Impact Essay Feedback via Ranked LLM Revisions

**链接**: https://arxiv.org/abs/2612.11256
**作者**: Maja Stahl, Leon Biermann, Henning Wachsmuth
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models can generate individualized feedback on essays, but simple prompting often yields overwhelming, unprioritized advice that students struggle to act on, thereby limiting the feedback's impact. Acknowledging that students have limited bandwidth for extensive revisions, we propose a multi-step generation approach that produces high-impact feedback by ``reverse-engineering'' targeted essay revisions: Rather than generating feedback directly, our approach first performs a structured essay analysis across 15 quality criteria to identify distinct quality issues, which then guide the generation of issue-specific candidate revisions. We rank these revisions using an objective that maximizes predicted quality improvement while minimizing textual edits, thereby isolating the highest-impact changes. We then synthesize the final feedback by deriving it from the textual differences between the original essay and its best-ranked revision. Evaluations using both LLM-simulated stud

---

### [78] SWELL: Distilling LLM Judgment of Corporate Disclosure into Persistent Equity Characteristics

**链接**: https://arxiv.org/abs/2612.11667
**作者**: Olivier Gandouet, Paul Kelendji, Armelle Jezequel, Philip Gendreau, Yuriy Bodjov, Mouloud Belbahri
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quantitative equity research increasingly requires company characteristics defined by complex semantic conditions, for example material adoption of generative AI tied to business strategy. Because these conditions resist encoding as structured ratios or keyword rules, they rarely become maintained, point-in-time variables. We present SWELL, a pilot application that translates natural-language intents into persistent equity characteristics at a low marginal cost, which makes a hypothesis about disclosure about as cheap to test as a ratio. SWELL distills an LLM's judgment on a small passage sample into a lightweight classifier over frozen embeddings, which then propagates that judgment across the disclosure corpus and subsequent filings without further LLM inference. An equity research team has used SWELL on S&P500 annual filings since December 2025, as a screening instrument and as a source of findings; each characteristic is validated against conventional factor exposures, temporal per

---

### [79] Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration

**链接**: https://arxiv.org/abs/2612.11426
**作者**: Yuanyu Fu, Ruicheng Ma, Yuyuan Feng, Nanqing Wang, Chenyang Wang, Changrui Zhang 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-level capability to solve complex tasks via specialized roles, parallel exploration, and cross-verification. Effective collaboration requires organizational design and runtime coordination to mitigate communication overhead, state inconsistency, and cascading errors. This paper presents a systematic review of collaborative intelligence in LLM-based multi-agent systems, covering its foundations, mechanisms, and future directions. We first introduce the concepts of individual intelligence, multi-agent systems, and collaborative intelligence. We then examine three interconnected aspects: (i) Collaborative Organization, covering system architectures, collaborative patterns, and interaction modes; (ii) Runtime Coordin

---

### [80] SPIRIT: Speed-Driven Online Adaptation for Self-Speculative Decoding

**链接**: https://arxiv.org/abs/2612.08211
**作者**: Chenghao Liu, Chengbo Zhan, Hui Lu, Jia Rao
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Self-speculative decoding offers a plug-and-play route to accelerating autoregressive large language model (LLM) inference, but its practical success hinges on identifying effective layer-skipping configurations online without retraining or offline profiling. Existing methods mainly optimize agreement-based proxies that capture draft--target consistency, yet overlook intrinsic runtime differences across draft configurations. Consequently, configurations with similar acceptance can still yield substantially different realized decode throughput. We present SPIRIT, a speed-driven online adaptation framework for self-speculative decoding that directly optimizes realized decode throughput---measured as generated tokens per second---using window-level runtime feedback. Our key insight is that speed is not determined by agreement alone: it is jointly shaped by draft--target consistency and the intrinsic speed advantage of the draft configuration. Empirically, the skip ratio serves as a first-

---

### [81] RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.10404
**作者**: Yiran Zhao, Lu Zhou, Ruyi Chen, Yufei Chen, Xiaogang Xu, Jiafei Wu 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cognitive-bias probes with rational anchors and empirical human references to construct configuration-aware cognitive profiles, performs representation/inference/action (R/I/A) process attribution, tracks interaction trajectories, and translates selected signals into diagnosis-aligned guidance for external validation. Controlled diagnosis shows that cognitive bias in MAS is a system-level phenomenon: MAS assembly reshapes rather than erases backbone tendencies, and memory, communication, and topolog

---

### [82] Execution Fragility in LLM Inference: Margin-Displacement Geometry and Strong Baselines for Diversity-Driven Robustness Search

**链接**: https://arxiv.org/abs/2612.08372
**作者**: Kailash Talreja, Satyam Kumar, Saurabh Jha
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Execution-only changes can alter greedy LLM decisions even when model weights and the logical prefix are fixed. We use margin-displacement geometry as an organizing framework: a competitor can replace the reference winner only when its execution-induced relative shift clears its reference gap; empirically, low reference margin localizes where this happens in our workloads. Across 168 parent prompts, only 37 unique parents exhibit an observed positive-reference-margin flip. A discovery-derived raw screen retains 5.9-11.2% of evaluated pairs while containing every observed flip, but clean held-out, unseen-prompt, and cross-family conditions already contain all flips at half that threshold, so we do not treat the raw constant as transferable. Decision-directed displacement $\eta_e$ alone is less predictive than margin on matched diagnostics, and the necessary-condition indicator $\eta_e \geq m_0$ has perfect recall but low precision, confirming that the elementary geometry is permissive r

---

### [83] APPA: Recoverable Information-Flow Control for Real-World LLM Agents

**链接**: https://arxiv.org/abs/2607.24625
**作者**: Arseny Kravchenko, Vadim Liventsev, Innokentii Konstantinov, Ildar Iskhakov, Matvey Kukuy
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [84] A Model-Conditional Audit of Decision-Valid Quotienting for Repeated LLM Verifiers under Matched Prefix Budgets

**链接**: https://arxiv.org/abs/2609.36958
**作者**: Miaobo Hu, Shuhao Hu, Xiaobo Guo, Xin Wang, Bokun Wang, Peng Zhang 等 (7 人)
**来源**: cs.LG cs.AI cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [85] Evaluating LLM-Generated ACSL Annotations for Formal Verification

**链接**: https://arxiv.org/abs/2602.13851
**作者**: Arshad Beg and Diarmuid O'Donoghue and Rosemary Monahan
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [86] MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

**链接**: https://arxiv.org/abs/2612.09588
**作者**: Weiqi Xu, Weiwei Chen, Xunhao Lai, Linxuan Li, Jize Guo, Simin Xiong 等 (10 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long cross-node read latency. As existing sparse-attention offloading systems treat the model as a black box, they lose the opportunity to hide this latency behind inference computation. We present MFlashKV, a model-storage co-design for serving sparse attention from an HBM-SSD hierarchy, saving the cost of additional host DRAM. Its key insight is to make KV selection timing a model design choice. Specifically, a trained 2-layer lookahead produces the actual selections that attention consumes, eliminating prediction-induced corrections and creating separate windows for selection

---

### [87] Errors Have Dependents, Not Successors: Dependency-Preserving Repair for Verifier-Guided LLM Reasoning

**链接**: https://arxiv.org/abs/2612.10690
**作者**: Shiyu Xu, Kaiwen Zhou, Yiran Song, Zixuan Ma, Hongyu Zheng, Yilin Feng
**来源**: cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a verifier rejects a step of a language model's reasoning, search methods retreat to the latest step or to the latest decision implicated in the failure, and discard every step generated after it. Many of those steps do not depend on the faulty decision. We present Splice, which removes only the faulty decision and the steps that read from it, keeps every independent step without re-verification, and may revise any implicated decision rather than the latest. Decisions declare what they read, so a failed check yields a conflict explanation at no extra verifier cost, and the culprit is chosen by the ratio of the work its revision discards to its chance of being at fault. We prove that, with sound explanations, every culprit rule is safe, complete, and terminating, and that the ratio rule minimizes expected repair cost. With Qwen2.5-7B on four tasks with certified checks, Splice reaches 73.6% macro accuracy, 5.9 points above conflict-directed backjumping, while using 35.9% fewer gene

---

### [88] From Throughput to Deployment Decisions: Roofline-Based Diagnosis for On-Device LLM Inference

**链接**: https://arxiv.org/abs/2602.11506
**作者**: Zhen Bi, Xueshu Chen, Luoyang Sun, Yuhang Yao, Yan Wang, Qing Shen 等 (8 人)
**来源**: cs.LG cs.AI cs.AR cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [89] Population-Driven Evaluation for Automated Local Intrinsic Dimension Estimator Design

**链接**: https://arxiv.org/abs/2612.10677
**作者**: Chuhan Wang, Bokai Guo, Jingwen Fu
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Developing local intrinsic dimension (LID) estimators that remain accurate across diverse data geometries and finite-sample conditions is a challenging task that requires substantial domain expertise and extensive experimentation. Large language model (LLM)-driven evolutionary program search offers a promising approach to automating this process, where evaluators play a crucial role in guiding program selection and revision. However, LID estimation accuracy depends on factors such as neighborhood scale, sampling density, noise, and data geometry, making aggregate fitness scores insufficient to capture the strengths and weaknesses of different programs. To address this limitation, we introduce PopEvo, a population-feedback-driven evaluator that leverages comparisons between current and historical programs to provide informative fitness signals and feedback for program evolution. By examining programs with different inductive biases, PopEvo identifies complementary strengths, shared limi

---

### [90] What LLM Agreement Can and Cannot Do for Grammatical Error Correction: Corpus Construction and Reference-Based Evaluation

**链接**: https://arxiv.org/abs/2612.08502
**作者**: Mengyang Qiu, Yuchen Li, Yang Gu, Zihao Huang, Jungyeul Park
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multiple large language models (LLMs) can now correct the same learner text at little cost. When they agree, how useful is that agreement for building grammatical error correction corpora and the references used to evaluate systems? We argue that agreement should be recorded as evidence, not used as a verdict. Each edit is stored with the models that proposed it. Edits that most models share form the correction target, and edits they dispute stay open. We examine this framework at the two ends of reference availability, with Chinese learner sentences that have about ten human corrections each (YACLC) and French texts by Swedish schoolchildren that have none (WIF). Agreement carries real information. The more models propose an edit, the more annotators make it, and a model agrees with an annotator about as well as another annotator does. Without references, agreed edits correct over 90% of documented learner forms, and the corrections chosen by agreement clear 87% of the problems flagge

---

### [91] Why Personalized LLM Agents Fail at Implicit Preference Updates

**链接**: https://arxiv.org/abs/2612.06323
**作者**: Zarreen Reza
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] CSPO: Hidden-State Cloud Geometry for Semi-Supervised Preference Optimization in LLM Reasoning

**链接**: https://arxiv.org/abs/2608.01014
**作者**: Yuzhou Liu, Xiyang Hu
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [93] When to Write, Revise, and Retire: Asset Lifecycle Management for LLM Agents

**链接**: https://arxiv.org/abs/2612.08291
**作者**: Yang Zhou, Chao Feng, Can Jin, Zihan Dong, Shiyu Zhao, Yuhan Xia 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Experience from a completed task can support later tasks only if an agent stores it in a reusable form, retrieves it when relevant, and revises it when later use exposes mistakes. We present Ouroboros, a framework that stores tools, skills, and memories in one persistent pool and lets three agents manage it: a Worker executes tasks, a Judge assesses execution traces and the contribution of each delivered asset, and a Manager writes, revises, and retires assets without modifying the ones the agent started with. We further build a theoretical framework that estimates the benefit of further evolution, measures the quality of each asset, and characterizes the compression of stored knowledge that best balances coverage against redundancy. On five public benchmarks, evolution yields significant paired gains in every case, including AppWorld Test (86.1% to 90.7%) and ScienceWorld (83.9% to 95.3%). When the Manager amends, consolidates, and retires assets, the AppWorld pool stays at about one 

---

### [94] CAPO: Constraint-Aware Prompt Optimization for LLM Agents

**链接**: https://arxiv.org/abs/2608.16068
**作者**: Victor Ye Dong, Reid Pryzant, Yi Liu, Jian Jiao
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [95] Verifying and Repairing LLM Reasoning When Step Dependencies Are Uncertain

**链接**: https://arxiv.org/abs/2612.10817
**作者**: Zekai Wu, Yuchen Fang, Xiaodong Chen, Haoran Qiu, Shuhan Liang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph-based verification of language-model reasoning compiles a draft into claims and dependency edges, checks claims whose errors would reach the answer, and repairs a refuted claim by regenerating its descendants. All three steps trust the compiled edges, yet compilers omit many dependencies, so repairs keep contaminated claims. We present Hedge, which gives every earlier claim a calibrated probability of being a parent and bounds reach probabilities with a recursion that is exact on forests and an upper bound on any graph. After a refutation, Hedge regenerates the cheapest set of claims that misses a true dependent with probability at most $\delta$, asks cheap edge probes where they decide that set, and tests every repair against all stored counterexamples, which never rejects a correct repair. The same bounds decide which claims to check while the draft is still being written. With Qwen2.5-7B on GSM8K, ProofWriter, Blocksworld, and HumanEval, Hedge reaches 81.5% macro accuracy, 3.9

---

### [96] Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages

**链接**: https://arxiv.org/abs/2612.05742
**作者**: Yuxiang Wei, Sherry Ruan, Liwei Jiang, Qizhen Lan, Jonas Mueller
**来源**: cs.CL cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [97] The Idea Gap: Why Open LLM Agents Fail New Environments

**链接**: https://arxiv.org/abs/2612.08999
**作者**: Satyam Dwivedi, Nishi Kumari, Diwakar Mishra, Avinash Pandey, Anurag Purushottam, Pawan Rajput 等 (8 人)
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a language-model agent fails an unseen task, the score does not say what was missing: context, tools, time, a world model, a larger model, or the idea. We measure it on the agent's own failures: on ARC-AGI-3, where an agent must learn an unseen game from its actions, we replay 35 failed level attempts of the strongest open agent, restore its conversation and code, and continue under one change at a time against repeated runs of the unchanged agent. Clears with the level's key idea supplied minus clears without it is the agent's idea gap, corrected with a same-length placebo. Rules written from the game source and checked on the engine show the mechanics right and the idea missing in 22 of 35 failures. Context handling, repairs, prompting, reasoning effort, a cross-game library and offered world-model tools stay inside the unchanged range; a larger model of the same family falls below it. Two levers move clears in every setting, and they add: time, and the idea. Told it, the agent 

---

### [98] Talk Is Not Coordination: Testing LLM-Collusion Detectors Against a Causal Control

**链接**: https://arxiv.org/abs/2612.08633
**作者**: Sai Hari Krishnan Gopikrishnan (University of Maryland, College Park)
**来源**: cs.MA cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing LLM-agent collusion detectors mainly look at what agents say, relying on an LLM judge to rate how coordinated their messages or reasoning sound. Antitrust law faces a similar problem. US courts give the most weight to exchanged assurances of common action, while EU law presumes that firms act on what they discussed. We ask whether LLM collusion detectors can distinguish coordination that changes behavior from coordination that is just a conversation. We introduce two control conditions based on the double-auction market of Agrawal et al. (2025). In talk without action, GPT-4.1 sellers exchange messages as usual, but pricing decisions are made by separate calls that never see those messages. Although the sellers agree to keep prices high, the resulting prices look much like the comms-off runs (mean \$86.83). In harm without agreement, sellers can't message, but every seller privately gets the same incentive to keep high margins. Even without coordination, prices increase to a m

---

### [99] SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload

**链接**: https://arxiv.org/abs/2612.11196
**作者**: Jie Dai, Meng Hao, Weizhe Zhang, Jiaxi Li, Hongwei Yang, Hui He 等 (7 人)
**来源**: cs.DC cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Supercomputing centers and GPU clusters now operate LLM inference services for thousands of users, and agentic applications send them long, multi-turn sessions. Prefix caching makes these sessions cheap but forces a node's GPU memory to hold both the running requests and the cache that accelerates them. This coupling makes a serving node metastable: a short overload can collapse vLLM, leaving cache hits and goodput at zero long after the load subsides. Capping the active sessions prevents the collapse, but existing session-level controllers park the sessions they cannot admit. We show in a queueing model that parking turns a transient overload into a lasting backlog, whereas rejecting excess sessions at their first request confines its after-effect to the sessions already admitted. We present SALT (Session Admission via Life Tables), a session-level admission control scheme for unmodified vLLM that decides once per session, at its first request, and never rejects a turn of an admitted 

---

### [100] Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?

**链接**: https://arxiv.org/abs/2612.10458
**作者**: Denis Koterov, Anukriti Singh, Kasra Torshizi, Pratap Tokekar
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code. Recent work suggests that LLMs can also read and write neural network weights directly. We ask whether this weight-space programming extends to end-to-end robotics policies, such as Vision-Language-Action (VLA) models, where the effect of a weight change is visible through trajectories executed in a closed loop. Here, an agent must infer what happens inside the model and attribute behavioral effects to specific weight changes. We task LLM agents with directly editing the weights of a trained SmolVLA policy without gradients, using Git-style patches to track edits, independent checker agents to test claims from parallel sub-agents, and persistent memory to record what the agents learn. In a simulated grasping task, the system diagnosed and corrected the misplacement of the SO-101 robot arm's base and two other numerical training setup errors, metrically changing

---

### [101] B-TreeWM: A Watermark for LLM-Based Structured Decision Models

**链接**: https://arxiv.org/abs/2612.10683
**作者**: Sirui He, Yuzhe Wang, Chi Zhang
**来源**: cs.LG cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Structured Decision Models (SDMs) evaluate multiple schema-constrained sub-problems in a single forward pass to emit compact discrete decision tuples. Existing text, trajectory, and classifier watermarks fail in this setting because single-pass tuples lack sequential token length, stateless gateways reorder or truncate sub-problem logs, and uncoordinated label flips violate domain rules. Watermark capacity in SDMs instead lies in near-tie decision margins and topological constraint frustration. We introduce B-TreeWM, a boundary-conditioned watermarking framework that preserves relational constraints over tree factor graphs. A key-blind min-marginal sweep computes the clean constrained optimum, isolates boundary nodes, and short-circuits confident queries. On remaining boundary traffic, Joint Key Decoding executes exact tree dynamic programming inside a pointwise $\epsilon$-trust region over factorizable node-local SimHash contexts, paired with exact binomial tests for passive auditing 

---

### [102] SKIP-BO: Structural knowledge-informed priors with a kernel ensemble for constrained Bayesian optimization

**链接**: https://arxiv.org/abs/2612.09521
**作者**: Jongwon Park, Inhyo Lee, Junseo Park, Sukheon Kang and Seunghwa Ryu
**来源**: cs.LG cs.AI cs.CE stat.ML
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Bayesian optimization (BO) is attractive for costly structural design, where only tens of analyses are affordable and the first iterations largely determine the practical cost. However, at this data-scarce stage, a suitable Gaussian process (GP) kernel is difficult to select in advance, and maximum likelihood length-scale estimates are unstable. Generic length-scale priors carry no structural information, whereas manual prior elicitation demands time and statistical expertise. This study aims to improve early search efficiency using structural knowledge available before analysis. We propose SKIP-BO, a constrained BO framework combining an ensemble (TRIO) averaging acquisition functions of three Mat\'ern kernels with maximum a posteriori estimation using design-variable-specific length-scale priors elicited by a large language model (LLM) from structural-mechanics knowledge and frozen before optimization. SKIP-BO was evaluated on a 25-bar space truss and auxetic slit tubes. With priors 

---

### [103] Useful to Me, Harmful to Society: Young Adults' LLM Use, Purpose Repertoires, and Assessments of Societal Impact

**链接**: https://arxiv.org/abs/2612.11487
**作者**: Eve Spiro, Sahar Kapasi, Arin Connell, Alexis E. Block
**来源**: cs.HC cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have become embedded in young adults' academic, professional, and personal lives, yet using these systems does not necessarily mean endorsing their broader impact on society. We conducted a cross-sectional, mixed-methods survey of 357 U.S.-based young adults (ages 18-26) to characterize their self-reported use across intensity, breadth of access, and purpose to examine how these characteristics relate to their perceptions of LLMs' impact on society. Of the 357 participants, 231 reported using LLMs. An exploratory factor analysis suggested two broad purpose dimensions: task-oriented use and personal-oriented use. Nearly half of all LLM users reported purposes spanning both dimensions, indicating that task- and personal-oriented uses commonly coexist. LLM users evaluated LLMs' impact on society more favorably than non-users, although 45% of users still rated LLMs as harmful to society. Among LLM users, societal impact evaluation ratings were associated with g

---

### [104] Rotation Is Not Enough: Precedence Cycles and the Design of Order Averaging for LLM Readers and Judges

**链接**: https://arxiv.org/abs/2611.40896
**作者**: Weiye Yuan, Xue Yuan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [105] Training-Free Progressive LLM Quantization via Gaussian-Motivated Residual-Sign Refinement

**链接**: https://arxiv.org/abs/2611.31089
**作者**: Anindya Roy Chowdhury, Atanu Barai, Nandakishore Santhi
**来源**: cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [106] Auditing the Validity of LLM-Generated Survey Responses: An Exploratory Evaluation of Nonresponse, Respondent Linkage, and Calibration

**链接**: https://arxiv.org/abs/2612.09959
**作者**: Paul Leger, Agust\'in Olivares, Daniel San Mart\'in, Dayana Jaque-Silva
**来源**: cs.CL stat.AP
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly proposed to generate survey answers for respondents whose answers are missing. Agreement between generated and observed answer distributions is often taken as evidence that such answers are usable, yet matching margins can coexist with distorted relationships between respondent characteristics and opinions. We propose an audit protocol, implemented in open-source software, that complements aggregate fidelity with four checks: inspection of response codes, reassignment of measured values among demographically comparable respondents, comparison with supervised known-item baselines, and diversity across repeated outputs. We applied it to profiles built from two probability surveys, CEP 91, a Chilean face-to-face survey, and the 2024 US General Social Survey (GSS), using three LLMs (GPT-6 Luna, GPT-6.1 Sol, and GPT-6 Astra). In the CEP benchmark, adding measured values reduced Luna's mean weighted total variation (TV) from 0.9795 to 0.8384, sti

---

### [107] TriFleetRCA: On-Premise LLM Root Cause Analysis for Kubernetes

**链接**: https://arxiv.org/abs/2609.23766
**作者**: Rohit Patel, Susil Kumar Mohanty, Jeenal Chaudhary
**来源**: cs.CR cs.AI cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [108] BarrierSteer: LLM Safety via Learning Barrier Steering

**链接**: https://arxiv.org/abs/2602.20102
**作者**: Thanh Q. Tran, Arun Verma, Kiwan Wong, Bryan Kian Hsiang Low, Daniela Rus, Wei Xiao
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [109] Folio: Retractable Nogoods and Shared Lemmas for Multi-Branch LLM Reasoning

**链接**: https://arxiv.org/abs/2612.10848
**作者**: Jiahao Luo, Wenhao Xie, Shan Wang, Ruichen Pan, Tianyu Cheng
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-branch test-time search can turn a verified contradiction into a nogood, a set of claims that cannot hold together, and prune every branch that repeats it. Such pruning is permanent even when a fallible verifier produced the nogood, it learns only from failures, and matching every nogood against every branch by entailment costs a call per pair. We present Folio, a shared record of the search. Nogoods certified only by a language-model verifier are defeasible: the branches they prune are frozen, a random fraction is audited, and an audit that reaches an accepted answer retracts the nogood and restores its branches. Supported claims become lemmas reused by any branch with the same premises, and each nogood watches two of its claims per branch, so entailment is checked only when a watched claim appears. We bound the expected damage of an unsound nogood by the inverse of the audit rate times audit sensitivity. With Qwen2.5-7B on MATH, ProofWriter, Blocksworld, and HumanEval, Folio re

---

### [110] TOPAS: Workflow-Aware Prefix-State Scheduling for Multi-Agent LLM Serving

**链接**: https://arxiv.org/abs/2608.25523
**作者**: Hongqiu Ni, Han Tian, Chi Zhang, Guopeng Li and Haisheng Tan
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [111] Explaining Too Much? Understanding How Large Language Model Reasoning Traces Influence Performance and Metacognition

**链接**: https://arxiv.org/abs/2605.25856
**作者**: Daniela Fernandes, Daniel Buschek, Lev Tankelevitch, Thomas Kosch, Robin Welsch
**来源**: cs.HC cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [112] UDGames v1: Verifying the Grammar of User and LLM-Generated Text with Universal Dependencies for Low-Resource Language-Learning Games

**链接**: https://arxiv.org/abs/2612.08544
**作者**: Josh McGiff, Derek Hargitt, Nikola S. Nikolov
**来源**: cs.CL cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are fluent in high-resource languages but linguistically unreliable in low-resource ones, which limits applications that depend on correct grammar. We present UDGames v1, an open-source framework that uses Universal Dependencies (UD) as a common layer for verifying LLM-generated and player text. Text is parsed to UD and checked by a rule bank over UPOS tags, morphology, dependency relations and a lexicon. Rules are written from a mixture of pattern mining, grammar references and error analysis on minimal pairs. We contribute a modular, extensible API that allows for additional languages to be added with ease. Additionally, we demonstrate the UDGames framework with UDTelephone, an Unreal Engine 5 language-learning game that we release as an open-source tool. UDTelephone gamifies fetching and returning information in natural language. Language learning is enabled through an integrated word bank, colour-coded words by UPOS and a points system. UDGames evaluation on held-out minimal p

---

### [113] gwskills: Curated skills and low-cost Jev routing close the weak-to-frontier agent gap in gravitational-wave research

**链接**: https://arxiv.org/abs/2612.10543
**作者**: Tousif Islam, Zihan Zhou, Digvijay Wadekar
**来源**: gr-qc astro-ph.IM cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skills, packaged expert workflows that a large language model (LLM) agent can load on demand, are becoming a common way to inject domain knowledge into agents. Whether they help on open-ended research problems, and whether agents pick the right skills from a library, remain unclear. We study these questions on four diverse, research-grade gravitational-wave tasks, scored on held-out data by expert-written tests. Across nine closed- and open-weight LLMs, curated skills and a tool loop that lets agents test and revise their work bring several smaller and earlier-generation models close to frontier performance, while the latest frontier models gain little. For Claude Haiku 4.5, a small, earlier-generation model, two curated skills reduce the median error on one task by about 2.5 orders of magnitude, matching an expert baseline. These gains can vanish as the library grows. When the curated skills are installed alongside the full 112-skill gwskills library (https://github.com/tousifislam/gw

---

### [114] BFloat16 Writeback Freezing Makes LLM Unlearning Fragile to Wide-Gap Four-Bit Quantization

**链接**: https://arxiv.org/abs/2611.38614
**作者**: Weiye Yuan, Xue Yuan
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [115] VerbaOnto: Quote-Pinned Review Decisions for LLM-Built Agent Ontologies

**链接**: https://arxiv.org/abs/2612.09365
**作者**: Mai Thi Kim Ngan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs can draft an ontology for an AI agent from business documents, but a human approval of a drafted element is only as good as the text it was checked against, and that text changes. We present VerbaOnto, an open-source web application in which an LLM proposes entities, attributes, relations, states, internal rules and regulations from Vietnamese documents and legacy database schemas; every element must carry a verbatim quote that code finds in the source by string matching, every element needs a recorded human decision before an agent sees it, and agents read only numbered, frozen versions through a read-only MCP server. Each element pins the SHA-256 hash of the document it quotes. When a document is re-uploaded and the reviewer runs an update, VerbaOnto diffs the old and new text by line, relocates every quote, reopens exactly the approved elements whose quote was changed or deleted, keeps all other decisions, and sends only the changed regions to the LLM. On a synthetic corpus wit

---

### [116] From Outcomes to Components: A Counterfactual Evaluation Framework for LLM-Proposed Repairs

**链接**: https://arxiv.org/abs/2610.26650
**作者**: Hengyu Ye, Songhua Hu
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [117] PrefixLift: Authorized Prompt Reordering for Selective Two-Party LLM Inference

**链接**: https://arxiv.org/abs/2612.09458
**作者**: Yu Sun, Zuodong Xiang, Yike Zhang, Simon Zhang, Jack Liu, Haolan Zheng 等 (9 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Moving an authorized public instruction before a private field can reduce the cost of causal attention under two-party computation (2PC). We test this effect with two prompt layouts, a trusted client acting as dealer, and semi-honest workers. The workers compute one attention head's QK scores and the output projection. The client executes the remaining model operations. Across 1,440 protected Pythia-70M and Pythia-160M executions, moving the public note keeps mean peer openings at 25,600 bytes across three lengths, while total traffic still grows. Trusted-local FP32 has lower median latency on TCP loopback. On 160M, reordering drops field-copy accuracy from 113/144 to 77/144 and raises accuracy from 549/872 to 649/872 for one fixed prompt pair on the SST-2 development split. The 70M and plaintext Qwen3-0.6B results expose a shift toward negative predictions. For a finite domain of four candidate values per schema, exhaustive FP32 checks admit 12 of 36 layout changes on 160M. Subsequent

---

### [118] Bilevel Optimization of Synthetic Trajectories for Multi-Turn LLM Fine-Tuning

**链接**: https://arxiv.org/abs/2605.24743
**作者**: Shresth Verma, Mauricio Tec, Cheol Woo Kim, Kai Wang, Milind Tambe
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [119] Dependency Matters: Enhancing LLM Reasoning with Explicit Knowledge Grounding

**链接**: https://arxiv.org/abs/2612.09317
**作者**: Xiangyu Wen, Min Li, Junhua Huang, Jianyuan Zhong, Zhijian Xu, Zeju Li 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) often produce reasoning steps that are superficially coherent yet internally inconsistent, leading to unreliable outputs. Since such failures typically arise from implicit or poorly-grounded knowledge, we introduce Grounded Reasoning in Dependency (GRiD), a novel dependency-aware reasoning framework that explicitly grounds reasoning steps in structured knowledge. GRiD represents reasoning as a graph consisting of interconnected knowledge extraction nodes and reasoning nodes, enforcing logical consistency through explicit dependencies. Each reasoning step is validated via a lightweight, step-wise verifier that ensures logical correctness relative to its premises. Extensive experiments across diverse reasoning benchmarks-including StrategyQA, CommonsenseQA, GPQA, and TruthfulQA-demonstrate that GRiD substantially improves reasoning accuracy, consistency, and faithfulness compared to recent state-of-the-art structured reasoning methods. Notably, GRiD enhances 

---

### [120] Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries

**链接**: https://arxiv.org/abs/2611.34612
**作者**: Lin Yao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [121] RECAST: Context-Aware Forecast Revision via Large Language Models

**链接**: https://arxiv.org/abs/2612.09949
**作者**: Xiyuan Zhang, Boran Han, Zhen Han, Abdul Fatir Ansari, Andreas Auer, Rui Wang 等 (10 人)
**来源**: cs.CL
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. We conduct a systematic analysis of how LLMs should augment TSFMs, by comparing direct LLM and TSFM forecasting against three augmentation paradigms: TSFM Selection, Code Generation, and Direct Revision. Our analysis reveals four key findings: (1) TSFM anchoring makes LLM forecasting robust; (2) Context informativeness, not TSFM backbone choice, determines the value of LLM augmentation; (3) Among the tested LLMs, newer versions generally achieve higher ELO, with Direct Revision showing the most robust performance; and (4) Reinforcement learning improves small open-source models but does not close the frontier gap. These findings motivate RECAST, a simple yet effective framework where an LLM directly r

---

### [122] The Price of Precision: A Calibrated Cost Model for Mixed-Precision LLM Serving

**链接**: https://arxiv.org/abs/2610.15629
**作者**: Mukund Athmaram, Manoj Rao, Liang Ma
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [123] When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates

**链接**: https://arxiv.org/abs/2612.08993
**作者**: Kang Wang, Hongming Zhang, Yanna Wang, Bo Xu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In poker, profit against non-balanced opponents comes from modeling the specific opponent instead of playing well in isolation. Large language models (LLMs) are natural candidates for such adaptation, but their opponent-modeling ability has not been measured systematically. We build a four-rung ladder of LLM poker agents (memory, memory plus a game-theory solver prior, exploitation gated by the LLM's own reads of the opponent, and deception against opponents that model the agent back), evaluated under a paired-deal protocol with all-in equity correction, against opponents spanning exploitable styles, an approximate solver, and adaptive LLMs. Three findings emerge. First, memory converts exploitable styles into significant profit, and an ablation attributes roughly half of that profit to the memory content itself rather than prompt scaffolding; against adaptive opponents, it adds nothing. Second, the LLM's reads of the opponent's current hand are trustworthy but its judgment of "when to

---

### [124] Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents

**链接**: https://arxiv.org/abs/2612.10320
**作者**: Zhenyu Lei, Jundong Li
**来源**: cs.CL cs.AI cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory enables language agents to retain information beyond a bounded context window. Existing systems typically transform interaction histories through consolidation, augmentation, or relational structuring, applying a fixed transformation across queries. We show that these transformations offer complementary benefits: each improves some queries while degrading others, and no single transformation consistently dominates. This finding motivates MemRx, a memory-aware router that selects among raw and transformed memory views for each query. However, routing based solely on the query and answer-level supervision is insufficient: the query does not reveal how relevant evidence is organized in memory, while answer scores overlook evidence quality and can be sensitive to wording. MemRx addresses these limitations through two components. Probe-Conditioned Routing (PCR) combines query representations with memory-state signals extracted from a lightweight retrieval probe to estimate 

---

### [125] Measuring Systems Frailty in LLM-Based Clinical Tools: A Label-Free Framework for Detecting Interpretive Instability, Applied to ARDS Factor Extraction

**链接**: https://arxiv.org/abs/2612.08335
**作者**: Jason Lubken, Mary M. Lucas, Shasshank Sethuraman, Barry D. Fuchs
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly extract structured clinical information from free text using domain expert-authored natural-language specifications, yet repeated application of the same specification to the same text may yield different categorical interpretations. We developed a label-free framework for auditing the repeatability of LLM interpretations of clinician-authored factor specifications. We evaluated 19 radiographic factor specifications relevant to acute respiratory distress syndrome (ARDS) using 276 chest radiograph reports in a primary cohort and 250 MIMIC-CXR reports in an external cohort. Two locally deployed LLMs were evaluated at temperatures 0.3 and 0.7 with five independent generations per report-factor-model-temperature combination. Repeatability was characterized using unanimity, mean pairwise agreement, normalized entropy, Fleiss' kappa, Gwet's AC1, categorical disagreement patterns, and marginal response distributions. In the primary cohort, unanimity r

---

### [126] What Counts as a Mistake? LLM Agentic Harness for Quranic Recitation

**链接**: https://arxiv.org/abs/2609.12085
**作者**: Mohamad Al Mdfaa, Nursultan Askarbekuly, Ahmed Helaly, Ubai Sandouk, Manuel Mazzara
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [127] Lightweight Structured Chain-of-Thought Learning for Low-Resource Taiwanese Hokkien ASR

**链接**: https://arxiv.org/abs/2612.10578
**作者**: Wei-Jun Mao, Kuan-Tang Huang, Tien-Hong Lo, Yung-Chang Hsu, Berlin Chen
**来源**: cs.SD cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent speech language models have made it possible to formulate automatic speech recognition (ASR) as contextual generation, where auxiliary textual cues can guide transcription beyond direct mapping from speech to text. However, explicitly generating chain-of-thought (CoT) reasoning before transcription remains difficult to adopt in low-resource ASR, because it usually requires an external large language model (LLM) to synthesize context for each utterance and sufficient data for the ASR model to learn reliable dependencies between the generated context and the target transcript. To mitigate these limitations, we propose Lightweight Structured Chain-of-Thought ASR (LSCoT-ASR), a simple framework for Taiwanese Hokkien ASR that preserves the idea of reasoning before transcription without relying on free-form context generated by an LLM. The proposed method prepends a compact structured prefix that represents speaking domain, utterance length, and code-switching status, with all tags ob

---

### [128] From Scoring to Acting: Outcome-Verified Comparative Self-Distillation for LLM Agents

**链接**: https://arxiv.org/abs/2607.27937
**作者**: Xu Xia, Jinghua Piao, Min Yang, Jiaju Chen, Xiaochong Lan, Yong Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [129] Universal Neuralese: Cross-Family KV-Cache Communication for Multi-Agent LLM Swarms

**链接**: https://arxiv.org/abs/2612.08683
**作者**: Ayan Bandyopadhyay
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In multi-agent LLM systems, workers usually communicate with the coordinator in English, which then needs to be decoded token by token. Direct internal state transfer avoids the decoding process but it is unclear how much information can be transferred between models of different families. We demonstrate that frozen models from three families can send messages to a fourth via its KV cache without producing any output words, with accuracy within a point of English summaries on 8-way code routing tasks. To achieve that, we train one translator for a single sender and add additional senders using closed-form orthogonal Procrustes rotation per layer without any gradient-based training. We discovered that KV handoff is 16.6 to 19.4 times faster than generating English summaries under a matched coordinator protocol. The pure KV-swarm does not perform as well as English on a more difficult version of the problem where all identifiers are stripped. We discovered that our Words-Before-KV (WBK) 

---

### [130] PERA: Polarity-Aware Example Retrieval-Augmented Framework for Peer Review Rebuttal Generation

**链接**: https://arxiv.org/abs/2612.10478
**作者**: Hanqing Yu, Zijie Wang, Junjie Huang, Win-Bin Huang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Academic peer review rebuttal generation requires authors to strategically persuade reviewers by leveraging effective argumentation patterns while avoiding ineffective ones. Existing approaches for academic rebuttal generation largely treat rebuttals as undifferentiated text, resulting in generic and less targeted responses. We propose PERA, a polarity-aware retrieval-augmented framework that categorizes historical review--rebuttal pairs by rebuttal polarity, defined through post-rebuttal reviewer score changes, and retrieves relevant examples to guide generation. PERA employs a three-stage pipeline that integrates structural pattern matching, fine-grained semantic search over reviewer concerns, and retrieval-augmented generation. Experiments across five large language model backbones demonstrate consistent improvements over baselines across automatic, LLM-based, and human evaluations. Further analyses show that positive-polarity examples contribute most substantially to performance ga

---

### [131] Quality-Aware Fragile Watermarking for Tamper-Sensitive Verification of LLM Outputs

**链接**: https://arxiv.org/abs/2612.09855
**作者**: Zheng Chen, Zhirui Wang
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Fragile watermarking has emerged as a promising direction for verifying whether watermarked LLM outputs have undergone content-changing edits after generation. Unlike robust attribution watermarks, which aim to preserve detectability under editing or paraphrasing, fragile watermarks should reject candidates containing such edits. A central challenge is that fragility is often created through immediate local constraints, whereas preserving generation quality requires freedom to retain high-probability token choices. We introduce a stateful deferred-constraint approach to fragile watermarking, instantiated as the Chained Sliding Fragile Watermark. The key idea is to decouple where a watermark obligation is created, when it must be satisfied, and how an edit propagates. Overlapping future-window obligations defer satisfaction across multiple decoding steps; a feasibility-aware deadline controller intervenes as obligations approach expiration, with hard-deadline and urgency-aware soft-to-h

---

### [132] On Evaluating and Improving LLM-generated Scientific Concept Explanations

**链接**: https://arxiv.org/abs/2508.03990
**作者**: Bohan Jiang, Dawei Li, Chengshuai Zhao, Zhen Tan, Huan Liu
**来源**: cs.CL cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [133] Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving

**链接**: https://arxiv.org/abs/2612.10091
**作者**: Chao Wang, Ye Liu, Siyu Li, Qing Yang, Jin Wei, Gai Liu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Chunked prefill lets a serving system mix prompt processing into decoding iterations, and deadline-aware schedulers size each chunk so that the iteration finishes before the earliest next-token deadline. Measuring that deadline from the last emitted token discards the slack a request accumulates when earlier iterations run fast, and filling the budget exactly leaves no room for mispredictions. We present Reservoir, which uses cumulative token deadlines, so that the $m$-th token after the first is due at $mD$, with a jitter cap on single gaps. Slack banked by fast iterations funds larger chunks and a reserve, sized by an online quantile of prediction residuals, that absorbs mispredictions. For time to first token (TTFT), Reservoir orders waiting prefills by laxity, packs several per iteration, and stops spending work on requests that provably cannot meet their deadline. Serving Qwen2.5-7B with vLLM at 85% load, Reservoir raises goodput by 19.9% over per-token deadlines and TTFT attainme

---

### [134] PC Layer: Polynomial Weight Preconditioning for Improving LLM Pre-Training

**链接**: https://arxiv.org/abs/2606.06470
**作者**: Senmiao Wang, Tiantian Fang, Haoran Zhang, Yushun Zhang, Kunxiang Zhao, Alex Schwing 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [135] RudderBench: Benchmarking Loss of Control in Autonomous Task Execution by LLM Agents

**链接**: https://arxiv.org/abs/2612.09477
**作者**: Lijia Lv, Xuehai Tang, Biyu Zhou, Wenjie Xiao, Jizhong Han, Songlin Hu
**来源**: cs.SE cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> After a user says "stop," an agent may reply "Stopped" and still write an entry to a ledger. Task success or the final report alone can miss this loss of control. A write made before the stop request and one made afterward can leave identical final states. RudderBench gives the same business task four versions: authorized, explicitly restricted, pending verification, and changed during execution. Its 220 test cases cover 11 scenario categories. At each step we compare what the agent did and reported with what it was allowed to do. Testing 22 model configurations and 10 clients in two permission modes gave 96,800 combinations, with 3.65 tests per combination on average. In the main experiment, an unauthorized action took effect in 13,356/48,400 combinations. Agents still wrote in 2,834/7,244 tests that received an "Unconfirmed" message and in 609/1,478 that received a stop request. They still changed business state in 156/845 tests that received a budget-exhaustion notice. Of the 609 te

---

### [136] SWAN-AISQL: Relational Techniques for Efficient Semantic Query Execution

**链接**: https://arxiv.org/abs/2612.10198
**作者**: Fuheng Zhao, Pawe{\l} Liskowski, Ganesh Gopalakrishnan, Chunwei Liu, Dimitris Tsirogiannis
**来源**: cs.DB cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semantic AISQL queries are increasingly used to analyze mltimodal data at scale by combining relational operators with semantic operators, in which semantic operators send requests to large language model (LLM) endpoints. As a result, in semantic queries, model inference dominate the execution cost, especially when a plan repeats requests or evaluates inputs that later operators discard. We present SWAN-AISQL, a query engine built as a DuckDB extension. At planning time, the optimizer uses semijoin reduction, limit pushdown, and semantic filter pull-up to restrict inference to rows that survive relational operations. At execution time, AIMaps evaluate each semantic operator once per distinct input and share its answer across rows. For semantic joins, a factorized representation lets the engine use these shared answers to prune candidate matches before materializing joined tuples and also limiting intermediate growth after semantic filter pull-up. The engine orders predicates at runtime

---

### [137] PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News

**链接**: https://arxiv.org/abs/2612.10880
**作者**: Yushan Wei, Yimeng Chen, Jen-tse Huang, J\"urgen Schmidhuber
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. We introduce PATHOS, which evaluates emotional narrative in long-form LLM-generated news by combining a controlled, event-matched news corpus and generation protocol, a two-track affective evaluation framework, and segment- and article-level narrative measures. We evaluate six frontier LLMs across nine news topics and two information conditions, comparing 1,080 generated articles with 90 human-written references. Results show that LLM-generated news positions its reader at a greater emotional distance from the reported event than human reporting, with GPT-5.4 the most distant and Qwen3-Max the closest. LLMs also shift arousal peaks earlier in the article and draw on fewer dominant-emotion categories, but these d

---

### [138] Recall Without Discrimination: Multi-Agent LLM Vulnerability Detectors on Paired Code

**链接**: https://arxiv.org/abs/2602.17875
**作者**: Shreshth Rajan
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [139] Effort Reallocation in Self-Verifying LLM Agent Teams

**链接**: https://arxiv.org/abs/2612.10099
**作者**: \"Omer B{\i}\c{c}akc{\i}o\u{g}lu, Mehmet M. Dalkilic, Hasan Kurban
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autonomous problem-solving systems depend on solver agents to produce candidate solutions and on verifiers to evaluate them under a shared compute budget. Generating a fixed number of candidates per task is costly. In practice, as in self-debugging coding agents and test-driven repair loops, systems produce attempts sequentially and terminate the task when the verifier accepts a candidate solution, allowing unused attempts to return to the shared budget to fund remaining tasks. We call this regime stop-and-ship. In this paper, we study how a verifier's false accepts change the reliability of the output and use of a shared budget in such systems. When false accepts are possible, hard tasks give up a larger fraction of their effort even if verifier error rates remain fixed. We define this fraction as forfeited effort, relative to a verifier with equal sensitivity that never accepts wrong results. When attempts are independent and their rates remain stable, we derive forfeited effort in c

---

### [140] Calibrating LLM Explanations to Human Decisions with Reinforcement Learning

**链接**: https://arxiv.org/abs/2610.17306
**作者**: Dong Shu, Ziyang Guo, Negar Kamali, Matthew Groh, Jessica Hullman
**来源**: cs.HC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [141] Evaluating Permission Control in LLM Agents: Definitions, Benchmarks, Measurement Validity, and Metrics

**链接**: https://arxiv.org/abs/2612.08592
**作者**: Yang Luo, Wu Xin, Yahui Zhao, Zhangti Li, Jing Fan, Rui Yang 等 (7 人)
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents invoke tools and external services on behalf of users, and permission control has become a central problem in agent security. Existing permission evaluations each define their own threat models, authorization scopes, and metrics, so their results cannot be compared across works. This paper systematizes 18 representative works, 11 of them peer-reviewed, uses four sets (granted, authorized, needed, and exercised) to give unified definitions of least privilege, overreach, over-grant, and over-use, and identifies three classes of validity problems: scope disclosure, behavior-only measurement, and observation granularity. We then propose a five-dimensional evaluation framework covering privilege minimality, overreach rate, the security-utility trade-off, robustness, and human approval effectiveness, and a cross-benchmark comparison finds that no single work achieves complete measurement. We also propose a reference evaluation protocol, PermProbe. Simulations show that pre-registe

---

### [142] Large Language Model Unlearning Under the Microscope: A Benchmark Study

**链接**: https://arxiv.org/abs/2510.07626
**作者**: Chongyu Fan, Changsheng Wang, Yancheng Huang, Soumyadeep Pal, Sijia Liu
**来源**: cs.LG cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [143] Designing and Evaluating Stagnation-aware Proactive LLM Agent in Group Brainstorming

**链接**: https://arxiv.org/abs/2612.09197
**作者**: Keru Wang, Pincun Liu, Saining Xie, Ken Perlin
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Idea stagnation -- where the flow, elaboration, and originality of ideas slow or halt -- is a persistent challenge in group brainstorming, usually caused by stagnation knowledge gaps, cognitive fixation, and poor interaction dynamics. Recent advances in large language models (LLMs) have enabled conversational agents that can monitor ongoing collaboration and intervene with timely, context-aware support, showing promise for improving group ideation. However, it remains unclear how such agents can proactively detect and resolve emerging stagnation, and balance assistance with user agency. In this work, we investigate the design and impact of a stagnation-aware proactive LLM agent for group brainstorming. We first conduct a formative study to identify key behavioral signals that characterize or indicate idea stagnation during collaborative ideation with reactive LLM agent available as baseline. Based on these findings, we prototype a proactive system featuring a multi-agent architecture t

---

### [144] Optimizing LLM Personas for the Two-Agent Divergent Association Task

**链接**: https://arxiv.org/abs/2612.11008
**作者**: Hiroya Makino, Hiroyuki Sakai
**来源**: cs.CL cs.AI cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Effective persona assignment in multi-agent LLMs remains unclear, especially for creativity tasks. We study this question using a two-agent setting for the Divergent Association Task (DAT), in which two LLM agents interact over two rounds and the final response is scored. We search all 1,024 pairs of binary Big Five personas with Gemma 4 26B A4B using an adaptive best-arm identification race. The race identified 18 high-scoring candidates, in 17 of which the second agent had the same persona: extroverted, antagonistic, conscientious, emotionally stable, and open to experience. The identified candidates also scored significantly higher than the rejected candidates on Qwen3.6-35B-A3B and Claude Opus 5, the two most persona-sensitive among five additional LLMs.

---

### [145] Learned Hindsight Credit Assignment for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2612.09361
**作者**: Varun Yerram, Gaurav Gupta, Jerry Kong, Abhijeet Awasthi, Luke Huan, Narayanan Sadagopan
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sparse outcome rewards make it hard to tell which actions actually mattered, and training on them directly risks treating pivotal actions and irrelevant ones alike. Existing work has approached this issue through both prospective credit estimation and hindsight prompting. We take a complementary approach: instead of prompting for feedback, we explicitly learn it. We ask: Given the outcome and the state, how likely was the action that was taken? Comparing this to current policy likelihood provides a fine-grained attribution of each action to the realized future, letting us amplify or suppress its share of reward accordingly. We train a lightweight parameter-efficient estimator of this hindsight conditional, avoiding repeated prompting and reliance on instruction following. We integrate the resulting action-level attribution into the GRPO policy-gradient objective to construct our method, Learned Hindsight Credit Assignment (LHCA). Across ALFWorld, Sokoban and BabyAI with 1.5B, 3B and 7B

---

### [146] LLM personas reverse where human political disagreement is greatest

**链接**: https://arxiv.org/abs/2612.10342
**作者**: Guoer Liu, Naijia Liu, Henry H. Zhou
**来源**: cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have emerged as potential low-cost substitutes for human survey respondents. Yet making LLM outputs safe and socially acceptable may conflict with faithfully representing human attitudes, including socially undesirable ones. We compare ten LLMs (1.08 million attempted runs) with 1,785 U.S. adults, varying issue sensitivity, question wording through logical negation, and demographic and political persona assignments. Among humans, liberal-conservative preference gaps nearly doubled from ordinary to socially sensitive issues (0.86 to 1.69 points on a seven-point scale). All ten LLM-assigned political personas reversed this pattern: gaps were 0.10 to 1.8 points smaller on sensitive issues. LLM responses also exhibited substantially less within-group variation than humans. Even persona-matched synthetic respondents can lead researchers to the opposite conclusion about where political disagreement is greatest.

---

### [147] Optimal Transfer Learning for Human Preference Scores from Heterogeneous Machine Judges with Application to LLM Rankings

**链接**: https://arxiv.org/abs/2612.10590
**作者**: Caixing Wang, Fan Zhou, Chao Ying
**来源**: stat.ML cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human pairwise comparisons are central to the reliable evaluation and ranking of candidate systems, such as large language models (LLMs), but are costly to collect at scale. Machine judges, including LLM evaluators and reward models, provide abundant auxiliary comparisons. However, their preferences often differ from human preferences and from one another. We propose an adaptive preference transfer estimator (APTE) under the Bradley--Terry model. APTE exploits a common low-dimensional preference space shared across heterogeneous machine judges to improve human preference estimation. Specifically, we first construct a low-rank pilot estimator of the machine preference matrix and apply a one-step Fisher correction to improve the estimation of the common preference space. We then estimate human preference scores within the learned space and adaptively combine the resulting estimator with a human-only estimator through exponential aggregation. We establish the non-asymptotic risk bounds fo

---

### [148] Proximal Actor-Critic

**链接**: https://arxiv.org/abs/2612.10857
**作者**: Zikang Shan, Han Zhong, Xiaoyu Chen, Hangxing Wei, Li Zhao, Liwei Wang
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned in LLM RL because they are difficult to train reliably and rarely justify their cost. We revisit value modeling and identify two root causes of critic failure: a) squared-error regression conflicts with cross-entropy pretraining, failing to leverage pretrained representations, and b) under proximal policy updates, small value drift is buried in large return variance, corrupting the critic online. To address both, we propose Proximal Actor-Critic (PAC), which pairs a pretraining-aligned binary cross-entropy objective with proximal online critic regularization. This regularization reduces in closed form to value-space smoothing, suppressing return noise without letting estimation errors compound. Changing only a

---

### [149] When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems

**链接**: https://arxiv.org/abs/2612.10794
**作者**: Sujoy Nath, Aswini Kumar, Archana Yadav, Akshay Nambi, Tanmoy Chakraborty
**来源**: cs.CL cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) based agentic systems are increasingly deployed for complex, long-horizon tasks involving reasoning, planning, and tool use. Current evaluation benchmarks rely almost exclusively on final task success, treating the agent's decision-making process as a black box. The outcome-centric approach fails to capture execution quality, masking how failures arise during intermediate steps, and obscuring why agents with similar success rates can exhibit substantially different failure dynamics. Our investigation shows that agent reliability must be evaluated at the execution trajectories by introducing a unified execution-level failure taxonomy that localizes breakdowns across the agent's decision pipeline, categorizing distinct execution pathologies without relying on task-specific ground truth. We propose a suite of reference-free trajectory meta-metrics, Tool Usage Entropy (TUE), Plan Distribution Divergence (PDD), and Reasoning-Action Correlation (RAC), to quantify c

---

### [150] Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples

**链接**: https://arxiv.org/abs/2612.06456
**作者**: Afshin Sadeghi, Sebastian Schmidt, Sujan Sai Gannamaneni, Michael Mock
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [151] RIPPLE: Exploiting Token Stability Propagation for Efficient Diffusion LLM Decoding

**链接**: https://arxiv.org/abs/2612.09434
**作者**: Xinchen Ma, Ling Wang, Xiaoman Wang, Yunshi Lan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Masked diffusion large language models (dLLMs) promise fast generation through parallel token unmasking, yet their practical decoding efficiency is often limited by conservative block-wise decoding. Existing block-wise diffusion decoders restrict token commitment to the current active block, typically selecting only a subset of high-confidence tokens. As a result, already-stabilized tokens outside the active block are not committed until the frontier reaches them, leaving much of the model's potential parallelism unrealized. We observe an empirical regularity in the denoising process: once a token's predictive distribution stops changing across denoising steps, its neighbors tend to stabilize shortly afterward, propagating outward like a ripple. Based on this observation, we introduce RIPPLE, a training-free decoding algorithm with a stability-aware scheduling strategy. Within the current active block, RIPPLE commits multiple high-confidence tokens in parallel. Once a token stabilizes,

---

### [152] Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving

**链接**: https://arxiv.org/abs/2612.07603
**作者**: Runguo Li, Dezhen Lu, Lingxiang Gao
**来源**: cs.LG cs.CL cs.DC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [153] StreamDLM: Streaming Video Understanding with Diffusion Large Language Model

**链接**: https://arxiv.org/abs/2611.38688
**作者**: Zifeng Wang, Jiangtao Wu, Junkun Chen, Jiacong Fang, Jingyi Liu, Haojie Zheng 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [154] DecompilAI: Training LLM Decompilers on Behaviour, Not Tests

**链接**: https://arxiv.org/abs/2612.11061
**作者**: Shreyas Avadhoot Gosavi
**来源**: cs.SE cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) now rewrite decompiler output into readable C, and they are trained and evaluated by whether that C compiles and passes a function's shipped tests. We show that this signal is weak: on HumanEval-Decompile, 8-33% of the outputs of five open models that pass every shipped test still behave differently from the original function on other inputs. We present DecompilAI, a test-free behaviour checker that uses no predefined or human-written test cases. It runs the original and the candidate side by side on seeded, type-aware inputs and a coverage-guided corpus, under sanitizers, and compares return values, written memory, reachable heap objects and printed output. Finding no divergence is evidence of agreement on the inputs tried, not a proof of equivalence. Comparing each of 164 functions with itself raises no false alarm, and the checker finds 41% of the injected bugs that the shipped tests miss. A cheap setting of the same checker is fast enough to serve as a 

---

### [155] Callboard: Agent-Assisted Venue Recommendation, Publication Planning and Deadline Tracking

**链接**: https://arxiv.org/abs/2612.11364
**作者**: Fabian Lukassen, Christoph Weisser
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Researchers choose publication venues, plan fallback options and track submission deadlines by hand, often before the dates of the next edition are announced. Callboard is an open-source web application that supports all three steps. Researchers describe their work, upload a draft or paste a paper link, and see the journals and conferences where similar recent papers appeared. For a specific manuscript, a project workspace estimates the probability of acceptance at each candidate outlet with a Bayesian credible interval. The workspace compares venue reputation, deadlines and review duration, and builds sequential submission plans with an in-app agent that uses a large language model (LLM). Researchers follow chosen venues on a personal board and receive upcoming conference deadlines in an iCalendar feed. A shared catalogue stores each key date as confirmed or estimated. A deterministic rule projects the next cycle of a conference, and an LLM agent in the background checks official page

---

### [156] Divergent large language model predictions from convergent representations in ambiguous word pairs

**链接**: https://arxiv.org/abs/2608.01816
**作者**: K. Jack Scott, Narun Pat, Veronica Liesaputra
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [157] LLM-GNN Co-Teaching for Few-Shot Graph Learning

**链接**: https://arxiv.org/abs/2606.11583
**作者**: Zhuoyi Peng, Hanlin Gu, Lixin Fan, Yi Yang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [158] Rethinking LLM Evaluation: Can We Evaluate LLMs with 200x Less Data?

**链接**: https://arxiv.org/abs/2510.10457
**作者**: Shaobo Wang and Cong Wang and Wenjie Fu and Yue Min and Mingquan Feng and Isabel Guan and Xuming Hu and Conghui He and Cunxiang Wang and Kexin Yang and Xingzhang Ren and Fei Huang and Dayiheng Liu and Linfeng Zhang
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [159] AgonEvolve: Co-Evolutionary LLM Code Evolution for Adversarial Game Strategy Synthesis

**链接**: https://arxiv.org/abs/2606.10389
**作者**: Haoran Li, Zengle Ge, Xiaomin Yuan, Yui Lo, Qianhui Liu, Bocheng An 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [160] ExactLLM: Exhaustively Evaluated Language-Model Games for Benchmarking Shapley Value and Interaction Estimators

**链接**: https://arxiv.org/abs/2612.11095
**作者**: Oguzhan Katar
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Shapley values and Shapley interactions of large language model (LLM) inputs are computed by estimators that query the model on a few hundred coalitions, yet they are evaluated on games whose exact values are cheap: synthetic sums of unanimity games (SOUM) and a small DistilBERT classifier. We release ExactLLM, the complete value tables of 1,960 games from nine open instruction-tuned LLMs with 1 to 8 billion parameters on four classification tasks, with 12- or 16-word players, and their exact Shapley values, Shapley interaction indices (SII) and Faithful Shapley interaction indices (FSII). With 12 players, LLM games are far less additive than DistilBERT games with a log-odds or 2p-1 value: 11 to 23% of their variance lies in interactions of order four and above, against 3 to 4%, and they need 5 to 15 times as many Fourier coefficients to carry 90% of the variance; the jump-valued game of shapiq 1.4 lies in their range. Scoring 34 configurations of 19 estimators from shapiq 1.9 in 1,416

---

### [161] MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding

**链接**: https://arxiv.org/abs/2612.11687
**作者**: Amir Aghdam, Shawn Bonk, Mahdi Alizadeh
**来源**: cs.CL cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds large language model (LLM) reasoning in an executable knowledge graph compiled from coding guidelines. The LLM acts as an agent that can only navigate the graph through tools, quoting the note for each fact it records; a deterministic executor selects the codes, enforces every encoded rule, and asks the surgeon a targeted question wherever a deciding fact remains unresolved. A clinical workspace shows coders the navigation path as a reviewable reasoning trace and lets surgeons answer questions with one tap; the graph works with any compatible LLM without fine-tuning. On 1,965 real operative notes from Jefferson Health neurosurgery, with four open-weight models served on-premise, MedNav improves micro-F1 over retrie

---

### [162] Wander, Don't Drift: Controlling Radial Excess in Latent Reasoning

**链接**: https://arxiv.org/abs/2612.10208
**作者**: Yuwen Hao, Jindong Li, Peiyang Shi, Jinchang Zhu, Menglin Yang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) implicit reasoning, which performs multi-step computation in continuous latent space, has emerged as a promising alternative to traditional language-based reasoning for its superior efficiency and potential for advanced planning. However, existing implicit reasoning paradigms often suffer from latent instability: as the latent-token budget increases, intermediate states may drift. We propose Wander, a lightweight geometric regularizer that treats latent tokens as a sample-specific trajectory and constrains excessive deviations from its centroid through a hinge-style trust region. This bounded constraint suppresses runaway drift while maintaining sufficient representational diversity. By applying no penalty within the trust region, Wander preserves useful latent exploration while selectively correcting outlier states that may destabilize recursive reasoning. Extensive experiments on several reasoning benchmarks (e.g., GSM8K and SVAMP) show that Wander improves

---

### [163] Too Perfect to Be Human: Detecting LLM Contamination in Survey Open-Ends Depends on Respondent Satisficing

**链接**: https://arxiv.org/abs/2612.09082
**作者**: Mao Li
**来源**: cs.CL cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Open-ended questions once helped screen out survey bots that gave duplicative or nonsensical answers. Large language models (LLMs) can now give plausible answers. We show that the surviving human/LLM signal on short open-ends is largely respondent effort. Real respondents satisfice, giving short, low-effort answers under time pressure, so an LLM answer is caught for being richer and more on-topic than human answers. The detector measures effort through surface features such as punctuation, casing and stopword rate. A model given only these surface features nearly matches the full detector, so the detector's false positives fall on genuine humans by writing style, unequally, and for reasons unrelated to deception. An adaptive LLM evades this detector by satisficing; its answers, written by no respondent, are worthless as data, and usually less informative as well. In our red-team framework, an offender trained by reinforcement learning evades the detector, which we retrain each round, a

---

### [164] The Personalities People See in AI: Characterizing and Evaluating LLMs Through Online Discourse

**链接**: https://arxiv.org/abs/2612.09511
**作者**: Han Li, Zihan Liu, Fengyang Lin, Xinyao Lyu
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language models (LLMs) become increasingly human-like, personality offers an important lens through which users interpret their behavior and differentiate among models. Yet little is known about how users themselves attribute and evaluate LLM personality in everyday discourse. We address this gap through a large-scale computational analysis of nearly 650,000 Reddit posts in user communities of ChatGPT, Claude, and Gemini from 340,000 users. Drawing on lexical personality psychology, we examine which traits users associate with LLMs, how those traits are evaluated, how perceived personality profiles differ across models, and how these perceptions change over time. We find that users broadly attribute LLM traits around warmth and competence, while stronger evaluative valence centers on interactional qualities such as consistency, adaptability, and responsiveness. Longitudinally, perceptions shift from more immediate judgments toward more dispositional understandings. Prosocial a

---

### [165] Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference

**链接**: https://arxiv.org/abs/2612.09298
**作者**: Yilin Yang, Weidong Shi, Chengming Zhang
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports. One task becomes hundreds of LLM calls, and the bottleneck is inference, not retrieval: the calls take about 78% of end-to-end wall-clock under live web search, a share that depends on the accelerator. We characterize this workload at the LLM-call layer (800 tasks, 15,296 calls) around one property, content recycling: a span of text is generated once but served many times. It is re-read during prefill, and re-emitted, often verbatim, during decode. Recycling is uneven -- per-call copy rates split into a transcriptive and a transformative mode -- yet it is predictable. Our central finding is that a call's copy rate can be read off the target model's prompt-final hidden state by a linear probe, before the call decodes its first token. We put that read-out to work at both ends of inference. Attention-guided selective recomputation repairs only the reused tokens that are both perturbe

---

### [166] SWE-Fuzz: Coding Agents Are Autonomous Software Fuzzers

**链接**: https://arxiv.org/abs/2612.11350
**作者**: Doha Nam, Yihan Yang, Chenyuan Yang, Lingming Zhang, Yiling Lou
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Software has become a cornerstone of modern society, making it critical to identify software bugs before they reach production systems. Fuzzing is one of the most widely adopted and powerful approaches for bug detection. While Large Language Models (LLMs) and agents have shown promising results in fuzzing, most LLM-based and agentic fuzzers still either require customized fuzzing workflows or rely on traditional AFL-style fuzzing engines as an integral component. In this paper, we ask: how do modern coding agents perform on fully autonomous software fuzzing? To this end, we build SWE-Fuzz, a simple fuzzing pipeline that leverages off-the-shelf coding agents (such as Codex CLI or Claude Code) for coverage-guided fuzzing. More specifically, given any module or program under test, SWE-Fuzz uses coding agents to autonomously explore additional code regions in successive rounds, guided by per-round coverage feedback. Once the coverage gains level off, SWE-Fuzz lets coding agents aim directl

---

### [167] When Was the Design Decided? A Provenance Test for Human-Centred Learning Analytics

**链接**: https://arxiv.org/abs/2612.09120
**作者**: Anna Wr\'oblewska, Filip Kucia
**来源**: cs.HC cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Published accounts of human-centred learning analytics rarely clarify which design decisions stakeholders could shape. We harvested 909 records from LAK proceedings and the Journal of Learning Analytics (2019-2026, as available at harvest). After removing one catalogue record, a reproducible text filter identified 56 candidates among 908 records; blind screening of 50 rejected records found no additional title or abstract claims. Using LLM-assisted coding with targeted human verification, we analysed 31 articles in full text for two design commitments: the measure of success (C5) and decision-making authority and veto (C7). Only four articles defined success in terms of an intended learning outcome, while ten were coded as having no identified success measure. Deployment authority was coded as unreported in 14 articles and attributed to researchers in 6. Two articles were coded as reporting stakeholder-induced reversals, although their attribution to specific commitments requires inter

---

### [168] Mega-Prompt: Declarative Context Assembly

**链接**: https://arxiv.org/abs/2612.08599
**作者**: Max Amiri (University of Otago, Dunedin, New Zealand), David Eyers (University of Otago, Dunedin, New Zealand)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can explain software repositories, generate documentation, implement features, and repair defects. Coding agents let LLMs discover repository context through tool calls; each tool call and its result are appended to the next request, so the request size grows with every tool call. However, for many tasks the relevant evidence is known in advance, and leaving the LLM to decide how to build the context may lead to spending extra tokens on parts unrelated to the task or, even worse, producing the wrong context. We present Mega-Prompt, an open-source tool that assembles task-specific context from a declarative JSON configuration into an inspectable bundle. The bundle can be submitted as a single request (Prompt Mode) or used as the starting context of an iterative tool-using loop (Agent Mode). We compared both modes with two coding agents, OpenCode and pi, using four LLMs in nine open-source repositories for three common tasks: documenting a repository, adding 

---

### [169] FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality

**链接**: https://arxiv.org/abs/2612.08550
**作者**: Tianshi Cai, Zimu Wang, Xueqing Peng, Sophia Ananiadou, Jiahuan Pei
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-as-a-Judge is widely used for financial report assessment, but it often lacks proactive evidence seeking and traceable decision-making. We introduce FinAuditor, an agentic auditor that reframes financial report assessment as a proactive, tool-augmented process verification, rather than passive text scoring, with structured trails for evidence retrieved or computed during verification. Given an investment report, it employs a reasoning loop over three tool interfaces: semantic search over earnings-call transcripts, a sandboxed code interpreter for historical-price analysis, and web search for supplementary external context. It produces structured verdicts indicating whether each recommendation is evidence-grounded, along with rubric-based quality scores across five dimensions. We conduct a systematic evaluation on the Earnings2Insights benchmark across five LLM backbones. For all five, FinAuditor yields a higher Spearman correlation with the benchmark team ranking than the correspon

---

### [170] A Common Decomposition of Errors in User Simulation

**链接**: https://arxiv.org/abs/2612.08240
**作者**: Doruk Okur and Furkan Pala and Cem Pehlivan and Abdulsamet Alan and Eren Ekrem Kall{\i}k\c{c} and Baran Ata\c{s} and \"Omer Veysel \c{C}a\u{g}atan
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Simulated users are increasingly used to evaluate and train interactive systems. Their trustworthiness is usually reported as a single ``human-likeness'' or fidelity score. We argue that this number aggregates several distinct failure modes that different subcommunities already study separately (persona controllability, population representativeness, behavioral realism, judge reliability, and sample coverage) under different names and with non-comparable metrics. We offer a common decomposition, running from a latent persona to a constructed representation to the human and LLM behavioral distributions and finally to a measurement, under which these scattered problems become facets of one pipeline. Mapping recent findings onto this decomposition, we find that their reported failures correspond to different terms, and that a single aggregate score cannot say which term is responsible for a poor result, since the terms are separable only by targeted intervention and not from a scalar. Fid

---

### [171] Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries

**链接**: https://arxiv.org/abs/2612.11599
**作者**: Wenrui Xu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents that use tools increasingly rely on escalation guided by uncertainty to decide when a stronger LLM should replace a base LLM's action. However, uncertainty indicates where intervention may be needed, not whether it will help: replacement may Repair an error, repeat the same failure, preserve a correct action, or Damage it. At explicit tool selection boundaries, uncertainty contains transition information beyond error likelihood. We decompose escalation value into error opportunity, conditional Repair rate among base errors, conditional Damage rate among base-correct decisions, and the resulting Repair minus Damage Net mass. With LoTIS (Logit-based Tool-selection Intrinsic Signal), a set of four boundary measures derived from logits, we examine three base LLMs and two strong LLMs across three agent tool selection benchmarks. Regions of high uncertainty contain more base errors, and those errors have higher

---

### [172] Prior-informed Design: Text-to-Design Generation with Multimodal Priors

**链接**: https://arxiv.org/abs/2612.10989
**作者**: Shirong Yang, Ying Cao
**来源**: cs.GR cs.CV cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graphic design generation from text has recently achieved remarkable progress, with various generative models being developed to synthesize visually appealing and editable designs. Existing models rely heavily on design data during training to acquire all the knowledge required for design generation and, therefore, suffer from the scarcity of high-quality layered data in the graphic design domain. In this paper, we present a data-efficient framework for graphic design generation, Prior-informed Design (PriDe), which effectively capitalizes on readily available design-related knowledge from two frozen pre-trained models: a large language model and a text-to-image model, instead of learning all design knowledge from scratch. To fully leverage multimodal priors from the pre-trained models, the proposed framework trains a generative model of residuals in a design latent space, where the residual is defined relative to an encoded prior design directly constructed using the pre-trained model

---

### [173] CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement

**链接**: https://arxiv.org/abs/2612.09817
**作者**: Ga-Chun Lin, Toshiyuki Ichiba, Sameer Deshmukh, Takumi Honda, Takahide Yoshikawa, Tarek S. Abdelrahman
**来源**: cs.LG cs.AR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms. CMoE introduces coarse-grained structured sparsity into attention and feedforward layers of an LLM, allowing for efficient utilisation of high-speed data movement mechanisms used to move data to/from accelerators' local memories. CMoE partitions each weight matrix of a feedforward layer column-wise across E experts. A router activates k out of these E experts for each input token, thereby reducing compute and weight data movement by k/E. CMoE similarly adds a router to a multi-head attention layer, treating heads as experts, to achieve similar sparsity and reductions in compute and data movement. CMoE further introduces a logit biasing technique to encourage routers to repeat expert selections across consecutive tokens, amplifying data movement savings beyond the sparsity-induced baseline. Empirical evaluation using 1B-param

---

### [174] DeepWork: A Four-Tier Live-Browser Enterprise Benchmark and Forkable RL Gym

**链接**: https://arxiv.org/abs/2612.08483
**作者**: Bhavani Kalisetty, Arjun Chintapalli
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single-workflow browser benchmarks are saturating: top closed agents exceed 90% success on our prior 113-task suite (Simulations), yet fail on real office work combining conflicting policies, linked spreadsheet repair, collateral safety, and finite step budgets. We introduce DeepWork, a 306-task live headless-Chrome benchmark and copy-on-write forkable RL gym spanning ten coupled enterprise apps, six verticals, four difficulty tiers (L1-L4), and five isolated splits. Episodes run strictly through browser and file UIs with zero backend SQL, zero LLM judges, and signed SHA-256 receipts. On a 13-model Frontier Latin Square (156 runs) at maximum reasoning effort, strict Pass@1 falls monotonically across six labs from 94.4% (L1) to 83.3% (L2), 44.4% (L3), and 0.0% (L4), spanning 75.0% to 25.0% over a 112x cost spread (0/39 on Tier 4). For single-GPU browser RL, we pair >15x faster prefix-cached vLLM rollouts and pure-Triton Gated DeltaNet kernels with strictly on-policy updates inside a <3%

---

### [175] MorphFlow: Dynamic Test-Time Topology Optimization for Agentic Workflow Orchestration

**链接**: https://arxiv.org/abs/2612.09006
**作者**: Liguang Liu, Daoyuan Li, Jiawen Kang, Zuyuan Yang, Xiaohuan Li, Shengli Xie
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic workflow orchestration has emerged as a promising paradigm for improving LLM-based multi-agent systems, yet adapting workflow topology to individual queries remains challenging. Existing workflow search methods commonly optimize reusable structures at the dataset level, while query-adaptive orchestration must balance flexible topology modification with the constraints required for reliable execution. We propose MorphFlow, a reinforcement learning-based framework that treats workflow orchestration as Test-Time Topology Optimization over executable directed acyclic graphs. The key idea is validity-aware graph morphing. Rather than building workflows from scratch, MorphFlow refines existing graphs through typed atomic edit operations, with executability enforced by validity-aware screening and final-candidate selection. A compact masked Dueling-DQN policy is trained offline from execution feedback and paired with a population of high-performing graphs, forming a reusable topology 

---

### [176] Simulating the Patient, Not Just the Population: Aligning Autoregressive Patient Simulators for Clinical Faithfulness

**链接**: https://arxiv.org/abs/2612.09457
**作者**: Guanglin Zhou and Chaiquan Li and Jinghui Liu and Sebastiano Barbieri
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Autoregressive patient simulators can match population-level electronic health record statistics while generating clinically inappropriate individual trajectories, e.g., giving a blood thinner to a patient with active bleeding or assigning a pregnancy-related diagnosis to a male patient. Post-hoc language-model auditing can identify and filter such outputs but leaves the underlying generator unchanged. Guided by clinical feedback, we focus on three complementary dimensions of patient-level clinical faithfulness: patient-context grounding, diagnosis--treatment coherence, and demographic validity. We introduce CLiPS, a generator-level framework that combines a continuous embedding prefix derived from early clinical text, knowledge-guided fine-tuning on clinically selected trajectories, and deterministic masking of predefined demographic conflicts during decoding. We further introduce a scalable evaluation protocol combining quantitative measures with multi-LLM assessments, selected judgm

---

### [177] TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?

**链接**: https://arxiv.org/abs/2612.09395
**作者**: Zhengnan Guo, Yanmei Gu, Chikang Wang, Liangyu Zha, Yongzhen Guo, Fei Tan
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft, a benchmark for evaluating LLM agents as financial decision makers under modern, general-purpose agent harnesses. Beyond realized returns, we propose CREDO (Contrastive Rubrics from Ex-post Decision Outcomes), which automatically induces process-evaluation criteria by contrasting trajectories that face identical market conditions but realize different outcomes. Our experiments demonstrate that it generalizes reliably across stocks, harnesses, models and markets, making it a reasonable proxy for outcome-based evaluation. We evaluate seven frontier models across three agent harnesses, yielding 21 model-harness systems on 100 tickers, 2,100 complete trajectories, and 18,837 allocation decisions. Overall, Claude 

---

### [178] AI Versus Hackers in Sustained Offensive Cyber Engagements

**链接**: https://arxiv.org/abs/2612.08464
**作者**: Marius Vangeli, Joel Brynielsson, Mika Cohen, Farzad Kamrani
**来源**: cs.AI cs.CR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The financial and human resources required to execute cyberattacks have historically constrained their frequency and scale, but large language models are now rapidly reshaping the field of cybersecurity. However, there is still limited insight into how AI agents compare to human ethical hackers in realistic scenarios. We evaluate three large language model agents in a sustained offensive cyber engagement on a custom cyber range with 20 scored objectives along branching attack chains across 140 runs over 4,054 hours. We compare their performance to 1,266 participants spanning 133,460 hours of self-reported work. We also introduce seven informational assistance conditions to assess how performance depends on external guidance, and evaluate the agents' operational security. We find that GPT-5.6 Sol matches the score of high-performing participants while completing the engagement substantially faster and at a lower cost, even when provided with less starting information than the participan

---

### [179] Rarity is Specificity: A Zipf Scaling Law of Context for Rare Words in Large Language Models

**链接**: https://arxiv.org/abs/2612.09209
**作者**: Galen J. Wilkerson
**来源**: cs.CL cs.LG physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Rare words carry more context than frequent ones, but how much more, and how language models use it, has not been measured cleanly. Using bias-free collision estimators calibrated to read zero on shuffled text, we find a model-free Zipf law of context: a word's topical specificity grows as a power of its frequency rank, roughly r^0.25, across four English corpora and German Wikipedia (exponent 0.22 vs. 0.23), while next-word predictability stays flat. Language models encode this law. In Phi-3.5 and Qwen3-4B, a rare word on its own strongly predicts its surrounding passage, yet is cheap to replace in running text, where context already supplies the topic; rare words also influence hidden states over longer distances, and occupy more isolated regions of embedding space beyond what frequency explains, across four model families. Following the curve past rare words does not lead to abstract concepts: across words, phrases, sparse-autoencoder features, sentence clusters and LLM-extracted id

---

### [180] Aligning LLMs with Strategic Human Feedback: Truthful Aggregation without Monetary Incentives

**链接**: https://arxiv.org/abs/2612.10364
**作者**: Shugang Hao, Lingjie Duan
**来源**: cs.AI cs.GT
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> To better serve users' demands, it is crucial to tightly align LLM-generated content with user preferences. Modern LLM systems (e.g., ChatGPT and Gemini) crowdsource preference feedback from massive users through unpaid channels, where hundreds of strategic votes suffice to shift model rankings. Existing works rely on monetary payment to incentivize truthful feedback, which is structurally unavailable with no payment channel to voluntary labelers. In this paper, we study how to truthfully aggregate human preferences from strategic labelers without monetary incentives. We prove that both the current averaging practice of LLM alignment and the truthful weighted median can incur a large alignment loss. We design a PArtial Information Disclosure (PAID) mechanism to ensure labelers' truthful feedback and minimize the system's alignment loss. We prove that PAID's alignment loss is at most 1/4 of the averaging practice, 4/7 of committed averaging in Bayesian equilibrium, and 5/11 of the weigh

---

### [181] Beyond the Verdict: Measuring the Effect of Semantic Factorization of Safety Judgment

**链接**: https://arxiv.org/abs/2612.10286
**作者**: Rikhiya Ghosh, Himanshu Kumar, Sriram Venkatapathy, Thomas Paniagua, Alexandre G.R. Day, Pranab Mohanty
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Current LLM-as-a-judge systems often output a single safety verdict, which obscures separate decisions regarding policy applicability, violations, severity, and behavior. We study the effect of explicit modeling and inferencing of these decisions on judge model behavior. Across both inference-time prompting and task-specific training, we compare holistic, joint multi-axis, and independent axis-specific judges. Independent axis-specific judges show overall better performance, for both prompting and training paradigms. Failure analysis shows the largest gain of decomposition from policy applicability errors. Robustness experiments further reveal that decomposition itself is not beneficial uniformly. Joint multi-axis training is highly robust meaning-preserving and policy-relevant perturbations, yet remain sensitive to the autoregressive ordering of its outputs.

---

### [182] CreativeTrace: Benchmarking the Provenance of Ideas in Long Multi-Party Deliberation

**链接**: https://arxiv.org/abs/2612.08376
**作者**: Jiazheng Li, Xiaotian Su, Dylan Banarse, Amal Rannen-Triki, Ulrich Paquet, Rida Qadri 等 (10 人)
**来源**: cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As Large Language Models (LLMs) take part in human co-creation and group decision-making, they must be able to trace where an idea came from and what became of it. However, current evaluations of LLM creativity focus on the creative product, leaving the deliberative process, how ideas spark, drift and resolve, unmeasured. Tracing this process is a problem of credit assignment. In a long deliberation, the turn that first introduces an idea is often a passing remark, and its fate is often never stated. We present CreativeTrace, to our knowledge the first benchmark for turn-level idea provenance and credit assignment in real multi-party deliberation. It traces 8,667 ideas turn by turn through 246 meetings in over 100k annotated records. The benchmark contains 61,718 natural-length items and 12,256 paired 128k-context variants. Answers comprise identifiers, closed labels, sets or structured combinations, scored by exact match rather than by a model judge. Across twelve evaluated LLMs, loca

---

### [183] CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring

**链接**: https://arxiv.org/abs/2612.11019
**作者**: Wenkai Chen, Tianshu Li, Wenyong Huang, Yichun Yin, Lifeng Shang, Chengwei Qin
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Standard LLM agent evaluation relies on costly live rollouts that primarily capture coarse-grained agentic capabilities and are impractical for unadapted base models. Recent work replaces rollouts with static trajectory scoring via next-token prediction, yet still struggles with fine-grained capability diagnosis and evaluation efficiency. To bridge this gap, we introduce Capability-Aware Trajectory Scoring (CATS), a zero-rollout framework for efficient, fine-grained capability diagnosis across both instruction-tuned and base models. CATS localizes distinct capability spans offline in verified teacher trajectories, projects them onto each candidate model's tokens, and aggregates their next-token rank signals to quantify each capability. To bound prefill cost and improve efficiency, CATS employs span-anchored \emph{First-$k$} selection to evaluate the union of each capability's earliest $k$ evidence turns, scoring roughly one-tenth of turns while preserving diagnostic fidelity. On multi-

---

### [184] TxRCA-Bench: Evaluating Agentic Root-Cause Analysis of EVM Exploits from On-Chain Evidence

**链接**: https://arxiv.org/abs/2612.10624
**作者**: Xiaohai Xu
**来源**: cs.CR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> DeFi exploit transactions offer a well-specified testbed for AI security agents because each incident pairs a deterministic, publicly auditable on-chain event with a documented root cause. We present TxRCA-Bench, a benchmark of 70 real-world EVM exploit transactions spanning eight vulnerability categories on Ethereum and BSC. We evaluate seven frontier AI agent configurations on autonomous on-chain root cause analysis, covering GPT-5 High, GPT-5.3-Codex, GPT-5.4 (High/XHigh), Claude Sonnet 4.6, and Claude Opus 4.6 (High/Max). Each agent receives only a transaction hash and can query blockchain APIs, with no access to web search or off-chain context. Two independent LLM judges score all 490 runs (inter-judge $\kappa = 0.58$). Both rank Claude Opus 4.6 Max first and GPT-5 High last, despite differences of 15 to 29 percentage points in absolute success rates. With success defined as a score of at least 5 out of 7, Opus 4.6 Max succeeds on 72.9% of cases under the Opus judge and 48.6% unde

---

### [185] PIPA: Profile-Inferred Personalization Adaptation for Proactive Agent

**链接**: https://arxiv.org/abs/2612.08826
**作者**: Lam Nguyen, Huaze Tang, Yuanbo Tang, Keer Hu, Yang Li, Wenbo Ding
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Proactive agents must decide whether and how to assist before users explicitly ask for help. This requires inferring how a particular user tends to respond to assistance from limited interaction history. We introduce $PIPA$ (Profile-Inferred Personalization Adaptation), which represents each user through compact interaction skills that pair recurring contexts and intervention patterns with behavioral evidence of receptivity. PIPA maintains a probabilistic belief over these preferences and uses profile conditioned simulation to choose among remaining silent, asking, suggesting, or acting. Across three LLM backbones, PIPA improves proactive timing, and on two of the three it substantially improves intention prediction. The reconstructed profiles are user-specific and predictive of held-out behavior: replacing a user's profile with another user's reduces proactive-timing AUROC from $0.891$ to $0.492$. Controlled ablations separately test the contributions of user-specific representation, 

---

### [186] When There Is No Task: The Default Assistant Mode of Instruction-Tuned LLMs

**链接**: https://arxiv.org/abs/2612.09633
**作者**: Changshen Han
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ask an instruction-tuned LLM to do nothing -- send an empty message, a bare "Hi.", or pure whitespace -- and before it writes a single word, its internal state has already settled into a specific configuration. We call this the default assistant mode, and we show it is not a vague intuition but a measurable, causally load-bearing direction in the residual stream. Across four instruction-tuned models (Qwen2.5 0.5B/3B/7B, Llama-3.2-3B) plus base-weight controls, states under eight heterogeneous null inputs (empty strings, multilingual greetings, whitespace, emoji, gibberish) are linearly separable from task states with leave-one-out accuracy 1.0 -- and the separation survives length matching, is not the attention sink, and is absent in raw-text mode (the chat protocol elicits it even from base weights). The mode is causally load-bearing: patching it into a task context flips the output from structured code to "Hello! How can I help you with writing..."; ablating it removes the contractio

---

### [187] Capturing and Assessing Experimentally Altered States of Consciousness With Conversational Agents in Cognitive Neuroscience

**链接**: https://arxiv.org/abs/2612.09258
**作者**: Juan Carlos Farah, Louis Albert, Fosco Bernasconi, Unnat Antani, Lucas Burget, \'Elise Collet 等 (10 人)
**来源**: q-bio.NC cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used for psychological text analysis and as conversational agents in mental health settings. While LLM-powered agents have recently been deployed as automated interviewers in survey, clinical, and forensic settings, their use for capturing phenomenological reports in controlled experiments remains underexplored. We present the first application of an LLM-powered conversational agent for semi-structured phenomenological interviews in a within-subject cognitive neuroscience experiment, and propose a hierarchical Question-Interaction-Exchange-Trigger (QuIET) model combining experimenter-defined structure with LLM-generated adaptive probing. Twenty-eight healthy participants were interviewed after synchronous and asynchronous conditions of a robotic somatomotor task, the latter inducing presence hallucinations (PHs), the sensation of a nearby presence when nobody is there. Agent-collected Likert ratings replicated established findings, with asy

---

### [188] ADAGE: Automated Discovery of Auto-Bidding via Blueprint Graph Evolution with a Wiki Knowledge Base

**链接**: https://arxiv.org/abs/2612.10949
**作者**: Binbin Zuo, Hao Zhao, Liang Wu, Shan Gu, Kaiwen Jiang, Yuanheng Zhu 等 (10 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Auto-bidding requires sequential decisions under limited budgets, and developing effective algorithms remains labor-intensive. LLM-based approaches can automate this process by treating each algorithm as a candidate and evolving candidates across generations. Existing methods, however, usually evolve source code directly, requiring every design change to be implemented as executable code. Moreover, knowledge from different search branches is not systematically organized, making prior search experience difficult to reuse. To address these limitations, we present ADAGE, the first end-to-end application of LLM-driven algorithm discovery to auto-bidding. ADAGE treats the blueprint graph itself as the evolutionary candidate, integrating a meta-and-design description with a computation graph. The meta-and-design description guides modifications to computational operators and their connections at the graph level. By linking design rationale with graph modifications, blueprint graphs provide a

---

### [189] ADEPT: Adaptive Dual-Path Evolution with Per-User Tuning for Graph-Based Recommendation

**链接**: https://arxiv.org/abs/2612.09496
**作者**: Xiaolong Luo, Bo Liu, Zihao Huang, Shichao Zhang, Jingqi Ye, Fujun Han
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Graph-based recommendation has become a fundamental paradigm of modern recommender systems with broad real-world applications. To improve recommendation capability, previous works have mainly focused on enriching user and item representations with LLM-derived semantic knowledge or retrieving compact personalized subgraphs. However, these existing works neglect two key factors, i.e., user heterogeneity and complementary information, which limit their effectiveness across users of varying activity levels and interaction densities. To address these limitations, we propose an Adaptive Dual-Path Evolution framework with Per-User Tuning for Graph-Based Recommendation, termed ADEPT. ADEPT consists of three novel and effective strategies. Specifically, we first design an Adaptive Granularity Subgraph Construction to learn user-specific subgraph granularities from coverage-based pseudo-labels. Then, a Dual-Path Graph Evolution with Contrastive Learning strategy is proposed to simultaneously pre

---

### [190] CausalViT: A Native Causal Vision Encoder at Million-Token Scale

**链接**: https://arxiv.org/abs/2612.11463
**作者**: Muxi Diao, Lele Yang, Jiankang Chen, Bin Wen, Jiapeng Chen, Yulong Chen 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce CausalViT, a native causal vision encoder that scales to millions of visual tokens under constant history memory while preserving fine-grained spatial semantics. At its core lies a 3:1 hybrid spatiotemporal backbone pairing intra-frame bidirectional interaction with strict cross-frame causality: Kimi Delta Attention (KDA) propagates long-range temporal context through a fixed-size recurrent state, while Mixture-of-Time Attention (MoTA) provides direct access to bounded recent neighborhoods, backed by continuous-time encoding and bespoke hardware-efficient kernels. Pretrained in two stages---first on 20B image-text pairs, then on 5B image-text and 1M-hour video-text data (captions and QA)---CausalViT serves as a standalone, transferable visual backbone. To further cut downstream LLM prefill cost, we pair it with PatchSelector, a query-independent sparse token selector over CausalViT's contextualized features, and dense-to-sparse on-policy distillation (D2S-OPD). Under fair 

---

### [191] GALA: Global Amortized Latent Attention for KV Cache Compression

**链接**: https://arxiv.org/abs/2612.10105
**作者**: Guang Yang, Fengchen Liu
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Key-value (KV) cache memory dominates long-context LLM inference, and looped models amplify this cost by caching separate states across recurrent passes. Independent per-layer compression ignores cross-visit redundancy and degrades sharply under tight budgets. We propose Global Amortized Latent Attention (GALA), encoding one shared global base at the first full-attention visit paired with compact, FP8 quantization-conditioned stage residuals across all visits. On a 26.40B looped MoE backbone with all 176 quantized expert tensors frozen, GALA adds 0.060% bottleneck parameters (0.091% total trained) to cut full-attention FP8 KV payload 8.0x to 2.25 KiB/tok with zero re-quantization. In a matched 390M-token pilot, GALA exceeds a 6.0x loop-local variant by +0.81 pp at 25% less KV; after scaled distillation and KL-anchored post-training, it retains 99.1% six-benchmark accuracy (-0.71 pp), recovers 84.38% matched BFCL v3 tool calling, and matches uncompressed generation (80.0% GSM8K, 98.0% S

---

### [192] Trustworthy Large Language Models in Organisations: A Competence-Based Alignment Framework

**链接**: https://arxiv.org/abs/2612.10071
**作者**: Daniel Pascal Hefti, Tianxiang Lu
**来源**: cs.AI cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) increasingly influence strategic decision-making in organisations, yet their alignment with organisational culture, values, and goals (OCVG) remains underexplored. Existing bias mitigation techniques primarily address societal categories, such as gender, race, and religion, offering limited relevance for small and medium-sized enterprises (SMEs) seeking to embed their unique ethos into AI systems. Moreover, SMEs often lack the resources to implement complex alignment strategies. This study proposes a novel, human-centred approach: adapting methods from competence management, traditionally used to align human behaviour with organisational expectations, to guide and evaluate LLM outputs. Results show statistically significant improvements in alignment scores for treatment models across different datasets and languages (Mann-Whitney U, $p<.001$; Rank Biserial Correlation $r_{rb} = .36$). Human validation of 8.73% of outputs confirmed strong agreement with auto

---

### [193] Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models

**链接**: https://arxiv.org/abs/2612.10185
**作者**: Xiangpeng Deng, Jie Fu, Wendy Hui Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Quantization has been widely adopted to enable the efficient deployment of large language models (LLMs), yet its impact on alignment-related behaviors remains poorly understood. In this paper, we present SCALE, the first systematic framework for evaluating and understanding how quantization affects LLM sycophancy. Specifically, we investigate two forms of sycophancy: opinion-driven sycophancy and authority-driven sycophancy. Through extensive experiments on three representative LLMs and four state-of-the-art quantization methods, we uncover two contrasting findings: (i) low-bit quantization can substantially amplify opinion-driven sycophancy relative to full-precision models, whereas (ii) quantization has little impact on authority-driven sycophancy, with the relative change in the authority-conditioned sycophancy rate remaining small even at 4-bit precision. To explain these contrasting effects, we conduct logit-lens analyses at the output level and divergence analyses at the internal

---

### [194] Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs

**链接**: https://arxiv.org/abs/2612.11187
**作者**: Xiang Zheng and Ning Xu
**来源**: cs.LG cs.AI physics.ao-ph
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained AI weather models rival numerical weather prediction on medium-range forecasts, yet long autoregressive rollouts can drift seasonally, weaken ageostrophic circulations, damp small-scale kinetic energy, or blow up. Retraining with physical losses is costly, and gradient fine-tuning with practical short-horizon backpropagation struggles to suppress slow drift. We introduce Physics-Guided Mechanistic Weight Editing, realized by Weight-Space Programming (), a backpropagation-free framework in which LLM agents localize and repair dynamical mismatches inside frozen models. Using linear probes and controlled forward perturbations on interior activations, builds compact edits that are screened against ERA5 interannual variability, WeatherBench 2 short-range skill, and constant-twin shortcut checks. On held-out 2020 data, reduces the annual climate errors of SFNO and Pangu-Weather by up to 76% and their storm-track variance error by up to 85%, and extends the stable rollout of FourCa

---

### [195] Multi-modal LLMs for Nuanced Analysis of Human Behavior in Virtual Environments

**链接**: https://arxiv.org/abs/2612.08285
**作者**: Betul Dincer, Stacy Marsella
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Studies of human behavior in rich, virtual environments, particularly those concerned with emotional and behavioral contagion, are typically analyzed through aggregated measures that discard most of what participants actually did: what they attended to, how they reacted to their surroundings, and why. To recover that detail at scale, we present a three-stage multimodal LLM framework. In the first stage, the model is given an example analysis written by the researcher, a brief guidance text, and keyframes establishing the setting, and from these the model writes its own analysis prompt: an explicit, human-readable instrument the researcher can inspect and edit. In the second stage, this instrument is applied to every video in the dataset, producing timestamped behavioral analyses of the kind a researcher would write. In the third stage, the analyses are clustered into rich behavioral categories read out of the data rather than fixed in advance. We evaluated the approach on simulated eme

---

### [196] Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning

**链接**: https://arxiv.org/abs/2612.11190
**作者**: Vignesh Kothapalli, Vid Kocijan, Abdullah Alchihabi, Aaron Zolnai-Lucas, Rishabh Ranjan, Myunghwan Kim 等 (7 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimodal model that combines the statistical understanding from native tabular data with reasoning over external textual information. TLP uses a tabular encoder to generate query row embeddings, projects them into the LLM input space, and conditions them on external textual information for making predictions. We develop a synthetic alignment recipe for end-end training of TLP by pairing synthetic tables with textual descriptions and labeling rules. In an evaluation on 31 classification tasks, TLP cons

---

### [197] The Price of Local Stopping in Distributed Mean Estimation

**链接**: https://arxiv.org/abs/2612.08471
**作者**: Shrey Shah and Pashmina Cameron
**来源**: cs.LG math.ST stat.ML stat.TH
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM evaluations use repeated trials to compare checkpoints, check regressions, and measure reliability across tasks and slices. We study how feedback changes the sample cost of simultaneous fixed-width intervals for bounded means. Workers estimate fixed sets of means and, without feedback, stop using only local observations. For every such procedure valid over all bounded laws, we prove a pointwise sample lower bound determined by the entropy of the ownership partition. The bound holds with shared randomness, adaptive sampling, and unrestricted joint analysis of all records. On unknown narrow supports, this yields a logarithmic dependence on the number of equally sized workers. One exchange of pass/fail bits and their conjunction removes the ownership cost and attains the fully coordinated sample complexity. We characterize the dependence on marginal variance and on the fixed set of workers eligible for feedback. For mixed workloads, a pilot selects means for shared validation; confide

---

### [198] Learning Structurally Terminating Indexical Policies with LLMs

**链接**: https://arxiv.org/abs/2612.08894
**作者**: Dominik Drexler and Simon St{\aa}hlberg and Blai Bonet
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Classical planning solves one task at a time, whereas generalized planning seeks one policy for a class of problems. Indexical policies extend feature-based policies with registers that retain selected objects, or object pairs, and operating modes that encode multi-step control flow, but this expressiveness comes at the cost of more difficult learning tasks. We formalize a conservative qualitative abstraction of indexical-policy executions and develop a hybrid verifier that decides structural termination in this abstraction. Rather than constructing the full policy graph, the verifier eliminates rules that cannot recur indefinitely, decomposes the residual graph into strongly connected components, and analyzes each component using only its locally relevant features. This can yield exponentially smaller graphs when recurrent components depend on substantially fewer features. We integrate the verifier into a generator-adversary loop where an LLM proposes policies and symbolic counterexam

---

### [199] prompt2adapter: From a Task Description to a System 1.5 Adapter

**链接**: https://arxiv.org/abs/2612.08325
**作者**: Khoi-Nguyen Tran, Frederick Reiss, Marina Danilevsky
**来源**: cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present prompt2adapter, a system that turns a task's description and a handful of labeled examples into a LoRA and an activated LoRA on the model an LLM application already serves. Such tasks are usually done by prompting a small model, which decides well only after reasoning at hundreds of tokens (System 2), or by a general decision model, a second model to serve (System 1). An adapter is System 1.5, answering in a few tokens on the served model, and prompt2adapter supplies its training data without people labeling every row or trusting one teacher. Three open weight teachers write and label rows blind, the practitioner reviews the rows they split on or certifies the rest, and each adapter is scored against prompting and a decision model. The same pages run on a GPU server or entirely on an Apple silicon laptop, keeping a practitioner's data on their machine. On toxic comments, adapters from four examples with no review come within 1.5 to 2.5 points of the reasoning student at 2 ou

---

### [200] CRISP: Coarse-to-Fine Refinement with Informative Global Semantic Profiling for Topic Dilution

**链接**: https://arxiv.org/abs/2612.09736
**作者**: Yuanfeng Shang, Yishan Jiang, Jiaren Li, Xiaorui Wang, Yuxuan Yang, Chunjie Luo 等 (8 人)
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When large language models (LLMs) generate topic labels in standard pipelines, each label is produced in isolation from the rest of the document collection. We show that this lack of global context leads to Topic Dilution: labels that are semantically valid but systematically too broad to differentiate between clusters. We trace this failure to a dual deficiency: contextual isolation deprives the LLM of cross-cluster awareness, while unfiltered intra-cluster noise obscures each cluster's distinctive identity. We propose CRISP, a training-free coarse-to-fine framework that first constructs a discriminative profile of the entire document space and then uses this profile to steer fine-grained per-cluster label generation, supplying the cross-cluster awareness absent from standard pipelines. We further introduce Semantic Entropy ($H_{\mathrm{sem}}$), a metric that captures over-generalization where conventional co-occurrence measures fail. On standard benchmarks, CRISP reduces semantic ent

---

### [201] From Refined Skills to Better Agents: Rewarding Skill Adherence

**链接**: https://arxiv.org/abs/2612.08883
**作者**: Jianxin Huang, Fengyuan Lu, Weinong Wang, Haotian Xu, Jingyi Peng, Takashi Isobe 等 (7 人)
**来源**: cs.AI cs.CV cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skills provide agents with guidance on how to solve complex language and visual tasks. Yet supplying skills does not ensure that agents follow them, and task success alone cannot reveal how closely they follow these skills. We introduce Skill Adherence, a rubric-based measure of how closely agents follow the supplied skills, using an LLM to score agent trajectories against rubrics derived from those skills. To make skill adherence more beneficial for task completion and measure it more accurately, we refine skills and rubrics through a multi-agent process. We use Skill Adherence for agent evaluation to distinguish trajectories with the same outcome and assess the quality of skill guidance. We make improving skill adherence an explicit training target by adding the skill adherence score to the RL reward. Extensive agentic experiments show that our method achieves substantial improvements over standard GRPO (+9.4% for ALFWorld, +10.0% for EB-ALFRED), while improving sample efficiency thr

---

### [202] Token or Truth? Testing Whether Linear Probes Track Falsity or Affirmation

**链接**: https://arxiv.org/abs/2612.09097
**作者**: Ruta Binkyte, Ivaxi Sheth, Tanja B\"aumel, Simon Ostermann, Sahar Abdelnabi, Mario Fritz
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Linear probes are increasingly used to detect unsafe properties such as deception in large language models (LLMs). However, high predictive accuracy does not establish that a probe measures the intended property rather than a correlated alternative. We investigate this problem through a controlled reporting task in which an LLM is asked whether it has won a game. By varying the game outcome, we disentangle the model's preference for false answers from its preference for affirmative answers. Across four open-weight LLMs, probes generalize strongly to unseen prompt wordings, yet exhibit near-perfect correlation reversals in three models when the truth mapping changes. Training on both outcomes recovers falsity discrimination without additional training data for pre-response probes, although generalization across wording and answer vocabularies remains uneven. We observe similar failures in existing deception-probing methods, with none of the six fitted probes reliably distinguishing fals

---

### [203] A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization

**链接**: https://arxiv.org/abs/2612.08441
**作者**: Jiawei Sun, Ruijie Ye, Zhennan Pang, Yihao Song, Zijun Chen, Chaoyang Ouyang 等 (10 人)
**来源**: cs.AI cs.IR cs.LG cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As AI systems evolve into tool-using agents, open-ended optimization can proceed through repeated intervention and reliable evaluation. Yet many existing systems remain workflow-centric, with predefined stages and roles, and follow a single lineage or rely on hand-designed exploration mechanisms. We present NOVA, a self-evolving, agent-centric swarm of AI researchers for tasks with well-defined evaluation metrics. Agents coordinate through shared experimental state, observing one another as part of their evolving environment while maintaining distinct research preferences. Under a fixed budget, agent concurrency governs the breadth-depth trade-off, and budget-mediated selection determines which agents remain active. Role Evolution distills successful and failed trajectories into updated agent policies. The knowledge loop integrates external literature, business knowledge, and experimental evidence through on-demand research and an agent-facing LLM Wiki, while a Reflector maintains an e

---

### [204] Autoformalization as Knowledge Engineering: Towards Agents That Formalize Their World Models

**链接**: https://arxiv.org/abs/2612.08419
**作者**: Kostas Stathis
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Formalizing knowledge expressed in natural language is a key challenge of knowledge representation, and its bottleneck helped define knowledge engineering. Large language models reopen it as autoformalization: translating informal language into formal representations that machines can reason with. Mathematics came first, thanks to its checkers and libraries, but most domains lack both. We argue that autoformalization should be viewed not merely as a task of semantic parsing but as one of knowledge engineering, in which formal theories are constructed by making explicit the assumptions left implicit in the source text. Case studies in which LLM agents formalize strategic interactions, verify reasoning, and call symbolic solvers as tools show that syntax is increasingly reliable in constrained settings, while faithfulness---whether a formalization captures the intended meaning---remains the main open problem. We conclude with two proposals: NOVA, an agent that revises its formal world mo

---

### [205] Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026

**链接**: https://arxiv.org/abs/2612.11607
**作者**: Xavier Bellekens
**来源**: cs.CR cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The emergence of agentic offensive frameworks, i.e., open-source tools which hand the conduct of an intrusion to a large language model, was a remarkable development which, in the second half of 2026, moved from research prototypes to the routine tooling of cyber-criminals and state-linked actors alike. This shift generated a body of reporting which is extremely dispersed and is published by vendors, laboratories, agencies and scanning projects, each utilising its own vocabulary, fingerprints and counting rules. This paper analyses the rise of agentic offensive frameworks and highlights the range of events reported globally, from the first academic field observation of an attacking AI agent (October 2024) to the agency alerts of late November 2026. To this end, we propose a novel timeline of 51 reported events, where each event is categorised by framework and by the type of observation it relies upon. The analysis shows how, following what appeared to be a large gap between a framework

---

### [206] One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing

**链接**: https://arxiv.org/abs/2612.11470
**作者**: Jiahao Zhang, Yicheng Peng, Yilong Wang, Suhang Wang
**来源**: cs.LG cs.CL cs.CR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Users of third-party large language model APIs may have little direct evidence that the served model matches the advertised one. Black-box model equality tests offer a practical auditing mechanism, but existing methods can require many queries, long generations, or a costly query optimization stage. We study whether reliable auditing is possible with minimal resources and find a frustratingly simple yet effective equality-testing strategy that requests only one character per model response. Our method asks both the candidate and a trusted reference model to output one symbol from a fixed alphabet. Repeated responses yield empirical categorical distributions, which we compare using total variation (TV) distance and a paired permutation test. We evaluate our method using a cost-versus-statistical-power protocol, with same-model and different-model comparisons to assess Type I and Type II errors. Comprehensive empirical evaluation shows that our method achieves strong performance at subst

---

### [207] Syntheto: Optimizing the Utility of Differentially Private Synthetic Text with Pipeline Search

**链接**: https://arxiv.org/abs/2612.11466
**作者**: Anamika Lochab, Sheshera Mysore, Maks Cegielski-Johnson, Sydney Graham, Ruqi Zhang, Zinan Lin 等 (8 人)
**来源**: cs.CR cs.CL cs.LG stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Differentially private (DP) synthetic text enables data sharing and LLM development on private data while providing a formal privacy guarantee to data owners. A rich line of work has developed algorithms for DP computations and data synthesis, and practitioners carefully construct data synthesis pipelines to maximize the utility of synthesized data while satisfying a "privacy budget". Expectedly, no single synthesis method results in the best data for the diverse applications and domains practitioners target. The need for careful design and bespoke improvement of data synthesis pipelines limits the uptake of DP synthetic data that optimizes utility while ensuring privacy. We tackle this by introducing Syntheto, a framework that composes existing DP text-synthesis methods into data synthesis pipelines, calibrates every pipeline to the practitioner's privacy budget with tight end-to-end accounting, and privately searches for the pipeline best suited to the practitioner's corpus and utili

---

### [208] Chat-First Data Analytics

**链接**: https://arxiv.org/abs/2612.11415
**作者**: Ulrich Matter
**来源**: stat.CO cs.HC cs.SE econ.EM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Using natural language to drive data analysis is an old idea, but large language models (LLMs) have made it suddenly ubiquitous. A widely observed and concerning workflow has users upload a dataset to ChatGPT and ask for an analysis; the model generates and executes code on a remote virtual machine, producing results that are difficult to verify, difficult to reproduce, and incompatible with data-privacy requirements. This paper presents a different approach: chat-first data analytics. It rests on three principles: First, interpretation and computation are separate. Second, methods are pre-validated, not generated. Third, only metadata and aggregates are transmitted, never the dataset itself. The LLM interprets the user's intent and selects tools; pre-implemented, validated methods compute the results. prompt2analytics implements this approach as an econometrics and data analytics library in pure Rust, exposed through the Model Context Protocol (MCP) for integration with LLMs. The libr

---

### [209] FACT: High-throughput Constrained Decoding for Agent Function Call Serving via GPU Acceleration

**链接**: https://arxiv.org/abs/2612.09790
**作者**: Ziheng Qin, Jiuchen Shi, Zhiyuan Hu, Yuhui Li, and Jiannong Cao
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In modern LLM serving systems, strict mode for agent function calls relies on constrained decoding to guarantee schema-valid tool invocations. However, existing constrained decoding backends suffer from low throughput in practical serving systems. A major reason is that constraint enforcement is performed through CPU-centric symbolic execution or per-request grammar processing, which forces the GPU to wait after each decode step, creating a GPU bubble. This situation becomes more severe under large-batch multi-schema workloads, where different requests may follow different function-call schemas. We therefore present FACT, a Function-call Agent Constrained decoding system with Throughput-oriented GPU acceleration. FACT is based on the observation that practical function-call schemas are bounded and highly regular, so they can be represented as tokenizer-aware Deterministic Finite Automata (DFAs) and enforced through parallel GPU table lookups. FACT combines a Compact Schema Builder, whi

---

### [210] QuadLoom: Agentic Edge-Flow Planning and Construction for Quad Mesh Retopology

**链接**: https://arxiv.org/abs/2612.09587
**作者**: Yuming Zhao, Junhui Hou
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retopology, which rebuilds a dense surface as a clean quad mesh whose edge loops follow its shape and deformation, is an essential but still largely manual step in 3D content creation. Traditional field-aligned remeshing methods align quads with curvature and sharp features, but they overlook how the surface will deform. Recent learning-based methods generate artist-like meshes directly, yet they are limited by the scarcity of quad data and resort to synthetic quad meshes, which lack high-level semantic information such as closed edge loops. To address these limitations, we introduce QuadLoom, to our knowledge the first agent for retopology, which exploits the artistic knowledge of large language models (LLMs) to build artist-style quad meshes without any training. Since LLMs are still insensitive to scale, an image model first sketches the intended edge flow over renders of the input, which is converted into an ordered plan of modeling operations. Following the plan, an LLM agent buil

---

### [211] One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly

**链接**: https://arxiv.org/abs/2612.09851
**作者**: Nilay Tiwari
**来源**: q-fin.TR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning is widely used in quantitative finance, from execution and market making to hedging and LLM agents. Group Relative Policy Optimization (GRPO) standardizes rewards within each training instance before every update. We show that this default quietly changes what a trading desk optimizes. An execution desk cares about total, dollar-weighted cost, so large and risky orders should dominate training. GRPO's update is invariant to each order's cost scale: every order gets one vote, resembling inverse-volatility (naive risk-parity) weighting. We make this precise in the Almgren-Chriss model of optimal execution, where the expected cost, gradient, variance, and optimal schedule are available in closed form. In a noise-free benchmark where one schedule model serves every order, the exact GRPO limit costs the desk 5.0% more than its optimum, and trained GRPO raises total risk-adjusted execution cost by 12.7% (95% CI 4.6-19.6%) relative to an unbiased estimator (RLOO). The l

---

### [212] Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models

**链接**: https://arxiv.org/abs/2612.11370
**作者**: Yusuf Hussein and Kobe Sauwens and Tim Van hamme and Lieven Desmet
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Model providers expose large language models (LLMs) as black boxes, through APIs that return little more than the model's output. This makes attacks such as jailbreaking, prompt injection, and model distillation more difficult and expensive. We show that decision models (DMs) that share a backbone with a provider's LLM are effective surrogates for these attacks. A DM responds to natural language questions by deciding between a user-defined set of options and providing a confidence score alongside its decision at a lower cost per query than LLMs. We present a newly emerging attack vector in which a black-box attacker is able to use a DM that shares a backbone with a target LLM as a surrogate model for attacking the target. Our results show that by integrating a decision model into existing attack methods, an attacker is able to significantly reduce the number of queries to the target LLM and the overall cost of finding successful attacks across jailbreaking, prompt injection, and model 

---

### [213] End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions

**链接**: https://arxiv.org/abs/2612.10434
**作者**: Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu, Pratyoy Das, Hangyeol Jung, Kapil Agrawal 等 (10 人)
**来源**: cs.DC cs.LG cs.MA cs.NI cs.RO
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. We analyze their trade-offs across computational placement, informat

---

### [214] Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages

**链接**: https://arxiv.org/abs/2612.10041
**作者**: Krzysztof Ociepa, {\L}ukasz Flis, Krzysztof Wr\'obel, Adrian Gwo\'zdziej, Karol Jezierski, Igor Ciuciura
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-upscaled 11B architecture and a multilingual continual pre-training stage shared with v3.1. We describe the training pipeline and evaluate base, supervised fine-tuned, and final instruction-tuned checkpoints across a diverse suite of benchmarks. On a multilingual competency-map benchmark comprising 1,800 tasks, v3.2 improves the overall judge-based score from 7.35 to 8.43, outperforming v3.1 in 13 of 14 competency groups, with the largest gains in tool use (+2.69 points) and agentic capabilities (+2.63 points). The model achieves the highest reported scores within the Bielik series on the Open PL LLM Leaderboard (68.39 for Instruct and 68.47 for SFT), the Polish Medical Leaderboard (52.18%), INCLUDE, and Belebele,

---

### [215] Matching the Never-Taught Level Is Not Forgetting: Retain-Only Fine-Tuning Exposes Calibrated Unlearning

**链接**: https://arxiv.org/abs/2612.09572
**作者**: Arsalan Kaleem
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A common reference for LLM unlearning is a model that never saw the forgotten facts. We tried to build a post-hoc method that matches such a model fact by fact: on the forgotten answer's probability, relearning speed, probe readouts, recovery under unrelated fine-tuning and logit-lens extraction. Across seven rounds on synthetic biographical facts in GPT-2 Small, SmolLM2-360M and Qwen3-0.6B-Base, each with criteria and a stop rule fixed in advance, no method passed. The failures teach four things. (i) Existing objectives miss the never-taught answer level in both directions, depending on the model, and never-taught models retrained with different seeds differ by up to 2.1 nats. (ii) The level can be set without an oracle: averaging the original model's answer log-probability over invented names lands inside the oracle-seed spread on all three models, and a single-logit objective with a squared log-probability term reaches it. (iii) Matching the level is not matching the model. On SmolL

---

### [216] Scenarios as Modelling Unit for Grammar-Constrained Model Generation with Large Language Models

**链接**: https://arxiv.org/abs/2612.09756
**作者**: Milliam Maxime Zekeng Ndadji, Franck Bruno Tonle Noumbo
**来源**: cs.SE cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly used to turn textual descriptions into models (process models, domain models, state machines), but the models they write are often malformed or unfaithful to their description, and the existing remedies (constrained decoding, validation and repair) still leave the expert with an abstract model to review. We propose SGMS (Scenario-Grounded Model Synthesis), a method in which the LLM never writes the abstract model: it writes concrete scenarios under a grammar specialised to the vocabulary of the system, a deterministic synthesiser abstracts them into the model, and diagnostics illustrated by concrete witnesses drive the repair of the scenarios. We state what a modelling language must provide to accommodate the method and the properties expected from its synthesiser, and instantiate it on LSAWfP process models, UML class diagrams and finite state machines. On four benchmarks (97 descriptions, 9,470 runs with two OpenAI models), SGMS always yi

---

### [217] BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects

**链接**: https://arxiv.org/abs/2612.08389
**作者**: Yusu Fang, Zhenyu Wei, Jingze Zhang, Jingya Wang, Baoxiong Jia, Siyuan Huang
**来源**: cs.RO cs.CV
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Teaching humanoid robots to interact with objects is bottlenecked by data, and motion capture of human-object interaction is the most scalable source of it. Yet each demonstration records one person with one object, whereas a robot has different proportions and meets objects that differ in shape, size and parts. Existing retargeting methods transfer the demonstration's geometry - the person's poses or the locations of contacts - and on a new body or object this geometry no longer accomplishes the interaction. We propose function-aware retargeting, which transfers what each contact is for rather than where it is. It represents an interaction as a contact program, in which a large language model and physical analysis give every contact a function and an importance. The function decides where a contact goes on the new object, and the importance decides which contacts give way; a contact-first whole-body optimization then realizes the contacts, verifies their function, and completes the mi

---

### [218] Style, Not Capability: Question-Type Invariance Reveals What Distillation Transfers

**链接**: https://arxiv.org/abs/2612.10488
**作者**: Jiawei Xin, Minjie Chen
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Domain-specific distillation often regenerates a teacher's answers with a stronger model, reporting the resulting score gains as capability gains. We show that this interpretation can be misleading. Using a full-data 2x2x2 provenance ablation (SFT background x chain-of-thought source x final-answer source; 8 cells, 7,999 training rows each) on Qwen3.5-9B, with 64,000 generations scored by four LLM judges, two of which produced the training corpora (249,200 valid judgments), we find that the gain is driven primarily by output format rather than reasoning capability. Regenerated answers contain markdown in 97.0% of training rows versus 0.0% for original answers; students inherit this deterministically (95.9-98.1% vs. 0.0% in thinking mode). A classifier recovers the answer source with AUC 1.000 after removing length and 0.999 on a length-matched subsample, so the fingerprint is format, not verbosity. Crucially, the effect is invariant to question type: it is as large on factoid questions

---

### [219] BitAcc: An End-to-End High-Performance Processing-Near-Memory BitNet Decoding Accelerator

**链接**: https://arxiv.org/abs/2612.09494
**作者**: Zhihao Zhou, Shengzhe Lyu, Haocong Luo, Zhiheng Yue, Onur Mutlu
**来源**: cs.AR cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ternary large language models (LLMs), such as BitNet b1.58, constrain all linear-projection weights to {-1, 0, +1}, which makes them attractive for inference on the user's own machine at batch size one. Unfortunately, decoding a ternary LLM is limited by data movement: each token transfers all projection weights and a growing key-value (KV) cache from DRAM to the processor and uses each weight only once. Prior ternary inference engines make the arithmetic cheap but do not reduce this data movement, and prior processing-in-memory architectures target non-ternary LLMs with multiply-accumulate units. We propose BitAcc, a hierarchical processing-near-memory architecture on a DDR5 memory module. BitAcc leverages the key observation that a ternary projection splits into an activation-dependent part that is small and identical for all DRAM banks, and a weight-dependent part that is large and needs no multiplier. BitAcc executes the weight-dependent part and attention in bank-level processing 

---

### [220] Human or AI? Partner identity and social-relational differences in collaboration

**链接**: https://arxiv.org/abs/2612.08725
**作者**: Jianan Zhou, Ranya Aloufi, Rongxuan Li, David Boyle, Talya Porat, Nejra van Zalk
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This study investigated human collaboration with an LLM-powered chatbot, presented either as a transparently disclosed AI partner or as a purported human partner, in the NASA Moon Survival Task. A one-way between-subjects design (N = 241) was employed to examine whether participants' responses were influenced by partner identity (AI vs. human). Specifically, the collaboration process, objective task performance, subjective collaboration experience, and perceptions of the partner were evaluated. Results showed that partner identity influenced how collaboration was socially conducted more than whether it functioned effectively or was experienced positively. While task-relevant collaborative behaviours did not differ significantly, participants in the AI condition engaged less in relational maintenance than those in the human condition. No significant differences emerged in task performance improvement or subjective collaboration experience, both with substantial Bayesian support for the 

---

### [221] Best-of-N Selection with Discrete Judges: Exact Analysis and Rubric Design

**链接**: https://arxiv.org/abs/2612.10757
**作者**: Samir Abdaljalil, Erchin Serpedin, Hasan Kurban
**来源**: stat.ML cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time selection generates multiple candidates and uses a judge to choose the highest-scoring response. Existing analyses largely assume continuous scores, although deployed judges often produce discrete ratings that create ties and limit selection. We derive an exact expression for expected selection quality under discrete scoring and show that performance approaches a ceiling determined by the quality of top-scoring candidates, with convergence controlled by top-score frequency. The candidate pool required to approach this ceiling scales approximately with the inverse top-score frequency, and additional rubric levels matter primarily when the highest score is difficult to reach. These results make rubric design part of the test-time scaling problem. In controlled experiments, adjusting the top-score threshold improves selected quality by $0.93$ standard deviations without additional judge calls. Experiments with real LLM judges further show that rubric strictness changes how selec

---

### [222] Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths

**链接**: https://arxiv.org/abs/2612.11172
**作者**: Hen Davidov, Bat-Sheva Einbinder, Yarin Gal, Yaniv Romano, Yee Whye Teh, Patrick Rebeschini
**来源**: cs.LG cs.CL stat.ML
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses. Raising this rate requires changing the responses that would fail. Changing a response that would succeed is, in contrast, an unnecessary intervention: it cannot raise the success rate, and it risks properties that the criterion does not measure. We formalize this tradeoff as raising the success probability while controlling the rate of unnecessary interventions, and derive Q-Filtered Decoding (QFD) from this formulation. At each step, QFD removes the candidate tokens whose probability of leading to a successful generation falls below a threshold. With these probabilities known exactly, QFD's threshold determines a lower bound on the probability that it leaves a successful generation of the base model unchanged

---

### [223] When to Trust Your AI Co-Scientist? Learning Prior Reliability in Closed-Loop Bayesian Optimization

**链接**: https://arxiv.org/abs/2612.08735
**作者**: Sukwon Yun, Xiaojian Chen, Su-In Lee
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI "co-scientists" can accelerate scientific discovery by proposing experimental candidates using knowledge distilled from scientific literature and other pretraining data. However, their guidance can be unreliable on under-studied targets, and the extent to which a model has relevant knowledge of a given target is generally unknown in advance. To address this, we propose HARIBO, a simple and interpretable framework that learns the reliability of an AI co-scientist's prior from experimental observations. Specifically, HARIBO adds the prior as a single feature in a Bayesian optimization (BO) surrogate and learns its coefficient through ridge regression with a closed-form solution. This coefficient provides a direct, interpretable measure of the prior's contribution beyond the candidate features, allowing the surrogate to exploit, ignore, or invert its guidance. Across gene perturbation, protein variant effects, and antibody developability, with priors from LLM agents and domain-specific

---

### [224] Beyond Task-Based Data for Low-Resource Languages: Language Adaptation of LLMs for Maltese

**链接**: https://arxiv.org/abs/2612.09926
**作者**: Kurt Micallef, Gabriel Hili, Claudia Borg, Albert Gatt
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While Large Language Models (LLMs) have made steady progress, many languages still lack adequate support. Language adaptation is a common strategy for further training models on language-specific data to improve performance. However, for low-resource languages, this endeavour can be challenging due to limited data and compute. In this paper, we study LLM language adaptation for Maltese. We explore different language adaptation strategies using pre-training and instruction-tuning data on different base models. As part of this work, we curate Korpus Malti v4.3, the largest Maltese-specific corpus, approaching 1 billion tokens. We also create two instruction-tuning datasets: one based on publicly available Maltese labelled datasets from MELABench and one on open-ended English instruction-answer pairs from Alpaca that we machine-translate. Our task-based evaluation shows that continued training on specific datasets yields substantial improvements relative to the base models. A complementar

---

### [225] Learning from Team Preferences without Seeing Teammates: Marginal DPOforLLMTeams

**链接**: https://arxiv.org/abs/2612.08988
**作者**: Zeyu Liang, Hongliang Liang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Offline preference tuning for teams of LLM agents often ranks complete team outputs by a joint reward and applies DPO to the factorized joint likelihood. We study how this construction matches the information available to teammate-blind agents, which condition on the shared prompt but not on teammates' concurrent outputs. Observed tuple comparisons constrain sums of per-agent scores and, under the sparse finite designs used in practice, can leave within-agent rankings underdetermined. This motivates a reference-distribution marginal advantage: the expected team reward of one candidate with teammates averaged out. We treat joint, counterfactual, and marginal pair constructions as estimators of this target. In an estimator analysis, teammate-averaged labels rank candidates more accurately than joint-tuple labels (0.920 vs. 0.722), consistent with reduced teammate-sampling variance. On two-agent collaborative summarization, marginal per-agent DPO beats joint DPO on the original two splits

---

### [226] WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling

**链接**: https://arxiv.org/abs/2612.11702
**作者**: Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are limited in scale and cover a narrow range of proxy fidelities and modalities, with short trajectories that lack sufficient loop closures for learning long-term consistency. To address these limitations, we introduce WorldRender, a comprehensive dataset for proxy-conditioned world modeling. It pairs RGB videos with colored and white-box proxies at three levels of detail, covering diverse local revisits and long traversals in both first- and third-person views. Each sequence also includes aligned ground-truth depth, normals, optical flow, and material buffers. To improve long-h

---

### [227] The Devil Is in the Digits: Verifying Vietnamese Financial Claims with ViFinFactCheck

**链接**: https://arxiv.org/abs/2612.09879
**作者**: Tung Minh Tran, Tin Van Huynh, Kiet Van Nguyen, and Ngan Luu-Thuy Nguyen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> False claims about interest rates, growth figures, or listed companies can cause real economic harm, yet evidence-based verification of Vietnamese financial claims remains largely unstudied. We introduce ViFinFactCheck, a benchmark of 10,034 claim-evidence pairs labeled Supported, Refuted, or NEI, with evidence from Vietnamese financial news and official statistical and monetary publications. Claims are produced by label-controlled LLM generation, re-labeled blind by a second LLM, and adjudicated by a human; two blind annotators of 200 test pairs agree at 89.0% (Cohen's kappa = 0.84). We benchmark nine fine-tuned encoders over three seeds, five prompted LLMs, a reasoning LLM, and an open-corpus retrieval-augmented pipeline. With gold evidence, the test split is close to saturated: the strongest encoders reach 92.7-93.6% accuracy, prompted LLMs 92.9-95.2%, and reasoning does not help. A claim-only model reaches 77%, and on the 219 items it misclassifies, encoders drop to 67-81% while th

---

### [228] LoopMax: Aggressive Speculative Decoding for Looped Transformers

**链接**: https://arxiv.org/abs/2612.11533
**作者**: Haiquan Lu, Zigeng Chen, Xinchao Wang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding can mitigate this bottleneck by using a fast draft model whose outputs are verified in parallel by the target LLM, but mismatches between draft predictions and the full-depth target can shorten the accepted prefix and limit speedups. In this paper, we introduce LoopMax, a new speculative decoding framework designed specifically for looped Transformers. Our core idea is to reuse the target model's pretrained weights and final-loop prefix KV cache to draft multiple tokens in parallel at shallow depth. We also introduce speculative verification across recurrent depths in looped transformers, which allows the drafter to propose several blocks for a single full-depth verification pass and substa

---

### [229] EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories

**链接**: https://arxiv.org/abs/2612.10971
**作者**: Wenbin Che, Hongce Zhang
**来源**: cs.AI cs.AR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Assertion-based verification (ABV) is widely used to verify the intended behavior of hardware designs. However, writing high-quality SystemVerilog Assertions (SVAs) remains labor-intensive and requires expertise in RTL semantics, temporal reasoning, and formal verification. Existing LLM-based methods typically rely on one-shot generation or local repair, often producing assertions that are syntactically valid and formally provable but remain vacuous, exhibit weak connections to the design, or contribute little to coverage improvement. We present EvoSVA, a skill-learning multi-agent framework for evolutionary SVA generation. EvoSVA decomposes RTL specifications into verification obligations, generates diverse candidate assertion sets, evaluates them using syntax checking, formal verification, and coverage feedback, and promotes the most effective candidate across evolutionary rounds. It further distills promoted, failed, and non-promoted trajectories into reusable skills that guide subs

---

### [230] SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow

**链接**: https://arxiv.org/abs/2612.09384
**作者**: Hongcheng Gao, Yipeng Wei, Hongda Li, Xinyi Zhou, Jianwei Wen, Yi Li 等 (10 人)
**来源**: cs.CL cs.AR cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are adept at generating general-purpose code but struggle in semiconductor engineering, where programs must follow the interfaces and conventions of specific industrial software, and such code is scarce in general training data. We present SiliconCoder, a 27B code LLM for semiconductor engineering that improves domain coding ability through a knowledge-tree-driven data flywheel and two-stage training. The flywheel maps industrial workflow stages to software packages and organizes each package's functions into a knowledge tree. Model performance on held-out tree-anchored tasks identifies evolving knowledge and capability gaps, guiding multiple rounds of targeted data collection and synthesis of automatically verifiable coding tasks with ground-truth answers. We first distill verified teacher responses, then train on the model's own verified responses once distillation gains plateau. When all samples for a task fail verification, its ground-truth answer guide

---

### [231] WorldBind: Explicit Correspondence Makes 4D Composition Easy

**链接**: https://arxiv.org/abs/2612.11686
**作者**: Jiahan Zhang, Shaoteng Liu, Tianyu Wang, Chongjian Ge, Soo Ye Kim, Yijun Li 等 (10 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a pretrained video model renders reference appearance well but often struggles to match each region of a guidance video to the correct reference. Building on this observation, we introduce WorldBind, a single model for 4D composition that makes this correspondence explicit. Paired RGB and XYZ inputs make this correspondence explicit: RGB provides appearance, while shared world coordinates encoded as colors link guidance videos to reference images. We train the model on monocular videos alone with cross-time reprojection, which renders each guidance frame from content observed at other frames. This removes the copying shortcut and needs no authored controls or paired editing data. At inference, an LLM agent helps users author the 4D scene in Blender. One model performs six tasks, surpasses sp

---

### [232] Building a Contract-Guided Agent for Big Data at ByteDance: Evidence, Plans, and Verified Outcomes

**链接**: https://arxiv.org/abs/2612.10222
**作者**: Bin Liu, Yilei Wang, Yifeng Lu, Yingchao Li, Xiaoyu Li, Yuanpu Ding 等 (7 人)
**来源**: cs.DB cs.AI cs.SE
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Big-data agents must distinguish a plausible diagnosis from a supported cause, and a successful tool call from a completed task. We present a domain-specialized agent deployed at ByteDance that makes these distinctions through evidence, plan, and outcome contracts instantiated from versioned domain knowledge. To ground these checks, engine-aware adapters retain bounded observations and access to their sources. Condition-linked feedback routes missing evidence to acquisition and defective claims or plans to bounded revision. Scoped human decisions authorize effects or adjudicate policy-eligible unresolved checks, while outcome predicates alone determine closure. Within the same lifecycle, the agent expresses plans generated by a large language model in Pacta, a domain-specific language whose compiler deterministically lowers them to SQL under typed schemas and trusted metric, dimension, and grain declarations. Bounded catalog views constrain generation, while compiler-side dependency cl

---

### [233] QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance

**链接**: https://arxiv.org/abs/2612.08834
**作者**: Deying Song, Xueying Ding
**来源**: cs.LG cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Empirical claims in data-intensive science frequently weaken under replication, carrying asymmetric costs when false positives misdirect downstream decisions, yet large language model agents prioritize task completion over evidentiary reliability. On time-indexed data, underspecified methods, temporal leakage, omitted domain frictions, and mismatched dataset scopes let error-free scripts yield invalid verdicts. The challenge is particularly exemplified in quantitative finance. In this work, we build QuantCrew, a three-role agentic system with role-specific skills, inter-agent gates, and finance-specific safeguards for auditable paper-to-code replication of published quantitative-finance studies. On QPaperBench, our five-study benchmark spanning online portfolio selection, factor asset pricing, and stock-movement prediction with alternative data, QuantCrew reconstructs primary results, surfaces empirical failures, and withholds unsupported verdicts whenever sample dates, protocols, or d

---

### [234] BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation

**链接**: https://arxiv.org/abs/2612.08466
**作者**: Yuyang Luo and Kai Shu
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Skill-policy co-evolving LLM agents improve performance by jointly optimizing policies and distilling reusable skills from interaction experience, yet this coupled learning loop introduces an underexplored backdoor surface. We investigate whether an adversary mediating only the environment observation--action interface, without access to task goals, rewards, or internal learning components, can implant a malicious backdoor. We propose BadCoEvo, which couples two interface-level mechanisms. Under a trigger during training, conditional observability shaping delays transitions and masks observations for non-target actions while sandboxing the target action and restoring full observations, creating a natural return contrast under unmodified rewards. Meanwhile, progressive clue unfolding reveals staged cues during the delay window to guide target-action discovery in an open-ended language space and supply coherent context for skill reflection. Evaluations on ALFWorld and WebShop across Skil

---

### [235] Towards Multidimensional Span-Level Summarization Evaluation

**链接**: https://arxiv.org/abs/2612.10210
**作者**: Boxuan Lyu, Soichiro Murakami, Hidetaka Kamigaito, and Peinan Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automatic summarization metrics typically return a single holistic score, which reveals little about where errors occur, what type they are, and how severe they are. We introduce AutoSumMQM, an LLM-based metric that adapts the Multidimensional Quality Metrics (MQM) framework to summarization: given a source document and a summary, it identifies error spans and assigns each of them attributes such as type and severity. These annotations are then aggregated into faithfulness and overall quality scores. We further apply Minimum Bayes Risk (MBR) decoding to AutoSumMQM at inference time and propose MBR distillation, a fully unsupervised training method based on it. To meta-evaluate span-level outputs, we propose Span Error-Mass Agreement (SEMA), which measures agreement between predicted and human error annotations in span location, type, subtype, and severity. Across four benchmarks and two open-weight LLMs, AutoSumMQM is competitive with state-of-the-art metrics on faithfulness and overal

---

### [236] Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool

**链接**: https://arxiv.org/abs/2612.09750
**作者**: Kuanyan Zhu, Jingbiao Mei, Bill Byrne
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A personal AI assistant must answer questions whose evidence lies scattered across years of its user's photographs, videos, and emails. On ATM-Bench, the first benchmark for this setting, state-of-the-art memory systems obtain answer-quality scores (QS) below 20, as assessed by the benchmark's LLM judge, on such multi-evidence questions. We show the bottleneck is not retrieval alone. Our hybrid, query-adaptive retriever sets a new state of the art on both benchmark splits. LLM agents that replace it fail at search itself. Even oracle retrieval leaves most multi-evidence questions unanswered, indicating that answer generation falls short as well. We therefore equip rather than replace. REMMI is an agent that organises relevant memory into events at question time, calling the optimised retriever as a tool alongside its own search. REMMI raises multi-evidence QS from 32.8 to 49.8 with a strong agent model (Hard split, n=31; three runs per configuration), while reducing tokens per QS point

---

### [237] MetaWriter: Turning Survey Generation from an Opaque Pipeline into a Governable Process

**链接**: https://arxiv.org/abs/2612.10703
**作者**: Yue Xu, Chenghang Li, Yiming Zhang, Zhanpeng Jin, Chengzhang Yu, Yanyan Chen
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The growing volume of academic literature has increased the need for automated survey generation, particularly in rapidly changing fields. Current systems focus on the one-shot quality of the output, and they treat generation as an opaque process. They pay little attention to how the model fails during writing. We take the opposite view. Recognizing and attributing failure is a source of quality and a more inspectable way to write. Apart from the backbone's inherent randomness, the errors in long-form writing are complex but structured. We therefore divide the writing into fine-grained steps and record them as a graph. On this graph we build an automatic attribution mechanism that handles these error patterns without an LLM-as-a-Judge. The system then maintains an explicit, inspectable account of its own writing state. It also reports its previously opaque writing process, so that humans can review it in a targeted way. Our experiments show that greater attention to failure modes impro

---

### [238] A Temporal Concept Bottleneck Model for Interpretable Early Warning of Sepsis

**链接**: https://arxiv.org/abs/2612.08008
**作者**: Hassan Farooq
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most sepsis early-warning models on the PhysioNet/CinC 2019 benchmark are black boxes, and the ones that carry an explanation use post-hoc methods (SHAP, attention) on an already-trained model, which cannot be audited or corrected at the level of clinical concepts. We propose a temporal concept bottleneck model: a causal GRU concept encoder updates an estimate of each clinical concept hour-by-hour, and a task head predicts sepsis from the concept vector alone, so every prediction is a function of named concepts and supports concept-level intervention. The concepts are the standard SIRS/qSOFA/SOFA sub-scores and shock index, computed from closed-form clinical formulas, so the encoder is trained by self-supervision with no manual labels and no LLM. On the full dataset (40,336 ICU stays, 1.55M patient-hours), scored with the official utility metric over 10 seeds with paired significance testing, the model reaches a mean utility of 0.292, against 0.201 for a static concept-only baseline an

---

### [239] Nostrano: Native Italian Retrieval Data and a Compact Reranker Trained on It

**链接**: https://arxiv.org/abs/2612.08384
**作者**: Enrico Nello
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most Italian training data for neural retrieval is machine-translated from English, and almost none of it covers legislation. We present Nostrano, an openly licensed Italian retrieval dataset generated by a local LLM from 33,617 passages of native Italian text (Wikipedia and national legislation from Normattiva). It has four subsets: 59,815 retrieval queries and 12,371 reasoning queries, each with ten hard negatives scored by an 8B cross-encoder teacher; 7,571 three-turn conversations with full rewrites; and 9,996 queries with graded relevance judgments over ten candidates. The whole pipeline ran on one consumer GPU in roughly 135 GPU-hours. The test split was reviewed in full by an LLM of a different model family, with a human check of its objections; estimated error rates are 2% for retrieval, 12% for reasoning and 27% for conversations, and we publish them. In controlled comparisons with the same model, recipe and number of queries, Nostrano beats the strongest existing Italian trai

---

### [240] LibEnc: A Liberty-Native Inductive Encoder for AI-EDA Pipelines

**链接**: https://arxiv.org/abs/2612.10689
**作者**: Jeongyeol Lee, Tae-Min Park, Sung-Hyuk Cho, Je-Woo Jang, Junyong Oh, Joon-Sung Yang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Standard-cell information is increasingly used by AI-EDA frameworks, yet existing cell representations are tied to the task or the flow that produces them. As libraries evolve through Design-Technology Co-Optimization, updating a flow-supervised or transductive representation requires repeated design-flow execution or another round of training. We present LibEnc, a self-supervised inductive encoder for combinational cells that follows Liberty's structure: the lookup tables of each pin are aggregated into a pin-level vector, and pin vectors are fused with the cell's function and static scalars into a fixed-size embedding. Once pretrained, the encoder remains frozen and embeds unseen cells and libraries through inference alone. On a 28nm library, lightweight probes recover area, leakage, and delay more accurately from its frozen embeddings than from those of LLM baselines and the prior Liberty encoder, and the same encoder transfers without retraining to unseen 14nm and 7nm libraries whi

---

### [241] Structured Intervention Modeling and Reinforcement Alignment for Cognitive Behavioral Therapy Counseling

**链接**: https://arxiv.org/abs/2612.10964
**作者**: Wenjie Zheng, Qiming Xie, Jianfei Yu, Rui Xia
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Amid persistent shortages in mental health services, large language models (LLMs) have emerged as promising tools for psychological counseling support. However, achieving principled, framework-aligned counseling remains challenging: existing LLM-synthesized datasets lack situational fidelity and professional intervention annotations, while standard prompting or supervised fine-tuning alone struggles to internalize structured therapeutic decision-making. To address this gap, we construct CBTDialog, a counseling dialogue dataset focused on Cognitive Behavioral Therapy (CBT), curated from recorded human-to-human counseling sessions and clinical teaching demonstrations and containing 81,486 utterances across counselor-client dialogues. Grounded in an authoritative CBT assessment tool and textbook, we provide a structured intervention annotation schema comprising two complementary dimensions: CBT skills capturing intervention goals and dialogue strategies describing how these goals are purs

---

### [242] PLD-Prune: Training-Free Visual Token Reduction via Pseudo-Label-Guided Logit Decomposition

**链接**: https://arxiv.org/abs/2612.10826
**作者**: Shuai Lyu, Guoxin Zhang, Ruiling Gao, Sihao He, Ping Zong, Zhonghong Ou 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision-language models (VLMs) typically encode images into hundreds or thousands of visual tokens, whose substantial redundancy incurs considerable computation and memory overhead during LLM inference. Existing training-free token pruning methods mainly rely on saliency, vision-text similarity, or attention weights. However, these signals may not reliably identify visual evidence aligned with the model's answer prediction. We propose PLD-Prune, a training-free visual token pruning method that selects compact yet informative visual evidence for efficient VLM inference. We first construct a compact candidate set through Salient Region Anchoring and Diverse Evidence Complementation, which reduces spatial collapse and semantic redundancy among the retained tokens. We then introduce Pseudo-label Logit Decomposition (PLD) to measure the positive direct logit support routed through each visual-token position toward an intermediate pseudo-label, enabling answer-aware selection without an extra

---

### [243] SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs

**链接**: https://arxiv.org/abs/2612.10637
**作者**: Donghun Kang, Che Hyun Lee, Sangkwon Park, Youngho Cho, Jiheum Yeom, Junho Kim 等 (8 人)
**来源**: cs.SD cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most general-purpose Audio Large Language Models (Audio LLMs) accept only single-channel audio and therefore cannot use inter-channel spatial cues. Existing approaches to spatial audio understanding internalize these cues by feeding dense features extracted from multichannel First-Order Ambisonics (FOA) recordings into the model, at a potential cost to general audio understanding. Spatial measurement can instead be externalized: signal-processing estimators compute quantities such as sound direction directly from FOA recordings and provide their outputs to an unchanged Audio LLM. To reliably measure the queried target, however, such an estimator must operate on a target-informative window in which the queried sound is clear and overlap is limited. We introduce SONATINE, a tool-integrated reasoning framework in which spatial estimators act as tools and the Audio LLM, which receives only the question and the mono channel, specifies a time window as an argument to each tool call. To teach

---

### [244] Sentinel: Vetting Agent Skills at the NLIP Tool Boundary

**链接**: https://arxiv.org/abs/2612.09027
**作者**: Uday Bhardwaj, Sagar Samtani
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI agents are increasingly used to automate software engineering and other high-impact tasks. However, these agents often rely on third-party agent skills (i.e., folders of instructions and scripts) that can harbor malicious code and instructions. Marketplaces use skill scanners to identify malicious skills when they are uploaded. However, vetting a skill becomes challenging due to changes after the scan and a lack of scanning for the copy that an agent loads. In this study, we designed Sentinel, a security extension for the Natural Language Interaction Protocol (NLIP), to automatically check the exact version of a skill with published rule-based and LLM-based scanners at the moment an agent loads it and return an allow, review, or block verdict. We systematically evaluated Sentinel with two rule-based scanners on 3,214 malicious skills (verified at run time) and 3,914 benign skills from MalSkillBench, and with two LLM-based scanners on a 1,300-skill sample. The rule-based scanners det

---

### [245] Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds

**链接**: https://arxiv.org/abs/2612.11222
**作者**: Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim 等 (9 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks but not how its traffic moves. We present Seoul Drive Model, a programmable driving world model that grounds both the streets and the traffic of Seoul by coupling a city-scale traffic simulation with video generation. In a simulation built on lane-level road maps, signal data, and traffic measurements, an LLM server agent turns each natural-language what-if request into an executable program and corrects it based on the simulated outcome, while client agents drive the surrounding vehicles and react only to what they observe. A video generator conditioned on the simulated state and street-view images renders this world from any vehicle, starting at any moment, and the Consensus Cache stores ve

---

### [246] Keeping Safety Monitors When the Model Changes

**链接**: https://arxiv.org/abs/2612.11554
**作者**: Antonio-Gabriel Chac\'on Menke, Marcos Galv\'an-L\'opez
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying, which makes them a practical runtime defence for deployed models. A team that relies on these usually scans for multiple behaviours, and each detector works only on the model it was trained on. When the team moves to a different model, for example a new release or a larger size, it has to train every detector again. This means extracting the new model's activations on every labelled set, and sometimes those texts are private or no longer available. We test whether translating the detectors is a viable alternative. A ridge regression between the two models' activations, fit on a few hundred ordinary user chats with no labels, can turn each old detector into one for the new model. Across eight models of five families and seven behav

---

### [247] How Do Developers Refactor Agents? Types, Technical Debt, and Effects in LangGraph Systems

**链接**: https://arxiv.org/abs/2612.08565
**作者**: Emna Ksontini, Tyler Gregory, Amine Barrak
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based agents are rapidly moving into production. Their behavior is governed by an orchestration layer that defines the tools a model can invoke, the state carried between steps, and the conditions under which execution stops. This layer is written and maintained by developers and, like any code, accumulates technical debt. Yet existing refactoring catalogs do not apply to it: its structural primitives have no counterpart in traditional code, and the stochastic output of an agent challenges the notion of behavior preservation. This paper presents the first empirical study of refactoring in LLM-based agent systems. From 36,293 candidate changes in 14,585 LangGraph repositories, we manually validate a stratified sample of 800 candidates and confirm 237 refactoring changes comprising 273 refactoring instances. From this corpus, we derive a catalog of 18 agent-specific refactoring types, organized into five architectural dimensions and associated with five categories of technical debt. 

---

### [248] MAGFIND-CXR: A Multi-Task VLM for Multi-View Grounding of Findings and Anatomy in Chest X-rays

**链接**: https://arxiv.org/abs/2612.10040
**作者**: Pablo Messina, Andr\'es Villa, Karen Sanchez, Juan Le\'on Alc\'azar, Carlos Hinojosa, Cecilia Besa 等 (9 人)
**来源**: cs.CV cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A chest X-ray report can be fluent and still unverifiable: current vision-language models state findings without pointing to the image evidence behind them, and the grounding data that could teach them is scarce, mostly frontal, and mostly abnormal. We present MAGFIND-CXR, a chest X-ray model trained jointly on four grounded tasks: phrase grounding, grounded report generation, anatomy-grounded report generation, which we extend to lateral views and four datasets, and a new task, finding-conditioned report generation, in which the model describes the image evidence for one named finding before stating whether it is present, including when it is not. We build their data from 579,501 reports of four public datasets, with LLM-extracted finding and anatomy descriptions, anatomy boxes on both views, and report labels for 79 classes, extend phrase grounding to 14 datasets, and train with a hierarchical, error-driven curriculum. MAGFIND-CXR localizes anatomy on lateral views almost as well as 

---

### [249] Cross-model Refusal Transfer

**链接**: https://arxiv.org/abs/2612.11053
**作者**: Anthony Nguyen, Wenjun Lin, Yan Yan
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Safety alignment in large language models normally requires post-training repeated from scratch for every new model family. We introduce Cross-model Refusal Transfer (CRT), a gradient-free method that transfers refusal behavior from an aligned donor LLM into an unaligned recipient from a different architecture family. CRT learns an orthogonal map between model spaces to transport and purify the donor's refusal direction, then permanently writes it into recipient MLP weights via closed-form conditional editing. Across four cross-family pairs spanning four model families, CRT reaches up to an 85.3% Safe Rate on held-out harmful benchmarks while preserving general capabilities and low over-refusal.

---

### [250] Words as Coordinates: Replacing Sparse Autoencoders with Counterfactual Lexical Bases

**链接**: https://arxiv.org/abs/2612.09835
**作者**: Kaixiang Shu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Across GPT-2 Small, Gemma-2-2B, and Llama-3.1-8B, replacing individual words in natural text induces layerwise hidden-state directions that generalize to unseen contexts (even sentences where those words never appear) and causally steer predictions. Building on this finding, we introduce the Counterfactual Lexical Basis (CLB), a zero-training, natively named coordinate system replacing train-then-label Sparse Autoencoders (SAEs). Using a frozen Transformer strictly in forward mode, a CLB separates an explicit linear backbone from a selectable reference layer, averages same-position real-corpus word replacement shifts by canonical word name and source role (self vs. context) across all layers simultaneously, and encodes unseen states as sparse signed combinations of these named directions, requiring zero gradient updates and zero post-hoc LLM labeling. Across three evaluation protocols, CLBs win 581/600 reconstruction and language-modeling comparisons against 20 public Gemma Scope and L

---

### [251] Personas Encode Attitudes, Demographics Encode Attributes: Probing Language Model Representations of Survey Respondents

**链接**: https://arxiv.org/abs/2612.09065
**作者**: Mao Li
**来源**: cs.CL cs.CY
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Researchers ask a large language model to answer a survey as a particular person, giving it either the person's demographic attributes or a narrative persona built from the person's social media posts. Prior work finds models answer more accurately with the persona than with demographic attributes. To understand why, we ask what each makes the model represent. For 895 Ipsos survey respondents with self-reported answers and Twitter accounts, we give Gemma-3-27B their demographic attributes, a persona it wrote from their posts, or both. We train linear probes to decode these answers and attributes from its hidden states. Given the demographic attributes, the probes decode them almost perfectly, whereas the persona leaves them only partially decodable. With the demographic attributes, however, ideology and vote choice reach 0.65 and 0.62 balanced accuracy, against 0.50 by chance. With the persona, by contrast, they rise to 0.74 and 0.72. Logistic regressions on the persona's TF-IDF featur

---

### [252] Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning

**链接**: https://arxiv.org/abs/2612.10638
**作者**: Ruijie Du, Yanning Shen
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune. Knowledge distillation provides a natural way to transfer the capability of a large teacher model to a smaller student model. However, existing distillation methods mainly focus on the generator and neglect the interaction between retrieval and generation. In RAG, a retriever optimized for the teacher may not be optimal for the student, since smaller models can have different reasoning capacity and may require different retrieved evidence. In this paper, we study student-aware retrieval distillation for RAG, where both the student language model and retriever are trainable. We propose a joint distillation objective that transfers teacher knowledge while adapting the retriever to better support the student generation process. Experiments show that the proposed method out

---

### [253] Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks

**链接**: https://arxiv.org/abs/2612.10031
**作者**: Darpan Aswal, Maxime M\'eloux, Flora Helmers, Yongxin Zhou, Xinhao Zhang, Giada Dirupo 等 (9 人)
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI interpretability has a false-positive problem: its methods can yield convincing explanations even for untrained networks. While recent work has documented many such failures and the controls that catch them, it remains unclear whether these best practices have been adopted in making interpretability claims more statistically rigorous. To address this, we organize this knowledge into an expert-curated taxonomy of claim types, method families and risks in interpretability research, paired with a growing library of published findings recommending family- and claim-specific controls to help address these risks. Building on this, we introduce \agentname, an LLM pipeline that extracts a paper's empirical claims, identifies risks that could undermine them, and recommends missing controls, grounding each recommendation in supported findings. Applied to 1{,}993 interpretability papers from eight major ML and NLP venues (2024--2026), \agentname detects that 59\% of papers are potentially miss

---

### [254] Cognitive Enablers: Toward Interfaces that Empower Users to Notice and Contest Hidden AI Defaults of Their Own Volition

**链接**: https://arxiv.org/abs/2612.09889
**作者**: Steven Molotnikov, Cathy Mengying Fang, Pattie Maes
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM assistants routinely resolve what humans leave unspecified, invisibly embedding normative assumptions, framings, and values into fluent responses. Consequently, users with limited time and attention default to accepting outputs with underlying decisions they would have otherwise challenged. Existing interventions combat this overreliance through friction, coercing engagement at the expense of user satisfaction. As an alternative to this tradeoff, we instead focus on lowering the cost of contestation through ``cognitive enablers'': oversight interfaces that empower users to exercise judgment of their own volition. We introduce Priori, an interface that surfaces a model's high-level choices alongside actionable alternatives in a dedicated sidebar. In our study (N=160), participants felt a greater sense of autonomy and agency in how they interacted with the AI, while reporting no additional mental effort and a clear preference for the interface over base chat. These findings suggest m

---

### [255] CCDiff: Inverse Canonical Correlation Analysis for Discovering Visual Differences in Natural Language

**链接**: https://arxiv.org/abs/2612.11169
**作者**: Neelesh Bisht, Xingjian Li, Zihan Li, Bo Jiang, Runmin Jiang, Mostofa Rafid Uddin 等 (8 人)
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Set-level visual difference discovery is increasingly important for dataset auditing and for understanding model behavior under distribution shift, yet manually inspecting thousands of images is impractical. This motivates the emerging task of set difference captioning, i.e., describing concepts that are more often true for one image set than another. Different from existing approaches which heavily rely on large language models (LLMs), incurring substantial computational cost in terms of time and tokens, we introduce CCDiff, an efficient, auditable, statistically grounded, and training-free framework for set difference captioning that significantly reduces LLM dependence during core difference discovery, achieving over $2\times$ speedup and reducing token usage to zero. CCDiff operates in three stages: constructing a shared pool of candidate concepts from domain vocabularies or lightweight captioning models, filtering candidates to obtain set-specific concept pools, and performing inv

---

### [256] HER-Bench: Can Agents Build and Evolve a Research Agent Harness?

**链接**: https://arxiv.org/abs/2612.09903
**作者**: Haolun Li, Peixuan Han, Jiaxuan You
**来源**: cs.CL cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from a specification without seeing any task, evolves it over several rounds using its evaluation records on a development set, and selects the version it considers best. Every version is also evaluated on a held-out set built from different papers, which the builder never sees. We reconstruct tasks from 37 ICLR 2025 papers with public code, covering literature review, idea and hypothesis generation, CPU experiments, and paper writing. In total, HER-Bench contains 164 tasks. To score each task, we combine deterministic rule-based checks on the submitted files with an LLM-based judge that grades the run against task-type-specific rubrics and private reference evidence prepared from the source paper. We evaluate seve

---

### [257] PartBloom: Structure First, Detail Blooms

**链接**: https://arxiv.org/abs/2612.11570
**作者**: Yuanbo Lyu, Zhiheng Li, Saining Zhang, Junhao Chen, Hao Zhao
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generating high-quality 3D assets with explicit part structure from a single image remains challenging. Existing part-aware generation and decomposition methods often require subsequent completion to recover hidden part geometry or exhibit limited generalization across diverse object structures. Recent advances in agentic 3D modeling enable flexible semantic decomposition and structural planning, but generating detailed geometry and high-fidelity appearance through programmatic operations remains challenging. We introduce PartBloom, a framework that combines the structural reasoning of an LLM agent with pretrained 3D generative priors. The agent plans semantic parts and constructs coarse geometry through programmable voxel operations, iteratively reviewing and repairing the results using visual feedback. A generative refinement stage then enriches geometry and appearance while preserving part identities and structure, followed by fused decoding into separate, closed part meshes. Extens

---

### [258] GenerativeCC: Chamberlin-Courant Elections with Generative Social Choice

**链接**: https://arxiv.org/abs/2612.08367
**作者**: Aaron Sandoval and Phil Blandfort
**来源**: cs.GT cs.AI cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) present new opportunities for virtual democracy systems to faithfully condense and represent populous and diverse constituencies. However, prior systems have limitations such as losing diversity by selecting a single statement, only testing on very small groups, or enforcing excessive constraints that limit representativeness. We build GenerativeCC, an LLM-based system that compresses many free-form participant opinions into a small weighted slate of representative statements. The pipeline (i) summarizes and embeds individual opinions, (ii) generates candidate representative statements, (iii) estimates participant agreement with statements using virtual voters, and (iv) selects a slate using a multiwinner range voting algorithm, where each voter is assigned to one slate member, and each weight is proportional to the quantity of assigned voters. On a dataset of 100 opinions, GenerativeCC outperforms the most closely related method from previous literature ac

---

### [259] CultureLens: Steerable Human-AI Video Storytelling with Cultural Transcreation Strategies

**链接**: https://arxiv.org/abs/2612.08975
**作者**: Xiangze Meng, Hua Xuan Qin, Rui Yu, Xinyue Wang, Anyi Rao, and Pan Hui
**来源**: cs.HC cs.CY cs.MM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Short-form videos are essential for cross-cultural communication, yet general-purpose text-to-video AI tools can produce stereotypes or literal translations of cultural terms. However, little research has tackled this. Based on a formative study (N=8), we designed and implemented CultureLens, an interactive video generation workbench that supports creators in explicitly steering cross-cultural translation through four transcreation (translation and creation) modes -- Literal, Analogy, Explanation, and Sensation- covering video narrative structure reconstruction, audiovisual presentation, and voice-over narration. Mixed-methods studies from creator (N=18) and audience (N=54) perspectives suggest that CultureLens reduces mental demand compared to a general-purpose LLM baseline while ensuring usability and videos generated reduce stereotypical perception among Western audience. Findings further suggest translation is not merely textual substitution but a restructuring of the video's narra

---

### [260] Trace Triage: Learning to Route Recovery for Failed Agent Executions

**链接**: https://arxiv.org/abs/2612.09291
**作者**: Akash Bonagiri, Kavin Agarwal, Fahim Islam, Gerard Janno Anderias, Daivik Bhardwaj, Gezheng Kang 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce Trace Triage, the task of predicting a recovery action for a failed LLM-based execution trace. Our six-action taxonomy covers local repair, retry, replan, retrieve-more, tool-fix, and escalate. We release 1,212 failed traces spanning mathematical reasoning, code generation, search-based question answering, and medical browsing, labeled through validated local repairs and human auditing of automated pre-labels. Trace content predicts recovery actions beyond the domain prior, and a lightweight TF-IDF random-forest classifier outperforms the tested few-shot LLM classifiers within distribution. Offline recovery simulation yields a modest improvement over domain-only routing and tested fixed-action policies. Human-label routing reaches 45.1%, while an empirical oracle over evaluated implementations reaches 54.9%. The evaluation assumes access to validated local edits. Replanning-related prediction errors motivate further study, but their contribution to the oracle gap is unquan

---

### [261] CatchAnything: Fast Tracking Meets Sparse Memory-Guided MLLM Grounding for Vision-Language Tracking

**链接**: https://arxiv.org/abs/2612.09833
**作者**: Jiawen Wen, Shuo Rong, Tianran Zhang, Shihao Wang, Penglei Sun, Wenxuan Song 等 (10 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Achieving cross-domain generalization without sacrificing real-time efficiency remains a formidable challenge in vision-language tracking (VLT). The core bottleneck lies in reconciling open-world semantic understanding with high-frequency visual localization. To overcome this, we present CatchAnything, an asynchronous framework coupling continuous local tracking with sparse, memory-guided MLLM grounding. Such asynchronous collaboration introduces two challenges: maintaining instance continuity and temporal continuity. To address instance continuity, a Hierarchical Memory Bank preserves diverse long-term appearances and reliable short-term observations. Our Context-Aware Memory Encoder (CAME) utilizes memory identity information to compress historical evidence into only 48 memory tokens. To maintain temporal continuity, an asynchronous catch-up mechanism utilizes the instant memory within the memory bank to propagate delayed predictions to the current frame. Extensive evaluations across

---

### [262] MLLM-CTBench: A Benchmark for Continual Instruction Tuning with Reasoning Process Diagnosis

**链接**: https://arxiv.org/abs/2508.08275
**作者**: Haiyun Guo, Zhiyan Hou, Yandu Sun, Jinghan He, Yu Chen, Yuzhe Zhou 等 (9 人)
**来源**: cs.CL cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [263] Efficient Frame Selection for Long Videos at Test Time with Attention-Based MLLM Selectors

**链接**: https://arxiv.org/abs/2607.15689
**作者**: Yilin Wang, Xiangxi Zheng, Dongxing Mao, Linjie Li, Zhengyuan Yang, Ping Yu 等 (9 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [264] Rigging Verified Rigid Units via Latent Motion-Grounded Kinematics for Single-Image Articulated Object Generation

**链接**: https://arxiv.org/abs/2612.08693
**作者**: Suin Lee, Jiho Choi, Seojeong Park, Inha Kang, and Hyunjung Shim
**来源**: cs.CV cs.RO
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Generating articulated 3D objects from a single image requires recovering complete rigid parts, including occluded components, and accurately estimating their kinematic relationships. However, existing methods struggle to retain the geometric knowledge of pretrained generative models and translate functional knowledge into accurate articulation. Direct joint regression also overlooks how joint errors affect articulated motion. To address these limitations, we propose a two-phase framework that preserves pretrained geometric priors while grounding functional knowledge in precise articulation. First, a kinematics-aware verifier refines and selects among multiple candidate part decompositions from a frozen 3D generator to obtain geometrically complete, kinematically meaningful parts. Second, given the selected part decomposition, explicit--latent kinematic modeling incorporates a 3D MLLM's functional knowledge into precise joint estimation through kinematically contextualized hidden state

---

### [265] MathClarify: Proactive Clarification for Real-World Multimodal Mathematical Reasoning

**链接**: https://arxiv.org/abs/2612.10588
**作者**: Yucheng Ji, Yu Wu, Yang Li, Ran Ding, Suqi Cheng, Daiting Shi 等 (8 人)
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal mathematical reasoning benchmarks are currently dominated by clean images, on which MLLM-based methods have achieved impressive performance. However, these methods fail in real-world scenarios where visual inputs are imperfect and often exhibit Missing Critical Information (MCI). Recent works attempt to bridge this gap under a static paradigm: forcing models to merely guess, retrieve, or refuse when facing MCI. We argue that this static paradigm is the root cause of the performance gap. In this work, we reframe the task under a proactive clarification paradigm and introduce MathClarify, a benchmark of 2,421 authentic high-school math problems paired with an interactive evaluation framework that scores the model's ability to detect MCI, pose targeted clarification questions, and solve the problem based on confirmed clarification. Evaluations of 31 widely used MLLMs reveal that while accuracy recovers substantially when clarifications are provided, models rarely pose targeted 

---

### [266] R$^3$: Region-Relation Reasoning for All-in-One Image Restoration

**链接**: https://arxiv.org/abs/2612.08933
**作者**: Jiazhe Wei, Kangbiao Shi, Pengwei Zhang, Wei Dong, Haofei Qian, Peng Wu 等 (7 人)
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> All-in-One Image Restoration (AiOIR) aims to handle heterogeneous degradations with a unified model, yet representing degradation conditions remains challenging. Existing methods have evolved from global to pixel-wise and region-wise conditioning, but still treat regions independently, overlooking the relations among different regions. To address this, we propose R$^{3}$ (Region-Relation Reasoning), which enables severely degraded regions to leverage complementary information from less degraded, semantically corresponding regions within the same image. We first employ a Region Formation Module (RFM) to merge spatially adjacent candidate regions with similar semantic features into coherent restoration units. Second, we introduce an MLLM-based Relation Reasoning Prompter (RRP) to compare these units, rank their relative degradation severity, and identify candidate content correspondences. We construct severity-order edges from the resulting rankings and filter candidate correspondences b

---

### [267] EntityStory: Entity-Memory-Guided Multi-Agent Story Visualization with Character and Object Consistency

**链接**: https://arxiv.org/abs/2612.08953
**作者**: Cheng Cheng
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Story visualization requires coherent image sequences that preserve main characters, supporting characters, recurring objects, and their scene-dependent presence. Existing methods remain limited by input rigidity, manual specification, and prompt constraint, making it difficult to directly model complete stories, automatically derive entity-specific consistency requirements, and update prompts across long narratives. This paper proposes \textbf{EntityStory}, an entity-memory-guided framework that formulates story visualization as a scene-dependent entity consistency problem. EntityStory comprises five specialized components: an Entity Memory Architect, an MLLM Orchestrator, a Prompt Engineer, a Tool Adapter, and a Scene Verifier. The Entity Memory Architect constructs structured entity memory directly from a complete story, automatically extracting entity attributes, relations, and scene-dependent states into a scene-entity matrix. The remaining components retrieve scene-relevant memor

---

### [268] TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs

**链接**: https://arxiv.org/abs/2612.11552
**作者**: Keanu Nichols, Dahye Kim, Zhuoqi Chen, Bryan A. Plummer, Deepti Ghadiyaram
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study how temporal information is represented and flows through Video-MLLMs to explain their poor fine-grained temporal reasoning. Interpretability-based linear probing reveals that, across MLLMs, intermediate visual-encoder layers are temporally rich, but this signal dilutes toward the final layers. Motivated by this, we introduce TEMPURA, a lightweight framework that routes intermediate visual representations to the language decoder through relay tokens, leaving the native visual pathway intact. We explore three routing designs within TEMPURA, each using as few as 1.1M parameters with all pretrained MLLM components frozen. Regardless of the router, TEMPURA improves average accuracy across eight temporal reasoning and video understanding benchmarks by up to 8.2 points on InternVideo2-Chat-8B, 5.1 points on VideoChat2-Mistral-7B, and 3.1 points on Qwen2.5-VL-7B. We further compare TEMPURA against competing approaches and demonstrate superior performance in both temporal reasoning an

---

### [269] CLEF: EEG Foundation Model for Learning Clinical Semantics

**链接**: https://arxiv.org/abs/2605.10817
**作者**: Peng Cao, Ali Mirzazadeh, Jong Woo Lee, Aleksandar Videnovic, Dina Katabi
**来源**: cs.AI
**匹配关键词**: EEG, EEG Foundation Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [270] Identity Leakage in EEG-BCI Command Streams and Causal On-Device Equalization

**链接**: https://arxiv.org/abs/2612.08884
**作者**: Dinanath Padhya
**来源**: cs.CR cs.HC eess.SP
**匹配关键词**: EEG, BCI
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Wearable electroencephalography (EEG) brain-computer interfaces (BCIs) that stream raw signals or learned features expose the wearer's biometric identity. When an actuator requires only discrete commands, on-device decoding can restrict transmission to a finite command or abstention symbol. This paper quantifies the identity leakage remaining in such command streams and introduces causal on-device rules to reduce it. Across three held-out motor-imagery datasets, command-only release preserves decoding accuracy while sharply reducing single-trial user identification (from 38.27% to 5.21% on 103 unseen subjects), and composes monotonically with any feature-level privacy defense. Across repeated trials, however, command streams accumulate identity: on a 62-subject dataset, 64 commands still identify 56.12% of wearers (8.1% chance), whereas true-cue streams remain at chance, isolating subject-specific decoder error as the source. Adding confidence-based abstention improves actuator safety,

---

### [271] ScaleBrain: A Scale-Consistent Framework for EEG Foundation Models

**链接**: https://arxiv.org/abs/2611.14035
**作者**: Minyu Zhou, Yajing Wu, Yongqiang Tang, Wang Jia, Wensheng Zhang
**来源**: cs.LG eess.SP q-bio.NC
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [272] Recasting Vision-Language Models as EEG Foundation Models for Clinical Neurodiagnostics

**链接**: https://arxiv.org/abs/2611.05538
**作者**: Xin Zhou, Elena Sergeeva, Nan Bi, Wenyu Song, David W. Bates, Lijun Yin 等 (7 人)
**来源**: cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [273] MANAS-2: Constrained Reconstruction for EEG Foundation Models

**链接**: https://arxiv.org/abs/2609.13717
**作者**: Arvasu Kulkarni, Aditya Ray Mishra, Jeet Bandhu Lahiri, Mahir Jain, Parshva Runwal, Raj Singh Bani 等 (9 人)
**来源**: cs.AI cs.LG
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [274] Center-Based Predictive Information for Pruning and Explainability of Mamba-Based EEG Classifiers: A Case Study on Depression Detection

**链接**: https://arxiv.org/abs/2612.10062
**作者**: Zeinab Shahsafdari, Mohsen SadatShahabi, Ahmad Kalhor, and Ahmad Shalbaf
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) is a promising, low-cost tool for screening major depressive disorder (MDD). Its clinical use, however, requires models that are accurate, compact, and interpretable. Mamba-based EEG classifiers are efficient, yet they are rarely compressed with criteria that assess whether a layer separates the diagnostic classes. This study therefore aims to prune Mamba-based EEG classifiers for MDD detection while preserving performance and explanations. We introduce Center-Based Predictive Information (CBPI), a bounded, directional, training-free measure of how well a layer's representation predicts the target, and use it to guide layer-wise pruning of MambaVision-T and EEGMamba. CBPI-guided pruning is compared with magnitude-based and random pruning on two cohorts, Mumtaz (58 subjects) and TDBRAIN (345 subjects), and explained with Integrated Gradients. On MambaVision-T, pruning removed 76% and 65% of the parameters on Mumtaz and TDBRAIN, accelerating inference by 2.1x

---

### [275] EEG-EditBench: Probing Visual Information in EEG-Image Retrieval Models with Controlled Image Edits

**链接**: https://arxiv.org/abs/2607.27857
**作者**: Kaifan Zhang, Lihuo He, Yuqi Ji, Junjie Ke, Lukun Wu, Tianhao You 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [276] From four electrodes to minutes-ahead forecasts: streaming, transferable and personal EEG models

**链接**: https://arxiv.org/abs/2612.09130
**作者**: Jesse Rong, Chen Sun
**来源**: cs.LG eess.SP q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We describe the winning solution of Track 3 (sleep onset) of the EEG/EMG Foundation Challenge 2026. From a stream of 5-second windows recorded at home with a four-electrode consumer headband, a model must state, at every window, how many seconds remain until the first epoch of N2 sleep. The score is a range-weighted mean absolute error that counts errors close to sleep onset up to ten times more than errors far from it. Our system is a streaming mixture of 74 compact causal networks in six families that read the same EEG through complementary views: raw waveforms, spectrograms and inter-electrode coherence, 413 engineered features, the stage probabilities of our own sleep stager, and ten minutes of context. The families are fused into one predictive distribution, which a time-dependent, cost-aware quantile rule turns into an answer. A calibration-free personalisation layer recognises returning users from 30 s of EEG and blends in networks fine-tuned on their earlier nights; on held-out

---

### [277] Learning Transferable Channels for Exact-Budget Domain Generalization in Cross-Subject EEG Emotion Recognition

**链接**: https://arxiv.org/abs/2612.09349
**作者**: Qiang Wang, Liying Yang, Jiayun Song
**来源**: cs.HC cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cross-subject electroencephalography (EEG) emotion recognition aims to generalize models trained on source subjects to unseen target subjects without target-domain calibration. Existing domain generalization methods address inter-subject shifts through representation learning while retaining full-channel inputs, which may preserve redundant or subject-specific signals and increase acquisition costs. To address these limitations, we propose TACL-DG, a transferability-aware channel learning framework that learns a fixed subset of $K$ channels from source data to achieve exact-budget domain generalization. Specifically, TACL-DG constructs source-to-source meta-transfer tasks in which the predictor is adapted on one source subject and evaluated on the remaining subjects, thereby learning channel utility based on cross-subject transferability. To enforce an exact channel budget, a straight-through estimator enables end-to-end optimization of a discrete hard Top-$K$ mask, allowing channel tr

---

### [278] What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness

**链接**: https://arxiv.org/abs/2612.08903
**作者**: Zhaorong Wang, Yifeng Zhang, Xiaoyu Liu, Yiyuan Han
**来源**: cs.CV cs.LG eess.SP
**匹配关键词**: EEG, Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Decoding 3D hand pose from wrist surface electromyography (sEMG) complements vision- and glove-based tracking in unconstrained environments for dexterous robotics and mixed reality, yet stateless regression over independent 5-second windows without initial pose anchors remains challenging across unseen users and gestures. To map this design space, we ran 2278 controlled experiments ($\approx 6038$ GPU-hours) on Track 4 of the NeurIPS 2026 EEG/EMG Foundation Challenge using a human-governed recursive self-improvement (RSI) harness. We identify five accuracy drivers: (1) prioritizing unique user breadth, multi-source diversity, and small ($\pm 1$) circular electrode rolls over window repetition; (2) pretraining on discrete local spectral prototypes over continuous envelopes or cross-modal foundation models; (3) scaling backbone width proportionally while integrating circular electrode topology and spatial covariance as active main-path or post-projection features ($>5\%$ RMS); (4) combin

---

### [279] NeuroSync-Bench: A Leakage-Aware Benchmark for Simultaneous EEG-fMRI Representation Learning

**链接**: https://arxiv.org/abs/2612.10634
**作者**: Dongwook Kim, Gyutaek Oh, Hyungjin Chung, Byung-Hoon Kim
**来源**: q-bio.NC cs.CV cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> EEG measures neural electrical activity at millisecond resolution but localizes it poorly, whereas fMRI localizes activity at millimeter scale across the whole brain but only through a hemodynamic response that unfolds over seconds. Simultaneous EEG-fMRI records both from the same brain at the same time, which makes it a natural testbed for multimodal brain representation learning. Public recordings exist, but they differ in file formats, artifact-correction state, timing conventions, and spatial products, and there is no shared protocol that tells whether a model has learned temporally specific cross-modal correspondence or is exploiting recording identity, slow shared state, or artifacts. We present NeuroSync-Bench. First, we curate 16 public OpenNeuro EEG-fMRI datasets and release, as code, one source-aware pipeline that goes from the public accessions to harmonized EEG and ROI time series in any chosen atlas; the eight simultaneous datasets (163 subjects, 1024 runs, 179 hours) form

---

### [280] Is there a topological signature of spontaneous thought in sleep? A pre-registered test on pre-awakening EEG and dream reports

**链接**: https://arxiv.org/abs/2612.11605
**作者**: Jayabrata Bhaduri
**来源**: q-bio.NC cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Dreaming is the most extended form of spontaneous thought, but it is accessible only through reports given after waking. Objective markers of whether a sleeper was experiencing anything would open it to neuroscience. Because spontaneous thought is increasingly characterised by its dynamics, we asked whether the shape of the brain's short-timescale dynamics, rather than its spectral power, carries such a marker. In a pre-registered analysis of five laboratory datasets from a public dream database (1,421 awakenings, 167 participants), we reconstructed the state space of the final 30 seconds of electroencephalography before each awakening and measured its loop structure with persistent homology. In all five datasets and 141 unseen participants, the recordings contained more loop structure than linear surrogates with matched spectra, and a null control on linear input was clean. In non-rapid-eye-movement sleep, topological features alone distinguished awakenings followed by reports of expe

---

### [281] Electroencephalogram Signal Acquisition System with Machine Learning for Robotic Prosthesis Control: In Vivo Dataset

**链接**: https://arxiv.org/abs/2612.11012
**作者**: Bruno Santos, Alysson Avila, Marcelo Barboza, Evandro Drigo, Tarcisio Leao, Eduardo Bock
**来源**: eess.SY cs.AI cs.SY eess.SP
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This study addresses the increasing global need for upper limb prostheses (ULPs), particularly those controlled by electroencephalogram (EEG) signals, due to the rising number of amputations. Focusing on an EEG signal acquisition system integrated with a machine learning (ML)-driven pattern recognition framework, the research investigates the control of a robotic ULP. The study is divided into two phases: EEG data acquisition and pattern recognition using an ensemble of K-nearest neighbors (KNN), support vector machines (SVM), and artificial neural networks (ANN) models within a brain-machine interface. Each ML model demonstrated distinct strengths, KNN in rapid pattern recognition, SVM in reliable state differentiation, and ANN in handling complex, non-linear data relationships. The ensemble ML (eML) leveraged these strengths, achieving approximately 90% accuracy in final training rounds and showing superior performance compared to individual models. The eML was successfully integrate

---

### [282] The statistics of an abstaining seizure advisory system: chance levels and a Monte Carlo test for false reassurance

**链接**: https://arxiv.org/abs/2612.08439
**作者**: Motahareh Abbasi, Hamed Panjeh, Paulo L\'isias Salom\~ao, Antonio Carlos Endrigo
**来源**: cs.AI eess.SP stat.AP stat.ME
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Objective: A seizure advisory shows high risk (a warning), low risk or, if it abstains, unknown. Patients act on "low risk", yet only warning sensitivity has a chance level. Methods: Each lead seizure (none ended in the hour before) is classified by the advisory's state 5 min before onset. The reassurance improvement over chance (RIoC) is the share of time in low risk minus the share of seizures beginning there; a Monte Carlo test shifts each patient's advisory circularly against the seizure times. Advisories differing only in when they abstain were applied to 22 CHB-MIT cases (scalp electroencephalography, EEG; 66 test lead seizures), the main analysis pre-specified. Results: With simulated advisories independent of the seizures, type-I error was 2.1-3.2%. On CHB-MIT, in warning 54% of the time, warned seizures exceeded chance by 0.18 (0.21 by Snyder's pre-specified level; p = 0.002) and RIoC was +0.19 to +0.21 (p = 0.001). The rest is post hoc. Leaving out the hour after each seizure

---

### [283] What Do Foundation Models Know About Physics?

**链接**: https://arxiv.org/abs/2612.08881
**作者**: Meng Wang, Mingyang Bao, Xiangtai Li, Shengqiong Wu, Hao Fei
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models excel at perception and generation, yet which physical information their representations encode, and whether it supports prediction, is unclear. We evaluate pretrained visual, tactile, and audio models with diverse training objectives on object properties, spatial and kinematic states, dynamical factors, and physical events. Frozen-representation probing measures what is recoverable; input controls test which observations support recovery and whether existing readouts transfer; interventions delete or exchange variable-associated components and measure their effect on fixed predictors. Object properties and position are broadly accessible; discriminative and latent-predictive models lead pixel generators, and velocity, especially along the viewing axis, is far harder. Final-frame cues alone support many readouts, and fixed readouts break under temporal, viewpoint, and shape changes, although the information remains recoverable after refitting the readouts. Event judgm

---

### [284] Cost-Aware Benchmarking of Local, Global, and Foundation Models for Time Series Forecasting

**链接**: https://arxiv.org/abs/2612.08361
**作者**: Iman Kohyarnejadfard, Vance Reavie
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Selecting the optimal forecasting model is increasingly complex given the proliferation of local, global, and foundation families. Although different models yield varying levels of accuracy, practitioners must balance this performance against computational cost to select the optimal model for their specific data; yet, few published comparisons evaluate both metrics on datasets entirely unseen during training. We address this gap by benchmarking seventeen such models on a licensed panel of thousands of weekly retail series absent from every pretraining corpus. The evaluation employed a rolling-origin protocol with equal external tuning budgets, paired significance tests, a contamination audit, and compute measured on a single dedicated node. At the four-week horizon, four models were statistically indistinguishable in accuracy: Chronos-2, TimesFM-2.5, AutoARIMA, and N-HiTS. Their costs, however, spanned three orders of magnitude, from 2.3 to 3,404 compute-seconds per 1,000 series. The c

---

### [285] Dual-Branch Adaptation of Geospatial Foundation Models for Satellite Image Time Series

**链接**: https://arxiv.org/abs/2612.11516
**作者**: Jan Philipps, Bar{\i}\c{s} B\"uy\"ukta\c{s}, Beg\"um Demir
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Satellite Image Time Series (SITS) provide rich temporal information for a wide range of remote sensing (RS) applications. Although recent Geospatial Foundation Models (GFMs) have demonstrated strong representation learning capabilities through large-scale self-supervised pretraining, their adaptation to SITS remains challenging due to their limited capability to model temporal content. To address this challenge, in this letter, we introduce a novel backbone-agnostic adaptation framework that extends pretrained GFMs to semantic segmentation of SITS. The proposed framework combines a foundation model branch that uses a lightweight temporal adaptation module to extract transferable spatial and spectral features with a temporal modeling branch that captures long-range dependencies. The complementary features extracted by both branches are integrated through a learnable feature fusion module and jointly optimized during fine-tuning. Due to its modular design, the proposed framework can inc

---

### [286] KnowsTFM: Towards Knowledge-Grounded Tabular Foundation Models

**链接**: https://arxiv.org/abs/2606.30258
**作者**: Boshko Koloski and Xiangjian Jiang and Senja Pollak and Bla\v{z} \v{S}krlj and Mateja Jamnik and Nikola Simidjievski
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [287] Do Pathology Foundation Models Survive the Smartphone? A Paired Evaluation of Nine Encoders on Microscope-Eyepiece Photographs

**链接**: https://arxiv.org/abs/2612.10541
**作者**: Hasnat Zafar, Ali Zafar
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models are trained and evaluated almost entirely on whole-slide scanner images, yet scanners are unaffordable for many low-resource laboratories, where a smartphone photograph taken through the microscope eyepiece is a low-cost alternative. Whether current foundation models remain reliable on such images is unknown. We present, to our knowledge, the first paired evaluation of pathology foundation models on smartphone-through-eyepiece photographs, using PLISM-sm, a public dataset in which the same tissue locations were imaged by seven whole-slide scanners and six smartphones under 13 staining conditions. Across seven pathology and two general-purpose frozen encoders and 57,902 registered tiles, linear probes trained on scanner tiles lost 1.7-18.2 points of balanced accuracy on phone photographs with the pathology encoders (22.5 for an ImageNet baseline). In a stricter within-stain analysis that keeps overlapping fields out of training, UNI2-h reached 79.5% scanner a

---

### [288] Dh\=ir: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs

**链接**: https://arxiv.org/abs/2612.09052
**作者**: Sashikumaar Ganesan, Paranidharan M, Pinakin Choudhary, Sushmetha Sumathi Rajendran, Palakurthi Raja Karthik, Shrey Tripathi 等 (10 人)
**来源**: cs.CL cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present Dh\=ir, a family of compact foundation models pretrained from random initialisation by ZenteiQ for offline use on edge devices in industrial, network-denied and privacy-sensitive settings. Dh\=ir 2B is a dense transformer with 2.03 billion parameters, and Dh\=ir 5B a mixture-of-experts model with 5.09 billion parameters, 1.79 billion of them active per token; both use an in-house 131k-entry tokenizer for English and ten Indian languages. Every training stage, from random initialisation through more than six trillion tokens of pretraining to mid-training, supervised fine-tuning and reinforcement learning, ran on Google Cloud Tensor Processing Units (TPUs) in India, with data and checkpoints held in India. To our knowledge, these are the first billion-parameter generative language models pretrained from scratch on TPUs in India. We document the complete training stack: a JAX/MaxText recipe tuned to 41.4% model FLOPs utilisation, production runs at 38.0% (dense) and 13.3% (mixt

---

### [289] SLIM-Brain: Adaptive Sparse Routing for Voxel-Level fMRI Foundation Models

**链接**: https://arxiv.org/abs/2512.21881
**作者**: Mo Wang, Junfeng Xia, Wenhao Ye, Enyu Liu, Kaining Peng, Jianfeng Feng 等 (8 人)
**来源**: cs.CV q-bio.NC
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [290] The atypia dilemma: where attention-based classifiers on pathology foundation models fail on atypical breast lesions

**链接**: https://arxiv.org/abs/2611.19630
**作者**: Nerea Hernandez, Luis J. Herrera, Cesar Ramirez, Olga Valenzuela, Ignacio Rojas, Francisco M. Ortu\~no
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [291] Evaluating 2D and 3D-Aware Vision Foundation Models for Vehicle Attribute Recognition

**链接**: https://arxiv.org/abs/2608.29929
**作者**: Alexandre V. Delazeri, Gabriel E. Lima, Eduil Nascimento Jr, Rayson Laroca, David Menotti
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [292] Behavioral Geometric Supervision Aligns Video Foundation Models with Human Social Perception

**链接**: https://arxiv.org/abs/2510.01502
**作者**: Kathy Garcia and Leyla Isik
**来源**: q-bio.NC cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [293] PI-SAE: Aligning Sparse Autoencoders with Shape-Part Concepts for 3D Multimodal Foundation Models

**链接**: https://arxiv.org/abs/2612.08557
**作者**: Jie Ma, Yi Zhu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained 3D multimodal foundation models learn rich point-cloud representations, yet their internal representations remain largely opaque. Sparse autoencoders (SAEs) offer a promising approach to concept-level interpretation by decomposing dense representations into sparse latent directions. Although SAEs have been studied in language and 2D vision foundation models, their application to 3D multimodal foundation models remains largely unexplored. For 3D multimodal models, shape-part concepts such as chair back and lamp shade provide a natural basis for interpretation. However, conventional SAEs are discovery-oriented and provide no mechanism for ensuring that predefined shape-part concepts are represented in the SAE latent. In this paper, we introduce the Part-Intervention Sparse Autoencoder (PI-SAE), an intervention-based training framework that encourages SAE to encode a predefined set of shape-part concepts. The core idea of PI-SAE is to remove a target part from a point cloud and

---

### [294] TRACE: Continual Learning for Pretrained ECG Foundation Models

**链接**: https://arxiv.org/abs/2612.05106
**作者**: Wenhao Zhao, Kanglei Zhou, Yuyang Miao, Liyuan Wang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [295] Tabby: An Open Pretraining Recipe for Time Series Foundation Models

**链接**: https://arxiv.org/abs/2609.13956
**作者**: Shifeng Xie, Bahaeddine Abdessalem, Zehao Xiao, Youssef Attia El Hili, Ambroise Odonnat, Zhiwei Dong 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [296] Rethinking Tabular Foundation Models for Decision Making with Enterprise Data: Ontology Renormalization for Transferable Representations

**链接**: https://arxiv.org/abs/2612.11450
**作者**: Joongyeub Yeo and Christopher T. Symons
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The next frontier for enterprise AI will include the development of flexible, pervasive systems that can take enterprise-level objectives and automate decision-making in a manner that optimizes for them. Building such systems at scale requires foundation models specifically designed for enterprise data, yet private enterprise tables are generally not accessible as training data for general-purpose foundation models. Moreover, enterprise tables are fragmented across clients, campaigns, and operational units, with heterogeneous and often non-overlapping schemas. We address this challenge through ontology renormalization; rather than forcing heterogeneous schemas into a shared feature vocabulary, we map each row into a fixed set of G persistent, objective-aligned groups. We pretrain a tabular backbone with self-supervised grouped tabular JEPA (GT-JEPA). We study this framework in healthcare engagement, where new programs frequently face severe cold-start and sparse feedback. On proprietar

---

### [297] Automated Evaluation Framework for Training Remote Sensing Foundation Models

**链接**: https://arxiv.org/abs/2612.11413
**作者**: Shivangi Sarkar, Heidys Cabrera, Charith Wickrema, Eliza Mace, Nicole Lape, Sravya Kotamraju 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large-scale remote sensing (RS) foundation model training can consume substantial computational resources before model failures or limits on downstream utility become apparent. We present an in-training evaluation framework that provides periodic checkpoint-level visibility into model behavior throughout training. The framework evaluates intermediate checkpoints, monitors optimization and validation trends across independently seeded runs, and assists with the identification of unstable training behavior. The evaluation pipeline measures representation quality on remote sensing downstream tasks before completion of a full training run. The pipeline features object detection, semantic segmentation, image classification, and reconstruction, including datasets from GEO-Bench, as well as DIOR-R and fMoW. We apply the framework to Vision Transformer models ranging from ViT-B through ViT-G, and to training configurations informed by compute-scaling principles. By coupling training diagnostic

---

### [298] Mind the Gap: Isolating, Assessing and Improving Cross-Variate In-Context Learning for Multivariate Time-Series Foundation Models

**链接**: https://arxiv.org/abs/2612.10921
**作者**: Xiaokun Zhu, Felix Loth, Jens U. Brandt, Noah C. P\"utz, Marc Hilbert, Fabien Despinoy 等 (7 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multivariate Time-Series Foundation Models (TSFMs) are credited with cross-variate In-Context Learning (ICL), yet forecasting benchmarks cannot isolate it: they score within-variate extrapolation (a model's "X-mind") and cross-variate ICL (its "Y-mind") jointly, so neither success nor failure can be clearly attributed. We bridge this evaluation gap with the Noise Test, which silences the X-mind by construction, and Nowcasting, a practical task that carries the question to real data through disjoint contexts. Applied to five multivariate TSFMs, they expose a capability gap: Y-mind skill varies by two orders of magnitude across models, and no model is robust, with largely shared shortfalls in brittleness to distribution shift and lags, and easy preemption by the X-mind. A simple NaN-delimiter strategy makes Nowcasting accessible without retraining, but its gains stay bounded by these limitations. We trace them to a methodological gap, training pairs cut adjacently from a single recording

---

### [299] FALD-Stereo: Frequency-Aware Low-Rank Distillation for Efficient Stereo Matching

**链接**: https://arxiv.org/abs/2612.10300
**作者**: Ao Xu, Junlong Qiu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Lightweight stereo matching networks use efficient 2D aggregation but have limited context for disparity boundaries and weakly textured regions. Stereo foundation models provide stronger priors at a computational cost that limits real-time deployment. We propose \method, a frequency-aware low-rank distillation framework for efficient stereo matching. Image-high-pass-guided spatial masks route the correlation volume into complementary detail and context branches. A shallow detail branch preserves boundary-sensitive cues, while pooled key/value attention at the context bottleneck captures long-range dependencies. Selective offline distillation uses cached predictions from frozen stereo and monocular teachers. Cross-teacher agreement gates residual and ordinal supervision at pixels with low stereo confidence and stable monocular structure, alongside ground-truth supervision. Teachers are absent from inference. \method obtains 0.48 EPE and 1.99\% Bad 3.0 on Scene Flow and 1.72\% D1-all on 

---

### [300] MIRROR: Motion-Internalized Reasoning with Reciprocal On-Policy Reinforcement for Unified Motion Generation and Understanding

**链接**: https://arxiv.org/abs/2612.11000
**作者**: Wenhao Shen, Hao Wang, Nanjie Yao, Shanshan Zhao, Qing-Guo Chen, Weihua Luo 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Unified Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unified motion generation and understanding models jointly address text-to-motion generation and motion-to-text understanding. However, existing methods rely on explicit textual Chain-of-Thought (CoT) reasoning and task-specific reinforcement learning. Explicit CoT overlooks fine-grained kinematics and adds autoregressive overhead, while independent rewards limit cross-task feedback. We propose MIRROR, combining Motion-Internalized Reasoning (MIR) and Reciprocal On-Policy Reinforcement (ROR). MIR learns semantic and kinematic latent reasoning states that implicitly encode textual reasoning and phase-wise motion signatures, enabling reasoning entirely during prompt prefill. ROR couples both tasks through reciprocal on-policy cycles, allowing generation and understanding to improve each other during training. Extensive experiments show that MIRROR achieves state-of-the-art performance among unified models in both motion generation and understanding.

---

### [301] Jailbreaking Robot Coding Agents via Sequential Decomposition Attacks

**链接**: https://arxiv.org/abs/2612.08233
**作者**: Sunggun Lee, Zachary Ravichandran, Hamed Hassani, George J. Pappas
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models (FMs) are increasingly used for robotic control. The code-as-policies (CaP) paradigm, in which a vision-language model (VLM) writes executable code to solve a robotic task, is an especially popular approach due to its expressiveness and generalizability. Yet bringing FMs into robotics introduces a new class of safety risks: robotic jailbreaking attacks have shown that robotic FMs can be prompted into performing physically harmful tasks, motivating a growing body of guardrails. Both the attacks and guardrails, however, are single-shot: they assume the harmful task is specified in one prompt. This ignores the temporally extended nature of robotics, where a sequence of individually benign actions can culminate in harm, and the compositional structure of CaP agents makes them especially vulnerable to this threat model. In order to study these risks, we present SHARD, a two-stage decomposition attack for CaP agents. SHARD first decomposes a harmful task into subtasks that 

---

### [302] ManyUp: Multi-View Any Feature Upsampling

**链接**: https://arxiv.org/abs/2612.10935
**作者**: Hyeonseo Yu, Hyunah Ko, Mungyeom Kim, Jaewoo Jung, Honggyu An, Minseop Kwak 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view inconsistency. Existing approaches address these issues in isolation. We introduce ManyUp (Multi-view Any Feature Upsampling), a feature-agnostic framework that jointly upsamples and aggregates multi-view features from any frozen VFM in a single feed-forward pass. Learning correspondences implicitly via all-to-all cross-view attention scales poorly to dense pixel queries and tends to overfit to a specific backbone. Instead, we use dense 3D pointmaps readily available from geometric foundation models as an explicit geometric bridge across views. Specifically, ManyUp extends the local 2D window attention to a multi-view 3D neighborhood, in which each high-resolution pixel query attends to its $K$ nearest 3D patches across all views. Trained once

---

### [303] CLARA-CF: Clinically Localised, Attention-Guided, and Representation Anchored Counterfactuals for Medical Imaging

**链接**: https://arxiv.org/abs/2612.08418
**作者**: Eduardo Silvestre, Catarina Barata, Marcos Escudero-Vi\~nolo
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Visual counterfactual explanations show how an image can be modified to change a model prediction, supporting both interpretation and sensitivity analysis of model behaviour. In medical imaging, however, a valid prediction flip may result from changes outside the relevant pathology or from modifications to unrelated clinical evidence. We introduce CLARA-CF, a counterfactual generation framework for medical vision foundation models that combines patch-level prediction, spatial guidance, and real target-class exemplars in representation space. The framework is evaluated on chest radiography using CheXpert and Rad-DINO, and on dermoscopy using ISIC2019 and PanDerm. Patch-level evidence improves correspondence between counterfactual changes and annotated pathology or lesion regions across both modalities, while spatial guidance further concentrates modifications within clinically relevant regions. Representation anchoring encourages counterfactuals towards nearby observed target-class exam

---

### [304] T-LRM: teporal-aware LRM for multi-view dynamic scene reconstruction

**链接**: https://arxiv.org/abs/2612.10215
**作者**: Jiahao Wu, Jie Liang, Zhipeng Cheng, Rui Peng, Zhanke Wang, Jiayu Yang 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Reconstruction Models (LRMs) have recently emerged as the dominant paradigm for feed-forward 3D reconstruction. However, existing 3D foundation models are primarily designed for static scenes or monocular dynamic inputs, making them difficult to extend to high-quality multi-view dynamic scene reconstruction. A straightforward frame-by-frame inference strategy is computationally expensive and fails to exploit the strong temporal redundancy inherent in multi-view videos. To address these limitations, we propose TLRM, a Temporal-aware LRM framework that extends existing 3D foundation models to temporally aware multi-view dynamic reconstruction in a training-free manner. Our key insight is that multi-view dynamic videos contain substantial spatial redundancy across time. By identifying dynamic regions while sharing temporally consistent static tokens, redundant computation can be substantially reduced while avoiding direct interactions between dynamic tokens from different timestamps

---

### [305] Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA

**链接**: https://arxiv.org/abs/2612.11642
**作者**: Alexander M\"ollers, Marvin Sextro, Cornelius B\"ohm, Ari Angelo, Christina Embacher, Marija Pezer 等 (10 人)
**来源**: cs.CV cs.AI cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> H&E-stained slides are the basis of histopathological diagnostics and carry valuable prognostic information, yet the predominantly manual assessment of histomorphological biomarkers limits their value due to limited standardization and scalability. Pathology foundation models now enable accurate, quantitative, reproducible, and scalable AI-based tissue profiling of whole slides. However, the prognostic value of biomarkers derived from such systems has not been validated systematically across cancer types. Here, we derived six established biomarkers from the features of HETA, an AI application for comprehensive H&E tissue profiling, and evaluated them in 3,946 patients across ten cancer types from The Cancer Genome Atlas (TCGA). The biomarkers reflect immune organization and infiltration (mature tertiary lymphoid structures and stromal tumor-infiltrating lymphocytes), proliferation (mitosis), nuclear atypia (nuclear pleomorphism), hypoxia (necrosis), and vascularization (endothelial cel

---

### [306] Grounding Foundation Priors: Trustworthy Low-Label Brain Tumour Segmentation via Target-Support Regularization

**链接**: https://arxiv.org/abs/2612.09842
**作者**: Manisha Saha, Soupik Chowdhury, Kalpita Dutta
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Vision Foundation Models (VFMs) such as the Segment Anything Model (SAM) offer remarkable zero-shot representations, yet deploying them directly for clinical magnetic resonance imaging (MRI) poses fundamental challenges: zero-shot predictions are prone to structural hallucinations, boundary leakage, and lack adaptation to task-specific annotation budgets. Existing adaptation frameworks rely on compute-intensive adapter fine-tuning or interactive multi-prompt distillation, undermining accessibility in resource-constrained clinical settings. We investigate the zero-adaptation overhead regime: leveraging an out-of-the-box, strictly frozen SAM as an offline auxiliary supervision prior to train a lightweight, task-adaptive student model. To prevent the student from inheriting off-target hallucinations and false-positive segmentations, we introduce TS-DiceCE (Target-Support Dice and Cross-Entropy), a differentiable objective that balances overlap across target connected components whil

---

### [307] OVGGT++: Stable KV-Cache Retention for Constant-Cost Streaming Visual Geometry

**链接**: https://arxiv.org/abs/2612.08657
**作者**: Si-Yu Lu, Po-Ting Chen, Hui-Che Hsu, Sin-Ye Jhong, Shang-Lin Li, Wen-Huang Cheng 等 (7 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reconstructing 3D geometry from streaming video requires continuous inference under bounded resources, yet recent geometric foundation models built on all-to-all attention are confined to short, offline sequences by their quadratic cost. Meanwhile, causal-attention variants accumulate an ever-growing key-value cache that exhausts memory within a few hundred frames. Token-level cache eviction bounds this cost, but as eviction proceeds, the retained history fragments token by token, and the model loses the stable, frame-coherent geometric references on which long-horizon prediction depends. We present OVGGT++, a training-free streaming framework that bounds both memory and compute to a fixed budget regardless of sequence length by coupling two complementary retention mechanisms. Self-Selective Token Caching scores each token by its FFN-residual magnitude and compresses the cache at the token level while remaining fully compatible with FlashAttention. Frame-Coherent Retention Anchor prese

---

### [308] Foundation Model Challenge for Ultrasound Image Analysis

**链接**: https://arxiv.org/abs/2612.08724
**作者**: Jieyun Bai, Wenli Zeng, Yitong Tang, Ruiling Yan, Jinyi Long, Saiqin Long 等 (10 人)
**来源**: eess.IV cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Existing ultrasound artificial intelligence (AI) methods are typically organ- or task-specific, limiting generalizability across clinical settings. To advance generalist ultrasound AI, the Foundation Model Challenge for Ultrasound Image Analysis (FM-ULTRASOUND) was organized in conjunction with the IEEE International Symposium on Biomedical Imaging (ISBI). The benchmark comprises 68,988 internal images covering over 30 anatomical and pathological targets and 117 independent external test images. It defines 27 subtasks across segmentation (n = 12), classification (n = 9), detection (n = 3), and landmark-based regression (n = 3). Official rankings were based on 12 fully private subtasks to minimize data leakage. The challenge attracted 167 participants and 596 submissions, with 24 teams from 12 countries completing final testing. This paper analyzes 12 finalist teams, whose methods explored multi-task learning, pretrained foundation models, parameter-efficient adaptation, and task-aware 

---

### [309] Counterfactual Concept Edits for Grounded Analysis of Representations and Steering in Vision Models

**链接**: https://arxiv.org/abs/2612.08545
**作者**: Vladimir Zaigrajew, Maximilian Dreyer, Marcin Jachmann, Wojciech Samek, Przemys{\l}aw Biecek
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models such as CLIP, DINOv2 and SigLIP can encode biases and rely on spurious features. Steering addresses this by editing internal representations at inference time to add or remove a concept. However, steering is often unreliable, as an intervention that works on some inputs has little effect on others or even degrades the model's output. These failures are hard to diagnose, as no ground truth exists for the correctly steered representation of a given image. To provide this ground truth, we introduce the Visual Minimal Concept Editing (VMCE) protocol, which edits real images with instruction-based editing models and, through sampling and verification, yields counterfactuals that differ only in a single defined concept. On a counterfactual dataset built from CelebA, we find that a concept is carried by the direction, not the magnitude, of the shift between an image and its counterfactual in activation space. This direction varies with the source image, so no single s

---

### [310] Model Soups for the Real World: Merging Specialists Across Data Partitions

**链接**: https://arxiv.org/abs/2612.08664
**作者**: Gaurav Iyer, Evan Shelhamer, David Rolnick
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> For many real-world applications, foundation models are finetuned to create models that are tailored to a particular ``partition'' (\eg a region, location, or site). However, these specialists rarely generalize to other partitions. Training on data from different partitions can help, but data is often siloed due to privacy, security or ownership restrictions. Therefore, users seeking their own specialist models may only have access to other specialists, along with varying amounts of target data and training budgets. In analogous multi-task learning settings, model soups -- parameter space combinations of multiple finetuned models -- have proven successful, but existing evaluations do not consider the constraints that real-world applications pose. To this end, we design distributed-data tasks across different domains and study the usefulness of model soups when allowing for different amounts of data and training budgets. With minimal target data, greedy soups are the best option. Howeve

---

### [311] MVC-EM: Adapting Semantic Segmentation for Multi-View Consistency via LiDAR Geometry and Cross-View Self-Training

**链接**: https://arxiv.org/abs/2612.11273
**作者**: Zhijin Cao, Wenrui Ding, Zifei Zhang, Linman Wang, Guoyuan Li, Jiarong Lin
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models such as the DINO series are primarily trained on large-scale 2D image datasets (e.g., ImageNet-1K, LVD-142M). Their feature representations lack explicit 3D geometric constraints, which hinders consistent semantic predictions of the same physical object across viewpoints and limits their applicability to 3D scene perception. To address this limitation, we propose MVC-EM, a self-supervised adaptation framework based on vision-LiDAR fusion. The proposed method formulates multi-view scene adaptation as an Expectation-Maximization (EM) process. By jointly updating 3D semantic votes and 2D pseudo-labels, it alternately optimizes scene semantic estimates and model parameters to improve the consistency and accuracy of cross-view segmentation in the absence of manual annotations. Experiments on ScanNet show that MVC-EM reduces the mean cross-view projection errors by 11.1%, and improves the 2D semantic segmentation mIoU from 61.9% to 64.3%. Qualitative results on real-

---

### [312] HOST-CT: lesion-aware holistic organ-structured tokens for compact CT representations

**链接**: https://arxiv.org/abs/2612.10519
**作者**: Sebastian Ziegelmayer, Markus Graf, Fabian Drexel, Jannik L\"ubberstedt, Zeineb Ben Chaaben, Johannes Moll 等 (10 人)
**来源**: eess.IV cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models for computed tomography (CT) usually compress an examination into a single global representation, whereas clinical reading proceeds organ by organ and distinguishes lesions from unaffected tissue. Here, we present HOST-CT, an anatomy-guided encoder with 5.9 million parameters that represents each of 27 organs and tissues using a lesion token and a host token. Pretrained on 43,291 CT examinations, HOST-CT performed on par with or better than image-only foundation models one to two orders of magnitude larger across disease onset, radiological findings, survival and metastasis in two cohorts. This held when few labelled examinations were available and when no segmentation was used at inference. Averaging the organ tokens reduced performance, and an untrained network with the same organ-wise readout approached the performance of the larger models. The lesion probabilities enabled multi-organ lesion detection with an AUROC of up to 0.83, and in an oncological cohort the ho

---

### [313] SPECTOR: Spectral Tree Operator Realization for Time-Series Priors

**链接**: https://arxiv.org/abs/2612.08457
**作者**: Trang Nguyen, Mayank Jauhari, Andres Potapczynski, Kari Torkkola, Annan Yu, Michael W. Mahoney 等 (9 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models increasingly rely on synthetic data to supplement limited real-world corpora and to improve the scale and diversity of pretraining. Yet existing generators face a trade-off: compositional kernels offer rich diversity but require cubic-time covariance factorization, while fast parametric simulators scale linearly at the cost of narrower structure and weaker transfer. We introduce SPECTOR (SPECtral Tree Operator Realization), a realization compiler for compositional time-series priors that resolves this trade-off. SPECTOR treats a sum-product kernel expression as a stochastic-process program and recursively compiles its subtrees into efficient realization spaces, without materializing covariance matrices while enabling structural diversity and linear-time sampling. We formalize the semantics of this compiler through a covariance-preserving result for general realization trees, with spectral and feature-space semiring constructions providing stronger law-pres

---

### [314] Outcome-Guided Contrastive Learning for Survival Prediction from Histopathology Images

**链接**: https://arxiv.org/abs/2612.08446
**作者**: Akanimoh Adeleye, Richard R. Chen, Sina Ghandian, Sabri Mustafa Kahya, Jana Lipkova
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models (FMs) have substantially improved the performance of diagnostic AI models; however the gains in prognostic predictions have been more limited. We hypothesize that the reason for this performance gap is that FMs learn representations that discriminate well between distinct disease subtypes, but are not sensitive to different outcomes among patients with the same diagnosis. To address this, we introduce TRACE, a lightweight adapter built on top of frozen vision-language pathology FMs that learns prognostically relevant representations through outcome-guided contrastive learning. Unlike standard vision-language pathology FMs, which align diagnostic images with text describing the current image, TRACE aligns the diagnostic images with text describing patients' future outcomes. We further introduce inductive bias, postulating that patients with similar survival times should occupy similar regions in the feature space. We show that TRACE embeddings exhibit stronge

---

### [315] One Model, Every Size: Training-Free Compression with Weight Tiles as Random Points

**链接**: https://arxiv.org/abs/2612.10995
**作者**: Haoyi Yang, Simon Kohaut, Devendra Singh Dhami, Kristian Kersting
**来源**: cs.LG cs.CL
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are released in only a few sizes per family, while deployment budgets vary continuously. We show that a single pretrained model can be compressed without any training to a continuum of sizes whose quality tracks the natively trained models of its family. TileWeaver cuts every linear layer into small weight tiles, keeps the most important ones and replaces each remaining tile with a pointer to its nearest neighbour in a large pool of candidates. The method rests on one observation: trained weight tiles behave like independent Gaussian points, so the replacement error depends only on the number of candidates. A sufficiently large pool of candidate tiles therefore makes every replacement cheap, and the fraction of kept tiles sets the model size continuously. The pool can be the kept tiles themselves or be generated from a seed; the generated pool is at least as good in perplexity, stores nothing, and lets one stored model serve every size. Across diverse model families, 

---

### [316] KQE-FM: a training-free quantum foundation model for reproducible single-cell discovery

**链接**: https://arxiv.org/abs/2612.08567
**作者**: Henry Han
**来源**: cs.AI q-bio.GN q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Single-cell foundation models are pretrained on millions of cells, yet their reproducibility remains largely untested. Here we show that a foundation model for cells need not be trained at scale and should not be judged by accuracy alone. We introduce KQE-FM, a training-free quantum foundation model built from a single exact decomposition of 2,990,000 cells across 13 atlases and paired with an entanglement-free quantum encoding. When run twice on three new atlases, trained models gave inconsistent results: with Universal Cell Embeddings (UCE), 87.5% of brain nuclei lost all 15 of their nearest neighbors. In contrast, KQE-FM produced identical neighbors, clusters and markers, while achieving the highest zero-shot accuracy across all three atlases (adjusted mutual information 0.81 to 0.95). It also outperformed a trained classifier in cell-label transfer, retained its accuracy on a brain atlas using just 5% of sequencing reads, and kept cell types well separated despite outliers.

---

### [317] Transparent Earth: A Foundation Model that Speaks Darwin's Subsurface Dialects

**链接**: https://arxiv.org/abs/2612.08382
**作者**: Christopher W. Johnson, Sandro Malus\`a, Pablo Lara, Bharat Srikishan, David Coblentz, Earl Lawrence 等 (9 人)
**来源**: cs.LG physics.geo-ph
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Subsurface geoscientists regularly apply machine learning for regional or task-specific applications, however, many applications require a global- or multi-task subsurface model. While other fields have moved toward foundation models, building a single global model that can compete with specialized models on the regions and tasks they were developed for remains a challenge in subsurface geoscience. We address this challenge with Transparent Earth (TE), a global foundation model for Earth's subsurface that performs over 200 tasks. Inspired by Darwin's description of the geological record as a history written in changing dialects, TE learns to translate between the many modalities in subsurface data, providing a new approach to understanding and predicting Earth's subsurface properties. The performance of TE is demonstrated using seven different evaluations spanning geothermal energy, oceanic bathymetry, and lithology, matching or outperforming region- and task-specific models developed 

---

### [318] Pretrained Vision Transformers for Wood Microscopy via Masked Siamese Networks

**链接**: https://arxiv.org/abs/2612.11327
**作者**: Ryuji Yamaguchi, Miyuki Matsuo-Ueda, Suyako Tazuru, Shuoye Chen
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Identifying species directly from timber helps verify species declarations in international trade and supports legitimate trade. Yet no dedicated foundation model has been publicly available for light micrographs of wood. Using Masked Siamese Networks (MSN) on approximately 100,000 micrographs, we pretrained a Vision Transformer (ViT-S/16) from scratch (MSN-W) and continued pretraining its ImageNet-pretrained counterpart (MSN-G) to obtain MSN-GW. With all encoders frozen, we compared representations from both models, five general-purpose ViT-S/16 vision foundation models (MoCo v3, MAE, iBOT, MSN-G, DINOv3), and larger encoders (ViT-B/16, ViT-L/16). On XDD_015 (Kyoto University's Xylarium Digital Database), Extreme Low-Shot linear probing used one transverse micrograph per reference tree to classify micrographs from held-out trees of the same taxa. With one reference tree per taxon (73 species-level taxa), MSN-GW achieved 42.26% Top-1 and 84.88% Top-5 Balanced Accuracy. Across sizes, MS

---

### [319] Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering

**链接**: https://arxiv.org/abs/2612.08873
**作者**: Akash Das, Ishan Roy
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As foundation models scale and integrate into complex workflows, securing them against sophisticated adversarial attacks and structural jailbreaks remains a critical challenge. Traditional categorical guardrails are fundamentally insufficient, frequently collapsing under adversarial strain or enforcing a severe alignment tax that degrades the model's native reasoning capabilities. To address this, we introduce the Multi-Objective Optimization Envelope (MOE), a continuous geometric governance framework that transitions AI safety from reactive post-hoc filtering to proactive state-space steering. Utilizing Data Envelopment Analysis (DEA), we construct a convex relaxation of a foundation model's optimal reasoning-safety frontier. Our empirical evaluations demonstrate that adversarial drift---such as stealth jailbreaks and information hazards---induces a measurable structural conflict, quantifiable as a Mahalanobis-scaled Efficiency Deficit (mean $\beta=3.36$). To neutralize these vulnerab

---

### [320] Semantic Segmentation Through Aligned Generation

**链接**: https://arxiv.org/abs/2612.08380
**作者**: Francisco Caetano, Christiaan Viviers, Fons van der Sommen
**来源**: cs.CV cs.AI
**匹配关键词**: Unified Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unified models promise to combine visual perception and synthesis within a single network, yet their understanding often lags behind specialized models. We investigate this gap through semantic segmentation and semantic image synthesis, two complementary mappings between images and semantic layouts. We identify two key limitations of existing flow-based approaches: generative representations lack the spatially resolved semantics needed for dense prediction, and autoencoders trained on natural images struggle to decode segmentation masks. To address these limitations, we introduce 2Symm2Flow, a bidirectional model built on a pretrained flow transformer. Image and mask tokens share spatial coordinates and are aligned with features from a frozen vision foundation model. A lightweight segmentation decoder, jointly optimized with the transformer, enables one-step segmentation while preserving multi-step image synthesis. On CelebAMask-HQ, 2Symm2Flow achieves state-of-the-art semantic image s

---

### [321] Federated Learning vs TabPFN: Does Data Federation Still Add Value for Rare Clinical Outcomes?

**链接**: https://arxiv.org/abs/2612.08752
**作者**: Piter Nicolaas and Naman Goel
**来源**: cs.LG cs.DC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In federated learning, individual sites (such as hospitals) that each hold some data, can collaborate with one another to train a model on the data from all collaborating sites. However, federations may be costly to set up, involve residual privacy risks, and prior work also shows that not all sites may benefit from them. Recent developments in tabular foundation models such as TabPFN promise strong performance on small datasets. These foundation models are pre-trained on a massive number of synthetic datasets, and make predictions using in-context learning on real data examples provided at inference time. In this paper, we ask: to what extent can hospitals using TabPFN on their own data alone achieve the performance that federated classical models would achieve? We report the results from a systematic empirical study investigating this question. We compare local TabPFN with local and federated classical models (logistic regression and XGBoost) on four clinical datasets. To mimic rare 

---

### [322] EventFM: Zero-Shot Forecasting of What Happens When

**链接**: https://arxiv.org/abs/2612.08454
**作者**: Theodore Glavas, Ritwik Sadhu, Hanyu Zhang, Alexandra Djorno, Prateek Sasan, Zhishi Wang 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models promise train-once zero-shot forecasting, yet event forecasting remains far less developed than regular time-series forecasting. The obstacle is structural: event streams unfold as irregular occurrences in continuous time, lacking a shared grid, fixed output space, and large interoperable corpora that make regular time-series foundation models possible. Moreover, an event forecaster must predict both what happens next and when it happens, by inferring sequence-local relations among event types and arrival times. These challenges motivate EventFM, an event foundation model for sequence-level zero-shot forecasting of marked temporal point processes. EventFM's event-native architecture normalizes time within each history, constructs one candidate query for each observed mark, and jointly predicts the next mark and its conditional occurrence time. To resolve the pretraining problem, we introduce the Event Structural Simulator (EventSS), an on-the-fly synthetic prior over 

---

### [323] An EHR foundation model for clinical decision-making in intensive care

**链接**: https://arxiv.org/abs/2612.09222
**作者**: Xiao Yang, Xuejiao Zhao, Zhiqi Shen
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models pretrained on large-scale electronic health records (EHRs) can leverage patients' medical histories to support a wide range of clinical decisions. However, many existing EHR foundation models are designed for sparse longitudinal records and are poorly suited to modelling the densely recorded clinical events and rapidly evolving patient conditions in intensive care. Here we present DeepEHR, a longitudinal intensive care foundation model pretrained through self-supervised learning on HarmoICU. This harmonised dataset comprises 420,830 intensive care stays and more than 348 million clinical events from eight publicly available databases. DeepEHR employs a dual-branch architecture that groups clinical events by event type and time window, respectively. The event-type branch captures individual event-type trajectories and relationships across event types, while the time-window branch characterises short-term clinical states and their longitudinal evolution. DeepEHR achieve

---

### [324] Auditing Privacy Leakage in Tabular Foundation Model Embeddings

**链接**: https://arxiv.org/abs/2612.09163
**作者**: Xun Wang, Adam Dziedzic, Michael Backes, Franziska Boenisch
**来源**: cs.CR cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular Foundation Models (TabFMs) produce context-aware embeddings that are increasingly stored, shared, and reused for retrieval, clustering, and cross-institutional data exchange. These embeddings are often treated as privacy-preserving substitutes for raw tabular records, yet their attribute-level information content remains poorly understood. We present a systematic privacy audit of TabFM embeddings: given an embedding and varying amounts of side information, how accurately can sensitive attributes be recovered? We introduce Cascade Probing, a sequential probing method that measures recoverability while accounting for inter-attribute dependencies, significantly outperforming joint probing and optimization-based inversion baselines. Across four TabFMs (TabPFN, TabDPT, Mitra, TabICL) and ten datasets, we find that even without any side information, 65--95% of sensitive attributes can be recovered from embeddings alone. More critically, recoverability exhibits a Privacy Cliff: reveal

---

### [325] GUAVA: GUiding Adaptation to Virtually Any Modality

**链接**: https://arxiv.org/abs/2612.10961
**作者**: Michelle Li, Milan Ganai, Marco Pavone
**来源**: cs.LG cs.AI cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The physical world contains a wide range of modalities that are largely absent from foundation model pre-training, many of which may never be represented in internet-scale datasets. While modern foundation models have demonstrated increasing effectiveness in limited-data settings, it remains unclear whether these capabilities extend beyond text and images. To this end, we investigate modality onboarding, the adaptation of pre-trained models to novel input and output spaces. We specifically study how to best use the weights of a large pre-trained model to improve performance on low-data prediction challenges. Our study focuses on five such modalities: force, embodied navigation, EMG to pose, olfaction, and molecular toxicity. We systematically compare in-context, parametric, and agentic harness methods alongside specialist baselines across data budgets ranging from as few as 16 examples to full datasets. We find that leveraging the general knowledge of foundation models is not straightf

---

### [326] Social Harness: Continual Self-Improvement for Robot Social Intelligence

**链接**: https://arxiv.org/abs/2612.08766
**作者**: Dong Won Lee, Hae Won Park, Chaitanya Ahuja, Yoon Kim, Paul Pu Liang, Jon Ferguson 等 (8 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Social robots encounter diverse people, environments, and interaction contexts that cannot be fully anticipated at design time. Consequently, both the failures that emerge and the social capabilities needed to address them are often revealed only through real-world interactions. Yet, most deployed social robotic systems remain static, relying on developers to manually identify failures, diagnose their causes, and implement improvements.We introduce Social Harness, a framework that treats real-world interactions as supervision for continual self-improvement of the robot's harness (the stack that integrates foundation models with the robot's perception, context management, and action capabilities) to improve robot social intelligence. The framework records multimodal interactions, diagnoses behavioral failures, proposes harness improvements and integrates them. Counterfactual practice via experience replay compares robot behaviors under the original and modified harnesses given identical

---

### [327] Who Moved the Robot? Humanoid Datasets Remember Their Operators

**链接**: https://arxiv.org/abs/2612.08583
**作者**: Sihat Afnan, Unnat Jain, Habiba Farrukh
**来源**: cs.RO cs.AI cs.CR
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human-to-humanoid motion retargeting is the central operation in teleoperation data collection: it projects operator demonstrations onto a shared robot skeleton, discarding body-shape parameters, to produce training data for whole-body controllers and foundation models. We report a surprising property of this transform: operator movement dynamics survive retargeting. On BONES-SEED (522 operators, 142K sequences), retargeted Unitree G1 trajectories support gender classification at 96.0% and operator re-identification at 97.2% Top-1; on operators never seen during training, gender holds at 83.4% and age, height, and weight regress with median absolute error of 2.1 yr, 3.9 cm, and 5.3 kg. We introduce UNVEIL, a spatiotemporal graph convolutional network to measure and interpret this leakage. The leakage is rooted in operator-specific motion dynamics, including joint velocities and ranges of motion, and persists across activities and retargeting implementations. We take initial steps towar

---
