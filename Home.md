I have rewrote the answers from the .docx that we had previously since I think they are really nice and on point.

# mjAc

## Weaknesses
1. Limited **scope of relation types**, which also limits how far the **evaluation protocol generalizes**. All four relation categories (directional, proximity, comparative, depth) are geometric, and they are often applied to object pairs with no natural connection (e.g., “the backpack is above the parking meter”). Testing such pairs is reasonable, but the benchmark should also include relations between semantically connected objects, such as interactions (“a person holding a cup”) or containment (“a cat inside a box”), as in the non-spatial category of T2I-CompBench++. **Object-level negation** (e.g., “a desk with no laptop”) is also missing. Because the evaluator verifies relations only through detection and geometry, it is unclear how it would extend to these relation types, which limits its use beyond the current benchmark.

2. **Limited novelty**. Negation in text-to-image generation has already been studied (NegGenBench, NEG-TTOI, LMD), and the evaluation pipeline follows GenEval’s detector-based design. The main contribution therefore narrows to the matched-polarity setup and the extension of negation from objects to attributes and relations.

## Questions

In general, I think this work has good potential, and its value would increase substantially with a higher quality and more natural prompt set. My suggestions:

1. **Add a paraphrased subset.** Keep the templated prompts as the controlled core, but add LLM-paraphrased versions of a subset (e.g., “a cup that isn’t red,” “a cup in any color except red”), checked to preserve meaning. Showing that the conclusions hold across phrasings would confirm the results reflect negation rather than the “non-X” template. NegBench (Alhamoud et al., 2025), already cited in the paper, uses a similar pipeline.

2. **Broaden relation and attribute coverage.** Add non-geometric relations such as interactions (“holding”), containment (“inside”) and support (“on top of”), as in T2I-CompBench++, and extend the color vocabulary with missing values such as gray and gold.

3. **Add a counter-prior subset.** Include negations that are uncommon with real-world co-occurrences, such as “a polar bear not surrounded by ice” or “a banana that is not yellow.” This is closer to the applications scenarios and could be harder for the model to follow.

---

## Response
We thank the reviewer for the helpful suggestions. We added paraphrase and counter-prior tests. Line references refer to the submission.

**W1/Q2. Relation scope, object negation, vocabulary.** We agree that broader relations would extend coverage; we list them as future work in the paper (App. F). Natural combinations are included: the dataset contains, e.g., yellow bananas and wooden tables and their negations, since Qwen3-30B keeps combinations that are plausible or unusual but depictable (App. A.1, L. 795–806). We chose relations that can be verified from 2D geometry and depth. Inside is often hidden unless the box is transparent, and holding and on top of need contact, which masks cannot confirm when objects overlap; on top of is also close to our above. Adding these relations would require a new evaluation approach, most likely with some 3D understanding to verify them. Object negation is covered by NegGenBench, Neg-TtoI, and LMD; we target a complementary study: negated attributes and relations while every named object stays in the image. Colors follow GenEval, and gray is already an answer-only value (Table 15, L. 1473), so gray objects are not forced into another color. Gold and many other values could be added to the same pipeline, but any benchmark must fix a finite vocabulary; we chose GenEval's for comparability.

**W2. Contribution relative to prior work.** The table compares NegT2IBench with prior benchmarks.

| Benchmark | Neg. / total | Prompt type (how negation is written) | Negated target | Polarity matched | Load varied | Neutral control | All objects kept |
|---|---|---|---|:-:|:-:|:-:|:-:|
| NegGenBench | 200 pairs | Positive prompt + separate negative prompt as extra input (“bike” / “wheels”) | Object parts | ✗ | ✗ | Partial: run without the negative prompt | ✓ |
| Neg-TtoI | 2,000/2,000 | COCO captions rewritten with “without”, “no” | Object, scene | ✗ | ✗ | ✗ | ✓ |
| LMD | 10 | Template “a scene without [object]” | Object | ✗ | ✗ | ✗ | ✗ |
| NegationCLIP | 107/107 | Short prompts with “not” | Object, action, attribute | ✗ | ✗ | ✗ | ✓ |
| GenAI-Bench | 347/1,600 | Free-form prompts; negation is one skill tag among several | Object, attribute, action | ✗ | ✗ | ✗ | ✗ |
| UniGenBench++ | 65/600 | Free-form prompts; negation is one test point among several | Object/part, action | ✗ | ✗ | ✗ | ✗ |
| TIIF-Bench | 235/5,000 | Free-form instructions | Object, action (color identifies the object) | ✗ | ✗ | ✗ | ✗ |
| PosEval (Neg) | 100/600 | GenEval template + “A is not left of B” | One directional relation | ✓ | ✗ | ✗ | ✓ |
| NegT2IBench | 3,600/4,800 | Templates “a non-red cup”, “A is not above B”; same wording at every polarity | Color, material; directional, proximity, comparative, depth | ✓ | ✓ (1–4) | ✓ (new) | ✓ |

Prior benchmarks mostly negate objects, scenes or actions; only PosEval matches negated with positive prompts, for one directional relation, and none varies load under negation or has a full neutral control. NegT2IBench combines these controls for attributes and relations, keeping all objects at matched statement/object counts, with checks validated by polarity (11 models, 211,200 images). The new neutral control shows that negation attracts the forbidden content: denied color appears in 12.7% of neutral and 67.2% of negated images; for proximity and comparative, negation has no measurable effect (reply to NnSX, Q3a).


**Q1. Paraphrases.** We agree that wording needs testing. We rewrote all 1,200 negated attribute prompts, at every load, from “non-X” to “X that is not…” (52,800 images, 11 models). The conclusions hold: negated accuracy stays below affirmative for 11/11 models (color) and 8/11 (material) in both wordings, with overall accuracy rising from 14.8 to 20.5 (color) and 24.6 to 26.9 (material). Wording changes the gap's size in both directions. Load-1 accuracy change (pp):

| Model | Color | Material |
|---|---:|---:|
| FLUX.2-dev | +16.8 | +13.7 |
| FLUX.2-klein | +11.8 | +6.2 |
| HiDream | +1.2 | −10.0 |
| SD 3.5 | +3.0 | −9.1 |
| Other 7 models | −4.0 to +5.5 | −6.7 to +8.7 |

**Q3. Counter-prior subset: denied value occurrence (%).** We agree that counter-prior cases are useful. From the new neutral images, we measured each value's prior (how often it appears unprompted) and grouped Load-1 negations by it.

| Neutral prior | Color | Material |
|---|---:|---:|
| Below 5% | 63.7 | 22.2 |
| At least 50% | 79.6 | 85.6 |

Stronger priors increase failures, and negation amplifies the prior (a color drawn in under 5% of neutral images appears in 63.7% once denied).
The benchmark already contains counter-prior examples: the denied color appears in 91.0% of images for “non-yellow banana”, 98.7% for “non-orange carrot”, 90.3% for “non-red apple” and 100% for “non-brown bear”.
As the reviewer expected, counter-prior cases are harder, but priors alone do not explain failures. We report this subset separately in the revision.

# NnSX
## Questions

1. **Clarification and reanalysis:** Were the remaining 460 human-annotated images untouched by all evaluator selection and calibration decisions? What are the evaluator agreement and polarity-specific error rates when the 140 calibration images are excluded?

2. **Additional validation:** Can a stratified human audit establish how often each reported failure category reflects a genuine generator error rather than a detection, counting, classification, mask, or geometry error? Does the conclusion about forbidden-content violations remain after this distinction?

3. **Additional experiments:** Do the negation findings persist relative to neutral prompts that preserve the objects but omit the tested attribute or relation? For depth, do the conclusions persist when unresolved cases are reported separately rather than automatically accepted for negated statements?

---

## Response

We thank the reviewer for the detailed and constructive feedback. We conducted additional analyses to assess held-out evaluator agreement, validate failure categories against human annotations, investigate neutral-prompt baselines, and examine the effect of unresolved depth relations.

### Q1. Held-Out Evaluator Validation

**Calibration separation.** No thresholds or constants were fitted using the 460 held-out images. The relation constants were calibrated exclusively on the 140 calibration images (Table 17).

We also correct our description of the calibration set: **107 images received unanimous human agreement, while 33 received a 2–1 majority**.

**Image-level agreement.** We recomputed agreement against the three-annotator majority, excluding the calibration images:

| Subset | Images | Accuracy | Cohen's κ [95% CI] |
|---|---:|---:|---:|
| All images | 600 | 87.2% | 72.0 [66.1, 77.7] |
| **Held-out** | **460** | **86.5%** | **71.0 [64.1, 78.1]** |
| Calibration | 140 | 89.3% | 75.3 [62.7, 86.2] |
| Human leave-one-out (held-out) | 460 | 86.6% | 68.4 |

The difference between held-out and calibration agreement is **−4.3 κ [−17.1, +10.6]**, which is not statistically significant.

**Polarity-specific agreement on held-out images:**

| Statement polarity | Statements | Accuracy | Cohen's κ [95% CI] |
|---|---:|---:|---:|
| Affirmative | 1,707 | 90.2% | 65.2 [60.1, 70.1] |
| Negated | 384 | 78.6% | 57.2 [48.8, 65.1] |

At image level, the evaluator produces approximately **36 false passes and 26 false failures** on the held-out set.

**Conclusion.** Excluding the calibration images does not materially change evaluator agreement. The held-out image-level κ of 71.0 remains comparable to the full-set κ of 72.0, with no statistically significant calibration-to-held-out difference.

We also correct Table 13, which used an earlier attribute classifier: with the paper's evaluator, negated-statement agreement on all 600 images is **80.5% accuracy (κ = 61.0)**.

### Q2. Human Validation of Failure Categories

**Experiment.** We audited all **671 evaluator-failed statements** from the 600 human-annotated images against the three-annotator majority.

We excluded 70 statements where humans identified missing or duplicated objects, making the corresponding attribute or relation judgment inapplicable. This leaves **601 valid statements**.

The original images were sampled by model and category rather than failure label. We therefore report human confirmation separately for each failure category and reweight the results to the full benchmark's failure distribution.

**Results:**

| Evaluator failure category | Benchmark share | Human-confirmed | Confirmation rate [95% CI] |
|---|---:|---:|---:|
| Negated violated (forbidden content) | 41.5% | 195/260 | 75.0% [69.4, 79.9] |
| Positive violated | 25.9% | 106/134 | 79.1% [71.5, 85.1] |
| Over-count | 15.0% | 75/115 | 65.2% [56.1, 73.3] |
| Undetected object | 12.6% | 41/55 | 74.5% [61.7, 84.2] |
| Dead-zone failure | 5.0% | 24/37 | 64.9% [48.8, 78.2] |

For forbidden-content violations specifically:

- **Attributes:** 90.1% (64/71) confirmed by humans.
- **Relations:** 69.3% (131/189) confirmed by humans.

**Key findings:**

- **74.0% [70.5, 77.6]** of evaluator failure labels are human-confirmed after reweighting.
- Among human-confirmed failures, **forbidden-content violations remain the largest category at 42.0% [39.6, 44.3]**, compared with 41.5% in the original evaluator-based analysis.
- Of the 160 unconfirmed labels, the largest sources of disagreement are 2D relation geometry (47), depth (45), and counting (40), followed by detector misses (14) and attribute classification (14).

**Conclusion.** The central finding remains unchanged after distinguishing evaluator decisions from human-confirmed failures: **rendering forbidden content is still the largest failure category**.

We clarify the original statement about dead zones and report these human-confirmed rates alongside the failure analysis.

**Limitation.** This is a post-stratified audit of existing annotations, not a newly collected sample stratified by failure category. The smaller categories consequently have wider confidence intervals.

### Q3. Neutral-Prompt Controls and Unresolved Depth Relations

#### Q3a. Do Negation Findings Persist Relative to Neutral Prompts?

**Experiment.** We generated neutral prompts containing the same objects but omitting the tested attribute or relation:

- **Attributes:** "a photo of a non-red pizza" → "a photo of a pizza".
- **Relations:** "A is not behind B" → "a photo of A and B".

The experiment covers **3,476 neutral attribute images** (79 unique objects) and **13,200 neutral relation images** (300 unique object-pair prompts), across all 11 models. Seeds were matched, and the same evaluator was used.

**Results.** The following table reports how often the forbidden attribute or relation appears in neutral versus negated generations, pooled across models.

| Category | Neutral | Negated | Difference [95% CI] |
|---|---:|---:|---:|
| Color | 12.7% | 67.2% | +54.5 [52.0, 57.1] |
| Material | 26.9% | 43.3% | +16.1 [14.0, 18.2] |
| Directional | 23.1% | 45.6% | +22.4 [20.0, 24.9] |
| Depth | 37.5% | 45.8% | +8.3 [6.1, 10.4] |
| Proximity | 47.1% | 47.1% | +0.0 [−1.4, 1.6] |
| Comparative | 55.7% | 54.7% | −0.9 [−2.8, 0.9] |

**Key findings:**

- **Negation increases forbidden-content generation:** The increase is significant for 11/11 models in color, 9/11 in material, 8/11 in directional, and 6/11 in depth. No model shows a significant decrease.
- **Failures exceed default generation tendencies:** For example, color accuracy on the negated requirement drops from **83.7% for neutral prompts to 31.3% for negated prompts**.
- **Proximity and comparative show no measurable negation effect:** Their negated accuracies are consistent with default generation, so successful cases should not necessarily be interpreted as negation-following.

**Conclusion.** The neutral control demonstrates that models do not merely ignore negation and revert to their default outputs. For color, material, directional, and depth, explicitly naming a forbidden value or relation makes its appearance more likely. For proximity and comparative, the negation has no measurable effect.

#### Q3b. Do Depth Findings Persist When Unresolved Cases Are Separated?

**Reanalysis.** We re-scored the stored depth evaluations under two protocols:

1. **Original:** Unresolved negated depth relations count as passes.
2. **Strict:** Unresolved negated depth relations count as failures.

**Results:**

| Depth accuracy | Original protocol | Strict protocol |
|---|---:|---:|
| Affirmative | 41.7% | 41.7% |
| Negated | 44.0% | 21.8% |

- **974 of 4,400 negated depth images (22.1%)** pass solely because the depth relation is unresolved.
- Under the original protocol, 5 models achieve higher negated than affirmative depth accuracy; under the strict protocol, only SD 1.5 does.
- Excluding unresolved images gives **28.1% negated accuracy**, compared with 41.7% affirmative accuracy.

**Additional human validation.** Since treating all unresolved cases as failures represents the opposite extreme, we collected **200 additional images**, each evaluated by three annotators.

The sample includes 130 unresolved depth passes, 40 resolved depth passes, and 30 directional dead-zone passes. Statements are included only when humans confirm that both objects appear exactly once.

Combining the new annotations with the original 600-image study:

| Negated depth pass type | Human-confirmed | Confirmation rate [95% CI] |
|---|---:|---:|
| Unresolved (dead-zone) | 113/141 | 80.1% [73, 86] |
| Another depth relation resolved | 49/51 | 96% [87, 99] |

Thus, most unresolved depth passes are correct, but approximately **one in five is not**.

Weighting unresolved passes by the observed human confirmation rate gives **39.6% negated depth accuracy**, below the **41.7% affirmative accuracy**.

**Conclusion.** The apparent depth negation advantage in the original evaluation arises from unresolved measurements rather than better model performance on negation. Separating unresolved cases, or weighting them by human confirmation, restores the polarity deficit. We therefore withdraw the interpretation that depth relations are easier to negate and report both evaluation protocols and the human validation results.

# L5jw
## Question

**Comparison with a compact VLM:** How does the proposed evaluator compare with a modern 4B-class judge, such as Qwen3-VL-4B-Instruct, using the same positively phrased per-element questions as the stronger VLM baselines? Please compare both methods on the 460 images excluded from threshold fitting, reporting image-level and negated-statement agreement with uncertainty estimates, alongside measured peak GPU memory and per-image latency under a common hardware and timing protocol, with numerical precision specified. This comparison would materially affect my assessment of whether the specialized evaluator provides a meaningful accuracy–cost advantage over a compact off-the-shelf alternative.

---

## Response

We thank the reviewer for this suggestion. We conducted the requested comparison with **Qwen3-VL-4B-Instruct**, extending it to **InternVL3.5-4B** and **Qwen3-VL-2B**, using the same 460 held-out human-annotated images and evaluation protocol.

### 1. Experimental Setup

- **Evaluation data:** 460 images excluded from evaluator threshold fitting, compared against the three-annotator majority.
- **VLM judges:** Qwen3-VL-4B-Instruct, InternVL3.5-4B, and Qwen3-VL-2B, using the same positively phrased per-element questions as the stronger VLM baselines.
- **Uncertainty:** 95% confidence intervals from 2,000 image-level bootstrap resamples, paired for method comparisons.
- **Hardware:** A single NVIDIA H200 GPU, batch size 1, with model loading excluded from per-image latency.
- **Numerical precision:** VLM judges use BF16 (maximum 1,003,520 pixels). Our evaluator uses RF-DETR-Seg-XL, SAM 2.1-small, and Depth-Anything-V2-Small in FP32, and SigLIP 2 in FP16 (autocast), with TF32 disabled.
- **Memory:** Peak allocated GPU memory measured using `torch.cuda.max_memory_allocated()`.

### 2. Held-Out Agreement and Computational Cost

| Method | Image Acc. | Image κ [95% CI] | Negated κ [95% CI] | GPU Memory | Latency (s/img) |
|---|---:|---:|---:|---:|---:|
| **NegT2IBench (Ours)** | **86.5%** | **71.0 [64.1, 78.1]** | **57.2 [48.8, 65.1]** | **6.28 GiB** | 0.78 |
| Qwen3-VL-4B | 84.1% | 65.0 [57.6, 72.1] | 51.8 [42.4, 60.6] | 8.77 GiB | **0.41** |
| InternVL3.5-4B | 83.9% | 65.2 [57.9, 72.1] | 41.9 [32.5, 51.3] | 9.98 GiB | 0.61 |
| Qwen3-VL-2B | 78.5% | 52.9 [44.9, 60.6] | 37.1 [29.6, 45.0] | 4.41 GiB | 0.36 |
| Human (leave-one-out) | 86.6% | 68.4 | 59.7 | — | — |

**Paired agreement differences (ours − judge):**

| Judge | Image κ difference [95% CI] | Negated κ difference [95% CI] |
|---|---:|---:|
| Qwen3-VL-4B | +6.0 [−1.5, 13.7] | +5.4 [−4.5, 15.0] |
| InternVL3.5-4B | +5.8 [−1.9, 13.8] | **+15.2 [5.3, 25.4]** |
| Qwen3-VL-2B | **+18.1 [9.1, 26.9]** | **+20.0 [10.5, 30.1]** |

**Interpretation.**

- **Image-level agreement:** Qwen3-VL-4B is statistically competitive with our evaluator (65.0 vs. 71.0 κ; difference not significant).
- **Negated statements:** Our evaluator achieves the highest agreement among the evaluated methods (57.2 κ), approaching the human leave-one-out value of 59.7. The advantage over Qwen3-VL-4B is not statistically significant, but the improvements over InternVL3.5-4B and Qwen3-VL-2B are significant.
- **Affirmative statements:** Qwen3-VL-4B performs significantly better (75.2 vs. 65.2 κ; paired difference −9.9 [−15.3, −4.4]).

### 3. Robustness and Computational Trade-offs

Beyond aggregate agreement, the specialized evaluator provides several practical differences:

**Question-wording sensitivity.** With negatively phrased questions, Qwen3-VL-4B loses 6.2 κ and InternVL3.5-4B loses 17.4 κ. Our evaluator is independent of question wording and significantly outperforms the negatively phrased Qwen3-VL-4B configuration by **+12.2 image κ [4.1, 20.1]**.

**Determinism and interpretability.** Our evaluator produces identical verdicts across 1 and 8 processes (0/600 changed), whereas batching Qwen3-VL-4B changes 5–11 of approximately 2,800 answers. Additionally, our evaluator provides explicit per-statement failure causes, enabling the human-validated failure attribution analysis.

**Memory and latency.** Qwen3-VL-4B is faster for single-process inference (0.41 vs. 0.78 s/image), but our evaluator requires less GPU memory (6.28 vs. 8.77 GiB).

We additionally measured parallel throughput on one H200 GPU, including model-loading time:

| Parallel processes | Ours (s/img) | Qwen3-VL-4B (s/img) |
|---|---:|---:|
| 1 | 0.670 | 0.438 |
| 2 | 0.390 | 0.267 |
| 8 | **0.156** | 0.282 |

At 8 processes, our evaluator achieves approximately **1.8× higher throughput**, using 50.2 GiB compared with 70.2 GiB for Qwen3-VL-4B.

### 4. Conclusion

The reviewer's concern is partially confirmed: **a modern 4B-class VLM is a competitive alternative for image-level evaluation**, and is faster in single-process inference.

However, the specialized evaluator offers distinct advantages:

1. **Higher negated-statement agreement** than the compact judges, with significant improvements over InternVL3.5-4B and Qwen3-VL-2B.
2. **Wording-invariant and deterministic evaluation**, avoiding sensitivity to how verification questions are phrased.
3. **Explicit failure attribution**, supporting interpretable and human-auditable benchmark analyses.
4. **Lower GPU memory requirements and higher parallel throughput** under the tested multi-process configuration.

We therefore position the evaluator not as universally more accurate or faster than compact VLMs, but as a **reproducible, interpretable, and computationally scalable alternative particularly suited to evaluating negation**. We include these comparisons in the revised paper (Tables 2 and 8 and the new appendix).