## Section 1: Top 5 Papers

1. **Causilo 1.5 Technical Report**  
   **Authors:** Minho Jeong, Jinmo Lee, Yoonseop Choi, Gadisa Firisa, Jaeyoung Jang, Sangjoon Lee, Jongrak Park, Minyong Cho, Dooho Lee, Jaemin Yoo  
   **Venue/source:** arXiv  
   **Release date:** December 5, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.08668))  
   This is a material update to the previously covered Causilo line, not just a repost: Causilo 1.5 is described as an open-weight tabular foundation model with a 275M classifier and 277M regressor, pretrained entirely on synthetic tables, using shared cell processing plus repeated exchanges with row summaries to preserve column-order invariance while keeping attention linear in feature count. The reported headline is a new accuracy–runtime frontier across general tabular, multimodal, and scientific prediction, including 2,037 Elo on TabArena and 1,455 on BeyondArena. This matters because the TFM field is now moving from “does synthetic-prior ICL work?” to model-family competition over latency, multimodal embeddings, scientific tabular domains, and deployable open weights.  
   **Why you should care:** Causilo 1.5 looks like another serious entrant in the open TFM race, and its linear-in-feature-count design directly attacks wide-table deployment pain.

2. **Rethinking Tabular Foundation Models for Data Stream Classification**  
   **Authors:** Nilesh Verma, Daniel Nowak-Assis, Afonso Lourenço, Albert Bifet, Bernhard Pfahringer, Maroua Bahri, Nick Jin Sean Lim  
   **Venue/source:** arXiv; accepted at ICLR 2027  
   **Publication/revision date:** submitted October 4, 2026; revised December 23, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2610.05352))  
   This paper asks the right deployment question for TFMs: what happens when the table is not a fixed batch but a stream with concept drift, label delay, and a context budget? The result is surprisingly simple and useful. TFMs perform best predictively, recover faster after drift, and remain strong under delayed labels, while naive recency memory is about as effective as more elaborate memory management. The catch is cost: near-identical contexts get re-encoded at every prediction. This turns “streaming TFM” from a benchmarking issue into an architecture/systems issue—reuse, caching, incremental context encoders, and context summaries become the central research levers.  
   **Why you should care:** It identifies a concrete bottleneck for TFMs in streaming settings: context reuse, not just better retrieval.

3. **Farsight: A Database-Native Framework for LLM-Backed Query Processing**  
   **Authors:** Ashwin Gerard Colaco, Sarvesh Pandey, Vishal Chakraborty, Sharad Mehrotra  
   **Venue/source:** arXiv; extended version of a PACMMOD/SIGMOD article  
   **Release date:** December 23, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.38503))  
   Farsight takes the semantic-operator agenda and makes it more database-native. Instead of building a custom engine around `sem_filter`, `sem_map`, and `sem_join`, it represents model-produced attributes as virtual columns over an ordinary SQL engine. For each referenced virtual column, Farsight synthesizes probe queries that ask the underlying DB optimizer which cells could still affect the answer, enriches only those cells, and iterates until the relational answer is fixed. The key claim is losslessness relative to evaluating every needed cell, assuming model outputs stay inside declared domains; the example of resolving a DISTINCT over 361,822 dialogues with 192 model calls is exactly the kind of semantic-query pruning that could shape practical systems.  
   **Why you should care:** It reframes LLM-backed query processing as lazy, domain-typed enrichment plus ordinary SQL optimization.

4. **TASK: Scalable Task-Aware Training Set Selection with Kernels**  
   **Authors:** Youhui Ye, Liang Shi, Lanxin Xiang, Xueying Liu, Feng Guo  
   **Venue/source:** arXiv  
   **Release date:** December 23, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.38090))  
   TASK is a data-selection method with a refreshingly classical core: learn sampling weights from kernel similarities so the selected subset is both representative and diverse for a task. Scalability comes from a landmark-based low-rank kernel approximation, giving linear-time selection at fixed landmark budget. The paper claims consistent top-two performance across budgets and tasks, better rare-class coverage, and candidate-pool scaling beyond 10^8 examples. If the package delivers, this is relevant beyond LLM data curation: it is a reusable abstraction for training-set selection, benchmark subset construction, and possibly context-set construction for retrieval-based ICL.  
   **Why you should care:** It offers a scalable, task-aware alternative to heuristic data selection and could transfer naturally to TFM context retrieval.

5. **When Decodable Grid States Fail to Compose**  
   **Authors:** Zhiyuan Tao  
   **Venue/source:** arXiv  
   **Release date:** December 22, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.37803))  
   This is a clean representation-learning diagnostic: a Transformer can contain the right intermediate state and still fail to use it compositionally. On synthetic grid operations, the model’s output head recovers the correct intermediate grid in 98.2% of trials, while final accuracy on unseen operation pairs is only 43.5%. Feeding the decoded intermediate state back through the input encoder raises final accuracy to 81.9%. The paper separates “information is linearly/decodably present” from “the computation can reuse that information in the right interface,” echoing failures seen in mechanistic interpretability, in-context reasoning, and learned state tracking.  
   **Why you should care:** It is a sharp warning against treating decodability as evidence of reusable algorithmic state.

## Section 2: Venue Watch

- **arXiv Dec. 24 stream — unusually relevant day for Adam’s interests.** The Dec. 24 cs.LG page shows 131 new submissions out of 429 entries; stat.ML shows 14 new submissions; cs.DB shows six new database submissions. The day’s clusters were unusually concentrated in tabular/streaming TFMs, semantic-query processing, representation compositionality, data selection, diffusion/mixture theory, DB provenance, and query compilation. The top five above came mainly from this stream plus missed early-December TFM releases. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **TMLR December 2026: early-to-mid-month stream has shifted toward agents, long context, calibration, and robustness.** The current TMLR page shows December additions including *Themis* for multilingual code reward models, *Geometric Neural Process Fields*, persona-conditioned preference learning, PAC-Bayes derandomization, ordinal regression, concept-alignment probes, emergent misalignment/self-awareness, agentic prompt refinement, edge multimodal compression/MoE/quantization, and tabular preprocessing robustness. This is not a single bounded “issue,” but the visible top-of-page stream is worth tracking because TMLR is now surfacing more agent-evaluation, reward-model, long-context, and reliability work alongside traditional ML theory. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **cs.DB Dec. 24 batch: semantic query processing plus provenance/compilation.** The new database submissions include JITHub, a portable adaptive query-compilation framework for DuckDB/PostgreSQL; Farsight, the semantic virtual-column middleware highlighted above; PRISM for dynamic pricing of vector-retrieval services; and PBench, a benchmark comparing relational provenance systems across capture cost, storage overhead, expressiveness, and downstream utility. This is another sign that “AI-native data systems” is becoming operational: query compilers, semantic columns, retrieval markets, and provenance benchmarks are appearing together rather than as isolated papers. ([arxiv.org](https://arxiv.org/abs/2612.37907))

## Section 3: Emerging Trends

- **TFMs are entering operational regimes.** Recent papers are no longer only about IID batch accuracy. They test streaming contexts, weighted data, intervention rows, multimodal embeddings, BigQuery deployment, open-weight latency frontiers, and uncertainty/calibration.

- **Semantic query processing is converging on database contracts.** Farsight, UniBays, SemMV, ACTIS, OCTOPUS, and similar systems point toward typed semantic columns, cached judgments, statistical audits, and lossless or certified reuse as the core abstractions.

- **Decodability is being demoted as an explanation standard.** Grid-state composition failures, SAE atomic-unit critiques, circuit objective-recovery gaps, and trajectory-level hidden-state analyses all say the same thing: “recoverable information” is not the same as executable mechanism.

- **Synthetic priors are being audited by downstream behavior.** Causilo 1.5, Lattice, TFM stream classification, and recent relational-synthetic-pretraining papers all make synthetic prior design central, but the evaluation target is now transfer, latency, context cost, robustness, and deployment.

- **Prediction-powered and conformal ideas keep spreading into evaluation, auditing, and decisions.** Recent work on prediction-powered corpus mining, online conformal risk control, model-update auditing, and conformal deployment-shift audits suggests statistical validity tooling is becoming infrastructure for agentic and FM systems.

## Section 4: Worth Watching

- **Learning Gaussian Mixture Models using PSD Density Fitting** — Sitan Chen and Alkis Kalavasis give a no-separation algorithm for density evaluation and sampling in general GMMs via PSD optimization and polynomial density-ratio approximation. Worth tracking for probabilistic modeling theory. ([arxiv.org](https://arxiv.org/abs/2612.38154))

- **Distribution-Free Regularity Bounds for Diffusion Models** — Yuan Gao and Yuling Jiao analyze analyticity radii, posterior competition, and local discretization error for diffusion predictors under essentially arbitrary target distributions. This is a useful theory complement to recent diffusion sampling-rate work. ([arxiv.org](https://arxiv.org/abs/2612.37978))

- **JITHub: An Adaptive, Low-Latency, and Portable Query Compilation Framework** — a query compiler that uses runtime statistics while remaining portable across DuckDB and PostgreSQL, with reported speedups on JOB/DSB. Worth suppressing from future repeats if it becomes a PACMMOD/SIGMOD artifact. ([arxiv.org](https://arxiv.org/abs/2612.37907))

- **PBench: Benchmarking Relational Provenance Systems** — a joint benchmark for capture cost, storage overhead, provenance expressiveness, SQL coverage, and downstream utility across GProM, ProvSQL, SQLProv, and SmokedDuck. This could become a standard reference for provenance-backed AI/data-agent systems. ([arxiv.org](https://arxiv.org/abs/2612.39600))

- **ERP-JEPA: A Latent World Model for Planning in Enterprise Software** — releases ERP-200k, pairing enterprise GUI actions with hidden database-state transitions, and uses JEPA-style latent prediction for planning. Especially relevant to enterprise data agents and hidden-state evaluation. ([arxiv.org](https://arxiv.org/abs/2612.38630))

## Section 5: Discord Highlights

**Dec. 24 highlights**

Top papers:
1. **Causilo 1.5 Technical Report** — open-weight TFM update pushing accuracy–runtime frontier.
2. **Rethinking Tabular Foundation Models for Data Stream Classification** — TFMs work well under drift, but context re-encoding is the bottleneck.
3. **Farsight** — semantic operators as virtual columns over ordinary SQL.
4. **TASK** — scalable kernel-based training-set selection up to huge candidate pools.
5. **When Decodable Grid States Fail to Compose** — intermediate states can be decodable yet unusable.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-24","type":"paper","title":"Causilo 1.5 Technical Report","authors_or_org":"Minho Jeong, Jinmo Lee, Yoonseop Choi, Gadisa Firisa, Jaeyoung Jang, Sangjoon Lee, Jongrak Park, Minyong Cho, Dooho Lee, Jaemin Yoo","url":"https://arxiv.org/abs/2612.08668","memory":"Top 5 paper. Covered Causilo 1.5 as material open-weight tabular foundation model update beyond earlier Causilo 1.0: 275M classifier, 277M regressor, synthetic-only pretraining, shared cell processing, row-summary exchanges, column-order invariance, linear-in-feature attention, and TabArena/BeyondArena frontier claims. Suppress arXiv/model-card/HF/blog/social reposts unless model, license, architecture, or evaluation materially changes."}
{"date_delivered":"2026-12-24","type":"paper","title":"Rethinking Tabular Foundation Models for Data Stream Classification","authors_or_org":"Nilesh Verma, Daniel Nowak-Assis, Afonso Lourenço, Albert Bifet, Bernhard Pfahringer, Maroua Bahri, Nick Jin Sean Lim","url":"https://arxiv.org/abs/2610.05352","memory":"Top 5 paper. Covered ICLR 2027 accepted / Dec 23 revised paper on TFMs for streaming classification, memory management, concept drift, delayed labels, and high context re-encoding cost; recency context is as strong as more elaborate memory methods. Suppress arXiv/ICLR/code/social reposts unless streaming-TFM benchmarks or conclusions materially change."}
{"date_delivered":"2026-12-24","type":"paper","title":"Farsight: A Database-Native Framework for LLM-Backed Query Processing","authors_or_org":"Ashwin Gerard Colaco, Sarvesh Pandey, Vishal Chakraborty, Sharad Mehrotra","url":"https://arxiv.org/abs/2612.38503","memory":"Top 5 paper and cs.DB Venue Watch item. Covered Farsight semantic virtual-column middleware over unmodified SQL engines, lazy cell enrichment via probe queries, persistent enriched cells, and lossless answer equivalence assuming declared domains. Suppress arXiv/PACMMOD/SIGMOD/project/code reposts unless system, semantics, or benchmark materially changes."}
{"date_delivered":"2026-12-24","type":"paper","title":"TASK: Scalable Task-Aware Training Set Selection with Kernels","authors_or_org":"Youhui Ye, Liang Shi, Lanxin Xiang, Xueying Liu, Feng Guo","url":"https://arxiv.org/abs/2612.38090","memory":"Top 5 paper. Covered kernel-based task-aware training-set selection with landmark low-rank approximation, representativeness/diversity sampling weights, rare-class coverage, and candidate-pool scaling beyond 1e8 examples. Suppress arXiv/package/code/venue reposts unless algorithm or empirical scope materially expands."}
{"date_delivered":"2026-12-24","type":"paper","title":"When Decodable Grid States Fail to Compose","authors_or_org":"Zhiyuan Tao","url":"https://arxiv.org/abs/2612.37803","memory":"Top 5 paper. Covered representation/compositionality diagnostic showing intermediate grid states are decodable at 98.2% but final composition accuracy is 43.5%; feeding decoded intermediate state back through encoder raises accuracy to 81.9%. Suppress arXiv/code/social/venue reposts unless mechanism, benchmark, or conclusions materially change."}
{"date_delivered":"2026-12-24","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB new-submission stream for December 24 2026","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 24 2026 arXiv streams: 131 new cs.LG submissions out of 429 entries, 14 new stat.ML submissions, and 6 new cs.DB submissions. Themes included tabular/streaming TFMs, semantic query processing, representation compositionality, data selection, diffusion/GMM theory, DB provenance, and query compilation. Suppress repeat broad daily stream summary."}
{"date_delivered":"2026-12-24","type":"proceedings","title":"TMLR December 2026 accepted papers top-of-page update as of December 24","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered current visible December 2026 TMLR stream including Themis robust multilingual code reward models, Geometric Neural Process Fields, persona-conditioned preference learning, PAC-Bayes derandomization, ordinal regression, concept-alignment probes, emergent misalignment/self-awareness, prompt-refinement evaluation, edge multimodal compression/MoE/quantization, and tabular preprocessing robustness. Suppress repeat Dec 24 TMLR snapshot."}
{"date_delivered":"2026-12-24","type":"proceedings","title":"cs.DB December 24 2026 semantic-query/provenance/query-compilation batch","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered bounded Dec 24 cs.DB batch: JITHub adaptive portable query compilation, Farsight LLM-backed query processing, PRISM dynamic pricing for vector retrieval services, INTENT ontology, and PBench relational provenance benchmark. Suppress repeat batch summary; individual Farsight/JITHub/PBench recorded separately."}
{"date_delivered":"2026-12-24","type":"paper","title":"Learning Gaussian Mixture Models using PSD Density Fitting","authors_or_org":"Sitan Chen, Alkis Kalavasis","url":"https://arxiv.org/abs/2612.38154","memory":"Worth Watching. Covered no-separation GMM density-evaluation and sampling algorithm via PSD density fitting, polynomial square-root density-ratio approximation, and log-likelihood optimization. Suppress arXiv/code/venue reposts unless theory or algorithmic scope materially changes."}
{"date_delivered":"2026-12-24","type":"paper","title":"Distribution-Free Regularity Bounds for Diffusion Models","authors_or_org":"Yuan Gao, Yuling Jiao","url":"https://arxiv.org/abs/2612.37978","memory":"Worth Watching. Covered diffusion-theory paper analyzing distribution-free analyticity radii, posterior competition, reverse-SDE/probability-flow ODE regularity, and local discretization errors. Suppress arXiv/venue/social reposts unless theory materially changes."}
{"date_delivered":"2026-12-24","type":"software","title":"JITHub: An Adaptive, Low-Latency, and Portable Query Compilation Framework","authors_or_org":"Pei Mu, Bita Asoodeh, Antonio Barbalace, Anderson Chaves Carniel, Amir Shaikhha","url":"https://arxiv.org/abs/2612.37907","memory":"Worth Watching and cs.DB Venue Watch. Covered portable adaptive query-compilation framework integrated with DuckDB and PostgreSQL, using runtime statistics to optimize compiled code while reducing compilation latency. Suppress arXiv/code/venue reposts unless system or evaluation materially changes."}
{"date_delivered":"2026-12-24","type":"benchmark","title":"PBench - Benchmarking Relational Provenance Systems","authors_or_org":"Pengyuan Li, Davood Rafiei, Boris Glavic","url":"https://arxiv.org/abs/2612.39600","memory":"Worth Watching benchmark. Covered first joint benchmark for relational provenance systems across capture cost, storage overhead, SQL-feature support, provenance expressiveness, and downstream utility, comparing GProM, ProvSQL, SQLProv, and SmokedDuck. Suppress arXiv/code/benchmark/venue reposts unless benchmark materially expands."}
{"date_delivered":"2026-12-24","type":"dataset","title":"ERP-JEPA / ERP-200k: A Latent World Model for Planning in Enterprise Software","authors_or_org":"Ayush Adarsh, Harshit Samrat, Abhay Shukla, Shivam Kumar, Devyesh Tandon, Abhipray Dohane","url":"https://arxiv.org/abs/2612.38630","memory":"Worth Watching. Covered ERP-JEPA and ERP-200k dataset pairing enterprise GUI actions with before/after hidden database states in ERPNext; action-conditioned JEPA latent world model for planning over unseen document types. Suppress arXiv/code/HF/dataset/venue reposts unless dataset, world-model architecture, or evaluation materially expands."}
```