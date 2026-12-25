## Section 1: Top 5 Papers

1. **Linear-Attention Transformers Are Turing Complete: A Machine-Checked Proof in Lean 4**  
   **Authors:** Shaotong Sun  
   **Venue/source/date:** arXiv, released December 25, 2026  
   **Link:** arXiv.  
   This is the cleanest theory item in today’s stream: a machine-checked Lean 4 proof that a fixed single-layer linear-attention transformer can simulate any partial recursive function under exact rational arithmetic and greedy chain-of-thought decoding. The construction simulates counter machines token by token; the attention state stores counters and the last token stores the machine label. The paper also sharply separates exact/unbounded precision from fixed precision: with fixed precision these models accept only regular languages, making numerical precision the hidden computational resource.  
   **Why you should care:** It is likely to become a reference point for debates about linear attention, recurrent state, delta rules, and what “computation” in efficient sequence models really means. ([arxane.org](https://arxane.org/cs.LG))

2. **Mixing Beats Cross-Fitting: Multiview Ensembles for Multimodal Tabular Learning**  
   **Authors:** Renat Sergazinov, Georgii Bulgakov, Artem Babenko  
   **Venue/source/date:** arXiv, released December 25, 2026  
   **Link:** arXiv.  
   Multimodal tabular learning increasingly means passing image/text embeddings into a tabular head, but fine-tuning encoders on the same data used to fit the tabular model creates a subtle train/test embedding shift. This paper argues that standard out-of-fold cross-fitting is awkward because independently tuned encoders live in different embedding spaces. The proposed **MMView** instead builds ensembles whose tabular heads receive views from frozen-encoder layers or jointly trained LoRA adapters, expanding the cost–accuracy frontier on MulTaBench.  
   **Why you should care:** This is a practical bridge between tabular foundation models and multimodal enterprise tables, and it highlights leakage/space-alignment issues that will recur in TFM deployment. ([arxane.org](https://arxane.org/cs.LG))

3. **Learning with Erasures**  
   **Authors:** Yiwen Kou, Yimeng Wang, Raghu Meka  
   **Venue/source/date:** arXiv, released December 25, 2026  
   **Link:** arXiv.  
   This paper studies distribution-free learning when each training example reveals its label but only a random subset of input coordinates, while test inputs are fully observed. For margin halfspaces on the unit ball, the authors characterize sample complexity as exponential in a dimension/margin tradeoff and give a matching statistical lower bound plus a proper polynomial-time learner in the sample size and dimension. The algorithm uses a low-degree convex polynomial loss with unbiased gradient estimates from erased samples.  
   **Why you should care:** It is a sharp missing-feature learning result that speaks directly to partially observed tabular, survey, EHR, and operational datasets. ([arxane.org](https://arxane.org/cs.LG))

4. **Adaptive Macro Learning**  
   **Authors:** Richa Rastogi, Thorsten Joachims  
   **Venue/source/date:** arXiv, released December 25, 2026  
   **Link:** arXiv.  
   Long-horizon agents often get sparse macro feedback but abundant micro feedback—clicks, partial task progress, preference snippets, intermediate evaluations. This paper asks when dense but imperfect micro feedback actually improves the macro objective rather than steering learning toward a proxy. It identifies conditions under which micro feedback is beneficial and proposes a principled gradient update that uses rich intermediate signals while preserving progress on the long-horizon outcome. Early experiments use a synthetic task to test adaptation under varying conditions.  
   **Why you should care:** It attacks the central credit-assignment problem in agent RL without pretending intermediate rewards are always aligned. ([arxane.org](https://arxane.org/cs.LG))

5. **Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning**  
   **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan  
   **Venue/source/date:** arXiv, released December 25, 2026  
   **Link:** arXiv.  
   Instead of asking an LLM to execute an algorithm in text, this paper asks it to write a single algorithmic step directly into the weights of a tiny looped transformer, then repeats that block as needed. The headline result is striking: on Maze-Hard, a 20K-weight written transformer reportedly solves all test mazes and extrapolates to much larger mazes, while gradient descent on the same architecture fails. The authors frame these written networks as known-solution objects for optimization and interpretability research.  
   **Why you should care:** It is a provocative alternative to training—programming weights as executable algorithmic artifacts—and a useful stress test for claims about looped transformers. ([arxane.org](https://arxane.org/cs.LG))

## Section 2: Venue Watch

- **arXiv cs.LG, December 25, 2026 new-submission stream.** Today’s cs.LG page lists **97 new papers**, plus cross-lists and replacements. The strongest clusters for Adam are: formal sequence-model theory, especially linear attention and looped transformers; multimodal/tabular learning; agent credit assignment and oversight; long-context sparse attention; and learning theory under partial observation. The stream is unusually rich in “systems-meets-theory” work: machine-checked linear-attention universality, LLM-written looped transformers, multimodal tabular ensemble leakage, erasure learning, and agent feedback alignment all appeared together. ([arxane.org](https://arxane.org/cs.LG))

- **TMLR December 2026 accepted-paper stream, current visible additions.** The live TMLR page shows a broad December batch spanning table reasoning, mixed-type causal testing, approximate inference, time-series structure, attribution, hallucination detection, diffusion/PDE inverse problems, online conformal time-series prediction, agent skills, and multimodal generation. Notable Adam-adjacent items include **Fortune: Formula-Driven Reinforcement Learning for LLM Reasoning over Complex Tables**, **GFCM: A Tail-Sensitive Mixed-Type Conditional Independence Test for Causal Discovery**, **Structure Matters More than Flexibility: Modeling Covariances for Efficient Approximate Inference**, **Attention-Based Feature Online Conformal Prediction for Time Series**, and **CausalTensor**. This month’s TMLR stream is not centered on one theme; it is a useful cross-section of inference, reliability, agents, and structured data. ([jmlr.org](https://www.jmlr.org/tmlr/papers/))

## Section 3: Emerging Trends

- **Tabular foundation models are now embedded in multimodal and reliability pipelines.** The newest work is less about raw TabArena accuracy and more about embeddings, multimodal columns, context uncertainty, fine-tuning, missingness, and deployment leakage.

- **Agent research is converging on credit assignment plus auditability.** Adaptive Macro Learning, Audit Starvation, Scout-and-Probe, and recent data-agent contract papers all point to the same failure: average success metrics hide the information-routing and oversight problem.

- **Looped/recurrent computation is becoming a serious theory-and-systems axis.** Recent papers ask what parameter revisiting, looped blocks, direct-access attention, and written weight programs buy beyond just more depth.

- **Semantic query processing is moving from “LLM calls in SQL” to statistical systems.** The best recent database work emphasizes calibrated reuse, semantic views, tag models, precision/recall guarantees, and plan-level optimization rather than prompt engineering.

- **Representation evaluation is getting more adversarial.** Papers on decodable-but-noncompositional states, JEPA failure modes, SAE hidden polysemanticity, and exact concept benchmarks show a shift from “is it linearly decodable?” to “does it support the intended computation?”

## Section 4: Worth Watching

- **Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems** — online self-training monitor for compromised agents under prompt-injection and poisoned-retrieval scenarios; worth tracking as a label-free alternative to activation monitors. ([arxane.org](https://arxane.org/cs.LG))

- **Group Advantage-Invariance Policy Optimization** — hierarchical RLVR objective that lets a discrete verifier determine update sign while continuous preference rewards scale magnitude, intended to prevent UX reward models from suppressing verifier learning. ([arxane.org](https://arxane.org/cs.LG))

- **Audit Starvation** — shows budget-constrained oversight can miss whole violation types even when aggregate recall looks good; this is directly relevant to agent governance and selective auditing. ([arxane.org](https://arxane.org/cs.LG))

- **MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory** — persistent mutation memory for agent prompt/workflow evolution; likely to reappear in agent self-improvement discussions. ([arxane.org](https://arxane.org/cs.LG))

- **VegBench** — a geospatial ecological benchmark built from expert vegetation surveys; adjacent, but a strong example of domain-expert evaluation at fine semantic resolution. ([arxane.org](https://arxane.org/cs.LG))

## Section 5: Discord Highlights

**Dec 25 brief — Top 5 papers**

1. **Linear-Attention Transformers Are Turing Complete** — Lean-checked proof that exact-precision linear attention can simulate partial recursive functions.  
2. **Mixing Beats Cross-Fitting** — multiview ensembles avoid encoder-overfit leakage in multimodal tabular learning.  
3. **Learning with Erasures** — sharp theory for learning from partially observed feature vectors.  
4. **Adaptive Macro Learning** — principled use of dense micro feedback for sparse long-horizon objectives.  
5. **Looped Weight-Space Programming** — LLMs write tiny looped transformer weights that execute algorithms.

Full brief: <link inserted by workflow>

```delivered_items_jsonl
{"date_delivered":"2026-12-25","type":"paper","title":"Linear-Attention Transformers Are Turing Complete: A Machine-Checked Proof in Lean 4","authors_or_org":"Shaotong Sun","url":"https://arxiv.org/abs/2612.39772","memory":"Top 5 paper. Covered Dec 25 2026 arXiv paper proving in Lean 4 that exact-rational linear attention, normalized linear attention, and delta-rule variants can simulate partial recursive functions via counter-machine construction; fixed precision collapses to regular-language power. Suppress arXiv/code/venue/social reposts unless proof, precision model, or architecture scope materially changes."}
{"date_delivered":"2026-12-25","type":"paper","title":"Mixing Beats Cross-Fitting: Multiview Ensembles for Multimodal Tabular Learning","authors_or_org":"Renat Sergazinov, Georgii Bulgakov, Artem Babenko","url":"https://arxiv.org/abs/2612.40043","memory":"Top 5 paper. Covered MMView for multimodal tabular learning with image/text embeddings and tabular foundation model heads; addresses target-encoder overfit leakage and cross-fitting incompatibility by mixing frozen-layer and jointly trained LoRA-adapter views. Suppress arXiv/code/venue/social reposts unless method, MulTaBench results, or TFM integration materially changes."}
{"date_delivered":"2026-12-25","type":"paper","title":"Learning with Erasures","authors_or_org":"Yiwen Kou, Yimeng Wang, Raghu Meka","url":"https://arxiv.org/abs/2612.39885","memory":"Top 5 paper. Covered theory of learning from samples with randomly erased input coordinates and full labels, with margin-halfspace sample complexity exp(Theta_q(min{d,1/sqrt(gamma)})), matching lower bound, and polynomial-time proper learner using unbiased gradient estimates. Suppress future arXiv/venue reposts unless theory or algorithm materially changes."}
{"date_delivered":"2026-12-25","type":"paper","title":"Adaptive Macro Learning","authors_or_org":"Richa Rastogi, Thorsten Joachims","url":"https://arxiv.org/abs/2612.40148","memory":"Top 5 paper. Covered long-horizon interactive learning framework identifying when dense imperfect micro feedback can improve sparse macro objectives and proposing a gradient method that preserves macro-level performance. Suppress arXiv/code/venue/social reposts unless conditions, theory, or agent/recommender experiments materially expand."}
{"date_delivered":"2026-12-25","type":"paper","title":"Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning","authors_or_org":"Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan","url":"https://arxiv.org/abs/2612.41432","memory":"Top 5 paper. Covered method where an LLM writes one algorithmic step into weights of a tiny looped transformer; reported Maze-Hard perfect success and extrapolation to huge mazes, with code/weights. Suppress arXiv/code/social/venue reposts unless written-transformer method, algorithm suite, or evidence materially changes."}
{"date_delivered":"2026-12-25","type":"proceedings","title":"arXiv cs.LG new-submission stream for December 25 2026","authors_or_org":"arXiv cs.LG / arXane mirror","url":"https://arxane.org/cs.LG","memory":"Venue Watch. Covered Dec 25 2026 cs.LG stream with 97 new papers and clusters in linear-attention theory, multimodal/tabular learning, learning with erasures, long-horizon agent feedback, looped/weight-programmed transformers, sparse attention, and agent oversight. Suppress repeat broad daily stream summary."}
{"date_delivered":"2026-12-25","type":"proceedings","title":"TMLR December 2026 accepted papers visible stream as of December 25","authors_or_org":"Transactions on Machine Learning Research","url":"https://jmlr.org/tmlr/papers/","memory":"Venue Watch. Covered current visible TMLR December 2026 stream including Fortune, GFCM, Structure Matters More than Flexibility, Controllable Attribute-Guided Image Generation with Causal Modeling, UHP Detection, InfiniteHiP, Attention-Based Feature Online Conformal Prediction for Time Series, CausalTensor, and other inference/agent/reliability items. Suppress repeat Dec 25 TMLR snapshot unless materially new December additions appear."}
{"date_delivered":"2026-12-25","type":"paper","title":"Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems","authors_or_org":"Terry Feng, Yuxiao Li, Di Wu","url":"https://arxiv.org/abs/2612.39801","memory":"Worth Watching. Covered label-free online self-training monitor for compromised multi-agent systems under prompt injection and poisoned retrieval, using calibration windows, scout/probe pseudo-labeling, and isolation of flagged agents. Suppress arXiv/code/venue/social reposts unless monitor assumptions, benchmark, or results materially change."}
{"date_delivered":"2026-12-25","type":"paper","title":"Group Advantage-Invariance Policy Optimization","authors_or_org":"Hao Li, Tianliang Lv, Xinran He, Zhengkun Zhang, Gangqiang Hu, Dai Dai, Ju Huo","url":"https://arxiv.org/abs/2612.40728","memory":"Worth Watching. Covered GAIPO for RLVR/post-training: discrete verifier fixes update sign while continuous preference reward scales advantage magnitude to avoid verifier suppression by UX reward models. Suppress arXiv/code/social/venue repeats unless objective, theory, or experiments materially expand."}
{"date_delivered":"2026-12-25","type":"paper","title":"Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It","authors_or_org":"Aymen Fakhreddine","url":"https://arxiv.org/abs/2612.41276","memory":"Worth Watching. Covered oversight/auditing paper showing score-ranked budgeted audits can miss entire violation types despite good aggregate recall, with robust LP remedies over monitor-score strata. Suppress arXiv/code/venue/social reposts unless audit benchmark or remedy materially changes."}
{"date_delivered":"2026-12-25","type":"paper","title":"MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory","authors_or_org":"Amin Nikanjam, Ching-Ting Tsai, Bradley Rose, Soroosh Shahtalebi","url":"https://arxiv.org/abs/2612.40020","memory":"Worth Watching. Covered persistent mutation-experience memory for evolving LLM-agent instructions/workflows, recording parent-child mutations, reflections, textual changes, outcomes, and objective changes. Suppress arXiv/code/social/venue reposts unless memory mechanism or evaluation materially expands."}
{"date_delivered":"2026-12-25","type":"benchmark","title":"VegBench: Evaluating the Ecological Resolution of Geospatial Models with Expert Field Surveys","authors_or_org":"Lauren E. Gillespie, Elena Sierra, Kevin Valencia, Sherrie Wang, Sara Beery","url":"https://arxiv.org/abs/2612.40122","memory":"Worth Watching benchmark. Covered geospatial ecological-resolution benchmark built from expert California vegetation surveys, testing whether geo foundation models recover fine vegetation alliances beyond coarse ecosystems. Suppress arXiv/code/dataset/venue reposts unless benchmark materially expands."}
```