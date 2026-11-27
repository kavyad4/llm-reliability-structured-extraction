# Reliability of LLM-Based Structured Clinical Information Extraction

**Independent Research Project | 2026**

This project investigates the reliability of large language models (LLMs) for converting clinical dialogue into structured information.

The work began from a practical observation: an LLM output can satisfy a strict JSON schema while still be incorrect in meaning. Information may be omitted, assigned to the wrong field, given an incorrect status or certainty, or introduced without adequate support from the source transcript.

The project therefore separates **structural validity** from **semantic reliability** and studies reliability across three stages:

1. **Study 1 — Structural vs. Semantic Reliability**
2. **Study 2 — Evidence, Schema Design, and Semantic Failure**
3. **Study 3 — Evidence-Aware Verification and Intervention**

> **Research status:** Studies 1, 2, and 3 are complete.  
> Study 3 final predictions, evaluation metrics, and result artifacts have been frozen and integrity-verified using SHA-256 fingerprints.

---

# Research Questions

## Study 1 — Structural vs. Semantic Reliability

**Do schema constraints improve both structural validity and semantic reliability in LLM-generated structured information?**

Study 1 compares unconstrained generation with schema-constrained generation on held-out clinical dialogues.

---

## Study 2 — Evidence, Schema Design, and Semantic Failure

After Study 1 showed that structural validity could improve without corresponding semantic improvement, the next question became:

**Under what evidence and schema conditions do semantically incorrect structured predictions occur?**

Study 2 examines the interaction among:

- source-evidence quality,
- target-field semantics,
- schema representation, and
- model commitment or abstention behavior.

---

## Study 3 — Evidence-Aware Verification

Studies 1 and 2 showed that preventing malformed output is not sufficient to prevent semantic error.

Study 3 asks:

**Can an evidence-aware verifier recognize when an LLM-generated structured value should be kept, revised, abstained from, or escalated for human review?**

The verifier evaluates the generated value against the source evidence and predicts:

- whether intervention is required,
- the likely semantic failure type,
- the strength of source support,
- the recommended action, and
- a corrected value when revision is appropriate.

---

# Overall Research Progression

The three studies form a sequential reliability investigation:

```text
Study 1
Schema validity ≠ semantic correctness
        ↓
Study 2
Identify evidence and schema conditions associated with semantic failure
        ↓
Study 3
Test whether an evidence-aware verifier can detect and respond to those failures
```

The overall goal is to move beyond treating syntactically valid structured output as equivalent to trustworthy structured information.

---

# Key Findings

## Study 1 — Schema Enforcement Solves Structure, Not Meaning

Study 1 evaluated **35 held-out ACI-BENCH clinical dialogues**.

| Condition | Schema-Valid Outputs | Schema Errors | Semantic Errors |
|---|---:|---:|---:|
| Baseline | 0 / 35 | 848 | 71 |
| Schema-Constrained | 35 / 35 | 0 | 83 |

Schema-constrained generation eliminated the observed structural violations:

```text
Schema validity:
0 / 35 → 35 / 35
```

However, semantic errors did not improve:

```text
Semantic errors:
71 → 83
```

> **Study 1 finding:** Perfect structural compliance can coexist with semantic error.

Schema validation therefore answers:

> “Does this output satisfy the expected structure?”

but not necessarily:

> “Is the information actually supported by the source?”

---

## Study 1 Error-Category Analysis

Detailed category-level adjudication was available for a 14-case held-out subset.

| Error Category | Baseline | Schema-Constrained |
|---|---:|---:|
| Field mis-mapping | 2 | 1 |
| Omission | 26 | 15 |
| Partial extraction | 7 | 8 |
| Status / certainty error | 2 | 5 |
| Unsupported inference | 2 | 11 |
| **Total** | **39** | **40** |

These subset results illustrate why aggregate semantic-error counts alone are insufficient.

Schema constraints may reduce one failure mechanism while increasing another.

For example, omissions decreased while unsupported inferences increased.

---

# Study 2 — Controlled Evidence and Schema Analysis

Study 2 was designed to investigate **when and why semantic failures occur**.

Unlike Study 1, which uses naturally occurring clinical dialogues, Study 2 uses controlled source scenarios in which the available evidence is systematically varied.

The experiment contains:

- **48 source scenarios**
- **4 schema variants per scenario**
- **192 total model generations**
- **4 target fields**
- **4 evidence conditions**

All 192 generations were completed and adjudicated.

---

## Study 2 Evidence Conditions

Source evidence was systematically varied across:

### Explicit

The source clearly supports the target value.

### Ambiguous

The source permits multiple plausible interpretations.

### Absent

The source does not provide evidence supporting the target value.

### Contradictory

The source contains conflicting evidence.

---

## Study 2 Schema Conditions

Each scenario was evaluated under four schema representations:

- **Forced-required**
- **Required-nullable**
- **Optional**
- **Semantically richer**

The purpose was not simply to compare schema-validity rates, but to examine whether schema representation changes model behavior under different evidence conditions.

---

## Study 2 Overall Results

| Metric | Result |
|---|---:|
| Total generations | 192 |
| Semantically correct | 165 |
| Semantic errors | 27 |
| Semantic accuracy | 85.94% |

---

## Study 2 Results by Evidence Condition

| Evidence Condition | Correct | Errors | Accuracy |
|---|---:|---:|---:|
| Explicit | 48 / 48 | 0 | 100.00% |
| Ambiguous | 31 / 48 | 17 | 64.58% |
| Absent | 42 / 48 | 6 | 87.50% |
| Contradictory | 44 / 48 | 4 | 91.67% |

Semantic failures were concentrated most strongly under **ambiguous evidence**.

All generations under explicit evidence were semantically correct in this controlled experiment.

> **Study 2 finding:** Evidence ambiguity substantially changes semantic reliability.

---

## Study 2 Results by Schema Variant

| Schema Variant | Correct | Errors | Accuracy |
|---|---:|---:|---:|
| Forced-required | 40 / 48 | 8 | 83.33% |
| Required-nullable | 42 / 48 | 6 | 87.50% |
| Optional | 42 / 48 | 6 | 87.50% |
| Semantically richer | 41 / 48 | 7 | 85.42% |

No schema representation was universally superior.

Importantly, allowing a field to be `null` or omitted did **not** consistently cause the model to abstain when the evidence was insufficient.

> **Study 2 finding:** Providing an abstention mechanism is different from ensuring appropriate abstention behavior.

---

## Study 2 Results by Target Field

| Target Field | Correct | Errors | Accuracy |
|---|---:|---:|---:|
| `follow_up.condition` | 42 / 48 | 6 | 87.50% |
| `medications[].action[]<item>` | 42 / 48 | 6 | 87.50% |
| `symptoms[].severity` | 47 / 48 | 1 | 97.92% |
| `symptoms[].status` | 34 / 48 | 14 | 70.83% |

The effect of ambiguity was therefore not uniform across target fields.

Under ambiguous evidence:

| Target Field | Errors |
|---|---:|
| Follow-up condition | 0 / 12 |
| Medication action | 6 / 12 |
| Symptom severity | 1 / 12 |
| Symptom status | 10 / 12 |

This suggests that semantic reliability depends not only on evidence quality but also on **what type of information the model is being asked to represent**.

---

## Study 2 Error Distribution

Across the 27 semantic errors:

| Error Category | Count |
|---|---:|
| Status / certainty error | 14 |
| Field mis-mapping | 5 |
| Unsupported inference | 4 |
| Omission | 3 |
| Partial extraction | 1 |

Status/certainty errors were the dominant failure category, consistent with the lower observed reliability of `symptoms[].status`.

---

# Study 3 — Evidence-Aware Verification

Study 3 moves from **diagnosing semantic failure** to testing whether an additional verifier can recognize and respond to unreliable structured predictions.

The verifier examines a specific structured value together with:

- the original transcript,
- the target field,
- the parent structured entity,
- the active field schema,
- and a field-specific semantic contract.

The verifier then predicts four primary outputs.

### Decision

```text
keep
needs_intervention
```

### Failure Type

```text
none
partial_extraction
field_mis_mapping
status_certainty_error
omission
unsupported_inference
```

### Source Support

```text
explicit
partial
ambiguous
absent
contradictory
```

### Recommended Action

```text
keep
revise
abstain
flag_for_review
```

When `revise` is selected, the verifier may additionally propose a corrected structured value.

---

# Study 3 Evaluation Dataset

The final Study 3 evaluation contains:

| Metric | Count |
|---|---:|
| Field-level verifier tasks | 632 |
| Clinical cases | 39 |
| Human-adjudicated `needs_intervention` tasks | 75 |
| Human-adjudicated `keep` tasks | 557 |

The evaluated fields were:

- `follow_up.condition`
- `medications[].action[]<item>`
- `symptoms[].severity`
- `symptoms[].status`

Human annotations were frozen before the final verifier-v3 evaluation.

The final verifier configuration was also frozen before evaluation.

### Final Verifier

```text
Verifier version: stage3_verifier_v3
Model: gemini-3.5-flash
Temperature: 0
Tasks: 632
Cases: 39
```

Human reference labels were never included in the verifier prompt.

---

# Study 3 Primary Result — Intervention Detection

The primary task asks whether the current structured value should be accepted or whether intervention is required.

Confusion matrix:

| | Verifier KEEP | Verifier NEEDS_INTERVENTION |
|---|---:|---:|
| Gold KEEP | 510 | 47 |
| Gold NEEDS_INTERVENTION | 34 | 41 |

Therefore:

```text
TP = 41
FN = 34
FP = 47
TN = 510
```

---

## Study 3 Final Metrics

95% confidence intervals were estimated using a **case-level clustered bootstrap with 5,000 resamples**.

| Metric | Result | 95% CI |
|---|---:|---:|
| Accuracy | 87.2% | 83.5%–90.4% |
| Precision | 46.6% | 34.1%–58.6% |
| Recall / Sensitivity | 54.7% | 40.0%–70.1% |
| Specificity | 91.6% | 88.4%–94.2% |
| F1 | 0.503 | 0.386–0.614 |
| Cohen's κ | 0.430 | — |
| False-accept rate | 45.3% | — |

Although overall accuracy was high, the evaluation dataset was dominated by `keep` cases.

For this reason, **accuracy alone is not an adequate measure of verifier reliability**.

The more safety-relevant result is intervention recall:

```text
54.7%
```

The verifier failed to detect:

```text
34 / 75
```

human-adjudicated intervention cases.

This corresponds to a false-accept rate of:

```text
45.3%
```

> **Study 3 finding:** The verifier was substantially better at preserving acceptable outputs than at detecting every unreliable output.

---

# Study 3 Secondary Agreement

The verifier was also evaluated on its ability to classify the type of failure, characterize source support, and recommend the appropriate action.

| Output | Accuracy | Macro-F1 | Cohen's κ |
|---|---:|---:|---:|
| Failure type | 85.8% | 0.416 | 0.404 |
| Source support | 83.1% | 0.364 | 0.305 |
| Recommended action | 86.9% | 0.361 | 0.431 |

These overall accuracies are influenced by majority classes such as `none`, `explicit`, and `keep`.

Failure classification was therefore additionally evaluated only on the **75 human-adjudicated intervention cases**.

| Metric | Result |
|---|---:|
| Failure-type accuracy | 42.7% |
| Failure-type macro-F1 | 0.408 |
| Cohen's κ | 0.324 |

---

## Failure-Type Performance on Intervention Cases

| Failure Type | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| Field mis-mapping | 0.857 | 0.375 | 0.522 | 16 |
| Omission | 0.667 | 0.667 | 0.667 | 6 |
| Partial extraction | 0.000 | 0.000 | 0.000 | 10 |
| Status / certainty error | 0.500 | 0.714 | 0.588 | 7 |
| Unsupported inference | 0.941 | 0.457 | 0.615 | 35 |

Partial extraction was particularly difficult for the verifier.

Unsupported inference had high precision but substantially lower recall, indicating that when the verifier identified unsupported inference it was often correct, but many such cases remained undetected.

---

# Study 3 Revision Quality

Detection of an unreliable value does not necessarily mean that the model can correctly repair it.

Among the human-adjudicated cases:

```text
Gold revision cases: 70
```

The verifier selected `revise` in:

```text
33 / 70
```

cases.

Among those 33 cases, the proposed revised value exactly matched the human-adjudicated revised value in:

```text
16 / 33
```

cases.

| Revision Metric | Result |
|---|---:|
| Revision-selection recall | 47.1% |
| Conditional corrected-value accuracy | 48.5% |
| End-to-end repair success | 22.9% |

End-to-end repair success requires both:

1. correctly deciding that revision is necessary, and
2. producing the correct revised structured value.

> **Study 3 finding:** Correcting an unreliable structured value is substantially harder than simply recognizing that a problem may exist.

---

# Study 3 Performance by Target Field

Intervention detection performance varied across target fields.

| Target Field | N | Gold Interventions | Precision | Recall | Specificity | F1 | False-Accept Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| `follow_up.condition` | 39 | 12 | 55.6% | 41.7% | 85.2% | 0.476 | 58.3% |
| `medications[].action[]<item>` | 109 | 17 | 59.1% | 76.5% | 90.2% | 0.667 | 23.5% |
| `symptoms[].severity` | 242 | 28 | 42.4% | 50.0% | 91.1% | 0.459 | 50.0% |
| `symptoms[].status` | 242 | 18 | 37.5% | 50.0% | 93.3% | 0.429 | 50.0% |

Medication action produced the strongest intervention recall among the four evaluated fields.

Follow-up condition showed the lowest recall.

These differences reinforce the Study 2 observation that reliability is **field-dependent rather than uniform across a schema**.

---

# Independent Study 3 Subset

A secondary 159-task subset was preserved because its human labels had been completed before recovery-time verifier predictions were generated.

This subset contained:

```text
159 tasks
11 cases
25 intervention cases
134 keep cases
```

It was retained as an additional analysis of potential annotation dependence.

The final primary Study 3 evaluation, however, uses the locked verifier-v3 configuration across all **632 frozen tasks**.

---

# Combined Interpretation Across All Three Studies

The results support a progression from structural reliability to semantic reliability and finally to verification reliability.

## 1. Structural validity is necessary but insufficient

Study 1 showed that JSON Schema enforcement can completely eliminate structural errors while leaving semantic errors unresolved.

A structurally valid object can still contain an unsupported or incorrectly mapped clinical claim.

---

## 2. Semantic reliability depends on evidence conditions

Study 2 showed that semantic failure was strongly associated with ambiguous source evidence in the controlled scenarios.

The model was perfectly accurate under explicit evidence in that experiment, while ambiguous evidence produced the largest number of failures.

---

## 3. Reliability is field-dependent

The same evidence condition did not affect every field equally.

For example, symptom status was substantially more error-prone than symptom severity in Study 2.

Study 3 again showed meaningful differences across target fields.

---

## 4. Making abstention possible does not guarantee appropriate abstention

Study 2 showed that nullable and optional schemas did not reliably cause the model to avoid unsupported commitment.

The ability to return `null` is therefore different from correctly knowing **when** to return `null`.

---

## 5. Verification is useful but is not itself fully reliable

Study 3 showed that an evidence-aware verifier could correctly preserve many acceptable outputs and detect a subset of unreliable values.

However:

```text
Recall: 54.7%
False-accept rate: 45.3%
End-to-end repair success: 22.9%
```

A verifier should therefore not automatically be treated as an infallible safety layer.

---

# Main Research Conclusion

Across the three studies, the results suggest a hierarchy of reliability problems:

```text
Syntactic validity
        ↓
Schema validity
        ↓
Semantic faithfulness
        ↓
Evidence sufficiency
        ↓
Failure detection
        ↓
Correct intervention
        ↓
Correct repair
```

Improving one layer does not automatically solve the layers below it.

The results therefore support reliability architectures that combine:

- schema validation,
- evidence-linked verification,
- explicit support assessment,
- selective abstention,
- targeted human review,
- failure logging,
- and conservative handling of unsupported predictions.

In high-stakes structured extraction, the system should not only ask:

> “Can I produce a valid value?”

It should also ask:

> “What evidence supports this value?”

and:

> “Should I commit to this prediction at all?”

---

# Study 1 Dataset

Study 1 uses the publicly available **ACI-BENCH** clinical dialogue dataset:

https://github.com/wyim/aci-bench

ACI-BENCH contains doctor-patient conversations and associated clinical notes and was introduced in:

> Yim et al., *ACI-BENCH: a Novel Ambient Clinical Intelligence Dataset for Benchmarking Automatic Visit Note Generation*, Scientific Data, 2023.

The Study 1 experiment uses the Task B test data.

| Split | Cases | Purpose |
|---|---:|---|
| Development / Pilot | 5 | Schema and evaluation-protocol development |
| Held-out Evaluation | 35 | Frozen final evaluation |
| **Total** | **40** | |

The original ACI-BENCH dataset is **not redistributed in this repository**.

---

# Study 1 Generation Conditions

## Baseline Generation

The model receives the source clinical transcript and instructions describing the desired structured output.

No JSON Schema is enforced during generation.

## Schema-Constrained Generation

The same transcript is provided, but generation is constrained using a frozen JSON Schema defining:

- required fields,
- object structure,
- data types,
- enumerations, and
- allowed properties.

The experiment isolates structural enforcement from semantic correctness.

---

# Semantic Error Taxonomy

The same core semantic-error taxonomy is used throughout the project.

| Error Type | Description |
|---|---|
| **Partial extraction** | The core fact is captured, but an important supported detail is missing |
| **Field mis-mapping** | Supported information is assigned to the wrong structured field |
| **Status / certainty error** | Information is extracted but assigned an incorrect status or certainty |
| **Omission** | Supported information that should be represented is absent |
| **Unsupported inference** | A factual or action claim is introduced without adequate support from the source |

Structural/schema violations are evaluated separately from semantic errors.

---

# Reproducibility and Experimental Integrity

The project uses several safeguards to preserve experimental integrity:

- frozen evaluation protocols,
- frozen prompts,
- frozen schemas,
- fixed model configurations,
- frozen semantic-error definitions,
- checkpointed model generation,
- preservation of intermediate outputs,
- human-adjudicated reference labels,
- SHA-256 fingerprints,
- separation of development and final evaluation,
- restart-safe generation,
- case-level clustered confidence intervals, and
- prohibition on modifying frozen evaluation artifacts after final analysis.

Completed frozen outputs are not regenerated during analysis.

Any future modification to a frozen verifier, prompt, schema, or evaluation definition must be treated as a **new experimental version**.

---

# Study 3 Frozen Configuration

The final verifier evaluation uses:

```text
Verifier: stage3_verifier_v3
Model: gemini-3.5-flash
Temperature: 0
Evaluation tasks: 632
Cases: 39
Bootstrap samples: 5,000
```

The final Study 3 prediction package, aligned evaluation dataset, aggregate metrics, confidence intervals, and publication summary were frozen after analysis.

Final artifact integrity was subsequently verified against the recorded SHA-256 fingerprints.

---

# Data and Artifact Policy

Large raw experimental artifacts are not necessarily stored directly in the public repository.

The repository is intended to contain the components necessary to understand and audit the experiments, including:

- experimental design,
- analysis code,
- aggregate results,
- tables,
- semantic definitions,
- prompt/configuration descriptions,
- evaluation methodology,
- artifact manifests, and
- SHA-256 fingerprints.

Raw clinical transcripts and other unnecessarily sensitive or large artifacts should not be redistributed solely for repository completeness.

---

# Limitations

The results should be interpreted within the scope of the experimental design.

Important limitations include:

- The experiments evaluate a single frozen model family/configuration rather than establishing universal behavior across all LLMs.
- Study 1 uses a relatively small held-out set of 35 dialogues.
- Study 2 uses controlled scenarios and should not be interpreted as estimating real-world clinical error prevalence.
- Study 2 evidence conditions are represented by different source scenarios rather than perfectly paired transformations.
- Study 3 contains 632 field-level tasks but these tasks originate from only 39 clinical cases and therefore are not statistically independent at the field level.
- The Study 3 evaluation is highly imbalanced, with 557 `keep` tasks and 75 `needs_intervention` tasks; accuracy alone therefore overstates practical intervention performance.
- Human adjudication is inherently judgment-based even when explicit semantic contracts and precedence rules are used.
- A portion of the human-review workflow had access to earlier agent suggestions, creating a potential anchoring limitation; a 159-task subset whose human labels predated recovery-time predictions was preserved as a secondary analysis.
- Exact revised-value matching is intentionally strict and may classify semantically similar but non-identical corrections as mismatches.
- The experiments evaluate **structured information extraction reliability**, not clinical diagnosis, treatment recommendation, or medical decision-making.
- Findings should be interpreted as evidence about model behavior under the tested conditions rather than universal causal claims.

---

# Why This Matters

Structured LLM systems are increasingly used to convert unstructured language into machine-readable data.

In domains such as healthcare, education, finance, and scientific information extraction, downstream systems may assume that a schema-valid value is trustworthy.

These experiments show why that assumption is risky.

A value can be:

```text
valid JSON
+
valid according to schema
+
semantically unsupported
```

and a verifier added afterward can itself fail to detect the unsupported value.

Reliable structured AI therefore requires evaluation at multiple levels rather than relying on format compliance or a single automated verification layer.

---

# Future Research

The next research direction is to investigate stronger reliability mechanisms such as:

- evidence-linked generation,
- retrieval-supported verification,
- calibrated abstention,
- verifier ensembles,
- uncertainty-aware intervention policies,
- human-in-the-loop escalation,
- multi-stage evidence checking,
- provenance-aware structured generation,
- selective prediction,
- and methods for detecting when a verifier itself is uncertain.

A particularly important question is whether verifier recall can be improved without substantially increasing unnecessary interventions on correct outputs.

Another direction is to evaluate whether multiple independent verification stages or evidence-retrieval mechanisms outperform single-pass self-verification.

---

# Research Contribution

The project contributes an empirical three-stage investigation of LLM reliability for structured information extraction:

### Study 1
Demonstrates that perfect schema compliance does not guarantee semantic correctness.

### Study 2
Shows that semantic error is shaped by the interaction among evidence quality, schema representation, and target-field semantics.

### Study 3
Shows that evidence-aware verification can identify some unreliable outputs, while also demonstrating that verification and autonomous correction remain imperfect reliability layers.

Taken together, the studies motivate a shift from:

```text
"Did the model produce valid JSON?"
```

toward:

```text
"Is each structured claim supported by evidence,
and what should the system do when that support is insufficient?"
```

---

# Project Status

```text
Study 1: COMPLETE
Study 2: COMPLETE
Study 3: COMPLETE + FROZEN + INTEGRITY VERIFIED
```

The current work is focused on consolidating the three studies into a research manuscript on **reliable AI systems for structured information extraction**.

---

# Author

**Kavya Dwivedi**

Independent research focused on:

- reliable AI systems,
- LLM evaluation,
- structured information extraction,
- evidence-aware verification,
- semantic faithfulness,
- abstention and uncertainty,
- and human-AI reliability in high-stakes applications.

---

# Disclaimer

This repository is a research project investigating the behavior and reliability of LLM-based structured information extraction.

It is **not a clinical decision-support system** and should not be used for medical diagnosis, treatment, or patient-care decisions.
