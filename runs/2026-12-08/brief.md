## Section 1: Top 5 Papers

1. **Robust Experimental Design Should Target Actions, Not Uncertainty**  
   **Authors:** Gavin Kerrigan, Zhuoyue Huang, Tom Rainforth  
   **Venue/source:** arXiv stat.ML / cs.LG  
   **Date:** December 7, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.11038))  
   This is a sharp decision-theoretic reframing of robust experimental design. Instead of asking an experiment to reduce posterior uncertainty under a possibly wrong model, it optimizes data-acquisition and action policies against an adversary over candidate models. The resulting ARED criterion admits a closed-form inner maximization under regularization and supports RKHS-style adversarial misspecification classes. The key idea is that uncertainty is only instrumentally valuable: what matters is whether the eventual action is robust to plausible model error.  
   **Why you should care:** This is directly relevant to adaptive experiments, causal decision systems, and active data acquisition where model misspecification—not posterior variance—is the real failure mode.

2. **Moment-Preserving Score-Smoothed Sequential Tempering for Asymptotically Exact Training-Free Conditional Generation**  
   **Authors:** Zhenyu Yao, Daniel Paulin  
   **Venue/source:** arXiv stat.ML / cs.LG  
   **Date:** December 5, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.08542))  
   This paper attacks a foundational puzzle in diffusion: exact empirical-score minimizers memorize, yet trained models generalize. The authors make score smoothing explicit, tilt it to preserve moments, and sample it with a sequential tempering method rather than training a neural generator. MP-SST reweights particles from a Gaussian mixture over training points and supports conditional generation by continuing the same tempering run under classifier or text-prompt conditioning. The paper claims asymptotic exactness with Metropolis-adjusted moves and competitive conditional generation on CelebA-HQ and ImageNet.  
   **Why you should care:** It offers a rare bridge between diffusion generalization theory, training-free generation, and exact posterior-style sampling.

3. **Settling Pure Differentially Private Covariance Estimation**  
   **Authors:** Tommaso d’Orsi, Gleb Novikov, Walter McKelvie  
   **Venue/source:** arXiv cs.LG / stat.ML; NeurIPS 2026  
   **Date:** December 7, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.11336))  
   The paper gives matching algorithms and information-theoretic lower bounds for pure-DP covariance release under Schatten-p losses. It separates large-sample and moderate-sample regimes, shows where the earlier K-norm mechanism is simultaneously optimal, and supplies a perturb-and-project estimator that is optimal across regimes and norms. The result is especially valuable because covariance estimation is a primitive for private statistics, DP synthetic data, representation auditing, and high-dimensional ML diagnostics.  
   **Why you should care:** This looks like a reference result for pure-DP matrix estimation, with implications for private tabular and representation-learning pipelines.

4. **A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints**  
   **Authors:** Ohad Shamir  
   **Venue/source:** arXiv cs.LG / stat.ML  
   **Date:** December 5, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.08890))  
   Shamir proves a width-independent Rademacher-complexity bound for feedforward networks with Lipschitz activations and weight matrices controlled by operator and Frobenius norms. The bound is notable because it avoids explicit width dependence, handles general coordinatewise Lipschitz activations, and gives a more graceful dependence on depth than many previous norm-based bounds. This is not a flashy empirical result, but it is the sort of clean complexity statement that can shape later generalization arguments.  
   **Why you should care:** It strengthens the theory toolkit for reasoning about overparameterized networks without making width the main explanatory variable.

5. **When Do Balancing Weights Help CATE Estimation?**  
   **Authors:** Kyungjin Sohn, Guanhua Chen  
   **Venue/source:** arXiv stat.ML / cs.LG / stat.ME  
   **Date:** December 4, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.08393))  
   This paper dissects when balancing weights actually improve conditional treatment-effect estimation. Within an RD-learner setup, the authors identify a bias term driven by local weighted treatment imbalance times main-effect error. The empirical message is nuanced: weights can help under limited overlap when treatment follows prognosis and the main-effect learner is imperfect, but benefits shrink with stronger main-effect models such as TabPFN and vanish with the true main effect.  
   **Why you should care:** It gives a concrete mechanism for when “balance” matters in CATE estimation, rather than treating weighting as a generic causal-ML remedy.

## Section 2: Venue Watch

**arXiv stat.ML / cs.LG, December 8 snapshot.** The December 8 stat.ML page shows 74 new entries, with a strong concentration in Bayesian experimental design, causal identifiability, bandits, DP estimation, diffusion/flow theory, high-dimensional learning theory, and evaluation of foundation-model-style workflows. The most relevant cluster is decision-centered experimental design: Rainforth’s group has both multistep-action BED and robust action-targeting design, pushing experimental design away from terminal uncertainty reduction toward policy-relevant loss and misspecification robustness. Other visible threads include causal unit selection under partially specified SCMs, CATE weighting mechanisms, and bandit value-estimation geometry. ([arxiv.org](https://arxiv.org/list/stat.ML/recent?show=100))

**TMLR December 2026 accepted-paper stream.** The current December TMLR page has expanded substantially beyond the opening batch. The stream is broad: tool-using agent composition failures, multivariate time-series forecasting, adaptive off-policy inference under misspecification, entropy mechanisms in on-policy optimization for LLM agents, biomedical encoder geometry, very-long-context systems, transformer subnetwork extraction, spreadsheet representation, DP synthetic-data performance prediction, conformal robustness, KV-cache geometry under quantization, heterogeneous tabular preprocessing robustness, scientific interpolation, and survival-model calibration critique. The useful signal is that TMLR continues to absorb “infrastructure science” papers: robustness audits, calibration, interpretability, data representations, and agent/tool reliability, rather than only new model architectures. ([jmlr.org](https://jmlr.org/tmlr/papers/))

**cs.DB / data-systems stream.** There was no fresh Tuesday cs.DB batch visible on the official arXiv database page, but the recent stream still contains several relevant data-agent and vector-search systems from December 4–7. Newly worth tracking are EdgeVDB for tiny on-device vector search, E8Q for low-bit vector quantization with E8 lattice geometry, and Cost-Gated Semantic Query Plan Arbitration for property-graph databases. The common theme is systems moving from “LLM calls as external services” to calibrated, cost-aware database operators and compact retrieval engines. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

**NeurIPS 2026 live-program activity.** Official NeurIPS blog activity remains centered on the newly announced Sejnowski–Hinton Prize and track/process reflections rather than final best-paper awards. The visible category page also confirms the recent reflections for main track, Evaluations & Datasets, and Position Paper track. Since those broad reflections and the Sejnowski–Hinton Prize were already covered in the prior briefing, the actionable update is mainly “watch but do not duplicate” until stable best-paper/award pages appear. ([blog.neurips.cc](https://blog.neurips.cc/category/2026-conference/?utm_source=openai))

## Section 3: Emerging Trends

- **Experimental design is becoming decision-first.** The strongest new design papers are explicitly about action quality, multistep losses, and robustness to model misspecification, not just information gain or posterior entropy.

- **Tabular/causal evaluation is becoming more mechanism-specific.** The CATE weighting paper and causal nonidentifiability work both emphasize identifying exactly which assumptions or nuisance errors matter, echoing recent tabular-FM reliability and causal-FM calibration work.

- **Database systems are absorbing semantic uncertainty as a first-class cost.** Semantic query systems now talk about gates, arbitration, calibrated dynamic decision models, materialized semantic views, and certified reuse—not just prompt engineering.

- **Exactness and certificates are spreading across generative modeling and evaluation.** MP-SST, SQL equivalence/proof systems, conformal robustness papers, and DP covariance all reflect a demand for calibrated guarantees around models that previously relied on heuristic performance.

- **TMLR is functioning as a continuous “infrastructure venue.”** Recent accepted papers disproportionately cover failure analysis, calibration, interpretability, preprocessing, memory, and agent reliability—useful for spotting maturing subfields before conference award attention.

## Section 4: Worth Watching

- **HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models** — a mathematical architecture for persistent probabilistic latent graph memory across heterogeneous language-model agents. Empirical evidence is still preliminary, but the framework is relevant to agent memory and distributed latent communication. ([arxiv.org](https://arxiv.org/abs/2612.11675))

- **EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG** — an embedded C++ vector database for phones/edge devices with HNSW, BM25, structural/entity signals, and device-to-device replication. Worth suppressing in future because it is a concrete systems artifact. ([arxiv.org](https://arxiv.org/abs/2612.07423))

- **E8Q: Near-Optimal Low-Bit Vector Quantization Leveraging E8 Lattice Geometry for Fast Vector Search** — training-free low-bit directional quantization using E8 lattice roots, with sub-bit support and strong search-performance claims. ([arxiv.org](https://arxiv.org/abs/2612.06162))

- **Cost-Gated Semantic Query Plan Arbitration and Calibrated Dynamic Decision Models for Property-Graph Databases** — open-weight dynamic decision models for property-graph query plan choice, with cost gating to avoid semantic-model latency on OLTP paths. ([arxiv.org](https://arxiv.org/abs/2612.07061))

- **TMLR “Sheet As Token” and “Preprocessing Robustness in Heterogeneous Tabular Learning”** — the former looks relevant to spreadsheet/table representation; the latter to robustness of tabular preprocessing across model families. Both are worth tracking if artifacts or deeper results appear. ([jmlr.org](https://jmlr.org/tmlr/papers/))

## Section 5: Discord Highlights

**Dec 8, 2026 — Research brief highlights**

Top papers:
1. **Robust Experimental Design Should Target Actions, Not Uncertainty** — robust BED should optimize decisions under misspecification, not posterior entropy.
2. **Moment-Preserving Score-Smoothed Sequential Tempering** — training-free, asymptotically exact conditional generation from score-smoothed empirical data.
3. **Settling Pure Differentially Private Covariance Estimation** — matching upper/lower bounds for pure-DP covariance release across Schatten norms.
4. **A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints** — clean width-independent generalization bound for norm-controlled deep nets.
5. **When Do Balancing Weights Help CATE Estimation?** — clarifies when weighting helps CATE learners and when strong main-effect models make it irrelevant.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-08","type":"paper","title":"Robust Experimental Design Should Target Actions, Not Uncertainty","authors_or_org":"Gavin Kerrigan, Zhuoyue Huang, Tom Rainforth","url":"https://arxiv.org/abs/2612.11038","memory":"Top 5 paper. Covered Dec 7 2026 arXiv paper introducing ARED, a decision-theoretic robust experimental design method optimizing actions under adversarial model misspecification rather than uncertainty reduction. Suppress future arXiv/code/venue/social reposts unless adversary classes, guarantees, or empirical scope materially change."}
{"date_delivered":"2026-12-08","type":"paper","title":"Moment-Preserving Score-Smoothed Sequential Tempering for Asymptotically Exact Training-Free Conditional Generation","authors_or_org":"Zhenyu Yao, Daniel Paulin","url":"https://arxiv.org/abs/2612.08542","memory":"Top 5 paper. Covered training-free conditional generation via score-smoothed empirical density, moment-preserving tilt, sequential tempering, maximal-coupling replay, Fisher-Rao gradient-flow view, and conditional generation evidence. Suppress future arXiv/code/venue reposts unless sampler theory or empirical results materially change."}
{"date_delivered":"2026-12-08","type":"paper","title":"Settling Pure Differentially Private Covariance Estimation","authors_or_org":"Tommaso d'Orsi, Gleb Novikov, Walter McKelvie","url":"https://arxiv.org/abs/2612.11336","memory":"Top 5 paper and NeurIPS 2026 item. Covered optimal pure-DP covariance estimation under Schatten-p losses, large/moderate sample regimes, perturb-and-project estimator, K-norm mechanism regime, and matching lower bounds. Suppress arXiv/NeurIPS/code reposts unless rates or assumptions materially change."}
{"date_delivered":"2026-12-08","type":"paper","title":"A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints","authors_or_org":"Ohad Shamir","url":"https://arxiv.org/abs/2612.08890","memory":"Top 5 paper. Covered width-independent Rademacher/sample-complexity bound for deep networks with Lipschitz activations and bounded operator/Frobenius norms, with graceful depth dependence. Suppress future arXiv/venue/social reposts unless theory materially expands."}
{"date_delivered":"2026-12-08","type":"paper","title":"When Do Balancing Weights Help CATE Estimation?","authors_or_org":"Kyungjin Sohn, Guanhua Chen","url":"https://arxiv.org/abs/2612.08393","memory":"Top 5 paper. Covered RD-learner analysis showing balancing weights help CATE estimation when local treatment imbalance interacts with main-effect error; benefits shrink with strong main-effect learners such as TabPFN and vanish with true main effects. Suppress future arXiv/code/venue reposts unless CATE theory or empirical scope materially changes."}
{"date_delivered":"2026-12-08","type":"proceedings","title":"arXiv stat.ML / cs.LG December 8 2026 new-submission stream snapshot","authors_or_org":"arXiv stat.ML and cs.LG","url":"https://arxiv.org/list/stat.ML/recent?show=100","memory":"Venue Watch. Covered Dec 8 2026 stat.ML/cs.LG stream, especially Bayesian experimental design, robust design, causal identifiability, CATE weighting, DP covariance, diffusion/flow theory, bandits, and high-dimensional learning theory. Suppress repeat broad daily stream summary."}
{"date_delivered":"2026-12-08","type":"proceedings","title":"TMLR December 2026 accepted papers incremental update as of December 8","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered Dec 8 visible December TMLR stream additions including agent composition tax, adaptive off-policy inference, EPO, InfiniteHiP, subnetwork extraction, Sheet As Token, DP synthetic-data performance-change prediction, conformal robustness, KV-cache geometry, heterogeneous tabular preprocessing robustness, scientific interpolation, and survival calibration critique. Suppress repeat Dec 8 TMLR snapshot."}
{"date_delivered":"2026-12-08","type":"proceedings","title":"cs.DB early-December semantic query and vector-search stream snapshot as of December 8","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/recent?show=100","memory":"Venue Watch. Covered recent cs.DB stream around Dec 4-7 with EdgeVDB, Cost-Gated Semantic Query Plan Arbitration, CohesER, Vector Joins, E8Q, SemMV, and related semantic-query/vector-search systems. Suppress repeat broad stream summary."}
{"date_delivered":"2026-12-08","type":"paper","title":"HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models","authors_or_org":"Omer Haq","url":"https://arxiv.org/abs/2612.11675","memory":"Worth Watching. Covered architectural/mathematical preprint on persistent probabilistic latent graph memory for cooperative multi-agent LMs, Bayesian filtering, variational learning, and collective adaptation; empirical evidence still preliminary. Suppress arXiv/repost mentions unless system or experiments materially expand."}
{"date_delivered":"2026-12-08","type":"software","title":"EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG","authors_or_org":"Jigyansha Jeevan Rout, Amlan Anurag","url":"https://arxiv.org/abs/2612.07423","memory":"Worth Watching. Covered embedded C++17 vector database for on-device RAG with HNSW, BM25, entity graph, replication, Android evaluation, and low-memory diverse-neighbor HNSW construction. Suppress arXiv/GitHub/venue reposts unless system or benchmarks materially change."}
{"date_delivered":"2026-12-08","type":"software","title":"E8Q: Near-Optimal Low-Bit Vector Quantization Leveraging E8 Lattice Geometry for Fast Vector Search","authors_or_org":"Shuhang Lu, Yitong Song, Pengcheng Zhang, Minghui Jiang, Jianliang Xu, Xuanhe Zhou, Fan Wu","url":"https://arxiv.org/abs/2612.06162","memory":"Worth Watching. Covered E8-lattice low-bit directional quantizer for vector search with training-free 1-bit codebook, sub-bit compression, unbiased distance estimates, FastScan variant, and recall/throughput claims. Suppress arXiv/code/venue repeats unless quantizer or evaluation materially changes."}
{"date_delivered":"2026-12-08","type":"paper","title":"Cost-Gated Semantic Query Plan Arbitration and Calibrated Dynamic Decision Models for Property-Graph Databases","authors_or_org":"Madhulatha Mandarapu, Sandeep Kunkunuru","url":"https://arxiv.org/abs/2612.07061","memory":"Worth Watching. Covered compact dynamic decision models and cost gating for property-graph database plan arbitration, open weights/benchmarks, calibration, LoRA hot-swap, abstention, and OLTP latency gating. Suppress future arXiv/HF/venue reposts unless system, benchmarks, or guarantees materially expand."}
{"date_delivered":"2026-12-08","type":"paper","title":"Sheet As Token: A Graph-Enhanced Representation for Multi-Sheet Spreadsheet Understanding","authors_or_org":"Yuhang Yao, Yiming Lei, Chunhui Wang, Depei Zhu, Yujia Zhang, Yiqi Wang, Bo Guan, Zhuonan Hao, Tianyu Shi; TMLR","url":"https://jmlr.org/tmlr/papers/","memory":"Worth Watching TMLR December 2026 item. Mentioned as spreadsheet/table representation work using graph-enhanced sheet tokens; details not deeply covered. Suppress TMLR/OpenReview/code repeats unless selected for deeper coverage or materially revised."}
{"date_delivered":"2026-12-08","type":"paper","title":"Preprocessing Robustness in Heterogeneous Tabular Learning: Sensitivity and Volatility Indices Across Model Families","authors_or_org":"Louis Le Dain, Alexandre Abraham, Paolo Papotti; TMLR","url":"https://jmlr.org/tmlr/papers/","memory":"Worth Watching TMLR December 2026 item. Mentioned as tabular preprocessing robustness study across model families with sensitivity and volatility indices. Suppress TMLR/OpenReview/code/video repeats unless selected for Top 5 or materially revised."}
```