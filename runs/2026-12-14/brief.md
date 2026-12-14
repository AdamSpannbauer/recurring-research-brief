## Section 1: Top 5 Papers

1. **GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion**  
   **Authors:** Yaqi Yang, Ziqi Xu, Yongli Ren, Xin Zheng  
   **Venue/source:** arXiv; accepted at AAAI-27  
   **Date:** December 11, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.18850))  
   **Summary:** GReDI tackles a problem that has been oddly underdeveloped relative to the explosion of relational foundation models: imputing missing values in multi-table relational databases. Unlike single-table imputation, the model must respect primary/foreign-key topology, cross-table dependencies, and within-table attribute structure. The paper frames the database as a conditional heterogeneous graph diffusion problem with observation-aware diffusion, intra-table dependency modeling, and distribution–imputation representation consistency. The evaluation spans four real-world relational databases, four missingness ratios, eleven baselines, and more than 700 cases. This is a strong signal that relational data repair is moving from ad hoc heuristics toward generative relational modeling.  
   **Why you should care:** Missingness is a central bottleneck for relational FMs, data agents, and enterprise analytics; GReDI gives the first serious diffusion-style template for database-native imputation.

2. **Corrector-Based Diffusion Posterior Sampling**  
   **Authors:** Christopher Williams, Saifuddin Syed, Paul Tiede, Arnaud Doucet  
   **Venue/source:** arXiv  
   **Date:** December 11, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.18747))  
   **Summary:** This paper proposes a posterior sampler for inverse problems with diffusion priors that avoids interacting or weighted particle systems. Instead of treating plug-in \(x_0\) guidance as approximate posterior transport, it constructs an endpoint-consistent annealing path and uses stabilized Langevin correctors for equilibration. The core idea is a conditional Langevin geometry on the surrogate path, yielding an energy-minimizing annealing discretization for a fixed path and step scale. The paper argues that common DPS-style SDE/ODE predictors can branch-average, enter dead zones, or jump off-manifold, while the proposed corrector framework degrades more gracefully and improves with compute; the black-hole-imaging example is especially memorable.  
   **Why you should care:** It is a serious attempt to make diffusion posterior sampling look like controlled MCMC rather than heuristic guidance.

3. **Toward Distributionally Robust Decision-Focused Learning**  
   **Authors:** Xuhui Zhang, Hoomaan Maskan, Alp Yurtsever, Suvrit Sra  
   **Venue/source:** arXiv  
   **Date:** December 11, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.18873))  
   **Summary:** Decision-focused learning often optimizes a learned predictor for downstream decisions, but it usually commits to a point estimate or a single learned conditional distribution. This paper learns a conditional distribution and then conformally calibrates a Wasserstein ambiguity set around it, using empirical Sinkhorn divergences with corrections for entropic regularization and finite-sample estimation. The resulting ambiguity sets have finite-sample marginal coverage under exchangeability assumptions, and the robust decision objective upper-bounds the true conditional task loss on the coverage event. The gradients pass through calibration and downstream optimization, enabling end-to-end task-aware training.  
   **Why you should care:** This is the right statistical vocabulary for putting conformal uncertainty, distributional prediction, and decision-focused ML in the same optimization loop.

4. **TFA: Adapting Tabular Foundation Models for Query Execution Time Prediction**  
   **Authors:** Dapeng Yin, Xinyi Zhang, Tao Li, Xiao Zhang, Wei Lu  
   **Venue/source:** arXiv  
   **Date:** December 10, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.17238))  
   **Summary:** TFA adapts a frozen pretrained tabular foundation model to database query execution-time prediction. The paper identifies three gaps in existing predictors: weak operator-dependency modeling, missing database-configuration effects, and poor adaptation to changing environments. TFA uses lightweight tree models for operator behavior, top-down propagation rules for operator dependencies, explicit database-configuration encodings, and residual correction around a frozen PTFM. Adaptation to new data scales, hardware instances, or schemas happens by inserting labeled target queries into the TFM context rather than updating parameters. This is an elegant bridge between tabular ICL and classical learned query optimization.  
   **Why you should care:** It shows TFMs becoming reusable components inside database optimizers, not just predictors over business tables.

5. **From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents**  
   **Authors:** Ziting Wang, Mengying Xu, Zheng Wang, Yunyang Liu, Zuhao Yang, Yanyu Chen, Rui Lin, Xinghan Ren, Yichu Chen, Chengyi Zhang, Zhongyi Liu, Zili Wang, Keming Wu, Chuanjie Gong, Xiaoying Tan, Luning Wang, Cong Wang, Ran Bai, Zhenghai Zhang, Wei Liu, Yang Ren, Xun Xue, Gao Cong  
   **Venue/source:** arXiv  
   **Date:** December 10, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.16865))  
   **Summary:** FDABench2 argues that evaluating each data-agent query independently misses the core enterprise problem: agents should learn a data space over sustained workloads. The benchmark contains 15 real-world enterprise-style data spaces, 742 queries, and 84 workloads spanning procedural reuse, domain understanding, and data-space changes. It evaluates 13 frontier LLMs, six harnesses, and four memory mechanisms under different experience conditions. Reusing procedures reportedly cuts tool calls by 81% and cost by 60%, while experience containing relevant domain knowledge improves accuracy by 15–28 points for most models; data-space changes remain the hard case.  
   **Why you should care:** This is a much better evaluation target for “data agents” than one-shot spreadsheet or SQL tasks.

## Section 2: Venue Watch

**NeurIPS 2026 Test-of-Time Award.** NeurIPS awarded the 2026 Test-of-Time Paper Award to **“Equality of Opportunity in Supervised Learning”** by Moritz Hardt, Eric Price, and Nathan Srebro. The blog emphasizes the paper’s introduction of equality of opportunity and equalized odds, and its post-processing method for satisfying these criteria while minimizing expected loss. This is worth noting not because the paper is new, but because the award re-centers algorithmic fairness around error allocation and the question of who bears prediction-error costs—issues now resurfacing in agentic decision systems, medical triage, and model-routing audits. ([bb.jaff.eu.org](https://bb.jaff.eu.org/https/blog.neurips.cc/2026/12/12/neurips-2026-test-of-time-paper-award/?utm_source=openai))

**TMLR December 2026 stream.** TMLR’s December page has filled in beyond the early batch. The visible top of the stream now includes papers on sparse/ensemble training, indirect prompt injections, stochastic decoding routeability, reliable ordinal regression, concept/probe alignment, continual learning, behavioral self-awareness in misaligned LMs, SGD’s selection among functional decompositions, metacognition in LLMs, WebOperator for autonomous web agents, adaptive off-policy inference, InfiniteHiP long-context inference, spreadsheet representation via “Sheet As Token,” and DP synthetic-data performance-change prediction. The cluster is broad, but three threads matter here: agent/security evaluation, representation diagnostics, and data/structured-input interfaces. ([jmlr.org](https://jmlr.org/tmlr/papers/))

**arXiv stat.ML / cs.LG December 14 stream.** The December 14 stat.ML page is unusually relevant: it includes distributionally robust decision-focused learning, corrector-based diffusion posterior sampling, biased-context best-arm identification, distributional RL via Bellman-closed statistics, anchor-based factor alignment, population gradient equilibrium under distribution drift, synthetic-data disclosure power, and causal fairness under distribution shifts. The recurring theme is decision-aware uncertainty: conformal/robust decision sets, posterior samplers, distribution-shift equilibria, and fairness invariance are being framed as operational guarantees rather than just diagnostics. ([arxiv.org](https://arxiv.org/list/stat.ML/recent?show=100))

**arXiv cs.DB December 14 stream.** The database stream is heavily aligned with Adam’s interests. It includes GReDI for relational database imputation, CleanBench for unsupervised data cleaning, TFA for query-time prediction using TFMs, Cypher2Text for graph-query generation, DASC-SQL for controllable Text-to-SQL synthesis, CARE-PIC for position-independent KV caching, RAGNMP for near-memory RAG acceleration, and proof-carrying claims for LLM data statements. The center of gravity is now semantic/agentic data infrastructure plus reliability artifacts: data cleaning, query synthesis, execution-time prediction, graph query interfaces, and cache reuse. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

## Section 3: Emerging Trends

- **Structured-data foundation models are entering systems internals.** TFA uses a frozen PTFM inside query-execution prediction, while GReDI uses graph diffusion for relational imputation. The boundary between “ML over tables” and “ML inside the DBMS” is dissolving.

- **Semantic-query work is becoming certification-oriented.** Recent systems increasingly ask for precision/recall guarantees, proof-carrying claims, calibrated reuse, or anytime-valid tests rather than just fewer LLM calls.

- **Data-agent evaluation is shifting from task success to experience accumulation.** FDABench2 evaluates whether agents learn reusable procedures and data-space knowledge, which is much closer to deployed enterprise workloads than single-query leaderboards.

- **Diffusion posterior sampling is converging toward MCMC language.** The strongest recent papers treat guidance, annealing, correctors, and path geometry as sampling-design problems with computational budgets.

- **Decision-focused ML is absorbing conformal and DRO machinery.** The new robust decision-focused learning work is a clear example: the unit of reliability is no longer the prediction, but the downstream action.

## Section 4: Worth Watching

- **CleanBench: A Real-World Benchmark for Unsupervised Data Cleaning** — Kaiwen Chen, Yeye He, Tal Kariv, Itay Ariav, Yair Helman, Surajit Chaudhuri. A 1,000-table benchmark with 1,409 naturally occurring erroneous cells out of 364,804 cells, labeled via LLM-generated candidates plus human verification and statistical quality guarantees. This should become a repeat-suppression item for data-cleaning work. ([arxiv.org](https://arxiv.org/abs/2612.17791))

- **DASC-SQL: Difficulty-aware and Structure-controllable Approach for Efficient Text-to-SQL Data Synthesis** — Wenwen Gong et al. Worth tracking as part of the increasingly crowded “synthetic SQL data with controlled structure” space. It appears in the December 14 cs.DB batch and is adjacent to prior RingSQL, SQLMorph, COAL-SQL, and counterfactual execution reward work. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

- **Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements** — Aivin V. Solatorio, Rafael Macalaba. A long-form framework extending proof-carrying-number ideas to LLM data statements; relevant to data-agent claims, BI agents, semantic-query outputs, and provenance. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

- **Population Gradient Equilibrium under Distribution Drift** — Jiawei Ge, Ryan J. Tibshirani. Appearing in the December 14 stat.ML stream, this looks like a useful theoretical anchor for performative prediction / distribution drift, especially alongside recent performative feedback-loop work. ([arxiv.org](https://arxiv.org/list/stat.ML/recent?show=100))

- **Cypher2Text: Schema-Guided Generation with Structural Encoding and Large Language Models** — Sriom Chakrabarti, Arijit Khan, Borun Shi, Makbule Gulcin Ozsoy. KDD 2027-accepted graph-query generation paper; worth suppressing if it reappears in graph/Text-to-SQL or data-agent venues. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

## Section 5: Discord Highlights

**Dec 14 brief — top papers**

1. **GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion**  
   Relational missing-value repair finally gets a graph-diffusion treatment.

2. **Corrector-Based Diffusion Posterior Sampling**  
   Diffusion inverse-problem sampling rephrased around Langevin correctors and posterior geometry.

3. **Toward Distributionally Robust Decision-Focused Learning**  
   Conformal Wasserstein ambiguity sets for decisions, not just predictions.

4. **TFA: Adapting Tabular Foundation Models for Query Execution Time Prediction**  
   Frozen TFMs enter database query-time prediction and cross-environment adaptation.

5. **From Solving Data Tasks to Learning a Data Space**  
   FDABench2 tests whether data agents actually learn reusable enterprise data-space knowledge.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-14","type":"paper","title":"GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion","authors_or_org":"Yaqi Yang, Ziqi Xu, Yongli Ren, Xin Zheng","url":"https://arxiv.org/abs/2612.18850","memory":"Top 5 paper. Covered Dec 11 2026 arXiv / AAAI-27 paper on relational database missing-value imputation using conditional heterogeneous graph diffusion, observation-aware diffusion, intra-table dependency modeling, and distribution-imputation consistency. Suppress arXiv, AAAI, code, and repost versions unless method or benchmark materially changes."}
{"date_delivered":"2026-12-14","type":"paper","title":"Corrector-Based Diffusion Posterior Sampling","authors_or_org":"Christopher Williams, Saifuddin Syed, Paul Tiede, Arnaud Doucet","url":"https://arxiv.org/abs/2612.18747","memory":"Top 5 paper. Covered Dec 11 2026 arXiv paper on posterior sampling with diffusion priors using endpoint-consistent annealing paths and stabilized Langevin correctors, with conditional Langevin geometry and black-hole imaging example. Suppress future arXiv/code/venue reposts unless sampler theory or empirical scope materially changes."}
{"date_delivered":"2026-12-14","type":"paper","title":"Toward Distributionally Robust Decision-Focused Learning","authors_or_org":"Xuhui Zhang, Hoomaan Maskan, Alp Yurtsever, Suvrit Sra","url":"https://arxiv.org/abs/2612.18873","memory":"Top 5 paper. Covered Dec 11 2026 arXiv paper on decision-focused learning with conformally calibrated Wasserstein ambiguity sets, Sinkhorn nonconformity scores, finite-sample conditional-distribution coverage, and robust downstream decision objectives. Suppress future versions unless theory or experiments materially expand."}
{"date_delivered":"2026-12-14","type":"paper","title":"TFA: Adapting Tabular Foundation Models for Query Execution Time Prediction","authors_or_org":"Dapeng Yin, Xinyi Zhang, Tao Li, Xiao Zhang, Wei Lu","url":"https://arxiv.org/abs/2612.17238","memory":"Top 5 paper. Covered Dec 10 2026 cs.DB paper adapting frozen pretrained tabular foundation models to database query execution time prediction with operator behavior models, top-down dependency propagation, configuration encodings, ICL, and residual correction. Suppress arXiv/code/venue reposts unless system or evaluation materially changes."}
{"date_delivered":"2026-12-14","type":"paper","title":"From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents","authors_or_org":"Ziting Wang, Mengying Xu, Zheng Wang, Yunyang Liu, Zuhao Yang, Yanyu Chen, Rui Lin, Xinghan Ren, Yichu Chen, Chengyi Zhang, Zhongyi Liu, Zili Wang, Keming Wu, Chuanjie Gong, Xiaoying Tan, Luning Wang, Cong Wang, Ran Bai, Zhenghai Zhang, Wei Liu, Yang Ren, Xun Xue, Gao Cong","url":"https://arxiv.org/abs/2612.16865","memory":"Top 5 paper and benchmark. Covered FDABench2 for data-agent learning over persistent enterprise data spaces: 15 data spaces, 742 queries, 84 workloads, procedural reuse, data-space understanding, and data-space changes. Suppress future arXiv/code/benchmark/venue reposts unless benchmark materially expands."}
{"date_delivered":"2026-12-14","type":"announcement","title":"NeurIPS 2026 Test of Time Paper Award: Equality of Opportunity in Supervised Learning","authors_or_org":"NeurIPS 2026 / Moritz Hardt, Eric Price, Nathan Srebro","url":"https://blog.neurips.cc/2026/12/12/neurips-2026-test-of-time-paper-award/","memory":"Venue Watch. Covered Dec 12 2026 NeurIPS Test-of-Time Award to the 2016 paper Equality of Opportunity in Supervised Learning, highlighting equality of opportunity and equalized odds. Suppress repeat award summaries."}
{"date_delivered":"2026-12-14","type":"proceedings","title":"TMLR December 2026 accepted papers stream update as of December 14","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered visible Dec 14 TMLR December stream including Share Early Train Sparse, Indirect Prompt Injections, stochastic decoding routeability, reliable ordinal regression, concept/probe alignment, continual learning, metacognition in LLMs, WebOperator, adaptive off-policy inference, InfiniteHiP, Sheet As Token, and DP synthetic-data performance-change prediction. Suppress repeat Dec 14 broad stream summary."}
{"date_delivered":"2026-12-14","type":"proceedings","title":"arXiv stat.ML / cs.LG December 14 2026 stream snapshot","authors_or_org":"arXiv stat.ML and cs.LG","url":"https://arxiv.org/list/stat.ML/recent?show=100","memory":"Venue Watch. Covered Dec 14 2026 stat.ML stream with distributionally robust decision-focused learning, corrector-based diffusion posterior sampling, biased-context best-arm identification, distributional RL via Bellman-closed statistics, population gradient equilibrium under distribution drift, synthetic-data disclosure power, and causal fairness under shifts. Suppress repeat daily stream summary."}
{"date_delivered":"2026-12-14","type":"proceedings","title":"arXiv cs.DB December 14 2026 stream snapshot","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/recent?show=100","memory":"Venue Watch. Covered Dec 14 2026 database stream including GReDI, CleanBench, TFA, Cypher2Text, DASC-SQL, CARE-PIC, RAGNMP, Proof-Carrying Claims, Montage, and other graph/query/data-agent infrastructure items. Suppress repeat daily cs.DB stream summary."}
{"date_delivered":"2026-12-14","type":"benchmark","title":"CleanBench: A Real-World Benchmark for Unsupervised Data Cleaning","authors_or_org":"Kaiwen Chen, Yeye He, Tal Kariv, Itay Ariav, Yair Helman, Surajit Chaudhuri","url":"https://arxiv.org/abs/2612.17791","memory":"Worth Watching. Covered large-scale benchmark of naturally occurring data-cleaning errors from 1000 real-world tables, 1409 labeled erroneous cells among 364804 cells, LLM-candidate plus human-verification labeling method, code/data release. Suppress arXiv/code/dataset/venue reposts unless benchmark materially expands."}
{"date_delivered":"2026-12-14","type":"benchmark","title":"DASC-SQL: Difficulty-aware and Structure-controllable Approach for Efficient Text-to-SQL Data Synthesis","authors_or_org":"Wenwen Gong, Hao Liu, Haotian Gu, Ma Jiaying, Jingjun Wang, Hanqing Zhang, Wei Wang","url":"https://arxiv.org/abs/2612.17377","memory":"Worth Watching. Mentioned Dec 14 cs.DB stream item on controllable Text-to-SQL data synthesis. Suppress future arXiv/code/venue mentions unless benchmark or synthesis method materially expands."}
{"date_delivered":"2026-12-14","type":"resource","title":"Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements","authors_or_org":"Aivin V. Solatorio, Rafael Macalaba","url":"https://arxiv.org/abs/2612.18116","memory":"Worth Watching. Covered framework for claim-level verification of LLM data statements, extending proof-carrying-number ideas toward data-agent and semantic-query outputs. Suppress arXiv/code/venue reposts unless verification framework materially changes."}
{"date_delivered":"2026-12-14","type":"paper","title":"Population Gradient Equilibrium under Distribution Drift","authors_or_org":"Jiawei Ge, Ryan J. Tibshirani","url":"https://arxiv.org/abs/2612.17612","memory":"Worth Watching. Mentioned as stat.ML stream item relevant to distribution drift and performative prediction-style feedback loops. Suppress future arXiv/venue reposts unless selected for deeper coverage or materially revised."}
{"date_delivered":"2026-12-14","type":"paper","title":"Cypher2Text: Schema-Guided Generation with Structural Encoding and Large Language Models","authors_or_org":"Sriom Chakrabarti, Arijit Khan, Borun Shi, Makbule Gulcin Ozsoy","url":"https://arxiv.org/abs/2612.18626","memory":"Worth Watching. Mentioned KDD 2027 accepted graph-query generation paper from Dec 14 cs.DB stream. Suppress arXiv/KDD/code reposts unless method or benchmark materially changes."}
```