## Section 1: Top 5 Papers

1. **Replay Boosting: Learning to Update Forecasts under Shared Shocks**  
   **Authors:** Zhiyan Wang, Xinyi Xu  
   **Venue/source:** arXiv cs.LG/stat.ML  
   **Publication/release date:** submitted December 31, 2026; announced January 1, 2027  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.49791))  
   This is the most directly relevant new tabular-foundation-model item. The paper studies sequential forecast updating when some outcomes arrive earlier than others, formalizing how much “early report” history is worth under aligned Gaussian shocks. The proposed replay boosting pipeline starts with a covariance filter, learns errors by masking historical outcomes, then combines this correction with TabICLv2 or TabPFN-3.5 residual predictions as periods close. On held-out panels across eight fields, it reports 3.6–4.4% pooled normalized squared-error reductions over the paired foundation-model baselines.  
   **Why you should care:** It treats tabular FMs as components inside a statistically structured online update procedure, rather than as standalone predictors.

2. **Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning**  
   **Authors:** Oliver Zahn  
   **Venue/source:** arXiv cs.CV/cs.AI/cs.LG  
   **Publication/release date:** submitted December 31, 2026; announced January 1, 2027  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.51130))  
   Sapience argues that long-context reasoning and continual learning need a persistent, versioned external store rather than ever-larger transformer windows. A replaceable transformer reader is paired with a structured memory layer that extracts typed facts at ingest, tracks replacements, selects current facts at query time, and supplies replay material for weight updates. Reported results include 3-hop accuracy improving from 34.4% with a ~959K-token raw window to 66.7% with ~700 selected tokens, and large reductions in forgetting under LoRA replay. The most interesting part is the current-fact semantics: stale facts are explicitly superseded rather than left to retrieval relevance.  
   **Why you should care:** It is a concrete architecture for agent memory/provenance that aligns with current database-agent work on records, versioning, and semantic state.

3. **Modeling Longitudinal Patient States with an EHR World Model**  
   **Authors:** Zikun Wan, Pengcheng Qiu, Jiaen You, Hanyong Sun, Yanfeng Wang, Ya Zhang, Weidi Xie, Taihua Yang, Chaoyi Wu  
   **Venue/source:** arXiv cs.LG/cs.AI/cs.CL  
   **Publication/release date:** submitted December 31, 2026; announced January 1, 2027  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.51114))  
   EHR-State is a >1B-parameter longitudinal EHR world model trained with a semantics-aware event tokenizer and causal Transformer over irregular clinical interventions and observations. It uses self-supervised trajectory modeling followed by multitask predictive learning, then evaluates representations via linear probes on 150 clinical tasks across five data sources. The headline claims are strong: best AUROC on 110 tasks, near-best on 141 tasks, and external generalization across EHRSHOT, pediatric liver transplant markers, and oncology adverse-event prediction. The natural question is how much is genuine patient-state representation versus dataset and task curation scale.  
   **Why you should care:** It is a high-stakes structured-sequential foundation-model case study where representation learning, causal temporal structure, and benchmark leakage all matter.

4. **Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading**  
   **Authors:** Ziyang Xu, Haitian Zhong, Hao Zhou, Hao Qin, Chenhan Jin, Shengze Xu, Tieyong Zeng  
   **Venue/source:** arXiv cs.LG/cs.AI  
   **Publication/release date:** submitted December 31, 2026; announced January 1, 2027  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.51113?utm_source=openai))  
   This paper targets a subtle failure mode in reinforcement learning with verifiable rewards: a scalar outcome reward gets smeared across tokens, reinforcing prompt-coupled shortcuts and harming neutral reasoning scaffolding. The authors prove a sign-symmetry condition for conditional advantage neutrality, then instantiate it as Premise-Lift RLVR: a frozen-reference pass on an unlabeled premise edit supplies token-level perturbation credit without chain-of-thought grading, extra rollouts, or new weights. Across 44 runs on 4B–8B models, the method reports replicated Qwen3-8B gains over Dr.GRPO and smaller gains on other models.  
   **Why you should care:** It is a clean objective-function paper for reasoning RL that avoids direct CoT supervision while still localizing credit.

5. **The Sample Complexity of Private PAC Learning**  
   **Authors:** Prathamesh Dharangutte, Amartya Sanyal  
   **Venue/source:** arXiv cs.LG  
   **Publication/release date:** submitted December 31, 2026; announced January 1, 2027  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.50950))  
   A compact but potentially important learning-theory paper. It introduces **stable radius**, a combinatorial measure claimed to exactly characterize the sample complexity of approximate differentially private PAC learning, resolving an open quantitative question left after earlier characterizations of learnability via finite Littlestone dimension. The abstract is terse, so the proof machinery will need reading before taking the claim at face value. Still, if correct, it gives the field a sharper analogue of VC/Littlestone-style measures for private learning.  
   **Why you should care:** It may become a reference point for understanding when privacy imposes real statistical cost beyond ordinary learnability.

## Section 2: Venue Watch

- **arXiv cs.LG January 1, 2027 new-submission stream.** The New Year’s Day stream is large: 150 new cs.LG papers, 111 cross-lists, and 154 replacements. Relevant clusters include tabular/time-series forecast updating, persistent memory architectures, EHR world models, reward-credit assignment for RLVR, flow-model reward fine-tuning, private PAC theory, multi-agent knowledge-collapse models, and MoE serving. For Adam’s interests, the notable signal is that “structured data + agent memory + statistical guarantees” remains a dominant axis rather than a niche. ([arxane.org](https://arxane.org/cs.LG))

- **AAAI-27 workshop program.** AAAI-27 will run February 16–23, 2027 in Montréal; its workshop program is February 22–23 and includes 47 workshops. Particularly relevant workshops include MATH4AI, NeusymBridge, FinFM, Trustworthy Evolution of AI Agents, Health Intelligence with agentic biomedical workflows, AI4Research, Causal and Longitudinal Human Effects, Agentic Software Engineering, Medical World Models, AI for Time Series, and WMAC on measuring collective intelligence in agentic systems. This looks like an unusually strong adjacent venue for agentic data systems, medical world models, causal evaluation, and time-series infrastructure. ([aaai.org](https://aaai.org/conference/aaai/aaai-27/workshop-program/))

- **TMLR current accepted-paper page.** No January 2027 batch is visible yet; the top of the page remains a December 2026 tail with late items on personalized decision-making, vertical federated learning, hierarchical latent structures, anytime ensemble sampling, PFN-style time-series classification, global SHAP theory, RoPE-aligned quantization, and decision-aware benchmarking. Since much of this December stream was already covered, treat today’s TMLR check mainly as a no-new-January signal rather than a fresh release. ([jmlr.org](https://jmlr.org/tmlr/papers/))

## Section 3: Emerging Trends

- **Tabular FMs are moving from static prediction to online update systems.** Replay Boosting is a good example: TabPFN/TabICL predictions become one term inside a forecast-revision rule with covariance filters, masked-history replay, and shrinkage after periods close. ([arxiv.org](https://arxiv.org/abs/2612.49791))

- **Agent memory is converging toward database semantics.** Sapience’s versioned, current-fact store mirrors the recent database literature on agent records, provenance, branching, and semantic materialized views. The emphasis is no longer “retrieve more context” but “maintain a correct, queryable state.” ([arxiv.org](https://arxiv.org/abs/2612.51130))

- **Structured clinical and scientific world models are scaling.** EHR-State suggests that longitudinal event-tokenized patient models are becoming a serious foundation-model class, but evaluation needs to distinguish transferable state representations from benchmark/measurement artifacts. ([arxiv.org](https://arxiv.org/abs/2612.51114))

- **Reward-learning papers are becoming more statistical.** Sign-symmetric perturbation credit and flow-model centering both focus on invariance/neutrality properties of updates rather than just benchmark reward gains. ([arxiv.org](https://arxiv.org/abs/2612.51113?utm_source=openai))

- **Privacy theory remains active and unresolved at the foundations.** Stable radius is a reminder that “private learnability” is still not just DP accounting; the combinatorics of the hypothesis class can dominate sample complexity. ([arxiv.org](https://arxiv.org/abs/2612.50950))

## Section 4: Worth Watching

- **A Tale of Two Centers: Understanding and Improving Reward Fine-Tuning of Flow Models** — Jaemoo Choi, Wei Guo, Molei Tao, Arash Vahdat, Julius Berner, Yongxin Chen. FlowSFC and FlowSEC formalize offset invariance and pointwise reward ascent for reward fine-tuning under CFG, off-policy rollouts, and few-step samplers. Worth tracking for generative-model post-training theory. ([arxiv.org](https://arxiv.org/abs/2612.49175?utm_source=openai))

- **A Statistical Framework for Systemic Knowledge Collapse in Human and AI Collectives** — Hung-Nghiep Tran. Formalizes persistent false-majority dynamics and verification-allocation costs in human/AI collectives; adjacent to agent-memory, evaluation, and misinformation propagation. ([arxiv.org](https://arxiv.org/abs/2612.51111?utm_source=openai))

- **Non-Identifiability of Volatility and Stochasticity: Implications for Exploration and Its Interpretation** — Yueyang Liu. Shows that the same restless-bandit reward process can admit multiple latent volatility/noise decompositions, altering Thompson sampling or UCB behavior while preserving reward predictions. ([borowiecki.dev](https://borowiecki.dev/abs/2612.50958?utm_source=openai))

- **Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory** — Oliver Zahn / Sapience Labs. Closely related to Sapience, but focused on the conditions under which versioned fact stores help retain, update, and apply changed knowledge. ([arxiv.cnoctave.top](https://arxiv.cnoctave.top/pdf/2612.51103?utm_source=openai#page=1))

## Section 5: Discord Highlights

**Jan 1 brief — Top 5 papers**

1. **Replay Boosting** — Tabular FMs inside statistically structured online forecast updating.  
2. **Sapience** — Persistent versioned memory beats million-token raw context for selected long-context tasks.  
3. **EHR-State** — >1B-parameter longitudinal EHR world model for transferable patient-state representations.  
4. **Sign-Symmetric Perturbation Credit for RLVR** — Judge-free perturbation credit assignment for verifiable-reward reasoning RL.  
5. **The Sample Complexity of Private PAC Learning** — Stable radius may exactly characterize approximate-DP PAC sample complexity.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2027-01-01","type":"paper","title":"Replay Boosting: Learning to Update Forecasts under Shared Shocks","authors_or_org":"Zhiyan Wang, Xinyi Xu","url":"https://arxiv.org/abs/2612.49791","memory":"Top 5 paper. Covered Jan 1 2027 brief: tabular foundation models used inside online forecast updating with covariance filters, replay trees, masked-history learning, and TabICLv2/TabPFN-3.5 residual predictions. Suppress arXiv/code/venue/social reposts unless replay-boosting framework or empirical panels materially expand."}
{"date_delivered":"2027-01-01","type":"paper","title":"Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning","authors_or_org":"Oliver Zahn","url":"https://arxiv.org/abs/2612.51130","memory":"Top 5 paper. Covered hybrid transformer plus persistent versioned store for long-context selection, current-fact retrieval, and replay-based adaptation; noted million-token selection and forgetting results. Suppress arXiv/Zenodo/project/social reposts unless architecture, evidence, or released artifact materially changes."}
{"date_delivered":"2027-01-01","type":"paper","title":"Modeling Longitudinal Patient States with an EHR World Model","authors_or_org":"Zikun Wan, Pengcheng Qiu, Jiaen You, Hanyong Sun, Yanfeng Wang, Ya Zhang, Weidi Xie, Taihua Yang, Chaoyi Wu","url":"https://arxiv.org/abs/2612.51114","memory":"Top 5 paper. Covered EHR-State, a >1B-parameter longitudinal EHR world model with semantics-aware event tokenizer, causal Transformer, self-supervised trajectory modeling, and 150-task clinical linear-probe evaluation. Suppress reposts unless model, data, or evaluation materially changes."}
{"date_delivered":"2027-01-01","type":"paper","title":"Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading","authors_or_org":"Ziyang Xu, Haitian Zhong, Hao Zhou, Hao Qin, Chenhan Jin, Shengze Xu, Tieyong Zeng","url":"https://arxiv.org/abs/2612.51113","memory":"Top 5 paper. Covered sign-symmetric frozen-reference premise-perturbation credit for RLVR, Zero-Reward-Free-Bias theorem, Premise-Lift, and judge-free credit assignment without CoT grading. Suppress arXiv/code/venue/social reposts unless objective or evidence materially changes."}
{"date_delivered":"2027-01-01","type":"paper","title":"The Sample Complexity of Private PAC Learning","authors_or_org":"Prathamesh Dharangutte, Amartya Sanyal","url":"https://arxiv.org/abs/2612.50950","memory":"Top 5 paper. Covered stable radius as claimed exact characterization of approximate differentially private PAC learning sample complexity, resolving Nissim et al.-style open quantitative question. Suppress future arXiv/venue versions unless proof, bounds, or scope materially change."}
{"date_delivered":"2027-01-01","type":"proceedings","title":"arXiv cs.LG January 1 2027 new-submission stream","authors_or_org":"arXiv cs.LG / arXane","url":"https://arxane.org/cs.LG","memory":"Venue Watch. Covered Jan 1 2027 stream with 150 new cs.LG papers, 111 cross-lists, and 154 replacements; highlighted clusters in tabular/time-series updating, persistent memory, EHR world models, RLVR credit, flow fine-tuning, private PAC theory, and collective knowledge collapse. Suppress repeat broad stream summary."}
{"date_delivered":"2027-01-01","type":"announcement","title":"AAAI-27 Workshop Program","authors_or_org":"AAAI","url":"https://aaai.org/conference/aaai/aaai-27/workshop-program/","memory":"Venue Watch. Covered official AAAI-27 workshop program with 47 workshops on Feb 22-23 2027, including agentic AI, medical world models, time series, AI4Research, causal/longitudinal effects, FinFM, and agentic software engineering. Suppress repeat broad workshop-list summary unless accepted papers/artifacts/awards appear."}
{"date_delivered":"2027-01-01","type":"proceedings","title":"TMLR accepted-papers page status as of January 1 2027","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Checked TMLR accepted-papers page and noted no clear January 2027 batch; page remains a December 2026 tail already mostly covered. Suppress repeat no-new-January status unless January papers or materially new additions appear."}
{"date_delivered":"2027-01-01","type":"paper","title":"A Tale of Two Centers: Understanding and Improving Reward Fine-Tuning of Flow Models","authors_or_org":"Jaemoo Choi, Wei Guo, Molei Tao, Arash Vahdat, Julius Berner, Yongxin Chen","url":"https://arxiv.org/abs/2612.49175","memory":"Worth Watching. Covered FlowSFC and FlowSEC for reward fine-tuning of diffusion/flow/few-step models under CFG and off-policy rollouts, with offset invariance and pointwise reward ascent. Suppress future arXiv/project/code/venue mentions unless method or evidence materially changes."}
{"date_delivered":"2027-01-01","type":"paper","title":"A Statistical Framework for Systemic Knowledge Collapse in Human and AI Collectives","authors_or_org":"Hung-Nghiep Tran","url":"https://arxiv.org/abs/2612.51111","memory":"Worth Watching. Covered statistical framework for persistent false-majority knowledge collapse in human/AI collectives, error placement, and verification allocation. Suppress arXiv/social/venue reposts unless framework or empirical applications materially expand."}
{"date_delivered":"2027-01-01","type":"paper","title":"Non-Identifiability of Volatility and Stochasticity: Implications for Exploration and Its Interpretation","authors_or_org":"Yueyang Liu","url":"https://arxiv.org/abs/2612.50958","memory":"Worth Watching. Covered restless-bandit non-identifiability showing same reward process can have multiple volatility/noise decompositions that change Thompson sampling or UCB behavior. Suppress future arXiv/venue reposts unless theory materially changes."}
{"date_delivered":"2027-01-01","type":"paper","title":"Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory","authors_or_org":"Oliver Zahn / Sapience Labs","url":"https://arxiv.org/abs/2612.51103","memory":"Worth Watching. Covered as related Sapience Labs artifact on versioned fact stores, replay, corrections, changed facts, and shared memory for continual learning. Suppress reposts unless substantially expanded beyond Sapience/current-memory framework."}
```