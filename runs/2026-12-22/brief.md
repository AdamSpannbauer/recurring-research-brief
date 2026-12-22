## Section 1: Top 5 Papers

1. **When Does Fine-Tuning Help Tabular Foundation Models?**  
   **Authors:** Justin Eduard Hulha, Alexander Möllers  
   **Venue/source:** arXiv  
   **Release date:** December 18, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.31665))  
   This is a pragmatic but timely study of supervised fine-tuning for modern tabular foundation models. The authors compare eight tabular learners—TabPFNv2, TabPFN-2.5, TabPFN-3, TabPFN-3.5, TabPFN-3.5-Fast, TabICLv2, Mitra, and Mitra-v2—across 55 classification and regression datasets. The key finding is not simply “fine-tuning helps”: it helps unevenly, with clearer gains for older or more permissively licensed models such as Mitra and TabPFNv2, smaller gains for newer TabPFN variants, and occasional regressions. This is useful because the field is now entering a deployment phase where the question is not whether TFMs are good zero-shot, but when costly per-task adaptation is worth it.  
   **Why you should care:** It gives a concrete decision rule: validate fine-tuning dataset-by-dataset rather than assuming ICL-only or SFT-only dominance.

2. **Towards a Universal Causal Reasoner**  
   **Authors:** Qirun Dai, Xiao Liu, Jiawei Zhang, Dylan Zhang, Hao Peng, Chenhao Tan  
   **Venue/source:** NeurIPS 2026 Spotlight / arXiv replacement  
   **Release date:** current NeurIPS 2026 replacement visible December 22, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   The paper introduces **UniCo**, a data-generation framework for training language models on 18 causal query types across Pearl’s causal ladder, translating symbolic causal tasks into code and natural language while filtering shortcut-solvable examples. The reported results are unusually broad: supervised fine-tuning on 66.6K generated instances improves multiple Qwen, OLMo, and Gemma models across in-distribution and held-out causal benchmarks, while RL on UniCo further improves data efficiency. Particularly relevant is the claim that gains transfer to medical, legal, and tabular reasoning with more faithful traces.  
   **Why you should care:** It treats causal reasoning as a trainable cross-format skill rather than a benchmark-only diagnostic, which could influence causal-agent and data-science-agent training pipelines.

3. **UniTra: Learning Unified Transition Representations for Latent World Models**  
   **Authors:** Chensheng Wang, Yunfan Li, Boyun Li, Peng Hu, Yuanbiao Gou, Xi Peng  
   **Venue/source:** arXiv  
   **Release date:** December 18, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.31430))  
   UniTra argues that forward dynamics, inverse dynamics, and backward dynamics expose complementary views of the same transition. The method represents each interaction as a state transition and trains with masked-transition prediction plus cross-formulation consistency, yielding a shared latent transition representation usable for forward prediction, inverse action inference, and backward state inference. This is adjacent to recent JEPA/world-model identifiability work: instead of only asking whether latent states are useful, it asks whether multiple dynamics formulations can regularize toward a common transition geometry.  
   **Why you should care:** It is a clean representation-learning idea for world models that may transfer to causal sequence modeling and agent memory.

4. **GLIM: Towards Generalizable Learning Representation for MILP**  
   **Authors:** Tianxing Yang, Bingzhang Yan, Hua Xu  
   **Venue/source:** arXiv  
   **Release date:** December 19, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.31906))  
   GLIM proposes a general-purpose embedding model for mixed-integer linear programs, trained on roughly 78,000 instances spanning 2,000 problem classes. Each MILP is encoded as a bipartite graph and processed by a hybrid GNN/Perceiver-style architecture that attempts to disentangle problem type, scale, and solving complexity. The authors evaluate on MILP retrieval and solver hyperparameter prediction, including distribution-shifted and MIPLIB settings. This is notable because it pushes “foundation model” thinking into optimization instances rather than natural language, images, or tables.  
   **Why you should care:** If robust, GLIM-style instance embeddings could become reusable infrastructure for learned solvers, optimizer configuration, and data-driven operations research.

5. **Statistical Inference for Differentially Private Decentralized Stochastic Gradient Descent with Random Walk Communication**  
   **Authors:** Yuwen Chen, Chendi Wang, Xintao Xia  
   **Venue/source:** arXiv  
   **Release date:** December 19, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/abs/2612.31823))  
   This paper tackles inference—not just optimization—for decentralized differentially private SGD with random-walk communication. A shared parameter vector visits clients, receives multiple local updates, and is passed to a random neighbor, reducing communication and enabling privacy amplification. The authors establish asymptotic normality, decompose the limiting covariance into effects from local updates, client communication, finite local samples, and privacy noise, then propose an online covariance estimator based on overlapping batch means plus a private finite-sample correction.  
   **Why you should care:** It is the kind of statistical infrastructure needed if federated/decentralized learning is to support valid confidence intervals, not just point estimates.

## Section 2: Venue Watch

**arXiv ML/stat/DB stream, December 22.** The December 22 cs.LG page is unusually large: 950 total entries, with 322 new submissions; stat.ML shows 28 new submissions; cs.DB shows 15 new submissions. The strongest clusters today are tabular foundation model adaptation, latent world-model representations, causal-reasoning training data, MILP/optimization representations, private/decentralized inference, and provenance for model-written database/KG content. This is a high-signal day for Adam’s interests: tabular FMs are moving from model releases to adaptation protocols; data-management work is turning toward provenance and retraction for model-generated facts; and statistical ML is emphasizing inference under privacy, decentralization, and heavy-tailed noise. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

**JMLR Volume 27 newly visible tail, papers 245–250.** Since the previously covered tail through paper 244, JMLR now shows papers 245–250: *Test-Time Augmentation Meets Variational Bayes*; *Efficient Last-Iterate Convergence in Regret Minimization via Adaptive Reward Transformation*; *Almost Sure Convergence Rates and Concentration of Stochastic Approximation and Reinforcement Learning with Markovian Noise*; *Dual Filter: A Transformer-like Inference Architecture for Hidden Markov Models*; *Concentration inequalities for leave-one-out cross-validation*; and *An Error Analysis of Implicit Score Matching-based Diffusion Models*. This is a compact but relevant batch: variational Bayes, regret minimization, stochastic approximation/RL, HMM inference architectures, cross-validation concentration, and diffusion score-matching theory. ([jmlr.org](https://www.jmlr.org/papers/v27/))

**TMLR December stream and holiday break.** The TMLR accepted-papers page continues to show a broad December 2026 stream, with items in agent harnesses, causal panel benchmarks, time-series conformal prediction, spreadsheet/table representations, tabular preprocessing robustness, KV-cache geometry, diffusion inverse problems, scientific interpolation, and post-training calibration. Separately, TMLR’s site notes that new submissions are paused for the annual December break and will reopen on January 4, 2027. That governance detail matters because late-December visible activity will be accepted-paper publication and certification rather than new-submission flow. ([jmlr.org](https://www.jmlr.org/tmlr/papers/?utm_source=openai))

**cs.DB provenance and model-generated data.** Today’s cs.DB batch includes **Loka**, a small but conceptually sharp RDF-star triplestore design for tagging model-generated triples with generating model, confidence, and selection provenance, then retracting generated triples transitively when upstream curated statements are withdrawn. The reported retraction examples include generated-graph agreement with a reference implementation and a real Wikidata-style workload. This fits a broader 2026 database trend: model-generated database/KG content now needs lifecycle semantics, not just generation quality. ([arxiv.org](https://arxiv.org/abs/2612.31408))

## Section 3: Emerging Trends

- **Tabular FM work is shifting from “which model wins?” to “how should we adapt, audit, and deploy?”** Recent items now ask when to fine-tune, how to detect harmful shift, how to quantify uncertainty, how to weight examples, how to use multimodal embeddings, and how to integrate TFMs into SQL engines.

- **Structured-data agents are forcing databases to expose provenance, contracts, and retraction semantics.** Loka, semantic materialized views, proof-carrying claims, semantic query plan optimizers, and agent-native memory stores all point toward database systems that track what model-generated artifacts depend on.

- **Causal learning is moving into data generation and representation pretraining.** UniCo’s causal-reasoning data, interventional/tabular FMs, causal foundation models, and causal representation-learning identifiability results suggest a convergence between causal benchmarks and pretraining objectives.

- **World-model representation learning is becoming multi-view.** UniTra’s forward/inverse/backward consistency, recent JEPA failure analyses, and policy-shift conformal calibration all treat learned dynamics as representations that must support multiple interventions, not just one-step prediction.

- **Statistical inference is reappearing inside ML systems.** Differentially private decentralized SGD inference, prediction-powered inference, conformal audits, fixed-size active inference, and benchmark difficulty measures all reflect pressure to attach uncertainty and validity statements to model-assisted pipelines.

## Section 4: Worth Watching

- **Loka: Provenance for Retracting Model-Generated Triples in an RDF-star Store** — concrete provenance vocabulary and retraction mechanism for model-written knowledge-graph triples; likely relevant to agent memory and data-lake curation. ([arxiv.org](https://arxiv.org/abs/2612.31408))

- **Complex phase retrieval via conditional quantiles** — robust finite-sample phase retrieval without noise-moment assumptions; interesting for heavy-tailed inverse problems and robust score/measurement pipelines. ([arxiv.org](https://arxiv.org/abs/2612.32056))

- **Coconut Tree: Adaptive Branching for Continuous Latent Reasoning** — ICLR 2027 paper proposing adaptive branching for latent reasoning states, with a collision-probability stopping rule and large reported FLOP savings. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **TMLR: CausalTensor** — reproducible empirical benchmark for causal effect estimation with panel data; useful to track if artifacts become widely adopted. ([jmlr.org](https://www.jmlr.org/tmlr/papers/?utm_source=openai))

- **TMLR: Preprocessing Robustness in Heterogeneous Tabular Learning** — potentially useful complement to the tabular-FM fine-tuning/adaptation literature because preprocessing volatility remains under-measured. ([jmlr.org](https://jmlr.org/tmlr/papers/?utm_source=openai))

## Section 5: Discord Highlights

**Dec 22 research brief**

Top papers:
1. **When Does Fine-Tuning Help Tabular Foundation Models?** — Fine-tuning helps TFMs unevenly; validate per model/dataset.
2. **Towards a Universal Causal Reasoner** — UniCo trains LLMs across 18 causal query types with exact causal grounding.
3. **UniTra** — Learns shared transition representations across forward, inverse, and backward dynamics.
4. **GLIM** — A reusable representation backbone for MILP instances across 2,000 problem classes.
5. **DP Decentralized SGD Inference** — Confidence intervals for private random-walk decentralized SGD.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-22","type":"paper","title":"When Does Fine-Tuning Help Tabular Foundation Models?","authors_or_org":"Justin Eduard Hulha, Alexander Möllers","url":"https://arxiv.org/abs/2612.31665","memory":"Top 5 paper. Covered Dec 18 2026 arXiv paper evaluating supervised fine-tuning for TabPFNv2, TabPFN-2.5/3/3.5/3.5-Fast, TabICLv2, Mitra, and Mitra-v2 across 55 datasets; fine-tuning helps unevenly and should be validated per model/dataset. Suppress arXiv/code/venue/social reposts unless benchmark scope, model list, or conclusions materially change."}
{"date_delivered":"2026-12-22","type":"paper","title":"Towards a Universal Causal Reasoner","authors_or_org":"Qirun Dai, Xiao Liu, Jiawei Zhang, Dylan Zhang, Hao Peng, Chenhao Tan","url":"https://arxiv.org/abs/2605.24873","memory":"Top 5 paper. Covered NeurIPS 2026 Spotlight / current replacement introducing UniCo causal data generation over 18 Pearl-ladder query types, exact causal grounding, code/natural-language translation, SFT/RL gains, and transfer to medical/legal/tabular reasoning. Suppress arXiv/NeurIPS/code/data/social reposts unless UniCo dataset, training recipe, or empirical results materially expand."}
{"date_delivered":"2026-12-22","type":"paper","title":"UniTra: Learning Unified Transition Representations for Latent World Models","authors_or_org":"Chensheng Wang, Yunfan Li, Boyun Li, Peng Hu, Yuanbiao Gou, Xi Peng","url":"https://arxiv.org/abs/2612.31430","memory":"Top 5 paper. Covered transition-centric latent world-model representation learning across forward, inverse, and backward dynamics using masked-transition prediction and cross-formulation consistency. Suppress arXiv/code/venue reposts unless objective, theory, or empirical scope materially changes."}
{"date_delivered":"2026-12-22","type":"paper","title":"GLIM: Towards Generalizable Learning Representation for MILP","authors_or_org":"Tianxing Yang, Bingzhang Yan, Hua Xu","url":"https://arxiv.org/abs/2612.31906","memory":"Top 5 paper. Covered general-purpose MILP embedding model trained on ~78k instances across 2000 problem classes, using bipartite graph plus GNN/Perceiver architecture and evaluated on MILP retrieval and solver hyperparameter prediction. Suppress future arXiv/code/venue reposts unless corpus, model, or benchmark materially expands."}
{"date_delivered":"2026-12-22","type":"paper","title":"Statistical Inference for Differentially Private Decentralized Stochastic Gradient Descent with Random Walk Communication","authors_or_org":"Yuwen Chen, Chendi Wang, Xintao Xia","url":"https://arxiv.org/abs/2612.31823","memory":"Top 5 paper. Covered asymptotic normality and covariance estimation for decentralized differentially private SGD with random-walk communication and finite unequal local datasets; includes online covariance estimator and hospital-discharge-data example. Suppress future arXiv/code/venue reposts unless inference guarantees or privacy/communication model materially changes."}
{"date_delivered":"2026-12-22","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB new-submission stream for December 22 2026","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 22 2026 arXiv streams: cs.LG 322 new submissions out of 950 total entries, stat.ML 28 new submissions, cs.DB 15 new submissions; clusters in tabular FM fine-tuning, causal reasoning data, world-model representations, MILP embeddings, private/decentralized inference, and KG provenance. Suppress repeat broad daily stream summary."}
{"date_delivered":"2026-12-22","type":"venue_issue","title":"JMLR Volume 27 papers 245-250 tail as of December 22 2026","authors_or_org":"Journal of Machine Learning Research","url":"https://www.jmlr.org/papers/v27/","memory":"Venue Watch. Covered newly visible JMLR tail after prior post-244 status: Test-Time Augmentation Meets Variational Bayes; adaptive reward transformation for last-iterate regret minimization; stochastic approximation/RL with Markovian noise; Dual Filter for HMMs; leave-one-out CV concentration; implicit score matching diffusion error analysis. Suppress repeat broad tail snapshot; future runs may cover post-250 papers or individual papers if selected."}
{"date_delivered":"2026-12-22","type":"announcement","title":"TMLR annual December break 2026","authors_or_org":"Transactions on Machine Learning Research","url":"https://www.jmlr.org/tmlr/","memory":"Venue Watch governance item. Covered TMLR site note that TMLR is on annual December break and submissions reopen January 4, 2027, while accepted-paper publication stream remains visible. Suppress repeat break-status notes unless reopening policy or schedule changes."}
{"date_delivered":"2026-12-22","type":"paper","title":"Loka: Provenance for Retracting Model-Generated Triples in an RDF-star Store","authors_or_org":"Emma Leonhart","url":"https://arxiv.org/abs/2612.31408","memory":"Worth Watching and cs.DB Venue Watch item. Covered RDF-star provenance vocabulary and store for model-generated triples, including generated flag, generating model, confidence, selection provenance, SPARQL-star querying, and dependency-based transitive retraction. Suppress arXiv/code/checkpoint/corpus/venue reposts unless provenance model or system evaluation materially expands."}
{"date_delivered":"2026-12-22","type":"paper","title":"Complex phase retrieval via conditional quantiles: Finite-sample recovery without noise moments","authors_or_org":"Xiaoqi Huang, Zhanzimo Wu, Yamin Wang, Yibo Yan, Ziliang Shen","url":"https://arxiv.org/abs/2612.32056","memory":"Worth Watching. Covered robust quantile Wirtinger flow for complex phase retrieval under heavy-tailed/asymmetric noise, finite-sample recovery without noise moments, and Cauchy benchmark gains. Suppress future arXiv/code/venue reposts unless theory or empirical scope materially changes."}
{"date_delivered":"2026-12-22","type":"paper","title":"Coconut Tree: Adaptive Branching for Continuous Latent Reasoning","authors_or_org":"Benjamin Patrick Evans, Sumitra Ganesh, Leo Ardon","url":"https://arxiv.org/abs/2612.32386","memory":"Worth Watching. Covered ICLR 2027 paper on adaptive branching for continuous latent reasoning using separately continuable latent trajectories, collision probabilities, and compute-aware stopping. Suppress arXiv/code/ICLR/social reposts unless latent-branching method or evaluation materially expands."}
{"date_delivered":"2026-12-22","type":"benchmark","title":"CausalTensor: A Reproducible Empirical Benchmark for Causal Effect Estimation with Panel Data","authors_or_org":"Arushi Jain, Tianyi Peng; TMLR","url":"https://jmlr.org/tmlr/papers/","memory":"Worth Watching / TMLR December 2026 item. Mentioned as current TMLR benchmark for causal effect estimation with panel data. Suppress TMLR/OpenReview/code reposts unless benchmark materially expands or is selected for deeper coverage."}
{"date_delivered":"2026-12-22","type":"paper","title":"Preprocessing Robustness in Heterogeneous Tabular Learning: Sensitivity and Volatility Indices Across Model Families","authors_or_org":"Louis Le Dain, Alexandre Abraham, Paolo Papotti; TMLR","url":"https://jmlr.org/tmlr/papers/","memory":"Worth Watching / TMLR December 2026 item. Mentioned as tabular preprocessing robustness study across model families, relevant to TFM adaptation and deployment. Suppress TMLR/OpenReview/code/video reposts unless selected for deeper coverage or materially revised."}
```