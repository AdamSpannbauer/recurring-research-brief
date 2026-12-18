## Section 1: Top 5 Papers

1. **The Supervision Ladder for Tabular Foundation Models**  
   **Authors:** Tobias Maringgele  
   **Venue/source:** arXiv  
   **Date:** December 17, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.28081))  
   This is a compact but important paper about *what targets tabular foundation models should learn from synthetic simulators*. Instead of treating simulator output as hard labels, it organizes targets along a “supervision ladder,” up to posterior predictive distributions that average over latent variables. The key insight is subtle: less noisy row-level targets do not necessarily reduce the variance of the *table-level* gradient because TFM training averages over query rows. The empirical result is accordingly mixed—richer targets reduce update counts in toy priors, but transfer to 38 real datasets is inconsistent.  
   **Why you should care:** It gives a useful warning against assuming that more Bayesian or simulator-aware synthetic supervision automatically improves tabular FM pretraining.

2. **Multivariate ScoringBench: Benchmarking Multivariate Joint Distributional Regression**  
   **Authors:** Jonas Landsgesell, Pascal Knoll, Tizian Wenzel, Mathias Niepert  
   **Venue/source:** arXiv  
   **Date:** December 16, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.28489))  
   Tabular FMs are increasingly judged by probabilistic predictions, but most evaluations remain univariate. This benchmark targets the missing case: joint prediction for multiple dependent targets, where correct marginals can still miss the dependence structure. The authors screen real multi-target tabular datasets for conditional target dependence and evaluate forecasts using Energy, Variogram, Dawid–Sebastiani, and conditional CRPS scores. Because released TFMs do not natively output joint distributions, they add copula and autoregressive chaining wrappers. The takeaway is both practical and methodological: autoregressive chaining helps, and no single multivariate score is enough.  
   **Why you should care:** It pushes TFM evaluation from “good calibrated marginals” toward genuinely useful joint predictive distributions.

3. **Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion**  
   **Authors:** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz  
   **Venue/source:** arXiv  
   **Date:** December 17, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.29405))  
   This paper turns generalized front-door adjustment into efficient graph algorithms. Pearl’s front-door criterion is sufficient but not necessary; newer generalized criteria identify more cases. The authors reduce the generalized criterion to d-separation, yielding linear-time algorithms to test a candidate set, find a set, and find a minimal set under constraints; they also give polynomial algorithms for minimum-size sets and enumeration with bounded delay. They extend the result to CPDAGs, MAGs, and PAGs, and connect it to a recent complete front-door-formula criterion.  
   **Why you should care:** It makes front-door identification more usable in automated causal discovery and causal-agent tooling.

4. **Agent-Driven Optimization for Semantic Query Plans**  
   **Authors:** Joy Ren, Matthew Russo, Michael Cafarella, Tim Kraska, Samuel Madden  
   **Venue/source:** arXiv / submitted-to-PVLDB technical report  
   **Date:** December 16, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.26961))  
   Semantic query systems increasingly combine relational operators with LLM-powered maps, filters, joins, and aggregates, but their plan spaces are messy: cost, quality, model calls, batching, semantic rewrites, and relational rewrites interact. This paper proposes RAPTOR, an agentic optimizer that explores data and plan performance, writes semantic query plans, and learns tradeoffs. Against MOAR and other baselines, RAPTOR finds better Pareto-frontier plans more often, with lower optimization cost and latency. The key idea is not “LLM as optimizer” alone, but LLM-guided plan search with richer operator-level metrics.  
   **Why you should care:** It is a strong signal that semantic-query optimization is becoming an empirical systems field, not just a prompt-engineering layer.

5. **Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold**  
   **Authors:** Syamantak Kumar, Purnamrita Sarkar, Kevin Tian, Yusong Zhu  
   **Venue/source:** arXiv  
   **Date:** December 17, 2026  
   **Link:** arXiv. ([arxiv.org](https://arxiv.org/abs/2612.29319))  
   The paper studies a sharp Bayesian-computation distinction: latent-cluster recovery in Gaussian mixtures can be statistically impossible at low signal-to-noise ratios, but posterior sampling is still meaningful. The authors give a polynomial-time sampler for a high-dimensional GMM with random component means and Dirichlet mixing weights, even in regimes where clustering fails. The toolkit combines “estimation as preconditioning” with functional inequalities for mixtures and extends to mixtures of linear regressions and related Bayesian models.  
   **Why you should care:** It is a technically strong contribution to scalable Bayesian inference in latent-variable models, with implications beyond mixtures.

## Section 2: Venue Watch

- **arXiv Dec. 18 stream: tabular FMs, semantic databases, Bayesian computation, and vector systems.** The Dec. 18 cs.LG page lists 157 new submissions; stat.ML lists 26 entries for the day; cs.DB lists 13 entries. The most relevant clusters are tabular FM supervision and label-ranking, multivariate probabilistic evaluation, causal/front-door graph algorithms, posterior sampling, semantic-query optimization, privacy-preserving stream joins, GPU graph/vector search, and GQL/path-query theory. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **TMLR December 2026 continues to broaden around post-training, calibration, agents, time series, and conformal methods.** Newly visible top-of-page items include disagreement-informed calibration for post-trained LLMs, a unified view of LLM post-training, grouping loss after recalibration, attention-based online conformal prediction for time series, CausalTensor for panel-data causal effects, speculative decoding analysis, routing-oracle evaluation under stochastic decoding, concept/probe alignment, and several agent and long-context items. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **cs.DB Dec. 18 batch is split between classical DB theory/systems and AI-native execution.** Notable items include privacy-preserving stream joins, expressiveness limits of GQL path patterns, agent-driven semantic-query-plan optimization, ACES for query-engine specialization under assumption contracts, FlowShard for GPU graph-based search, and TIDAL for query-adaptive multi-dataset retrieval in data lakes. ([arxiv.org](https://arxiv.org/list/cs.DB/recent?show=100))

## Section 3: Emerging Trends

- **Tabular FM research is moving from bigger models to “training signal geometry.”** The Supervision Ladder, Multivariate ScoringBench, label-ranking reductions, and ULoC all ask what *kind* of supervision, output object, or causal query a TFM should support, rather than only whether it beats GBDTs on point prediction. ([arxiv.org](https://arxiv.org/abs/2612.28081))

- **Semantic query processing is converging on optimizer, contract, and audit abstractions.** RAPTOR searches semantic plans; ACES makes assumptions explicit as machine-checkable contracts; privacy-preserving stream joins and FlowShard show the adjacent systems layer is also becoming more specialized. ([arxiv.org](https://arxiv.org/abs/2612.26961))

- **Evaluation is shifting from scalar accuracy to distributional, joint, and decision-aware metrics.** Multivariate ScoringBench’s central claim—that correct marginals can hide wrong dependence—is part of a broader move toward evaluating what downstream decisions actually require. ([arxiv.org](https://arxiv.org/abs/2612.28489))

- **Causal automation is becoming algorithmically sharper.** Minimal front-door adjustment algorithms make generalized identification more practical, while ULoC signals continued interest in “single model across Pearl’s ladder” systems. ([arxiv.org](https://arxiv.org/abs/2612.29405))

## Section 4: Worth Watching

- **ULoC: A Sparse Foundation Model for the Unified Ladder of Causation** — an open-weight PFN-style causal model claiming support for graph discovery, prediction, interventions, observational/experimental fusion, and individual counterfactuals in one network. Promising, but treat as early until independently benchmarked. ([arxiv.org](https://arxiv.org/abs/2612.27545))

- **ACES: Specializing Query Engines with AI Agents under Assumption Contracts** — important companion to RAPTOR: instead of only optimizing plans, it makes data assumptions explicit and checkable, then lets coding agents exploit them safely. ([arxiv.org](https://arxiv.org/abs/2612.26905))

- **Training-Free Label Ranking with Tabular Foundation Models** — a clean reduction showing TabPFN/TabICLv2 can do strong label ranking without task-specific training, especially under sparse supervision. ([arxiv.org](https://arxiv.org/abs/2612.27505))

- **Learning a Distribution Can Be Exponentially Easier Than Learning Its Score** — a theory note worth tracking for diffusion-model foundations; it separates the sample complexity of learning a law from learning its score in high dimension. ([arxiv.org](https://arxiv.org/abs/2612.27425))

- **FlowShard** — HPCA 2027 accepted GPU graph-search system attacking candidate-management serialization rather than distance-computation throughput; relevant to vector-search infrastructure. ([arxiv.org](https://arxiv.org/abs/2612.28755))

## Section 5: Discord Highlights

**Dec. 18 brief — top papers**

1. **The Supervision Ladder for Tabular Foundation Models** — synthetic TFM targets are not automatically better when made more Bayesian.  
2. **Multivariate ScoringBench** — evaluates whether TFMs capture joint target dependence, not just marginal calibration.  
3. **Minimal Front-Door Adjustment Sets** — fast algorithms for generalized, complete front-door identification.  
4. **Agent-Driven Optimization for Semantic Query Plans** — RAPTOR uses agents to search semantic-query plan frontiers.  
5. **Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold** — polynomial posterior sampling even when clustering is impossible.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-18","type":"paper","title":"The Supervision Ladder for Tabular Foundation Models","authors_or_org":"Tobias Maringgele","url":"https://arxiv.org/abs/2612.28081","memory":"Top 5 paper. Covered Dec 17 2026 arXiv paper on simulator supervision targets for tabular foundation models, posterior-predictive targets, row-vs-table gradient variance, and mixed transfer to real datasets. Suppress arXiv/code/venue/social reposts unless supervision-ladder theory or empirical conclusions materially change."}
{"date_delivered":"2026-12-18","type":"benchmark","title":"Multivariate ScoringBench: Benchmarking Multivariate Joint Distributional Regression","authors_or_org":"Jonas Landsgesell, Pascal Knoll, Tizian Wenzel, Mathias Niepert","url":"https://arxiv.org/abs/2612.28489","memory":"Top 5 paper/benchmark. Covered Dec 16 2026 arXiv benchmark for joint multivariate distributional regression with tabular foundation models, Energy/Variogram/Dawid-Sebastiani/conditional CRPS scoring, copula and autoregressive chaining wrappers. Suppress arXiv/code/benchmark/venue reposts unless benchmark or scoring framework materially expands."}
{"date_delivered":"2026-12-18","type":"paper","title":"Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion","authors_or_org":"Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz","url":"https://arxiv.org/abs/2612.29405","memory":"Top 5 paper. Covered Dec 17 2026 arXiv paper giving fast algorithms for generalized front-door adjustment sets across DAGs, CPDAGs, MAGs, and PAGs, with minimal/minimum/enumeration results and connection to complete front-door formula criterion. Suppress future arXiv/code/venue reposts unless algorithms or criterion materially change."}
{"date_delivered":"2026-12-18","type":"paper","title":"Agent-Driven Optimization for Semantic Query Plans","authors_or_org":"Joy Ren, Matthew Russo, Michael Cafarella, Tim Kraska, Samuel Madden","url":"https://arxiv.org/abs/2612.26961","memory":"Top 5 paper and cs.DB Venue Watch item. Covered RAPTOR, an agent-driven optimizer for semantic query plans over LLM-powered maps, filters, joins, and aggregates, with cost-quality Pareto improvements over MOAR. Suppress arXiv/PVLDB/code/social reposts unless optimizer, system, or evaluation materially changes."}
{"date_delivered":"2026-12-18","type":"paper","title":"Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold","authors_or_org":"Syamantak Kumar, Purnamrita Sarkar, Kevin Tian, Yusong Zhu","url":"https://arxiv.org/abs/2612.29319","memory":"Top 5 paper. Covered Dec 17 2026 arXiv paper on polynomial-time posterior sampling for high-dimensional Gaussian mixture models even below clustering thresholds, plus toolkit of estimation-as-preconditioning and functional inequalities for mixtures. Suppress future arXiv/code/venue reposts unless posterior-sampling theory or scope materially expands."}
{"date_delivered":"2026-12-18","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB Dec 18 2026 stream snapshot","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 18 2026 arXiv streams: 157 new cs.LG submissions, 26 stat.ML entries, and 13 cs.DB entries; themes included tabular FM supervision/evaluation, Bayesian posterior sampling, generalized front-door algorithms, semantic query optimization, privacy-preserving stream joins, GPU/vector search, and GQL/path-query theory. Suppress repeat daily stream summary."}
{"date_delivered":"2026-12-18","type":"proceedings","title":"TMLR December 2026 accepted papers incremental update as of December 18","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered visible Dec 18 TMLR December stream including DiCal, unified LLM post-training survey, grouping loss after recalibration, online conformal time-series prediction, CausalTensor, speculative decoding, routing oracle under stochastic decoding, probe alignment, agent and long-context items. Suppress repeat Dec 18 TMLR snapshot."}
{"date_delivered":"2026-12-18","type":"paper","title":"ULoC: A Sparse Foundation Model for the Unified Ladder of Causation","authors_or_org":"Max Pagels","url":"https://arxiv.org/abs/2612.27545","memory":"Worth Watching. Covered open-weight sparse prior-data fitted causal foundation model claiming unified support for causal graph discovery, observational prediction, interventions, observational/experimental fusion, and individual counterfactuals over tabular data. Suppress arXiv/Hugging Face/code/social reposts unless model, license, benchmark, or architecture materially changes."}
{"date_delivered":"2026-12-18","type":"paper","title":"ACES: Specializing Query Engines with AI Agents under Assumption Contracts","authors_or_org":"Chenyang Zhang, Baotong Lu, Ruize Tang, Tianzheng Wang, Chen Xu, Qi Chen, Jing Liu","url":"https://arxiv.org/abs/2612.26905","memory":"Worth Watching and cs.DB Venue Watch item. Covered assumption-contract paradigm for agent-specialized query engines, abstract relational assumption model, refinement-based verification, witness-guided optimization, and TPC-H speedup/correctness claims. Suppress arXiv/code/venue reposts unless contract formalism or system evaluation materially changes."}
{"date_delivered":"2026-12-18","type":"paper","title":"Training-Free Label Ranking with Tabular Foundation Models","authors_or_org":"Goran Oreški","url":"https://arxiv.org/abs/2612.27505","memory":"Worth Watching. Covered training-free label-ranking reductions using TabPFN and TabICLv2 as base learners, outperforming classic label-ranking methods especially under sparse supervision. Suppress arXiv/code/venue reposts unless benchmark or conclusions materially change."}
{"date_delivered":"2026-12-18","type":"paper","title":"Learning a Distribution Can Be Exponentially Easier Than Learning Its Score","authors_or_org":"Kundan Baliga","url":"https://arxiv.org/abs/2612.27425","memory":"Worth Watching. Covered high-dimensional theory separating sample complexity of learning a distribution from learning its score, relevant to diffusion-model foundations. Suppress arXiv/venue/social reposts unless theory materially changes."}
{"date_delivered":"2026-12-18","type":"software","title":"FlowShard: Breaking Serialization Bottlenecks in GPU Graph-Based Search","authors_or_org":"Kejing Lu, Yusuke Matsui, Yoshiharu Ishikawa, Chuan Xiao, Jianbin Qin","url":"https://arxiv.org/abs/2612.28755","memory":"Worth Watching and HPCA 2027 item. Covered GPU graph-based ANNS system addressing candidate-management serialization with warp-sharded candidate flow and high-recall speedups. Suppress arXiv/code/HPCA/repost mentions unless system or evaluation materially changes."}
{"date_delivered":"2026-12-18","type":"paper","title":"Privacy-Preserving Stream Joins","authors_or_org":"Kajetan Maliszewski, Ioannis Demertzis, Volker Markl","url":"https://arxiv.org/abs/2612.29270","memory":"Venue Watch / Worth Watching. Covered ICDE 2027 paper defining oblivious stream joins, leakage functions, OBLIWIND, OAPPEND, and privacy-performance tradeoffs for encrypted streaming joins. Suppress arXiv/ICDE/code reposts unless algorithm or evaluation materially changes."}
```