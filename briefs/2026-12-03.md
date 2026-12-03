## Section 1: Top 5 Papers

1. **Supporting Time Series and Tabular Foundation Models in BigQuery**  
   **Authors:** Haoming Chen, Qiang Hao, Xi Cheng, Haiyang Qi, Jenny Ortiz, Jiashang Liu, Chaoyi Shen, Zehao Xu, Omid Fatemieh, Jing Jing Long, Yichen Zhou, Rajat Sen, Weihao Kong, Ayush Jain, Erez Louidor Ilan, Petros Mol, Abhimanyu Das, Steve Thomas, Weijie Shen  
   **Venue/source:** arXiv cs.DB  
   **Release date:** December 3, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.DB/new))  
   **Summary:** This is the most immediately relevant item: production integration of TimesFM and TabFM into BigQuery as native SQL-facing functions. The contribution is not a new tabular FM, but a serious systems paper on making zero-shot forecasting and tabular in-context prediction work inside a distributed query engine. The key engineering details—decoupled TabFM prefill/decode, KV-cache broadcast, stage-scoped reuse, deterministic class-balanced subsampling, and quantized TimesFM runtime—make this a concrete blueprint for “foundation models as database operators,” not merely model serving beside a warehouse. Evaluation spans 56 GIFT-Eval benchmarks, enterprise forecasting to 10M time series, and 51 TabArena tasks.  
   **Why you should care:** This is a strong signal that tabular/time-series FMs are crossing from model artifacts into database-native analytical infrastructure.

2. **Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays**  
   **Authors:** Zhengle Wang, Hanxu Yan, Weizheng Wang, Kyoungmin Kim, Fuheng Zhao, Chunwei Liu  
   **Venue/source:** arXiv cs.DB  
   **Release date:** December 3, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.DB/new))  
   **Summary:** UniBays tackles the now-recurring semantic-query problem: LLM/vision-model predicates are too slow and too noisy to be treated as ordinary relational operators. Its architecture is notable because it combines relational reduction, reusable proposition-level semantic indexes, score-bin calibration, batched non-generative decision models, and selective frontier-model escalation under query-level precision/recall targets. The paper reports strong wins over Palimpzest, LOTUS, and SEMA on SemBench plus two new TPC-DS-derived Shelob workloads. More importantly, it treats semantic query processing as a global lineage optimization problem rather than independent prompt calls.  
   **Why you should care:** This is part of the emerging “statistically certified semantic database” stack that will shape data-agent reliability.

3. **Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research**  
   **Authors:** Bohan Lyu, Hengyu Fu, Zhifei Li, Siqiao Huang, Jiaru Zhang, Fang Wu, Wenduo Cheng, Wenkun He, Zichen Wang, Ji Xie, Shuaike Shen, Bingda Tang, Qixin Xu, Haozhe Jiang, et al.  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 3, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** FantasticML is a high-ambition benchmark for AI research agents in empirical ML. Instead of auto-generated puzzles, it constructs 48 expert-verified frontier tasks, each tied to an active 2026 research question and reconstructed against current SOTA methods. The benchmark emphasizes generalization, transfer, and resistance to reward hacking; at least two domain experts are involved per task. The authors also introduce a field-progress-oriented scoring rule and a lightweight proxy dataset, FanML-Alchemy, to predict agent performance without full runs. The results are nuanced: agents can produce broad improvements, but most improvements are shallow and fail to diagnose why prior methods fail.  
   **Why you should care:** It is likely to become a reference point for evaluating “AI scientist” claims in ML rather than toy code tasks.

4. **Certify the decision, not the outcome: Bayesian experimental design on search graphs**  
   **Authors:** Aurélien Pelissier  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 3, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** This paper reframes Bayesian experimental design for graph-structured search: the goal is not necessarily to identify the best terminal outcome, but to certify that an initial commitment preserves access to an ε-optimal outcome. “Joint Root Certification” changes the information-acquisition target from outcome identification to decision certification, exploiting shared reachability that MCTS-style tree unfolding often duplicates. The paper gives finite-sample guarantees, distribution-free validation under model misspecification, and an exponential separation between certifying a decision and identifying the best outcome. Demonstrations include synthetic graphs, protein engineering, agentic workflow optimization, and combinatorial games.  
   **Why you should care:** This is a clean statistical abstraction for adaptive experimentation, search, and agent planning when the useful certificate is about the first action.

5. **What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers**  
   **Authors:** Zhiyong Jin  
   **Venue/source:** arXiv cs.LG  
   **Release date:** December 3, 2026  
   **Link:** ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** The paper asks which property of a LoRA update predicts general-text forgetting when optimizer choice changes. A key negative result is that KL from the base model and raw weight distance can fit within-optimizer runs but fail to predict held-out optimizers. The transferable predictor is instead a Fisher/K-FAC-style weighted update size that accounts for both input second moments and loss-gradient second moments on general text. A causal subspace-removal intervention supports the story: removing the principal subspace of general-text inputs dramatically reduces forgetting at fixed task accuracy and KL.  
   **Why you should care:** This is a useful bridge between PEFT geometry, optimizer choice, and operational safety of fine-tuning.

## Section 2: Venue Watch

- **TMLR December 2026 opening stream.** The accepted-papers page now shows December items including *Who Defines Fairness?*, *A dimension-free Bernstein-type inequality for self-normalised martingales*, *Improving Neural Network Training by Decoupling the Magnitude and Direction of Weight Vectors* with J2C certification, *On the Disintegration of the Stochastic Majority Vote*, *TNODEV*, *Domain Shift in Machine Learning Systems*, *Future Policy Approximation for Offline RL in LLM Reasoning*, *Exponential-Family Membership Inference*, a compact recurrent backbone paper, and *STeP: Solving Scientific Video Inverse Problems with Spatiotemporal Diffusion Priors*. The first December batch is broad: robustness, PAC-Bayes, verification, domain shift, RL for reasoning, membership inference, recurrence, and diffusion priors for inverse problems. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **December 3 arXiv ML/stat/database streams.** cs.LG lists 132 new submissions among 398 entries; stat.ML lists 14 new submissions among 59; cs.DB lists 9 new submissions among 18. The day is unusually strong for Adam-relevant infrastructure: tabular/time-series FM deployment, semantic databases, Bayesian decision certification, ML-research-agent evaluation, vector indexes, and statistical experimental design. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **cs.DB semantic-query/vector-search batch.** The database stream is especially concentrated: UniBays for globally optimized semantic queries; fastGANN for GPU graph ANNS; Rewind-HNSW for versioned vector indexes; BigQuery-native TimesFM/TabFM; VISTA for verifiable ANN index construction; MergePipe for model-merge data management; and ColPiPNN for multi-vector retrieval. This is another data point that “AI infrastructure” is becoming database research, not merely systems-for-LLMs. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **JMLR Volume 27 status.** The visible Volume 27 tail still ends at article 244, previously covered, with no newly visible post-244 articles in today’s crawl. The recent tail remains rich in causal discovery, negative controls, regime switching, online testing, interpretability, and graphical-model inference, but there is no new bounded release to summarize today. ([jmlr.org](https://www.jmlr.org/papers/v27/))

## Section 3: Emerging Trends

- **TFMs are moving into databases.** BigQuery’s TabFM/TimesFM integration changes the unit of analysis from “model benchmark” to “query plan, cache broadcast, worker memory, and deterministic subsampling.” This is the practical complement to the past month’s rush of new TFMs.

- **Semantic query processing is converging on statistical contracts.** UniBays, SemReuse/OCTOPUS-style cached labels, ACTIS-style cascade tuning, and semantic-view certification are pointing toward calibrated, auditable semantic operators rather than raw LLM predicates.

- **Research-agent evaluation is becoming expert-mediated.** FantasticML is a useful corrective to auto-generated agent benchmarks: expert curation, live frontier tasks, reproducibility of baselines, and reward-hacking resistance are now table stakes.

- **Vector search is splitting into specialized operational regimes.** Today’s batch includes GPU ANNS, rewindable HNSW, verifiable ANN construction, and multi-vector graph retrieval. The common theme is not just faster search, but search under versioning, proof, hardware, and representation constraints.

- **Fine-tuning geometry is getting more operational.** The LoRA forgetting paper and PSA model-merging work suggest that update subspace, Fisher-weighted geometry, and policy-shift-aligned low-rank structure are becoming practical diagnostics for post-training, not just theoretical descriptions.

## Section 4: Worth Watching

- **Born Attention is Linear** proposes exact subquadratic/constant-state attention via Born-rule attention and density-matrix feature maps. It is early and partly speculative, but the claimed constant-state decoding and rotary-position compatibility make it worth tracking. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Crashtral** is a large-scale foundation model for full-vehicle crash simulation trained on 55k simulations, using a multi-scale transformer over geodesic patches. If the claims hold, this is a major scientific/industrial simulation FM beyond the usual PDE/weather domains. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **VISTA: Verifiable Index Synthesis for Trusted ANN** addresses a subtle gap in verifiable vector search: query proofs do not prove that the index was faithfully constructed. VISTA gives construction certificates for random projection forests plus query proofs. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **Rewind-HNSW** gives versioned HNSW with adjacency-list deltas, relevant to agent-memory services that need rollback, audit, and historical retrieval over evolving vector stores. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

- **STeP: Solving Scientific Video Inverse Problems with Spatiotemporal Diffusion Priors** is the first December TMLR item that looks especially relevant to inverse problems and scientific generative priors. ([jmlr.org](https://jmlr.org/tmlr/papers/))

## Section 5: Discord Highlights

**Dec 3, 2026**

Top 5:
1. **Supporting Time Series and Tabular Foundation Models in BigQuery** — TabFM/TimesFM as production SQL-native operators.
2. **Prune First, Optimize Globally** — UniBays makes semantic query processing calibrated and globally optimized.
3. **Fantastic ML Discoveries and Where to Find Them** — expert-verified benchmark for frontier ML research agents.
4. **Certify the decision, not the outcome** — Bayesian experimental design for certifying good first actions on search graphs.
5. **What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers** — forgetting is about Fisher/input-sensitive update geometry, not just KL or weight distance.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-03","type":"paper","title":"Supporting Time Series and Tabular Foundation Models in BigQuery","authors_or_org":"Haoming Chen, Qiang Hao, Xi Cheng, Haiyang Qi, Jenny Ortiz, Jiashang Liu, Chaoyi Shen, Zehao Xu, Omid Fatemieh, Jing Jing Long, Yichen Zhou, Rajat Sen, Weihao Kong, Ayush Jain, Erez Louidor Ilan, Petros Mol, Abhimanyu Das, Steve Thomas, Weijie Shen","url":"https://arxiv.org/abs/2612.03125","memory":"Top 5 paper. Covered production BigQuery integration of TimesFM and TabFM as SQL-native zero-shot forecasting and tabular prediction functions, including TabFM prefill/decode architecture, KV-cache broadcast, deterministic subsampling, TFLite TimesFM runtime, quantization, GIFT-Eval, enterprise forecasting, and TabArena evaluation. Suppress arXiv/code/Google/BigQuery/blog reposts unless architecture, deployment, or evaluation materially changes."}
{"date_delivered":"2026-12-03","type":"paper","title":"Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays","authors_or_org":"Zhengle Wang, Hanxu Yan, Weizheng Wang, Kyoungmin Kim, Fuheng Zhao, Chunwei Liu","url":"https://arxiv.org/abs/2612.02918","memory":"Top 5 paper and cs.DB Venue Watch item. Covered UniBays semantic database system with relational reduction, proposition-based semantic index, online score-bin calibration, batched decision models, selective frontier-LLM escalation, and query-level precision/recall optimization over Boolean lineage. Suppress arXiv/code/venue repeats unless system, guarantees, or benchmarks materially change."}
{"date_delivered":"2026-12-03","type":"benchmark","title":"Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research","authors_or_org":"Bohan Lyu, Hengyu Fu, Zhifei Li, Siqiao Huang, Jiaru Zhang, Fang Wu, Wenduo Cheng, Wenkun He, et al.","url":"https://arxiv.org/abs/2612.03329","memory":"Top 5 paper/benchmark. Covered FantasticML, an expert-verified benchmark of 48 frontier empirical ML research tasks with field-expert involvement, reward-hacking resistance, progress-oriented scoring, and FanML-Alchemy proxy dataset. Suppress arXiv/code/benchmark/social reposts unless task set, scoring, or benchmark materially expands."}
{"date_delivered":"2026-12-03","type":"paper","title":"Certify the decision, not the outcome: Bayesian experimental design on search graphs","authors_or_org":"Aurélien Pelissier","url":"https://arxiv.org/abs/2612.02877","memory":"Top 5 paper. Covered Joint Root Certification for Bayesian experimental design on search graphs, certifying that an initial decision preserves access to an epsilon-optimal outcome, with finite-sample guarantees, distribution-free validation, and applications to protein engineering, agentic workflows, and game search. Suppress future arXiv/code/venue reposts unless theory or empirical scope materially expands."}
{"date_delivered":"2026-12-03","type":"paper","title":"What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers","authors_or_org":"Zhiyong Jin","url":"https://arxiv.org/abs/2612.02912","memory":"Top 5 paper. Covered LoRA forgetting across optimizers, showing KL and raw weight distance do not transfer as predictors while Fisher/K-FAC weighted update size and input subspace alignment predict forgetting; includes causal principal-subspace removal intervention. Suppress arXiv/code/social/venue repeats unless forgetting predictors or causal evidence materially change."}
{"date_delivered":"2026-12-03","type":"proceedings","title":"TMLR December 2026 opening accepted-papers batch","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered December 2026 opening TMLR accepted-papers stream including Who Defines Fairness, dimension-free self-normalized martingales, decoupled magnitude/direction training with J2C, stochastic majority vote, TNODEV, domain shift, future policy approximation for offline RL in LLM reasoning, exponential-family membership inference, recurrent backbone, and STeP. Suppress repeat December opening-batch summaries."}
{"date_delivered":"2026-12-03","type":"proceedings","title":"arXiv cs.LG/stat.ML/cs.DB new-submission stream for December 3 2026","authors_or_org":"arXiv cs.LG, stat.ML, cs.DB","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered Dec 3 2026 streams: cs.LG 132 new submissions out of 398 entries, stat.ML 14 new out of 59, cs.DB 9 new out of 18; themes in tabular/time-series FM deployment, semantic databases, Bayesian decision certification, ML-research-agent evaluation, vector indexes, LoRA forgetting, and statistical experimental design. Suppress repeat daily stream summary."}
{"date_delivered":"2026-12-03","type":"proceedings","title":"cs.DB December 3 2026 semantic-query, vector-search, and FM-in-database batch","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered bounded cs.DB batch including UniBays, fastGANN, Rewind-HNSW, Supporting Time Series and Tabular Foundation Models in BigQuery, VISTA, MergePipe, pangenome query benchmark, and ColPiPNN. Suppress repeat broad batch summary; cover individual papers only if selected or materially updated."}
{"date_delivered":"2026-12-03","type":"paper","title":"Born Attention is Linear: Exact Sub-Quadratic Attention and Constant-State Inference from Quantum Measurement","authors_or_org":"Marcel Crasmaru","url":"https://arxiv.org/abs/2612.02459","memory":"Worth Watching. Covered as exact finite-kernel Born-rule attention with density-matrix feature map, constant-state causal recurrence, rotary-position compatibility, and small-scale language-model evidence. Suppress future arXiv/code/social mentions unless architecture or empirical evidence materially expands."}
{"date_delivered":"2026-12-03","type":"paper","title":"Crashtral: A Foundation Model for Full-Vehicle Crash Simulation","authors_or_org":"Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze, Louis Serrano, Maria Marchenko, Bernhard Stadlbauer, et al.","url":"https://arxiv.org/abs/2612.04257","memory":"Worth Watching. Covered full-vehicle crash-simulation foundation model trained on 55k simulations with multi-scale Armadillo transformer/geodesic patches and claimed cross-vehicle generalization. Suppress arXiv/Mistral/blog/code/social reposts unless dataset, model release, or evaluation materially changes."}
{"date_delivered":"2026-12-03","type":"software","title":"VISTA: Verifiable Index Synthesis for Trusted ANN","authors_or_org":"Zipeng Qiu, Chenyue Li, Fengmei Jin, Binhang Yuan","url":"https://arxiv.org/abs/2612.03847","memory":"Worth Watching and cs.DB item. Covered verifiable ANN index construction using ZK-friendly certificates for random projection forests plus query proofs linking results to committed database records. Suppress future arXiv/code/venue mentions unless proof system, index support, or evaluation materially expands."}
{"date_delivered":"2026-12-03","type":"software","title":"Rewind-HNSW: Memory-Efficient Rewindable HNSW","authors_or_org":"Victor Harry Shea, Qi Chen, Baotong Lu, Qianxi Zhang, Tianzheng Wang, Kaisong Huang","url":"https://arxiv.org/abs/2612.03064","memory":"Worth Watching and cs.DB item. Covered multi-version HNSW with adjacency-list deltas for historical vector-index queries, rollback/audit use cases, and memory reduction claims. Suppress arXiv/code/venue reposts unless versioning method or evaluation materially changes."}
{"date_delivered":"2026-12-03","type":"paper","title":"STeP: Solving Scientific Video Inverse Problems with Spatiotemporal Diffusion Priors","authors_or_org":"Bingliang Zhang, Zihui Wu, Berthy Feng, Yang Song, Yisong Yue, Katherine Bouman","url":"https://jmlr.org/tmlr/papers/","memory":"Worth Watching and TMLR December 2026 item. Covered as scientific inverse-problem paper using spatiotemporal diffusion priors. Suppress TMLR/OpenReview/code repeats unless selected for Top 5 or materially revised."}
```