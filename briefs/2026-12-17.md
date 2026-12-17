## Section 1: Top 5 Papers

1. **NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Text**  
   **Authors:** Gabriel Díaz Ramos, Debshila Basu Mallick, Lorenzo Luzi, Richard G. Baraniuk  
   **Venue/source:** arXiv / submitted to DMLR  
   **Date:** December 16, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.27110))  
   **Summary:** NIFTSy tackles an increasingly common synthetic-data gap: tables with structured numerical/categorical columns plus free-text columns. The key design is modular rather than end-to-end LLM generation: a differentially private nonparametric Gaussian copula synthesizes structured columns, while an LLM writes free text conditioned on retrieved examples that shape vocabulary, style, length, and consistency with the structured attributes. The paper’s most useful contribution is the separation of privacy-sensitive tabular synthesis from text generation, avoiding fine-tuning on each dataset and supporting both local and hosted LLMs. It also highlights judge variance in synthetic-text evaluation.  
   **Why you should care:** This is a practical bridge between private tabular synthesis and text-rich enterprise/clinical records, where “table-only” generators are insufficient.

2. **Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning**  
   **Author:** Tianhao Chen  
   **Venue/source:** arXiv  
   **Date:** December 16, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.26987))  
   **Summary:** This paper gives finite counterexamples showing that predictive representation-learning objectives can globally optimize while destroying task-relevant future-observation information. The headline construction has inputs allowing 99% task accuracy, while every globally optimal code gives only 1%; the result is shown for scalar self-prediction and two-view LeJEPA with SIGReg-like regularization. The paper also shows identical loss values can correspond to wildly different downstream accuracies and includes Lean 4 verification. This is not a routine “collapse” argument: constant optima are excluded, so the failure mode is subtler.  
   **Why you should care:** It is a sharp warning that predictive/self-supervised objectives can be globally well-optimized and still select representations useless for the downstream causal/control variable.

3. **DeciDB: In-Database Processing of Decision Queries**  
   **Authors:** Anh L. Mai, Filip Milisov, Hatim Rehmanjee, Azza Abouzied, Peter J. Haas, Alexandra Meliou  
   **Venue/source:** arXiv / database systems preprint  
   **Date:** submitted December 15, revised December 16, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.23612))  
   **Summary:** DeciDB turns constrained optimization into a first-class database workload. Its SQL extension, DeciQL, lets users express decision variables, constraints, objectives, grouped decisions, sequential decisions, and downstream relational processing in one query language. The engine, implemented over DuckDB, co-optimizes relational computation and mathematical-program construction: in supported cases, it rewrites optimization into relational operations; otherwise, it emits a solver-ready mathematical program and maps solutions back into relations. It also includes explanation and repair support for optimization-query outcomes.  
   **Why you should care:** This is a strong systems step toward prescriptive analytics as a database primitive, directly relevant to data-agent stacks that must optimize, not just retrieve or summarize.

4. **Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels**  
   **Authors:** Jing Wang, Jie Shen, Amar Sra, Yiming Luo, Qiaomin Xie, Jeremy C. Weiss  
   **Venue/source:** ICDM 2026 / arXiv  
   **Date:** December 16, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.27149))  
   **Summary:** The paper applies prediction-powered inference to large free-text corpus mining with scarce expert labels. LLM labels are treated as biased pseudo-labels; about 100 expert labels calibrate the bias, producing corpus-level prevalence estimates with confidence intervals under a representativeness assumption. On biomedical case-report benchmarks, nominal 95% intervals achieve roughly 0.91–0.96 empirical coverage and are narrower than expert-only intervals, while naive pseudo-label counts fail under systematic LLM bias. The paper’s practical emphasis on cross-fitting and representative expert sampling is especially valuable.  
   **Why you should care:** It is a clean statistical pattern for using LLMs in high-throughput data extraction without pretending their labels are ground truth.

5. **CoRE: An Agentic Framework for Relational Schema Evolution**  
   **Authors:** Runze Li, Hanchen Wang, Ying Zhang, Wenjie Zhang  
   **Venue/source:** arXiv  
   **Date:** December 15, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.23517))  
   **Summary:** CoRE formalizes a neglected data-integration task: when a new table arrives, should its rows be inserted into an existing relation, should the schema be extended, or should a new relation be created? The framework combines semantic profiling, relational candidate selection, database-level reasoning, deterministic structural checks, and LLM semantic plausibility assessment. Across 1,100 controlled cases spanning four database benchmarks, it improves macro-F1 and proposal quality relative to single-shot LLM baselines. The contribution is not “LLM for schema matching” but an agentic workflow for evolving database structure.  
   **Why you should care:** Data agents need persistent, evolving data models; CoRE is a concrete step toward schema evolution that is inspectable rather than purely conversational.

## Section 2: Venue Watch

- **arXiv cs.LG/stat.ML/cs.DB, December 16–17 stream.** The December 17 cs.LG page shows 257 new entries in the first daily block, while the December 16 stat.ML and cs.DB pages show 40 and 21 entries respectively. The strongest clusters for Adam’s interests are: mixed tabular/free-text synthesis, self-supervised representation failure modes, prediction-powered evaluation, flow-matching theory, multivariate conformal prediction, semantic and decision-query databases, schema-evolution agents, SSD/vector-search systems, and agent/tool failure diagnostics. ([arxiv.org](https://arxiv.org/list/cs.LG/recent?show=100))

- **TMLR December 2026 stream.** Newly visible top-of-page items broaden the December batch beyond the causal/tabular items already seen: bioacoustic and video-audio encoders, heavy-tailed SGD theory, Boltz-1 as a force-field critique, agent harness transfer, ecosystem-scale agent skills, online conformal prediction for time series, CausalTensor, topological clustering, Koopman autoencoders, diffusion-to-energy posterior sampling, dataset-diversity metrics, prompt-injection benchmarks, routing-oracle analysis, ordinal regression, probe alignment, continual learning, and metacognition surveys. This batch is heterogeneous but has a noticeable “evaluation and reliability” flavor across agents, time series, robustness, and representation diagnostics. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **cs.DB December 16 batch.** The database stream is unusually aligned with agentic data systems: DeciDB puts constrained optimization in SQL; CoRE handles relational schema evolution; CoSearch pushes SSD-resident graph vector search by combining memory and SSD-side estimates; and additional theory/system items include bag-query containment, sequence inverted-index queries, budgeted feed ingestion, and quantum-native database prototypes. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

## Section 3: Emerging Trends

- **Structured-data foundation models are moving from prediction to deployment constraints.** Recent briefs were full of new TFMs; this slice adds evaluation suites, robustness tests, weighted/privacy variants, BigQuery-style deployment, and now synthetic/tabular-text generation and context-use diagnostics. The center of gravity is shifting from “does it beat GBDT?” to “what does it cost, leak, miscalibrate, or fail to express?”

- **Semantic-query processing is becoming statistical.** DeciDB, Semantic Views/SemReuse-style work, ACTIS/Falcon-style cascades, and now run-to-run semantic-query variance point to a future where databases expose accuracy, recall, precision, abstention, and audit budgets as query-planning objects.

- **Predictive/self-supervised representation learning is under theoretical stress.** The JEPA impossibility result joins recent work on masked pretraining, SSL task recoverability, latent causal mechanisms, and probe/representation invalidity: objective value is increasingly treated as insufficient evidence that a representation preserves the right variables.

- **Agent evaluation is converging on trajectories, hidden failures, and contracts.** Silent tool failures, interactive-agent workshop work, CATCH/ASSAY-style harnesses, and contract-guided database agents all point away from final-answer scoring and toward evidence, state, tool-return integrity, and counterfactual trajectory audits.

- **Prediction-powered and conformal/statistical wrappers are becoming the default way to use LLM outputs safely.** The corpus-mining paper is part of a broader pattern: use foundation models for cheap noisy measurement, then repair inference with small gold samples, conformal calibration, e-values, or design-based validation.

## Section 4: Worth Watching

- **Silent Failures in Tool-Using LLM Agents** — A 7,199-episode HotpotQA-style study where agents behave well under visible tool failure but answer incorrectly when returned evidence looks normal yet omits the gold evidence; useful for data-agent retrieval failure audits. ([arxiv.org](https://arxiv.org/abs/2612.26750))

- **CoSearch: Cooperative Estimation across Memory and SSD for Graph-Based Vector Search** — Combines compact in-memory point codes with SSD-stored edge codes to reduce memory and random I/O for SSD-resident ANN search; relevant to vector systems backing agent memories and data lakes. ([arxiv.org](https://arxiv.org/abs/2612.24657))

- **Learning Output Partitions for Interpretable and Efficient Multivariate Conformal Prediction** — Factorized multivariate conformal prediction learns lower-dimensional output partitions to reduce set volume while keeping prediction regions interpretable and jointly valid. ([arxiv.org](https://arxiv.org/abs/2612.24683))

- **Optimal Rates for Distribution Learning with Flow Matching on Compact Domains** — Provides Wasserstein-2 convergence rates and minimax-rate conditions for flow matching with boundary behavior handled by dyadic-time ReLU networks. ([arxiv.org](https://arxiv.org/abs/2612.24225))

- **Tabular Foundation Models Across Data Regimes: A Multi-Dimensional Comparison with Traditional Learners** — Introduces Tabular-Gauge-Benchmark and emphasizes that TabPFN-v2’s gains shrink as labeled data grow, while memory, latency, and calibration trade-offs matter. ([arxiv.org](https://arxiv.org/abs/2612.25964))

- **Multi-Step Data Forging and Sequential Auditing for Machine Unlearning** — Formalizes a stronger unlearning deception attack, where replacement samples mimic multi-step SGD trajectories, and proposes a sequential audit for suspiciously close reported trajectories. ([arxiv.org](https://arxiv.org/abs/2612.23851))

## Section 5: Discord Highlights

**Dec 17 brief — highlights**

Top papers:
1. **NIFTSy** — private structured-tabular synthesis plus context-aware LLM free-text generation.
2. **Why JEPA and LeJEPA Can Fail at Every Global Optimum** — predictive representation objectives can be globally optimal yet erase task-relevant information.
3. **DeciDB** — SQL-native constrained optimization with relational/solver co-optimization.
4. **Prediction-Powered Corpus Mining** — LLM pseudo-labels corrected with scarce expert labels for valid corpus statistics.
5. **CoRE** — agentic relational schema evolution for deciding insert/extend/create actions on new tables.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-17","type":"paper","title":"NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Text","authors_or_org":"Gabriel Díaz Ramos, Debshila Basu Mallick, Lorenzo Luzi, Richard G. Baraniuk","url":"https://arxiv.org/abs/2612.27110","memory":"Top 5 paper. Covered privacy-aware modular synthetic data framework separating DP Gaussian-copula structured-column synthesis from LLM-generated free text conditioned on retrieved examples. Suppress arXiv/DMLR/code/social reposts unless framework, privacy mechanism, or benchmark materially changes."}
{"date_delivered":"2026-12-17","type":"paper","title":"Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning","authors_or_org":"Tianhao Chen","url":"https://arxiv.org/abs/2612.26987","memory":"Top 5 paper. Covered finite counterexamples showing globally optimal JEPA/LeJEPA-style predictive representation objectives can preserve little or no task-relevant future information, with Lean 4 verification. Suppress future arXiv/code/venue reposts unless impossibility result or assumptions materially change."}
{"date_delivered":"2026-12-17","type":"paper","title":"DeciDB: In-Database Processing of Decision Queries","authors_or_org":"Anh L. Mai, Filip Milisov, Hatim Rehmanjee, Azza Abouzied, Peter J. Haas, Alexandra Meliou","url":"https://arxiv.org/abs/2612.23612","memory":"Top 5 paper and cs.DB Venue Watch item. Covered SQL extension DeciQL and DuckDB-based system for first-class decision variables, constraints, objectives, relational/solver co-optimization, explanations, and repair suggestions. Suppress arXiv/code/venue reposts unless language, optimizer, or system evaluation materially changes."}
{"date_delivered":"2026-12-17","type":"paper","title":"Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels","authors_or_org":"Jing Wang, Jie Shen, Amar Sra, Yiming Luo, Qiaomin Xie, Jeremy C. Weiss","url":"https://arxiv.org/abs/2612.27149","memory":"Top 5 paper. Covered ICDM 2026 paper using prediction-powered inference to correct biased LLM pseudo-labels for corpus-rate estimation from scarce expert labels, with biomedical case-report benchmarks. Suppress arXiv/ICDM/code reposts unless estimator, assumptions, or empirical scope materially expand."}
{"date_delivered":"2026-12-17","type":"paper","title":"CoRE: An Agentic Framework for Relational Schema Evolution","authors_or_org":"Runze Li, Hanchen Wang, Ying Zhang, Wenjie Zhang","url":"https://arxiv.org/abs/2612.23517","memory":"Top 5 paper and cs.DB Venue Watch item. Covered incoming-table-driven relational database evolution with semantic profiling, candidate selection, LLM plausibility assessment, structural checks, and 1100 controlled cases. Suppress arXiv/code/venue reposts unless schema-evolution task, artifacts, or evaluation materially expand."}
{"date_delivered":"2026-12-17","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB December 16-17 2026 stream snapshot","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/recent?show=100","memory":"Venue Watch. Covered Dec 17 cs.LG first block with 257 entries plus Dec 16 stat.ML 40 entries and cs.DB 21 entries; themes in tabular/text synthesis, JEPA failure theory, prediction-powered inference, flow/conformal theory, semantic/decision databases, schema-evolution agents, vector systems, and tool-agent failures. Suppress repeat daily stream summary."}
{"date_delivered":"2026-12-17","type":"proceedings","title":"TMLR December 2026 accepted papers incremental stream update as of December 17","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered newly visible December 2026 TMLR top-of-page stream including SongMAE, SoundReactor, heavy-tailed SGD, Boltz-1 force-field critique, AI4AI agent harness, agent skills, attention-based online conformal time-series prediction, CausalTensor, topological clustering, Koopman autoencoders, ALPS, PLDiv, prompt injection, routing oracle, probe alignment, continual learning, and metacognition. Suppress repeat Dec 17 TMLR snapshot."}
{"date_delivered":"2026-12-17","type":"proceedings","title":"cs.DB December 16 2026 database stream batch","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/recent?show=100","memory":"Venue Watch. Covered cs.DB batch including DeciDB, CoRE, CoSearch, bag-query containment theory, sequence inverted-index queries, feed-ingestion evaluation, and quantum-native DB prototype. Suppress repeat broad batch summary; individual DeciDB/CoRE/CoSearch entries recorded separately."}
{"date_delivered":"2026-12-17","type":"paper","title":"Silent Failures in Tool-Using LLM Agents","authors_or_org":"Adnan Malkani","url":"https://arxiv.org/abs/2612.26750","memory":"Worth Watching. Covered tool-agent failure study where agents stop on visible tool errors but answer incorrectly when evidence looks normal while gold evidence is removed; includes self-check/cross-check analysis. Suppress arXiv/code/social/venue reposts unless benchmark or failure taxonomy materially expands."}
{"date_delivered":"2026-12-17","type":"software","title":"CoSearch: Cooperative Estimation across Memory and SSD for Graph-Based Vector Search","authors_or_org":"Kejing Lu, Zhenpeng Pan, Yoshiharu Ishikawa, Chuan Xiao, Ye Yuan, Jianbin Qin","url":"https://arxiv.org/abs/2612.24657","memory":"Worth Watching and cs.DB Venue Watch item. Covered SSD-resident graph vector search using memory point codes plus SSD-stored edge codes and unified unbiased estimator, reducing peak search memory and random I/O. Suppress arXiv/code/venue reposts unless system or evaluation materially changes."}
{"date_delivered":"2026-12-17","type":"paper","title":"Learning Output Partitions for Interpretable and Efficient Multivariate Conformal Prediction","authors_or_org":"Nabil Alami, Rafael Izbicki, Johanna Ziegel, Souhaib Ben Taieb","url":"https://arxiv.org/abs/2612.24683","memory":"Worth Watching. Covered FMCP framework for factorized multivariate conformal prediction using learned output partitions to reduce volume while preserving interpretable Cartesian-product structure and finite-sample joint coverage. Suppress future arXiv/code/venue mentions unless conformal guarantees or empirical scope materially expand."}
{"date_delivered":"2026-12-17","type":"paper","title":"Optimal Rates for Distribution Learning with Flow Matching on Compact Domains","authors_or_org":"Yuan Gao, Yuling Jiao","url":"https://arxiv.org/abs/2612.24225","memory":"Worth Watching. Covered flow-matching theory on compact domains with boundary behavior, Wasserstein-2 rates, minimax conditions, multiple passes over samples, and Runge-Kutta discretization complexity. Suppress arXiv/venue reposts unless theory materially changes."}
{"date_delivered":"2026-12-17","type":"benchmark","title":"Tabular-Gauge-Benchmark / Tabular Foundation Models Across Data Regimes","authors_or_org":"Srivarsha Inkollu, I. Sreedhar, A. Arjuna Rao","url":"https://arxiv.org/abs/2612.25964","memory":"Worth Watching. Covered benchmark suite comparing TFMs and traditional learners across labeled-data regimes, predictive performance, calibration, memory, and inference latency; found TabPFN-v2 advantage contracts as training data grows. Suppress arXiv/code/benchmark reposts unless suite or conclusions materially expand."}
{"date_delivered":"2026-12-17","type":"paper","title":"Multi-Step Data Forging and Sequential Auditing for Machine Unlearning","authors_or_org":"Yuan Hui, Rishabh Dixit, Rayan Saab","url":"https://arxiv.org/abs/2612.23851","memory":"Worth Watching. Covered k-step data forging for deceptive machine-unlearning trajectories and sequential auditing based on unusually close reported parameter paths. Suppress arXiv/code/venue reposts unless forging/auditing theory materially changes."}
```