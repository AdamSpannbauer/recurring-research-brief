## Section 1: Top 5 Papers

1. **When Do Two Hops Suffice? Learning Reusable Composition in Looped Transformers**  
   **Authors:** Ru Wang, Gouki Minegishi, Yivan Zhang, Qi Cao, Yutaka Matsuo  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 9, 2026  
   **Link:** arXiv record.  
   This is the strongest item in today’s stream: a mechanistic and training-objective story for why looped Transformers often fail to extrapolate beyond shallow reasoning depths. The paper argues that the failure is not missing atomic competence but a representation-interface problem: states that decode correctly are not necessarily continuously composable across loops. The proposed Waiting-State Consistency objective trains from only ≤2-hop answers while preserving “waiting” operations until their inputs arrive, reportedly yielding 99.92% accuracy at 2,048-hop chains. The broader idea—semantic decodability is insufficient for iterative computation—connects directly to recurrent/looped Transformers, latent reasoning, and representation stability. ([arxiv.org](https://arxiv.org/abs/2612.15632))  
   **Why you should care:** It gives a crisp failure mode and repair target for reusable computation in looped or recurrent foundation-model architectures.

2. **Unsupervised Compositional Generalization with Linear Additive Energy Models**  
   **Authors:** Julia Kostin, Sébastien Lachapelle, Fanny Yang, Ioannis Mitliagkas, Divyat Mahajan  
   **Venue/source:** arXiv; UniReps 2026 workshop  
   **Release date:** December 9, 2026  
   **Link:** arXiv record.  
   This paper gives identifiability results for learning binary latent attributes from unlabeled data under additive energy distributions. The main contribution is a set of geometric conditions under which observing only a subset of possible attribute combinations still permits disentanglement and Cartesian-product extrapolation. The contrast between small “good” supports and large “bad” supports is particularly useful: it explains why compositional generalization is sometimes sample-efficient and sometimes impossible despite many observations. The theory is narrow but elegant, and it fits a growing thread on when representation learning recovers reusable factors without labels or exhaustive coverage. ([arxiv.org](https://arxiv.org/abs/2612.15750))  
   **Why you should care:** It sharpens the conditions under which unlabeled representation learning can genuinely support out-of-support compositional generalization.

3. **$f$-Differential Privacy Auditing without Distributional Assumptions**  
   **Authors:** Antti Koskela  
   **Venue/source:** arXiv cs.LG / cs.CR  
   **Release date:** December 8, 2026; listed in the December 11 arXiv new stream  
   **Link:** arXiv record.  
   The paper challenges a common simplification in empirical privacy auditing: reducing a mechanism output to a scalar score and sweeping thresholds only recovers the full trade-off curve under a monotone-likelihood-ratio condition, which is a property of the score rather than the mechanism. It proposes a nonparametric $f$-DP audit that avoids monotonicity, smoothness, and parametric trade-off assumptions, with high-confidence guarantees. The most important practical implication is that some existing DP audits may be falsely optimistic or unnecessarily pessimistic depending on score choice. For privacy auditing of foundation models and synthetic-data systems, this is a useful statistical correction. ([arxiv.org](https://arxiv.org/abs/2612.15603))  
   **Why you should care:** It is a clean warning that privacy-audit curves can be artifacts of the chosen score, not properties of the trained mechanism.

4. **A reliable AI-powered Kaplan-Meier estimator**  
   **Authors:** Rebecca Farina, Allen Goodman, Nikita Makarov, Clara Fannjiang  
   **Venue/source:** arXiv stat.ML  
   **Release date:** December 10, 2026  
   **Link:** arXiv record.  
   This is a prediction-powered inference paper for survival analysis. It augments classical Kaplan–Meier estimation with covariate-only individuals and arbitrary machine-learning event-time predictors, while retaining uniform consistency and asymptotic normality regardless of predictor quality. Good predictors translate into larger effective sample size and tighter confidence intervals; bad predictors should not invalidate the estimator. The paper also extends naturally to median survival and restricted mean survival time, with examples spanning tabular, histopathology, and radiography predictors. The idea is important because it converts foundation-model prediction progress into statistically reliable trial-power gains rather than merely better point prediction. ([arxiv.org](https://arxiv.org/abs/2612.17321))  
   **Why you should care:** It is a principled bridge from black-box prediction to valid survival inference under label scarcity.

5. **ASSAY: Testing Harness Edits Where the Agent Fails**  
   **Authors:** Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen  
   **Venue/source:** arXiv cs.LG / cs.CL  
   **Release date:** December 10, 2026  
   **Link:** arXiv record.  
   ASSAY addresses a problem that keeps recurring in agent research: if a harness edit improves a final trajectory score, did it actually fix the intended failure state, or did the rerun simply get lucky? The paper treats harness edits as causal hypotheses about interventions at specific execution states. It builds a prefix tree over trajectories, identifies divergence points between successful and failed runs, and runs paired counterfactual executions with and without the edit. A sequential held-out-state test keeps only edits that continue to help. The evaluation covers WebShop, ScienceWorld, AppWorld, and GAIA2, reporting consistent gains over harness-evolution baselines under fixed rollout budgets. ([arxiv.org](https://arxiv.org/abs/2612.17171))  
   **Why you should care:** It moves agent-harness optimization from outcome-chasing toward state-localized, counterfactual validation.

## Section 2: Venue Watch

**arXiv cs.LG December 11 stream.** Today’s cs.LG page lists 363 total entries, with 116 new submissions. The strongest clusters are looped/recurrent Transformers, agent-harness evaluation, privacy and benchmark auditing, tabular/scientific preprocessing, conformal time-series calibration, low-bit reasoning models, and long-context/KV-cache systems. The most notable direction is not a single tabular-FM release but a concentration of work on *interfaces*: recurrent hidden-state interfaces, cache interfaces, harness-edit interfaces, and semantic/calibration interfaces. ([arxiv.cnoctave.top](https://arxiv.cnoctave.top/list/cs.LG/new))

**TMLR December 2026 early stream.** The top of the accepted-papers page has moved beyond the previously covered early-December items. Newly visible December items include **HOPE: Hessian-Optimized Structured Pruning of LLMs**, **VideoMark**, **Epipolar Geometry Improves Video Generation Models**, **CRoCoDiL**, decentralized-agent communication, **WebOperator**, Bayesian optimization for model merging, agent composition-tax work, adaptive off-policy inference, biomedical-encoder geometry, long-context systems, spreadsheet representations, split-conformal robustness, KV-cache geometry, and tabular preprocessing robustness. The issue-like signal is that December TMLR is heavy on systems-for-foundation-models, agents, robustness, and representation geometry rather than only benchmark chasing. ([jmlr.org](https://jmlr.org/tmlr/papers/))

**cs.DB / database-adjacent activity.** The current cs.DB batch is smaller and mostly December 10 rather than December 11, but it is useful venue awareness: **DBCooker** is a VLDB 2026 database-kernel coding-agent harness for synthesizing native DB functions; **LAMT** uses LLM-assisted mutation-score-guided testing for cross-dialect database migration; **SemantiPack** combines structural and LLM-derived semantic metadata for compression of real-world data; and **GEM** revisits GPU edge-centric subgraph matching. The theme is familiar but intensifying: database research is turning LLMs into controlled tools inside validated, typed, or benchmarked database workflows rather than leaving them as unconstrained natural-language interfaces. ([arxiv.cnoctave.top](https://arxiv.cnoctave.top/list/cs.DB/new))

## Section 3: Emerging Trends

- **Looped computation is becoming a serious alternative to merely scaling depth.** Multiple new papers ask what recurrent reuse buys—composition, latent communication, low-bit refinement, or memory—but the interesting work is now about *state compatibility across loops*, not just extra test-time FLOPs.

- **Agent evaluation is shifting from final-score evaluation to intervention-local evaluation.** ASSAY, CATCH-like benchmarks from earlier briefings, and database-agent contract work all point toward counterfactual, state-local, and evidence-backed evaluation.

- **Tabular foundation models are leaking into scientific domains as generic predictors.** Raman spectra, survival prediction, BigQuery deployment, and domain-specific TFMs all suggest that TFMs are becoming a baseline for structured scientific data, but domain preprocessing and uncertainty remain unresolved.

- **Statistical reliability is becoming a first-class interface layer.** DP audits, conformal calibration, prediction-powered survival inference, semantic-query certification, and benchmark decontamination all share the same message: the model is not enough; the wrapper must carry finite-sample or audit semantics.

- **Database systems are absorbing agent workloads.** New cs.DB items increasingly look like agent substrates: kernel-specialized coding harnesses, migration validators, semantic views, vector/search systems, and typed provenance contracts.

## Section 4: Worth Watching

- **LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine.** Converts dense checkpoints into low-bit looped models by distillation, with a ternary shared core and per-pass 16-bit low-rank corrections; worth tracking if looped computation and quantization converge. ([arxiv.org](https://arxiv.org/abs/2612.15928))

- **Does machine learning on Raman spectra still need preprocessing?** Large benchmark across 26 preprocessing recipes, 15 models, 118 tasks, and 46 public datasets; notably, TFMs on raw spectra beat other models even when those models get task-selected preprocessing, though preprocessing still helps weaker models. ([arxiv.org](https://arxiv.org/abs/2612.15816))

- **Instance-Dependent Conformal Prediction with Temporal Adaptation for Time-Series Forecasting.** Combines model-predicted uncertainty normalization with rolling temporal calibration, reporting near-target coverage and roughly 30% narrower intervals than a CQR baseline. ([arxiv.org](https://arxiv.org/abs/2612.15806))

- **DBCooker: A Database Kernel-Specialized Coding Agent Harness.** A VLDB 2026 demo/system for synthesizing DBMS built-in functions with kernel dependency inspection, synthesis planning, and database-specific debugging loops. ([arxiv.org](https://arxiv.org/abs/2612.13739))

- **Thinking is Talking: Looped Transformers Natively Support Latent Communication.** Early but conceptually useful: looped Transformers may support direct hidden-state exchange without text or extra alignment, suggesting a bridge between recurrent computation and multi-agent latent communication. ([arxiv.org](https://arxiv.org/abs/2612.16395))

## Section 5: Discord Highlights

**Dec 11 — Research brief highlights**

1. **When Do Two Hops Suffice? Learning Reusable Composition in Looped Transformers** — Wait-state consistency fixes deep composition failures from shallow supervision.  
2. **Unsupervised Compositional Generalization with Linear Additive Energy Models** — Identifiability theory for unlabeled compositional factors under partial support.  
3. **$f$-Differential Privacy Auditing without Distributional Assumptions** — Nonparametric high-confidence DP auditing without monotone score assumptions.  
4. **A reliable AI-powered Kaplan-Meier estimator** — Prediction-powered survival inference that keeps Kaplan–Meier-style validity.  
5. **ASSAY: Testing Harness Edits Where the Agent Fails** — Counterfactual state-local testing for agent harness edits.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-11","type":"paper","title":"When Do Two Hops Suffice? Learning Reusable Composition in Looped Transformers","authors_or_org":"Ru Wang, Gouki Minegishi, Yivan Zhang, Qi Cao, Yutaka Matsuo","url":"https://arxiv.org/abs/2612.15632","memory":"Top 5 paper. Covered Dec 9 2026 arXiv paper on looped Transformer compositional extrapolation from <=2-hop supervision, representation-interface failure, Waiting-State Consistency, and 2048-hop extrapolation claims. Suppress arXiv/code/venue/social reposts unless objective, theory, or empirical scope materially changes."}
{"date_delivered":"2026-12-11","type":"paper","title":"Unsupervised Compositional Generalization with Linear Additive Energy Models","authors_or_org":"Julia Kostin, Sébastien Lachapelle, Fanny Yang, Ioannis Mitliagkas, Divyat Mahajan","url":"https://arxiv.org/abs/2612.15750","memory":"Top 5 paper. Covered UniReps 2026 workshop arXiv paper giving identifiability and partial-support geometry results for additive energy models with latent binary attributes and Cartesian-product extrapolation. Suppress arXiv/workshop/code reposts unless theory materially expands."}
{"date_delivered":"2026-12-11","type":"paper","title":"f-Differential Privacy Auditing without Distributional Assumptions","authors_or_org":"Antti Koskela","url":"https://arxiv.org/abs/2612.15603","memory":"Top 5 paper. Covered nonparametric high-confidence f-DP auditing without monotone likelihood ratio, smoothness, or parametric trade-off assumptions; warns threshold-sweep privacy audits can be invalid. Suppress future arXiv/code/venue reposts unless audit guarantees or applications materially change."}
{"date_delivered":"2026-12-11","type":"paper","title":"A reliable AI-powered Kaplan-Meier estimator","authors_or_org":"Rebecca Farina, Allen Goodman, Nikita Makarov, Clara Fannjiang","url":"https://arxiv.org/abs/2612.17321","memory":"Top 5 paper. Covered prediction-powered Kaplan-Meier survival estimator using trial data, covariate-only population data, and arbitrary ML event-time predictors while retaining consistency/asymptotic normality. Suppress arXiv/code/venue reposts unless survival-inference theory or applications materially expand."}
{"date_delivered":"2026-12-11","type":"paper","title":"ASSAY: Testing Harness Edits Where the Agent Fails","authors_or_org":"Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen","url":"https://arxiv.org/abs/2612.17171","memory":"Top 5 paper. Covered agent harness evolution via prefix-tree divergence states, paired counterfactual runs with and without edits, and sequential held-out-state testing across WebShop, ScienceWorld, AppWorld, and GAIA2. Suppress arXiv/code/social/venue reposts unless benchmark or method materially changes."}
{"date_delivered":"2026-12-11","type":"proceedings","title":"arXiv cs.LG new-submission stream for December 11 2026","authors_or_org":"arXiv cs.LG","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 11 2026 cs.LG stream with 363 total entries and 116 new submissions; themes in looped/recurrent Transformers, agent-harness evaluation, privacy and benchmark auditing, conformal time-series calibration, low-bit reasoning, long-context/KV-cache systems, and tabular/scientific preprocessing. Suppress repeat broad daily stream summary."}
{"date_delivered":"2026-12-11","type":"proceedings","title":"TMLR December 2026 accepted papers incremental update as of December 11","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered visible Dec 11 TMLR December stream additions including HOPE, VideoMark, Epipolar Geometry Improves Video Generation Models, CRoCoDiL, WebOperator, Bayesian optimization for model merging, agent composition tax, adaptive off-policy inference, biomedical encoder geometry, InfiniteHiP, spreadsheet representations, split-conformal robustness, KV-cache geometry, and tabular preprocessing robustness. Suppress repeat Dec 11 snapshot."}
{"date_delivered":"2026-12-11","type":"proceedings","title":"cs.DB December 10-11 database-agent and semantic-systems batch","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered small current cs.DB batch: SemantiPack, rule-based data editing framework, DBCooker, LAMT migration testing, GEM GPU subgraph matching, plus vector-search fixed-quality benchmark cross-list. Suppress repeat broad batch summary; individual DBCooker recorded separately."}
{"date_delivered":"2026-12-11","type":"paper","title":"LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine","authors_or_org":"Guanxiong Luo, Qianjun Zheng, Tianchi Yu, Junqing Ma","url":"https://arxiv.org/abs/2612.15928","memory":"Worth Watching. Covered low-bit looped LLM conversion using shared ternary core plus per-pass 16-bit low-rank corrections and loop-only RL/LoopCD decoding. Suppress arXiv/code/social/venue reposts unless quantized looped-model method or evidence materially changes."}
{"date_delivered":"2026-12-11","type":"benchmark","title":"Does machine learning on Raman spectra still need preprocessing? A benchmark from chemometrics to tabular foundation models","authors_or_org":"Mario Koddenbrock, Christoph Lange, Erik Rodner","url":"https://arxiv.org/abs/2612.15816","memory":"Worth Watching benchmark. Covered 26 preprocessing recipes, 15 models, 118 Raman regression/classification tasks across 46 public datasets; TFMs on raw spectra beat other models, but preprocessing still helps weaker models. Suppress arXiv/code/project/venue reposts unless benchmark or TFM conclusions materially change."}
{"date_delivered":"2026-12-11","type":"paper","title":"Instance-Dependent Conformal Prediction with Temporal Adaptation for Time-Series Forecasting","authors_or_org":"Gilad Aviv, Yoli Shavit, Jacob Goldberger","url":"https://arxiv.org/abs/2612.15806","memory":"Worth Watching. Covered conformal time-series forecasting method combining instance-dependent uncertainty normalization and temporal calibration windows, reporting near-target coverage and narrower intervals than CQR. Suppress arXiv/code/ICASSP reposts unless guarantees or evaluations materially expand."}
{"date_delivered":"2026-12-11","type":"software","title":"DBCooker: A Database Kernel-Specialized Coding Agent Harness","authors_or_org":"Wei Zhou, Xuanhe Zhou, Qikang He, Guoliang Li, Bingsheng He, Chao Peng, Yun Lin, Fan Wu","url":"https://arxiv.org/abs/2612.13739","memory":"Worth Watching and cs.DB Venue Watch. Covered VLDB 2026 database-kernel coding-agent harness with dependency inspection, interactive synthesis planning, and progressive debugging for SQL function implementation in SQLite/PostgreSQL/DuckDB-style kernels. Suppress arXiv/VLDB/code reposts unless system or evaluation materially changes."}
{"date_delivered":"2026-12-11","type":"paper","title":"Thinking is Talking: Looped Transformers Natively Support Latent Communication","authors_or_org":"Jiaheng Chen","url":"https://arxiv.org/abs/2612.16395","memory":"Worth Watching. Covered looped Transformer latent communication without extra alignment or text generation, cross-depth compatibility, and token-saving reasoning results. Suppress arXiv/code/social/venue reposts unless latent-communication evidence materially expands."}
```