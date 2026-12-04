## Section 1: Top 5 Papers

1. **EpICL: Epistemic Tabular Foundation Models for Full Bayesian Inference**  
   **Authors:** Sacha Braun, Michael I. Jordan, Francis Bach, David Holzmüller  
   **Venue/source:** arXiv stat.ML/cs.LG  
   **Release date:** December 4, 2026  
   **Link:** arXiv:2612.04473.  
   EpICL is probably the most directly relevant item this cycle: it turns tabular foundation models from posterior-mean predictors into approximate posterior objects. The paper argues that current TFMs give point predictions for \(P_{Y|X}\) but not epistemic uncertainty over that conditional law; EpICL adds a warped Student-t process head, optional latent-variable modeling, and a copula-coupling route for transferring posterior behavior to new TFMs. The reported downstream gains include active learning, narrower ATE intervals at matched coverage, and Bayes-risk estimation. This is a serious attempt to make TFMs usable for decision-theoretic and inferential workflows, not just leaderboard prediction. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Why you should care:** If the claims hold, EpICL is a plausible bridge between TabPFN-style ICL and Bayesian workflow / causal uncertainty.

2. **FirePFN: Fast In-Context Representation Encoding For Scaling Tabular PFNs**  
   **Authors:** Felix Koch, Sasa Mladenovic, Marius Lindauer, Benjamin Tischler, Marcel Wever  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 4, 2026  
   **Link:** arXiv:2612.05628.  
   FirePFN targets the biggest practical weakness of tabular PFNs: row-wise quadratic scaling. The paper claims the first state-of-the-art open-source TFM with linear scaling in the number of training rows, pretrained only on synthetic data, competitive with TabICLv2 / LightPFN, and on the Pareto front across TabArena, TALENT, BeyondArena, and RamanBench. The headline is that it can run inference on more than 10 million training rows in about a minute and supports datasets up to 450M rows. Even if some benchmark claims need independent confirmation, this is an important systems/architecture move for TFMs. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Why you should care:** Scaling the context set without destroying accuracy is now a central TFM research axis; FirePFN is a concrete new design point.

3. **Multivariate Time Series Causal Foundation Model with In-Context Learning**  
   **Authors:** Mehmet Yigit Balik, Pekka Marttinen, Harri Lähdesmäki  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 4, 2026  
   **Link:** arXiv:2612.05159.  
   MTS-CFM extends PFN-style synthetic-prior learning to dynamic treatment regimes: given an individual history, related trajectories, and a planned treatment sequence, it forecasts all covariates and outcomes over a multistep horizon in one forward pass. The model is trained entirely on synthetic temporal structural causal models with explicit treatment assignment, and the authors position it as a causal forecasting alternative to per-dataset training. The key design choice is multivariate rollout under interventions, not just scalar potential-outcome prediction. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Why you should care:** This is another signal that causal PFNs are moving from static ATE toy settings toward dynamic, treatment-policy, longitudinal inference.

4. **Beyond Eigenfunctions: Divergence Principal Functions for Representation Learning**  
   **Authors:** Ritabrata Ray, Sahil Dharod, Burak Varıcı, Nicholas M. Boffi, Pradeep Ravikumar  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 4, 2026  
   **Link:** arXiv:2612.05914.  
   This is a clean theory paper on representation geometry. The authors start from the now-common view that contrastive learning estimates a PMI-like affinity whose spectral factorization yields useful eigenfunctions, then ask what happens when the learning objective is not squared error: InfoNCE, KL, JS/NCE, Brier, Hellinger, and ratio-fitting losses all induce different local geometries. They introduce “divergence principal functions” as the loss-consistent analogue of eigenfunctions, recovering the spectral case only as a special squared-error geometry. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Why you should care:** It gives a principled vocabulary for when spectral / kernel intuitions about SSL representations are appropriate—and when the objective changes the representation target.

5. **SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference**  
   **Authors:** Giulia Foroni, Olivier Humbert, Marco Lorenzi  
   **Venue/source:** arXiv cs.LG/q-bio.QM/stat.ME  
   **Release date:** December 4, 2026  
   **Link:** arXiv:2612.05696.  
   SVIPE proposes a reliability wrapper for LLM-assisted prior elicitation. Instead of trusting generated prior knowledge, it uses a querying agent, expert agent, and verifier agent; claims must pass a calibrated evidence threshold before changing the prior. The paper claims finite termination, monotone improvement of the elicitation objective, sample-complexity reduction relative to uninformative priors, and robustness to erroneous inputs, with survival-analysis experiments in oncology and cardiovascular disease. This fits a growing pattern: use LLMs for scientific/Bayesian knowledge extraction only behind explicit verification contracts. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Why you should care:** It is a useful template for combining LLM knowledge with Bayesian inference without silently importing unverifiable priors.

## Section 2: Venue Watch

- **arXiv December 4, 2026 streams.** The day’s arXiv snapshot is unusually relevant: cs.LG lists 114 new submissions among 368 entries, stat.ML lists 11 new submissions among 51 entries, and cs.DB lists 12 new submissions among 23 entries. The ML stream is heavy on tabular/PFN scaling, causal foundation models, Bayesian workflows, representation-learning theory, time-series foundation model editing, agent memory benchmarks, and scientific foundation models; the DB stream clusters around semantic query processing, SQL rewriting, vector/multi-vector retrieval, and AI-assisted database modernization. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **TMLR December 2026 opening batch.** TMLR’s visible December additions are broad rather than centered on tabular data: multimodal sparsity, polynomial-network verification, reasoning for autoregressive image generation, LoRA-vs-full-finetuning persona transplant, Adam/SGD language-model training effects, stochastic majority vote, neural ODE verification, future-policy approximation for offline RL in LLM reasoning, exponential-family membership inference, and STeP for scientific video inverse problems. The most Adam-relevant signals are the continued emphasis on verification, membership inference, PEFT/post-training behavior, and scientific inverse problems. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **cs.DB December 4 batch.** Two systems stand out. **ReGenSQL** combines genetic improvement with retrieval-augmented LLM guidance and Calcite-verified rewrite rules, reporting substantial latency reductions over TPC-H/DSB/JOB. **MARS** serves multi-vector retrieval with fine-grained filtering from CPUs and SSDs, reporting high-recall throughput gains and large DRAM reductions relative to in-memory baselines and PLAID. These continue the theme that “semantic” or embedding-heavy data systems are becoming storage/optimizer problems, not just model problems. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

## Section 3: Emerging Trends

- **Tabular foundation models are splitting into three research programs:** scalable inference (**FirePFN**), posterior/inferential semantics (**EpICL**), and deployment/SQL integration from earlier BigQuery-style work. This looks like maturation from “TFM beats XGBoost” into systems, uncertainty, and decision support.

- **Synthetic-prior causal models are becoming dynamic.** MTS-CFM adds time-varying confounding, planned treatment sequences, and multivariate covariate rollout to the PFN/causal-FM agenda—closer to policy evaluation and clinical/economic longitudinal settings.

- **Representation learning theory is becoming objective-specific.** Divergence principal functions are part of a larger trend away from generic “the representation” language toward objective-induced geometry: the loss defines which low-rank structure is even being estimated.

- **LLM-assisted science is converging on verifier patterns.** SVIPE, recent semantic-query certification work, and SQL proof/validation systems all point to a design pattern: use LLMs to propose, but require calibrated, executable, or statistical verification before committing state.

- **Vector and semantic data systems are moving down-stack.** MARS, ReGenSQL, and semantic-query reuse/cascade papers from recent briefs suggest optimization is migrating into storage layout, cost modeling, proof obligations, and cache/index design.

## Section 4: Worth Watching

- **MARS: Multi-Vector Retrieval with Fine-Grained Filtering on CPUs and SSDs** — worth tracking for ColBERT-style retrieval, multimodal retrieval, and biological sequence search at SSD scale; the all-SSD and mixed DRAM/SSD results are directly relevant to retrieval infrastructure. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models** — notable because its non-LLM genetic-improvement configuration remains competitive and fast, while LLM guidance helps in effectiveness-focused settings; useful evidence against assuming LLM-only rewrite systems are the right abstraction. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models** — extends ROME/MEMIT-style causal tracing and feed-forward editing to TimesFM-like forecasting models under adversarial context corruption; worth suppressing from future repeat mentions unless the method broadens. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors** — interesting “LLM as compiler” framing: the LLM generates a persistent numerical detector, then leaves the scoring loop. This is a reusable pattern for low-latency structured-data monitoring. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **PantryBenchGen: Diversity Is Measured, Not Assumed** — a benchmark-generation pipeline for consumer-memory questions from real order histories, with explicit diversity, coverage, and abstention checks. It is relevant to agent-memory evaluation beyond synthetic toy memories. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

## Section 5: Discord Highlights

**Dec 4 brief — Top 5 papers**

1. **EpICL: Epistemic Tabular Foundation Models for Full Bayesian Inference** — brings posterior/epistemic uncertainty to tabular FMs.  
2. **FirePFN** — linear-scaling open TFM aimed at million-to-hundreds-of-millions-row inference.  
3. **Multivariate Time Series Causal Foundation Model with In-Context Learning** — synthetic-SCM PFN for dynamic treatment forecasting.  
4. **Beyond Eigenfunctions** — objective-specific theory for representation geometry beyond squared-error spectral views.  
5. **SVIPE** — verified LLM prior elicitation with Bayesian guarantees.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-04","type":"paper","title":"EpICL: Epistemic Tabular Foundation Models for Full Bayesian Inference","authors_or_org":"Sacha Braun, Michael I. Jordan, Francis Bach, David Holzmüller","url":"https://arxiv.org/abs/2612.04473","memory":"Top 5 paper. Covered Dec 4 2026 arXiv stat.ML/cs.LG paper introducing epistemic tabular foundation models for full posterior/Bayesian inference, warped Student-t process head, latent-variable option, copula coupling to new TFMs, BeyondArena joint-likelihood claims, active learning, ATE intervals, and Bayes-risk estimation. Suppress arXiv/code/venue/social reposts unless posterior modeling framework or evaluation materially changes."}
{"date_delivered":"2026-12-04","type":"paper","title":"FirePFN: Fast In-Context Representation Encoding For Scaling Tabular PFNs","authors_or_org":"Felix Koch, Sasa Mladenovic, Marius Lindauer, Benjamin Tischler, Marcel Wever","url":"https://arxiv.org/abs/2612.05628","memory":"Top 5 paper. Covered open-source linearly scaling tabular foundation model pretrained on synthetic data, targeting row-wise quadratic bottleneck in PFNs, with TabArena/TALENT/BeyondArena/RamanBench Pareto-front claims and inference over 10M rows in about a minute / datasets up to 450M rows. Suppress future arXiv/code/model/venue/social reposts unless scaling evidence, architecture, or model release materially changes."}
{"date_delivered":"2026-12-04","type":"paper","title":"Multivariate Time Series Causal Foundation Model with In-Context Learning","authors_or_org":"Mehmet Yigit Balik, Pekka Marttinen, Harri Lähdesmäki","url":"https://arxiv.org/abs/2612.05159","memory":"Top 5 paper. Covered MTS-CFM, synthetic-temporal-SCM-trained causal foundation model predicting multivariate future trajectories under planned treatment sequences in one forward pass, addressing time-varying confounding and dynamic interventions. Suppress arXiv/code/venue/social reposts unless model, prior, or causal forecasting benchmarks materially expand."}
{"date_delivered":"2026-12-04","type":"paper","title":"Beyond Eigenfunctions: Divergence Principal Functions for Representation Learning","authors_or_org":"Ritabrata Ray, Sahil Dharod, Burak Varıcı, Nicholas M. Boffi, Pradeep Ravikumar","url":"https://arxiv.org/abs/2612.05914","memory":"Top 5 paper. Covered theory generalizing eigenfunction/spectral views of contrastive representation learning to loss-consistent divergence principal functions for KL, InfoNCE, JS/NCE, Brier, Hellinger, ratio fitting, etc. Suppress future arXiv/venue/social reposts unless theory materially changes."}
{"date_delivered":"2026-12-04","type":"paper","title":"SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference","authors_or_org":"Giulia Foroni, Olivier Humbert, Marco Lorenzi","url":"https://arxiv.org/abs/2612.05696","memory":"Top 5 paper. Covered agentic LLM-based Bayesian prior elicitation with verifier-enforced evidence thresholds, finite termination, monotone elicitation objective, robustness to erroneous inputs, and low-data survival-analysis experiments. Suppress arXiv/code/venue/social reposts unless prior-elicitation guarantees or empirical scope materially change."}
{"date_delivered":"2026-12-04","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB new-submission stream for December 4 2026","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 4 2026 streams: cs.LG 114 new submissions out of 368 entries, stat.ML 11 new out of 51, cs.DB 12 new out of 23; themes in tabular/PFN scaling, causal FMs, Bayesian workflows, representation-learning theory, time-series FM editing, agent memory benchmarks, semantic query processing, SQL rewriting, and vector/multi-vector retrieval. Suppress repeat daily stream summary."}
{"date_delivered":"2026-12-04","type":"proceedings","title":"TMLR December 2026 accepted papers opening / early batch as of December 4","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered early visible December 2026 TMLR accepted papers including multimodal sparsity, polynomial-network verification, autoregressive image-generation reasoning, LoRA persona transfer, Adam/SGD language-model training effects, stochastic majority vote, neural ODE verification, future policy approximation for offline RL in LLM reasoning, exponential-family membership inference, compact recurrent backbones, and STeP. Suppress repeat December opening-batch summary."}
{"date_delivered":"2026-12-04","type":"proceedings","title":"cs.DB December 4 2026 query-rewriting and multi-vector retrieval batch","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered bounded Dec 4 cs.DB batch with ReGenSQL and MARS as notable items, plus AI-assisted DB modernization themes. Suppress repeat broad batch summary; individual ReGenSQL and MARS recorded separately."}
{"date_delivered":"2026-12-04","type":"software","title":"MARS: Multi-Vector Retrieval with Fine-Grained Filtering on CPUs and SSDs","authors_or_org":"Juelin Liu, Yanqi Chen, Qi Qi, Alexandra Meliou, Marco Serafini","url":"https://arxiv.org/abs/2612.04573","memory":"Worth Watching and cs.DB Venue Watch. Covered CPU/SSD multi-vector retrieval engine for ColBERT-style MaxSim workloads with partitioned document-score reduction, matrix-unit scoring, similarity-based SSD placement, uncertainty-guided reranking, high-recall throughput and DRAM-reduction claims. Suppress future arXiv/code/venue reposts unless system or evaluation materially changes."}
{"date_delivered":"2026-12-04","type":"paper","title":"ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models","authors_or_org":"Hassan Kandil, Carol Hanna, Justyna Petke","url":"https://arxiv.org/abs/2612.04539","memory":"Worth Watching and cs.DB Venue Watch. Covered SQL rewrite framework combining genetic improvement, retrieval-augmented LLM guidance, Apache Calcite verified rewrite rules, and latency/cost fitness over TPC-H, DSB, and JOB; noted strong GI-only baseline. Suppress future arXiv/code/venue mentions unless optimizer, proof coverage, or benchmarks materially expand."}
{"date_delivered":"2026-12-04","type":"paper","title":"TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models","authors_or_org":"Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj, Saptarshi Sengupta","url":"https://arxiv.org/abs/2612.04835","memory":"Worth Watching. Covered time-series foundation model editing for adversarial defense, extending causal tracing, ROME, sequential ROME, and MEMIT to TimesFM-style models under FGSM/BIM/PGD context corruption. Suppress arXiv/code/workshop/social repeats unless method or evaluation materially expands."}
{"date_delivered":"2026-12-04","type":"software","title":"LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors","authors_or_org":"Ziqi Zhu, Guanghui Wang, Zhihao Lin, Hao Huang, Bing Zhu, Ziyuan Li, Yingli Liu, Zhendong Bei, Peiyang He","url":"https://arxiv.org/abs/2612.05082","memory":"Worth Watching. Covered LLM-as-compiler approach that generates persistent numerical Python anomaly detectors from time-series prefixes, eliminating LLM calls at scoring time and auditing 1194 generated programs. Suppress arXiv/code/TS-LIMITS/venue reposts unless system, benchmark, or results materially change."}
{"date_delivered":"2026-12-04","type":"benchmark","title":"Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories / PantryBenchGen","authors_or_org":"Mario Michael Krell, Ellen Ma, Sebastian Zuba, Marcus Yearwood","url":"https://arxiv.org/abs/2612.04967","memory":"Worth Watching benchmark/resource. Covered PantryBenchGen, a pipeline generating consumer-memory evaluation questions from real order histories with semantic-axis constraints, LLM evidence judging, abstention questions, Vendi-count diversity, coverage, and complexity metrics. Suppress future arXiv/code/artifact reposts unless benchmark materially expands."}
```