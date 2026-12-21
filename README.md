![Ran Lu — Robotics, language and evaluation](header.svg)

I study how robots interpret human motion and how language agents find evidence. Across both fields, I want to know **which part of a system actually explains a gain in performance**.

[Motion retargeting](https://github.com/lllllllllLLLLLR/v2d-motion-and-calibration)　·　[Contact simulation](https://github.com/lllllllllLLLLLR/robot-contact-and-planning)　·　[Multi-step search](https://github.com/lllllllllLLLLLR/search-r1-ir-evaluation)

## Education and project timeline

### 2021–2025　Fudan University · Linguistics

I studied how English expresses quantity in context. My [2025 thesis on universal quantification](https://github.com/lllllllllLLLLLR/english-quantifier-semantics) examined **1,110 sentences across ten patterns** through syntax, semantics and pragmatics. The linked notebooks explore related language features. I also worked on [bilingual syntax](https://github.com/lllllllllLLLLLR/bilingual-syntax-annotation) and [image classification](https://github.com/lllllllllLLLLLR/image-classification-experiments).

### Late 2025　Statistical modelling and spatial prediction

Experiments in [bird monitoring](https://github.com/lllllllllLLLLLR/bird-monitoring-and-inference) and [dimensionality reduction](https://github.com/lllllllllLLLLLR/pca-and-feature-maps) explore how sampling and feature selection affect an analysis. In the [flood prediction project](https://github.com/lllllllllLLLLLR/multiscale-flood-evaluation), I compared two sets of probability grids. Before interpreting their differences, I checked whether both runs described the same places and times.

### 2026–2027　Université Paris-Saclay · Master’s in Artificial Intelligence

My current interests span robot simulation, retrieval and model evaluation. In [NVIDIA Video-to-Data experiments](https://github.com/lllllllllLLLLLR/v2d-motion-and-calibration), I explore how motion noise affects retargeting. In [robotics](https://github.com/lllllllllLLLLLR/robot-contact-and-planning), I use small contact and planning tests to examine how numerical choices affect motion. In [Search-R1](https://github.com/lllllllllLLLLLR/search-r1-ir-evaluation), I examine whether extra search steps help a model find missing evidence.

<details>
<summary>Full timeline · 23 linked projects</summary>

Dates below refer to archived source files or reported experiments. Where earlier records are unavailable, the GitHub creation month is marked explicitly.

| Period | Work |
| --- | --- |
| Sep 2024 – Apr 2025 | [Image classification](https://github.com/lllllllllLLLLLR/image-classification-experiments) · [Bilingual syntax](https://github.com/lllllllllLLLLLR/bilingual-syntax-annotation) · [English quantifiers](https://github.com/lllllllllLLLLLR/english-quantifier-semantics) |
| Oct – Nov 2025 | [Relational queries](https://github.com/lllllllllLLLLLR/relational-query-design) · [Bird monitoring](https://github.com/lllllllllLLLLLR/bird-monitoring-and-inference) |
| Nov – Dec 2025 | [PCA and feature maps](https://github.com/lllllllllLLLLLR/pca-and-feature-maps) · [Flood probability grids](https://github.com/lllllllllLLLLLR/multiscale-flood-evaluation) |
| Nov 2025 – Mar 2026 | [Tabular validation](https://github.com/lllllllllLLLLLR/tabular-pipeline-validation) |
| Jan – Feb 2026 | [Trees and boosting](https://github.com/lllllllllLLLLLR/decision-trees-and-boosting) · [Text similarity and detection](https://github.com/lllllllllLLLLLR/text-similarity-and-detection) · [Regional sentiment](https://github.com/lllllllllLLLLLR/llm-regional-sentiment) · [Grain classification](https://github.com/lllllllllLLLLLR/grain-classification-calibration) |
| Feb – Apr 2026 | [Sepsis evidence graph](https://github.com/lllllllllLLLLLR/sepsis-evidence-graph) · [Neural networks in NumPy](https://github.com/lllllllllLLLLLR/numpy-neural-networks) · [Hybrid retrieval](https://github.com/lllllllllLLLLLR/hybrid-passage-retrieval) |
| Oct 2026 · GitHub | [Robot camera diagnostics](https://github.com/lllllllllLLLLLR/robot-camera-diagnostics) · [Audio filtering](https://github.com/lllllllllLLLLLR/audio-filtering-and-tuning) · [French tokenization](https://github.com/lllllllllLLLLLR/french-tokenization-and-parsing) · [Language agent memory](https://github.com/lllllllllLLLLLR/streaming-icl-memory) · [V2D motion and calibration](https://github.com/lllllllllLLLLLR/v2d-motion-and-calibration) · [Robot contact and planning](https://github.com/lllllllllLLLLLR/robot-contact-and-planning) · [French medical NER](https://github.com/lllllllllLLLLLR/french-medical-ner) |
| Dec 2026 · GitHub | [Search-R1 evaluation](https://github.com/lllllllllLLLLLR/search-r1-ir-evaluation) |

</details>

## Research in focus

**[How does noise affect robot motion?](https://github.com/lllllllllLLLLLR/v2d-motion-and-calibration)** I examine motion retargeting on CPU and check the numerical consistency of six camera models. The camera check uses synthetic rays. Physical calibration accuracy requires independent image observations.

**[Why did another search help?](https://github.com/lllllllllLLLLLR/search-r1-ir-evaluation)** On 300 HotpotQA questions, exact match rose from **37.3% to 45.0%**. The share of questions with both supporting passages in the top three rose from **41.3% to 65.3%**. Ranking performance declined on ArguAna.

## Projects by research area

### Robotics and embodied AI

- **[V2D motion and calibration](https://github.com/lllllllllLLLLLR/v2d-motion-and-calibration)** — Check six camera models and track how noise affects motion retargeting.
- **[Robot contact and planning](https://github.com/lllllllllLLLLLR/robot-contact-and-planning)** — Explore contact geometry and shortest paths across angular boundaries.
- **[Robot camera diagnostics](https://github.com/lllllllllLLLLLR/robot-camera-diagnostics)** — Handle dropped MJPEG frames and release camera resources.

### Language agents and retrieval

- **[Search-R1 evaluation](https://github.com/lllllllllLLLLLR/search-r1-ir-evaluation)** — Separate evidence discovery from answer generation on 300 questions.
- **[Language agent memory](https://github.com/lllllllllLLLLLR/streaming-icl-memory)** — Compare fixed prompts and remembered examples on a 92-question stream.
- **[Hybrid retrieval](https://github.com/lllllllllLLLLLR/hybrid-passage-retrieval)** — Evaluate BM25, embeddings and rank fusion with shared relevance judgments.
- **[Regional sentiment](https://github.com/lllllllllLLLLLR/llm-regional-sentiment)** — Rebuild 46 entropy estimates from anonymized label counts.

### NLP and linguistics

- **[French medical NER](https://github.com/lllllllllLLLLLR/french-medical-ner)** — Compare static word vectors and BERT on strict entity boundaries.
- **[Sepsis evidence graph](https://github.com/lllllllllLLLLLR/sepsis-evidence-graph)** — Trace 79 extracted records to 19 source identifiers.
- **[English quantifiers](https://github.com/lllllllllLLLLLR/english-quantifier-semantics)** — Explore syntactic and lexical cues in English quantification.
- **[French tokenization](https://github.com/lllllllllLLLLLR/french-tokenization-and-parsing)** — Follow byte-pair merges and analyze phrase structure.
- **[Bilingual syntax](https://github.com/lllllllllLLLLLR/bilingual-syntax-annotation)** — Compare word boundaries, dependencies and noun phrase fields.
- **[Text similarity and detection](https://github.com/lllllllllLLLLLR/text-similarity-and-detection)** — Examine where cosine distance fails as an authorship signal.

### Vision, signals and scientific data

- **[Grain classification](https://github.com/lllllllllLLLLLR/grain-classification-calibration)** — Compare accuracy and confidence calibration across six classifiers.
- **[Flood probability grids](https://github.com/lllllllllLLLLLR/multiscale-flood-evaluation)** — Check grid alignment and isolate disagreement between spatial predictions.
- **[Image classification](https://github.com/lllllllllLLLLLR/image-classification-experiments)** — Inspect confusion patterns and compare feature representations.
- **[Audio filtering](https://github.com/lllllllllLLLLLR/audio-filtering-and-tuning)** — Study how feedback changes echoes and how pitch estimates fail.
- **[Bird monitoring](https://github.com/lllllllllLLLLLR/bird-monitoring-and-inference)** — Distinguish changes in observations from changes in survey effort.

### Machine learning and data systems

- **[Neural networks in NumPy](https://github.com/lllllllllLLLLLR/numpy-neural-networks)** — Check convolution gradients against PyTorch.
- **[Trees and boosting](https://github.com/lllllllllLLLLLR/decision-trees-and-boosting)** — Trace decision rules and compare three boosting losses.
- **[PCA and feature maps](https://github.com/lllllllllLLLLLR/pca-and-feature-maps)** — Choose a projection using validation accuracy and inspect reconstruction.
- **[Tabular validation](https://github.com/lllllllllLLLLLR/tabular-pipeline-validation)** — Keep preprocessing inside each training fold.
- **[Relational queries](https://github.com/lllllllllLLLLLR/relational-query-design)** — Check how joins change the meaning of a count.
