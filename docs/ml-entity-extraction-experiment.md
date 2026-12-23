# Entity extraction experiment: GLiNER2 and LoRA

## Objective

Explore a compact named-entity recognition model for extracting useful HR entities such as job titles, skills, locations, policy topics, employment types, departments, dates, and document names.

The runtime request path described in the project guide used rule-based entity extraction. The GLiNER2 work was an experiment and was **not yet wired into the production request pipeline**.

## Why a label-conditioned NER model?

A generalist NER model can receive entity labels at inference time. This can support several HR schemas without maintaining a separate classifier for every entity type.

## Label set

| Label | Example |
|---|---|
| `job_title` | Senior Backend Engineer |
| `skill` | Python, stakeholder management |
| `location` | Ontario, Pune |
| `policy_topic` | notice period, background check |
| `employment_type` | full-time, contract |
| `department` | Engineering, Human Resources |
| `date` | 1 April |
| `document_name` | Leave Policy |

Examples here are fictional and illustrative.

## Training approach

The experiment used parameter-efficient fine-tuning with LoRA:
- Keep the base model frozen.
- Train low-rank adapter layers.
- Use a controlled training configuration.
- Apply early stopping based on development loss.
- Sweep learning rates and inference thresholds.
- Save run configuration and evaluation results for reproducibility.

## Data quality controls

The data preparation pipeline checked for:
- Overlapping entity spans.
- Case-insensitive ambiguity.
- Entity mentions embedded inside longer words.
- False matches inside negative phrases.
- Personal information.
- Duplicate examples.
- Generated examples that contain unlabelled target phrases.

Generated data was capped to reduce the risk of teaching template language instead of natural text.

## Evaluation

Use exact normalized entity-span matching and report precision, recall, and F1 by label plus micro-average. Keep a frozen gold set separate from training and model selection.

The internal guide reports an early trial with only seven development examples. That result is not sufficient to claim production-level model quality. A larger independently labelled gold set and additional real examples were identified as prerequisites.

## Status

- Training pipeline and data validation: implemented for the experiment.
- Trial GPU training and threshold sweep: completed.
- Production inference integration: not completed in the documented status.
- Larger gold set and real labelled data: pending.
- ONNX export and runtime integration: planned, not completed.

## Portfolio wording

> Built an experimental GLiNER2 fine-tuning pipeline using LoRA for HR entity extraction, including synthetic-data controls, annotation validation, threshold selection, and per-label evaluation. The experiment demonstrated the training workflow; production integration was a subsequent step.
