## Section 1: Top 5 Papers

1. **TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models**  
   **Authors:** Haotian Gu, Hao Liu, Jiaying Ma, Jingjun Wang, Hanqing Zhang, Haolong Xiang, Wei Wang, Wenwen Gong  
   **Venue/source:** arXiv; accepted to **KDD 2027 Research Track**  
   **Release date:** November 30, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** TabDivER targets a now-central bottleneck in in-context tabular foundation models: the support/context set. Retrieval-augmented TFMs can overfit to homogeneous neighbors, while non-retrieval models ingest noisy full contexts. TabDivER builds a geometry-preserving retrieval space, indexes candidates, and reranks them with a tabular diversity-adaptive component that trades query similarity against context diversity. Experiments span four TFMs and three benchmarks—CC18, CTR23, and Reg_num—and report consistent gains for classification and regression. The paper matters because “context construction” is becoming as important as model architecture for tabular FMs.  
   **Why you should care:** This is a concrete step toward treating tabular ICL as an information-retrieval and experimental-design problem, not just a larger-transformer problem.

2. **ACTIS: Adaptive Cascade Tuning for Semantic Filters with Statistical Guarantees**  
   **Authors:** Neil Marchant, Renata Borovica-Gajic, Benjamin Rubinstein, Olga Ohrimenko  
   **Venue/source:** arXiv / cs.DB  
   **Release date:** November 30, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.DB/new))  
   **Summary:** ACTIS studies semantic database filters that use cheap proxies plus expensive LLM oracles. The authors audit existing tuning procedures and find that some methods are “certified unsound” on many benchmarks, missing precision/recall targets by large margins. ACTIS instead uses anytime-valid tests, finite-sample safeguards, fixed-sequence threshold search, variance-minimizing importance sampling, and value-of-information stopping. Across 42 benchmarks, it matches or beats the sound baseline on 39 and reduces oracle calls by up to 5.1×. This is exactly the kind of statistical machinery semantic operators need before they can become database primitives.  
   **Why you should care:** It connects semantic-query systems to sequential inference, not just heuristic LLM cost reduction.

3. **RedMem-Store: Characterizing and Optimizing Storage Engine for LLM User Memory at Production Scale**  
   **Authors:** Bing Tian, Xiao Chen, Haikun Liu, Rui Ma, Yiping Sun, Jinwei Zhang, Xiangrui Yang, Zhuohui Duan, Lipeng Liang, Fengjun Zhang, Yue Chen, Xiaocheng Zhong, Zhiyong Wang, Xiaofei Liao  
   **Venue/source:** arXiv / cs.DB  
   **Release date:** November 30, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.DB/new))  
   **Summary:** RedMem-Store is a production-scale storage engine for LLM user memory at RedNote, reportedly serving 400 million users. The core abstraction is a virtual collection: logical per-user isolation over physically shared storage, avoiding both per-user fixed overhead and global-index I/O explosion. The system adds access-aware layout, batched in-place updates, and hybrid retrieval over vectors and keywords; the authors report roughly 1ms P99 query latency independent of user count, large latency gains over Qdrant/Milvus, and over 90% hardware-cost reduction. This is a rare production paper on memory as a data-system workload rather than an agent prompt trick.  
   **Why you should care:** Agent memory is becoming a storage-engine problem with skew, isolation, update, and hybrid-retrieval constraints.

4. **Learning Sufficient Extensions of Linear Causal Abstractions**  
   **Authors:** Riccardo Massidda, Davide Bacciu, Sara Magliacane  
   **Venue/source:** arXiv  
   **Release date:** November 30, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** This paper asks how to learn high-level causal abstractions from low-level linear additive-noise models when there is no high-level data and only part of the abstract variable set is known. The key notion is a **minimal sufficient extension**: add just enough abstract variables to ensure causal sufficiency without redundant abstraction. The RSE algorithm enumerates these extensions, and dataRSE recovers an extension and abstraction function from low-level samples under a non-collinearity condition. It is a clean contribution to causal representation learning because it treats abstraction failure as missing causal state, not merely representation error.  
   **Why you should care:** It gives a formal route from low-level learned systems to causally sufficient higher-level variables.

5. **Universal scaling law**  
   **Authors:** Zhiqi Bu, Junlin Han, Zeyuan Allen-Zhu, Ashok Cutkosky, Aaron Defazio, Mike Lewis, Lin Xiao  
   **Venue/source:** arXiv  
   **Release date:** November 30, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** Most scaling-law work models endpoint loss; this paper argues for a more general description of **any-time, any-scale trajectories** of losses, evaluation metrics, and parameter norms across LLMs and multimodal LMs. The framework combines endpoint scaling, convex optimization theory, and an “enhanced collapse transformation,” with validation across architectures, optimizers, training hyperparameters, compute regimes, and modalities. The title is audacious, and the details need scrutiny, but the target is important: predicting training dynamics, not just final checkpoints.  
   **Why you should care:** If robust, this would improve experiment planning, early stopping, and compute allocation for foundation-model training.

## Section 2: Venue Watch

- **arXiv November 30, 2026 ML/stat/DB stream.** The cs.LG new page shows 218 new submissions out of 635 total entries; stat.ML shows 16 new submissions out of 79; cs.DB shows seven new database submissions out of 18. The day is unusually aligned with Adam’s interests: tabular-context retrieval, semantic-query guarantees, agent memory stores, causal abstraction, scaling laws, world-model representation geometry, Bayesian active clustering, and model-evaluation e-processes. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **cs.DB: semantic filters and agentic data-system reliability.** The database batch is especially strong. In addition to ACTIS, **Falcon** offers predicate-aware semantic filtering with information-guided sampling and additive-F1 certification, while **Reliable Agentic Data Systems** frames data-agent reliability as obligations, evidence, freshness, lineage, and deterministic guardrails rather than model-level trust. The batch also includes **Relational-Vector Databases with Schema-Structured Embeddings**, **RedMem-Store**, **Beyond the Bulk-Load Honeymoon** for learned-index longitudinal benchmarking, and **SURF** for substring-filtered ANN search. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **TMLR November stream: no materially new top-of-page change since the last covered snapshot.** The currently visible top entries still begin with items already surfaced in the November 27 briefing—IRL-GAD, small-sample HPO via design of experiments, Min-p/Max Exaggeration, and consecutive preferential Bayesian optimization—so I am not repeating the batch here. ([jmlr.org](https://jmlr.org/tmlr/papers/))

## Section 3: Emerging Trends

- **Tabular FM progress is shifting from “bigger model” to “better context.”** TabDivER, recent PFN shift-detection work, weighted TFMs, and context-compression papers all point to a common message: the support set is a statistical object that needs retrieval, diversity, calibration, and sometimes uncertainty quantification.

- **Semantic databases are converging on statistical certification.** ACTIS, Falcon, Semantic Views/SemReuse-style caching, and run-to-run semantic-query variance papers all treat LLM calls as noisy measurements that require finite-sample auditing, not deterministic operators.

- **Agent memory is leaving the prompt and entering the storage layer.** RedMem-Store, prior Chronos/Zeta-Lite/Git4Data/PolyMemDB-style work, and today’s reliable-agentic-data-systems agenda show a move toward persistence, indexing, update semantics, deletion, freshness, and lineage.

- **Causal representation learning is becoming more constructive.** The causal abstraction paper fits a recent pattern: rather than merely asking whether a representation is identifiable, papers now propose algorithms that add variables, choose abstractions, or repair learned representations to satisfy causal sufficiency.

- **Scaling laws are broadening from endpoints to trajectories and system observables.** The “Universal scaling law” paper joins recent work on tabular-FM scaling, diffusion scaling, reward optimization scaling, and data-mixture scaling in emphasizing dynamic curves, not just final losses.

## Section 4: Worth Watching

- **Falcon: Fast, Lightweight, and Robust Cascade for Oracle-Efficient Semantic Filtering.** A complementary semantic-filter cascade to ACTIS, using LLM-derived priors, information-guided sampling, and certified additive-F1 budgets; worth suppressing as a distinct artifact from ACTIS. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **TRAIL-UKB: a sparse-autoencoder atlas of disease-trajectory transformer representations.** A privacy-screened SAE feature-card resource for a Delphi-2M-like disease-event transformer trained on UK Biobank ICD-10 trajectories; notable for combining feature cards, genotype associations, counterfactual sensitivity, and decoder-direction steering. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Fast Weights Recurrent Transformer.** Replaces FIFO sliding-window KV-cache updates with sparse, content-dependent refinement of a fixed-size memory; early evidence suggests gains on FineWeb and associative-recall settings. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Relational-Vector Databases with Schema-Structured Embeddings.** Introduces embeddings whose coordinate blocks encode semantic facets and abstraction levels, enabling semantic filtering, joins, grouping, and aggregation over learned schema structure. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **Beyond the Bulk-Load Honeymoon.** A useful benchmark protocol for learned indexes under sustained workloads; it shows several learned indexes lose substantial throughput over time, changing rankings relative to one-shot bulk-load evaluation. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

## Section 5: Discord Highlights

**Nov 30 brief — highlights**

1. **TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models** — context retrieval for TFMs becomes diversity-aware and KDD-grade.  
2. **ACTIS: Adaptive Cascade Tuning for Semantic Filters with Statistical Guarantees** — semantic DB cascades get anytime-valid precision/recall tuning.  
3. **RedMem-Store** — production LLM memory store for 400M users, with virtual per-user collections.  
4. **Learning Sufficient Extensions of Linear Causal Abstractions** — repairs causal abstractions by adding minimal sufficient variables.  
5. **Universal scaling law** — ambitious framework for full training trajectories, not just endpoint loss.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-11-30","type":"paper","title":"TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models","authors_or_org":"Haotian Gu, Hao Liu, Jiaying Ma, Jingjun Wang, Hanqing Zhang, Haolong Xiang, Wei Wang, Wenwen Gong","url":"https://arxiv.org/abs/2611.37302","memory":"Top 5 paper. Covered KDD 2027 Research Track paper on diversity-enhanced retrieval for in-context tabular foundation models: geometry-preserving retrieval space, efficient candidate index, diversity-adaptive reranking, four TFMs and CC18/CTR23/Reg_num experiments. Suppress arXiv/code/KDD/repost versions unless context-selection method or benchmarks materially expand."}
{"date_delivered":"2026-11-30","type":"paper","title":"ACTIS: Adaptive Cascade Tuning for Semantic Filters with Statistical Guarantees","authors_or_org":"Neil Marchant, Renata Borovica-Gajic, Benjamin Rubinstein, Olga Ohrimenko","url":"https://arxiv.org/abs/2611.35595","memory":"Top 5 paper and cs.DB Venue Watch item. Covered adaptive semantic-filter cascade tuning with anytime-valid tests, finite-sample safeguards, threshold search, importance sampling, value-of-information stopping, and audit of unsound existing methods. Suppress arXiv/code/venue reposts unless guarantees, system, or benchmarks materially change."}
{"date_delivered":"2026-11-30","type":"paper","title":"RedMem-Store: Characterizing and Optimizing Storage Engine for LLM User Memory at Production Scale","authors_or_org":"Bing Tian, Xiao Chen, Haikun Liu, Rui Ma, Yiping Sun, Jinwei Zhang, Xiangrui Yang, Zhuohui Duan, Lipeng Liang, Fengjun Zhang, Yue Chen, Xiaocheng Zhong, Zhiyong Wang, Xiaofei Liao","url":"https://arxiv.org/abs/2611.35522","memory":"Top 5 paper and cs.DB Venue Watch item. Covered production-scale RedNote LLM user-memory storage engine with virtual collections, active-user layout, batched in-place updates, hybrid retrieval, 400M-user deployment, ~1ms P99 and large hardware-cost reductions. Suppress arXiv/code/venue/social repeats unless production evidence, architecture, or benchmarks materially change."}
{"date_delivered":"2026-11-30","type":"paper","title":"Learning Sufficient Extensions of Linear Causal Abstractions","authors_or_org":"Riccardo Massidda, Davide Bacciu, Sara Magliacane","url":"https://arxiv.org/abs/2611.37190","memory":"Top 5 paper. Covered causal abstraction from low-level linear additive-noise models without high-level data, minimal sufficient extensions, RSE exact enumeration, dataRSE recovery under non-collinearity, and abstract causal effect estimation. Suppress arXiv/code/venue reposts unless identifiability, algorithm, or empirical scope materially expands."}
{"date_delivered":"2026-11-30","type":"paper","title":"Universal scaling law","authors_or_org":"Zhiqi Bu, Junlin Han, Zeyuan Allen-Zhu, Ashok Cutkosky, Aaron Defazio, Mike Lewis, Lin Xiao","url":"https://arxiv.org/abs/2611.35517","memory":"Top 5 paper. Covered proposed any-time/any-scale scaling law for LLM and multimodal LM training trajectories, including losses, metrics, and parameter norms, integrating endpoint scaling laws, convex optimization theory, and collapse transformation. Suppress arXiv/code/social/venue reposts unless scaling framework or validation materially changes."}
{"date_delivered":"2026-11-30","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB new-submission stream for November 30 2026","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Nov 30 2026 streams: cs.LG 218 new submissions out of 635 entries, stat.ML 16 new out of 79, cs.DB 7 new out of 18; themes in tabular context retrieval, semantic-query guarantees, agent memory stores, causal abstraction, scaling laws, world-model representation geometry, Bayesian active clustering, and model-evaluation e-processes. Suppress repeat daily stream summary."}
{"date_delivered":"2026-11-30","type":"proceedings","title":"cs.DB November 30 2026 semantic database and agentic data systems batch","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered bounded cs.DB batch with Relational-Vector Databases / Schema-Structured Embeddings, RedMem-Store, ACTIS, Falcon, learned-index longitudinal benchmarking, Reliable Agentic Data Systems, and SURF substring-filtered ANN. Suppress repeat broad batch summary; cover individual papers only if selected or materially updated."}
{"date_delivered":"2026-11-30","type":"paper","title":"Falcon: Fast, Lightweight, and Robust Cascade for Oracle-Efficient Semantic Filtering","authors_or_org":"Zepeng Liu, Hai Lan, Yiming Shi, Sheng Wang, Zhifeng Bao","url":"https://arxiv.org/abs/2611.36385","memory":"Worth Watching. Covered semantic-filter cascade using predicate-aware semantic vectors, information-guided sampling under rare positives, lightweight multi-view proxy, and certified additive-F1 budget. Suppress arXiv/code/venue reposts unless cascade method, guarantees, or benchmarks materially expand."}
{"date_delivered":"2026-11-30","type":"resource","title":"TRAIL-UKB: A sparse-autoencoder atlas of disease-trajectory transformer representations","authors_or_org":"Mátyás Antal, Nara Csutora, Márk Morosi, Tamás Nagy, Gabriella Juhász, Péter Antal, András Gézsi","url":"https://arxiv.org/abs/2611.34984","memory":"Worth Watching resource. Covered SAE feature atlas for Delphi-2M-inspired disease-trajectory transformer trained on UK Biobank ICD-10 events, with feature cards, genotype associations, counterfactual sensitivity, decoder-direction steering, and TRD case study. Suppress arXiv/resource/code/social repeats unless atlas or privacy-screened release materially expands."}
{"date_delivered":"2026-11-30","type":"paper","title":"Fast Weights Recurrent Transformer","authors_or_org":"Ivan Anokhin, Daria Yasafova, Tianyu Zhao, Irina Rish, Sebastian Risi","url":"https://arxiv.org/abs/2611.36210","memory":"Worth Watching. Covered NeurIPS 2026 LCFM workshop paper replacing FIFO sliding-window KV-cache updates with sparse content-dependent gated refinement of fixed-size KV memory; FineWeb and associative-recall evidence. Suppress arXiv/code/workshop reposts unless architecture or empirical scope materially changes."}
{"date_delivered":"2026-11-30","type":"paper","title":"Toward Relational-Vector Databases with Schema-Structured Embeddings","authors_or_org":"Abolfazl Asudeh, Mohsen Dehghankar, Mahdi Erfanian","url":"https://arxiv.org/abs/2611.35438","memory":"Worth Watching and cs.DB Venue Watch item. Covered relational-vector database model where schema-structured embeddings encode semantic facets and abstraction levels, enabling semantic filtering, ranking, joins, grouping, aggregation, and schema compatibility via alignment. Suppress arXiv/venue/repost mentions unless formalism, indexing, or evaluation materially expands."}
{"date_delivered":"2026-11-30","type":"benchmark","title":"Beyond the Bulk-Load Honeymoon: Longitudinal Benchmarking of Learned Indexes Under Sustained Storage Workloads","authors_or_org":"Emmilly Immaculate Namuganga, Laurent Bindschaedler","url":"https://arxiv.org/abs/2611.36532","memory":"Worth Watching benchmark/protocol. Covered longitudinal learned-index benchmarking showing bulk-load-only averages can hide throughput decay, tail-latency growth, memory growth, and rank reversals versus conventional indexes. Suppress arXiv/code/venue repeats unless benchmark protocol or results materially expand."}
```