## Section 1: Top 5 Papers

1. **MORPH: Multimodal PDE Foundation Models and Applications to Physical Systems**  
   **Authors:** Mahindra Singh Rautela, Alexander Most, Siddharth Mansingh, Bradley C. Love, Alexander Scheinker, Diane Oyen, Nathan A. DeBardeleben, Earl Lawrence, Ayan Biswas  
   **Venue/source:** TMLR, December 2026; Featured + Journal-to-Conference certification  
   **Release:** December 2026  
   **Link:** TMLR/OpenReview listing. ([jmlr.org](https://jmlr.org/tmlr/papers/))  
   **Summary:** MORPH is a modality-agnostic PDE foundation model for heterogeneous spatiotemporal scientific data: 1D–3D fields, mixed scalar/vector components, multiple resolutions, and partial observability. The architecture combines component-wise convolutions, inter-field cross-attention, and axial spatiotemporal attention; TMLR lists it with both Featured and J2C certifications, a strong signal that the work has matured beyond an earlier preprint/workshop-style release. The main idea is not merely “a better neural operator,” but a reusable backbone for scientific observations where modality and discretization vary.  
   **Why you should care:** It is a concrete step toward foundation-model-style transfer in scientific simulation, adjacent to structured data FMs and operator learning.

2. **MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference**  
   **Authors:** Yuchen Lou, Xiaotian Wang, Minshuo Chen, Chang-Han Rhee  
   **Venue/source:** arXiv; journal-ref listed as ICLR 2027  
   **Release:** December 25, 2026 arXiv listing  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** This paper attacks a subtle failure mode in masked diffusion language models: parallel remasking can improve speed, but its induced transition kernels can drift away from the intended sampling process. BReSC reframes remasking as an MCMC problem, identifying drift bias and staleness bias from simultaneously updating coupled tokens under stale contexts. The proposed entropy-balanced policy satisfies coordinate-wise detailed balance, while an online staleness-control routine suppresses high-interference parallel updates. The evaluation spans OpenWebText unconditional generation and LLaDA-style downstream tasks.  
   **Why you should care:** It gives a principled bridge between discrete diffusion LMs, parallel decoding, and correctness of approximate inference.

3. **When Does Gradient Descent Find the Fastest Algorithm? Energy, Dynamics, and Catalysis**  
   **Authors:** Wenkai Han  
   **Venue/source:** arXiv  
   **Release:** December 25, 2026 arXiv listing  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** A deceptively simple bilinear-network setting lets each hidden unit represent one multiplication, so learned zero-error networks correspond to explicit algorithms such as schoolbook or Strassen matrix multiplication. The paper studies how weight decay, initialization, continuous training dynamics, and “catalytic” unit deletion/refitting determine whether optimization finds faster algorithms. It proves local-minimum traps for schoolbook multiplication at every width, shows small-initialization gradient flow can escape via saddle-plateau timing races, and extends the analysis to SO(3)-equivariant layers with compiled PyTorch speedups.  
   **Why you should care:** It is a crisp model of when learning discovers algorithmic structure rather than merely fitting input-output behavior.

4. **Keys Before Queries: Predicting Key Importance for Long-Context LLM Inference**  
   **Authors:** Mitchell Fream, Sun A Cho, Nathan Beckmann, Brandon Lucia  
   **Venue/source:** arXiv  
   **Release:** December 25, 2026 arXiv listing  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.LG/new))  
   **Summary:** Predictive Sparse Attention asks whether key selection for long-context decoding can move off the critical path. Instead of waiting for the current query to identify important KV-cache entries, PSA predicts next-layer attention scores from previous-layer scores, allowing selected keys to be prefetched from host memory while earlier computation proceeds. Small predictors trained at 16K tokens reportedly generalize to 128K contexts without changing base model weights. On Gemma 4 31B, the method claims higher throughput than dense GPU-resident KV attention while preserving RULER/HELMET scores closely.  
   **Why you should care:** Long-context systems increasingly hinge on memory traffic; this is a clean systems idea for sparse attention without retraining the LLM.

5. **Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS**  
   **Authors:** Jyoti Leeka  
   **Venue/source:** arXiv cs.DB  
   **Release:** December 25, 2026 arXiv listing  
   **Link:** arXiv listing. ([arxiv.org](https://arxiv.org/list/cs.DB/new))  
   **Summary:** Regression Scout is a deployed multi-agent workflow for finding and prioritizing DBMS bugs using feature-specific telemetry ontologies, code knowledge graphs, incident retrospectives, parallel bug-hunting agents, independent tester agents, isolated reproduction, duplicate detection, and production-evidence gates. In an observational Microsoft SQL Server deployment, 47 runs produced 679 candidates; independent testers confirmed 372 defects, with 166 filed as High/Critical after production-evidence filtering. The work is valuable because it ties agentic code analysis to real production telemetry and engineering triage, not just benchmark pass rates.  
   **Why you should care:** It is one of the more operationally credible examples of agentic software engineering inside a mature data system.

## Section 2: Venue Watch

- **TMLR December 2026, late-month update.** The accepted-papers page now shows a fresh top-of-page cluster including multi-agent explainability for RL, KV-cache diversity under tight budgets, information-theoretic separation/utility tradeoffs, MORPH, denoising score-matching heteroscedasticity, dataset-condensation generalization, agentic reasoning/compositional mastery, coefficient-dynamics sequence-model theory, and several multimodal/audio/graph/time-series items. MORPH is the standout for Adam’s interests because it is both Featured and J2C certified; *Separation-Utility Pareto Frontier* is also J2C and worth tracking as a clean information-theoretic treatment of equalized-odds-style separation. ([jmlr.org](https://jmlr.org/tmlr/papers/))

- **arXiv cs.LG December 25 batch.** The Christmas posting was large—97 new submissions within 365 total entries—and unusually dense in theory/systems items: linear-attention computability, discrete-diffusion inference, interpretable tabular trees, algorithm-learning dynamics, long-context KV prediction, non-conservative OT for MoE routing, code-migration agents, geospatial benchmarks, and scientific operator learning. Several strongest items had already been delivered on December 25; the remaining high-value items are mainly in diffusion inference, interpretable tabular modeling, optimization dynamics, and long-context systems. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **arXiv cs.DB December 25 batch.** The database batch was smaller—five new submissions inside 15 total entries—but notable for applied agentic systems. Besides Scout, it included AutoPrepAI for explainable multi-agent data preprocessing and an exact optimization study for sound directly-follows-graph filtering in process mining. Scout is the clear signal: it combines knowledge graphs, agents, production telemetry, and DBMS bug reproduction rather than only synthetic testing. ([arxiv.org](https://arxiv.org/list/cs.DB/new))

## Section 3: Emerging Trends

- **Semantic-query systems are shifting from “call an LLM” to verifiable reuse, calibration, and execution planning.** Recent items around Farsight, UniBays, Semantic Views, ACTIS, OCTOPUS, Farsight, and now Scout suggest the DB community is converging on persistent semantic artifacts, audited labels, and query-plan-aware quality guarantees.

- **Tabular foundation model work is splitting into deployment mechanics and statistical semantics.** Recent weeks saw streaming TFMs, fine-tuning audits, weighted TFMs, posterior/epistemic TFMs, context-uncertainty, supervision targets, and data-regime studies. The center of gravity is no longer “does TabPFN beat XGBoost?” but “what exactly is the context, posterior, calibration, and deployment contract?”

- **Long-context efficiency is becoming a memory-system problem.** Predict-before-query KV retrieval, mapped pages, async attention, cotangent caching, vectorized KV stores, SSD-resident indexes, and direct-access attention all point to a shared bottleneck: moving the right memory at the right time.

- **Agent evaluation is moving from final-answer success to process evidence.** Recent work on CATCH, ASSAY, BranchCert, EffectPreconception, Scout, and database-agent contracts all treat trajectories, traces, intermediate states, and verifier evidence as first-class evaluation objects.

- **Representation-learning theory is increasingly about failure of decodability and compositionality.** Recent work on JEPA impossibility, decodable-but-noncompositional grid states, learned algorithm selection, and Turing-complete linear attention suggests a healthy shift from “can a probe decode it?” to “can the system use it compositionally?”

## Section 4: Worth Watching

- **Learning Instance-Specific Neural Decision Trees with Hypernetworks** — a tabular interpretability model that emits local, human-readable decision trees in the original feature space while approaching MLP/EBM-level performance. Worth suppressing as a likely recurring “interpretable tabular” item. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Neural Fiber Operators** — ICLR 2027 work recasting diffusion-MRI fiber-orientation reconstruction as spherical operator learning with antipodal symmetry and robust cross-cohort generalization. Useful as another scientific-foundation-model design pattern. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Non-Conservative Sinkhorn** — OT with edge-wise mass dissipation, with applications to transaction-cost portfolios and quality-weighted balanced MoE routing. The MoE-routing angle makes it broader than a pure OT paper. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Beyond Exchangeability: A Comprehensive Benchmark of Conformal Prediction Under Covariate Shifts** — a systematic benchmark across weighting, estimating-equation, conditional/shift-class, and DRO conformal methods; the reported high-dimensional failures are useful for calibration work. ([arxiv.org](https://arxiv.org/list/stat.ML/new))

- **Code Migration Benchmark** — a behavior-tested agent benchmark for autonomous program migration across modern languages and COBOL-to-Java, with anti-cheat checks and large model cost/accuracy variation. Worth tracking for process-level agent evaluation. ([arxiv.org](https://arxiv.org/list/cs.LG/new))

- **Design Principles for Sequence Models via Coefficient Dynamics** — now visible in TMLR December; a unifying dynamical-systems lens for Transformers, SSMs, gated linear RNNs, and attention-like mechanisms. ([arxiv.org](https://arxiv.org/abs/2510.09389?utm_source=openai))

## Section 5: Discord Highlights

**Dec 28 research brief**

Top papers:
1. **MORPH: Multimodal PDE Foundation Models and Applications to Physical Systems** — TMLR Featured/J2C signal for scientific foundation models over heterogeneous PDE data.
2. **MCMC-Guided Remasking for Discrete Diffusion** — principled MCMC view of parallel masked-diffusion inference.
3. **When Does Gradient Descent Find the Fastest Algorithm?** — bilinear networks as explicit learned algorithms; why optimization finds or misses Strassen-like structure.
4. **Keys Before Queries** — predicts KV importance before queries arrive to prefetch long-context memory off the critical path.
5. **Scout** — production DBMS bug-finding agents gated by telemetry and independent reproduction.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-28","type":"paper","title":"MORPH: Multimodal PDE Foundation Models and Applications to Physical Systems","authors_or_org":"Mahindra Singh Rautela, Alexander Most, Siddharth Mansingh, Bradley C. Love, Alexander Scheinker, Diane Oyen, Nathan A. DeBardeleben, Earl Lawrence, Ayan Biswas","url":"https://openreview.net/pdf?id=XZoYWHtXEC","memory":"Top 5 paper. Covered TMLR December 2026 Featured/J2C acceptance of MORPH, a multimodal PDE foundation model for heterogeneous 1D-3D spatiotemporal physical fields using component-wise convolution, inter-field cross-attention, and axial attention. Suppress TMLR/OpenReview/arXiv/code reposts unless architecture, certification, or empirical scope materially changes."}
{"date_delivered":"2026-12-28","type":"paper","title":"MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference","authors_or_org":"Yuchen Lou, Xiaotian Wang, Minshuo Chen, Chang-Han Rhee","url":"https://arxiv.org/abs/2612.39913","memory":"Top 5 paper. Covered ICLR 2027 / Dec 25 2026 arXiv paper BReSC on MCMC-grounded remasking for masked diffusion language models, drift bias, staleness bias, entropy-balanced detailed balance, and parallel inference. Suppress arXiv/code/ICLR/social reposts unless sampling theory or empirical results materially expand."}
{"date_delivered":"2026-12-28","type":"paper","title":"When Does Gradient Descent Find the Fastest Algorithm? Energy, Dynamics, and Catalysis","authors_or_org":"Wenkai Han","url":"https://arxiv.org/abs/2612.39951","memory":"Top 5 paper. Covered bilinear-network study of when training discovers fast algorithms such as Strassen-like multiplication; energy/weight-decay, kinetic training dynamics, catalysis via unit deletion/refitting, and SO(3)-equivariant layer speedups. Suppress arXiv/code/venue reposts unless theory or empirical scope materially changes."}
{"date_delivered":"2026-12-28","type":"paper","title":"Keys Before Queries: Predicting Key Importance for Long-Context LLM Inference","authors_or_org":"Mitchell Fream, Sun A Cho, Nathan Beckmann, Brandon Lucia","url":"https://arxiv.org/abs/2612.40067","memory":"Top 5 paper. Covered Predictive Sparse Attention for long-context LLM inference, predicting key importance before current query is available and prefetching KV entries from host memory. Suppress arXiv/code/venue/social reposts unless system implementation, model scope, or benchmark evidence materially changes."}
{"date_delivered":"2026-12-28","type":"paper","title":"Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS","authors_or_org":"Jyoti Leeka","url":"https://arxiv.org/abs/2612.40654","memory":"Top 5 paper. Covered Regression Scout production DBMS bug-finding workflow using telemetry ontologies, code knowledge graphs, parallel bug-hunting agents, independent tester agents, isolated reproduction, duplicate detection, and production-evidence gating. Suppress arXiv/venue/social reposts unless production evidence or system materially changes."}
{"date_delivered":"2026-12-28","type":"proceedings","title":"TMLR December 2026 late-month accepted papers update as of December 28","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered current visible top-of-page December 2026 TMLR additions including MAGIC-MASK, Does V-Space Diversity Improve Reasoning Under Tight KV-Cache Budgets, Separation-Utility Pareto Frontier, MORPH Featured/J2C, Heteroscedasticity of Denoising Score Matching, Dataset Condensation, AgentComp, Limited Benefits of Text-Teacher Supervision, and Design Principles for Sequence Models. Suppress repeat Dec 28 TMLR snapshot."}
{"date_delivered":"2026-12-28","type":"proceedings","title":"arXiv cs.LG December 25 2026 new-submission stream residual snapshot","authors_or_org":"arXiv cs.LG","url":"https://arxiv.org/list/cs.LG/new","memory":"Venue Watch. Covered residual Dec 25 cs.LG stream after suppressing already delivered Dec 25 items; highlighted BReSC, HNDT, fastest-algorithm dynamics, brain foundation model Jacobian lens, grid optimization FMs, unlearning with partial information, non-conservative Sinkhorn, code migration, predictive sparse attention, and related items. Suppress repeat broad stream summary."}
{"date_delivered":"2026-12-28","type":"proceedings","title":"arXiv cs.DB December 25 2026 new-submission stream","authors_or_org":"arXiv cs.DB","url":"https://arxiv.org/list/cs.DB/new","memory":"Venue Watch. Covered Dec 25 cs.DB batch including AutoPrepAI, Scout, exact sound edge filtering for process-mining directly-follows graphs, approximate subgraph counting, and related database items. Suppress repeat broad stream summary."}
{"date_delivered":"2026-12-28","type":"paper","title":"Learning Instance-Specific Neural Decision Trees with Hypernetworks","authors_or_org":"Simone Piaggesi, Francesco Spinnato, Martina Cinquini, Riccardo Guidotti","url":"https://arxiv.org/abs/2612.39928","memory":"Worth Watching. Covered HNDT as interpretable tabular model producing instance-specific human-readable decision trees via hypernetworks, with performance near MLPs and EBMs on tabular benchmarks. Suppress arXiv/code/venue reposts unless method or benchmark scope materially expands."}
{"date_delivered":"2026-12-28","type":"paper","title":"Neural Fiber Operators: Learning on Antipodally Symmetric Spherical Fiber Functions","authors_or_org":"Hao Tang, Haochang Zhu, Jianwei Chen, Chao Li","url":"https://arxiv.org/abs/2612.39812","memory":"Worth Watching. Covered ICLR 2027 paper on spherical operator learning for diffusion-MRI fiber orientation distributions with antipodal symmetry and robust cross-cohort generalization. Suppress arXiv/code/ICLR reposts unless method or evidence materially changes."}
{"date_delivered":"2026-12-28","type":"paper","title":"Non-Conservative Sinkhorn: Optimal Transport with Dissipation","authors_or_org":"Atithi Acharya, Yue Sun, Rudy Raymond, Javier Lopez-Piqueres, Brandon Augustino, Shouvanik Chakrabarti, Junhyung Lyle Kim, Charlie Che","url":"https://arxiv.org/abs/2612.40052","memory":"Worth Watching. Covered non-conservative OT/Sinkhorn solver with edge-wise mass dissipation, applications to portfolios and MoE routing, convergence and speedup claims. Suppress arXiv/code/venue reposts unless theory or applications materially expand."}
{"date_delivered":"2026-12-28","type":"benchmark","title":"Beyond Exchangeability: A Comprehensive Benchmark of Conformal Prediction Under Covariate Shifts","authors_or_org":"Yimin Zhao, Rui Wang, Jiuyao Lu, Kevin Z. Lin, Michael C. Wu","url":"https://arxiv.org/abs/2612.40461","memory":"Worth Watching benchmark. Covered systematic conformal prediction under covariate shift benchmark comparing weighting, estimating-equation, conditional/shift-class, and DRO conformal methods; noted high-dimensional poor-overlap failures. Suppress arXiv/code/package/venue reposts unless benchmark materially expands."}
{"date_delivered":"2026-12-28","type":"benchmark","title":"Code Migration Benchmark: Evaluating AI Models' Autonomous Code Migration Performance","authors_or_org":"Dilhan Salgado, Hung Tran, Langston Nashold, Rayan Krishnan","url":"https://arxiv.org/abs/2612.40054","memory":"Worth Watching benchmark. Covered behavior-tested autonomous code-migration benchmark across modern-language and COBOL-to-Java splits with anti-cheat checks and long-horizon agent sandbox results. Suppress arXiv/code/benchmark reposts unless task set or results materially expand."}
{"date_delivered":"2026-12-28","type":"paper","title":"Design Principles for Sequence Models via Coefficient Dynamics","authors_or_org":"Jerome Sieber, Antonio Orvieto, Melanie N. Zeilinger, Carmen Amo Alonso","url":"https://arxiv.org/abs/2510.09389","memory":"Worth Watching and TMLR December 2026 item. Covered coefficient-dynamics framework unifying Transformers, SSMs, gated linear RNNs, and attention-like mechanisms by studying time-varying linear-combination coefficients. Suppress TMLR/arXiv/code reposts unless theory or design principles materially change."}
{"date_delivered":"2026-12-28","type":"paper","title":"Separation-Utility Pareto Frontier: An Information-Theoretic Characterization","authors_or_org":"Shizhou Xu","url":"https://arxiv.org/abs/2602.04408","memory":"Worth Watching and TMLR December 2026 J2C item. Covered information-theoretic Pareto frontier between predictive utility and separation/equalized-odds-style fairness, with conditional mutual information regularizer. Suppress TMLR/arXiv/code reposts unless theory or empirical scope materially changes."}
```