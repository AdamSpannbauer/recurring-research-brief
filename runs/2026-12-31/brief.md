## Section 1: Top 5 Papers

1. **DrTab: Adapting Tabular Foundation Models for General, Industrial, and Scientific Applications via Diagnosis, Revision, and Re-reading**  
   **Authors:** Boxiao Wang et al.  
   **Venue/source:** arXiv technical report  
   **Release date:** December 31, 2026  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** DrTab is the strongest fresh item for Adam’s interests because it attacks the practical failure mode of tabular foundation models: deciding when task-time adaptation helps rather than hurts. The method keeps the backbone frozen, evaluates candidate low-rank updates through “blinded diagnosis,” chooses a stopping point with an evidence score, and then “re-reads” the full table through a consensus of selected adapters. The paper reports gains across 94 general benchmarks, five TFM backbones, all four TabArena-v0.1 leaderboards, and 39 industrial/scientific tasks.  
   **Why you should care:** It turns TFM fine-tuning from an ad hoc gamble into an evidence-gated adaptation protocol.

2. **Bayesian Optimization for Full Scaling Analysis of Foundation Models**  
   **Authors:** Nastaran Alipour, Donat Sinani, Johannes Hog, Steven Adriaensen, Jenia Jitsev, Frank Hutter, Danny Stoll  
   **Venue/source:** arXiv  
   **Release date:** December 31, 2026  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** This paper broadens scaling-law work from “loss versus compute” to full scaling analysis: jointly extrapolating model size, data size, and hyperparameters to target-scale runs. ScAn-BO combines a probabilistic model over scale and hyperparameters, priors over how optima shift with compute, and an acquisition rule that chooses small-scale runs most informative for target-scale performance. The particularly relevant artifact is **ScAn-Bench-TFM**, described as a surrogate benchmark for tabular foundation model scaling; the paper reports state-of-the-art results across language, vision-language, and TFM families.  
   **Why you should care:** It supplies machinery for studying whether the current tabular-FM arms race is actually scaling predictably.

3. **SQLAct: SQL as the Action Space for Web Agents**  
   **Authors:** Renjie Liu, Jinkun Lin, Ding Ding, Zhuohan Gu, Jinyang Li, Michael Cafarella, Samuel Madden  
   **Venue/source:** arXiv cross-list, cs.AI/cs.DB  
   **Release date:** December 31, 2026  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.DB/new))  
   **Summary:** SQLAct reframes web agents around the observation that many websites are backed by structured state. A builder agent constructs virtual web tables and a table specification binding SQL operations to live site actions; at runtime the agent emits SQL, and a web SQL engine performs predicate pushdown, order pushdown, and incremental replay. Across 1,344 tasks in WebArena and WebChoreArena, the paper reports a new cost/latency/success frontier: higher success for each tested model, 2.5–3× faster execution, and as little as one-fifth of the cost versus baselines.  
   **Why you should care:** It is a clean database-systems answer to brittle tool-use agents: make the action space relational.

4. **Graph Neural Diffusion as the Prior for In-Context Node Classification**  
   **Authors:** Jeongwhan Choi, Woosung Kang, Sehun Lim, Noseong Park  
   **Venue/source:** arXiv; accepted at ICLR 2027  
   **Release date:** December 31, 2026  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** This paper extends prior-fitted networks into graph learning with a better synthetic prior. Existing PFN-style node classifiers often use priors that make node features independent of graph structure or only neighbor-aggregated. GadrPFN instead generates synthetic node-classification tasks by evolving node states under graph neural diffusion—advection, diffusion, and reaction terms on random graphs—before reading features from the resulting state. It trains in about five hours on a single GPU and reports best mean accuracy and rank across 28 homophilous and heterophilous graph benchmarks.  
   **Why you should care:** It is a concrete example of replacing generic tabular priors with domain-structured synthetic priors.

5. **Rotary Transformers Recognize No New Regular Languages**  
   **Authors:** Xiaoyu Li, Zhizhou Sha, Suozhi Huang, Xu Yang, Zhongzhu Zhou  
   **Venue/source:** arXiv  
   **Release date:** December 31, 2026  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** This is a sharp theory paper on positional encodings and finite precision. It proves that rotary position embeddings do not expand the class of regular languages recognized by fixed-precision causal Transformers for algebraic frequency schedules, including the standard RoPE schedule. Under one accumulation rule the class remains R-trivial; under left-to-right rounded sums it becomes star-free, but still cannot decide even length. The paper contrasts this collapse with logarithmic-precision results yielding TC⁰ power.  
   **Why you should care:** It clarifies which “positional reasoning” failures are architectural and precision-theoretic, not just training-data failures.

## Section 2: Venue Watch

- **arXiv December 31 stream.** The last 2026 posting was unusually dense: 121 new cs.LG submissions out of 369 total listings, 12 new stat.ML submissions out of 61, and two new cs.DB submissions plus cross-lists. The strongest clusters were tabular/graph PFNs, TFM scaling and adaptation, formal Transformer/RoPE theory, agent memory/security, LLM post-training, semantic web/database agents, and data-management support for exploratory analysis. This is worth suppressing as a bounded daily stream snapshot. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **TMLR December 2026 late stream.** The accepted-paper page now shows additional December items beyond the previously covered Dec. 30 snapshot: recursive co-optimization of information selection and reasoning for personalized decision-making, vertical federated second-order learning, hierarchical latent structures, anytime ensemble sampling in nonlinear contextual bandits, global-SHAP explanation theory, decision-aware benchmarking, uncertainty distillation, prospective-memory benchmarking, and more. The overall late-December TMLR shape is “evaluation/control/inference under operational constraints,” with a side current in tabular/spreadsheet/time-series representation. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **JMLR Volume 27 added paper 291.** The new visible tail item is **“Learning Probabilistic Filters with Strictly Proper Scoring Rules”** by Eviatar Bach, Ricardo Baptista, Jochen Bröcker, Bohan Chen, and Andrew Stuart. It introduces a proper-scoring ensemble filter trained from synthetic trajectories, using a permutation-equivariant transformer analysis step and energy-score training for probabilistic filtering distributions. This is relevant to Bayesian filtering, learned data assimilation, and simulation-trained uncertainty estimators. ([jmlr.org](https://www.jmlr.org/papers/v27/))

- **cs.DB December 31 batch.** Besides SQLAct, the database stream included **Independent Overlap-Aware Sampling on Interval Data**, a SIGMOD 2027 full version giving output-size-independent interval-overlap sampling indexes, and **From Next Steps to Destinations**, which argues EDA assistants should infer where an analyst is heading rather than merely predict the next action. Both point to a broader shift from passive query engines to anticipatory, trajectory-aware data systems. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

## Section 3: Emerging Trends

- **Tabular foundation models are moving from model release to operating discipline.** Recent papers are now about adaptation, context selection, uncertainty, supervision targets, folding, scaling laws, and deployment, not just benchmark wins.

- **Synthetic priors are becoming domain-specific.** Graph neural diffusion, interventional tabular priors, PDE/operator priors, and causal/time-series priors are replacing generic synthetic-task recipes.

- **Semantic query processing is converging with agent systems.** SQLAct, semantic views, tag models, semantic filters, and contract-guided data agents all point toward relational systems as the control plane for agents.

- **Evaluation is increasingly statistical.** Fixed-run pass@k, conformal drift, audit budgets, calibration shift, and benchmark difficulty are becoming first-class objects rather than afterthought metrics.

- **Long-context efficiency is splitting into two lines:** sparse/paged attention systems and recurrence/looped/weight-reuse architectures, each with new theory about what information survives.

## Section 4: Worth Watching

- **Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information.** Uses privileged answer/execution feedback to train models to find self-teachable rollouts, with large reported gains on reasoning, coding, molecule generation, and agentic search. Worth tracking if the results survive harder contamination and baseline checks. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Multi-Hop Memory Propagation Attacks in Multi-Agent Systems.** Introduces MemProp, a single-shot cross-agent memory attack with dormant trigger activation across collaboration topologies and safety monitors. This is directly relevant to persistent memory designs for agentic data systems. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Learning Constrained Transport Maps for Generative Models.** A training-free correction layer for pretrained generative models under new constraints, with chance constraints, hard constraints on designated inputs, entropy regularization, and robotic-planning examples. ([arxiv.org](https://arxiv.org/list/stat.ML/new))

- **SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models.** A DP synthetic-tabular pipeline using small language models and schema awareness; useful to watch as an alternative to large black-box tabular generators. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **From Next Steps to Destinations.** A compact EDA benchmark/research agenda for predicting the analyst’s destination from an exploration trajectory, not just the next chart or query. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

## Section 5: Discord Highlights

**Dec. 31, 2026 — Research brief highlights**

Top papers:
1. **DrTab** — evidence-gated adaptation for tabular foundation models.
2. **Bayesian Optimization for Full Scaling Analysis of Foundation Models** — ScAn-BO plus ScAn-Bench-TFM for target-scale hyperparameter extrapolation.
3. **SQLAct** — SQL as the action space for web agents.
4. **Graph Neural Diffusion as the Prior for In-Context Node Classification** — graph-diffusion synthetic priors for PFN-style node classification.
5. **Rotary Transformers Recognize No New Regular Languages** — finite-precision theory showing RoPE adds no regular-language power.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-31","type":"paper","title":"DrTab: Adapting Tabular Foundation Models for General, Industrial, and Scientific Applications via Diagnosis, Revision, and Re-reading","authors_or_org":"Boxiao Wang et al.","url":"https://arxiv.org/abs/2612.47794","memory":"Top 5 paper. Covered Dec 31 2026 arXiv technical report on evidence-gated task-time adaptation for tabular foundation models with blinded diagnosis, evidence-paced revision, low-rank adapters, and consensus re-reading across 94 benchmarks, five TFM backbones, TabArena-v0.1 leaderboards, and 39 domain tasks. Suppress arXiv/code/venue/social reposts unless method, backbone support, or evaluation materially changes."}
{"date_delivered":"2026-12-31","type":"paper","title":"Bayesian Optimization for Full Scaling Analysis of Foundation Models","authors_or_org":"Nastaran Alipour, Donat Sinani, Johannes Hog, Steven Adriaensen, Jenia Jitsev, Frank Hutter, Danny Stoll","url":"https://arxiv.org/abs/2612.47552","memory":"Top 5 paper. Covered ScAn-BO for full scaling analysis of foundation models, including joint BO over scale and hyperparameters and ScAn-Bench-TFM surrogate benchmark for tabular foundation model scaling. Suppress future arXiv/code/venue reposts unless scaling benchmark or algorithm materially changes."}
{"date_delivered":"2026-12-31","type":"paper","title":"SQLAct: SQL as the Action Space for Web Agents","authors_or_org":"Renjie Liu, Jinkun Lin, Ding Ding, Zhuohan Gu, Jinyang Li, Michael Cafarella, Samuel Madden","url":"https://arxiv.org/abs/2612.47759","memory":"Top 5 paper and cs.DB item. Covered web-agent paradigm representing website tasks as SQL over virtual web tables, with builder-generated table specs, SQL execution loop, predicate/order pushdown, incremental replay, and WebArena/WebChoreArena results. Suppress arXiv/code/venue/social reposts unless system, benchmarks, or action-space formalism materially changes."}
{"date_delivered":"2026-12-31","type":"paper","title":"Graph Neural Diffusion as the Prior for In-Context Node Classification","authors_or_org":"Jeongwhan Choi, Woosung Kang, Sehun Lim, Noseong Park","url":"https://arxiv.org/abs/2612.47843","memory":"Top 5 paper. Covered ICLR 2027 accepted GadrPFN, a graph PFN trained on synthetic tasks generated by advection-diffusion-reaction graph neural diffusion, outperforming PFN-style node classifiers on homophilous and heterophilous benchmarks. Suppress arXiv/ICLR/code/social reposts unless prior, architecture, or benchmark scope materially expands."}
{"date_delivered":"2026-12-31","type":"paper","title":"Rotary Transformers Recognize No New Regular Languages","authors_or_org":"Xiaoyu Li, Zhizhou Sha, Suozhi Huang, Xu Yang, Zhongzhu Zhou","url":"https://arxiv.org/abs/2612.47198","memory":"Top 5 paper. Covered finite-precision theory proving RoPE does not expand regular-language recognition power of causal Transformers for algebraic frequency schedules, with contrastive logarithmic-precision TC0 result. Suppress arXiv/venue/social reposts unless precision model, language class, or proof materially changes."}
{"date_delivered":"2026-12-31","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB new-submission stream for December 31 2026","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 31 2026 arXiv streams: 121 new cs.LG submissions out of 369 total, 12 new stat.ML submissions out of 61, and two new cs.DB submissions plus cross-lists; themes in TFM adaptation/scaling, graph PFNs, RoPE theory, semantic web/database agents, multi-agent memory attacks, and constrained generative correction. Suppress repeat daily stream summary."}
{"date_delivered":"2026-12-31","type":"proceedings","title":"TMLR December 2026 late accepted-papers stream as of December 31","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered late-December TMLR additions including recursive co-optimization of information selection and reasoning, cross-party vertical federated learning, hierarchical latent structures, anytime ensemble sampling, global SHAP explanation theory, decision-aware benchmarking, uncertainty distillation, and prospective memory benchmarking. Suppress repeat Dec 31 TMLR snapshot."}
{"date_delivered":"2026-12-31","type":"venue_issue","title":"JMLR Volume 27 article 291 tail as of December 31 2026","authors_or_org":"Journal of Machine Learning Research","url":"https://www.jmlr.org/papers/v27/26-2087.html","memory":"Venue Watch. Covered new visible JMLR tail item Learning Probabilistic Filters with Strictly Proper Scoring Rules by Eviatar Bach, Ricardo Baptista, Jochen Bröcker, Bohan Chen, and Andrew Stuart; PSEF learned Bayesian filtering from synthetic trajectories with proper scoring rules and transformer analysis step. Suppress repeat tail snapshot unless new post-291 JMLR articles appear."}
{"date_delivered":"2026-12-31","type":"paper","title":"Learning Probabilistic Filters with Strictly Proper Scoring Rules","authors_or_org":"Eviatar Bach, Ricardo Baptista, Jochen Bröcker, Bohan Chen, Andrew Stuart","url":"https://www.jmlr.org/papers/v27/26-2087.html","memory":"Individually discussed in Venue Watch as JMLR Volume 27(291) paper on proper-scoring ensemble filters for learned Bayesian filtering / data assimilation. Suppress future JMLR/arXiv/code mentions unless selected for deeper Top 5 treatment or materially revised."}
{"date_delivered":"2026-12-31","type":"proceedings","title":"cs.DB December 31 2026 batch: interval sampling, EDA destination prediction, SQLAct","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered Dec 31 cs.DB batch with Independent Overlap-Aware Sampling on Interval Data, From Next Steps to Destinations, and SQLAct. Suppress repeat broad batch summary; individual SQLAct recorded as Top 5."}
{"date_delivered":"2026-12-31","type":"paper","title":"Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information","authors_or_org":"Souradip Chakraborty, Noah Ziems, Furong Huang, Meng Jiang, Amrit Singh Bedi, Omar Khattab","url":"https://arxiv.org/abs/2612.47284","memory":"Worth Watching. Covered method using privileged information to actively sample self-teachable rollouts for LLM post-training, with reported gains on reasoning, coding, molecule generation, and agentic search. Suppress arXiv/code/social/venue reposts unless method or empirical claims materially change."}
{"date_delivered":"2026-12-31","type":"paper","title":"Multi-Hop Memory Propagation Attacks in Multi-Agent Systems","authors_or_org":"Ocean Monjur, Shahriar Kabir Nahin, Prasant Mohapatra, Anshuman Chhabra","url":"https://arxiv.org/abs/2612.47304","memory":"Worth Watching. Covered MemProp single-shot multi-agent memory propagation attack with dormant trigger payloads propagating across agent memories and safety monitors. Suppress arXiv/code/venue/social reposts unless attack or defenses materially expand."}
{"date_delivered":"2026-12-31","type":"paper","title":"Learning Constrained Transport Maps for Generative Models","authors_or_org":"Irina Wang, Jieh-Sheng Hsu, Yunqin Zhu, Yao Xie","url":"https://arxiv.org/abs/2612.47619","memory":"Worth Watching. Covered training-free transport-map correction for pretrained generative-model samples under new constraints, with chance constraints, hard constraints, entropy regularization, proximal MM optimization, and robotic-policy correction examples. Suppress arXiv/code/venue reposts unless theory or applications materially expand."}
{"date_delivered":"2026-12-31","type":"paper","title":"SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models","authors_or_org":"Antonio Pelusi, Stefano Braghin, Alberto Trombetta","url":"https://arxiv.org/abs/2612.48084","memory":"Worth Watching. Covered schema-aware SLM-based pipeline for differentially private synthetic tabular data, designed to preserve validity under DP training noise. Suppress arXiv/code/venue reposts unless privacy mechanism or benchmark materially changes."}
{"date_delivered":"2026-12-31","type":"benchmark","title":"From Next Steps to Destinations: Anticipating Analytical Interest in Exploratory Data Analysis","authors_or_org":"David Adams, Nir Lipovetzky, Renata Borovica-Gajic","url":"https://arxiv.org/abs/2612.47733","memory":"Worth Watching and cs.DB item. Covered EDA benchmark/research agenda for predicting analysts' destinations from full exploration trajectories rather than next actions; includes Multi-Dimensional Interestingness and controlled planted-destination tasks. Suppress arXiv/code/data/venue reposts unless benchmark or system materially expands."}
```