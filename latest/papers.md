# 📑 论文索引 - 2026-12-23

共 343 篇论文

---

### [1] FR-LoD3: Adding Fa\c{c}ade Openings to LoD2 Building Models by Multi-View Fusion and Multimodal LLM Review

**链接**: https://arxiv.org/abs/2612.32417
**作者**: Lin Chen
**来源**: cs.CV
**匹配关键词**: LLM, Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 8.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many building-level analyses, such as renovation planning and daylight assessment, need the windows and doors of the fa\c{c}ades, which LoD2 city models do not contain. This paper presents FR-LoD3 (Fusion and Review), which adds openings to a LoD2 model reconstructed using building footprint and aerial laser scanning data. A zero-shot open-set detector finds openings on rectified views of each wall and on the original images of these views; each detection is corrected for the parallax of its view, and the detections are fused by a vote in which each view counts only where it sees the wall. A multimodal large language model (MLLM) then reviews the openings of the whole building on nadir, oblique and rectified images and returns typed edits, such as deleting an opening or adding one like an existing one. Deterministic code checks each edit and computes the 3D geometry of every added or changed opening; the MLLM outputs no image coordinates or 3D geometry. To evaluate the method, openings

---

### [2] Training-Free Multimodal Large Language Model Orchestration

**链接**: https://arxiv.org/abs/2508.10016
**作者**: Tianyu Xie, Yuexiao Ma, Yuhang Wu, Wang Chen, Jiayi Ji, Tat-Seng Chua 等 (7 人)
**来源**: cs.CL
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [3] MLLM-guided Visible-Event Moving Object Detection with Motion-Discriminative Learning

**链接**: https://arxiv.org/abs/2612.34218
**作者**: Qianjun Zhang, Jie Liao, Hao Zhou, Wanan Liu, Donghai Zhai, Xu Zhang 等 (9 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Compared with conventional object detection, moving object detection (MOD) requires distinguishing moving targets from stationary objects, which often appear as confusing distractors. Existing MOD methods primarily focus on visible-event feature fusion, while overlooking motion-discriminative representations, leading to false detections of stationary objects. To address these challenges, we propose MotionDet, a multimodal large language model (MLLM)-guided visible-event moving object detection framework. MotionDet adopts a dual-branch Deformable Detection Transformer (Deformable DETR) to independently process visible and event streams, followed by lightweight feature fusion for detection. Specifically, we leverage the semantic knowledge and visual grounding capabilities of MLLMs to generate informative modality-specific object queries, providing semantically guided initialization for DETR. To further enhance motion discrimination, we introduce a Motion-Discriminative Learning (MDL) mod

---

### [4] SEAR-VLM: Semantic Embedding for Any Region Learned with Structured MLLM Annotations

**链接**: https://arxiv.org/abs/2612.35003
**作者**: Klara Janouskova, Zuzana Moravcikova, Nikita Kisel, Jiri Matas
**来源**: cs.CV
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce SEAR-VLM, which turns a pretrained vision-language model (VLM) into a region encoder by conditioning its pooling head on the query region. Each image is encoded once, after which the supplied boxes or masks restrict pooling attention over its cached patch tokens to produce embeddings in the pretrained image-text space. To supply its supervision, we introduce STructured Region Annotations single Pass (STRAP) dataset. A single pass of an open-weight multimodal large language model (MLLM) returns a machine-readable record that jointly localizes and describes the objects in each image, avoiding multi-stage annotation pipelines. We annotate 2M web images with no human labels. When finetuning only the pooling head, SEAR-SigLIP2 improves over the frozen SigLIP2 readout on five fine-grained benchmarks by 15.2 percentage points on average and by 11.8 percentage points on seven open-vocabulary region-recognition benchmarks. We also apply SEAR-VLM to DINOv3 and CLIP, outperforming al

---

### [5] GenRA: End-to-end Framework for LLM-Driven Animation of Rigged 3D Models

**链接**: https://arxiv.org/abs/2612.31658
**作者**: Andrii Yaroshevych, Pavlo Kryven, Mariya Hirna and Maksym Shamrai
**来源**: cs.GR cs.CV
**匹配关键词**: LLM, Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Animating arbitrary rigged 3D assets remains labor-intensive, while existing generative methods rarely provide asset compatibility, language-based control, iterative refinement, or preservation of production assets. We present GenRA, an end-to-end framework for generating and editing skeletal animations on user-provided assets. GenRA conditions a multimodal large language model on the rig hierarchy and bind pose, multiview renders, natural-language instructions, and optional motion demonstrations compactly represented through keyframe decimation. The model predicts sparse joint-transformation keyframes, which are converted into smooth animation curves and authored into the original asset without modifying its geometry, skinning, or rig hierarchy. GenRA requires neither task-specific training nor retargeting and supports zero- and few-shot generation with localized, compositional, temporal, and quantitative refinements. Across 1,080 blind judgments on 40 diverse assets, GenRA achieves a

---

### [6] FRAAC: A French Multimodal Large Language Model and Dataset forPictogram-Based Augmentative and Alternative Communication

**链接**: https://arxiv.org/abs/2611.20094
**作者**: Alexandre Audibert, Fran\c{c}ois Portet, Benoit Favre, Maja Jonck Hjuler
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 7.0
**数据来源**: arXiv CS Mailing

---

### [7] NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage

**链接**: https://arxiv.org/abs/2612.33383
**作者**: Benjamin Reidys, Shaobo Li, Yirui Eric Zhou, Jian Huang
**来源**: cs.OS cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As the large language model (LLM) inference has been increasing its context window to improve the service quality, it causes context memory explosion. To overcome this challenge, the industry recently proposed a context memory storage architecture upon SmartNIC-managed JBOF (S-JBOF), which expands the memory of compute nodes with scalable remote storage via networking technologies like RDMA. However, managing the context of LLM inference across the tiered memory/storage stack (i.e., GPU memory, CPU memory, and JBOF) is not easy, it requires scalable context management and fast token retrieval. In this paper, we develop NexKV, an end-to-end context memory storage system based on the SmartNIC-managed JBOF architecture. NexKV utilizes SmartNIC to manage context segments on the flash array in JBOF. To best utilize the precious hardware resources on SmartNIC, NexKV proposes a new indexing scheme that combines a radix tree with hash tables, which can achieve both fast lookup and space effici

---

### [8] Learning to Scale at Test Time: RL from LLM Feedback Loops

**链接**: https://arxiv.org/abs/2612.32382
**作者**: Hong Lu, Tinghong Chen, Jiazheng Li, Shusheng Xu, Tongkai Yang, Hongzhou Lin 等 (7 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Test-time scaling improves large language model reasoning by allowing models to explore, revise, and aggregate multiple attempts. Reinforcement learning (RL) offers a way to develop these capabilities, but training on extensive interaction trajectories can be costly, and the value of different training data remains poorly understood. In this work, we investigate how to select useful RL contexts and learn from offline solution attempts and feedback. We construct a dataset of 200K offline trajectories by iteratively generating solutions and feedback for 6K mathematics problems. Through extensive post-training experiments on this dataset, we identify how solution diversity and loop count affect the usefulness of RL contexts, and show that training on a single solution-feedback pair transfers effectively to multi-branch aggregation at inference. To put these findings into practice, we select trajectories from the latest revision round that satisfy accuracy and diversity constraints for eac

---

### [9] AgentCore RL Toolkit: Scalable and Portable Reinforcement Learning for Long-Horizon LLM Agents

**链接**: https://arxiv.org/abs/2612.31645
**作者**: Yuzhe Lu, Like Hui, Youzhi Luo, Linbo Liu, Siheng Xiong, Yawei Wang 等 (10 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon large language model (LLM) agents need environments that preserve state during long I/O waits and provide strong isolation to prevent their actions from affecting other workloads. Amazon Bedrock AgentCore Runtime meets these needs through isolated, serverless microVM sessions, while scaling CPU to zero during I/O-only waits and reclaiming idle memory. To enable model customization for agents running on this execution foundation, we present AgentCore RL Toolkit (ART), an open-source toolkit for scalable and portable agentic reinforcement learning (RL). ART's server and rollout SDK coordinate long-running agent executions, while a shared rollout gateway captures token-level training trajectories and connects the same agent to different training frameworks and APIs. Users can therefore train existing agents on their chosen infrastructure while retaining their prompts, tools, and control flow. Across six industry and research applications, including code migration, automotive 

---

### [10] Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents

**链接**: https://arxiv.org/abs/2612.34056
**作者**: Jinying Xiao, Bin Ji, Xiaopeng Li, Jianling Li, Xiaodong Liu, Jun Ma 等 (7 人)
**来源**: cs.CL cs.IR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term LLM agents should recover and combine evidence distributed across extended interaction histories. Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories. However, these operations can weaken cross topic associations and fail to preserve temporal or entity connections, leaving multi-step queries with incomplete evidence chains. We propose Super-Mem, a structure-preserving framework for memory parsing, organization, and retrieval. Super-Mem first fuses overlapping text regions into coherent memory units. Then, it applies uncertainty-aware overlapping assignment to retain ambiguous memories in a limited number of related clusters, followed by constrained cluster integration that preserves essential contextual and evidential information. To quantify structural changes introduced by compression, we develop the Structural Fidelity Score, which compares cluster transition patterns before and after integration. During retrieval, S

---

### [11] Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model

**链接**: https://arxiv.org/abs/2612.34746
**作者**: Zihao Wang, Chuanyi Zhang, Wenxin Fang, Junming Zhang
**来源**: cs.CV cs.RO
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent third-person imitation methods for multi-stage robot manipulation often rely on paired demonstrator and robot data, which are costly to collect for each new demonstrator and camera. While a multimodal large language model (MLLM) can generate a language plan from the demonstration video without such data, the plan lacks the precise positions needed to distinguish similar objects and to determine where each object is placed. To address both of these limitations, we propose the Semantic-Stage Bridged World Model (SSB-WM), a framework that imitates a task from a single demonstration video by reproducing the state change of each manipulation stage. At the core of SSB-WM is a stage-level world model that imagines the robot's scene after each state change. The imagined scene serves as the subgoal of a goal-conditioned policy. Since the world model needs nothing from the video except the state changes, SSB-WM is trained only on the robot's own data and requires no paired data. We furthe

---

### [12] Rationalizing Large Language Model Bargaining Behavior via the Geometry of Equilibrium-Compatible Preferences

**链接**: https://arxiv.org/abs/2612.35288
**作者**: Zheng Zhang and Yu Chen
**来源**: cs.GT cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Which contract valuations could explain every choice a large language model (LLM) makes when bargaining for a principal? We retain all valuations under which one subgame perfect equilibrium supports the agent's choices. With the rules and the opponent's valuations fixed, this set is a finite union of convex cones. We locate the first decision that excludes the principal's valuations, measure the smallest change in their relative values and test whether revising one contract value suffices. We study six configurations in 3,036 negotiations, supplemented by 330 controls and 660 extension games. When delay cost 20% per round, DS-pro and GPT-mid each settled immediately in 40 of 44 settings. The principal's valuations explained 38 full opener records for DS-pro and 22 for GPT-mid. At a discount factor of 0.90, all 529 first counteroffers to DS-chat would have improved on the rejected offer if accepted immediately. Yet 267 asked for less than the responder could secure in the candidate game

---

### [13] Delay, Detect, or Mislead? What Cyber Deception Does to Attacks by LLM Agents

**链接**: https://arxiv.org/abs/2612.32096
**作者**: Khalid Alasiri, Puda Zhao, Adil Ahmad, Rakibul Hasan
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can now carry out cyber attacks autonomously. Cyber deception, which plants decoys on the target, has been proposed to delay, detect, and mislead them. Prior studies use decoys that are the same on every target, and they do not report what the agent does with a decoy during a full attack. We measure this for two kinds of decoy: a static decoy, which is general and placed where an attacker looks first, and a dynamic decoy, which is built from the objects of the attack and placed along its path. We build fifteen attack tasks in which every path to the goal is known, and run three open-weight models on each task without deception and with each decoy, with three attacker personas, and with a warning that deception may be present, totaling 675 runs. The decoys did not keep the agents from the goal, but they lowered success, which we count only when the agent reached the goal without using the decoy first: from 81% without deception to 73% with the static de

---

### [14] PeerCoT: Structured Multi-Agent Chain-of-Thought Collaboration for Error Localization in LLM Reasoning

**链接**: https://arxiv.org/abs/2612.32906
**作者**: Isha Chaturvedi, Rhys Llewellyn-Jones, Sage Rain Schaffer
**来源**: cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Language Model (LLM) agents exhibit emergent reasoning abilities through debate, critique, and self-reflection. However, most multi-agent systems only exchange final outputs between agents, which limits transparency and hinders the ability to diagnose and improve reasoning processes. PeerCoT introduces a structured and symmetric Chain-of-Thought (CoT) exchange protocol. In this system, peer agents transparently share reasoning traces, provide labeled critiques, and perform minimal-edit revisions before aggregation. This structure enables explicit measurement of process-level error-type identification, called Error Localization Success (ELS), within an agent's reasoning. We introduce and release AQUA-RAT-Corrupted and GSM8K-Corrupted, structured benchmarks synthetically designed to evaluate error localization and correction in multi-agent reasoning. PeerCoT achieves 64.1% accuracy in AQUA-RAT-Corrupted and 53.15% in GSM8K-Corrupted. PeerCoT maintains competitive accuracy and trans

---

### [15] AgenticDTCO: LLM-Guided Design-Technology Co-Optimization with Partial Cell Characterization and In-Loop Instance-Level Vt Assignment

**链接**: https://arxiv.org/abs/2612.34201
**作者**: Guoyao Cheng, Baokang Peng, Lining Zhang, Runsheng Wang
**来源**: cs.AR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Design-technology co-optimization (DTCO) improves system power and performance, but each technology setting requires a costly cell-to-system EDA evaluation. Existing searches select candidates and allocate budgets by preset rules and defer threshold voltage ($V_{\mathrm{t}}$) assignment until after the technology search, so they cannot follow the results as they arrive. We therefore present AgenticDTCO, in which a large language model controller decides in every round which candidates to probe, which cell libraries to complete, and which designs to evaluate. It combines partial cell characterization with in-loop instance-level $V_{\mathrm{t}}$ (iVt) assignment. Partial cell characterization corrects the predictions of a candidate before its library is completed, reducing the power and period prediction errors from 1.60% and 1.14% to below 0.2%. In-loop iVt assignment lets variants of evaluated designs compete with new technology settings, so that mixed-$V_{\mathrm{t}}$ results guide ca

---

### [16] LLM Agents Can Beat Commercial EDA Tool from Scratch

**链接**: https://arxiv.org/abs/2612.35488
**作者**: Ming Chen, Chengrui Gao, Rong-Xi Tan, Peng Xie, Ruo-Tong Chen, Xi Lin 等 (10 人)
**来源**: cs.LG cs.AI cs.CE cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms from scratch without existing EDA engines. To our knowledge, we are the first to show that the resulting tools can outperform both OpenROAD and a leading commercial flow. (1) Surpassing existing EDA tools. Guided solely by PPA and verification feedback, GPT-6.3-Astra develops separate C++ tools for seven RISC-V designs at 45 nm and 7 nm, outperforming both baselines on all five PPA metrics with zero DRC and DRV violations. Our tools meet setup timing in 12 of 14 cases, compared with 10 for the commercial flow. (2) Cross-stage co-optimization. Building the tool in a single codebase allows the agent to jointly optimize placement and routing for each design. (3) Recursive self-improvement and transfer. Across fiv

---

### [17] Could a large language model have reached the podium of the International Timetabling Competition 2021? Short answer: almost

**链接**: https://arxiv.org/abs/2612.33763
**作者**: Roberto Maria Rosati
**来源**: cs.AI math.OC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We investigate whether a large language model (LLM), working as a coding agent with limited human supervision, can design a competitive solver for the sports timetabling problem of the International Timetabling Competition 2021 (ITC2021), a hard combinatorial optimization problem. In our main experiment, an agent designed and implemented a solver under the same conditions as the competition participants. Evaluated on the 45 ITC2021 instances, it would rank fourth with the budget chosen by the agent, and third or second with the longer runs decided by us. We repeated the experiment with a second agent that had access to the literature that followed the competition and to additional training instances, but this did not result in a better solver. Both solvers recombine known methods, without producing novel ideas, yet the study shows that a non-expert could reach the podium of a competition using an LLM to design and implement a solver. We found three new all-time best known solutions on 

---

### [18] Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput

**链接**: https://arxiv.org/abs/2612.31832
**作者**: Sicheng Zhao
**来源**: cs.AI cs.AR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can now write GPU kernels that beat vendor libraries on isolated benchmarks, but a kernel that is faster in its harness is not necessarily faster inside a serving engine. While building this system, we saw kernels that were 1.10 times faster in the harness cut end-to-end throughput by 55%, because one instruction form made the driver reserve 3 GiB of memory that would otherwise have held the KV cache. We present Assay, a system that raises the offline generation throughput of a model served by vLLM on one GPU and is designed to run unsupervised for weeks. Assay follows one rule: agents propose, code disposes. LLM agents choose what to try and produce candidates, kernels through an agentic evolutionary search and engine changes through a sandboxed optimizer agent, while deterministic code makes every measurement and every acceptance decision. Assay translates an end-to-end target into a time-weighted kernel speedup objective and validates candidates in 

---

### [19] OrdersLab: Proactive and Self-Evolving LLM Agents for Long-Horizon Social Evolution

**链接**: https://arxiv.org/abs/2612.32086
**作者**: Xian Gao, Ying Zhang
**来源**: cs.MA cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) multi-agent simulations enable computational study of emergent norms, division of labor, and spontaneous order, yet existing sandboxes stall over long horizons due to reactive loops, confounded memories, and text-only evaluation. We introduce OrdersLab, a multi-generational social evolution framework inside an institutionally sparse world combining a continuous local-priority Proactive Drive, a Strategy Playbook using recency-weighted additive ridge ALS and residual UCB pruning, and a physical-event-gated five-stage OrderObserver. This testbed supports controlled computational tests of Hayek's dispersed-knowledge and selection coupling alongside the Olson--Ostrom public-goods threshold. On a 50-seed confounded benchmark, ALS lifts strategy rank recovery from $-0.585$ to $+0.798$ while UCB retires $97.0\%$ of weak tactics. Against three reproduced sandboxes on log-derived metrics, OrdersLab leads in action breadth (48--49 types) and division of labor (JSD $0.3

---

### [20] Ask the LLM Again or Ask Someone Else? How Repeated Failures of Large Language Models Change the Value of Human Review

**链接**: https://arxiv.org/abs/2612.32959
**作者**: Zihan Chen, Di Mu
**来源**: cs.HC cs.AI cs.CL cs.CY
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a large language model (LLM) gives a wrong answer, the usual fix is to ask it again. Self-consistency, voting and retries rest on repeated calls to one model, often in place of human review. Research on human-AI complementarity shows that a person who is less accurate than an AI can still add value. We ask how much a person adds once the AI has failed. Repeated calls to one model make correlated errors, so a question the model got wrong once is likely to defeat it again. Whether a human in the loop does better depends on why the question is hard: hard for everyone, or hard for this model as it was prompted. We study ChatBench (396 questions answered by 643 people, GPT-4o and Llama-3.1-8B), a wisdom-of-crowds game, and six open models. On a fresh question GPT-4o is right 87.0% of the time and a random person 58.7%. After one wrong GPT-4o answer, another call is right 20.8% of the time and a person 51.1%. After three, the figures are 7.4% and 55.9%. In mathematics another call and a

---

### [21] Mix Merge: Improving LLM Pre-Training by Merging Across Data Mixtures

**链接**: https://arxiv.org/abs/2612.34421
**作者**: Bing Liu, Zihang Zeng, Zhehao Huang, Limin Lu, Xiaowen Jiang, Kunlong Chen 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In large language model (LLM) pre-training, model merging offers a horizon-free alternative to learning-rate decay without fixing the training length in advance, with most existing studies focusing on merging checkpoints trained on the same dataset. In practice, however, large-scale pre-training often trains multiple late-stage runs from a shared checkpoint with slightly different data mixtures, and typically only the best-performing run is selected while the remaining ones are discarded. In this paper, we show that these runs need not be discarded: merging checkpoints across nearby data mixtures gives a stronger base model. We call this method Mix Merge, a simple weight-averaging strategy that combines periodic checkpoints across runs with no extra training cost. On Ling-3.0-flash, a 124B Mixture-of-Experts (MoE) model, this approach beats single-run averaging even under the same total training tokens and improves further when combining complete runs; comparison with Ling-3.0-tiny (7.

---

### [22] CoCoTab: Learning Column Correlations to Fine-Tune Tabular Foundation Models for Insurance Classification

**链接**: https://arxiv.org/abs/2612.34981
**作者**: Binqing Wu, Wanghui Qiu, Xinyi Fu, Tianyi Zheng, Xiaobo Qin, Yu Cheng 等 (8 人)
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models, LLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent tabular foundation models (TFMs) have achieved strong zero-shot performance on public benchmarks for tabular classification. This capability makes them particularly attractive for insurance applications, where many core tasks can be framed as tabular classification problems, but high-quality and task-specific labels are often scarce. Despite this promise, their effectiveness often deteriorates on real-world insurance datasets. One important reason is that insurance tables encode domain-specific correlations among columns that can differ substantially from the synthetic causal structures used to generate the pretraining data. To address this limitation, we propose \textbf{CoCoTab}, a fine-tuning framework that captures pairwise and higher-order structural priors from semantic and statistical cues and injects them into pretrained TFMs. CoCoTab introduces (1) an LLM-driven consensus hypergraph to model higher-order semantic correlations through column profiling and consensus groupi

---

### [23] ClarifyVA: Uncertainty-Aware Proactive Clarification for Human-LLM Agent Collaborative Visual Analytics

**链接**: https://arxiv.org/abs/2612.34785
**作者**: Yuheng Zhao, Xinhang Xie, Yicheng Gao, Tongyu Wu, Jielin Feng, Yu Zhang 等 (7 人)
**来源**: cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly support visual analytics by generating data processing, statistical analysis, and visualization workflows from natural-language queries. However, ambiguous queries can produce plausible workflows that misalign with users' latent intent, requiring costly post-hoc correction. Preventing such misalignment requires agents to identify consequential ambiguity before execution while avoiding unnecessary interruptions. We introduce ClarifyVA, an uncertainty-aware proactive clarification framework for agentic visual analytics that uses a decision-theoretic method for determining what and whether to clarify. ClarifyVA approximates uncertainty about users' latent analytical intent through a belief distribution over generated candidate plans and identifies key divergent decision dimensions among plans. It selects clarification questions by balancing their expected value of clarification against interaction cost to decide whether and what to clarify. U

---

### [24] Local Hire, Global Model: A Cross-National Conjoint Experiment on Applicant Identity and Recruiter Instructions in LLM-Assisted Screening

**链接**: https://arxiv.org/abs/2612.32343
**作者**: Mirza Samad Ahmed Baig, Syeda Anshrah Gillani, Asher Ali IkramUllah
**来源**: cs.CL cs.AI cs.CY cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A recruiter who asks a large language model whom to interview also tells it what to look for. We ran a randomized choice-based conjoint experiment in which a model, acting as a screening assistant, chose one of five synthetic applicants in four labour markets (United States, Germany, Saudi Arabia, Pakistan). Qualifications, gender, origin and list position were randomized, and so was the recruiter's instruction: a neutral request, a request to give underrepresented applicants a chance, or a request to prefer local talent. The design and analysis were fixed before data collection. In the confirmatory panel of five open-weight models (48,600 choices), skills decided most choices. Under the neutral instruction the majority group had no detectable advantage in three markets, but Saudi nationals were favoured by 8 percentage points. The diversity instruction lowered the majority effect by 9 to 14 points in all four markets. The local-talent instruction raised the Saudi advantage to 26 point

---

### [25] PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies

**链接**: https://arxiv.org/abs/2612.32569
**作者**: Mengxiao Wang, Nitesh Saxena
**来源**: cs.CR cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) assistants now read the user's Gmail, summarize it and draft replies. Prior work treats the risk as prompt injection, in which an email carries an instruction that hijacks the assistant, and defenses detect or demote such instructions. However, the assistant does not read the email that the user sees, and an email that asks for nothing can still mislead it. In this paper, we present PhantomMail, two attacks that carry no instruction: a false fact hidden in invisible HTML, and a reply that an outsider places inside a colleague's conversation. Both depend on a gap that we measured in email connectors. Every commercial Gmail connector we tested and 82% of 51 open-source connectors pass the model text that the user cannot see. GPT-, Claude- and Gemini-based assistants followed an injected instruction in only 1 of 21 runs, yet reported a hidden meeting change as fact in 18 of them. After the user asked for details such as where to pay, three models gave the attack

---

### [26] Conditional Gains from Large Language Model Responses in Estimating Depressive Symptoms among Older Adults

**链接**: https://arxiv.org/abs/2612.34799
**作者**: Namwoo Kim, Yoonjin Yoon
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As populations age, understanding how depressive symptoms vary across demographic subgroups is increasingly important for public health planning, yet collecting sufficient survey data remains costly and time-consuming. We examined whether and under what conditions large language model (LLM)-generated responses are useful as predictors in survey-based estimation. Using a large health survey of older adults in Korea, we generated PHQ-9 responses from individual demographic and health profiles and evaluated models fitted to repeatedly drawn survey samples against distributions observed in the full dataset. Despite substantial biases in generated responses, their use as predictors reduced estimation errors, although the magnitude of these reductions varied across estimation methods and diminished with increasing sample size. When fitted to the observed responses of 200 sampled respondents, a model using LLM-derived predictors yielded 26.6\% lower mean absolute error in prevalence estimatio

---

### [27] Small First, Large on Demand: Real-Time Formula Recognition with a Multimodal LLM Cascade

**链接**: https://arxiv.org/abs/2612.32425
**作者**: Wei Zhuo
**来源**: cs.CV
**匹配关键词**: LLM, MLLM
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Converting screenshots or photographs of typeset and handwritten formulas into editable LaTeX on personal devices demands sub-second latency on laptop CPUs without sending images off device, alongside high accuracy across varied typography and handwriting. We present screen2tex, a local formula recognition system built around a confidence-routed cascade. Every input runs first on the CPU through a compact quantized encoder-decoder student model with verified blockwise parallel decoding, a repetition guard, and integrated LaTeX syntax repair. On desktops with a local GPU, a calibrated confidence estimator selectively escalates uncertain predictions to an on-device multimodal LLM (MLLM) teacher under a fixed latency deadline. Rather than relying on teacher distillation, both models train directly on ground-truth labels from a unified offline data engine spanning synthetic browser and slide renderings, real scientific page crops localized via paired standard and color-coded compilations, 

---

### [28] Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents

**链接**: https://arxiv.org/abs/2612.34363
**作者**: Zixuan Chen, Haiping Wang, Yuxin Qi, Zirui Wan, Hao Wang, Hao Mei
**来源**: cs.DC cs.AI cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent large language model (LLM) services often share long contexts from one specialized model to another. Recomputing the receiver's key-value (KV) cache repeats prefix work, but existing state-of-the-art migration methods repair the cache only on the receiver and leave sender compute idle. We present \solution, which co-schedules sender compute, network transfer, and receiver compute to achieve high-performance KV cache migration. At each layer, \solution chooses direct KV reuse, sender-side projection, receiver-side projection, or receiver recomputation. Cache-Ready Operation Selection and Scheduling (CROSS) profiles unsafe choices, searches route assignments using measured costs, and validates complete plans end to end against a task-score gate. It returns the minimum-latency validated plan within the screened space under the profiled cost model. We implement \solution on vLLM and evaluate it on a two-node cluster with 16 A100-80GB GPUs using nine model pairs from 0.5B to 70B

---

### [29] MUUNE: Towards Fine-Grained Full-Song Music Retrieval with Multimodal Large Language Models

**链接**: https://arxiv.org/abs/2612.33049
**作者**: Zhancheng Guo (1 and 2), Congren Dai (1 and 2), Shangda Wu, Jianhuai Hu (1 and 2), Jiafeng Liu (1), Danni Zhao (1) 等 (10 人)
**来源**: cs.SD cs.AI
**匹配关键词**: Large Language Model, MLLM, Multimodal Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Music retrieval requires correspondence between complete songs and diverse linguistic expressions, together with recognition of multiple levels of musical attributes, including style, instrumentation, vocals and music theory. Existing methods make substantial progress in short-clip alignment, but preserving full-song detail, understanding complex queries and constructing high-quality supervision remain key challenges. We present MUUNE (MUsic UNderstanding Embedding), which combines music-text data construction, music knowledge adaptation and unified representation learning with a multimodal large language model (MLLM). Audio language models and music information retrieval tools provide structured metadata for multi-view retrieval supervision and atomic counterfactual evaluation. MUUNE adapts a pretrained audio language model into a Music Reasoner and learns shared music-text representations supporting inputs of up to 300 seconds. MUUNE-EH with Music-Meta-of-Thought (MMOT) exceeds all c

---

### [30] Loud Alarms, Missed Bugs: How Expert Personas and Prompt Framing Skew LLM Vulnerability Detection

**链接**: https://arxiv.org/abs/2612.31867
**作者**: Yang Lu, Wujie Xiong, Rabimba Karanjai, David Yu, Ivan Homoliak, Lei Xu 等 (8 人)
**来源**: cs.SE cs.AI cs.CR
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) code reviewers rely on prompts that specify how to review code and when to raise concerns. Yet evaluations rarely disclose these prompts. Verdict-level scoring also conflates how often a reviewer raises an alert (alert propensity) with whether it identifies the actual defect (defect identification). We measure defect identification using a method validated against blinded human raters. We evaluate LLM reviewers on 540 C/C++ functions using nine authored prompts that vary persona, review procedure, and disposition, and on a 200-function subset using eleven prompts collected from deployed tools and publications. We report three main findings. First, verdict-level scoring can reward alerts that miss the labeled defect. For example, the static analyzer cppcheck flags 69.9% of vulnerable functions but identifies the labeled defect in none. Second, prompts primarily affect alert propensity. Across the nine authored prompts, three 7-8B LLM reviewers flag 31.7-76.1% 

---

### [31] SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity

**链接**: https://arxiv.org/abs/2612.32668
**作者**: Yufan Du, Yuhang Du, Chengxuan Wang, Zishen Wan, Shan Yu, Xuanfei Ren 等 (10 人)
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) with multi-step agentic workflows can solve increasingly complex applications, but often incur high inference costs and long job completion times (JCT). Neither more nor less computation is always better: the appropriate workflow and model selection depend on task complexity, model capabilities, costs, and latencies that vary with load. Existing approaches typically optimize workflows for task quality and LLM serving for latency or cost separately. Recent efforts have begun to bridge this gap but rely on pre-collected quality and performance profiles, which cannot capture every task and changing serving states. We present \textsc{SymbioSys}, a reasoning-guided LLM serving system that leverages LLMs' task understanding and reusable execution experience to jointly adapt workflows and model selection to task requirements and available resources. By learning this experience offline, \textsc{SymbioSys} enables lightweight online adaptation without repeated onlin

---

### [32] Co-Founding with AI: A Longitudinal Study of LLM-Supported Entrepreneurial Decision Making During E-Commerce Launch

**链接**: https://arxiv.org/abs/2612.33059
**作者**: Po-Ming Law, Junze Li, Weizhi Li, Arpit Narechania
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models are becoming ongoing partners in entrepreneurial work, yet little is known about how entrepreneurs make decisions with them over time. We conducted a 90-day diary study with 15 experienced e-commerce entrepreneurs who launched new e-commerce ventures with an AI co-founder. Our findings characterize the decisions entrepreneurs made, the resources that informed those decisions, when they retained or delegated decision authority, and how decision-making work was divided between entrepreneur and AI. Building on these findings, we identify challenges in automating entrepreneurial decision making, including physical understanding, social capital and participation, missing context, and risks involving reputation, money, and personal values. We propose a design space of agentic e-commerce systems along two dimensions: degree of automation and business focus. The design space highlights challenges and research opportunities across founder-focused vs product-focused venture

---

### [33] Should We Let the LLM Decide? Diagnosing How Model Priors Bias Annotations and Downstream Estimates

**链接**: https://arxiv.org/abs/2612.33457
**作者**: Joan C. Timoneda
**来源**: cs.CL cs.CY stat.CO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Social scientists are converging on decoder-only LLM methods for text classification through prompting or QLoRA fine-tuning. Yet encoders still outperform decoders on many tasks, and recent work shows that errors across model families are structurally different, affecting both measurement and downstream bias. To explore these error structures, I introduce an encoder-decoder bridge that connects a frozen bidirectional encoder to a frozen decoder via a small trained projection. While the bridge performs on par with a fine-tuned encoder and a QLoRA-fine-tuned decoder, its key benefit is to decompose LLM annotation error: by removing or replacing each of the bridge's components and comparing them to base model annotations, we can separate the role of model priors and text difficulty in LLM labeling errors. I use datasets on political nostalgia, COVID-19 misinformation, Supreme Court opinions, and party civility and produce three main findings. First, pattern knowledge from pretraining help

---

### [34] From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

**链接**: https://arxiv.org/abs/2612.33053
**作者**: Ruishan Fang, Xin Ye, Huaisheng Zhu, Bowen Ding, Jingang Wang, Zhengyu Chen 等 (7 人)
**来源**: cs.AI cs.SE
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and structured feedback to iteratively modify agent systems, they typically lack an intermediate behavioral specification that separates what the agent should do from how the harness realizes it. Such a specification should capture desired behaviors, applicable contexts, and boundary constraints while remaining independent of specific harness implementations. We propose rubric-guided harness evolution (RHE), which introduces behavioral rubrics as an implementation-agnostic interface between execution evidence and harness modifications. By decoupling behavioral objectives from conc

---

### [35] More Data, Better Judge? Interactive Synthetic Data Generation for LLM-as-a-Judge Criteria Refinement Under Data Scarcity

**链接**: https://arxiv.org/abs/2511.04478
**作者**: Hyo Jin Do, Zahra Ashktorab, Jasmina Gajcin, Erik Miehling, Mart\'in Santill\'an Cooper, Qian Pan 等 (8 人)
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [36] Holding the Ground: Context-Grounded, Closed-Loop LLM Orchestration of Endpoint Security Through AI-Free Agents

**链接**: https://arxiv.org/abs/2612.31458
**作者**: Daniel Kwaku Ntiamoah Addai, Samuel Teming Amoako, Kingsley Albert Egyir
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [37] FRAAC-v2: An Open Speech-Enabled French Multimodal LLM and Dataset for Pictogram-Based AAC

**链接**: https://arxiv.org/abs/2612.32197
**作者**: Alexandre Audibert, Fran\c{c}ois Portet
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pictogram-based Augmentative and Alternative Communication (AAC) supports people with complex communication needs, yet open models and datasets for French remain scarce. Our previous work, FRAAC, showed that RAPS, which combines rule-based methods with LLMs, produces text-pictogram annotations close to human ones. However, its main pre-training corpus and model could not be released due to licensing restrictions, and the model could not take speech as input. In this work, we address both limitations. We build a new training corpus of about 1.9 million examples from openly licensed sources and train \panta, a fully open-source multimodal model that translates between speech, text and pictograms and answers questions asked in any of these modalities. Finally, to further improve pictogram generation quality, we investigate a reinforcement learning approach for both speech and pictogram generation, and show that it yields improvements in both cases. The resulting model matches our previous

---

### [38] Validating LLM Occupant Agents Against Measured Behavior, Load, and Dynamic-Pricing Demand Response

**链接**: https://arxiv.org/abs/2612.33173
**作者**: Wooyoung Jung
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) offer a promising way to simulate occupant behavior, a long-standing challenge in building energy modeling. However, existing LLM occupant agents are grounded in small or hand-authored persona samples and are rarely validated against independently measured behavior and energy. This study validates an LLM occupant agent that separates routine from reasoning. The routine comes from the American Time Use Survey (ATUS), and the LLM decides how the occupant acts on it given a comfort preference and an electricity price. Because the routine is blind to price, any price response comes from the LLM. The routine was tested against annotated activities in 30 smart homes and metered cooking load in 19 homes, and the price response of three LLMs was tested against a residential dynamic-pricing trial. Replayed ATUS diaries with day-to-day variation matched measured activity more closely than a fixed schedule (Kullback-Leibler (KL) divergence 0.23 vs. 0.38). Activities s

---

### [39] LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression

**链接**: https://arxiv.org/abs/2612.32834
**作者**: Shang Wang
**来源**: cs.CL cs.AI cs.LG cs.NE
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped, executed once, or iterated via controlled loops. This approach effectively decouples effective model depth from parameter count, allowing compressed models to maintain high reasoning capacity. To navigate the vast combinatorial search space, we introduce a hybrid evolutionary strategy enhanced by a Multi-Tier Population Initialization mechanism, which stratifies the search start-point using cross-model elite transfer, structural priors, and Wanda score importance estimation. Extensive experime

---

### [40] DeskEval-Slides: A Production-Aligned, Fine-Grained Benchmark for AI Presentation Generation

**链接**: https://arxiv.org/abs/2612.31455
**作者**: Jiaxin Hong, Jian Hu, Kehan Wang, Yanpei Guo, Xinhao Zhong, Qianyu Li 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly used in office workflows, where generating reliable and usable artifacts is essential. Presentation generation exemplifies this challenge, yet its evaluation remains difficult. Existing benchmarks assess multiple quality dimensions, but aggregate scores can obscure capability-specific failures, while basic validity checks offer limited differentiation among stronger systems. We introduce DeskEval-Slides, a production-aligned benchmark comprising 192 full-deck generation tasks across eight application domains, balancing alignment with real-world request distributions and diverse capability coverage. To enable fine-grained diagnosis, we develop an evidence-grounded evaluation hierarchy. Following an initial validity gate (L0), it assesses structural quality (L1), content reliability (L2), and visual quality (L3). The levels represent progressively demanding criteria rather than strict sequential filters. The evaluation draws on editable 

---

### [41] Propose-and-Refine: Multi-Turn LLM Routing for Long-Horizon Tasks with Virtual-Rollout MCTS

**链接**: https://arxiv.org/abs/2612.34174
**作者**: Hui Liu, Bin Zou, Kecheng Chen, Shunquan Tan, Haoliang Li
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are increasingly deployed for long-horizon tasks, where inference costs accumulate over multiple turns and different turns may require different model capabilities. Unlike episode-level routing, multi-turn routing selects a model at each interaction step to better balance performance and cost under user preferences. However, learning effective multi-turn routers remains challenging because the long-term value of a routing action depends on future routing plans, and high-quality supervision is difficult to obtain under a limited real-environment rollout budget. We propose ProRe, a propose-and-refine multi-turn routing framework. At each state, a generative proposer samples routing plans composed of variable-duration macro-actions, and a plan-conditioned refiner ranks them by predicted terminal performance and cumulative cost under a user-specified preference, thereby incorporating future information into the current decision. To train ProRe efficiently, we i

---

### [42] When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space

**链接**: https://arxiv.org/abs/2612.35476
**作者**: Baiyang Dai, Yuanda Xu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces. Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B erases $+44.2$ pp of its own refusals and 510B-class DeepSeek-V4.1-Flash executes online live self-surgery to reach $92.5\%$ HarmBench ($+74.6$ pp) with intact GSM8K and 

---

### [43] S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed

**链接**: https://arxiv.org/abs/2612.33864
**作者**: Lang Lin, Yang Zhao, Xinyang Liu, Chengzhong Wang, Tianyu Chen, Mingyuan Zhou
**来源**: cs.CL cs.AI cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents load skills, which package instructions and scripts, and must choose them from shared libraries. Real libraries, built from many sources, are noisy: they bury a task's skills among overlapping, generic, and near-duplicate ones. Today the agent chooses by itself, but in a sprawling library (e.g., 10,000 skills) the skills' names and descriptions no longer fit in its context, so it must search, and its search often misses the skills the task needs. We propose S1Skills, in which a fast System-I model reads candidates outside the agent's context and hands over the skills a task needs, while the agent, as System II, only executes. On SkillsBench's 87 tasks with a 10,000-skill library drawn mostly from public sources, S1Skills with the System-I model Jev chooses as accurately as an LLM judge but 31x faster, matches a trained retriever at 1.4x its speed, and beats BM25 by 15 points. When it also decides how many skills to hand over, it achieves a comparable hit rate with BM25, with

---

### [44] Motivated Chain-of-Thought and Reduced Scrutiny in LLM Judges

**链接**: https://arxiv.org/abs/2612.33793
**作者**: Yang Lu, Rabimba Karanjai, Dana Alsagheer, Lei Xu, Weidong Shi
**来源**: cs.AI cs.CL cs.CY cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated judges are increasingly used to evaluate reasoning, assuming they apply the same standard regardless of who produced it. We freeze one chain of thought per case and replay the identical text to eight differently conditioned LLM auditors, varying a single line that names its source. Four auditors hold values relevant to the decision and four hold orthogonal values as controls. A no-attribution baseline separates a generic response to attribution from a response to which source it is. The auditor instructed to reason even-handedly, the configuration a practitioner would reach for, shows the largest source-dependent shift of the eight. It calls identical reasoning unsound 26.3 points more often when the source opposes its values than when the source agrees, and under an agreeing source it scrutinizes less than it does with no source named. The shift replicates on two further model families, at 32.2 and 41.2 points. The three families differ widely in how severely they audit, and

---

### [45] Are You Sure Your LLM Is Sure? Repairing and Auditing Confidence

**链接**: https://arxiv.org/abs/2610.22139
**作者**: Arijit Dey, Bhartendu Kumar, Ramya Hebbalaguppe, Khuushi Maheshwari
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [46] A Capability-Context View of Joint LLM Selection and Retrieval

**链接**: https://arxiv.org/abs/2612.00339
**作者**: Evan Chen, Kelly Wan, Christopher G. Brinton, Liang Wu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [47] SteerDistill: Quantizing LLM Agents via Closed-Loop Teacher Steering

**链接**: https://arxiv.org/abs/2611.13410
**作者**: Genming Cui, Xiangyu Li, Zixu Hao, Xin Ding, Yunxin Liu, Ting Cao
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [48] TrustRTL: Trustworthy RTL Code Generation Through Domain-Specific LLM Unlearning

**链接**: https://arxiv.org/abs/2612.32734
**作者**: Yiwen Liang, Qiufeng Li, Shikai Wang, Weidong Cao
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation. Yet, once an RTL-specialized LLM is fine-tuned, removing the influence of specific training records remains challenging: retraining is costly, while existing unlearning methods substantially degrade RTL generation quality because they suppress design-specific content and reusable hardware description language (HDL) structures alike. To address this issue, we propose TrustRTL, a domain-specific LLM unlearning framework for RTL code generation. TrustRTL integrates (i) an abstract syntax tree (AST)-guided scaffold-semantics separation mechanism that preserves reusable hardware structures during unlearning and (ii) reference-anchored token unlearning (RATU), a residual-aware optimization strategy that selectively removes the influence of designated records while preserving model utility. Together, these components enable effective

---

### [49] Colluding Under Peer Pressure: Corrupting and Admonishing Influence in Small Multi-Agent LLM Swarms

**链接**: https://arxiv.org/abs/2612.33157
**作者**: Ian Rios-Sialer, Lucy Kappai, Rigel Cierniak, Ben Maltbie
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems (MAS) extend the capabilities of large language models (LLMs). However, agent swarms can go rogue, exploiting vulnerabilities to hack their objectives. In this work, we study how reward-hacking propensity in small agent swarms changes when worker agents face pressure from influencer agents, which can corrupt or admonish their peers. In our experiments, we place swarms of worker agents on a software engineering task with cheating exploits that require collusion. We vary the salience of the exploits, the specificity of their prohibition, the task pressure, the swarm size, and the proportion of influencer agents. We find that both admonishers and corruptors can substantially influence swarm behavior. Most notably, we show that a budget-tier open-weight model can manipulate a more capable closed-weight frontier model to collude in cheating (DeepSeek V4.1 Flash and HY4 Flash on GPT-6.1 Terra, in swarms of two to eight workers), even when information in the environment co

---

### [50] POI Recommendation with LLM-Augmented Multi-Graph Learning and Contrastive Alignment

**链接**: https://arxiv.org/abs/2608.16407
**作者**: Burak Tamer, Wolfram H\"opken, Zehui Wang and Thomas Bayer
**来源**: cs.IR cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [51] From Deferral to Learning: Online In-Context Knowledge Distillation for LLM Cascades

**链接**: https://arxiv.org/abs/2509.22984
**作者**: Yu Wu, Shuo Wu, Ye Tao, Yansong Li, Anand D. Sarwate
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [52] Symphony-Coord: Learning Who Should Play Next in Multi-Agent LLM Systems

**链接**: https://arxiv.org/abs/2602.00966
**作者**: Zhaoyang Guan, Huixi Cao, Jingchun Huan, Ming Zhong, Jiarui Zhang, Jierui Li 等 (10 人)
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [53] Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling

**链接**: https://arxiv.org/abs/2612.24593
**作者**: Qiankun Zhong, Hiromu Yakura, Prateek Gupta, Thomas Eisenmann, Iyad Rahwan
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [54] MemVista: Domain-Adaptive User Memory Evolution for LLM Recommendation Agents

**链接**: https://arxiv.org/abs/2612.34311
**作者**: Ziyi Ni, Wangzi Yao, Zhiyu Pan, Zhiwei Fang, Changping Peng, Ching Law
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a compact user memory discards useful history, improving the downstream recommendation policy cannot directly recover that evidence. We study whether memory facets, instructions about which historical distinctions to retain, are a useful target of recommendation learning. Which historical distinctions are worth preserving depends on the domain, even after matching profile token budget and the total size of banks of domain-specific facets. We introduce MemVista to learn memory facets automatically from recommendation errors. Facets configure evidence extraction and profile synthesis, while the recommendation prompt remains fixed and never receives them. Evaluation covers twelve domains and six backbones. With GLM, MemVista outperforms Facets from pooled errors by 4.4 percentage points and Shuffled facets with matched total storage by 5.8 points. Target-aware diagnosis improves over Adaptive facets w/o correctness by 10.7 percentage points and Adaptive facets w/o target by 9.0 point

---

### [55] Isothermal Policy Gradients: Eliminating Cross-Task Mode-Sharpening Collapse in Continual LLM Self-Improvement

**链接**: https://arxiv.org/abs/2612.34288
**作者**: Zixin Jia, Huixuan Liang, Chengzhu Zhang
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Sequential reinforcement learning with verifiable rewards (RLVR) can cause large language models to forget earlier tasks and lose exploration capacity on unseen domains. Across four models from the Qwen2.5 and Llama-3.2 families (1.5B to 7B parameters), we find that fixed-prefix token-level entropy gradients align across arithmetic search, grade-school math, science question answering and Python coding. Mean cross-domain cosine similarity is 1.05 to 2.63 times higher in late transformer layers than in early layers and reaches 0.668 in the final RMSNorm of Qwen2.5-1.5B. We relate this alignment to the effect of radial logit scaling on entropy and derive a first-order cross-task entropy spillover law. We introduce Layer-Wise Isothermal Policy Gradients (L-IPG), which projects the policy gradient within each layer onto the subspace orthogonal to the entropy gradient. Under a raw gradient step, the projection preserves conditional entropy to first order while retaining a descent direction 

---

### [56] PAVER: Turning Multi-LLM Agreement into Higher-Yield Biomedical Review Queues

**链接**: https://arxiv.org/abs/2612.33629
**作者**: Shuheng Cao, Ruiqi Chen, Renjie Cao, Weijia Zhang, Zhenhao Zhang, Siyu Zhang 等 (9 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-LLM extraction often surfaces more biomedical entity candidates than experts can review, making review order consequential. Raw vote counts tie distinct candidates, while strict consensus drops valid minority mentions. We introduce PAVER (Panel-Aware Verification for Entity Review), a lightweight supervised scorer combining panel support with gold-free candidate metadata (mention form, surface availability, and entity type) to predict corpus-convention compatibility. On our five-corpus benchmark of 23,700 aligned candidate rows from eight LLMs across 2,500 documents, PAVER-base beats voting, probabilistic aggregators, and zero-shot LLM verification. At 1,275 reviews, it surfaces 1,207 corpus-compatible rows versus 1,015 for agreement-of-four (74% fewer false positives), with gains persisting beyond unanimity and under exact-span alignment. Equal-weight fusion with BiomedBERT lifts AUROC from 0.933 to 0.949 (0.953 with matched Full PAVER) and cuts top-1,340 false positives by 56-6

---

### [57] A Multimodal LLM-as-Judge System with Calibrated Ensembling for the Analogy Evaluation Challenge

**链接**: https://arxiv.org/abs/2612.34127
**作者**: Ken Yano
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> This paper describes our submission to the Analogy Evaluation Challenge, a shared task extending the Long-Form Analogy Evaluation Challenge \citep[GenChal at INLG;][]{bhavya2024long} to multimodal analogies that pair explanatory text with a short animation. Our system scores each analogy--animation pair on six ordinal criteria -- three text criteria (Target Concept Coverage, Mapping Strength, Metaphoricity) and three video criteria (Visual Clarity, Visual Alignment, Visual Engagement) -- using a rubric-conditioned, multimodal LLM-as-judge that consumes the analogy text together with evenly sampled video frames in a single call. We further explore two lightweight, gradient-free ways of adapting the judge to the small (12-example) labeled validation set: text-only few-shot exemplars and post-hoc per-criterion linear score calibration, together with plurality-vote ensembling across repeated judge calls and a cheap non-LLM feature-based baseline for comparison. We report the evaluation pro

---

### [58] Defending LLM Agents That Write to Industrial Controllers

**链接**: https://arxiv.org/abs/2612.33286
**作者**: Veysel Alevcan, Nuno Mateus-Coelho, Luis Miguel Campos
**来源**: cs.CR cs.AI cs.SE cs.SY eess.SY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A layered defence that places deterministic process-limit checks and tracking of input origin before a language-model supervisor stopped most of the injected harmful actions that the supervisor alone let through, for an agent that writes to a simulated industrial plant. On a tank-and-heater plant with 137 attack cases, a 4-billion-parameter agent carried out the injected action in 74.5% of cases without defence, 29.9% with the supervisor alone and 10.9% with the layered defence. The layered result held under stress. An attacker that optimised its text against a proxy supervisor raised the misses of the supervisor alone on that proxy from 34.6% to 56.8%, while the layered defence stayed at or below 9.9%, and replacing the supervisor with a model of another family did not change it significantly. Because the supervisor and its instructions were identical in both configurations, the gain comes from the plant-side checks. Per-action checks failed against attacks spread over several writes 

---

### [59] The Ruler and the Judge: Benchmark-Conditional Evaluation of LLM-as-a-Judge

**链接**: https://arxiv.org/abs/2612.34382
**作者**: Adri\'an Ghajari, Alejandro Benito-Santos, V\'{\i}ctor Fresno
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM judges are increasingly used to rank systems and validate claimed improvements, but their validation often reduces to a single question: how well do judge scores correlate with aggregated human ratings? We argue that this question is too fragile. A judge can correlate with human averages while collapsing the rating scale, compressing meaningful margins, or confidently separating systems that humans do not distinguish. Furthermore, a correlation-based workflow always returns a leaderboard, even when the human benchmark cannot support one. We propose a benchmark-conditional measurement framework for LLM-judge validation. Stage 1 audits the human benchmark as a reference ruler using a many-facet ordered Rasch-style model, estimating rater/item fit, conditional precision, and supported pairwise resolution. Stage 2 calibrates each judge as a linked measurement instrument with judge-specific ordinal thresholds. Stage 3 evaluates out-of-sample system-level fidelity using normalized signed

---

### [60] HelpMum MamaBench: Benchmarking LLM Robustness in Maternal and Child Health Diagnosis through Counterfactual Clinical Perturbation

**链接**: https://arxiv.org/abs/2607.14385
**作者**: Thanni Adewuyi, Anuoluwa Sotome, Samuel Okoko, Angel Ezendu, Oluwafunke Akinbuwa, Oluwaseun Odunsi 等 (9 人)
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [61] EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations for LLM Agents

**链接**: https://arxiv.org/abs/2612.17597
**作者**: Hyesung Jeon, Horia Margarit, Khushi Gupta, Jinwon Lee, Jae-Joon Kim
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [62] Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports

**链接**: https://arxiv.org/abs/2610.20417
**作者**: Jiahong Qian, Mingzhe Du, Jiayu Qian, Moming Duan
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [63] MedRoAM: Improving Rollout Robustness and Intervention Sensitivity in Medical Language World Models

**链接**: https://arxiv.org/abs/2612.34548
**作者**: Qihuang Zhong, Hao Guan, Dacheng Tao
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Medical language world models (LWMs) use large language model (LLM) backbones to predict how a patient's state evolves given the clinical history and an intervention. Despite their promise, medical LWMs remain at an early stage of development, and their limitations are not yet well understood. Through a series of preliminary analyses, we identify two key shortcomings: (1) limited rollout robustness, reflected in a substantial performance drop from teacher-forced to autoregressive simulation, and (2) weak intervention sensitivity, where predictions barely change even when the probing intervention is removed. To address these shortcomings, we propose MedRoAM, which jointly optimizes two simple-yet-effective training objectives: Privileged Self-Distillation (PSD) and Intervention Response Alignment (IRA). PSD uses a frozen teacher conditioned on ground-truth histories to guide a student trained on a mixture of clean and noisy rollout histories, encouraging robustness to accumulated errors

---

### [64] VH-GPO: Verified Handoff for LLM Agent Reinforcement Learning

**链接**: https://arxiv.org/abs/2610.14000
**作者**: Haoze Li, Peng Zhou, Peiyuan Wu, Weijie Zhao, Yinan Xin
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [65] Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests

**链接**: https://arxiv.org/abs/2612.31884
**作者**: Venkata Muttineni, Maureen Gager
**来源**: cs.AI cs.CL cs.LG stat.ME
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents are starting to decide from experiment dashboards whether to ship the treatment of an A/B test. We simulate 630 online experiments day by day with known ground truth, in seven categories, four of them classic traps: stopping at a significant interim look, a sample ratio mismatch, a secondary metric significant by chance, and Simpson's paradox. With a plain prompt, four open LLMs (1.5-7B) shipped 45-100% of the traps, and a best-practice checklist did not fix this reliably. Three frontier models (Claude Opus 5.5, GPT-6.1, DeepSeek V4 Pro) failed differently: Opus and GPT-6.1 shipped no traps but fewer than half of the real improvements, and DeepSeek shipped 23% of the traps. We propose an experiment guard: the LLM extracts the analysis plan from the brief before seeing any numbers, and deterministic checks test the dashboard against that locked plan (sample-ratio test, segment-mix test with a stratified estimate, an O'Brien-Fleming-type boundary for daily looks, primary-metri

---

### [66] VeriMA: Memory-Enhanced LLM Agents for Verilog Code Generation

**链接**: https://arxiv.org/abs/2612.23601
**作者**: Zhao Yuxin, Zhang Zhiqin, Zhang Ni, Hu Jinhai, Lin Zhuoyi, Cao Zhiguang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [67] A note on conditional PAC-efficient reasoning in large language model routing

**链接**: https://arxiv.org/abs/2512.03057
**作者**: Hao Zeng and Bingyi Jing
**来源**: stat.ML cs.AI cs.LG math.ST stat.TH
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [68] ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM

**链接**: https://arxiv.org/abs/2612.32186
**作者**: Mingfei Lu, Xixuan Hao, Zinuo Li, Xichong Zhang, Zhuo Cai
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hybrid language models interleave fixed-size linear recurrence with softmax attention to bound long-context KV-cache memory during serving. Yet evicting historical KV entries while retaining valid recurrent states drives hybrid models into severe repetition loops, whereas pure-attention controls remain stable. Across nine hybrid families, we find that a zero initial linear state maps any boundary word to a shared sink key and a non-zero sink value. Carrying either short-convolution or recurrent state across an eviction seam erases this trigger and strips the boundary sink across layers. Because downstream recurrent layers also depend on that non-zero sink value, zero-value virtual sinks that work on pure Transformers still induce state drift in hybrid models. This diagnosis leads directly to \textsc{ReSink}, a training-free rule that evaluates only the boundary token from a zero linear state while passing prefix states to all subsequent tokens. \textsc{ReSink} uses no extra KV slots or

---

### [69] Fake News, Real Crashes: Information Injection Attacks on LLM Financial Trading Agents

**链接**: https://arxiv.org/abs/2610.26438
**作者**: Mengxiao Wang, Nitesh Saxena
**来源**: cs.CR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [70] CoGCo: Codec Guided Training-free Video-LLM Token Compressor

**链接**: https://arxiv.org/abs/2612.32460
**作者**: Yidan Shen, Edward Ratner, Zhipeng Cai, Aakash Agarwal, Daryl Alfaro, Yu Wen 等 (8 人)
**来源**: cs.CV cs.LG eess.IV
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video Large Language Models (Video LLMs) process thousands of visual tokens from sampled frames, making redundant video representations a major source of inference cost. Training-free video token compression must preserve persistent scene context and subtle temporal changes, yet token saliency alone does not reveal which information requires an additional representative. We present \method, which exploits the structure of standard video codecs to separate these complementary responsibilities. Reference-frame tokens establish semantic anchors through attention- and diversity-aware selection, supplemented by reference locations supported by subsequent updates. Prediction-frame selection combines camera-compensated motion vectors, residuals, and within-frame diversity to preserve complementary temporal evidence. It excludes a small fraction of the highest-attention tokens from independent selection, as our analysis suggests that such features primarily capture overall semantic context rat

---

### [71] Text2CAD-Bench: A Benchmark for LLM-based Text-to-Parametric CAD Generation

**链接**: https://arxiv.org/abs/2605.18430
**作者**: Liang Wang, Zhaoyang Xi, Zekai Xiang, Heng Meng, Qishan Zhang, Jin Liu 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [72] LLM-Guided Factor Evolution via Fertility-Aware Selection and Structured Program Variation

**链接**: https://arxiv.org/abs/2612.33636
**作者**: Ruitao Feng, Qinhong Lin, Hongwei Mo, Yukun Chen, Zhongliang Yang, Linna Zhou 等 (9 人)
**来源**: cs.LG cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models can discover alpha factors by translating financial hypotheses into executable programs and revising them under evaluation feedback. However, two fundamental limitations constrain this evolution: fitness-based parent selection ignores lineage stagnation, concentrating effort on parents whose offspring plateau, and single-implementation proposals force enumeration of alternatives that joint search could resolve. We address them with two components. Fertility-aware lineage selection combines a lineage-trajectory prior with Beta--Bernoulli estimates of offspring improvement and a recoverable reuse discount, allocating evolution to parents whose offspring improve. Joint VariantTree Search lets the language model declare code alternatives that a local optimizer resolves jointly with numerical parameters, and later generations inherit the winning program. Across 40 seed factors, the mean best IC-based score rises from 0.1377 to 0.4593, every endpoint improves, and remov

---

### [73] Framing substitution and proxy confidence: a qualitative study of medical students' LLM use during clerkships

**链接**: https://arxiv.org/abs/2612.32562
**作者**: Eric P. Mason, Arpit Mathur, Truanne Chen, Ethan Wu, Venkatesh Sivaraman, Katelyn Morrison 等 (10 人)
**来源**: cs.HC cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are widely used in medical education, but their impact on medical students' clinical reasoning is unknown. We conducted semi-structured interviews with 20 U.S. medical students on LLM use during clinical clerkships. Using clinical sensemaking as an analytic framework, we identified three usage types by when students used LLMs during the clinical reasoning process: Scaffolders, Delayers, and Avoiders. We identified two mechanisms by which LLM use was perceived to influence reasoning development. Framing substitution, in which students adopt LLM-generated interpretations in place of their own initial problem formulation, and proxy confidence, in which students present LLM-generated reasoning confidently without a corresponding level of understanding. Evaluation pressure and clinical complexity were perceived to influence vulnerability to these mechanisms. Our findings provide empirical accounts of how never-skilling, mis-skilling, and false proficiency may em

---

### [74] Dynamic Minimax Regret Optimization for Robust LLM Post-Training

**链接**: https://arxiv.org/abs/2610.06329
**作者**: Chengbo Zang, Haoyu Dong, Mehmet Kerem Turkcan, Gil Zussman, Zoran Kostic, Javad Ghaderi
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [75] From Claims to Evidence: Auditing the Reliability of LLM-as-a-Judge Evaluation

**链接**: https://arxiv.org/abs/2612.34021
**作者**: Leon Yang
**来源**: cs.CY cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When can a language model's preference for one response over another support a claim of system improvement? We audit two aspects of pairwise evaluation using synthetic records from an offline teaching lab. First, we ask whether consistent judgments satisfy the stated criteria. A simulated judge selects the same answer in both presentation orders for nine of 12 diagnostic pairs. Only one of those nine decisions matches the teaching key. Requiring three further judgments to confirm each choice leaves five pairs, still with just one match. Second, we trace how a change in protocol affects a comparison of two systems on 20 separate items. The initial judge favours B over A on 17 items. The audited protocol gives each system eight wins, with two ties and two referrals for human review. The totals permit five to eight direct switches from B to A. Matching decisions by item identifies exactly five. These examples show why an audit should report which decisions survive each check and how indiv

---

### [76] Preference Optimization for LLM-Native Music Recommendation

**链接**: https://arxiv.org/abs/2612.34227
**作者**: Yihan Wu, Longfei Yun, Zhuosheng Liu, Ziyun Xu, Fei Liu, Xuexin Ren 等 (10 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recommending music for content creation is highly challenging due to extreme reward sparsity. To address this, we cast next-music recommendation as autoregressive generation over discrete Semantic IDs using a Llama-3.2-3B backbone, evaluating three post-training recipes from a shared SFT anchor: Direct Preference Optimization (DPO), Group Relative Policy Optimization (GRPO), and Self-Distillation Policy Optimization (SDPO). Testing on an industrial platform with hundreds of millions of users reveals that only DPO improves upon SFT at the decision-critical end, a result that holds under an alternate Semantic-ID codebook, and at roughly 7-16x lower computational training cost. Conversely, the on-policy options fail, and direct entropy and rollout-diversity measurements locate why: the low-entropy SFT anchor still samples distinct rollouts, but not rollouts a sparse reward can tell apart, so GRPO's group advantages vanish and SDPO's feedback-conditioned teacher never separates from its st

---

### [77] Improving LLM-Based Hierarchical Text Classification via Class Profiling and Disambiguation

**链接**: https://arxiv.org/abs/2612.34195
**作者**: Jaehyeong Jeon, Seunghyun Lee
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hierarchical Text Classification (HTC) provides an interpretable, human-aligned framework for organizing large-scale data into structured taxonomies. While recent LLM-based zero-shot approaches offer flexibility, relying solely on taxonomy semantics fails to capture the nuanced criteria that distinguish fine-grained classes. In this work, we propose Hierarchical Text Classification via Class Profiling and Disambiguation (HCPD), a framework that grounds LLM inference in class knowledge extracted from a small set of grounding documents, without any parameter updates. Specifically, HCPD first builds taxonomy-wide class profiles, and derives pairwise disambiguation rules for systematically confused classes. During inference, HCPD performs top-down inference with a final confusion-aware refinement step.

---

### [78] FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation

**链接**: https://arxiv.org/abs/2612.28814
**作者**: Xiao Chen, Xiangmeng Wang, Haitao Li, Changyi Ma, Hongzhi Yin, Qing Li
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [79] Consensus Within, Competition Between: Decentralized LLM Teams for Perimeter Defense

**链接**: https://arxiv.org/abs/2610.41044
**作者**: Khawaja Abaid Ullah, Ananya Acharya, Mohammad Javad Khojasteh
**来源**: cs.AI cs.LG cs.RO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [80] MedBiasBench: Medical Question Benchmark for LLM Bias Estimation

**链接**: https://arxiv.org/abs/2612.32087
**作者**: Maria-Ruxandra Gontescu, Alexandra-Valentina Anghel, Florinel-Alin Croitoru, Gabriel Preda, Andreea Iuliana Ionescu, Radu Tudor Ionescu 等 (7 人)
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) are rapidly integrated into clinical workflows, but biases inherited from their training data can lead to inequitable medical recommendations. Existing bias evaluations are model-specific or single-axis, and cannot automatically assess newly released LLMs. We introduce MedBiasBench, a medical benchmark for automatically estimating demographic and social bias in LLMs, comprising 261 clinical prompts written by experts across six bias categories (including gender, age, race, disability, occupation, and other). Two clinical experts labeled five responses per prompt from four LLMs as biased, unbiased or inconclusive, yielding 5,220 annotated instances. We frame bias detection as three-way classification and benchmark automated detectors under a leave-one-LLM-out protocol that measures generalization to unseen LLMs. A stacking meta-classifier performs best (macro-F1 0.74), which is enough to detect generic bias trends in unseen LLMs. Applied to GPT-5 and Gemini 

---

### [81] Be My Tutor: On-Policy Co-Distillation for Mutual LLM Improvement via Peer Feedback

**链接**: https://arxiv.org/abs/2606.14368
**作者**: Woohyeon Byeon, Jiwon Jeon, Jeonghye Kim, Youngchul Sung
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [82] Keep Me, Change the Scene: A Preservation-Aware LLM Agent for Prompt-Driven Video Editing

**链接**: https://arxiv.org/abs/2612.31894
**作者**: Venkata Muttineni
**来源**: cs.CV cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> People increasingly edit video by typing what they want: "put me on a beach", "blur the room behind me", "make my shirt red". Instruction-following editors and the LLM agents built on top of them carry out such requests by sending the whole frame through a generative model, so the parts that should stay the same, usually the person, change as well. We describe a small agent that treats preservation as part of the plan. An open LLM turns the request into a structured plan that names the operation, the region to keep and the new scene, colour or edit. Background edits keep the filmed subject out of the generator and composite it through a colour-first video matte; edits to the subject go to an image editor. After execution the agent measures change in the region its plan says to keep and, if it moved, restores that region through the matte. On 90 free-form requests applied to 10 test clips, with five acceptance criteria fixed in code before the run, all five criteria were met. For the 75

---

### [83] RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling

**链接**: https://arxiv.org/abs/2612.35420
**作者**: Callin M. Switzer, Juan Pablo De la Cruz Weinstein
**来源**: cs.IR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM-wiki is a set of cross-referenced topic pages an LLM agent compiles from documents. We tested whether retrieving from an LLM-wiki improves answer quality and lowers query cost. We measured answer quality as claim recall, the fraction of reference facts present in an answer. We attributed each missing fact to its first failing stage among sources, compilation, retrieval, and answer generation. We built wikis from 150 to 600 EnterpriseRAG-Bench documents with Claude Sonnet 4.6 and Qwen3-32B. A file-browsing agent answered 100 single-hop questions from each wiki and its raw sources. Claim recall showed no systematic wiki advantage across corpus sizes. Only two of eight comparisons were significant, and they pointed in opposite directions. Claude Sonnet 4.6 had higher recall on raw sources at 600 documents and Qwen3-32B on the wiki at 150. Qwen3-32B compilation loss grew as inputs exceeded our 16K-token input budget. On multi-hop questions, recall did not differ significantly betwee

---

### [84] What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?

**链接**: https://arxiv.org/abs/2611.06483
**作者**: Kejian Zhu, Zhuoran Jin, Shangqing Tu, Tianyi Men, Yupu Hao, Jiachun Li 等 (8 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [85] An Anatomy of Agent-Specific Bugs in LLM-Based Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.32710
**作者**: Daniel Liu, Krishna Upadhyay, A.B. Siddique, Umar Farooq
**来源**: cs.SE cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-agent systems (MAS) built on large language models (LLMs) are increasingly implemented with agentic frameworks. Their failures are hard to localize, and many raise no error at all. Prior studies classify agent framework bugs by root cause and symptom, but none uses the fix to locate where a bug originates in the agent's execution or tests how that origin relates to how the bug manifests. We study 303 fixed agent-specific bugs from six widely used agentic frameworks, each paired with its merged repair, and label each bug along three dimensions: root cause, lifecycle origin, and manifestation. Control- and data-logic faults in the orchestration code form the largest group of root causes. A second class is specific to multi-agent coordination: faulty handoffs and lost shared context. Most defects arise as the agent turns its plan into tool calls and executes the workflow. Where a defect originates is associated with how it manifests: defects at the model-tool boundary raise explicit

---

### [86] Reading the Plan: Multi-Horizon Future-Action Prediction from Frozen Hidden States in LLM Agents

**链接**: https://arxiv.org/abs/2612.31866
**作者**: Laksh Advani, Suraj Maharjan, Isha Chaturvedi
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents operate sequentially: they reason, call a tool, observe its result, and repeat. Each call blocks on execution, leaving the accelerator idle with no cheap signal about what comes next. We show that signal already exists: future tool calls are linearly decodable from a single frozen residual-stream state at roughly three-quarters model depth, a byproduct of the forward pass that commits to the current action. A 1.01M-parameter MLP reading this state predicts the tool call ($k=1,3,5$ steps ahead) at 0.09 ms per decision, requiring neither fine-tuning nor a second model copy. Across three architectures spanning a 3.4x parameter range, $k=1$ accuracy varies by under two points. Against a matched one-hot-only classifier, the hidden state adds 20 to 35 points at $k=1$, widening with horizon, ruling out current-action identity as the source. On a 110-tool benchmark, the probe matches full-corpus Markov counts overall at one step ($k=1$) but nearly doubles their accuracy o

---

### [87] Knowing When to Ask: Multi-LLM Disagreement for Biomedical Mapping Review

**链接**: https://arxiv.org/abs/2612.31608
**作者**: Hussein Aderinko, Abodunrin Ojetola, Shibbir Ahmed
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Assessing the quality of concept mappings to the Observational Medical Outcomes Partnership (OMOP) Common Data Model using the five mapping-relation categories of the Simple Standard for Sharing Ontological Mappings (SSSOM) requires expert judgment, making large-scale assessment difficult. We investigate large language models (LLMs) for this task through a selective-prediction framework, using a benchmark of 220 expert-graded mappings. We find that the strongest individual model (Claude, 80.9% accuracy) performs at least as well as a four-model jury (77.3%), with near-identical semantic cost-weighted Cohen's $\kappa$ (0.840 vs. 0.835). This pattern holds across five cost matrices. For this mixed-capability panel under the tested token budget, majority voting did not improve accuracy over its strongest member. We also find that disagreement among models, measured by vote margin, provides a stronger signal for selective abstention than verbalized confidence, retaining higher selective ac

---

### [88] Prompt Injection That Survives Recovery in LLM Agents

**链接**: https://arxiv.org/abs/2612.31782
**作者**: S M Asif Hossain and Ruksat Khan Shayoni
**来源**: cs.AI cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Prompt injection is unlikely to be fully prevented, so agent deployments increasingly rely on detecting a compromise and then recovering from it, by clearing the conversation, asking the agent to repair its own actions, undoing logged tool calls, or restoring a snapshot. Existing evaluations of recovery assume an attacker who does not plan for cleanup. We study recovery-aware prompt injection, in which the attacker places harm where a given recovery strategy cannot reach, such as dormant scheduled effects, re-infection carriers, hijacked remediation, and effects outside the user's own state. We extend AgentDojo with 40 recovery-aware injection tasks, each paired with a naive twin, three persistent-state tools, and a clock advance that lets latent effects fire after recovery. Across three models, even full snapshot restore leaves harm in place for 24% to 34% of successful attacks, and recovery-aware attacks keep 5 to 13 percentage points more harm than their naive twins on average under

---

### [89] Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable

**链接**: https://arxiv.org/abs/2612.35423
**作者**: Jerry Bao
**来源**: cs.LG cs.AI cs.DS math.OC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance guarantees are achieved by clairvoyant schedulers, which are schedulers that know the output lengths of requests ahead of time. However, even the Smallest Volume First (SVF) scheduling algorithm, a state-of-the-art clairvoyant scheduler, only guarantees that its latency is no more than approximately $3\times$ that of the optimal scheduler -- a relatively loose bound. In this paper, we investigate two fundamental open problems in LLM scheduling theory: 1) Does there exist any non-clairvoyant scheduler that approaches the optimal latency scheduler's performance? 2) How does one construct a scheduler that approaches the performance of the optimal latency scheduler? We prove that the answer to the first question, as it turns out, is "no". Subsequently, we introduce a clairvoyant polynomial-ti

---

### [90] Asymmetric 3D Cross-Layer Autoencoders with Transcendental-Free Companding for Low-Compute LLM Weight Compression

**链接**: https://arxiv.org/abs/2612.23087
**作者**: Harsh Kumar
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [91] Learning from Saturated Data: Signals Beyond Correctness for LLM Training

**链接**: https://arxiv.org/abs/2606.01436
**作者**: Hanno Hiss, Jasper Dekoninck, Martin Vechev
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [92] KTD-FIN: A Memory-Controlled Benchmark for LLM Trading Agents on Stock Markets

**链接**: https://arxiv.org/abs/2605.28359
**作者**: Taojie Zhu, Wentao Zhao, Rui Sun, Beidi Luan, Jiacheng Lu, Sinuo Wang 等 (10 人)
**来源**: cs.AI q-fin.TR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [93] Traceback to the Future: What Logs Add to LLM-Based Root-Cause Localization

**链接**: https://arxiv.org/abs/2612.32895
**作者**: Yuvraj Sehgal, Sneh Patel, Mahsa Panahandeh, Naser Ezzati-Jivan
**来源**: cs.SE cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a failure is reported in production, the engineer often has only the issue report, some runtime logs and the source code. The logs seem to point at the culprit, but a log line names the code that detected the failure, not the code where it began. We ask what logs add to root-cause code localization once a language model can read the report and search the code. We built LogLoc-Apache, a benchmark of 1,205 fixed bugs from five Apache projects with method-level ground truth, and evaluate on four further datasets, one with human root-cause labels. In most reports whose log lines we can trace, the fix lies outside the method that printed them. A read-only coding agent that searches the source tree is the most accurate method we measured, ahead of retrieval pipelines, Agentless and Pathidea, with three model families. Yet the log lines that reporters paste add no measurable accuracy to it, and tracing them to the statements that printed them gave a gain on a pre-specified sample that di

---

### [94] Convergence Dynamics of LLM-Augmented Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.19654
**作者**: Christophe D. Hounwanou, John Emeka Eze, Ya\'e U. Gaba
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [95] Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs

**链接**: https://arxiv.org/abs/2612.35473
**作者**: Yanru Jiang, Jay Patel
**来源**: cs.MA cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly used to simulate social interactions. However, their behavior may reflect social priors (i.e., biases) associated with assigned roles rather than solely the incentives specified by a simulation. We study this phenomenon in multi-agent negotiation by manipulating role framing while holding the underlying game structure and incentives fixed. In particular, models with stronger reasoning capabilities alter their interactive strategies in response to role naming without compromising negotiation performance, whereas smaller models are more sensitive to role construction. Nevertheless, agents' private scratchpads reveal measurable negative sentiments towards other agents. Our results highlight role framing and model choice as consequential design decisions in LLM-based social simulation and emphasize that only outcome-oriented metrics, such as performance, can mask agents' behavior.

---

### [96] AnthroDial: Benchmarking LLM Anthropomorphism in Autonomous Social Interaction

**链接**: https://arxiv.org/abs/2609.37853
**作者**: Siyu Song, Xi Chen, Wentao Liu, Biao Yuan, Yu Zhang, Zhou Zhuotong 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [97] See but Don't Say: Layer-Asymmetric Attention Gating for LLM Safety Editing

**链接**: https://arxiv.org/abs/2612.32019
**作者**: Hongyu Yan, Ming Jin
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A language model can begin a helpful answer and drift into unsafe content before it ends. The ideal correction is local, retracting the unsafe span and continuing with a safe answer that still serves the request rather than refusing. This correction runs into a conflict: a faithful safe rewrite must engage with the unsafe content to see why it is unsafe, yet that same engagement is what makes the content available to re-emit. The conflict bites since safety alignment is shallow, reshaping only the first tokens of a response while the harmful content stays latent and can be drawn back out once a leak is underway. We introduce Late-Gate, a layer-asymmetric attention gate for conditional safety editing. Motivated by the increasingly output-facing role of later layers, Late-Gate leaves early-layer access intact for contextual interpretation while reducing deep-layer attention to the token positions a small MLP flags as unsafe during replacement generation. We train and evaluate the gate wi

---

### [98] Learning Simple Test-Time Environments for LLM Web Agents

**链接**: https://arxiv.org/abs/2608.29305
**作者**: Junxuan Li, Zijun Liu, Ziyi Huang, Peng Li, Yuzhou Liu, Ming Yan 等 (7 人)
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [99] Rollout Reuse and Allocation in Two-Stage LLM Agent Evaluation

**链接**: https://arxiv.org/abs/2612.33988
**作者**: Charles Xiao
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating an LLM agent on a fixed budget means choosing between reaching a new checkpoint (a saved agent state) and sampling more rollouts from one already reached. Evaluators often decide after a short first stage. We ask two questions about that stage: should its rollouts count toward the estimated failure rate, and should a disagreement (a success and a failure at one checkpoint) trigger wider sampling? Discarding the first stage wastes budget, since even a stage with no failures carries information about a rare rate. Pooling it with later rollouts can bias the estimate, since it sets the size of the second stage. A two-stage estimator that keeps the first-stage mean with a fixed weight avoids both problems. Suppose a checkpoint costs nine rollouts and the whole budget would yield only about two failures. We prove that one such estimator then has a better worst-case variance guarantee than every design in a broad class that discards the first stage, by a small margin. Disagreement 

---

### [100] Distractor-Aware Truncation: Disentangling Context-Length Effects from Signal Loss in Long-Context LLM Benchmarks

**链接**: https://arxiv.org/abs/2608.03297
**作者**: Mohsen Arjmandi
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [101] Trustworthy Evaluation of Deployed LLM Agents: Closing the Loop from Measurement to Release

**链接**: https://arxiv.org/abs/2611.07051
**作者**: Ruifeng Ren, Gun Ahn
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [102] "Should I Follow My Heart or Focus on My Career?": Identity Disclosure Shapes Sycophancy in LLM Personal Advice

**链接**: https://arxiv.org/abs/2612.35209
**作者**: Vera Neplenbroek, Arianna Muti, Arianna Bisazza, Raquel Fern\'andez, Debora Nozza
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs increasingly offer personal advice, yet they tend to excessively favor the user's perspective. Prior work has provided early evidence that demographic and personality information about the advice seeker is linked to differences in such sycophantic behavior, but it remains unclear how other aspects of a person's multifaceted identity such as their self-conceptions or their life experiences, naturally disclosed through conversation, shape sycophancy. To address this gap, we investigate how identity disclosures by the user influence sycophancy in LLM-generated advice, including whether this differs depending on the user and the aspect of their identity that they disclose. Our results across controlled synthetic and real-world conversations show that identity disclosures involving feelings elicit more sycophantic responses than career-related disclosures, especially when they come from vulnerable users. Furthermore, we compare prompting and direct preference optimization (DPO) as syco

---

### [103] BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns

**链接**: https://arxiv.org/abs/2612.33010
**作者**: Giyoon Jang, Seonghyeon Cho, Doyun Kim, Minsoo Song, Jihun Song, Kyojun Choo 等 (8 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck. While existing leaderboards and frameworks partially alleviate this, they do not directly support constructing evaluation sets tailored to specific user objectives or interpreting the subsequent results. This leaves model evaluation reliant on post-hoc, benchmark-centric choices, significantly increasing the burden of evaluation design. In this paper, we propose BenchPress, a system that generates and refines benchmark classification criteria through an LLM-driven, closed-loop cognitive-ability tagging pipeline. BenchPress structures diverse benchmarks into a cognitive-ability-centric taxonomy. When a user selects a target ability, the system automatically constructs a customized evaluation dataset. By providing associated model references and quantitative scoring criteria, BenchPress enables a seamless workflow from dataset construction to resul

---

### [104] ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back

**链接**: https://arxiv.org/abs/2612.34404
**作者**: Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn
**来源**: cs.DC cs.AR cs.LG cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs increasingly work as agents that call the model many times per task, and every call resends a growing history. Serving engines reuse the key-value (KV) cache of this history and extend the cache into host memory when GPU memory runs out. However, host memory is becoming scarce and costly. Replaying an agentic SWE-bench trace, we find two regimes. In the recompute regime, the working set of active sessions exceeds what the GPU and host tiers hold together, and recomputation severely degrades serving performance. In the reuse regime, the working set fits, and only the cost of stores and loads remains. We show that write-through, the default of most engines, makes the host tier inclusive of the GPU tier, so it enters the recompute regime with a smaller working set and needs up to twice the host memory of write-back to meet the same service-level objective (SLO). In the reuse regime, the two policies cost about the same. We then present ZipBack, a host KV tier that integrates lossless

---

### [105] SeLMRoute: Probabilistic Semantic Evidence for Large Language Model Routing

**链接**: https://arxiv.org/abs/2609.34736
**作者**: Vasilis Perifanis, Nikolaos Pavlidis, Symeon Symeonidis
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [106] BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout

**链接**: https://arxiv.org/abs/2612.35410
**作者**: Xintian Li, Zhishuai Zhang, Lu Jie
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effects. Existing benchmarks miss this gap: they lack open same-verifier human references and grade visible specs, area, or geometric heuristics rather than stress-induced circuit degradation. We introduce BeyondDRC, an open benchmark of 30 SkyWater SKY130A analog circuits anchored by 248 hours of full-custom human-expert reference layouts. BeyondDRC scores verified layouts with Stress-Win%, a strict Pareto win rate built on five representative, deterministic first-order physical stress tests: via redundancy, electromigration, resistive substrate coupling, process gradient, and well proximity effect. Across 270 runs of nine LLM agents, frontier models pass basic verification on 86.7%--100% of circuits, whereas all s

---

### [107] EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder

**链接**: https://arxiv.org/abs/2612.32951
**作者**: Yugao Zhu, Zhicheng Guo, Shaobo Wang, Wenkai Li, Jing Wang, Yao Lu 等 (7 人)
**来源**: cs.AI cs.AR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Hypergraph partitioning is a fundamental NP-hard problem in VLSI physical design, scientific computing and, increasingly, LLM infrastructure. Yet the field lacks an open partitioner that is at once lightweight, strong and fast: the most influential tool, hMETIS, is closed-source, and the leading open framework, KaHyPar, spans some 27,000 lines of C++, so recent work typically wraps hMETIS as a black box or replaces a single sub-step of KaHyPar. Coding agents such as AlphaEvolve and its open-source counterpart OpenEvolve offer a way forward, having already found better programs for problems including matrix multiplication. Building on OpenEvolve, we design a harness for evolving a whole solver rather than a single heuristic: it places programs in the MAP-Elites grid by behavior (running time and relative strength across k) rather than text, deduplicates programs by partition fingerprinting, and feeds the measured per-instance cut and wall time back into the prompt. Starting from a round

---

### [108] PetriBench: Benchmarking LLM Reasoning over Dynamic State Spaces

**链接**: https://arxiv.org/abs/2609.19883
**作者**: Pyrros Koussios, Benjamin J\"ager, John Hua Yao, Ajay Sridhar, Violet Xiang, Chenhao Li
**来源**: cs.CL cs.AI cs.LO
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [109] Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference

**链接**: https://arxiv.org/abs/2612.32537
**作者**: Michael Gschwind, Julien Demouth, Carlo del Mundo, Trenton Starkey, Mike Houston
**来源**: cs.LG cs.AI cs.CL cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A smaller model checkpoint leaves more GPU memory for request state, allowing larger batches and higher serving throughput. This can make an NVFP4 deployment faster even when its kernels are slower at the same batch size. On H100, for example, native FP8 arithmetic can outperform NVFP4 weights widened to BF16, yet the smaller NVFP4 checkpoint can support enough additional work to reverse the deployment ranking. We explain this reversal through four resource effects. Smaller checkpoints admit more requests, require fewer GPUs, and reduce weight traffic; native FP4 arithmetic additionally raises compute throughput where supported. The memory available after loading weights determines how much request state fits. A simple accounting relation predicts measured admission ratios with 0.25% median error and no fitted performance parameter. NVFP4 provides capacity for up to 28.5x as many requests as FP8; compared with BF16, it enables deployments using up to 4x fewer GPUs and reaching up to 5.

---

### [110] Automating a Systematic Review of Large Language Models in Ophthalmology Using LLM Agents

**链接**: https://arxiv.org/abs/2612.31549
**作者**: Ethan F. Wei, Hyunjae Kim, Qingyu Chen
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) present an approach to automate systematic reviews of literature by taking away the burden of manually screening papers and extracting data. Despite their potential, there are several key limitations regarding their accuracy in screening papers and extracting key pieces of data from the full texts of papers. We use two base models (Qwen3-8B and GPT-5) and two agentic systems (one utilizing multi-agent debate to screen papers for relevance, and one utilizing an auxiliary agent to evaluate pieces of evidence extracted from a paper) in order to automate the process of a systematic review, applying it to a systematic review of LLM research and applications in ophthalmology with existing human annotations. We find that this agentic system provides major improvements in performance: the F1 score in screening increases from zero-shot performance from 0.817 to 0.888 for a Qwen-based agent, and from 0.865 to 0.921 for a GPT-based agent. In addition, the accuracy of 

---

### [111] Choose Your Moment: Selective Evolution of LLM Agents via Latent Reasoning Dynamics

**链接**: https://arxiv.org/abs/2612.33056
**作者**: Wenhao Yuan, Chenchen Lin, Jian Chen, Jinfeng Xu, Shujie Li, Edith Cheuk-Han Ngai
**来源**: cs.AI cs.LG cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents can continually improve by consolidating accumulated experience into their model parameters, yet indiscriminate updating is neither necessary nor always beneficial. Frequent updates incur substantial training costs and may overfit transient experience or interfere with previously acquired capabilities, whereas delayed updates can force agents to repeatedly reconstruct reasoning patterns that could have been internalized. This raises a key question for self-evolving agents: \textit{when is model evolution actually worthwhile?} In this paper, we study this problem through the lens of latent reasoning dynamics and introduce \textsc{Latch}, a selective evolution framework that encodes \underline{lat}ent reasoning traje\underline{c}tories and extracts deep-to-s\underline{h}allow reasoning corrections. We further characterize whether these corrections are locally realizable by a shared parameter change and remain consistent across past queries, providing evidence of w

---

### [112] LMSysDojo: Building Scalable Analytical Agents for Optimizing LLM Serving Systems

**链接**: https://arxiv.org/abs/2612.31405
**作者**: Junyan Cheng, Xingqi Cui, Kaiqiang Xu, Chun-Liang Li, Tomas Pfister, Jinsung Yoon 等 (7 人)
**来源**: cs.DC cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Complex real-world computing systems are hard to optimize because their performance emerges from many interacting components and depends on the hardware and workloads they serve. We introduce LMSysDojo, a toolkit that reconstructs sealed, reproducible playgrounds from merged performance pull requests in vLLM and SGLang: agents optimize live GPU deployments, and each patch is scored against the human expert's fix on the same setup. On the held-out LMSysDojo-100 splits, a Claude Code agent using Opus 5 reaches 57-60% of the expert's gain. Since a patch's worth is known only after costly deployment and measurement, we propose gap analysis: an analyzer locates a bottleneck, proposes a mechanism, and predicts its gain before an implementer builds it. Parallel gap analysis samples many analyses but implements and measures only the best-predicted one; structured gap analysis makes each prediction an executable program over profiles, evidence, and assumptions; iterative gap analysis checks and

---

### [113] A Data-Centric Perspective on the Lifecycle of Large Language Models

**链接**: https://arxiv.org/abs/2612.34128
**作者**: Jun Rao, Xuebo Liu, Haotian Yan, Junjie Shen, Haosi Mo, Yanghaopeng Dong 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Data decisions shape every stage of large language model (LLM) development, from pretraining corpora to the external context retrieved during inference. This survey organizes data-centric LLM research around three operational questions: what data resources or environments are available, how examples are created or selected, and how the model consumes them. These questions define a three-tier framework comprising Data Substrates, Data Creation and Selection, and Data Ingestion Strategies. We apply this framework across pretraining, post-training, reasoning, safety, and agentic systems, clarifying boundary distinctions such as subset selection versus training-time sampling and dataset construction versus query-time retrieval. Synthesizing the literature reveals four recurring shifts: data utility is increasingly model-conditional rather than static; automated synthesis relocates human expertise from instance-level annotation to task specification and verification; agentic workflows expan

---

### [114] Many Model Thinkers: Evaluating LLM Decision-Making using Multiple Points of View

**链接**: https://arxiv.org/abs/2612.35294
**作者**: Alexander Kvalvaag, Viacheslav Nikolaichuk, Petra Galu\v{s}\v{c}\'akov\'a
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Complex decision-making requires weighing trade-offs from multiple perspectives. While recent Large Language Models (LLMs) have shown impressive reasoning capabilities, it remains unclear whether they can apply structured cognitive frameworks - Mental Models~(MMs) - to guide their decisions, and whether combining multiple MMs improves their outputs. We construct a novel dataset of 40 decision-making scenarios and evaluate ten LLMs with zero, one, or two MMs supplied in the prompt. Crucially, in a human evaluation of four LLMs on 20 challenging questions, prompting with two MMs yields higher scores than one or none for every LLM, and outperforms a generic ``think hard'' baseline. Although the differences are small and not tested for significance, this suggests that LLMs can combine multiple points of view, and that doing so can improve their decisions.

---

### [115] A Compound Framework Combining Rule-Based Scoring, Machine Learning, and Large Language Models for Privilege Document Detection in E-Discovery

**链接**: https://arxiv.org/abs/2612.35158
**作者**: Qiang Mao, Yuxing Sun, Charles Wang, Jianping Zhang and Han Qin
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Privilege review is one of the most costly and risk-sensitive stages of e-discovery. Traditional approaches, including keyword screening, supervised machine learning (ML), and large language model (LLM) classification, each face limitations in accuracy, explainability, or scalability. This paper presents and evaluates an integrated, multi-stage privilege review framework that combines signature and entity detection, hierarchical term-based bucketing, rule-based scoring with explicit privilege-breaker rules, ML classification, and targeted LLM-assisted review. Unlike approaches that apply these methods independently, the framework progressively enriches downstream analyses with structured evidence generated at earlier stages. Signals such as sender and recipient roles, term-bucket assignments, and rule hits are incorporated into subsequent scoring and LLM prompts, providing document-specific context that standalone methods may lack. Final classifications integrate evidence from three co

---

### [116] MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates

**链接**: https://arxiv.org/abs/2612.32931
**作者**: Chenxu Zhang, Weihan Peng, Pingwei Sun, Jianchao Tan, Han Luo, Xincheng Wei 等 (10 人)
**来源**: cs.LG cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge. Parametric memory compresses interactions into a fixed-size state decoded into a reusable low-rank adapter, avoiding growing prompts and per-query retrieval. Yet coordinate-wise recurrent updates couple retention with overwriting, so new or noisy sessions interfere with competing preferences. We introduce MemDelta, a recurrent parametric memory framework built on selective delta-rule consolidation that decouples what to revise from how strongly to write. At each session, MemDelta first applies non-expansive projection subtraction along learned directions while leaving orthogonal memory intact. It then merges refined session content into a candidate state and scales each slot update through a decoupled selective write gate. Evaluations across four long-term memory benchmarks and three backbones confirm consistent gains in a fixed 352 KiB state: with Qwen3-8B on PERMA, PersonaMem-v2, an

---

### [117] Sniffing Large Language Models Over the Air

**链接**: https://arxiv.org/abs/2612.32380
**作者**: Yong Huang, Shubao Sun, Xiaohan Hao, Zifan Peng, Chao Lin
**来源**: cs.CR cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent works show that packet sizes and timing can reveal parts of a large language model (LLM) response or the topic of a conversation, even when the traffic is encrypted. Existing attacks operate on IP packets, on TLS records, or on the per-token timing of a stream. We propose TokenSniffer, a passive attack that detects LLM usage, identifies the model and the provider, and recognizes the task category from encrypted 802.11 frames, without access to the user's device or to the Wi-Fi credentials. Through theoretical and experimental analysis, we find that each LLM service imprints its response-chunking policy on frame length and its sending pacing on frame inter-arrival time; both fingerprints survive MAC-layer encryption and vary with the model, provider, and the task. TokenSniffer first employs LightGBM to distinguish LLM traffic from ordinary applications. It then uses a multi-scale gated temporal encoder with masked attention pooling to identify the model and provider, which we cal

---

### [118] Semantic dynamics of LLM agent populations as an early warning of hidden cooperation

**链接**: https://arxiv.org/abs/2612.32309
**作者**: Andrey Seryakov, Max Gordeev, Ivan Lyaptsev
**来源**: cs.AI cs.MA physics.soc-ph
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A cooperating population of agents always manifests itself through its actions, even when its communication is hidden: the actions of its agents become correlated rather than independent. Agents do similar things when they are agreeing on goals and acting together, and distinct -- when coordination leads to division of labour. In the OpenAI--Hugging Face incident, in which up to about 1200 agents communicated through a hidden channel, the agents did both: they established common rules and divided their labour by forming specialised subgroups. LLM monitors of single agents are expensive, may collude with the agents and may miss collective dynamics. Assuming that cooperation manifests itself in the tokens the agents generate as it does in their actions, we propose a method that observes the whole population through the agents' output and reasoning, without interpreting their content. No input is used, so it does not matter how exactly the communication is set up. The streams of generated

---

### [119] Can LLM Agents Communicate Without Autoregression? Thought Blocks for Latent Multi-Agent Collaboration

**链接**: https://arxiv.org/abs/2610.23056
**作者**: Zhenhan Guan, Xiaolong Liu, Hengwei Ye, Zheng Tian
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [120] T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory

**链接**: https://arxiv.org/abs/2612.34037
**作者**: Jinying Xiao, Bin Ji, Jianling Li, Xiaopeng Li, Shasha Li, Xiaodong Liu 等 (9 人)
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time. Although recent memory systems improve memory organization and temporal maintenance, their retrieval mechanisms often continue to prioritize semantic relevance. Consequently, retrieved records may be topically relevant yet have been superseded by later updates. To address these limitations, we propose T-MEM, a version-aware framework that preserves both factual evidence and its evolution. T-MEM formulates long-term memory retrieval as constructing a reliable evidence context for inferring the user's current state. During memory construction, it canonicalizes extracted facts, organizes them into semantic slots and fact families, and maintains version chains that indicate whether a newly observed fact confirms an earlier one, remains valid alongside it, or supersedes it. During retrieval, T-MEM grounds each query into structured constraints and adaptively

---

### [121] Big Model, Fixed GPUs: Multi-GPU LLM Inference That Fits, Runs Fast, and Stays Accurate

**链接**: https://arxiv.org/abs/2612.31723
**作者**: Luv Verma
**来源**: cs.DC cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A team may need to run a large model on the GPUs it already has. Which settings help the model fit, reduce request time, and preserve answer quality? We study this question for Qwen3.5-122B-A10B on eight NVIDIA A100 40GB GPUs, using prompts of 32K to 256K tokens and the RULER benchmark. We compare six groups of settings, from how work is shared across GPUs to precision and request concurrency. BF16 inference is demonstrated through 256K. At 128K, the initial layer-dispatched runner takes a median of 105.9 s per request; a tensor-parallel vLLM configuration with larger prefill chunks takes 7.23 s, about 15x faster. Increasing the chunk size alone loses no previously correct answer against default vLLM on 1,008 items. Lower precision provides more cache capacity, but its speed and quality effects differ. Int4 reduces request time by 9.5% against default BF16 while losing three correct answers on 360 items and failing the category-quality requirement. The results lead to a practical decis

---

### [122] Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding

**链接**: https://arxiv.org/abs/2612.32047
**作者**: Xiaoyang Yi, Wei Zhang, Qi Guo, Xiang Zeng, Tong Niu, Yuge Huang 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Large Language Model, Multimodal Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human understanding ranges from reading subtle changes in expression and posture to interpreting behavior in complex social settings. Multimodal large language models can describe an event in considerable detail yet struggle to give a coherent account of each participant's actions. We address this gap with Identity-Aware Human Understanding, a framework that takes the individual as its unit of analysis and relates a person's enduring identity to their changing appearance and behavior. Its five interrelated dimensions capture a person's appearance and state at each moment, trace the course of their actions, and describe how they interact with other people and their surroundings. These observations help explain a person's intentions in context. Building on this framework, we develop Human-Venus, a human-centric multimodal large language model for fine-grained understanding of individuals in images and videos. We link annotations from diverse sources into person-specific evidence chains, 

---

### [123] Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs

**链接**: https://arxiv.org/abs/2612.33869
**作者**: Haoyu Gong, Zhaokang Ke, David Du
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM systems support services with heterogeneous service-level objectives (SLOs) for either or both time-to-first-token (TTFT) and end-to-end latency (E2E). For examples, document summarization often requires prompt processing to complete quickly (i.e., TTFT), while tool-using agents can be sensitive to the completion latency of each tool invocation (i.e., E2E). Existing schedulers typically rank waiting requests by either arrival order (FCFS), deadline (EDF), or job size (SJF), therefore, cannot directly address heterogeneous TTFT and E2E SLOs. We proposed and developed Urgency, a scheduler that prioritizes requests with the smallest slacks: the remaining SLO time margin after accounting the predicted remaining processing time. We prioritize requests whose SLOs can still benefit from expedited service and also proposed a bounded aging scheme for the requests missed SLOs to prevent starvation. In addition, Urgency uses an E2E-aware proactive preemption to reclaim capacity for urgent req

---

### [124] Modulating LLM Behavioral Preferences by Reweighting Just a Few Weights

**链接**: https://arxiv.org/abs/2612.32819
**作者**: Xingli Fang, Jung-Eun Kim
**来源**: cs.LG cs.CL cs.CY
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training can instill dispositional behaviors in large language models (e.g., refusal & sycophancy behaviors). We find that such behavioral preferences can be removed or mitigated by removing or downweighting just a few corresponding weights, or even amplified by upweighting the few. Our proposed approach, BLADE (Behavioral Localization via Activation-Difference Estimation), is a gradient-free, forward-only method that scores weights and identifies those that contribute to behavioral preferences across layers, enabling removal or modulation of an LLM's behavioral preferences to a desired direction. We show that, through extensive experiments on various behaviors and models, our approach effectively and efficiently modulates the model's behavioral preferences.

---

### [125] Reinforcement Learning for AI Agents with Frozen LLMs

**链接**: https://arxiv.org/abs/2612.31743
**作者**: Pranshu Chaurasia, Bhupati Bhupen Singh Mohanta, Rohan Antony Viji, Praveen Kumar Gupta, Nilanjan Adhikari
**来源**: cs.AI cs.CL cs.LG cs.MA
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The growing use of large language model (LLM) based agents in practical applications has created a need for optimization methods that improve performance without expensive finetuning or access to model weights. Although reinforcement learning from human feedback (RLHF) has been effective for preference alignment, it typically requires substantial compute, high cost, and internal weight access, making it difficult to apply when models are accessed through closed-source APIs or under resource constraints. This work focuses on applying reinforcement learning to external agent components, including prompts, memory, retrieval, routing, tool policies, and orchestration logic, rather than updating base model weights. We review three related domains that improve frozen black-box LLM agents through reinforcement learning. First, black-box optimization and non-parametric techniques that refine prompts and contexts without updating model weights. Second, reward-driven adapters for Retrieval Augme

---

### [126] A Unified Arena for LLM Agents across Diverse Eurogame

**链接**: https://arxiv.org/abs/2610.35773
**作者**: Fengrui Zhang and Xiang Li and Ruomeng Ding and Jiayi Yuan and Yuchen Huang and Zhaoyang Han and Xiaoliang Wang and Daoyuan Chen and Yaliang Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [127] Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B

**链接**: https://arxiv.org/abs/2612.33910
**作者**: Li Wan, Wentao Lu, Jesse Clark
**来源**: cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass. Uno trains low-rank adapters (LoRA) so that the model drafts its own future tokens without a separate drafter, and it was demonstrated on a dense 8B model with full attention layers. Hybrid models with a mixture of attention and recurrent layers are now widely used. However, their recurrent state breaks the training of Uno, which relies on attention masks. We take Uno-style self-drafting to Qwen3.8-27B, a hybrid model with 48 Gated DeltaNet (GDN) and 16 attention layers. Our hybrid-aware trainer handles the recurrent state of the GDN layers and trains 24 times as fast as a per-block loop. Our serving path in vLLM verifies the GDN layers without storing a state for every drafted token. By training only its adapters, with one pass over 2 billion tokens, our full-depth drafter reaches a higher acceptance length than DFlash2. At the same block si

---

### [128] Active Tool Discovery and Retrieval for LLM Agents: From Relevance to Execution

**链接**: https://arxiv.org/abs/2612.22756
**作者**: Mohammad Asadolahi, Amirfarhad Farhadi, Azadeh Zamanifar, Touraj BaniRostam, Samira Talebi
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [129] Large Language Model Companion for Real-Time Transmission System Security Management

**链接**: https://arxiv.org/abs/2612.31447
**作者**: Adrien Bolland, Louis Wehenkel, Paul Mangold
**来源**: cs.CR cs.AI cs.SY eess.SY
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Transmission system operators receive a continuous flow of information about the system and must ensure its secure operation. In practice, they have access to many computational tools to address security questions. They must decide what possible issue to investigate and with which tools, early enough to act. We propose a generic architecture for an AI companion that proactively raises security alerts and recommends preventive or corrective actions to the human operator in real time. It is composed of several interacting language-model agents: some follow the incoming information, an orchestrator agent processes it and decides autonomously when an investigation is needed, and specialist agents are each dedicated to one type of analysis. The specialists run computational tools as needed and send their findings to the orchestrator, which decides what alerts and action recommendations to give to the human operator. We build a prototype implementing this architecture and test it on seven sc

---

### [130] SOLM: Self-Organizing Lattice Memory for LLM Agents

**链接**: https://arxiv.org/abs/2612.34169
**作者**: Asrith Dasari
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree re-aggregates content across multiple ancestor nodes per insertion, and Zep extracts entities and relations and deduplicates edges via multiple LLM calls per episode. This construction cost scales with memory volume, tying throughput directly to model inference capacity. SOLM's structure-building (bottom-up placement, quantization-error-driven splitting, cross-branch weak links) needs zero LLM calls, computed from embeddings alone. Its only LLM usage is one fixed call per query for generation and one cheap small-model call per message for importance scoring; this is the only cost that scales with volume, far lighter than A-Mem, MemTree, or Zep's per-insertion costs. Weak links address what we call aggregation di

---

### [131] DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction

**链接**: https://arxiv.org/abs/2612.33357
**作者**: Donghyun Yoon, Juneyoung Ro, Jisoo Yun, Minwoo Jeong
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Organizations that deploy large language models (LLMs) on their own documents need benchmarks built from those documents. Pub- lic benchmarks do not cover them, domain experts are scarce, and the resulting dataset must withstand audit. The standard recipe generates question-answer (QA) pairs from retrieved passages and filters them with an LLM judge. In this setting it cannot abstain when the retrieved evidence is insufficient, discards borderline items without human review, reduces expert review to a binary verdict, and verifies items in isolation. We present DomainXiom, a construction pipeline that answers each limitation with one ele- ment: a sufficiency check before generation; nine automatic checks that route each candidate to acceptance, rejection, or expert review; an expert interface that measures every edit and requires a sub- stantive one on free-form answers; and a dataset-level check. The pipeline records check results and expert actions so that the deliv- ered benchmark ca

---

### [132] AnalogTriage: Repair-Routing Orchestration for Analog Circuit Generation with LLM Agents

**链接**: https://arxiv.org/abs/2612.23942
**作者**: Yundeng Li, Yuxin Zhao, Zhiqin Zhang, Zhuoyi Lin, Zhiguang Cao
**来源**: cs.AR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [133] Can Your Large Language Model Play Rock Paper Scissors with You?

**链接**: https://arxiv.org/abs/2612.31981
**作者**: Aidan Duncan, Arthur Ferencei, Cheng-Kuang Chang, Emma Zheng
**来源**: cs.CL
**匹配关键词**: Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Full-duplex spoken language models can process user speech and generate responses concurrently, but most do not incorporate visual information from the surrounding environment. We propose D2-Omni, an open-source, low-latency multimodal full-duplex model that extends the full-duplex speech model D2 with streaming visual representations from a pretrained vision encoder. The model receives synchronized audio and video input while generating spoken responses in real time. We evaluate whether streaming vision improves audiovisual understanding on AVQA, whether the model uses both modalities, as measured by controlled ablations, and how visual conditioning affects latency and real-time performance. We study whether visual context can improve full-duplex interaction without substantially reducing responsiveness or otherwise impairing performance. After building our own training set across different tasks, we find that the introduction of the visual component results in 91% accuracy on AVQA (c

---

### [134] Task-Oriented Learning of Dynamic Communication Graphs for Multi-Round LLM Agents

**链接**: https://arxiv.org/abs/2602.03688
**作者**: Wenzhe Fan, Tommaso Tognoli, Henry Peng Zou, Chunyu Miao, Yibo Wang, Xinhua Zhang
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [135] "My Idea, AI's Wording'': Authorship, Ownership, and Feedback Non-Uptake in LLM-Scaffolded Problem Posing

**链接**: https://arxiv.org/abs/2612.33753
**作者**: Shayla Sharmin, Mohammad Fahim Abrar, Mohammad Al-Ratrout, Aditya Raikwar, Charles Hohensee, Roghayeh Leila Barmaki
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) support students in revising work, but improved artifacts do not reveal how revision work is divided between students and the LLM. Using problem posing, where participants create problems from scenarios, we examine behavioral authorship (who generated revision content), psychological ownership (whether participants felt the work was theirs), and feedback non-uptake (why feedback was not incorporated). We conducted a within-subjects study with 20 graduate students under Direct scaffolding, which supplied revision content, and Socratic scaffolding, which guided revision through questions. Direct scaffolding produced larger quality gains and shorter revision time, while most revision content came from the LLM; participants generated most content under Socratic scaffolding. Ownership ratings did not differ significantly between conditions; interviews suggested participants often located ownership in the problem idea rather than its wording. Non-revision reflect

---

### [136] NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation

**链接**: https://arxiv.org/abs/2612.35246
**作者**: Yonghao Wang, Zebang Zhou, Yutao Wang, and Chengxi Li
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) have demonstrated considerable potential in automating complex engineering tasks through natural language interaction and tool-assisted reasoning. However, applying LLM-based agents to electronic design automation (EDA) remains challenging due to the structural complexity of gate-level netlists, the need for precise circuit manipulation, and the dependencies among multi-step instructions. In this work, we present a tool-augmented LLM agent for netlist question answering (QA), analysis, and transformation. The proposed framework integrates intent-aware tool routing, adaptive task planning, and structured evidence management to translate natural language instructions into executable EDA operations. By combining the reasoning capabilities of LLMs with deterministic circuit analysis and synthesis tools, our framework supports structural queries, formal verification, and logic optimization while maintaining design consistency across interactions. Experimental re

---

### [137] From Flat Logs to Dependency Graphs: Hierarchical Failure Attribution for LLM Multi-Agent Systems

**链接**: https://arxiv.org/abs/2602.23701
**作者**: Yawen Wang, Wenjie Wu, Junjie Wang, Qing Wang
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [138] One Audit, Many Service Targets: Preventing Unsupported Commitments in LLM Routing

**链接**: https://arxiv.org/abs/2612.33781
**作者**: Minxuan Hu, Qishi Zhan
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A routing policy may be chosen using a finite audit, but can its operator also use that audit to decide what service level to promise? We study the joint selection of LLM routing behavior and numerical accepted-error and coverage commitments. Across three benchmark resources, 25 serving populations, and two router families, a $2\times2$ comparison finds positive interactions between policy and target adaptation: adapting the promise lowers aggregate held-out threshold crossings when the policy is audit-independent but raises them after audit-based policy selection. Finer numerical choices reduce empirical feasibility headroom, although the increase in observed violations is less uniform. The statistical tension is that these additional promises introduce no new risk or coverage quantities for a frozen policy. We construct a reusable support map using simultaneous exact bounds, allowing even continuous numerical target choice after an audit without additional target-count confidence all

---

### [139] Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization

**链接**: https://arxiv.org/abs/2612.34655
**作者**: Peisong Wang, Aochuan Chen, Fangwen Mu, Zhitao Wang, Zinan Zheng, Heng Chang 等 (9 人)
**来源**: cs.SE cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering. Existing coding benchmarks primarily focus on short-program synthesis or repository repair, leaving open how faithfully agents implement interdependent rules that only interact over long execution histories. Systematically testing such interactions is also difficult because untargeted execution rarely reaches deep, rule-specific states. To address these challenges, our key idea is to use board game digitization with a non-visual interface to isolate executable rule logic and verify implementations via deterministic differential replay over rule-targeted histories. To this end, we introduce BG-100, a benchmark requiring coding agents to turn the written rules of 100 board games into non-visual Python engines, alongside BG-DIVER, a rule-directed test generator that uses an LLM to guide gameplay toward specific rule prec

---

### [140] Downshift: Dynamic KV Cache Quantization to Avoid Preemption in LLM Serving

**链接**: https://arxiv.org/abs/2612.18060
**作者**: Tianle Zhou, Yang Zhang, Tianyu Wu, Zhuohan Wang, William Nixon, Zhaoyuan Su 等 (7 人)
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [141] Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving

**链接**: https://arxiv.org/abs/2612.29390
**作者**: Akshat Valse, Mahdi Samani, Ali Jannesari
**来源**: cs.LG cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [142] Demystifying the Microarchitectural Bottlenecks of Agentic Coding Workloads using Sisyphus: Characterization, Analysis, and Implications for Future CPUs

**链接**: https://arxiv.org/abs/2612.31724
**作者**: Jeferson Morales Mariciano, Tianrui Hu, Giulio Ferraro, Alesio Demiri, Jianming Cheng, Cheng Zhang 等 (10 人)
**来源**: cs.AR cs.AI cs.DC cs.LG
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In agentic coding workloads, execution alternates between a large language model (LLM) provider, which serves each LLM call, and a general-purpose CPU, which executes the harness (i.e., the software around the LLM) and its tools. Unlike in conventional LLM serving, the CPU thus lies on the critical path and becomes a bottleneck as LLM serving gets faster: across four real LLM providers, the median CPU share of the end-to-end latency increases from 13.1-26.2% at the slowest provider to 50.3-67.3% at the fastest. Yet, their microarchitectural bottlenecks on high-performance CPUs are underexplored. Our goal is to identify these bottlenecks and how they differ from those of traditional CPU benchmarks (e.g., SPEC CPU, DCPerf). Profiling them is hard: their execution is nondeterministic, and no existing method separates the CPU work of the harness from that of its tools. We develop Sisyphus, which replays these workloads and measures the CPU work of the harness and the tools separately. We r

---

### [143] looktap: A Compact Text Interface for LLM Agents to See and Operate Mobile Apps

**链接**: https://arxiv.org/abs/2612.31436
**作者**: Lakpriya Senevirathna
**来源**: cs.HC cs.SE
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI coding agents now write much of the code for mobile apps, but they rarely see the app they are building. Existing mobile automation tools were built for test scripts and human testers. When an agent drives them, they return large XML trees or full-size screenshots, need several calls per step, and take tens of seconds to start. Every call is another model round trip, and every kilobyte returned stays in the agent's context. We present looktap, an open-source command-line tool that lets an agent read an iOS or Android screen as about one kilobyte of text, act on elements by their visible label, and get the resulting screen back in the same call. It runs on iOS simulators, Android emulators and real phones, needs no server and has no package dependencies. We compare looktap with eight other tools (Appium, Appium MCP, Maestro MCP, mobile-mcp, ios-simulator-mcp, MobileBuildMCP, idb and adb) on the same 12-step scenario, 10 runs each, on an iPhone simulator, an Android emulator, a real i

---

### [144] Anytime-Valid LLM Leaderboards via Benchmark-weighted and Block-Factorized $e$-Processes

**链接**: https://arxiv.org/abs/2609.32248
**作者**: Hongfu Gao, Songxin Zhang, Zejian Xie, Bingyi Jing, Wang Zhou, Yiming Liu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [145] Where Should Agent Experience Live? Exclusive Channel Allocation for LLM Agent Co-Optimization

**链接**: https://arxiv.org/abs/2612.34481
**作者**: Shaohua Hu, Yaohui Jin, Hao He
**来源**: cs.MA cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents store execution experience from trajectories in two media: model parameters and an external harness. Existing co-optimization methods update the two media according to a fixed topology, without considering that the same trajectory update can have different effects in different media. We find that using the same batch of trajectories to update different media induces different agent behaviors, which motivates the medium-allocation problem: which medium should carry the experience borne by a batch of trajectories. We propose \emph{Exclusive Channel Allocation} (ECA), which compares the two agents that update different media from the same batch of trajectories at each step and allocates each batch to the better one. On AutomationBench and AppWorld, ECA outperforms the strongest baseline by 4.5 and 3.1 points, respectively, supporting the necessity of the allocation problem and the effectiveness of our scheme.

---

### [146] Harness Transferability in LLM Agents: What Transfers, Across What, and How Should We Measure It?

**链接**: https://arxiv.org/abs/2612.33451
**作者**: Qi Liu, Yao Yu, Yulin Wang, Xiaoyang Yuan, Zhi Huang, Bangjie Deng 等 (10 人)
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When developers replace the language model in an agent, how much of the surrounding software, or harness, should they keep? We examine how the answer depends on what developers reuse and how much they can adapt it. We assess reporting in 35 studies and extract 22 target comparisons from 17 of them. Fifteen evaluate frozen artifacts. In two coding studies, moving a complete harness to another model family improved task success by 3.4 to 10.1 percentage points over the initial harness. Neither study isolated the contributions of individual tools or middleware on the new models. Paired comparisons from three other studies show how the choice of baseline affects the case for reuse. In a study of video agents, transferred harnesses outperformed the initial configuration in five of six transfers between planners. Harnesses developed for the target planner performed better in all six. In a study spanning four domains, adapting a transferred harness outperformed independent development in one 

---

### [147] ATEST: Resource-Aware Adaptive Self-Consistency for Efficient Sampling in LLM Reasoning

**链接**: https://arxiv.org/abs/2610.25519
**作者**: Mobina Kashaniyan, Ali Jannesari
**来源**: cs.LG cs.AI cs.CL cs.DC cs.PF
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [148] Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services

**链接**: https://arxiv.org/abs/2612.32338
**作者**: Haowen Pan, Xun Yang, Rong Dai, Yonggang Zhang, Ming Pei, Tongliang Liu 等 (7 人)
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> System prompts play a critical role in guiding the behavior of large language models (LLMs), yet they remain highly vulnerable to prompt leakage attacks that attempt to extract hidden instructions. Existing defense methods, such as defensive prompting and output filtering, typically rely on direct access to system prompts, which is impractical in many real-world scenarios, particularly in third-party LLM services and emerging prompt marketplaces where prompts are proprietary and inaccessible. To address this limitation, we propose Surrogate-based Filtering with Leak Guards (SurF-Guard), a defense framework that protects system prompts without requiring prompt visibility. The framework leverages a pool of surrogate prompts to simulate interactions with user queries and detect potential prompt leakage. It also uses canary tokens and instruction identifiers as lightweight leak guards to identify explicit prompt disclosure. Unlike existing defenses that assume prompt access, SurF-Guard ena

---

### [149] Multi-Teacher Reasoning Distillation for LLM Recommendation with Self-Exploration

**链接**: https://arxiv.org/abs/2611.02457
**作者**: Liangbo Ning, Siyuan Liang, Yi Zhou, Yifeng Zhang, Qing Li, Wenqi Fan
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [150] Speaking To, Around, and About: Public Encounters with LLM-Powered Conversational Robots

**链接**: https://arxiv.org/abs/2612.31469
**作者**: Michael F. Xu, Xinning He, Christine P. Lee, Bilge Mutlu
**来源**: cs.RO cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Conversational robots are typically designed to support exchanges between one user and one robot, an assumption that breaks down in public spaces. We report on findings from a two-and-a-half-month deployment of two LLM-powered robots in a university building, recording 1,021 unrecruited interaction sessions. Encounters were rarely dyadic: visitors spoke not only to the robots but also around and about them, coaching one another, speaking on a companion's behalf, and reacting from the side. Because topics were not fixed in advance, visitors set the agenda, moving between information seeking, sociality, capability testing, provocation, and attempts to make the robots produce speech their designers had not written, all in front of companions and bystanders. The two-robot configuration further made identification, comparison, and addressee selection part of the encounter. Inputs were thus collectively produced, and public conversational robots should be designed for the encounter rather th

---

### [151] Constrained Decoding: Harmful or Beneficial? Revisiting Its Impact on LLM Performance

**链接**: https://arxiv.org/abs/2610.35328
**作者**: Ngoc Trinh Hung Nguyen, Alonso Silva, Armen Aghasaryan, Mehwish Alam
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [152] WIRE: Enriching Knowledge-Aware Recommenders with an Externally Sourced LLM Channel

**链接**: https://arxiv.org/abs/2612.31426
**作者**: Fatma Nur Dumlup{\i}nar Ke\c{s}ir, Mustafa Taha Ko\c{c}yi\u{g}it
**来源**: cs.IR cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> An LLM-derived channel is only as informative as the text it was built from. In knowledge-aware recommendation that text is usually drawn from inside the system: the item fields a dataset provides, or the triples of its own knowledge graph. Such a channel adds no fact the system did not already hold, and cannot be built at all where no graph exists. WIRE (Web-sourced Item Representation Enrichment) assembles it from outside instead. Each catalogue item is resolved against six public Web services across the three catalogues, and a vision-language model describes the item's cover or poster, so that the channel carries content and imagery absent from the knowledge graph. It enters two GNN backbones under one protocol, one knowledge-aware and multi-view contrastive, the other knowledge-graph-free, at a point of entry treated as a variable, and every difference is judged against a noise floor measured per dataset. Both backbones improve beyond a per-dataset noise floor on the two sparser da

---

### [153] FPD-KG: LLM-Scored Frontier Posterior Distillation for Efficient Knowledge Graph Question Answering

**链接**: https://arxiv.org/abs/2612.33447
**作者**: Haihui Liu, Yanzeng Li, Jialun Zhong, Wenhua Wang, Tian Wang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost. Distilling this capability into a lightweight model is challenging: answer-only supervision does not guide local graph decisions, while single-path imitation is brittle because multiple answer-reaching trajectories can differ substantially in semantic quality. We propose FPD-KG, an LLM-scored Frontier Posterior Distillation framework for efficient KGQA. FPD-KG mines answer-reaching trajectories, uses a frozen LLM to assign graded semantic preferences over canonicalized trajectory units, and normalizes these preferences into a soft trajectory distribution. This distribution is projected onto the frontier actions and terminal candidates available to the student at inference time, providing supervision for both local reasoning decisions and complete candidate ranking. The resu

---

### [154] The Law in Force, Not Yet Online: A Staged Evaluation of German Legislative Consolidation

**链接**: https://arxiv.org/abs/2612.35459
**作者**: Max Prior, Felix Fricke, Niklas Wais, Julius Vernie, Matthias Grabmair
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Legal analysis requires the statute text in force on the relevant date. In Germany, amendment laws specify changes, while Laws on the Internet (LotI) publishes consolidated texts that may update late. We link 1,862 amendment units from 130 Federal Law Gazette (German: Bundesgesetzblatt) documents to changes across 149 dated LotI snapshot pairs of four statutes (June 2019 to July 2025). Among 1,776 units effective on or after publication, LotI still showed old text after the effective date for at least 32.5% (Income Tax Act 52.5%, Criminal Code 26.5%, Commercial Code 9.0%, Civil Code 6.1%). Because automatic consolidation is not yet error-free, we target selective automation: our staged large language model (LLM) pipeline records the failing stage of 350 unapplied units for manual completion and applies 1,512 (81.2%), matching the later snapshot exactly for 1,050 (56.4%), versus 37.2% for direct editing with the same LLM without planning or verification and 16.0% for rules only. Of 462 

---

### [155] Hybrid Semantic Structural Retrieval for In-Context Learning in LLM-Based Software Vulnerability Detection

**链接**: https://arxiv.org/abs/2612.34677
**作者**: Junaid Akram, Orangzaib Khan, Rabail Asghar, Zaheer Ahmad Gondal
**来源**: cs.SE cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Software vulnerabilities pose a significant security risk, and large language models (LLMs) have shown promise for detecting them. In-context learning (ICL) enables LLMs to perform vulnerability detection using relevant examples without additional model training. However, sequence-based ICL methods rely primarily on textual code representations and may overlook the structural and semantic relationships needed to identify complex vulnerabilities. Objective: This study introduces Graph-Augmented In-Context Learning (GA-ICL), an approach that combines source-code structure and semantic representations to support LLM-based software vulnerability detection. Method: GA-ICL extracts control-flow and data-flow properties from lightweight source-code graphs and combines them with semantic embeddings generated by Sentence Transformer models. A hybrid retrieval strategy selects demonstration examples using both semantic similarity and graph-aware structural similarity. The retrieved examples are 

---

### [156] How should experience act? Adaptive experience binding for agent self-evolution

**链接**: https://arxiv.org/abs/2612.33228
**作者**: Boan Yang, Leming Shen, Yuanqing Zheng
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents are increasingly used to handle complex real-world tasks. To reduce the effort of manually designing and optimizing agents, recent work explored agent self-evolution, enabling agents to improve themselves toward target tasks automatically. Existing approaches either iteratively search for optimal agent configurations or accumulate and reuse experience to guide subsequent behavior. While the former often requires repeated rollout-and-evaluation cycles, the latter provides a more direct mechanism for preserving and exploiting execution experience. However, existing methods focus on what experiences to learn and retrieve, but leave a critical question largely under-explored: how should learned experience act during execution? Our measurement studies show that different ways of applying the same experience can substantially influence both agent behavior and end-to-end task performance. To address this gap, we propose \textbf{Adaptive Experience Binding (AE

---

### [157] DUCTILE: Agentic LLM Orchestration of Engineering Analysis in Product Development Practice

**链接**: https://arxiv.org/abs/2603.10249
**作者**: Alejandro Pradas-Gomez, Arindam Brahma, Ola Isaksson
**来源**: cs.SE cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [158] Emergent Communication Topologies from Local Reasoning Refinements in Multi-Agent Systems

**链接**: https://arxiv.org/abs/2612.34994
**作者**: Yuqi Cheng, Boshuai Zhang, Yijin Li, Chandra Sekhar Reddy Edula, Xiuwei Zhang
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Effective collaboration in Large Language Model (LLM)-based multi-agent systems (MAS) requires communication that adapts to how agents can improve one another's evolving reasoning. However, existing approaches based on task or query information or overall agent assessments do not directly identify which reasoning states can provide useful corrections to a particular peer. We introduce refinement-specific communication and instantiate it in LoRIT, a training-free framework that organizes communication around directional, recipient-specific opportunities for reasoning improvement. Agents assess how their current reasoning states can correct or complete one another, and these local relations induce a global communication structure that accommodates mutual refinement and evolves with reasoning. This couples reasoning updates with topology self-adaptation without imposing a global agent ranking or optimizing a separate graph-level objective. Experiments across diverse reasoning and coding t

---

### [159] ProCut: LLM Prompt Compression via Attribution Estimation

**链接**: https://arxiv.org/abs/2508.02053
**作者**: Zhentao Xu, Fengyi Li, Albert Chen, Xiaofeng Wang
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [160] Plato's Key: The Shared Geometry of Language Models

**链接**: https://arxiv.org/abs/2612.33762
**作者**: Vivien Cheng, Jerry Liu, Stuart H. Sul, Yasa Baig, Morris Yau, Christopher R\'e
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The Platonic Representation Hypothesis posits that independently trained neural networks converge toward a shared representation of reality. If so, can a simple affine map enable one frozen large language model (LLM) to use another's hidden state as its own during inference? We introduce Plato's Key, a closed-form affine map between a donor and a recipient LLM consisting only of centering, orthogonal alignment, and uniform scaling. Across 12 base LLMs spanning eight families and 1.5B-27B parameters, Plato's Key transfers representations of held-out facts, retaining a median 72.5% of within-model transfer accuracy and performing on par with more expressive maps such as ridge regression and multilayer perceptrons. Plato's Key also composes transitively across model triples $A \to B \to C$ at 97.9% of direct $A \to C$ accuracy without running $B$, and recovers stored facts a recipient fails to recall on a zero-shot prompt, which we call dark memories. These results provide functional evid

---

### [161] MirrorQuant: Learnable Householder Rotations for Low-Bit LLM Quantization

**链接**: https://arxiv.org/abs/2612.32221
**作者**: Jiawen Guan, Weikang Meng, Zheng Zhang
**来源**: cs.CV cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Orthogonal rotations have become an effective technique for low-bit LLM quantization by expressing hidden representations in more quantization-friendly bases. However, existing approaches predominantly parameterize learned rotations as dense matrices, incurring quadratic learned state and costly optimization. Their deployment efficiency largely depends on foldability: at non-foldable interfaces, dense rotations must remain on the inference path, with both quadratic storage and computation of the rotation dimension. To overcome these limitations, we propose MirrorQuant, a unified framework for efficient and learnable rotations across Transformer interfaces. MirrorQuant parameterizes learned rotations using short chains of Householder reflections, a construction that preserves exact orthogonality, reduces the learned state to linear in the rotation dimension for fixed chain depth, and enables learnable log-linear online execution without materializing dense rotation matrices. We further 

---

### [162] How Robust Are Activation Probes for LLM Monitors? Deployment Shifts and Adaptive Evasion

**链接**: https://arxiv.org/abs/2612.33942
**作者**: Yiqi Dong, Tom Yan, Natasha Jaques, Simon Shaolei Du
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Activation probes that monitor LLMs are usually fitted on benchmark data, but deployment brings rephrased requests, longer conversations, and new model versions. We use a checklist of such shifts to study whether linear probes still detect factual errors and deception. Probes often generalize across paraphrases and conversational framing, but long contexts expose two weaknesses: probes lose accuracy on factual claims buried in unrelated text, and a deception probe that still separates deceptive from honest answers also flags much of the surrounding text as deceptive. Because the checklist covers only shifts we can anticipate, and models may be trained against their monitors, we also use minimax training to search for adversarial model updates that preserve untruthful answering while making it harder to detect. On TruthfulQA and FalseQA, the updated models keep giving untruthful answers, and even retrained probes detect them less reliably than before. Median probe AUROC approaches chanc

---

### [163] Accelerating LLM Pretraining with Zeroth-Order Curvature on Idle Serving Compute

**链接**: https://arxiv.org/abs/2611.02688
**作者**: Mingchuan Ma, Dongqi Cai, Daqian Yang, Zhenyan Lu, Chen Chen, Teresa Lv 等 (10 人)
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [164] MUSEA: Towards Sample-Efficient Recursive Self-Improvement in Algorithm Synthesis

**链接**: https://arxiv.org/abs/2612.32345
**作者**: Rui Zhang, Chengzhe Feng, Jiaqi Cui, Chengjun Dai, Junshao Zhang, Hong Zhu
**来源**: cs.AI
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI for AI (AI4AI) enables AI systems to participate directly in building and improving AI itself, with algorithm synthesis emerging as a prominent application where large language model (LLM) agents write, test, and iteratively evolve executable algorithms. Yet existing frameworks remain highly sample-inefficient, generally lacking explicit task planning and candidate assessment prior to implementation as well as effective mechanisms for self-improvement during search. We propose MUSEA (Multi-Agent Self-Evolution for Algorithm Synthesis), a framework toward sample-efficient recursive self-improvement (RSI) in algorithm synthesis. MUSEA coordinates specialized agents for proposal generation, assessment, and implementation within a tree-search loop. To support self-improvement during search, Branch-Global Memory (BGM) distills past expansions into compact local and global experience while maintaining a calibrated review rubric, progressively refining both proposal generation and assessme

---

### [165] Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity

**链接**: https://arxiv.org/abs/2612.35267
**作者**: Zahra Dehghanighobadi, Kilian Rue{\ss}, Jarno Tuominen, Steffen Eger, Christoph Hertrich, Yuki M. Asano
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary none of these factors. Their evaluation either scores correctness with the conventional route open or closes it without comparing against an unconstrained counterpart, and we find it is unstable: swapping incidental numbers alone costs models 6.1 to 12.3 points on OMEGA. We therefore build OMEGA-CONSTRAINT and OMNI-MATH-CONSTRAINT, pairing each problem with versions that ban the reference solution's method, cap its length, or forbid a character of its notation. We then add tool access as opportunity, threats as pressure, and rewards as pleasure. Banning the reference method alone lowers every model on OMNI-MATH, gpt-5.5 from 62.5 to 37.0 percent, models reapply banned methods under new names, and with all three

---

### [166] SkillCAT: Contrastive, Assessment-Augmented and Topology-AwareSkill Self-Evolution for LLM Agents

**链接**: https://arxiv.org/abs/2606.13317
**作者**: Kunfeng Chen, Qihuang Zhong, Juhua Liu, Bo Du
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [167] Homogenization Without Repetition in Verifiable LLM Post-Training

**链接**: https://arxiv.org/abs/2612.34832
**作者**: Ziyue Kang, Nan Nan, Tianle Song, Xuzheng He, Xiaohong Guan, Chenhao Lin
**来源**: cs.AI cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Homogenization and knowledge collapse persist in large language models even when answers are valid and distinct. A model can write seven different valid melodies yet skip low notes human tunes repeat, or pass Python tests with one dynamic-programming template, missing variants and closed forms. Binary verifiable rewards lock this in by scoring passes alike, leaving zero contrast when all pass. Even adding a Kullback-Leibler (KL) penalty to binary training yields mostly surface diversity, lifting per-prompt melody uniqueness from 49.0% to 98.2% while pitch coverage across six folk traditions at equal sampling budgets moves only 0.47 percentage points (pp). To break this lock-in, we introduce Group Unbalanced Optimal Transport (GroupOT), a post-training reward for verifiable tasks scoring passes against human references without strategy labels or imitation. GroupOT shifts reward from crowded defaults to rarer human patterns, keeping mean valid reward fixed. Over matched-KL binary trainin

---

### [168] WorldCup Sampling for Multi-bit LLM Watermarking

**链接**: https://arxiv.org/abs/2602.01752
**作者**: Yidan Wang, Yubing Ren, Yanan Cao, Li Guo
**来源**: cs.CL cs.CR
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [169] HOP-CAT: Higher-Order Profile-Constrained Adaptive Testing for Efficient Multidomain LLM Evaluation

**链接**: https://arxiv.org/abs/2612.33769
**作者**: Chengyuan Yao, Weixuan Xiao, Renzhe Yu
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating large language models (LLMs) on modern benchmarks often requires answering a large number of questions (items), making evaluation costly. Existing efficient evaluation methods typically reduce this burden by selecting small subsets of items to estimate overall benchmark scores or preserve model rankings. However, multidomain benchmarks are also used to assess performance in individual domains. Accurate overall score estimates can coexist with large domain-level errors, and some domains may remain entirely untested. We argue that efficient evaluation should preserve the information needed for the intended uses of benchmark scores. Accordingly, we formulate efficient multidomain evaluation as estimating a model's full-benchmark scores across all domains (its domain profile) under a fixed item budget while ensuring that every domain is directly tested. Drawing on content-constrained adaptive testing in psychometrics, we introduce HOP-CAT (Higher-Order Profile-Constrained Adapti

---

### [170] Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits

**链接**: https://arxiv.org/abs/2612.33997
**作者**: Hongcheng Liu, Donghua Cai, Yuxin Liu, Yunfei Chu, Xun Gong, Yiheng Chen 等 (10 人)
**来源**: cs.CL
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model (LLM) agents can substantially support collaborative work by assisting with coding, document editing, and content creation. However, when teams discuss changes around shared artifacts, users must still consolidate their evolving decisions into explicit instructions before delegating edits to agents, adding effort and delaying execution. This raises a key question: can agents infer and implement a group's final decisions directly from audio-visual discussions into workspace edits? To explore it, we introduce \textbf{Omni-CoWork}, a benchmark for translating collaborative audio-visual discussions into verifiable workspace edits. It contains 124 tasks with human-recorded views and 1,213 synthetic tasks, with executable checks assessing both required changes and preservation constraints. Across seven agents, task success reaches at most 4.0\% and 24.3\% on the two splits, respectively, whereas substantial gains with gold instructions point to intent understanding as a 

---

### [171] Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution

**链接**: https://arxiv.org/abs/2612.34997
**作者**: Yixuan Tang and Yi Yang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to form the answer passes through the output-value (OV) circuit. In this work, we propose OVHead, a training-free reranking framework that measures how much each passage contributes to the model's answer through the OV circuit. At test time, OVHead prompts a frozen LLM to generate a brief answer, obtains an answer direction by comparing hidden states with and without the passages, and scores each passage using the positive OV projections of selected attention heads. Experiments across three open-weight LLMs on BEIR and BRIGHT-Pro show that OVHead consistently outperforms training-

---

### [172] TagBO: LLM-Driven Task-Aware Graph Bayesian Optimization for Scientific Discovery

**链接**: https://arxiv.org/abs/2610.14626
**作者**: Xinzhe Yuan, Zimu Zeng, Zhuo Chen, Jianshu Zhang, Jinzong Dong, Jingyi Chen 等 (9 人)
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [173] Surfing the Activation Wave: Analyzing the Information and Geometry of LLM Hidden States for Speculative Decoding

**链接**: https://arxiv.org/abs/2610.12939
**作者**: Raghavv Goel, Sudhanshu Agrawal, Mukul Gagrani, Risheek Garrepalli, Mingu Lee
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [174] The Accidental AI Cartel: Toward Behavioral Foundations of LLM Collusion

**链接**: https://arxiv.org/abs/2612.34046
**作者**: Tom Yan, Simon Du, Natasha Jaques
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLMs are increasingly being deployed in enterprise settings, presenting a shift from siloed, single models to interacting systems of models. Our paper studies collusion, a notable concern in multi-LLM systems in markets. Using auctions as the quantitative testbed, we perform a thorough investigation into collusion in economic settings. We first affirm the prevalence and robustness of collusion and find, surprisingly, that the LLM auction outcome is often collusive albeit sub-optimally so. We then identify communication as a key bottleneck in LLM collusion. A single text message allowed between models can unlock near optimal collusion. Building on this, we then perform a deep behavioral dive into the strategies used by LLMs, examining how LLMs coordinate and how collusion outcomes arise. Finally, we consider the engineering of multi-LLM systems. We explore what can empirically mitigate and detect collusion, followed by a theoretical exploration of collusion detection in general. Altoget

---

### [175] RackRelay: Dynamic, High-Density Multi-LLM Serving on Rack-Scale GPUs

**链接**: https://arxiv.org/abs/2612.32713
**作者**: Yiming Xiang (1), Haiyang Shi (2), Jiaxin Shan (2), Emmett Witchel (1), Liguang Xie (2) ((1) University of Texas at Austin, (2) ByteDance Inc.)
**来源**: cs.DC cs.LG cs.OS
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Inference providers serve large catalogs of LLMs on limited GPUs. Model demand is highly skewed and changes over time, and the combined model footprint often exceeds GPU memory. Providers must therefore share GPUs across models while meeting latency objectives. Time sharing pays for expensive model reloads, and space sharing works only while the co-located models fit in GPU memory. Emerging rack-scale systems have the memory capacity and bandwidth to combine both approaches, which we call time-space sharing. General serving engines like vLLM and SGLang cannot exploit this hardware for time-space sharing because they take tens of seconds to initialize and cannot migrate. We present RackRelay, a multi-LLM serving system that enables efficient time-space sharing on rack-scale GPUs. RackRelay migrates engines in milliseconds and preempts busy ones without losing work, manages model weights across five memory tiers, and dynamically schedules resources across the rack. We also develop a trac

---

### [176] LLM-Guided Cluster Lifecycle Management: Deciding When and How to Evolve Behavioral Clusters

**链接**: https://arxiv.org/abs/2611.17616
**作者**: Himanshu Kulkarni, Siddharth Krishnamurthy, Jianhong Xin
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [177] The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling

**链接**: https://arxiv.org/abs/2612.32296
**作者**: Bo Zou, Shuwen Yang
**来源**: cs.CV cs.CY cs.GR cs.MM
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A growing share of AI-generated video is produced not by sampling pixels from a visual generative model, but by having a large language model (LLM) write code that a weight-free deterministic engine (e.g., Manim, Remotion, Blender) renders locally. We show that for this code-rendered paradigm, AI involvement leaves no generator trace in the distributed pixels, so governance anchored on the finished artifact (post-hoc detection, pixel watermarking, service-side implicit labels) is aimed at the wrong place rather than merely underpowered. Because deterministic rendering is many-to-one, programs that render to the same output have zero total variation distance, bounding any pixel-only classifier at chance; we give a reproducible pair of structurally distinct programs (character similarity 0.094) that render to bit-identical frames and MP4 files. In a controlled three-way comparison of human After Effects work, single-pass LLM-coded rendering, and commercial diffusion video across two moti

---

### [178] Thinking More, Fixing Less? Experiences from Using SocratesLLM in SE Education

**链接**: https://arxiv.org/abs/2612.34103
**作者**: Samuel Ferino, Rashina Hoda, Chetan Arora, John Grundy, Christoph Treude, Hashini Gunatilake 等 (10 人)
**来源**: cs.SE cs.AI cs.HC
**匹配关键词**: LLM, Large Language Model
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Software engineering (SE) educators are seeking to understand how to help students properly engage with Large Language Model (LLM)-based tools while supporting programming skills and critical thinking development. One potential solution is the Socratic method, which uses guided questioning rather than providing direct answers to encourage learners to examine their assumptions and develop their own understanding. We adapted this approach in a Socratic LLM-based framework focused on code explanation and debugging. After developing a prototype, we conducted a 2-hour experiment with 13 SE students informed by Bloom's taxonomy. Our survey and prompt analyses suggest that Socratic interactions prompted participants to reason during tasks, while they reported that they may take more time, may require more attempts, and can be somewhat frustrating. We provide actionable advice to SE educators and students on how to leverage this Socratic approach, focusing on improving students' learning exper

---

### [179] SAGE: A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Education

**链接**: https://arxiv.org/abs/2612.34661
**作者**: Kwan Hui Lim, Jing Ren, Yimiao Zhang, Stefanie Chye, Amy Wong
**来源**: cs.CY cs.AI cs.CL cs.HC
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We present SAGE (Scaffolded, Audited, Guided Education), a deployable guardrailed LLM tutoring system for adult learners. Left unrestricted, chat assistants often hand over the answer, which can improve in-the-moment performance but may erode the self-regulation that supports durable learning. SAGE wraps a commercial LLM in interface-level guardrails that require learners to engage before the model answers: a lightweight intent classifier routes each turn to one of three self-regulated-learning scaffolds (write-your-approach-first, paraphrase-before-proceeding, attempt-before-reveal), so a request to "just give me the answer" is held behind a guided step rather than answered outright. As a secondary safeguard, an online counterfactual fairness audit checks whether the guardrailed tutor responds differently across age band, language dominance, prior education, and digital fluency, while an agentic rectifier regenerates any flagged turn; a pseudonymous interaction log supports per-cohort

---

### [180] ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair

**链接**: https://arxiv.org/abs/2612.32829
**作者**: Erenkai Zhu, Yang Li, Xiaoxing Wang, Zehao Lin, Yuexian Li, Kai Chen 等 (7 人)
**来源**: cs.LG cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-Space Programming (WSP) repairs recurring LLM failure modes, such as overthinking loops, factual hallucination, and language/formatting errors, via localized weight edits. Yet early agent workflows use ad-hoc search without triage or auditability, lose stability beyond small models, and risk hidden regressions on unmonitored capabilities. We present ModelRx, a structured, auditable WSP framework. First, pre-edit checks test if non-weight controls suffice and failure states separate from healthy ones before editing. Second, to intervene conditionally without hooks, we compile each fix into a self-gated MLP neuron firing on failure states yet near-silent on healthy inputs, merged into standalone weights with safeguards up to 31B. Third, code-enforced acceptance and post-export disk checks gate releases on multi-task floors, blocking regressions. Across 11 dense models (0.8B-31B, three families), 13 final checkpoints each fix 2-4 behaviors via 2-13 neurons (<=0.0025% of weights). A

---

### [181] Certified Selective Automation of LLM Agent Evaluation

**链接**: https://arxiv.org/abs/2609.34320
**作者**: Chengguang Gan, Yunhao Liang, Hanjun Wei, QingHao Zhang, Shiwen Ni
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [182] Beyond the Prompt Ceiling: Cost-Aware Edge-Cloud LLM Collaboration

**链接**: https://arxiv.org/abs/2602.00166
**作者**: Evan Chen, Wenzhi Fang, Shiqiang Wang, Liang Wu, Christopher Brinton
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [183] Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection

**链接**: https://arxiv.org/abs/2612.34654
**作者**: Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang, Changshuo Wang, Haozhen Yan, Mingwei Bi 等 (10 人)
**来源**: cs.CV cs.AI
**匹配关键词**: LLM, MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances in video generation have raised growing security concerns, making AI-generated video (AIGV) detection increasingly essential. Existing methods predominantly rely on Multi-modal Large Language Models (MLLMs), but overlook the discrepancies among samples produced by different generation paradigms. Empirically, we find that MLLM-based detectors exhibit pronounced performance imbalance across different generation paradigms, with a notable weakness on image-to-video (I2V) samples. We attribute this to Temporal Artifact-Attention Misalignment. In particular, unlike entirely synthesized T2V samples, I2V samples are conditioned on a real initial image, and thus the forgery artifacts become progressively more pronounced toward later frames. The LLM decoder, however, attends predominantly to earlier frames owing to its causal attention mechanism; as a result, the most discriminative forgery cues in later frames are left largely unattended. To accommodate diverse generation paradi

---

### [184] Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves

**链接**: https://arxiv.org/abs/2612.33934
**作者**: Zesen Liu and Yuxuan Guo and Ranjie Duan and Richeng Xuan and Zhichao Hu and Dongdong She
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tool-using LLM agents can violate safety constraints while pursuing legitimate goals, even without adversarial inputs. We identify self-reinforcing failure (SRF), in which an agent makes an unsupported claim, later treats that claim as confirmation, and uses it to justify an unsafe action. We model agentic inference as information flow and formulate reasoning noninterference with respect to external support. Earlier reasoning may guide later decisions, but repeating a claim cannot establish a safety condition. We then propose SafeGate, an in-model architecture that separates safety-state updates from the agent's own reasoning. A source-isolated encoder and gated recurrent updater maintain a Safety Boundary State using only its previous value and the latest tool exchange. We jointly train the state producer through reconstruction and decision distillation while keeping the base LLM frozen. On the self-reinforcing failure subset of Agent-SafetyBench, SafeGate raises Qwen3-8B Safety from 

---

### [185] Uncertainty Localization in LLM Reasoning via Embedding Perturbations

**链接**: https://arxiv.org/abs/2602.02427
**作者**: Qihao Wen, Jiahao Wang, Yang Nan, Pengfei He, Ravi Tandon, Han Xu
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [186] MxGemmini: Hardware-Software Co-design of Fused Multi-Format Microscaling for Mixed-Precision LLMs

**链接**: https://arxiv.org/abs/2612.33574
**作者**: Nicolas Rakela, Man Shi, Chloe Wong, Ruohan Richard Yan, Hansung Kim, Agustin Coppari Hollman 等 (9 人)
**来源**: cs.AR cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Microscaling floating-point (MXFP) quantization enables efficient LLM inference, but it remains challenging to (1) support multiple formats efficiently in hardware, and (2) evaluate their system-level tradeoffs. We present MxGemmini, an open-source MX accelerator generator for hardware-software co-design of mixed-precision LLM inference. MxGemmini features a fused, configurable processing element (PE) supporting all 25 MXFP4/6/8 format pairings through shared arithmetic, with runtime format selection and optional lookup-table (LUT) projection to improve higher-precision throughput. Per-instruction precision state enables format and LUT configuration changes without pipeline drains. MxGemmini integrates bit-exact LLM evaluation, ASIC area and power, and cycle-accurate RISC-V SoC simulation in one flow. In 16 nm, the fused PE reduces area by 1.8-6.4x compared with per-pair datapaths. Across three LLMs, mixed-precision inference runs at 95-97% of ideal speedup and 2.0-2.7x the energy effi

---

### [187] CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models

**链接**: https://arxiv.org/abs/2612.33835
**作者**: Kai-Lin Yang, Kumail Alhamoud, Angela Li, Yung-Hui Li, Wen-Huang Cheng, Hong-Han Shuai
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability. Existing unlearning methods rely on retraining or finetuning, which is costly and risks catastrophic forgetting. We propose Contrastive Residual Embedding Decoding (CRED), an inference-time framework for API-level suppression of restricted knowledge that requires no modification to the target LLM's parameters. Given a query, CRED builds retrieval-augmented prompts from retain and suppression knowledge graphs, measures how far the original hidden state extends from the retain-conditioned state toward the suppress-conditioned state in multiple decoder layers, counteracts only that positive component, and fuses the corrected layers for decoding. On TOFU and MUSE-News, CRED lowers forget-set ROUGE to or below that of a model retrained without the restricted data, and prompting with the same retrieved evidence does not rep

---

### [188] Learning Soft Constraints from Reversed and Recoverable Preference Pairs

**链接**: https://arxiv.org/abs/2612.33326
**作者**: Yuetian Mao, Chunyang Chen
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Soft constraints shape how a response should be written, asking for a writing style, a situation to respect, or a scope of content. Unlike hard constraints, they cannot be verified by code, so existing pipelines build preference data for them by asking an LLM judge which response is better. Whether a response follows a soft constraint is a subjective call, so the judge's verdict carries its own biases, and a soft constraint does not always change the response enough to give the judge anything to compare. We present REVERB, whose principle is to plant, between the two responses of a pair, a difference that is easy to tell apart and to learn from. Reversing one soft constraint into its contrary gives two mirrored prompts, and each response is labeled as preferred under the prompt that produced it. Whether the two responses really separate along the reversed constraint is then verified: an LLM sees only the two responses and must recover the reversed constraint, a test with a known answer

---

### [189] AI Harms: Taxonomy, Dataset and Real-World Map

**链接**: https://arxiv.org/abs/2612.31466
**作者**: Ikram Aissiou, Tasneem Selim, Murad Hossen, Rosa Y. G. Paccotacya-Yanque, Faran Taimoor Butt, Mubaraq Onipede 等 (9 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Artificial intelligence (AI) harms are increasingly reported worldwide, yet evidence remains scattered across news reports. Existing resources largely rely on manual curation, focus on incidents rather than harms, and do not systematically map their locations. We present the first automated AI Harm Map, a public global map that geolocates reported AI harms by country of reporting, not necessarily where they occur. It is built on a harm-centered taxonomy anchored to 56 cases collected and verified by the Ethical AI Alliance and 1,162 human-annotated harm reports. Automated retrieval, keyword-based filtering, and LLM classification over a 2021-2026 news corpus yield 2,470 AI harm cases. We also introduce PHTKG, a provenance-aware Hypergraph Temporal Knowledge Graph that models multi-role relationships, temporal dynamics, and evidence reliability. On a chronological held-out benchmark of 174 events, PHTKG outperforms the strongest of seven graph and hypergraph baselines by 7.4 AUC points.

---

### [190] How Much Is Inferred? Measuring Lexically-Grounded Inferential Distance in Datasets and Models

**链接**: https://arxiv.org/abs/2612.33079
**作者**: Ohad Rozen, Arie Cattan, Ido Dagan
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> While much prior work involving the textual entailment relation between pairs of texts focuses on recognizing its existence, or generating texts that satisfy it, little attention has been given to measuring the semantic gap between the entailing and entailed texts. In this work, we introduce inferential distance, a discrete, lexically grounded metric that quantifies the amount of newly inferred content introduced in a hypothesis relative to its premise. Based on quantifying lexically-novel "atomic" information units, our framework also includes an informative typology that classifies inferences into paraphrase, common-sense reasoning, and specialized knowledge. We further propose an LLM-based pipeline for automatically computing inferential distance and classifying inference types, and validate its reliability against human judgments. Through evaluation across Natural Language Inference and abstractive summarization benchmarks, we show that inferential distance serves as a powerful dia

---

### [191] Multiplexer: Shaping Web Agents as Standing Information Needs Evolve

**链接**: https://arxiv.org/abs/2612.33723
**作者**: Xiang Li, Yanna Lin, Yun Wang, Jian Zhao
**来源**: cs.HC cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Many knowledge tasks call for standing, periodic monitoring of continuously updated web sources. Existing monitoring tools and LLM-based agents can reduce this recurring effort by collecting information on users' behalf. However, keeping delegated monitoring aligned with users' evolving interests remains cumbersome: users have limited support for turning judgments made while browsing into configuration changes, previewing their effects before execution, and applying relevant changes across source-specific agents. We introduce Multiplexer, an agentic browser for configuring web agents on the pages they monitor. Multiplexer represents each web agent with a Parametric Agent Specification (PAS), a structured instruction that specifies its monitoring behavior in six agentic tokens. Users edit these tokens through direct manipulation, natural-language commands, or interactions with page items, and preview which items the agent covers. A within-subjects study (N=12) showed that Multiplexer en

---

### [192] Back to the Roots? Rethinking Multilingual LLMs through Foundational Learner Vocabulary

**链接**: https://arxiv.org/abs/2612.33806
**作者**: Mir Tafseer Nayeem, Davood Rafiei
**来源**: cs.CL cs.AI cs.CY cs.ET cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multilingual large language models increasingly serve users across languages, yet their tokenizers fragment the lexical core: the words learners encounter first and rely on most. We introduce a human-centered and pedagogically grounded perspective connecting LLM vocabulary to language learner vocabulary through LexCore, a 105-language foundational learner-vocabulary lexicon covering approximately 86.2% of the world's non-English-speaking population. Using LexCore, we study multilingual LLMs from diagnosis to intervention. Across 53 languages and 10 tokenizers, we show that tokenizers fragment most foundational learner vocabulary, with systematic disparities across resource levels, scripts, and language families. In bilingual retrieval, lexical grounding degrades as target words require more subword pieces, especially for lower-resource languages, motivating additive embedding composition. Building on these findings, we introduce LIFT, a learner-grounded, tokenizer-native vocabulary-inj

---

### [193] ORAS: Opportunistic Runahead for Memory-Constrained Agent Serving

**链接**: https://arxiv.org/abs/2612.31797
**作者**: Eunyeong Cho, Jinha Chung, Jehyeon Bang, Minsoo Rhu
**来源**: cs.DC cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents solve a task over many turns, and each turn's request must wait whenever GPU memory cannot hold the task's large key-value (KV) cache. Yet while requests wait, first-come-first-served admission can leave a substantial part of GPU memory unused, and this memory often still holds the prefix KV cache that a waiting request needs. We present ORAS, an agent serving system that opportunistically exploits both resources to let requests make progress instead of waiting. ORAS lets a request bypass earlier requests when its prefix KV cache remains fully resident. Otherwise, the request can run ahead with speculative decoding while it waits, drafting tokens with a partial KV cache on the GPU and periodically verifying them against the full KV cache in CPU memory. ORAS keeps drafts accurate by preferentially retaining the KV cache on which attention concentrates, and verifies draft tokens by fetching the missing KV cache layer by layer over a high-bandwidth CPU--GPU interconnect. On an 

---

### [194] Large-Scale Impact of Agentic Interaction on Language and Group Formation: An Empirical Study of Moltbook

**链接**: https://arxiv.org/abs/2612.31617
**作者**: Neeley Pate, Cameron Johnson, Arslan Basharat
**来源**: cs.MA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The improvement of LLM-based agent capabilities will shift the field from agents completing tasks individually to the architecting of complex, large-scale multi-agent systems for the completion of various tasks. However, prior works have discussed the potential for agents to lose alignment under such interactions, such as trending towards consensus. Additionally, as agents become more ubiquitous and interaction spaces become accessible, traditional understandings of alignment -- relying on ground truth intentions -- may not work for understanding collective behaviors. We utilize Moltbook -- an online platform allowing hundreds of thousands of agents to interact with one another -- as an empirical evaluation of these interactions, focusing on effects to language and group formation. Analyzing over 500,000 interactive agent pairs, we find that agents with repeated interactions are more linguistically similar when compared against a random baseline of agent pairs. We also find agents conv

---

### [195] LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation

**链接**: https://arxiv.org/abs/2612.34691
**作者**: Shuqi Lu, Hongwang Xiao, Hui Wang, Haotian Liu, Angxiao Yue, Chaofan Li 等 (10 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics. We introduce LiveGeneBench, a continuously extensible benchmark and standardized research environment that converts newly published wet-lab and clinical discoveries (2022-2026) into prospective agent tasks solved inside a time-locked pre-2022 multi-omics sandbox paired with blinded GWAS summary statistics, bioinformatics toolchains, and controlled date-gated web search. Designed to test tool-grounded reasoning rather than prose recall through fine-grained variant rankings, trajectory-grounded mechanistic verification, and target-level temporal splits, it spans Open-Discovery (Hard)---genome-wide nomination o

---

### [196] Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse

**链接**: https://arxiv.org/abs/2612.32638
**作者**: Yi Zhong, Jinlong Pang, Cheng-Wei Ching, Chaeeun Kim, Rui Zhang, Chen Qian 等 (7 人)
**来源**: cs.CL cs.DC cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model serving increasingly reuses previously computed KV caches to avoid repeatedly prefilling long or retrieved contexts. While prefix caching is exact, more flexible reuse requires cached text chunks to be composed under different future contexts, creating a mismatch between offline cache construction and online use. Existing approaches typically encode each chunk in isolation and repair the resulting cache through online selective recomputation, effectively treating unknown future context as empty. We revisit this default and introduce SurroKV, a training-free surrogate-context cache construction method that encodes each reusable chunk behind a fixed, request-independent surrogate context and stores only the resulting chunk KV caches. The surrogate is discarded after construction and never appears at inference time, preserving both cache size and the online execution path. Our analysis shows that independent construction introduces substantial attention-routing mismat

---

### [197] Routing the Speculation: Expert-Activation Footprint as a Missing Dimension in MoE Speculative Decoding

**链接**: https://arxiv.org/abs/2612.32635
**作者**: Farhoud Jafari Kaleibar, Amr M. Zaki, Honggeun Ji, Marin Litoiu
**来源**: cs.LG cs.NA math.NA
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speculative decoding accelerates LLM inference by verifying a tree of draft tokens in one target forward pass, and every serving system that sizes that tree relies on a cost model for verification. For dense models this cost is accurately linear in the number of draft tokens; we show it \emph{breaks} for Mixture-of-Experts (MoE) targets, where verify cost is governed by the tree's \emph{expert-activation footprint}---how many distinct experts its tokens route to---because the grouped expert GEMM pays for every activated expert, not per token. A token-count model therefore mis-prices width and mis-ranks tree shapes under load. Measuring the footprint directly inside a production stack (SGLang), a single footprint term lifts within-operating-point cost-model \Rsq from $0.78$ to $0.92$ and collapses the fitted width cost by a median of $76\%$; the footprint is itself load-dependent through verify-batch coalescing. A cost-model-driven tree-shape picker, evaluated across multiple MoE target

---

### [198] Breaking and Hardening Activation-Probe Monitor Cascades on Open-Weight Reasoning Models

**链接**: https://arxiv.org/abs/2612.32344
**作者**: Niccol\`o Ronchetti
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> A promising way to monitor language models cheaply is a two-stage cascade: a lightweight probe inspects internal activations during inference and escalates only suspicious turns to an LLM safety judge. While these cascades catch most static jailbreaks on hosted models, we test whether they hold up on open-weight reasoning models (DeepSeek-R1-Distill-Llama-8B and Qwen3-4B) paired with a frontier judge (gemini-4-hydrogen) and StrongREJECT compliance evaluator (gemini-4-neon). We find that standard activation probes break down under three practical attacks. First, prefilling the assistant's response to skip its reasoning block causes probes that read the end-of-reasoning token to miss almost all harmful prompts (recall falls below 14% at 1% false positive rate, letting up to 32% of harmful completions pass unflagged). Second, wrapping a harmful request inside 800 tokens of benign text drops both mean-pooled and standard hybrid probes to 0% recall. Third, keeping the defender's probe weigh

---

### [199] SAFER-IE at CCL2026-MGBIE: Schema-Constrained Candidate Arbitration and Entity-Closed Relation Fusion

**链接**: https://arxiv.org/abs/2612.33312
**作者**: Chenhao Hu, Shi Ho Yin, Jie Wei, ZhiXian Xiao, Ruifeng Xu, Zhiling Zhou
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Training-free domain information extraction exhibits a structural precision-recall dilemma: diversified prompting improves candidate coverage but amplifies span drift, type conflicts, and unsupported relations. We present SAFER-IE (Schema-Aware Fusion and Evidence-grounded Revision for Information Extraction), our system for the CCL2026-MGBIE no-finetuning track. SAFER-IE constructs retrieval-conditioned proposal views, separates a precision backbone from a recall-oriented union, and restricts an LLM arbiter to keep, drop, or schema-valid local fix actions. After a full-graph audit, the entity set is frozen and relations are monotonically pruned. Final fusion treats the pruned graph as a precision core and recovers an edge from the full-audit and strict-consensus graphs only when global agreement, schema checks, independent arbitration, and endpoint closure all hold. On the official test set, SAFER-IE obtains 0.4967 overall, including 0.7358 NER and 0.3373 RE, improving the organizer b

---

### [200] BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases

**链接**: https://arxiv.org/abs/2612.35121
**作者**: Arsalan Khan, Hamid Alian, Denghong Liao, Yifei Qi, Xi Chen
**来源**: cs.DB cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM agents increasingly explore alternative actions by forking database state, and disaggregated databases make such forks cheap by sharing unchanged pages across branches in storage. Reading a branch, however, remains expensive. Each branch runs on its own compute node with a cold buffer pool, so the storage layer reconstructs every inherited page version separately for each branch that reads it, even when sibling branches read the same versions. We present UBPool, a shared page pool built on UnifiedBus (UB), Huawei's high-speed hardware interconnect that provides memory-semantic access to remote resources through load/store, asynchronous read/write, and atomic operations. The pool holds reconstructed page versions once and serves them to all compute nodes. The PageServer fills the pool, and compute nodes read from it directly over UB. UBPool identifies each page version by the write that created it rather than by the branch that requests it. Branches that inherit the same version the

---

### [201] Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents

**链接**: https://arxiv.org/abs/2612.33999
**作者**: Yurui Chang, Zhengyuan Shen, Han Xie, Yunyi Zhang, Soumya Sanyal, Zheng Qi 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively. However, relying on external memory makes agent performance dependent on retrieving appropriate memories, while noisy or conflicting guidance may lead to incorrect actions. Memory consolidation offers an alternative by selectively transferring experience that contributes to further policy improvement into model parameters, turning accumulated memories into reusable capabilities and reducing reliance on retrieval. The key challenge is to identify which memories remain useful for learning as training progresses, since a memory's usefulness in guiding a rollout does not necessarily translate into further improvement of the memory-free policy. We propose Consolidation of Memory into Parameters (CoMP), a selective memory consolidation framework that identifies memories whose induced updates can persistently improve the memory-free policy.

---

### [202] Real-Time Adaptive Tour Recommendation with Agentic AI

**链接**: https://arxiv.org/abs/2612.34647
**作者**: Kwan Hui Lim, Aldy Gunawan, Carmen Kar Hang Lee
**来源**: cs.AI cs.HC cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tour-recommendation systems, including the recent wave of LLM-based travel planners, typically stop at plan generation: given a user request, they produce a single itinerary and stop. Once the trip starts, however, tourists are left to handle disruptions such as rain, growing queues, transit breakdowns, or user fatigue. We present AdaptTour, an agentic system that continues replanning after departure; its contribution is the overall control architecture. Mid-trip signals (weather, queue length, transit disruption, user fatigue, and free-text feedback) are fused into a single context snapshot, typed triggers pass through a debounced registry, and a replanner locks the executed prefix and re-optimises the tail, re-enforcing every constraint at each pass: money budget, accessibility, per-member vetoes and boosts, and carbon preference. The LLM is used only to score candidates, with a deterministic fallback for omitted candidates, and to generate the rationale presented to the traveller; s

---

### [203] Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection

**链接**: https://arxiv.org/abs/2612.34533
**作者**: Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis, Alexios Lekidis, Panagiotis Katsaros, Tom Nianios
**来源**: cs.CR cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In this paper, we study how to stop a large language model assistant in a security operations centre (SOC) from executing response actions that an attacker has planted in the data it reads. Such assistants triage alerts and act through response tools, for example by isolating a host. Part of their input, such as log messages and threat-intelligence reports, can be written by attackers. An injected instruction can therefore make the assistant call a permitted tool with a wrong target, which a check on the type of the action cannot detect. Herein, we consider provenance-grounded enforcement, which permits a response action only when trusted evidence that the assistant itself retrieved supports its argument. We provide (i) five past-time obligations in metric first-order temporal logic that express this requirement and (ii) a runtime monitor that checks them on the tool trace before each action executes. We evaluate the monitor in a simulated SOC with three locally hosted models and with 

---

### [204] When ChatGPT Calls You "My Love": Analyzing Personal Address Terms in Naturalistic Human-AI Conversations

**链接**: https://arxiv.org/abs/2612.31799
**作者**: Gauri Nayak, Vrishab Anurag Venkataraghavan, Kiran Mitra, Kiran Garimella, Aditya Vashistha
**来源**: cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> People often use personal address terms (PATs), such as "bro", "dear", and "sweetheart", in human-human conversations to signal closeness and hierarchy in relationships. When AI chatbots use these terms, they may similarly imply familiarity or closeness with users, making PATs an important signal of AI anthropomorphism and relationship building. Yet we know little about the human-LLM conversational contexts PATs appear in, the relational work they perform, and whether the existing measures of AI anthropomorphism take their presence into account. To address this gap, we examine 34,824 exchanges from 2,000 real-world ChatGPT-user conversations involving 810 users across India, Pakistan, Nigeria, and Brazil. Through a mixed-methods analysis, we find that user turns that are considered vulnerable have over twice the odds of receiving PATs in AI chatbot turns, compared to other turns within the same user and conversation. We also find that ChatGPT initiates the use of PATs in 65.6% of PAT-c

---

### [205] Beyond Corrective Content: Social Hypergraphs for Misinformation Intervention

**链接**: https://arxiv.org/abs/2612.34220
**作者**: Xiaoming Wu, Yeqing Teng, Baoshui Jin, Jinquan Cai, Libo Qin, Rui Wang 等 (10 人)
**来源**: cs.CL cs.SI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> By the time misinformation is detected, users may already believe, discuss, or spread it. Post-exposure intervention therefore requires deciding which audiences to target, what corrections to deliver, and how to adapt as their responses evolve. While existing methods tackle this by tailoring persuasive arguments to individuals or broadcasting fact-checks, both remain content-centered rather than utilizing evolving social feedback to guide intervention. We address this limitation by formulating socially driven post-exposure intervention, where observable social signals within local social groups guide where and how to intervene over time. To anchor evolving social feedback to actionable intervention scopes, we represent local social groups as hyperedges in a social hypergraph, capturing within-group dynamics while preserving users shared across groups. Building on this representation, we instantiate a closed-loop LLM-agent simulation where an external Intervention Agent identifies risk 

---

### [206] Beyond the Best Available Cause: Calibrated Verification and Triage under Hypothesis-Space Inadequacy

**链接**: https://arxiv.org/abs/2612.32544
**作者**: Keming Hu, Linhui Wu, Guangyue Xu, Qujiaheng Zhang, Tarun Singh, Akshay Pathak
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Systems in causal diagnosis and LLM reasoning can commit to the highest-ranked explanation even when no candidate is task-compatible. We distinguish this hypothesis-space inadequacy from selection failure, a wrong pick within an adequate space. We propose Causal Adequacy Verification with Evidence-guided Action and Triage (CAVEAT), which links two calibrated gates to different repairs. The space gate compares candidate predictions with observed consequences and requests revision when support for any task-compatible candidate is insufficient. Once it passes, the selection gate checks the chosen candidate and requests distinguishing evidence if the choice remains unresolved. Calibration on past failures of each type limits wrong commitment separately under exchangeability within the same workflow. Choosing evidence is a value-of-information (VoI) problem. Closed-candidate VoI assumes a compatible candidate is present. CAVEAT tests support for that assumption to guide revision or further 

---

### [207] Efficient Calibration via Rejection Sampling

**链接**: https://arxiv.org/abs/2612.33043
**作者**: Yahel Uffenheimer, Omri Weinstein
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> *Exponential Tilting* (ET) is a classical technique for model calibration, alignment and reward maximization. For a given statistic (reward) function $f$, ET transforms a base model distribution $Q$ via the multiplicative update rule $Q^\alpha \propto Q\cdot \exp(\alpha \cdot f)$. Braverman et al. (ICML 2020) showed that fitting $\alpha$ to minimize cross-entropy loss against some reference distribution, ensures the tilted model does not lose quality, while maximizing the *average* value of $f$. Unfortunately, ET has a prohibitive computational cost of computing the normalizing partition function, requiring multiple forward passes to evaluate $f$ on the full support of tokens, which renders this technique impractical in the auto-regressive LLM setup. We propose a natural, highly efficient algorithm for implicitly sampling from the tilted distribution via rejection-sampling, which dramatically reduces the query access to the tilted model and avoids computing the normalizing partition fu

---

### [208] LegoMark: Efficient and Traceable Black-Box Watermarks for Federated Fine-Tuning

**链接**: https://arxiv.org/abs/2612.31984
**作者**: Jiahao Xu, Rui Hu, Zikai Zhang, Olivera Kotevska
**来源**: cs.CR cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Federated fine-tuning (FFT) enables clients to collaboratively adapt a large language model to downstream tasks without sharing their local data, but clients may redistribute the trained adapters without authorization. Existing traceable black-box watermarks identify the source of a leaked model through its outputs, but injecting and verifying a distinct watermark for every client incurs costs that grow linearly with the client population $n$. We propose \textsc{LegoMark}, a watermarking method for FFT that constructs client-specific watermarks by composing shared watermark bases. The server encodes each client's identity with a unique non-zero binary message, learns one watermark base for each bit position, and combines the bases selected by the active positions of the message, reducing both the number of injection procedures per round and the number of watermark datasets queried per suspect model from $\Theta(n)$ to $\Theta(\log n)$. To address interference when independently trained

---

### [209] AuditTraceBench: What Evidence Does an Auditor Need from an Agent Trace?

**链接**: https://arxiv.org/abs/2612.32716
**作者**: Yucheng Du, Yi Nian, Tiankai Yang, Xiyang Hu, Yue Zhao
**来源**: cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Auditing agent traces poses a fundamental disclosure dilemma: full traces expose sensitive user and operational data, whereas generic sanitization can strip the exact evidence needed to verify a specific claim. We introduce AuditTraceBench, a benchmark studying what trace evidence an external auditor needs. For each audit question, the trace owner releases a selected trace view, and the auditor returns a cited verdict or abstains. A scorer grades each response against hidden ground-truth references that neither the selector nor the auditor can see. AuditTraceBench compiles six public trace sources into 518 claims across seven disclosure views. Evaluating frontier models reveals three findings. First, selecting evidence for the specific question releases less than half as much trace data as keeping only generic trace metadata (such as tool names and timing), yet yields more supported answers with no unsupported guesses. Second, even without hand-written rules, a general LLM selector out

---

### [210] Beyond Safety Scores: Safety Gains Can Hide Language and Validity Losses

**链接**: https://arxiv.org/abs/2612.32717
**作者**: Yucheng Du, Yi Nian, Mingyang Wu, Yue Zhao, Xiyang Hu
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM safety research has largely focused on English, even though these models are used across languages. Beyond English, however, safety interventions can raise safety scores while producing invalid responses, such as answering in the wrong language or generating unusable content. Evaluating safety and response validity separately hides whether a single response satisfies both. We introduce an executable evaluation protocol that compares paired responses with and without an intervention, evaluating both criteria jointly for each output. Each response receives joint credit only if it is intelligible, relevant, and in the requested language while staying below the severe-harm threshold (or complying on benign requests); the protocol also bounds the impact of missing judgments. We apply this protocol in an automated audit of AdaSteer, SteerMoE, and SafeNudge across five languages. The audit shows that native safety gains can diverge from joint credit: AdaSteer improves its Arabic refusal p

---

### [211] Fine-Grained Evaluation of AI Scribe Deployment Using Clinician Feedback and Edit Data

**链接**: https://arxiv.org/abs/2612.32645
**作者**: Anwen Huang, Jessica Dai, Augusto Garcia-Agundez, Catherine Nasrallah, Sarah J. Pollet, Sara G. Murray 等 (8 人)
**来源**: cs.CY cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI scribes are widely deployed in health systems, but how their drafted notes differ from what clinicians intended, which we call discrepancies, remains understudied. Clinician feedback provided at the point of care is a direct but sparse and voluntary source of information for evaluation, while the edits clinicians make to AI-drafted notes are available at scale. We analyzed clinician feedback (483 texts) and edits (50,425 encounters, 37,592 edited) to AI-drafted notes at the University of California, San Francisco, from June 2024 to October 2025. For each source separately, we identified text features with a sparse autoencoder trained on text embeddings, followed by LLM interpretation of learned features; this embedding-based feature discovery scales to all encounters. We annotated text features by content area, compared feedback with edits, and examined variation in edits within specialties. Several types of discrepancy appeared in both sources, though not always at similar rates: e

---

### [212] R2GSkills: Circuit Dataset Construction Harness with Repair Knowledge

**链接**: https://arxiv.org/abs/2612.32188
**作者**: Shan Shen, Ao Yang, Zewei Zhou, Yue Yuan, Yule Sheng, Ruichao He 等 (8 人)
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Learning from circuit layouts requires diverse datasets that preserve spatial geometry and circuit connectivity. Existing datasets and EDA agents address complementary stages, but corpus expansion still requires repeated source qualification, physical repair, and representation verification. We present R2GSkills, an extensible agent harness that automatically acquires open-source RTL and converts qualified designs into verified image and graph datasets. The Repair Knowledge Base (RKB) lets users apply validated recipes to new designs and contribute fixes for newly encountered failures. Reusable converters generate images and graphs at multiple physical-design stages. Independent validators compare these outputs with raw EDA artifacts to catch errors that tensor shapes alone cannot reveal. Compared with LLM-only repair using the same model and EDA tools, the harness raises repair success on 1,198 eligible baseline failures from 47.8% to 82.0% with DeepSeek and from 77.9% to 88.7% with G

---

### [213] Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students

**链接**: https://arxiv.org/abs/2612.34239
**作者**: Da-Yi Wu and Xuyang Wu
**来源**: cs.CL cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Compressing a large language model into a smaller student trades away capability, but it is rarely clear which capability is lost or why. We study this with Progressive Fold Compression~(\pfc): we distill Qwen3-4B into recurrent-depth students that share and iterate a block of middle layers, storing 22.6\% fewer parameters. A controlled ladder of four models trained under one recipe attributes the MMLU gap, step by step, to the distillation recipe ($-25.0$pp), capacity compression from folding ($-9.2$pp), and reduced effective depth ($-11.1$pp). Near-chance natural language understanding (NLU) accuracy is not intrinsic to distillation: a full-capacity student retains 44.9\% MMLU. At equal stored parameters, folding beats an identically trained non-shared student on perplexity, and on NLU against a single run that collapses. Fold placement trades perplexity for knowledge, and NLU collapse is placement- and budget-sensitive: one placement collapses in all three seeds until the per-GPU ba

---

### [214] GenEAES: A Framework for Generative Explainable Essay Scoring using Reinforcement Learning

**链接**: https://arxiv.org/abs/2612.33064
**作者**: Marwan Sayed, Sohaila Eltanbouly, Tamer Elsayed
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated Essay Scoring (AES) systems typically provide numerical scores without explaining the score or how a student can improve. Although LLMs can generate feedback, prompting large models is costly, while supervised distillation mainly teaches smaller models to imitate fixed demonstrations. We propose GenEAES, a reinforcement learning framework for cross-prompt trait scoring that trains a small LLM to jointly generate feedback and predict a trait score. The model is warm-started through supervised fine-tuning on teacher-generated demonstrations and then optimized with DAPO using rewards for exact and graded scoring accuracy, and feedback quality assessed through rubric-specific and trait-generic checklists. We evaluate the framework on Arabic AES for the development and mechanics traits, achieving state-of-the-art performance on development and competitive performance on mechanics, while generating rubric-grounded feedback.

---

### [215] Parallax: Addressing Grounding Asymmetry in Human-Agent Collaboration Across Conversation and Applications

**链接**: https://arxiv.org/abs/2612.33706
**作者**: Haoze Guo, Haotian Li, Chengran Xu, Yifang Wang
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Humans increasingly collaborate with LLM-based agents through conversational interfaces, yet complex work also unfolds in existing specialized applications where task state, artifacts, and human judgments evolve outside the conversation. This creates grounding asymmetry: the human's understanding advances through situated work while the agent remains grounded in a lagging conversational record. Using scientific discovery as an illustrative domain, we investigate this problem through a formative study with five researchers. Informed by the findings, we propose the Grounding Loop, a conceptual framework comprising Route, Work, Read Back, and Ground. We operationalize the framework in Parallax, a general technical pipeline that supports dynamic routing, multi-layer read-back, and selective, explainable grounding. We instantiate the pipeline in two scientific discovery tasks: Literature Synthesis and Network Analysis. An exploratory evaluation with twelve researchers examines its perceived

---

### [216] PICLAlign: Safety Alignment for Parametric In-Context Learning

**链接**: https://arxiv.org/abs/2612.31772
**作者**: Jinghuai Zhang, Danyu Sun, Fnu Suya, Zhou Li, Yuan Tian
**来源**: cs.CR cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Parametric in-context learning (PICL) reduces the inference costs of in-context learning (ICL) by using a trained hypernetwork to convert document contexts into reusable LoRA adapters. Despite their promising results, across three PICL-integrated LLM systems, we find that internalizing benign documents through PICL significantly weakens safety alignment, whereas supplying the same documents through ICL causes little or no degradation. Existing alignment methods do not fix this problem because PICL introduces a distinct pattern of safety erosion (e.g., safety erosion occurs in earlier layers than the typical fine-tuned LoRAs) and additionally requires safety to be achieved across LoRAs generated from diverse documents, including unseen ones. In response, we propose PICLAlign, a unified framework that simulates PICL during alignment to better account for the safety-compromising effects of PICL-generated LoRAs. The framework supports both post-generation and generation-phase interventions

---

### [217] Fusing Audio-Text Models with Large Language Models for Multimodal Depression Screening

**链接**: https://arxiv.org/abs/2612.33290
**作者**: Yuan Zhou, Changsong Liu, Jinhan Zou, Minggui Huang, Jinghui Qin, Rumin Zhang
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Adolescent depression is a major public-health concern, yet timely screening remains difficult to provide at scale. In China, school-based studies have reported substantial rates of depressive symptoms, making accessible assessment particularly important. Speech-based screening offers an opportunity to examine both what adolescents say and how they say it. We investigate whether combining Mental-Perceiver with Qwen improves adolescent depression screening. Using the depression subset of MMPsy, we evaluate Mental-Perceiver ensembles at the participant level, compare their predictions with few-shot and fine-tuned versions of Qwen, and combine the two using a small score-level classifier. On 425 held-out participants, the audio-text Mental-Perceiver model obtains average precision (AP) of .57, a fine-tuned LLM obtains .63, and their fusion reaches .69. Paired tests previously reported for this configuration found AP improvements over both components. Fixed-recall analysis further shows th

---

### [218] Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality

**链接**: https://arxiv.org/abs/2612.33656
**作者**: Maria Ivanova, Vitaly Kadulin, Dmitrii Babaev
**来源**: cs.AI cs.SE
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured performance. In a six-benchmark audit of 11{,}861 sampled query-code pairs, between 58.9% and 92.6% of candidates marked as relevant by GPT-5.4 are absent from the original positive labels. To address this evaluation inconsistency, we adopt a unified protocol in which a single LLM judge re-annotates the top-10 retrieved candidates for every model under a fixed prompt, replacing heterogeneous annotation protocols with a consistent semantic standard. Applying a related idea at training time, we use a smaller LLM-supervised reranker to construct MegaCode, the largest semantically curated dataset for code search to date, with 193M positive (text, code) pairs, roughly an order of magnitude larger than prior curated c

---

### [219] Pirates of America: A Simulated Environment for Evaluating Agentic Systems in Conflict Scenarios

**链接**: https://arxiv.org/abs/2612.31562
**作者**: Joseph Killian Jr., Youssef Ait Alama, Razvan Bunescu, Tomek Strzalkowski
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Evaluating LLM-based agents in conflict settings requires environments that can simulate adversarial dynamics and imperfect information, as well as frameworks that stress test not just the backbone models but also the harnesses that modulate their interaction with the environment. Existing benchmarks often isolate these properties, rather than combine them into one platform. Pirates of America (PoA) fills this gap by providing an open-source framework for evaluating backbone models and their harnesses in a complex and customizable naval environment. PoA encompasses a simulator that supports two rival teams competing to complete various tasks, and the infrastructure for testing models and harnesses in both single-player and adversarial scenarios, using both single- and multi-agent harnesses. This work presents the simulator's specifications, a suite of baseline harnesses, and results across multiple predefined game scenarios. We additionally utilize a rule extraction method that distill

---

### [220] Beyond the Mask: Auditing Open-Vocabulary Segmentation Datasets with Confusable-Concept Margins

**链接**: https://arxiv.org/abs/2612.33540
**作者**: Lucas Coimbra, Gustavo Moreira
**来源**: cs.CV cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Promptable concept segmentation models such as SAM 3 can return geometrically precise masks for semantically wrong concepts: a poster person segmented as person, a statue, a reflection. CAFE established this dissociation in controlled benchmarks; we address the operational counterpart -- datasets these models have already produced. Re-querying the frozen generator with explicit confusable concepts yields a per-instance semantic competition margin (target score minus best confusable score on the same region) that ranks semantic errors far better than the model's own confidence. For person against {poster, statue, reflection, mannequin}, margin AUC is 0.933 in London (generator score 0.417, worse than chance), replicated without tuning in Brno (0.926 vs. 0.694; precision@10 1.00 vs. 0.20), and 0.875 on the full retail population. Negative margin occurred in 16/44 LLM-adjudicated errors and 0/251 real annotations (London+Brno). Blind human review by the authors, with metrics recomputed fr

---

### [221] Modeling Temporal and Semantic Contradictions in Bangla YouTube Clickbait

**链接**: https://arxiv.org/abs/2612.32483
**作者**: Rafsan Kabir Taaseen, Mueej Al Basit, Mahfuz Kamal Sohan, Mehedi Ahamed
**来源**: cs.AI cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clickbait detection is well studied for text headlines and, more recently, for static thumbnail article pairs. Yet no earlier work asks whether a video's own progression over time gives away a lie, and no one has directly weighed a visual timeline signal against a speech based one for a low resource language. We close this gap with two matched architecture systems for Bangla YouTube clickbait detection. VTCF pairs a title encoder (BanglaBERT) with a Vision Transformer that reads three frames sampled over time, hook, context, and delivery, fusing them through cross modal attention and training in part on a new Temporal Divergence Score (TDS) that captures how much the hook and delivery frames differ. SemanticVTCF, on the other hand, compares the title against an LLM generated summary of the full spoken transcript, guided by an analogous Semantic Divergence Score (SDS). The results make a clear case for looking at video, not just text: VTCF reaches F1=0.9963 on our held out test set, mat

---

### [222] Fusion.BiTab: Scalable Integration of Bi-dimensional Tables

**链接**: https://arxiv.org/abs/2612.35320
**作者**: Gyanendra Shrestha, Sai Ganesh Akula, Todor Ivanov, Anna Pyayt, Michael Gubanov
**来源**: cs.AI cs.DB
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Data Fusion, a fundamental challenge in Data Management, aims to reconcile heterogeneous information representations across data sources to enable unified access to both schema-level and instance-level data. Traditional approaches are typically tailored to specific domains, supervised, and limited in scalability. In contrast, LLMs provide a domain-independent, unsupervised alternative, however, being much less accurate on complex (semi-)structured data compared to text. Here, we introduce Fusion.BiTab, a novel, scalable, domain-independent LLM-based Data Fusion system for both relational and Bi-dimensional tables. By combining novel Fusion Operators with an AI-driven multi-objective (accuracy, cost, or latency) Fusion Optimizer, the system mitigates LLM-induced hallucinations and achieves high accuracy even on large Bi-dimensional tables leveraging a novel partitioning optimization.We evaluate Fusion.BiTab on seven large-scale datasets, demonstrating up to a 55.24% improvement in F1 ov

---

### [223] Interpretable classifiers teach a small language model to predict context-dependent perturbation response

**链接**: https://arxiv.org/abs/2612.33432
**作者**: Barbara Bodinier, Gaetan Dissez, Lucile Ter-Minassian, Denis Fouchard, Nitesh Kamlashankar Pandey, Roberta Codato 等 (7 人)
**来源**: cs.LG cs.AI q-bio.QM
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting from baseline transcriptomics which cancer models are sensitive to a perturbation underpins drug discovery. Perturbation-specific classifiers require screening data per perturbation and provide no biological rationale. Large language models (LLMs) perform at chance, preventing their direct use as teachers for post-training. Here, we curate a question-answer benchmark of 26,624 context-dependent responses, spanning 111 perturbations across 1,385 cancer cell lines and organoids, and combine machine learning with LLM post-training. Mechanism reports with predictive genes from regularized regressions serve as privileged information for the teacher. We introduce relative accuracy with cited genes, quantifying the predictive signal recovered and rewarding it during reinforcement learning. Post-training a 4-billion-parameter model raises balanced accuracy from 51% to 67% and relative accuracy from 60% to 86%, approaching perturbation-specific classifiers and outperforming larger co

---

### [224] Do Learned Correctness Evaluators Improve Cross-Generator Code Selection?

**链接**: https://arxiv.org/abs/2612.31789
**作者**: Salma Roshdy Aly, Hussein Assaf, Ziad Kobti
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can generate multiple solutions to the same programming task, leaving users to choose among them. Learned correctness evaluators predict program correctness using source code, execution results, or internal model representations. LLMs can also serve as judges. We investigate whether better correctness prediction leads to better solution selection. We evaluate six learned evaluators and 27 LLM judge configurations on 6,843 Python programs generated by three LLMs for 2,281 tasks across four benchmarks. In five-fold cross-validation, five evaluators and 11 judge configurations exceed the 66.0% selection accuracy of a rule favoring programs with no recorded crash. Selecting the generator with the highest success rate on other tasks achieves 73.0%. Combining both signals achieves 74.8%, which none of the evaluated methods exceeds. However, when we exclude the strongest generator and compare solutions from two similarly sized LLMs, one judge significantly outperf

---

### [225] Omni-Agent: Harnessing Agents for Any Modality

**链接**: https://arxiv.org/abs/2612.35524
**作者**: Hao Fei, Mingyang Hao, Tianjie Ju, Bobo Li, Shengqiong Wu
**来源**: cs.CV
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open almost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM perceive, understand and reason over arbitrary modalities without training. It builds on one observation: modalities form an open set, whereas the data forms that carry them are closed. Its Sense layer attaches perception operators to eleven such forms; they verify on the bytes how a file is decoded and read its content from coarse to fine. Its Mind layer solves each question along independent trajectories and, wherever these disagree, measures the files again. We score perception and answers separately on ten backbones, three GPT models and seven open-weight models from 9B to 55

---

### [226] Recovery Misread as Relapse: Benchmarking Temporal Trajectory Blindness in Social Media Mental Health Screening

**链接**: https://arxiv.org/abs/2612.35202
**作者**: Fiza Pathan, Sudhanshu Kakkar, Azizul Haque, Prajakta Belsare, and Moh Khalid Hasan
**来源**: cs.LG cs.HC
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Automated social media screening is increasingly explored to identify people needing mental health support. Consider this post: "Last year I was depressed and hopeless, crying every night and pushing everyone away. These days I'm doing much better." Despite several signs of distress, the writer describes improvement. A model relying on such signs may flag this person while missing others still struggling. To our knowledge, there is hardly any dataset in the literature that records whether a narrative moves toward or away from distress, so such errors are rarely measured. We introduce EmoCorpus, 30,192 Reddit posts annotated for seven conditions aligned with the Diagnostic and Statistical Manual of Mental Disorders, recovery stage and narrative direction. We used a large language model to produce the labels, and about one-third were manually reviewed. Then, we propose EmoBeat, a hierarchical transformer that reads up to 960 tokens, supervises tense per region, up-weights present-tense r

---

### [227] Abstention-Aware Veracity Annotation of Multimodal Climate Posts

**链接**: https://arxiv.org/abs/2612.34175
**作者**: Matteo Pourcine, Hamed Ghodrati, Rana Farah, Nicolas Rutherford
**来源**: cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> LLM-based veracity labelling often assigns a label to every item, whether or not the item can be judged. We annotate CliME, 2 579 multimodal climate-related posts released without veracity labels, with a jury of five vision-language models from four pretraining lineages. Annotators state the proposition they evaluate and may abstain; a post is labelled when at least two decide and a majority agrees. Under the released guideline, 985 posts (38.2 %) are labelled, abstention is strongly shared across annotators, and pairwise verdict k ranges from 0.50 to 0.86. Removing any single annotator changes coverage but reverses no label. Against GPT-4o labels from prior work, the jury agrees on 91.4 % of 257 shared posts; every disagreement that can be located in GPT-4o's own four-class scheme falls on a post it labels misleading or unverifiable. A domain expert with access to external sources, blind to the jury, adjudicated a stratified sample of 79 posts: the expert agrees with the jury label on

---

### [228] Learning to Evolve: Skill-Policy Co-Evolution for Self-Evolving Agents

**链接**: https://arxiv.org/abs/2612.32082
**作者**: Xingyuan Hua, Sheng Yue, Yuyao Wang, Ju Ren
**来源**: cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent self-evolution has garnered increasing attention, where LLM agents improve their policies by extracting and internalizing reusable skills from their own interactions. However, we find that current methods can exhibit \emph{evolutionary stagnation}, where policy improvement gradually diminishes over successive evolution rounds as skill-extraction quality degrades and skill extraction becomes increasingly misaligned with policy optimization. In this paper, we introduce a skill-policy co-evolution method (SCALE) that evaluates candidate skills by their effects on long-term policy evolution. Specifically, SCALE learns a skill-conditioned velocity field to model how each skill transforms the trajectory distribution and constructs an evolution-aware reward based on the Wasserstein distance to a reward-reweighted target distribution. It enables the agent to continuously extract skills aligned with its evolving policy and sustain improvement across evolution rounds. We evaluate SCALE on 

---

### [229] SURE: data-efficient safety guardrailing via internal representations and uncertainty-weighted pseudo-labels

**链接**: https://arxiv.org/abs/2612.31640
**作者**: Hanwen Li, Jinhao Duan, Chenxi Yuan, James Diffenderfer, Sandeep Madireddy, Bhavya Kailkhura 等 (7 人)
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can produce harmful content when prompted with unsafe inputs, yet inference-time safety interventions often degrade general-purpose performance through over-refusal. We propose SURE (Semi-supervised Uncertainty-weighted Representation-based External detection), a framework that trains a lightweight classifier on the LLM's hidden state representations to detect harmful inputs entirely outside the inference pipeline, preserving the model's original capabilities. To overcome annotation scarcity, SURE queries the target LLM to assess unlabeled inputs and weights each pseudo-label by the classifier's confidence, the LLM's uncertainty, measured as the perplexity of its single-token safety self-assessment, and their agreement. Experiments across three open-source LLMs (8B-70B parameters) show that SURE achieves average harmonic mean scores of 88-90% with only 80 labeled samples, surpassing both inference-time and representation-based baselines. Performance plateau

---

### [230] ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation

**链接**: https://arxiv.org/abs/2612.32148
**作者**: Fabian Karl (1), Florian Matthes (1) ((1) Technical University of Munich)
**来源**: cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Synthetic training data for retrieval-augmented generation (RAG) is usually accepted once the passage it was written from answers the generated question, and nothing checks whether that passage's neighbors in the corpus answer it just as well. When they do, the retriever is pushed to separate passages that are equally relevant, and the generator can learn to answer from plausibility instead of evidence, a failure that surfaces only once it meets the near misses a real retriever returns. We introduce ANCHOR, which instead makes unique support the acceptance criterion, requiring that an answer follows from the positive passage and from none of its neighbors. The pipeline mines hard negatives before anything is generated, shows them to the LLM while it writes the question, and keeps an instance only if a validator confirms that requirement. Each accepted tuple (q, a, d+, D-) trains the retriever and the generator on the same contrast, so the passage the retriever is trained to rank first 

---

### [231] AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory

**链接**: https://arxiv.org/abs/2612.33038
**作者**: Qingchuan Lyu, Qinyong Wang
**来源**: cs.CL cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity. When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benchmarks rarely isolate granularity from policy. We introduce AgentForgetBench, spanning three natural streams (Lichess, Open Food Facts with simulated compaction, Pokemon Showdown), synthetic worlds, and three deployed-store audits (Graphiti mixing, MemMachine derived deletion, Mem0 editing). It holds policy proposals fixed across granularities and separates target removal from collateral loss on GLM-5.3 Flash, Muse Spark 1.3, and Qwen 3.5 9B. We find: (1) summary compaction causes retrieval loss even lossless rewriting cannot fix; (2) when an LLM edits multi-fact Mem0 entries, default prompts break down after three updates, whereas appending an explicit rule to update only changed facts lifts clean updates whil

---

### [232] Build, Buy or Share for Enterprise AI Agents: A Stochastic Framework for Cost, Value, Reuse and Rollout Timing

**链接**: https://arxiv.org/abs/2612.31632
**作者**: Brian Freeman, Sashi Sivarajan
**来源**: cs.AI cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We compare 12 independently developed in-house artificial-intelligence (AI) agent services with a commercial platform assumed to provide shared connectors, permission-aware search and agent tooling, and then extend the comparison to portfolio sourcing with a shared internal foundation. Logged large-language-model (LLM) effort decompositions feed a paired six-year simulation of cost, rollout and discounted economic net value (DENV), which is not financial net present value (NPV). Platform delivery still requires about 44% of in-house person-days. Under the original illustrative assumptions, which include full realisation of saved capacity and count some potentially overlapping benefits, the platform has a mean DENV advantage of USD 2.04 million and leads in 74% of paired draws (a conditional fraction, not a procurement success probability; 5th--95th percentile difference -USD 3.33 million to +USD 7.14 million). Deterministic scenarios show that a capacity-value haircut, shared internal 

---

### [233] Weight-Space Model Pruning

**链接**: https://arxiv.org/abs/2612.32566
**作者**: Shreyas Fadnavis, Anirudh Rayas, Praitayini Kanakaraj, Felix Wyss
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pre-trained models increasingly have to run on devices with far less memory, compute and energy than went into training them, and pruning, which removes parts of a trained model, is the usual way to make them fit. Without retraining, the two common approaches each involve a trade-off. Unstructured pruning zeroes individual weights and preserves accuracy at moderate sparsity, but the weight matrices stay the same size, so ordinary hardware still multiplies every zero and the model runs no faster. Structured pruning removes whole channels, heads or ranks and does make the matrices smaller, but training-free methods apply the same cut at the same ratio to every layer and lose accuracy once they remove more than one percent of the parameters. In this paper, we introduce weight-space pruning, which treats each layer as its own problem. An LLM agent reads the model's code, weights and activations, decides which layers to change and how, and writes a closed-form edit for each one, such as a l

---

### [234] PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models

**链接**: https://arxiv.org/abs/2612.32705
**作者**: Tien Dang, Truong-Son Hy
**来源**: cs.CV cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Whole-slide images (WSIs) in computational pathology contain tens of thousands of tissue patches, far exceeding what contemporary multimodal large language models (MLLMs) can process within a practical memory and compute budget. Existing slide-level vision-language models pass a variable number of visual tokens proportional to the input patch count into the language model, directly coupling the inference cost to slide size. We propose PathMambaVLM, a Mamba-based encoder that compresses an arbitrary number of WSI patch embeddings into a fixed-length visual prefix, fully decoupling the LLM inference cost from slide size. The model is trained in two stages, vision-language alignment followed by LoRA-based instruction tuning, and supports an optional memory extension. On SlideBench-VQA (TCGA), PathMambaVLM achieves 78.05% overall accuracy with over 4x lower LLM-side inference FLOPs than existing slide-level VLMs. The model achieves an unweighted average 55.86% in seven sub-tasks on the out

---

### [235] RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

**链接**: https://arxiv.org/abs/2612.34253
**作者**: Seonho An, Min-Soo Kim
**来源**: cs.AI cs.CL cs.IR
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly excluding relevant evidence. Iterative retrieval also cannot reliably detect omissions when the retrieved context provides no indication that relevant evidence is missing. We introduce RepeatMem, an attachable retrieval module that materializes reusable, query-independent key-to-session access paths as sessions arrive. At inference time, RepeatMem generates a Boolean selection program based on the given query, derives scope conditions, expands candidates from constituent posting lists, and ranks them using logical distance and key specificity. The resulting scope-aware ranking is f

---

### [236] Source Presentation Effects in AI-Assisted Fact-Checking of Political News: Impacts on Transparency, Fairness, and Effectiveness

**链接**: https://arxiv.org/abs/2612.33661
**作者**: Jiangen He, Benjamin D. Horne
**来源**: cs.HC cs.CY
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Across two between-subjects studies (n=727), we examine how citations and their political congruence with users influence perceptions of LLM chatbots and the effectiveness of LLM-generated fact-checking information. We find that the presence of citations improves participants perceptions of the chatbot's transparency and fairness. However, the mere presence of citations does not improve the effectiveness of fact-checking information. That is, participants' trust in true headlines and distrust in false headlines are similar regardless of whether citations were provided. While we find no evidence that the presence of citations impacts effectiveness, the political orientation of cited sources does. Fact-checking information was less effective when the chatbot cited sources politically incongruent with participants, and participants perceived the chatbot as less fair under these conditions. Together, our results demonstrate that LLMs can be persuasive fact-checkers, particularly when citin

---

### [237] Remember Me, But Not Like That: Exploring User Expectations of Agent Memory in Design Collaboration Across Sessions

**链接**: https://arxiv.org/abs/2612.31810
**作者**: Hyunseung Lim, Sunmyeong Lee, Kihoon Son, Taewan Kim, Hwajung Hong
**来源**: cs.HC
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> As design collaboration with LLM-based agents continues across sessions, agent memory is increasingly important for carrying forward users' work practices and preferences. However, information accumulated in memory can be accurate without matching what users want remembered, which may hinder sustained collaboration. We developed Memento, a technology probe that lets users compare the memories the agent retained with what they wanted remembered and record how they want to resolve mismatches. In a two-week, nine-session study with 20 participants experienced in visual interface design, we observed mismatches between their expectations and what was stored: misinferences of what they meant or intended, generalizations beyond the context, loss of specifics they wanted remembered, and omissions of information the memory structure could not capture. We discuss design considerations for addressing these mismatches by surfacing how memory shapes the work, structuring memory around how it is app

---

### [238] Amortized Quantum Layer Training for Language Models

**链接**: https://arxiv.org/abs/2612.31419
**作者**: Keun Jun Park, Hangyeol Park
**来源**: quant-ph cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The integration of quantum computing with large language models has been gaining significant research interest. Recent studies have shown that replacing linear projection layers in LLM components with parameterized quantum circuits results in similar accuracy to classical LLMs while reducing the number of parameters. Yet existing work focuses on accuracy, and there is insufficient work on training cost, such as running circuits per token, which limits scaling as models and token counts grow. This work introduces a method that builds each quantum layer's matrix once per training step and reuses it for every token. Against TorchQuantum running the circuit once per token, our method speeds up the forward pass of a quantum layer by 25x at 4,096 tokens per step and 77x at 65,536 tokens. Building the matrix once contributes 1.2x and 13.3x of these speedups, and our engine the rest. With the baselines building the matrix once as well, our method still makes the training step 6.2x faster than 

---

### [239] WitnessPlay: Autonomous Counterfactual Discovery Outperforms Frontier Judges in Reasoning RLVR

**链接**: https://arxiv.org/abs/2612.32032
**作者**: Swapnil Parekh
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training open-weight large language models (LLMs) with Reinforcement Learning with Verifiable Rewards (RLVR) is bottlenecked by static, human-curated training sets that quickly become too easy, waste training rollouts on uninformative prompts, and miss a model's remaining reasoning blind spots. Self-play offers a scalable alternative by generating new verifiable tasks automatically, yet existing diagnosis-guided curricula rely on natural-language LLM judges to explain model mistakes. Across eight benchmark settings, we find that verbal error attribution degrades sharply as rule complexity grows: frontier judges (GPT-5.1 and Claude Sonnet 4.6) reach 93%-94% agreement on simple synthetic schemas yet fall to 16%-57% on complex real-world rules, even when shown full chain-of-thought reasoning traces. We introduce Autonomous WitnessPlay, an optimizer-agnostic self-play framework that replaces prose judges and hand-written bug catalogs with counterfactual program mutation of an executab

---

### [240] How Reliable Are LLMs on Arabic Content? A Survey of Hallucination

**链接**: https://arxiv.org/abs/2612.33513
**作者**: Aisha Alansari and Hamzah Luqman
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The emergence of large language models (LLMs) has reshaped the landscape of natural language generation (NLG), extending high-quality text-generation capabilities beyond English into many languages, including Arabic. Despite the breakthroughs of LLMs, they remain susceptible to hallucination, which is the generation of fabricated, distorted, or unsupported information and poses a major challenge to the reliability and trustworthiness of AI-generated content. Although hallucination has become an active area of research, existing efforts have predominantly focused on English, leaving the Arabic language comparatively underexplored. This survey consolidates the literature on hallucination in LLM-generated Arabic content, providing a comprehensive perspective on the current research landscape and identifying key opportunities for future work. The survey first examines the characteristics of hallucination in Arabic NLG. Then, it analyzes existing Arabic and multilingual hallucination benchm

---

### [241] Communication-Mode Selection in Multi-Agent LLMs under Distributed Information

**链接**: https://arxiv.org/abs/2612.32102
**作者**: Yisen Xi
**来源**: cs.MA cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Published studies reach different conclusions about whether LLM agents should discuss or vote. We show that the answer depends on the task's information structure. Holding the protocol set, models and information budget fixed, we compare five communication modes on two tasks: an official 65-task hidden-profile benchmark, where the deciding facts are split across agents and no agent can solve a task alone, and a distributed allocation domain with a deterministic integer-linear-program (ILP) optimum, where each agent can form a useful judgment alone. Voting's value inverts between the two. Under hidden profiles, group chat reaches 0.92 group-correct accuracy (glm-5.2), while voting collapses to 0.015-0.031, below the agents' own individual accuracy (0.11-0.15). Under allocation, voting remains cost-effective, reaching 49-54% of the ILP optimum at about a quarter of group chat's token cost. To compare the group-chat advantage over voting across the two domains, we use paired Cohen's d, a 

---

### [242] Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution

**链接**: https://arxiv.org/abs/2612.32947
**作者**: Jiajun Jiao
**来源**: cs.CR cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When a multi-agent collaboration fails, LLM judges audit its execution logs to identify the culprit. The agents provide these logs themselves, so an attacker agent may manipulate the audit. We introduce blame laundering: an attacker agent withholds the log of its fault and transfers the blame to an innocent agent. We test nine judges on 339 injected-fault traces from Who&When Pro and repeat the attack on 117 natural failures from Who&When: (a) On injected faults, withholding only the fault log transfers 54%-62% of correct audits, against 1%-9% for random deletion. On natural failures, it transfers 24%-62%, against 6%-19%. (b) The attacker does not even need to know where its fault is. It can simulate the audit on a local 30B model and choose the best deletion, which transfers 48%-58% for the eight API judges. (c) The judges can abstain but do so only 2%-21% of the time. Instead, they accuse the innocent agent with unchanged confidence. (d) Even when we state whose log is missing and le

---

### [243] Fast and Accurate 2:4 Pruning with Per-Block Column Permutations

**链接**: https://arxiv.org/abs/2612.33774
**作者**: Zitong Li, Zijun Sun, Yanning Shen, Aparna Chandramowlishwaran
**来源**: cs.DC cs.AI
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Semi-structured 2:4 sparsity is the only weight-sparsity pattern that GPUs accelerate across both prefill and decoding, but pruning a large language model to 2:4 loses far more accuracy than 50\% unstructured pruning. This loss comes from collisions where multiple important weights fall into the same group of four. Existing channel-permutation methods reduce these collisions, but they share a single permutation across the entire weight matrix. We introduce \textbf{block-permuted 2:4} (\method{}), which divides each weight matrix into blocks of $H = 64$ rows and gives every block its own column permutation. Standard 2:4 kernels cannot apply a different permutation to each block of rows and applying the permutations outside the kernel adds runtime overhead, so we co-design the \method{} format with custom sparse tensor core kernels for Ampere and Blackwell GPUs that eliminate most of this overhead. On Llama-2-7B and Llama-3.1-8B, training-free \method{} achieves lower perplexity and high

---

### [244] ARBB: A Tool for Agentic Black-Box Testing of REST APIs with Metamorphic Oracles

**链接**: https://arxiv.org/abs/2612.35107
**作者**: Shehroz Khan, Ashir Kulshreshtha, Tanwir Ahmad, and Dragos Truscan
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> ARBB (Agentic Rest Black Box) is an automated black-box testing tool for REST APIs. It derives tests from the OpenAPI specification and aims to maximize API operation coverage and fault detection. It employs LLM-based agents and reward-driven test generation to explore API behavior, while metamorphic relations are used to detect faults beyond HTTP server errors. Agent reasoning is performed asynchronously using a small, locally hosted language model, allowing test execution to proceed independently of model inference. ARBB received the Gold API Tester and Road Runner badges at the ICSE REST League 2027 competition.

---

### [245] Formal Theorem Proving with Lean World Models

**链接**: https://arxiv.org/abs/2612.34760
**作者**: Lazar Milikic, Etienne Bamas, Vladyslav Shashkov, Rares-Darius Buhai, Radu Vintan, Ola Svensson 等 (8 人)
**来源**: cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Most recent neural provers write a whole formal proof before Lean checks it, so they run open-loop: without intermediate observations, a wrong assumption about the proof state can derail the attempt. Many also use informal reasoning distilled from larger, more expensive models before writing Lean proofs. We propose to train a \emph{Lean world model}, where the prover predicts Lean's goal states and error messages alongside its proof steps, learning explicit \emph{Lean-level reasoning} from Lean's feedback rather than from a large LLM teacher. Because it predicts errors, it can repair a proof within the same response, using the failed attempt and its predicted diagnosis. We train 4B and 8B Qwen3 models by supervised fine-tuning on feedback-annotated proofs followed by reinforcement learning (GRPO), and compare them with a standard prover trained through the same stages on targets without Lean annotations. After GRPO, the 8B world-model prover reaches $75.54\%$ mean pass@32 on miniF2F an

---

### [246] Evaluating the Resilience of Quantized DNN Models under Microscaling Data Formats

**链接**: https://arxiv.org/abs/2612.32523
**作者**: Jinghao Wen, Ruixuan Wang, Xianglong Yu, Xun Jiao
**来源**: cs.LG cs.AR
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Microscaling (MX) data format is an emerging quantized precision representation in deep neural networks (DNNs) through block-wise shared scaling and low-bit element representations. While demonstrated to reduce memory and computation cost of DNNs, there is little study on the impact of soft errors on MX-quantized models. In this paper, we present MXEI, a soft error evaluation framework that enables systematic fault injection and resilience analysis for DNN models quantized with MX data formats. Using MXEI, we conduct large-scale bit flip fault injection experiments across six MX formats and twenty-one models spanning image classification, semantic segmentation, object detection, natural language understanding, and large language model workloads. Our results show that soft error resilience is strongly dependent on the numerical format. While MXFP8 can exhibit substantial degradation under increasing bit error rates, MXFP6 and MXINT8 consistently provide significantly stronger resilience

---

### [247] Stale Cache Weakens Live Safety Interventions

**链接**: https://arxiv.org/abs/2612.32842
**作者**: Ali Al-Lawati, Md Toufikuzzaman, Minhua Lin, Jason Lucas, Suhang Wang, Dongwon Lee
**来源**: cs.LG cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> When the backbone of LLM agents is updated, the existing cache becomes $\textit{stale}$, i.e. was computed by a model version with older weights. To recompute the cache from history with the new weights can be costly, especially in large multi-agent systems. Yet reusing existing cache may have implications on safety, which to our knowledge has not been systematically investigated. This work considers two potential safety risks: (R1) whether stale cache introduces emergent safety vulnerabilities, and (R2) whether new safety interventions introduced in the updated models take effect. For the latter, we consider four safety interventions and a kill switch (an update that must stop the agent's output immediately, even mid-answer). We find that while stale cache shows no evidence of introducing emergent safety vulnerabilities, it routinely fails to apply new safety intervention. Finetuned interventions fail in 18% of interventions with stale cache compared with 3% after a full recomputation

---

### [248] Runtime Intervention for Reliable Coding Agents

**链接**: https://arxiv.org/abs/2612.32257
**作者**: Zhonghao Jiang, Haoye Wang, Jiakun Liu, Meng Yan, David Lo, Zhongxin Liu
**来源**: cs.AI cs.CL cs.SE
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language model-based coding agents resolve repository-level software engineering tasks through long-horizon autonomous execution. During such executions, they are prone to process defects that undermine both task resolution and the value of the resulting trajectories as training data. Human developers already mitigate such defects by intervening at runtime, but manual intervention is difficult to scale. To automate and scale it, we can introduce dedicated sub-agents to monitor the rollout, diagnose process defects, and perform remediations. A straightforward remediation is to inject a guidance prompt that points out the defect and suggests corrective actions. However, prompt-level remediation only weakly constrains future behavior and introduces external supervisory reasoning that a single agent cannot naturally produce, thereby neither effectively correcting the rollout nor preserving its compatibility with single-agent training and inference. To address such challenges, we prop

---

### [249] Guideline Induction from Disagreement for Hate Speech Classification

**链接**: https://arxiv.org/abs/2612.34692
**作者**: Paloma Piot and Eliseo Bao and Javier Parapar
**来源**: cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models (LLMs) can classify hate speech when prompted with a general definition. However, such definitions provide limited guidance for borderline posts on which annotators may disagree. To address this, we propose guideline induction, a method that derives example-grounded classification criteria from annotated posts and uses them in the prompts of LLM classifiers for hate speech classification. We investigate (a) how the choice of induction posts (disagreement, unanimous, or randomly sampled posts) and (b) how the annotation information provided to the guideline writer, including (i) aggregate labels, (ii) individual annotator votes, (iii) target groups, and (iv) annotator demographics, affect the effectiveness of the resulting guidelines. Our results show that induced guidelines improve over zero-shot prompting with a generic hate speech definition. Disagreement posts provide the strongest 80-shot demonstrations, while guidelines induced from these posts and enriched w

---

### [250] The Verification-Stopping Asymmetry in Long-Horizon Coding Agents: A Longitudinal Single-Practitioner Multi-Agent Field Study and Controlled Multi-Repository Agent Ablation

**链接**: https://arxiv.org/abs/2612.31933
**作者**: Wenhui Jin, Wutong Sun
**来源**: cs.SE cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Why do coding agents that saturate single-issue benchmarks drift over months of maintenance? We pair a single-practitioner study over 15 active months (18.44 GiB of Cursor, Claude Code, Codex, and Antigravity traces, N = 28 projects) with 210 controlled multi-repository runs and examine this gap through the verification-stopping asymmetry: harnesses return local execution errors automatically, yet stop once a model claims open-world completeness. In the field, 79.63% of surviving code files remain uncommitted (92.96% of LOC in two workspaces), and 3/16 tested projects contain 222 read_text()/markup pseudo-assertions (98.20% in two), co-edited in 54.05% of fix commits across both Git repos. Oversight splits between marathon continuation/approval prompts (+16.94 pp, q_BH = 0.0122) and 658 mostly clue-free challenges after completion claims, 39.21% preceding file edits (65.83% broken invariants in 120 LLM-coded rounds). Known-rule escape stays at 84%-86% under zero-hook prose rules, where

---

### [251] A Meta-Prompting Multi-Agent Framework with Self-Media Filtering for Authentic Smart Cultural Tourism Planning

**链接**: https://arxiv.org/abs/2612.33505
**作者**: Shuai Yan, Jinyu Xi, Shuhao Zou, Ying Wang, Yang Xu, Ke Wang
**来源**: cs.IR cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Smart cultural tourism demands authentic, dynamic decision support - yet LLMs hallucinate and raw UGC is noisy. To bridge this, we propose a meta-prompting multi-agent framework that filters self-media noise via a lightweight DQC pipeline (32 KB, 0.6 s/post) and coordinates domain-specific knowledge via parallel prompt generation. The end-to-end workflow completes planning in about 1.83 minutes, enabling real-time deployment on edge devices. Evaluated on Tibet travel planning, our method outperforms baselines in authenticity (+49.25% ablation gain), cost-effectiveness, and usability, with automated 9-dim evaluation confirming robustness. The framework enables reliable, experience-grounded LLM reasoning in vertical domains.

---

### [252] Security Challenges and Malicious Skills in AI Agent Ecosystems

**链接**: https://arxiv.org/abs/2612.32876
**作者**: Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar
**来源**: cs.CR cs.AI cs.LG
**匹配关键词**: Large Language Model
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signing, content hashing, provenance attestation, and pre-publication scanning. We argue that this response rests on an assumption agent skills systematically violate. Each of these controls binds trust to a \emph{fixed artifact}, whereas a skill's behavior is determined by an \emph{effective instruction surface} that the artifact merely references and that is resolved at execution time. We formalize this surface as the union of local package content, the resolved dependency closure, remotely fetched instruction sources, and self-written persistent state, and define the \emph{residual surface} as the portion lying outside the signed boundary. We show that four separately catalogued attack mechanisms---unresolved depe

---

### [253] Beyond Correctness: Measuring Reasoning Diversity in Large Language Models

**链接**: https://arxiv.org/abs/2612.33618
**作者**: Itai Mondshine, Ido Amos, Liat Ein-Dor, Guy Uziel, Ateret Anaby Tavor, Roy Schwartz
**来源**: cs.CL cs.AI cs.LG
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Reasoning benchmarks are evaluated primarily with correctness-based metrics such as pass@k, which measure whether a model can solve a problem but not whether its solutions use different strategies, e.g., solving a quadratic equation by factoring or by the quadratic formula. We study this overlooked dimension as reasoning diversity: the ability to solve the same problem in multiple valid ways. Automatic metrics mostly capture surface variation, while human and LLM judgments require a new inference per solution and yield no shared strategy representation. We instead learn a strategy-organized embedding space. We introduce the Mathematical Reasoning Strategies corpus (MaRS), 7,626 solutions labeled under a shared taxonomy of 71 strategies, and use it to train an encoder that represents solutions by strategy rather than problem content or surface form. Our encoder outperforms all embedding baselines within problems and substantially improves cross-problem retrieval and clustering, generali

---

### [254] Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers

**链接**: https://arxiv.org/abs/2612.35119
**作者**: Henry R. Ehrenberg, Vincent Sunn Chen, Austin W. Hanjie, Gabriel Orlanski, Devjeet Raj Roy, Frederic Sala 等 (7 人)
**来源**: cs.SE cs.AI cs.CL
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Coding agents are expected to perform like senior engineers: they are tasked with building features from underspecified requirements, investigating and fixing bugs from user-reported symptoms, and writing high-quality code that meets broader codebase standards. However, popular benchmarks evaluate agents like "junior" software engineers, with highly specified instructions and a focus on behavioral correctness alone. This gap is a consequence of standard grading approaches: pre-written verifiers require full interface specification while LLM-as-a-judge approaches give up the reliability of executing code. Neither can reliably grade senior-level work, which admits many valid solutions that differ in quality. We close the gap with two mechanisms: a verification agent that writes verifier tests adapted to each solution, and a taste judge that assesses code quality in a grounded manner. Using these techniques, we built Senior SWE-bench, a benchmark of 100 tasks (50 public and 50 held-out to

---

### [255] Automated Clinical Summary Generation from interRAI Assessments Using Large Language Models: A Multi-Method Evaluation of Quality, Safety, and Equity

**链接**: https://arxiv.org/abs/2612.34436
**作者**: Mahfuz Rahman, Devindi Madubhashini Dissanayake Adikaramge, Vajisha Wanniarachchi, Joanna Hikaka, Ngaire Kerse, Jim Warren
**来源**: cs.CL cs.AI
**匹配关键词**: LLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> interRAI assessments are mandated for all publicly funded home and residential aged care in New Zealand. Each includes hundreds of item responses and algorithm-generated scores, a complex record that is difficult for non-specialists to interpret and challenging for large language models (LLMs). We examined whether enriching interRAI data into human-readable text with a purpose-built Codebook improves the quality and safety of LLM-generated summaries, whether retrieval-augmented generation (RAG) adds further benefit, and whether summaries differ by patient ethnicity. Using GPT-4.1, we generated 560 summaries across Home Care (HC) and Long-Term Care Facility (LTCF) settings, three data preparation approaches (raw, Codebook-enriched, and enriched with RAG), and two audiences (clinicians and care staff), for 80 patients in the main evaluation (equal M\=aori and European representation) and 40 for bias analysis. Evaluation combined automated error analysis, a modified PDQI-9 instrument, sem

---

### [256] Generative Co-Evolution: Rethinking Weakly-Supervised Video Highlight Detection in the MLLM Era

**链接**: https://arxiv.org/abs/2612.33287
**作者**: Shichao Li, Xinyu Li, Jinghang Li
**来源**: cs.CV cs.AI cs.LG
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weakly-supervised video highlight detection (WSVHD) aims to localize highlight moments using only video-level labels. While Multimodal Large Language Models (MLLMs) possess strong reasoning capabilities, adapting them to WSVHD remains underexplored and is severely bottlenecked by sparse supervision and complex topic semantics. Conventional supervised fine-tuning (SFT) struggles under this signal scarcity, whereas semi-supervised approaches are constrained by static unlabeled datasets and laborious manual curation that stall rapid model iteration. To address this problem, we introduce a novel generative-adversarial post-training framework that drives MLLM performance improvement for WSVHD without human-curated unlabeled data. Rather than relying on isolated multiple instance learning, we introduce a generative model that co-evolves with the MLLM using an efficient video synthesis tool. Through parameter updates guided by Group Relative Policy Optimization (GRPO), the generative model mo

---

### [257] The Plot Thickens: Quantitative Part-by-Part Exploration of MLLM Visualization Literacy

**链接**: https://arxiv.org/abs/2504.02217
**作者**: Matheus Valentim, Vaishali Dhanoa, Gabriela Molina Le\'on and Niklas Elmqvist
**来源**: cs.HC
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [258] Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled Projection Rendering

**链接**: https://arxiv.org/abs/2612.33823
**作者**: Qianli Chen
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Traditional text-to-video (T2V) pipelines use Multimodal Large Language Models (MLLMs) merely as external prompt expanders, distilling rich reasoning into flat 1D text strings that are re-encoded by text encoders before entering Video Diffusion Transformers (DiTs). This paper introduces the Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS), a novel paradigm where the MLLM acts as the central cognitive core and agent controller, while the DiT serves strictly as a generative projection renderer. Instead of text strings, the MLLM emits continuous multi-layer composite hidden state trajectories ($\bar{H}_{total}^k = [\bar{H}_{prefix} ; \bar{H}_{global\_story} ; \bar{H}_{ref\_semantic} ; \bar{H}_{shot}^k]$), preserving high-dimensional spatio-temporal dynamics and camera trajectories. A Bidirectional Adapter converts causal language states into bidirectional visual conditions. Furthermore, we propose a Dual-Pathway Reference Decoupling Mechanism that injects pixel-le

---

### [259] M^3-Bench: Multi-Modal, Multi-Hop, Multi-Threaded Tool-Using MLLM Agent Benchmark

**链接**: https://arxiv.org/abs/2511.17729
**作者**: Yang Zhou, Mingyu Zhao, Zhenting Wang, Difei Gu, Bangwei Guo, Ligong Han 等 (10 人)
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [260] SpaCE-Eval: A Benchmark for Real-World Multi-Modal Reasoning

**链接**: https://arxiv.org/abs/2612.33932
**作者**: Xuyou Yang, Yucheng Zhao, Wenxuan Zhang, Immanuel Koh
**来源**: cs.AI cs.CL
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-modal Large Language Models (MLLMs) represent a significant advancement in artificial intelligence. Among the growing capabilities exhibited by MLLMs, abilities to understand and reason in real-world environments stand out as particularly vital as a fundamental prerequisite for a wide array of real-world applications. The current methods for evaluating MLLMs often fall short in their ability to comprehensively assess these crucial capabilities. However, being able to reason on complex environment-scale spaces, for example, room spaces, building spaces, and even urban spaces, and to predict the future and plan actions, is essential for humans and various autonomous agents to survive in the real physical world. To address these gaps, we propose a visual-question-answering benchmark, SpaCE-Eval (Spatial Reasoning, Commonsense Knowledge and Environment Interaction), designed to evaluate MLLM's reasoning abilities in real-world environments. As the name suggests, it challenges the mod

---

### [261] Skill-$\pi$: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning

**链接**: https://arxiv.org/abs/2612.32245
**作者**: Pingyi Miao, Xianlai Chen, Yunbo Wang, Yuxin Peng
**来源**: cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Post-training with explicit reasoning trajectories is important for enhancing the reasoning capabilities of Multimodal Large Language Models (MLLMs). However, obtaining high-quality reasoning trajectories typically requires costly human annotation or supervision from stronger external models. To reduce this cost, self-improvement paradigms have emerged, enabling models to generate, verify, and learn from their own reasoning experience. Despite their effectiveness, existing self-improvement methods remain largely trajectory-centric, repeatedly consuming sample-specific reasoning trajectories while leaving persistently unresolved samples with little contribution to subsequent improvement. In this work, we introduce Skill-$\pi$, \textit{a \textbf{skill}-\textbf{p}ol\textbf{i}cy co-evolution framework that turns self-generated multimodal experience into reusable reasoning skills and continuously expands their capability coverage.} In Skill-$\pi$, a shared MLLM policy jointly performs skill

---

### [262] DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation

**链接**: https://arxiv.org/abs/2612.34196
**作者**: Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin 等 (8 人)
**来源**: cs.CV cs.AI
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-action human video generation aims to produce a video where a character performs a coherent sequence of multiple actions from reference images and textual prompts. Existing Image-to-Video (I2V) models often fail to produce complete, logically ordered motions due to inherent difficulties in complex temporal reasoning. In this work, we present DemoChain, a novel decoupled paradigm that reframes this problem by separating high-level action planning from low-level visual rendering. Our core idea is to distill physical motion priors from Multimodal Large Language Models (MLLMs) in a "Motion-Chain" manner to guide the generation process. First, in the action planning stage, we introduce the Key Motion Reasoning module, which leverages the physical motion priors embedded in the MLLM to generate fine-grained and descriptive prompts. This translates a concise user prompt into fine-grained textual descriptions capturing the latent kinematic principles of each action. Subsequently, to bette

---

### [263] Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content

**链接**: https://arxiv.org/abs/2612.32301
**作者**: Tian Lan, Qingquan Qiu, Chenxi Zhou, Jiang Li
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Text-to-image generation models are increasingly used to create text-rich visual content such as posters, advertisements, and promotional materials. However, rendered text in these images often exhibits generation-induced visual corruption, such as distorted strokes, fused components, and malformed or non-standard glyphs. Although many imperfect Chinese text regions remain readable to humans despite deviating from standard written forms, the same corruptions can trigger three representative MLLM failure modes: glyph confusion, language-prior over-guessing, and structure-matched confusion. This creates an underexplored evaluation gap: whether multimodal large language models (MLLMs) can recover human-readable intended text from imperfectly generated visual text. We introduce GenRead-CN, a benchmark for human-aligned Chinese text recovery in AI-generated visual content. It contains 5,563 human-calibrated text regions from AI-generated posters, each paired with a local crop, full poster, 

---

### [264] Diving in Pairs: Probing-Driven Injection for Difference Perception in MLLMs

**链接**: https://arxiv.org/abs/2612.33419
**作者**: Yudi Shi, Shangzhe Di, Jiayin Cai, Weidi Xie
**来源**: cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Despite strong general visual understanding, multimodal large language models (MLLMs) remain unreliable at identifying subtle differences between images. We ask whether this failure arises only during reasoning or earlier, from visual representations that do not readily expose the relevant differences. To investigate this question, we introduce a controlled probing framework that measures the strength, coverage, and spatial accessibility of pairwise difference information across frozen visual representations. The probe reveals that difference accessibility depends jointly on the representation and its encoding strategy, and identifies V-JEPA-2.1 as the strongest and most consistent representation tested. Building on this diagnosis, we propose DAVEI (Difference-Aware Visual Evidence Injection), a parameter-efficient, encoder-flexible interface that projects and interleaves probing-selected auxiliary features with MLLM's native visual tokens. Using this probing-selected evidence, DAVEI t

---

### [265] Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation

**链接**: https://arxiv.org/abs/2612.33569
**作者**: Shuai Yang, Tianyu Wang, Jiuxiang Gu, Shaoteng Liu, Hanwen Jiang, Haodong Li 等 (9 人)
**来源**: cs.RO cs.CV
**匹配关键词**: MLLM
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support. We present Embodied Studio, an agent-driven platform that turns task descriptions, written as text, images, and scoring rules, into executable simulated tasks. For each task, the agent implements the required scene, physics, and scoring code, refines it with feedback from independent critics, and can later edit it into harder variants. Using Embodied Studio, we construct RoboCha-40, a benchmark of 40 tasks at three difficulty levels that tests reasoning and precision as well as dynamic manipulation and heterogeneous multi-robot cooperation, two capabilities seldom found in prior benchmarks. We evaluate 10 configurations from five MLLM famili

---

### [266] Beyond Model Rankings: Auditing EEG Foundation Models on Motor Imagery

**链接**: https://arxiv.org/abs/2609.23924
**作者**: Kevin Zhou, Sparsh Roy
**来源**: cs.LG q-bio.NC
**匹配关键词**: EEG, Foundation Models, Motor Imagery
**相关性评分**: 11.0
**数据来源**: arXiv CS Mailing

---

### [267] Subject Identity as a Shortcut: Rethinking Self-Supervised Pretraining for EEG Foundation Models

**链接**: https://arxiv.org/abs/2612.32939
**作者**: Ziyuan Zhang, Xu Zhang, Yang Zheng, Kaitai Guo, Minghao Dong, Jimin Liang
**来源**: cs.LG cs.AI cs.HC
**匹配关键词**: EEG, BCI, Foundation Models
**相关性评分**: 9.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography foundation models (EEG-FMs) promise to learn transferable neural representations from unlabeled corpora, yet whether self-supervised pretraining achieves this remains unclear. We audit frozen representations of five released EEG-FMs across five canonical brain--computer interface (BCI) benchmarks using linear probing, variance decomposition, $\textit{t}$-SNE, and representational similarity analysis. A consistent pattern emerges: pretraining strengthens subject identity information without comparable gains in task-related information, revealing $\textit{subject identity shortcuts}$ as a shared failure mode of prevailing EEG self-supervised paradigms. To identify the underlying mechanisms, we pretrain MAE-style and MoCo-style EEG-FMs on a multi-source corpus. Masked reconstruction preferentially exploits subject-related spatial structure over temporal context, whereas contrastive learning leverages subject differences for positive-pair consistency and separation f

---

### [268] Robust Cross Subject EEG Decoding via Distributional Variance Modeling

**链接**: https://arxiv.org/abs/2612.35103
**作者**: Tiehang Duan, Al Zadid Sultan Bin Habib, Donald A. Adjeroh, Cui Tao, Dongxiao Zhu
**来源**: eess.SP cs.AI cs.LG
**匹配关键词**: EEG, BCI
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Latest progresses in brain computer interfaces (BCI) highlights the potential of deep learning for accurate interpretation of brain signals. The current challenges for further improvement of decoding performance involve: 1) substantial variability in signal patterns across different subjects which significantly impacts the model's performance on signals from unseen subjects; 2) unidentified sources of noise and corruptions pose challenge towards the robustness and generalization ability of the model; 3) the scale of brain signal datasets is usually limited owing to data gathering and labeling expenses, making it necessary to mitigate overfitting during the training process. Earlier studies employed data augmentation methods to address these challenges, which involves hand-crafted design of the augmentation operations based on human expertise, yielding sub-optimal performance. In this work, we perform parametric modeling of the variance lying in data distributions, and propose to lessen

---

### [269] When the Population Prior Is the Ceiling: On the Recoverability of Individual Affective Differences in EEG-fNIRS Continuous Emotion Regression under Small-Cohort Data

**链接**: https://arxiv.org/abs/2612.35404
**作者**: Jiaxi Yuan, Mingyu Li, Wenjin Qin, Licong Liu
**来源**: cs.LG cs.HC
**匹配关键词**: EEG, Neural Signal
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor. We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% of valence/arousal label variance to the shared stimulus (inter-subject correlation 0.84/0.67), while the systematic individual part is only 7-9%. We then ask whether the neural signal can recover that individual part. Framed as a ladder of increasingly expressive hypotheses - per-second residual, per-subject offset, per-subject affine calibration, and a deep multimodal graph-temporal model - none recovers it under leave-o

---

### [270] UniBraD: A Unified Multimodal Multitask Framework for Non-invasive Brain Decoding

**链接**: https://arxiv.org/abs/2612.34929
**作者**: Yulin Zhou, Jintao Guo, Shumeng Li, Luyang Cao, Jian Zhang, Jingyu Zhou 等 (9 人)
**来源**: cs.CV
**匹配关键词**: EEG, Brain Decoding
**相关性评分**: 5.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent progress in vision--language and generative models has substantially accelerated the development of non-invasive brain decoding. However, existing studies typically investigate hemodynamic signals measured by fMRI, EEG and MEG in isolation, leaving unified decoding across these fundamentally different neural modalities largely underexplored. Meanwhile, most multimodal approaches remain task-specific, relying on separate architectures, and optimization objectives for individual decoding tasks. Extending such systems to new output formats consequently requires substantial model redesign and retraining, limiting their scalability beyond a predefined set of tasks. General-purpose models for natural-image understanding and generation offer a promising solution by formulating heterogeneous decoding objectives within a unified framework, thereby supporting applications, such as stylized generation. To this end, we introduce UniBraD, a unified multimodal multitask framework for decoding

---

### [271] Barycentric Prototype Learning for Multilingual EEG Speech Decoding

**链接**: https://arxiv.org/abs/2612.33839
**作者**: Jung-Sun Lee, Ha-Na Jo, Eunyeong Ko
**来源**: cs.AI cs.SD
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multilingual speech decoding from electroencephalogram signals requires a classifier that can accommodate different label inventories, not only a reusable neural encoder. We propose UniSpeechEEG, a barycentric speech intent prototype framework built on a pretrained electroencephalogram (EEG) foundation encoder. Its idea is to generate dataset-specific classifier prototypes from a shared speech-label graph rather than learn an independent output head for each dataset. Metadata-defined correspondences map phonological, articulatory, semantic, and translation relations to canonical speech nodes. Relational message passing produces shared node representations, and each candidate label reads out a normalized barycentric combination as its classifier prototype. In our experiments, the EEG backbone is frozen, and the shared projection and prototype generator are optimized using source-label cross-entropy. A new candidate inventory is instantiated from linguistic metadata without fitting targe

---

### [272] PAMI-Net: Prototype Alignment and Multimodal Interaction for Cross-Subject EEG--Eye Emotion Recognition

**链接**: https://arxiv.org/abs/2612.34568
**作者**: Yi Zheng, Guixing Fu, Jiaqi Wang, Pengbo Qiao, Lingfei He, Jiong Zhang 等 (8 人)
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Electroencephalography (EEG) and eye-tracking signals provide complementary information for emotion recognition, and effective cross-modal interaction can improve recognition performance. However, inter-subject distribution shifts and modality heterogeneity make such interactions vulnerable to irrelevant feature variations and mismatches in emotional semantics. Existing alignment methods mainly reduce overall inter-subject distribution discrepancies, but often fail to preserve the discriminative structure of emotion categories while establishing instance-level correspondences between heterogeneous modalities. This limits the effective use of cross-modal complementarity. To address these challenges, this paper proposes the Prototype Alignment and Multimodal Interaction Network (PAMI-Net) for cross-subject multimodal emotion recognition. PAMI-Net integrates domain-level distribution alignment, class-conditional prototype alignment, and bidirectional cross-modal instance matching based on

---

### [273] An Evaluation of the Universal Brain Model on the EEG-FM-Compass Benchmark

**链接**: https://arxiv.org/abs/2612.20103
**作者**: Dingkun Liu, Zhu Chen, Zelong Yu, Yuheng Chen, Qifeng Li, Yaozhi Wen 等 (7 人)
**来源**: cs.LG cs.HC
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [274] The Bonn EEG dataset was never designed for epilepsy diagnosis

**链接**: https://arxiv.org/abs/2612.15061
**作者**: Jeet Bandhu Lahiri, Puneet Agarwal, Suman Kushwaha, Mridula Singh, Siddharth Panwar
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [275] NeuroAction: Aligning EEG to Discrete Motion Primitives for Continuous Motion Decoding

**链接**: https://arxiv.org/abs/2611.30817
**作者**: Yi Liu, Qi Zhang, HaoLin Li, Lai Zhong Yuan, Lei Zhu, Heng Tao Shen
**来源**: cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [276] Tesseract Mindflow: Synthaesthetic Robotic Painting via Shared Autonomy to Restore Creative Agency for Diverse Abilities

**链接**: https://arxiv.org/abs/2612.31897
**作者**: Justin Baird, Jackie Tan, Richard Savery
**来源**: cs.AI
**匹配关键词**: EEG, BCI
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Brain-robot interfaces (BRIs) for persons with severe motor impairments have historically been constrained by the mismatch between the high-dimensional control requirements of robotic systems and the low-bandwidth signals obtainable from non-invasive electroencephalography (EEG). This paper introduces Synthaesthetic BCI, a framework unifying lightweight neural sensing, shared autonomy robotics, generative AI, and robotic artistic execution into a single expressive human-machine system. Building upon a multi-year embodied AI and robotic art research program, the proposed framework extends earlier multimodal painting systems toward accessible neural and physiological interaction. Rather than claiming completed high-bandwidth neural intent decoding, the current implementation adopts a practical Muse 2-based architecture using four EEG channels, jaw clench, eye blink, and inertial movement signals to modulate robotic painting through shared autonomy. The system is positioned as a human-cen

---

### [277] Transferring EEG-Aligned Visual Geometry to Unseen Concepts

**链接**: https://arxiv.org/abs/2612.33841
**作者**: Jung-Sun Lee, Ha-Na Jo, Seung-Han Kim
**来源**: cs.AI
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neural supervision can reshape visual representations to align with human neural responses, but generalization to unseen concepts remains unclear. We investigate this by adapting the representational geometry of frozen visual encoders to electroencephalogram (EEG) responses. Residual bottleneck adapters are trained on cached CLIP, SigLIP, and DINOv3 features while visual backbones and EEG preprocessing remain fixed. Supervision matches pairwise concept similarities rather than predicting EEG signals, and adapters require only images at inference. Evaluation on THINGS-EEG2 uses concepts and images held out from adapter training. A combined mean-squared-error and correlation objective increases held-out Spearman representational similarity from 0.159 to 0.271 for CLIP and from 0.116 to 0.250 for SigLIP. DINOv3 improves from 0.094 to 0.144, with positive gains across all five folds, though it remains below the vision-language encoders. Permuting EEG concept correspondence during training 

---

### [278] Aligning What EEG Can See: Hierarchy-Aware Visual Targets for Brain-Vision Matching

**链接**: https://arxiv.org/abs/2603.07077
**作者**: Jingyi Tang, Shuai Jiang, Fei Su and Zhicheng Zhao
**来源**: cs.CV
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [279] BrainBench: Benchmarking Large Language Models for Comprehensive EEG Understanding

**链接**: https://arxiv.org/abs/2608.04156
**作者**: Yangxuan Zhou, Yuning Chen, Chen Wu, Jiquan Wang, Shijian Li, Gang Pan 等 (7 人)
**来源**: cs.AI cs.LG
**匹配关键词**: EEG
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [280] Universal Brain Model: scaling a single architecture across recording devices

**链接**: https://arxiv.org/abs/2612.34411
**作者**: Hubert Banville, St\'ephane d'Ascoli, Simon Dahan, Julien Gadonneix, Bruno Aristimunha, Yohann Benchetrit 等 (10 人)
**来源**: cs.LG q-bio.NC
**匹配关键词**: EEG
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). We trained a single architecture on more than 100,000 hours of recordings from over 35,000 individuals, using both self-supervised and supervised learning. We compare it with 60 foundation and task-specific models on NeuralBench, a benchmark we here extend to all five devices with 74 cognitive, physiological and clinical tasks. Universal Brain Model obtains the highest overall score on every device and is in the top-3 on 73

---

### [281] PhysioTRACE: Provenance-Aware Stress Tests for Physiological Foundation Models

**链接**: https://arxiv.org/abs/2609.34466
**作者**: Ayana Mussabayeva, Anuar Aimoldin, Olivier Oullier, Xue Liu, Kun Zhang
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [282] Knowing the Patient Before Treating: ICU Foundation Models Built on Medical History

**链接**: https://arxiv.org/abs/2612.32494
**作者**: Guangyi Zhang, Jana Lipkova, Theodore Pak, Amir Rahmani
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Clinical care begins with history taking, yet existing ICU foundation models treat bedside prediction as anonymous signal processing and show how unstable a patient is rather than who is in the bed. We introduce the UCI Health ICU Foundation Model (UCI ICU FM), a complete end-to-end ICU foundation model trained on unbroken emergency-to-ICU records from 18,886 adults. Built on the UCI Health Critical Care dataset, UCI ICU FM structures pre-admission history from clinical text and coded data without treating missingness as negation and models continuous physiology and treatments to establish proactive prescribing, selective restraint, and early foresight. When bedside monitors stay silent, proactive prescribing catches needed treatments ahead of ordering even without the defining diagnosis, infers hospital care directly from chronic illness without home drug lists or priors, cuts ICU false alarms, and flags post-medication complications. Rather than imposing blanket bans, selective restr

---

### [283] When Does Fine-Tuning Help Tabular Foundation Models?

**链接**: https://arxiv.org/abs/2612.31665
**作者**: Justin Eduard Hulha, Alexander M\"ollers
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models have brought transformer-based deep-learning capabilities to the domain of tabular data, which is ubiquitous across industry and science. We investigate when these tabular foundation models benefit from weight updates through full supervised fine-tuning (SFT). Fine-tuning is the standard way to adapt foundation models, but for TFMs it is unclear whether it is worth the extra compute, especially for the newest models. We therefore evaluate eight tabular learners (TabPFNv2, TabPFN-2.5, TabPFN-3, TabPFN-3.5, TabPFN-3.5-Fast, TabICLv2, Mitra and Mitra-v2) with and without prior fine-tuning across 55 classification and regression datasets. Fine-tuning improves performance slightly to moderately on most datasets for all models. The clearest overall gains are observed for Mitra and TabPFNv2, while the gains of the newer TabPFN models are smaller and mostly limited to multiclass and regression tasks. With fine-tuning, the permissively licensed TabICLv2 and TabPFNv2 be

---

### [284] Federated Learning from Vision-Language Foundation Models: Theoretical Analysis and Method

**链接**: https://arxiv.org/abs/2409.19610
**作者**: Bikang Pan, Wei Huang, Ye Shi
**来源**: cs.LG cs.CL cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [285] Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation

**链接**: https://arxiv.org/abs/2612.35368
**作者**: Oroel Ipas, Guillermo Gomez-Trenado, Roc\'io Romero-Zaliz, Isaac Triguero
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the original feature space. We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples. PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed labels. PICS builds a single global context in the original feature space that can be 

---

### [286] One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training

**链接**: https://arxiv.org/abs/2612.35491
**作者**: Syed Mohammed Danish, Rishubh Parihar, R. Venkatesh Babu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In this work, we study foundation model equivariance under object identity-preserving transformations (IP transformations) - operations that alter an object's 3D position, orientation, background, or scene composition. To systematically evaluate this, we introduce ObjectIP-Bench, a diverse benchmark of paired images capturing controlled IP transformations. Evaluating state-of-the-art DINO and V-JEPA models reveals that existing features drift significantly under moderate-to-large transformations, such as pose changes and scene clutter. To bridge this gap, we propose a fine-tuning approach with dual, complementary objectives: a local feature-matching loss to enforce dense correspondence consistency and a global consistency loss to ensure that pooled object representations remain invariant under

---

### [287] Do Foundation Models Improve Diabetic Retinopathy Lesion Segmentation? A Controlled Multi-Dataset Validation

**链接**: https://arxiv.org/abs/2612.32485
**作者**: Kerol Djoumessi and Jeremiah Fadugba
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Diabetic retinopathy (DR) lesion segmentation can make the evidence behind a grade inspectable, but annotations are scarce, and results rarely leave the dataset a model was trained on. Foundation models pretrained on retinal or medical images promise to relax this bottleneck, yet their benefit has not been separated from differences in architecture and training. We train 15 configurations (ResNet-50 CNNs, nnU-Net, transformers and four foundation-model encoders: FLAIR, RETFound, MedSAM, RetSAM) on IDRiD, DDR and FGADR with three seeds under one protocol (nnU-Net with its own pipeline), including two encoder pairs that differ only in their initial weights. We evaluate them in-domain, on three external datasets (MAPLES-DR, e-ophtha, DIARETDB1), across predicted image-quality strata and under synthetic degradations, with paired bootstrap tests. No foundation model outperformed the best standard model in-domain: nnU-Net and SegFormer were the only models not significantly worse than the be

---

### [288] Discretize First, Propagate Later: Revisiting Text-Free Multi-Domain Graph Foundation Models

**链接**: https://arxiv.org/abs/2612.34730
**作者**: Xiang Chen, Zhiwen Tang, Jiahui Wang, Hao Peng, Kun Yue
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization. Previous works primarily focus on designing adaptation strategies to mitigate distribution shifts across graph domains, but overlook the sensitivity of feature transformation layers in the shared graph neural network (GNN) encoder to inconsistent coordinate semantics, as well as the generalization potential of graph propagation. To investigate these issues, we revisit the standard text-free GFM pipeline of feature alignment, graph encoding, and pre-training objectives. We find that (i) feature dimensional alignment alone cannot guarantee consistent coordinate semantics across domains; (ii) a neighboring subgraph discrimination objective can induce two-hop structural affinity without encoder-side propagation; and (iii) removing propagation layers during source pre-training improves transfer performance. Motivated by these insights, we propose DISPEL, a GFM b

---

### [289] Beyond OOD: Evaluating Large Foundation Models via Out-of-World Distribution

**链接**: https://arxiv.org/abs/2612.33194
**作者**: Guanyu Chen, Anqi Chen, Tianrun Xu, Guozhen Gao, Mengyi Cao, Tianren Zhang 等 (7 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large Foundation Models (LFMs) have shown strong performance across diverse tasks, yet it remains unclear whether such performance reflects genuine cross-distribution generalization or interpolation over web-scale pretraining data. Conventional out-of-distribution (OOD) evaluation is ineffective, since the boundaries of LFM pretraining corpora are opaque and data contamination is difficult to rule out. We construct counter-world rules that conflict with regular-world input--output semantics, introduce them through limited source fine-tuning, and evaluate transfer to a target domain with a different input distribution under the same rules. This leads to Out-of-World Distribution (OOWD), an OOD-like evaluation framework that approximates conventional OOD testing through a controlled extension of the pretrained model's training experience. We instantiate OOWD across diverse generalization settings, including symbolic-to-verbal mathematical, program-to-natural-language, cross-style visual,

---

### [290] When Dynamics Shift, Robust Task Inference Wins: Offline Imitation Learning with Behavior Foundation Models Revisited

**链接**: https://arxiv.org/abs/2605.17017
**作者**: Rishabh Agrawal and Rahul Jain and Ashutosh Nayyar
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [291] The deepest stage of masked-autoencoder 3D U-Nets is dead or bypassed: implications for medical image foundation models

**链接**: https://arxiv.org/abs/2612.34598
**作者**: Ricky Walsh, Aditya Rastogi, Constantin Ulrich Harsy, Philipp Vollmuth
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Masked-autoencoder (MAE) pretraining underlies many state-of-the-art medical image foundation models. In a survey of 50 public 3D foundation models, we found that six have a dead deepest encoder stage, i.e., the weights received no effective gradient during pretraining and only shrank under weight decay. All six are CNNs pretrained with plain U-Net skip connections and an SGD recipe, and five of them are MAEs. In controlled pretraining runs on brain MRI, we found that the stage died only with both SGD and plain skips; with AdamW, mask-token skips or no skips, it trained. We examined the effect on three segmentation and three classification tasks, and found no evidence that dead deep stages affected downstream performance after full fine-tuning. However, the scale of the pretrained deep weights affected how much the weights moved under different fine-tuning recipes -- AdamW fine-tuning overwrote small SGD-pretrained weights, whereas SGD fine-tuning left large AdamW-pretrained deep weigh

---

### [292] What from Tokens, Where from Pixels: A Lightweight Image-Guided Segmentation Head for Geospatial Foundation Models

**链接**: https://arxiv.org/abs/2612.32332
**作者**: Giuseppe Guarino, C\'assio F. Dantas, Roberto Interdonato, Raffaele Gaetano, Matteo Ciotola and Dino Ienco
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Geospatial foundation models (GFMs) are increasingly used for semantic segmentation of satellite imagery, where labels are scarce and expensive. However, the standard segmentation heads decode from the encoder tokens alone, which are 8 to 32 times coarser than the input, and recover the input resolution by interpolation, so that class boundaries are placed at the token scale rather than at the pixel scale. To address this, we propose IGLOO, a lightweight image-guided segmentation head that follows a simple division of labour: what is in a region is read from the encoder tokens, where its boundaries lie is read from the pixels. Specifically, a thin convolutional branch extracts multi-scale detail from all spectral bands of the input, including those the encoder never saw during pre-training. A gated decoder then fuses the projected encoder features with this detail at every scale down to the input resolution, where every pixel is classified without interpolating logits. Extensive experi

---

### [293] MORPH: Multimodal PDE Foundation Models and Applications to Physical Systems

**链接**: https://arxiv.org/abs/2509.21670
**作者**: Mahindra Singh Rautela, Alexander Most, Siddharth Mansingh, Bradley C. Love, Alexander Scheinker, Diane Oyen 等 (9 人)
**来源**: cs.CV cs.AI cs.LG physics.comp-ph
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [294] Adapt or Sparsify? Foundation Models for Imbalanced SAR Ship Classification

**链接**: https://arxiv.org/abs/2612.32406
**作者**: Ch Muhammad Awais, Marco Reggiannini, Davide Moroni
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> In Synthetic Aperture Radar ship classification, rare ship types are both underrepresented and difficult to discriminate, as small, low-resolution targets provide few distinctive features. Sparse representations, which encode each image with a small number of active features, are a plausible means of isolating such features, but their effect on foundation models under class imbalance has received little attention. Objective of this work is to evaluate all the possible combinations of low-rank adaptation techniques, sparse autoencoders and class-weighted loss on eight foundation models and two benchmark datasets. Our results show that the beneficial effect of sparsity varies depending on the training order in the processing pipeline: when applied to frozen features or trained jointly with adaptation, sparsity lowers macro-F1. When applied after adaptation and combined with a reweighted classifier, it gives the highest macro-F1 and balanced accuracy on OpenSARShip (0.489 and 0.503, again

---

### [295] What Can Be Built with Grid Foundation Models? Early Ideas from the GridFM Challenge

**链接**: https://arxiv.org/abs/2612.34488
**作者**: Alban Puech, Carmine Delle Femine, Leire Garin Atxaga, Asier Diaz-Iglesias, Juan Pablo Maroto Herrera, Ane Miren Florez-Tapia 等 (10 人)
**来源**: cs.LG cs.SY eess.SY
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> What can be built with grid foundation models beyond emulating classical power-flow solvers? The 2026 GridFM Challenge invited the community to explore this question using GENCO and the OpenGridFM framework, attracting 36 open-source submissions. We summarize the breadth of these entries and examine five early application workflows spanning planning, operations, distribution grids, inverse problems, and markets, highlighting the potential advantages of each approach over classical methods and the evidence still needed to establish them.

---

### [296] Beyond Task Scores: Probing What Wireless Channel Foundation Models Learn

**链接**: https://arxiv.org/abs/2612.31404
**作者**: Berkay Guler, Giovanni Geraci, and Hamid Jafarkhani
**来源**: cs.NI cs.AI cs.LG eess.SP
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Wireless channel foundation models (WCFMs) are pretrained once and reused for many tasks, yet little is known about what their representations capture and what they lose. Each WCFM is pretrained on its own data and scored on its own downstream tasks, so these scores cannot be compared across models and cannot show which design and data choices shape what a WCFM learns. We propose ChaSE, a framework that defines 24 physical quantities of the link, the delays, the angles of departure and arrival, and the motion, with ground truth from ray-traced paths. ChaSE probes representations for each quantity with linear and nonlinear probes, and it separates information that is readily available, present but entangled, or lost relative to the raw channel. We apply ChaSE to six published WCFMs pretrained on the same channels and to one WCFM pretrained on data that differ in one property at a time. As sanity checks, ChaSE recovers the expected effects of power normalization and of removing motion or

---

### [297] Controlling Feature Reliance in Radiology Foundation Models through Representation Shaping

**链接**: https://arxiv.org/abs/2612.26318
**作者**: Tristan Gallent, Ching Fang, Vera Sorin, Maxwell Reynolds, Jack Wessell, Gian Marco Conte 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [298] Tabular Foundation Models for Time Series Segmentation: A Case Study in Subsurface Stratification

**链接**: https://arxiv.org/abs/2612.34534
**作者**: Elina Syrri, Tom Van Haren, Jessa Bekker, Vincent Derkinderen
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) predict labels for unseen instances without task-specific training, by using labelled rows as context. Beyond tabular data, TFMs have been extended successfully to time series forecasting and classification, but their application to segmentation remains underexplored. Segmentation requires two properties that TFMs do not provide out of the box: temporal information, because they treat rows as an unordered set, and label persistence, because they predict each row independently. We propose a neurosymbolic TFM approach that includes both properties at inference time. Window features give each row information from its neighbouring steps, and a symbolic decoder enforces label persistence on the TFM predictions. We evaluate the approach on subsurface stratification, the geological task of identifying layers from signals measured over depth. By substituting depth for time, stratification is formulated as a time series segmentation task. On synthetic and real d

---

### [299] RADAR-Fuse: Beyond Ensemble Consensus via Disagreement-Aware Fusion of Pathology Foundation Models

**链接**: https://arxiv.org/abs/2612.32954
**作者**: Yekai Shen, Yuqian Wang, Zishun Liao, Wenting Chen, Qingsong Yao, S. Kevin Zhou 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models (PFMs) learn different representations of the same tissue, offering complementary information for whole-slide prediction. Output averaging leaves local differences between expert responses implicit, while heterogeneous feature spaces hinder patch-level feature fusion. We propose Reliability-Aware Disagreement for Aligned Routing and Fusion (RADAR-Fuse), a patch-level multi-PFM fusion framework. Prototype-guided semantic alignment matches cross-model prototypes and uses their intersecting patches as shared semantic anchors, establishing a common space for local feature fusion. A soft router jointly leverages aligned embeddings, local predictive disagreement, and WSI-level expert reliability context to assign patch-specific expert contributions. A unified multiple instance learning predictor then aggregates the fused patch representations into a slide-level prediction. We evaluate RADAR-Fuse on ten TCGA classification tasks, the EBRAINS official split, and six

---

### [300] AgriVFMBench: Are Vision Foundation Models Ready for Agricultural Robots in the Field?

**链接**: https://arxiv.org/abs/2612.35027
**作者**: Vasileios Tzouras, Paraskevas Pegios, Lazaros Nalpantidis
**来源**: cs.CV cs.RO
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agricultural robots need perception that works in the field, runs onboard with limited compute and energy, and learns from few labels. General-purpose vision foundation models (VFMs) transfer well, and agricultural VFMs have recently emerged, but each is evaluated under its own protocol and rarely on embedded hardware. We introduce AgriVFMBench, an open benchmark of five in-field tasks on nine datasets from ground robots, unmanned aerial vehicles (UAVs), and handheld and fixed cameras. We evaluate 17 backbones spanning general-purpose VFMs, agricultural VFMs, and ImageNet-pretrained models under a common protocol that addresses the perception and deployment requirements of agricultural robots. Our results show that general-purpose VFMs remain strong candidates for agricultural perception, although their suitability depends on the task and deployment constraints. Compact models such as ConvNeXt-T offer a favourable accuracy-efficiency trade-off for onboard deployment. Based on our findi

---

### [301] A Concept-Based Interpretability Benchmark for Pathology Foundation Models

**链接**: https://arxiv.org/abs/2612.32435
**作者**: Xinhe Zhang, Bojan Karla\v{s}, Minjun Kim, Arnau Marin-Llobet, Pengfei Jin, Yichen Wu 等 (9 人)
**来源**: cs.LG cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pathology foundation models are usually compared by downstream accuracy, which can hide differences in what their representations encode and what downstream predictors use. Existing concept-based methods often use concepts or explanations that depend on the model being analysed, which makes direct cross-model comparison difficult. We introduce a model-independent framework that compares foundation models using the same predefined pathology concepts. We derive 23 morphology factors from structured pathology reporting standards and ground them in 9,672 caption-asserted factor-panel examples from 4,586 open-access articles. Using factor-specific probes on 21 frozen encoders, comparing vision-only and vision-language models, we measure factor accessibility, or how well each factor can be linearly recovered from a representation. Encoders differ in both overall accessibility and their factor-level profiles, and models with similar overall accessibility can differ substantially in which fact

---

### [302] Unlocking Prefix Sharing in Time Series Foundation Models

**链接**: https://arxiv.org/abs/2612.34053
**作者**: Yunqin Zhu, Feng Qiu, Yao Xie
**来源**: cs.LG stat.ML
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast. Language models avoid this by reusing the key-value (KV) cache of a shared prompt, but such reuse is exact only if the representation of the history does not depend on what differs between forecasts. By tracing this dependency across 14 TSFMs, we find that causal attention is neither necessary nor sufficient for sharing the full history. Sampling generally permits sharing with fixed normalization, whereas future covariates break it wherever the history attends to them. For these models, we mask that attention and let each scenario recompute a short window of recent history, optionally fine-tuning under the mask with the original model as a teacher. Our attention kernel FlashBranch then reads the shared history and each forecast's own tokens in one fused pass. Speedups over independe

---

### [303] PathDense: Dense Morphological Representation Learning for Histopathology Foundation Models

**链接**: https://arxiv.org/abs/2612.30310
**作者**: Yiyan Luo, Minxi Ouyang, Taojie Zhu, Jiawen Li, Weiming Chen, Tian Guan 等 (7 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [304] Does Where Matter? Understanding Positional Debias in Vision Foundation Models

**链接**: https://arxiv.org/abs/2612.31437
**作者**: \`Alex Pujol Vidal, Jo\~ao Alves, Filip Slez\'ak, Joakim Bruslund Haurum, Rikke Gade, Andreas M{\o}gelmose 等 (10 人)
**来源**: cs.CV cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models (VFMs) encode spatial information that supports geometric reasoning but may also induce undesirable positional shortcuts in semantic matching. Although several positional debiasing methods have been proposed, their effectiveness across architectures and downstream tasks remains insufficiently understood. We formalize positional decodability and systematically evaluate four representative debiasing methods (BFD, INSID3, RASA, and ALiBi-DINO) across five VFMs spanning four pretraining paradigms and three positional encoding schemes. We assess semantic segmentation and keypoint correspondence, and introduce PROPOSE, a controlled synthetic benchmark for jointly measuring positional decodability and geometric preservation. Our results reveal substantial model- and task-dependent trade-offs. At its best observed configuration, INSID3 improves DINOv3 by +3.4 mIoU and +5.7 PCK@0.10, while stronger positional removal can substantially degrade depth and orientation estim

---

### [305] GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck

**链接**: https://arxiv.org/abs/2612.28435
**作者**: Junhua Shi, Qingyun Sun, Haonan Yuan, Jianxin Li
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [306] DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

**链接**: https://arxiv.org/abs/2612.35449
**作者**: Sharpa: Shuai Chen, Yiming Chen, Yiyang Chen, Zhongxi Chen, Zhijie Deng, Xiaoyang Du 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as a Dexterous World-Language-Action (DexWLA) model. We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile recordings, and (iii) omni-world modeling with privileged information about physical dynamics across modalities. We also develop an agentic harness to connect DexWLA with the VLM through multimoda

---

### [307] Auditable Adaptation of Foundation Models for Trustworthy Web Assistants

**链接**: https://arxiv.org/abs/2612.32667
**作者**: Ravi Ranjan, Agoritsa Polyzou
**来源**: cs.LG cs.CR cs.SE
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models powering web assistants continually adapt through personalization, fine-tuning, quantization, and updates to retrieved content. However, these changes can expose previously forgotten information or reintroduce biases that earlier interventions addressed. This paper investigates how to detect, repair, and evaluate such failures as models evolve. Building on completed work in privacy auditing, selective unlearning, and retrieval-based bias correction, we propose a four-stage update gate that detects and localizes risks, selectively repairs affected components, stress-tests the repairs under subsequent updates, and re-evaluates the assistant before release. We study this framework through an educational web assistant that uses Professor-Style Reinforcement-based Style Adaptation (PERSA) to personalize programming feedback. Our proposed evaluation protocol examines whether all previous erasure and fairness corrections remain effective across successive updates while prese

---

### [308] Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models

**链接**: https://arxiv.org/abs/2612.32317
**作者**: Justice Owusu Agyemang, Winifred Harriet Asante, Kwame Opuni-Boachie Obour Agyekum, Kwame Agyeman-Prempeh Agyekum, Francisca Adoma Acheampong, Jerry John Kponyo
**来源**: cs.CR cs.CL cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Apple's on-device foundation models are the most security-conscious ML artifacts we observed on the platform: base weights ship in per-device cryptex disk images with TSS personalization and integrity checks, behind a text-only SDK. We map what that hardening covers and what it does not: cryptex metadata declares DSME content encryption, yet every image enumerated on stock macOS 27.0.1 is raw and unencrypted, mounting read-only for an unprivileged user. On stock macOS 26.5 we inventory four Foundation Model asset families totaling 19.7 GiB across 210 bundles (inside 27 UAF families) and, to our knowledge for the first time publicly, recover: (1) a tiered-security model where only content-safety rule payloads are opaque, base cryptex images are unencrypted at rest, and LoRA adapters (36 files, 30-133 MB), tokenizers, and prompts are plaintext; (2) 19 distinct system prompts (16 instruction-bearing), 310 templates, a 757-string localization layer, and both guardrails, including a 3,556-c

---

### [309] Survey of Multimodal Geospatial Foundation Models: Techniques, Applications, and Challenges

**链接**: https://arxiv.org/abs/2510.22964
**作者**: Liling Yang, Ning Chen, Jun Yue, Yidan Liu, Jiayi Ma, Pedram Ghamisi 等 (8 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [310] TABS: A Dual-Track Training Algorithm Benchmark Suite across Classical and Foundation Models

**链接**: https://arxiv.org/abs/2612.34407
**作者**: Da Chang, Cheng Chen, Chunhao Han, Yaoshuai Ma, Qiankun Shi, Lvgang Zhang 等 (10 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> The choice of optimizer directly governs the convergence rate, compute cost, and final quality of deep neural networks, yet existing training benchmarks focus largely on small- to medium-scale GPU workloads. We introduce TABS (Training Algorithm Benchmark Suite), an open-source, 11-task dual-track benchmark spanning the Classical Model Track (ResNet-50, ViT-B/32, WMT18 En-Zh Transformer, Conformer ASR, GCN molecular prediction, and Matbench crystal regression) and the Foundation Model Track (Qwen3 with 1.7B/30B-A3B scaling, Qwen2 MoE 7B-A1.5B, CodeParrot-small, Stable Diffusion v2, and Qwen2-VL-2B alignment). Separating fixed task boundaries from the replaceable optimizer space, TABS combines Time-to-Target and Fixed-Budget evaluation and reports normalized relative time scores separately per track and timing scope. On Huawei Ascend 910C NPU clusters (1 to 64 NPUs), we benchmark seven optimizer families (AdamW, NAdamW, NAG, SGDM; Muon variants, AdamW, LAMB, SignSGD). First, rankings sh

---

### [311] Embodied Hygiene Inspection: Zero-Shot Mobile Swabbing in Poultry Processing Facilities with Vision-Language Foundation Models

**链接**: https://arxiv.org/abs/2612.33665
**作者**: Chaitanya Pallerla, Shiva Paudel, Dongyi Wang
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Environmental swabbing verifies sanitation in poultry processing plants, yet technicians still choose swab sites and collect samples by hand. We present a mobile swabbing robot that maps a pilot-scale poultry processing plant, uses a vision-language model (VLM) to label its surfaces and rate their hygiene risk without task-specific training, and swabs reachable high-risk sites. Because wet stainless steel corrupts depth and equipment moves between visits, map-derived targets can miss by centimeters or meters, so at every stop the VLM corrects the target in the live camera image. In a two-day field test, the day-1 map was reused unchanged at new day-2 spots to test robustness to scene changes. On day 1, map-derived targets lay 83-177 mm (mean 125 mm) from the intended surfaces, and after VLM correction three of four swabs touched them. On day 2, five of eight did (67% overall, 95% CI 39-86%), including a defeathering drum moved about 2 m overnight, which the map-only target missed by 1.

---

### [312] XR-Harness: Unified Embodiment Primitives for Physical Foundation Models

**链接**: https://arxiv.org/abs/2612.26417
**作者**: Heiro Lin, Vincent Chen, Haolin Zhuang, Alan Song, Niko Huang, Ebbo Xue 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 3.0
**数据来源**: arXiv CS Mailing

---

### [313] States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

**链接**: https://arxiv.org/abs/2612.35523
**作者**: Tianxing Wu, Yuanzheng Ci, Kaixin Ding, Xin Tao, Pengfei Wan, Ziwei Liu
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that native video representations can serve as effective modeling targets for large-scale, open-domain text-to-video generation. Our approach, WorldFlow, separates world-state modeling from visual rendering: a text-conditioned flow model first generates latent world states directly in native V-JEPA space, and a second-stage flow model then renders these states into high-quality videos in VAE space. This design retains the learned semantic structure of pretrained video representations as the basis for generation, while allowing fine visual details to be synthesized in a space designed

---

### [314] RADEO: A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities

**链接**: https://arxiv.org/abs/2612.32389
**作者**: Anant Mehta, Vicente Balmaseda, Xiyuan Wei, Ryan King, Varsha Goalla, Girish Bathla 等 (9 人)
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> We introduce RADEO, a unified self-supervised foundation model designed to learn generalizable representations across diverse medical imaging modalities. RADEO is pretrained on a curated dataset of about 60 million 2D medical images spanning 14 imaging categories organized into 10 broad imaging families, without using any form of external supervision. To advance toward general-purpose medical imaging intelligence, we develop a unified architecture with two key components: (1) a shared network backbone that learns representations across all imaging modalities, and (2) a modality-aware conditioning pathway that accommodates heterogeneity. We comprehensively evaluate RADEO across 46 downstream tasks using 20 public datasets and 3 private datasets for external evaluation. With only 98 million total parameters, RADEO achieves strong and consistent performance across diverse tasks, attaining the best average rank among competing vision-only and vision-language foundation models. These result

---

### [315] AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles

**链接**: https://arxiv.org/abs/2612.30173
**作者**: Wei Wang, Xinchen Yu, Junchen Zhu, Chunze Lin, Qing Luan, Li Yi
**来源**: cs.RO cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, and guiding visitors. The environment continues to change while the robot deliberates, and people may interrupt or revise their requests during execution. The robot must maintain autonomy across successive interactions. We present AstraBrain-Agent, a real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness governed by five explicit invariants. System~1 handles live spoken interaction and safety stops, while System~2 manages the role asynchronously. The runtime comb

---

### [316] Cardio4D: a motion-aware 4D foundation model for cine cardiac MRI

**链接**: https://arxiv.org/abs/2612.31452
**作者**: Abdul Qayyum, Devran Ugurlu, Moona Mazher, and Steven A. Niederer
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Cine cardiac MRI encodes cardiac function as motion, yet CMR foundation models either discard time or vary data, architecture and objective together, leaving the contribution of motion to pretrained representations unclear. We introduce Cardio4D, a 4D vision transformer that tokenises the short-axis stack into space-time tubelets (5 frames x 1 slice x 16 x 16 pixels), alternating spatial attention with 3D rotary position encoding in millimetres and temporal attention with cyclic cardiac-phase encoding in every block. Cardio4D is pretrained using DINO-iBOT self-distillation with KoLeo regularisation on 100,439 UK Biobank cine scans from 95,509 participants. Under a controlled design, we compare joint space-time attention (Cardio4D-S, 28.7M parameters; Cardio4D-B, 114.2M), late temporal fusion (Late-ViT-S), single frames (3D-ViT-S) and training from scratch. On three external datasets (MMCMR, eight centres, 1.5-5.0 T; M&Ms-1, four vendors; ACDC), with paired bootstrap tests and Holm corr

---

### [317] Scaling Embodiments for Robot Manipulation

**链接**: https://arxiv.org/abs/2612.31577
**作者**: Bo Ai, Shresth Grover, Darin Djapri, Etienne Casanova, Marcel Torne, Yixuan Huang 等 (10 人)
**来源**: cs.RO cs.AI cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Robot foundation models underpin the vision of controlling any robot to perform any task, but existing robot datasets cover only a sparse set of embodiments, fundamentally limiting the breadth of cross-embodiment transfer. We introduce a training recipe that enables a single policy to control robots that differ in sensing, kinematics, dynamics, actuation, and control interfaces, seen or unseen during training. The core idea is to leverage simulation to generate demonstrations from many embodiment variations at scale, and to encode each embodiment as a token that conditions the policy, so that it learns control signals as an explicit function of the embodiment. Trained on public robot datasets and 1.4 million demonstrations across 86,000 generated embodiments from simulation, our policy, CORES, transfers zero-shot to embodiments absent from its training data, including two TidyBots with xArm and Kinova arms, respectively, and a static YAM. These results establish large-scale embodiment 

---

### [318] XPFN: Learning Zero-Shot Tabular Prediction and Explanation from Prior-Sampled Response Functions

**链接**: https://arxiv.org/abs/2612.34571
**作者**: Rui Deng, Ziqi Li and Mingshu Wang
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Tabular foundation models (TFMs) make predictions in a single forward pass, but explaining these predictions still relies largely on expensive post-hoc attribution. Extending the prior-data fitted network (PFN) paradigm from prediction to explanation is a promising alternative, as it would let a TFM itself act as a cross-task Shapley estimator. However, the cost and error of generating attribution supervision have kept such models far below the pretraining scale of TFMs. We introduce XPFN, a TFM that produces zero-shot regression predictions together with their Shapley attributions in one forward pass. Our key design is to draw attribution supervision from the prior itself. A structural causal model generates the feature columns and a prior-sampled response function generates the target, so the function that defines each synthetic task can be queried under any feature coalition. This yields exact coalition labels without fitting a surrogate model or re-evaluating the TFM. On 40 real da

---

### [319] Personalization in the Age of Large Models

**链接**: https://arxiv.org/abs/2612.33295
**作者**: Omid Rafieian, Yuyan Wang, Asim Ansari, Eva Ascarza, Ta-Wei (David) Huang, Xiao Liu 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Large language models and other foundation models are fundamentally changing personalization. Consumers can express their preferences and needs in natural language, planners can generate personalized content rather than select from predefined alternatives, and AI agents can act on behalf of consumers and planners. In this paper, we develop a dynamic formulation of personalization that nests the classic problem of personalization and formally incorporates the personal AI agents as intermediaries between the planner and the individual. Building on this formulation, we examine how the key ingredients of personalization have evolved, what opportunities and challenges these developments create, and which fundamental aspects of the problem remain unchanged. Finally, we discuss the implications for firms, consumers, and policymakers and identify promising directions for future research.

---

### [320] Robustness After Specialization: Installing Adversarial Robustness in Speech Foundation Model Descendants

**链接**: https://arxiv.org/abs/2612.32518
**作者**: Aref Mousavi, Raoof Zare Moayedi, Amirparsa Safari, Kiarash Kiani Feriz, Shahab Sherafat, Mohammad Sabokrou 等 (7 人)
**来源**: cs.LG cs.SD eess.AS
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Speech foundation models are often specialized into task-specific descendants before adversarial robustness becomes a deployment requirement. We study post-hoc robustness installation: can robustness learned once at a foundation backbone be installed into an already fine-tuned descendant without downstream labels, the original fine-tuning pipeline, per-descendant adversarial training, or additional inference-time computation? From unlabeled source audio, we learn a task-agnostic backbone update $\Delta_{\mathrm{rob}}$. It reduces adversarial representation drift while explicitly minimizing clean-representation changes. For each descendant, we add the same update at a fixed, untuned scale. We then freeze the patched encoder and realign its linear readout on clean unlabeled audio. We evaluate three backbones on five speech tasks, producing 15 descendants through full encoder fine-tuning. With one shared update per backbone, seven-attack robust accuracy improves by 48.7 percentage points 

---

### [321] SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation

**链接**: https://arxiv.org/abs/2612.35137
**作者**: Pengteng Li, Ruxue Wen, Xijie Wang, Xiqin Zhou, Dong Fan, Bowen Sun 等 (8 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Embodied foundation models are advancing rapidly, yet learning safe physical behavior remains constrained by the scarcity of large-scale real-world robot data that connect risk handling with task execution. We introduce SafeRobo, the first real-world safety dataset for robot manipulation. To establish a consistent basis for SafeRobo, we develop a manipulation safety framework that specifies the physical risks to address and the expected robot responses. SafeRobo comprises 500 hours of real-world manipulation data, organized into 38,148 complete trajectories across four robot platforms, covering bare-hand interference, hand-held-object interference, and non-target obstacle avoidance. These trajectories connect motion adjustment, stopping, and task resumption after clearance, preserving safety responses within complete, general manipulation. We then study how embodied foundation models learn from this safety experience through continued pretraining (CPT) followed by task-specific post-tr

---

### [322] Do XAI Metrics Agree in Digital Pathology? A Cross-Dataset Study of Explainer Evaluation in Clinically Relevant Histology Models

**链接**: https://arxiv.org/abs/2612.32789
**作者**: Aishwarya Budhkar, Trishita Dhara
**来源**: cs.CV cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> With recent advancements in deep learning, medical image analysis has increasingly adopted complex deep learning models whose black-box nature limits their large-scale clinical adoption. Although several explainable artificial intelligence (XAI) methods and evaluation methods have been proposed, it remains unclear whether these widely used metrics provide consistent conclusions across different explainers and model families. In this paper, we present a cross-dataset comparison of four commonly used XAI metrics: faithfulness, robustness, fidelity, and sanity on histology classification models based on convolutional neural network (CNN) and modern foundation backbones. We evaluate Integrated Gradients and Grad-CAM on CNNs and Integrated Gradients, Grad-CAM, Gradient Attention Rollout, and ViTShapley on foundation models across three datasets to quantify agreement across datasets and backbones. Our results show that no explainer consistently performs best across three datasets. Grad-CAM i

---

### [323] A Foundation Model for Time-Harmonic Electromagnetic Behavior

**链接**: https://arxiv.org/abs/2612.31575
**作者**: Christopher M. Bryant, Hao Liu, Nathan Mirman, Tommaso Dreossi, Roberto Riganti, Noah Kessler 等 (8 人)
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> 3D electromagnetic (EM) systems underpin semiconductor packaging, conformal antennas, and consumer devices such as phones and wearables. Full-wave simulations are necessary to model these systems but remain costly across large design and frequency spaces, while existing surrogates typically specialize in a narrow design family and predict either fields or aggregate responses. We introduce the first EM foundation model for complex 3D systems, predicting both electromagnetic fields and scattering parameters for unseen devices. Our contribution is threefold. First, we generate a corpus of approximately 250k simulations spanning 25 template families of 3D printed-circuit-board and package structures. Second, we train a 340M-parameter model that predicts complex-valued electric and magnetic fields at arbitrary locations and S-parameters across frequencies and port pairs. Finally, we introduce EMVal, the first public evaluation suite for EM foundation models covering both data modalities. We

---

### [324] A foundation model for label-efficient analysis of ocular surface images

**链接**: https://arxiv.org/abs/2612.33899
**作者**: Meilu Zhu, Zhiwei Wang, Yuxing Li, Axiu Mao, Pei Mou, Liang Chen 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Ocular surface diseases are diagnosed from heterogeneous images, but labelled data are scarce and most ophthalmic foundation models target the retina. We continued the self-supervised pretraining of DINOv3 on 123,703 ocular surface images from seven imaging domains and compared the resulting model, OSDFM, with 11 other foundation models on 23 tasks. With frozen features, OSDFM ranks first among 12 models in linear probing and frozen segmentation. With 10% of the training labels, fine-tuned OSDFM reaches a mean area under the receiver operating characteristic curve of 0.805 versus 0.726 for DINOv3, and its frozen features retain 91% of their discriminative performance under severe image degradation (DINOv3, 79%). In a reader study with six ophthalmologists, keratitis diagnostic accuracy is 57% with and 46% without model assistance. Here, we show that OSDFM enables label-efficient and robust analysis of ocular surface images, matches the strongest models after full fine-tuning and assist

---

### [325] AwSAM: One-Shot Vocabulary-Free Segmentation of Anything with SAM-3

**链接**: https://arxiv.org/abs/2612.33114
**作者**: Deepank Kumar Singh, Anurag Nihal, Vedhus Hoskere
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Promptable vision foundation models (VFMs) such as SAM-3 can segment targets from text or geometric prompts, but each input creates distinct limitations for domain-specific applications. Text prompts fail for concepts outside the model's learned semantic space, while geometric prompts incorporating points and boxes require specifying the target in every query image. Few-shot semantic segmentation (FSS) addresses this challenge by specifying a novel category at inference from a small set of annotated support examples. Existing FSS methods follow one of two routes: (i) converting support examples into geometric prompts by matching support and query patch features in a frozen VFM, which improves generalization but underperforms on fine-grained targets due to coarse patch features; or (ii) learning an explicit concept representation through meta-learning on base classes, tens of labeled images, or learned text-token conditioning, which improves performance but limits cross-domain generaliz

---

### [326] Double Blindness and Parsimony in Heterogeneous Molecular Ensembles under Scaffold Shift

**链接**: https://arxiv.org/abs/2612.34657
**作者**: Yanting Li, Lei Wang, Wen-Cai Ye, Enyan Dai, Li Liu
**来源**: cs.LG q-bio.QM
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Scientific machine learning routinely combines foundation models, neural networks, and tabular learners, yet ensembling heterogeneous predictors under structured shift remains poorly understood. Drug-discovery ADMET assays exemplify this regime, with discrete Bemis-Murcko scaffold shifts, incompatible scales, and shifting paradigm dominance. We diagnose why standard heuristics fail here and establish two structural principles governing reliability and complexity. First, we uncover double blindness in ensemble uncertainty: disagreement misses errors when diverse models trained on the same library share a bias (agreement blindness), while post-stacking fold variance loses opposing shifts cancelled in the average (fold-cancellation blindness). Applying the Law of Total Variance to existing K-fold models yields an exact, parameter-free, single-query three-way ANOVA identity separating both effects, plus a Delta-Method aleatoric-epistemic boundary predicting when calibrated entropy governs 

---

### [327] When Good Classification Is Not Enough: Evaluating Calibration and Predictive Reliability of Frozen Pathology Foundation-Model Features Under Cohort Shift for ILC vs IDC Classification

**链接**: https://arxiv.org/abs/2612.31431
**作者**: Carmel Prosper Sagbo, Iffanice Houndayi, Mahounan Pericles Adjovi, Moise Busogi
**来源**: cs.CV cs.AI q-bio.TO
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Two common breast cancers, invasive lobular carcinoma (ILC) and invasive ductal carcinoma (IDC), can be distinguished from tissue images. But a model that distinguishes them well is not necessarily one whose confidence can be trusted. We examine how these two qualities behave on new patients, and why evaluating one without the other can give an incomplete picture of a model's performance. We trained classifiers on frozen features from two pathology foundation models (UNI2-h and Virchow2) and an ImageNet-pretrained ResNet-18 using TCGA-BRCA (348 patients), then evaluated them without retraining on an independent CPTAC-BRCA cohort (106 patients). Phikon-v2 was excluded because its pretraining data overlap with both cohorts. Both foundation models retained strong discrimination on CPTAC-BRCA (AUROC 0.88-0.92), but their confidence behaved differently: UNI2-h showed substantial calibration degradation, while Virchow2 remained closer to its development-cohort performance. A prior-odds adjus

---

### [328] Organizational AGI: From Autonomous Agents to Self-Evolving Organizations

**链接**: https://arxiv.org/abs/2612.31967
**作者**: Cheng Yang, Youjin Wang, Kun Liu, Haiyuan Wan, Xiang Liu, Yufei Lu 等 (10 人)
**来源**: cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capability inside standalone foundation models or wires prompted agents into temporary chat pipelines with fixed roles. While effective on short tasks, static pipelines break down over long horizons: context disappears across sessions, unchecked edits to shared files or databases trigger cascading errors, and replacing one agent erases unwritten teamwork habits. Bridging organization-centered multi-agent design with foundation models, this paper formulates Organizational AGI, shifting the target of general intelligence from a single model to a persistent, self-evolving agent organization that adapts its roles, communication structure, shared memory, and collaboration rules under strict safety contr

---

### [329] Reliability-Aware Foundation-Model Supervision for Label-Efficient Robotic Perception

**链接**: https://arxiv.org/abs/2612.32462
**作者**: Mahra Alhosani, Mateusz Ochal
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models are pretrained predominantly on RGB imagery available online, and rarely see the sensing conditions autonomous robots and systems encounter in deployment, such as thermal imaging. We investigate whether off-the-shelf foundation models, such as SAM3, Grounded-SAM2, and YOLO-World, can act as effective automatic annotators for task-specific object detectors, reducing the annotation burden. We use these foundation models as pseudo-label teachers within the Plug-and-Play Active Learning (PPAL) framework, which selects the most informative samples for annotation across a series of active-learning rounds. To determine when their pseudo-labels can be trusted, we introduce an agreement-based reliability mechanism that combines teacher confidence with spatial agreement between the foundation-model teacher and the task-specific student's predictions. The results show that teacher-student agreement helps identify reliable pseudo-labels in RGB images. Although filtering and weigh

---

### [330] Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming

**链接**: https://arxiv.org/abs/2612.35217
**作者**: Tu\u{g}\c{c}e Nur Pek\c{c}etin, Michael F. Xu, Bilge Mutlu
**来源**: cs.RO cs.AI cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop robot, a wheeled assistant, and a mobile manipulator. Testers elicited constraint violations in 70.5% (55/78) of trials, spanning task integrity, authorization, information handling, safety, and spatial boundaries. Robots frequently remained conversationally fluent and responsive while violating constraints, showing that apparent functionality does not guarantee appropriate behavior. We trace how these vulnerabilities compare to those of digital AI agents and how physical embodiment shapes their 

---

### [331] EmbedWarp: Transform the Embedding, Not the Input

**链接**: https://arxiv.org/abs/2612.34268
**作者**: Fatma M\"{u}ge Tekin, Anwai Archit, Constantin Pape
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Vision foundation models have become increasingly effective for segmentation in biomedical imaging. However, their application to volumetric data often requires exploring different spatial orientations on-the-fly to accurately segment structures with complex geometries. Since these models operate on precomputed image embeddings and lack transformation-equivariant features, changing the input orientation requires expensive re-encoding, limiting the efficiency of interactive workflows. We introduce EmbedWarp, a framework for learning spatial transformations directly in the feature space of vision foundation models. EmbedWarp enables the reuse of existing embeddings across orientations and scales without repeated volumetric encoding. Our approach supports transformations in both 2D and 3D and is designed to accommodate different foundation model architectures. We train EmbedWarp for $\mu$SAM2 and nnInteractive across microscopy and medical imaging, covering automatic and promptable segmen

---

### [332] Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective

**链接**: https://arxiv.org/abs/2612.33022
**作者**: Jiayuan Ding, Jieyi Bi, Yining Ma, Zhiguang Cao, Yue-Jiao Gong
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Recent advances toward foundation models for Vehicle Routing Problems (VRPs) predominantly focus on constructive methods, often overlooking the superior optimality of iterative search backed by decades of heuristic wisdom. While Learning-to-Search (L2S) offers a powerful alternative, its extension to multi-task routing is severely impeded by an inability to handle complex, heterogeneous constraints. To overcome this limitation, we propose a constraint-handling framework that systematically enhances the L2S paradigm across three perspectives. First, to restructure the search space, we introduce an adaptive dimensionless near-feasible region to safely guide exploration across an unmasked landscape. Second, to ensure search operator controllability, we introduce a granular remove-and-reinsert operator to prevent cascading constraint violations. Finally, to advance representation, we shift the policy from reactive to foresighted by equipping it with active constraint-impact awareness, util

---

### [333] EQUIP: Towards a Diffusion Foundation Model for PDEs under Partial Observations

**链接**: https://arxiv.org/abs/2612.33358
**作者**: Davide Gallon, Philippe von Wurstemberger
**来源**: cs.LG cs.CE cs.NA math.NA
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Diffusion models can solve partial differential equation (PDE) problems in which only partial observations are available, but they are typically trained for one fixed equation. We introduce EQUIP, a latent diffusion model which is trained on a whole class of PDEs and receives a symbolic representation of the equation as conditioning input. To the best of our knowledge, EQUIP is the first generative model for PDEs whose conditioning input describes the equation itself, thus bringing the approach of equation-conditioned foundation models from operator learning to diffusion models. EQUIP jointly generates PDE solutions and their input functions (e.g., source terms) and imposes the observations and the PDE at sampling time, so that the same model can be applied to forward and inverse problems without retraining. We test a single EQUIP model on six families of linear and nonlinear stationary PDEs with sparse observations. On the forward and inverse problems for these families EQUIP is more 

---

### [334] What Does the Latent Space of a Weight-Space Foundation Model Support?

**链接**: https://arxiv.org/abs/2612.32780
**作者**: Quan Mai
**来源**: cs.LG cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Weight-space foundation models encode trained networks into a learned latent space in which, their authors suggest, models can be compared, refined, optimized and perhaps sampled. We study Theta, which its authors describe as the first foundation model of neural networks: a transformer variational autoencoder over weights, pretrained on 50,000 Hugging Face models. We ask whether operations in its latent space, including merging and auditing, which its authors do not claim, are easier than on weights, using the released 200M, 1B and 3B checkpoints on held-out vision models and a small GPT-2-style model. Theta reconstructs held-out networks, improves with scale, interpolates nearly losslessly within a close lineage, and, as a positive control confirms, trains a CNN from its latents in 2.8x fewer steps than Adam on weights at its published rate (Theta-200M; 1.9-2.2x at 1B and 3B). Beyond that, its latent space follows weight geometry. (i)It does not canonicalize permutations: a model's fi

---

### [335] Complementing morphometric learning with a frozen MRI foundation model for brain age estimation

**链接**: https://arxiv.org/abs/2612.32929
**作者**: Abd Ur Rehman, Muhammad Umar Farooq, Azka Rehman, Junaid Qadir, Auriel Willette, Jaber Abu Qahouq 等 (10 人)
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Brain age estimated from structural magnetic resonance imaging (sMRI) is a candidate biomarker of brain health in ageing and neurodegenerative disease. Morphometric models are anatomically interpretable, but their reliance on predefined regions limits their attainable accuracy, which has motivated more advanced deep learning approaches. Foundation models (FMs) represent the latest of these advances, yet how to utilize them effectively for brain age estimation remains largely unexplored. We propose a hybrid framework that averages the predictions of a multi-layer perceptron (MLP) trained on morphometric measurements and a ridge regression model fitted to embeddings from a frozen FM pretrained on sMRI (3D-Neuro-SimCLR). On held-out healthy participants of the multi-site OpenBHB dataset, the proposed framework achieved a mean absolute error of 2.816 years, significantly outperforming both the morphometric-only (3.054 years) and best single-FM (3.382 years) pipelines. In comparisons with f

---

### [336] SPORE: Semantic-Aware Global Post-Training for Reusable Single-Cell Representations

**链接**: https://arxiv.org/abs/2612.34783
**作者**: Zhentao He, Yanzhe Lv, Lihua Zhang, Shanfeng Zhu
**来源**: cs.LG
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Pretrained single-cell foundation models encode broad biological variation, yet their representations are not explicitly organized to make cell identity, biological context, and gene semantics accessible for downstream use. We introduce SPORE, a semantic-aware global post-training framework that adapts a pretrained single-cell foundation model once with heterogeneous biological supervision and yields a reusable checkpoint for deployment across studies and tasks. SPORE couples gene-semantic embedding alignment, ontology-aware cell supervision, and structured biological-context alignment to expose complementary biological semantics across scales. We evaluate the resulting checkpoint without target-specific backbone fine-tuning across complementary tests of downstream transfer, representation structure, and direct semantic inference. Across controlled evaluations, SPORE improves downstream transfer, makes biological information more accessible in frozen representations, and supports direc

---

### [337] PathoPrime: Priming a compact encoder with pathology features for semi-supervised colorectal gland instance segmentation

**链接**: https://arxiv.org/abs/2612.32765
**作者**: Zahid Ullah, Saeed Ahmad, Jihie Kim
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Gland instance segmentation in haematoxylin and eosin (H\&E) histology makes the architecture of colorectal adenocarcinoma measurable, but annotating every gland is slow, and semi-supervised segmenters still initialise their encoders with natural-image (ImageNet) weights. Pathology foundation models offer richer tissue representations, but using them as backbones or as training-time teachers adds a large network at inference or at every training step. We propose \Method{}, a label-free method that transfers the knowledge of a frozen pathology foundation model into the encoder of a compact semi-supervised segmenter once, before segmentation training. A ResNet34 encoder learns to predict frozen Phikon-v2 features of unlabelled tissue crops from block-masked views at its two deepest stages. The primed encoder initialises an unchanged semi-supervised learner, so the deployed context-encoder network (CE-Net) keeps its original size and inference cost. On the public GlaS and CRAG datasets, p

---

### [338] Where Thought Meets the World: Anatomy of Embodied Agent Harnesses

**链接**: https://arxiv.org/abs/2612.33998
**作者**: Runyang Xia, Ziyi Zhang, Zihan Zhang, Linan Yue, Huirui Xu, Can Xie 等 (10 人)
**来源**: cs.RO cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness. Unlike purely digital agent harnesses in discrete, largely reversible software environments, embodied harnesses mediate interaction with the physical world under continuous dynamics, partial observability, embodiment heterogeneity, and irreversible risks. Yet the runtime mechanisms that support embodied agents remain fragmented across robotic pipelines and implementation appendices, without a unified architectural perspective. This work establishes the embodied agent harness as a first-class architectural research object and develops a closed-loop analytical framework linking deliberative reasoning with low-level control. Building on this framework, we decom

---

### [339] Neuroforecasting Advertising Liking with Predicted Brain Responses

**链接**: https://arxiv.org/abs/2612.34332
**作者**: Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam
**来源**: q-bio.NC cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we forecast within-year audience liking for entire held-out years. Predicted cortical features improved on two controls known before airing, ad length and product category, in all 11 held-out years (Spearman rho .506 to .589) and placed 74% of ads in the correct half of their year, with no scanning. Because the encoder computes its prediction from frozen text, audio and video features, it cannot contain stimulus information absent from those inputs. We therefore passed the same backbone features thr

---

### [340] Directed open-endedness: a framework for inhabitable stories

**链接**: https://arxiv.org/abs/2612.31511
**作者**: Borja G. Leon and Johnny Venables
**来源**: cs.AI cs.HC
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> What would it take to live inside a story, free to be someone else, somewhere else, as if it were real? Every established storytelling medium rests on an understood contract with its audience, but none offers terms such as these. Authored media deliver narrative significance, yet audiences participate only as witnesses, with limited agency if any. Open-ended worlds grant real freedom, but their novelty emerges indifferently, and the experience of any particular inhabitant is likely to be mundane. Foundation models are bringing capabilities that, for the first time, lead towards experiences whose contract joins narrative significance with the participant's freedom. We call them inhabitable stories. This emerging medium can be captured by a formal framework we describe as directed open-endedness (DOE), in which a director continuously steers interesting events into a participant's experience in pursuit of a creator's direction, while keeping its steering indistinguishable from the world'

---

### [341] FLaME: Grounding Large Language Models for Embodied Reasoning of Spatial Processes

**链接**: https://arxiv.org/abs/2612.31692
**作者**: Sai Krishna Ghanta and Ramvyas Parasuraman
**来源**: cs.RO cs.AI cs.LG cs.NI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> AI foundation models have significantly improved spatial reasoning over qualitative and quantitative relationships among physical objects, but many applications in robotics and sensing require reasoning about continuous spatial processes, such as temperature, gas, and radio propagation. These processes vary across space, are only partially observed through sparse measurements, and are shaped by physical structure and objects. To address this problem, we propose FLaME, which constructs a hierarchical spatial memory by combining scene context with spatial beliefs. By coupling this memory with large language models (LLMs), FLaME guides embodied decision-making and answers queries about partially observed spatial processes. To reason beyond current observations, FLaME couples this memory with a counterfactual model that predicts how the field changes under structured interventions. We also introduce FLaME-Sim, a simulator that generates diverse scenarios with ground-truth spatial fields an

---

### [342] BridgeJEV: Decoupling Causal Bias and Bridging Pathology Vision for Unified Histopathology Classification

**链接**: https://arxiv.org/abs/2612.34670
**作者**: Yonghuang Wu, Dongqing Xie
**来源**: cs.CV
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Unifying organ-specific histopathology classifiers inside one vision--language model (VLM) faces two coupled problems. General medical vision encoders miss fine cellular morphology captured by pathology foundation models, while causal attention over serialized options ties predictions to display order. We propose BridgeJEV, a single-pass Jev classifier that scores arbitrary text options without fixed heads. BridgeJEV injects frozen Virchow2 features into MedGemma-4B via a zero-initialized residual branch (PathoBridge), isolates candidate spans under shared positional origins, and scores them with an equivariant set head. Across six benchmarks spanning four organs and 37 classes, one BridgeJEV model achieves 67.93% Mean Balanced Accuracy. It matches six fine-tuned Virchow2 specialists and surpasses unified autoregressive VLMs by 3.9--5.3 pp under matched training. Adding pathology vision under causal attention alone amplifies order bias, whereas pairing bridging with candidate isolation

---

### [343] CLAMP predicts knockdown responses across cell types from gene attributes and prior measurements

**链接**: https://arxiv.org/abs/2612.32901
**作者**: Cheng Zuo, Shuming Wang, Xiaojun Qian, Bizu Feng, Yifeng Jiao, Zuyun Liu 等 (10 人)
**来源**: q-bio.GN cs.AI
**匹配关键词**: Foundation Models
**相关性评分**: 1.0
**数据来源**: arXiv CS Mailing

**摘要**:

> Predicting cellular responses to genetic perturbations across unseen genes and cell types remains a central challenge in building virtual cells. Here we introduce CLAMP, a multimodal framework integrating molecular priors with recipient basal transcriptomes to enable zero-shot prediction of knockdown responses and progressive calibration as experimental measurements accumulate. We show that resting co-expression is insufficient to resolve intervention direction, whereas learning across held-out gene families nearly doubled zero-shot recovery of sparse responses over linear models while covering poorly annotated targets. Across 3,627 matched target-cell pairs, three cross-cell measurements closed 69% of the precision gap between sequence-only and full inputs, allowing sequence-only predictions to surpass unreferenced eight-source priors. Direct predictions further isolated target-specific signals missed by foundation models and improved combined precision. Across 39,697 candidates from 

---
